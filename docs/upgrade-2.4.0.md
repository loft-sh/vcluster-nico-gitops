# Upgrade a DPU site to NICo 2.4.0 and DPF v30.0.0

NICo `v2.4.0` targets DPF `v30.0.0`. DPF `v30.0.0` upgrades only from `v26.8.x` and has no downgrade, so a site on DPF `v26.4.0` goes through `v26.8.0` first. Run the steps in order, one site at a time.

| Step | DPF | DPU cluster Kubernetes | NICo | Way back |
|---|---|---|---|---|
| 1-3 | `v26.4.0` | `v1.34` | earlier build | none needed |
| 4 | `v26.4.0` | `v1.35`, then `v1.36` | earlier build | none needed; DPUs keep their kubelet |
| 5 | `v26.8.0` | `v1.36` | earlier build | back to `v26.4.0` by hand (below) |
| 6 | `v30.0.0` | `v1.36` | earlier build | none: fix forward |
| 7-8 | `v30.0.0` | `v1.36` | `v2.4.0` | NICo only: earlier tags plus the database backup |

## 1. Back up

- Dump the NICo Core database (`nico`) and the REST databases (`nico_rest`, `temporal`, `temporal_visibility`) with `pg_dump -Fc`. Check each file with `pg_restore --list`.
- Export every DPF object and CRD:
  ```bash
  for r in $(kubectl api-resources --verbs=list -o name | grep -E '\.dpu\.nvidia\.com$'); do
    kubectl get "$r" -A -o yaml
  done > dpf-objects.yaml
  kubectl get crd -o name | grep -E 'dpu\.nvidia\.com$' | xargs kubectl get -o yaml > dpf-crds.yaml
  ```
- Back up the Secrets in `dpf-operator-system`. Keep them out of Git.

## 2. Check every DPU BMC downloads over HTTPS

From `v26.8.0` on, DPF sends the BFB to the DPU BMC over HTTPS only. Some DPU BMCs carry an old `/etc/ssl/certs` in their persistent overlay that hides the firmware's CA bundle. Their download fails with curl exit 77 right after the TLS ClientHello, and DPF reports `Update.1.0.TransferFailed`.

Check each DPU BMC as `root`:

```bash
ls -l /etc/ssl/certs/ca-certificates.crt
```

If the file is missing, restore it from the firmware image. It lands in the persistent layer and survives reboots and BMC updates:

```bash
cp -p /run/initramfs/ro/etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
ls -l /etc/ssl/certs/ca-certificates.crt
```

The file is `195453` bytes on BMC firmware `BF-26.04-8`. A factory reset also clears the overlay, but it resets the BMC's network settings and password too.

## 3. Delete the Lenovo migration row

A site that ran our builds `v2.4.0-rc.11.vcluster.1` to `.12` has NICo Core migration row 20261108004831. `v2.4.0` doesn't ship it, and `nico-api` stops with `VersionMissing(20261108004831)` while the row is there. Delete it right before step 7:

```sql
DELETE FROM _sqlx_migrations WHERE version = 20261108004831;
```

Delete it no earlier: an earlier build that restarts without the row runs that migration again.

## 4. Step the DPU cluster to Kubernetes 1.36

DPF `v30.0.0` runs its own DPU clusters at `v1.36.5`, so the BFB 3.6 kubelet is at most `v1.36`. A kubelet newer than the API server can't join. Raise the DPU cluster one minor at a time in `dpu-cluster.kubernetes` in `versions.yaml`: `v1.35.11`, then `v1.36.6`. Wait for the vCluster to be Ready between steps.

DPUs already joined keep their kubelet. DPF allows a kubelet up to three minors behind the API server.

From `v1.35` on, vCluster writes `crashLoopBackOff` and `imagePullCredentialsVerificationPolicy` into the DPU cluster's kubelet config. A `v1.34` DPU kubelet refuses both, so a DPU that installs or reinstalls can't join. The `dpu-cluster` chart leaves both out and turns off their gates, `KubeletCrashLoopBackOffMax` and `KubeletEnsureSecretPulledImages`, as DPF does for its own clusters. Check it before any DPU reinstalls:

```bash
kubectl -n kube-system get cm kubelet-config -o jsonpath='{.data.kubelet}' | grep -A2 -E '^(crashLoopBackOff|imagePullCredentialsVerificationPolicy|featureGates)'
```

Run it in the DPU cluster. It shows `crashLoopBackOff: {}`, no `imagePullCredentialsVerificationPolicy`, and both gates `false`.

## 5. DPF v26.8.0, then prove a reinstall

1. Move the DPF operator chart and image to `v26.8.0`. Wait for the CRDs and operator.
2. Set the DPFOperatorConfig: `deploymentMode: zero-trust`, `security.privilegedPodEnforcement: false`, no `provisioningController.registry.loadBalancerAddress`, `staticClusterManager.disable: false`. `deploymentMode` can't change once set.
3. Wait for `status.version` `v26.8.0` with `Ready` and `PreUpgradeValidationReady` True.
4. While DPF upgrades its DPU services, BGP drops on each DPU for a few minutes. NICo shows `BgpPeeringTor` alerts and the Platform shows the host in Error until it comes back.
5. On one free host, reprovision its DPU through NICo, so NICo power-cycles the host when DPF asks:
   ```bash
   nico-admin-cli dpu reprovision set --id <dpu-machine-id> --update-message "DPF v26.8 reinstall check"
   ```
   `--update-message` adds the `HostUpdateInProgress` alert NICo requires first. Deleting the DPU object by hand also reinstalls it, but the DPU then waits in `WaitingForManualPowerCycleOrReboot`, because NICo power-cycles a host only during its own DPU flow.
   It passes when the DPU is `Ready`, `BFBTransferred` is True, the DPU is a Ready node in the DPU cluster, its BGP sessions are Established and the host is Ready in NICo.

This is the last point of return. If the reinstall fails, go back to `v26.4.0`:
1. Set the chart and image to `v26.4.0`, and remove `deploymentMode` and `security` from the DPFOperatorConfig.
2. Delete the `dpf-operator-controller-manager` Deployment, since its strategy can't change in place.
3. Patch the DPFOperatorConfig `status.version` to `v26.4.0`. The `v26.4.0` operator only starts from that.
4. Delete the `dpf-deprecation-*` ValidatingAdmissionPolicies and their bindings, and the Kamaji etcd defrag CronJob.
5. In the DPU cluster, delete the `dpf-deny-privileged-pods` policy and its binding.
6. Clear a stale `SPIFFEEntriesReady` condition on the `ovs-cni` DPUService.

The CRDs store `v1alpha1` in every version, so no object is lost.

## 6. DPF v30.0.0

Move the chart and image to `v30.0.0`. Wait for `status.version` `v30.0.0` with `Ready`, `PreUpgradeValidationReady` and `CertManagementReady` True, and every DPU and DPUService Ready. From here, fix forward.

## 7. NICo 2.4.0 with its DPU defaults

Roll NICo `v2.4.0` with no BFB, HBN or DTS pins. It deploys BFB `3.6.0-86_26.10`, HBN `3.6.0` and DTS `1.27.8`. Weave runs only on BlueField-4 Astra.

NVIDIA's `doca-hbn` 3.6.0 chart takes `docaHbn.extraEnv` and `additionalInitContainers` itself, so a site chart for those is no longer needed.

## 8. Reprovision one free host at a time

The new BFB makes every DPU out of date, and DPF reinstalls each one. A reinstall takes the host's network down, so free the host first. Do one host, verify it, then the next.

## 9. Verify

- `kubectl -n dpf-operator-system get dpu`: every DPU `Ready`, on the 3.6.0 BFB.
- The DPU joined the DPU cluster: `kubectl get nodes` in the vCluster.
- Every DPUService `Ready`.
- The host is Ready in NICo with no health alerts, BGP Established on both ports.
- A reservation starts and ends on the host.

## Roll NICo back

Set the earlier NICo tags and restore the NICo Core database from step 1. `v2.4.0` adds migration 20261109115300, which an earlier build doesn't know. DPF stays on `v30.0.0`.
