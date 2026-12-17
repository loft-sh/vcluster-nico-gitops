# Upgrade a site to NICo 2.4.1

NICo `v2.4.1` targets DPF `v30.0.0`. Pick the path for the site, and do one site at a time.

| The site runs | Path |
|---|---|
| No DPF | [A site without DPF](#a-site-without-dpf) |
| DPF `v26.4.0` | Steps 1 to 9 |
| DPF `v30.0.0` with NICo `v2.4.0` | Steps 1, 7, 8 and 9 |

## A site without DPF

1. Back up the databases, as in [step 1](#1-back-up).
2. If the site ran a `v2.4.0-rc.11.vcluster` build, delete the migration row, as in [step 3](#3-delete-the-lenovo-migration-row).
3. Move the site to this release. `nico-api` applies its database migrations when it starts.

To put its DPUs on DPF, install DPF `v30.0.0` directly. No earlier version comes first.

1. Check every DPU BMC, as in [step 2](#2-check-every-dpu-bmc-downloads-over-https).
2. Pin the DPU versions if a board is a `Moonraker`. See [BFB, HBN and DTS versions](dpu-management.md#bfb-hbn-and-dts-versions).
3. Follow [Turn it on](dpu-management.md#turn-it-on). Choose `num_of_vfs` first.
4. For each free host NICo already manages, switch it to DPF and reinstall its DPUs:
   ```bash
   nico-admin-cli dpf enable <host-id>
   nico-admin-cli dpu reprovision set --id <host-id> --update-message "Move to DPF"
   ```

## From DPF v26.4.0

DPF `v30.0.0` upgrades only from `v26.8.x` and has no downgrade, so a site on `v26.4.0` goes through `v26.8.0` first. Run the steps in order.

| Step | DPF | DPU cluster Kubernetes | NICo | Way back |
|---|---|---|---|---|
| 1-3 | `v26.4.0` | `v1.34` | earlier build | none needed |
| 4 | `v26.4.0` | `v1.35`, then `v1.36` | earlier build | none needed; DPUs keep their kubelet |
| 5 | `v26.8.0` | `v1.36` | earlier build | back to `v26.4.0` by hand (below) |
| 6 | `v30.0.0` | `v1.36` | earlier build | none: fix forward |
| 7-8 | `v30.0.0` | `v1.36` | `v2.4.1` | NICo only: earlier tags plus the database backup |

### Before you start

Check every DPU BMC and one DPU of each board family:

| Check | How | Pass |
|---|---|---|
| BMC CA bundle | `ls -l /etc/ssl/certs/ca-certificates.crt` as `root` on the BMC | the file exists (step 2) |
| BMC clock | Redfish `Managers/Bluefield_BMC/NetworkProtocol` | `NTP.ProtocolEnabled` true with the site's servers (step 2) |
| Board family | `bffamily` on the DPU OS | anything but `Moonraker` for BFB 3.6.0 (step 7) |
| DPU UEFI | Redfish `UpdateService/FirmwareInventory/DPU_UEFI` | recorded, to compare after the BFB install |

A `Moonraker` DPU runs BFB 3.5.0, HBN 3.4 and DTS 1.25.5 under DPF `v30.0.0`.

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

Then make sure each DPU BMC keeps the right time. DPF `v30.0.0` reaches the BMC over mTLS with a client certificate it reissues at the upgrade, and a BMC whose clock is behind that certificate's start date answers 401. BFB 3.6.0 updates the BMC firmware, and a BMC that comes back with NTP off starts from its build date after every power cycle. Turn NTP on with the site's NTP service (NICo's `nico-ntp-external-*` addresses):

```bash
curl -sk -u root:<password> -X PATCH -H 'Content-Type: application/json' \
  -d '{"NTP":{"ProtocolEnabled":true,"NTPServers":["<ntp-1>","<ntp-2>","<ntp-3>"]}}' \
  https://<dpu-bmc>/redfish/v1/Managers/Bluefield_BMC/NetworkProtocol
```

`timedatectl` on the BMC then shows `System clock synchronized: yes`. Also list the same addresses as `ntp_servers` in the NICo site config. NICo sets them on each BMC before it adds the server. A BMC firmware update can turn NTP off again, so check each DPU BMC once more after step 8.

## 3. Delete the Lenovo migration row

A site that ran any `v2.4.0-rc.11.vcluster` build has NICo Core migration row 20261108004831. This release doesn't ship it, and `nico-api` stops with `VersionMissing(20261108004831)` while the row is there. Delete it from the `nico` database right before NICo rolls:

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
5. On one free host, reprovision its DPU through NICo. NICo then restarts the host by itself when DPF asks for it:
   ```bash
   nico-admin-cli dpu reprovision set --id <dpu-machine-id> --update-message "DPF v26.8 reinstall check"
   ```
   `--update-message` adds the `HostUpdateInProgress` alert NICo requires first. Don't delete the DPU object by hand. That also reinstalls it, but NICo restarts the host only during its own DPU flow, so the DPU stays in `WaitingForManualPowerCycleOrReboot`.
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

## 7. NICo 2.4.1 with its DPU defaults

Check one DPU of each board family on BFB 3.6.0 first. On a BlueField-3 that `bffamily` reports as `Moonraker`, BFB 3.6.0's UEFI 4.17 exposes only I2C bus `i2c-1`, while the board's IPMB slave bus is `i2c-5`. The DPU's `mlx_ipmid` then fails ("Could not open ipmi device"), the BMC never gets `DPU_BSP`, and DPF stops the DPU in DPU Cluster Config with `DPU BSP version  was not updated`. BFB 3.5.0's UEFI 4.16 keeps `i2c-5`, so put such sites on BFB 3.5.0, HBN 3.4 and DTS 1.25.5 with the pins in [BFB, HBN and DTS versions](dpu-management.md#bfb-hbn-and-dts-versions). DPF `v30.0.0` runs them; the pins only change the DPUs. The 3.5.0 install also flashes the DPU BMC to BF-26.07-8, so it takes longer. See step 8.

Roll NICo `v2.4.1` with no BFB, HBN or DTS pins. It deploys BFB `3.6.0-86_26.10`, HBN `3.6.0` and DTS `1.27.8`. Weave runs only on BlueField-4 Astra.

Remove `host_power_cycle_after_install` from `[dpf]` if the site sets it. This release has no such setting, and `nico-api` logs a warning for it.

NVIDIA's `doca-hbn` 3.6.0 chart takes `docaHbn.extraEnv` and `additionalInitContainers` itself, so a site chart for those is no longer needed.

## 8. NICo reinstalls the DPUs, one host at a time

The new BFB makes every DPU out of date. So does the DPU setup this release ships, which differs from `v2.4.0`, so a site on BFB 3.6.0 reinstalls its DPUs once too. NICo reinstalls the DPUs of every free host by itself, on the roll in step 7 and on every later BFB change in Git. It looks for the next host every 5 minutes. It skips a host that is in use, isn't `Ready` or has a health alert.

Set the limit in `overrides/nico.yaml` before step 7. The chart's default is 10 hosts at once:

```toml
[machine_updater]
max_concurrent_machine_updates_absolute = 1
```

- A failed DPU install stops the rollout. The host goes to `Failed` and keeps its slot. Restart it with `nico-admin-cli dpu reprovision restart --id <host-id>`. Force-deleting the host frees the slot and the rollout goes on.
- A failure after the DPU install doesn't stop it. NICo frees the slot when it restarts the host at the end of the DPU install, before the host is `Ready` again. Watch the first host until it is `Ready`.
- `max_concurrent_machine_updates_absolute = 0` stops new installs. One that already started runs on.
- A host in use keeps its DPU image. After its tenant releases it and it is `Ready` again, NICo reinstalls it like any free host. NICo doesn't hold it back until then, so the next tenant can get it first, on the old image.
- A reinstall started by hand with `dpu reprovision set` doesn't count against the limit.

An install that changes the DPU firmware also flashes the DPU BMC and CEC and reboots them. The first 3.6.0 install does that.

**This install looks stuck, but it isn't.** It can take 30 minutes after `BFBTransferred`.

- During that time the DPU stays in `OS Installing`, and the DPU system shows `PoweringOn` or `OsStarting`.
- Don't turn off or restart the host before the 90 minutes of `osInstallTimeout` are over. Cutting the power while the installer runs breaks the install. NICo restarts the host by itself when the flow needs it.
- The end shows as `INFO: Installation finished` on the DPU console. The DPU OS comes up a few minutes later. The boot loader prints a similar line early on; only the one with `INFO:` counts.

If DPF logs HTTP 401 for the DPU BMC, its clock is behind. Check NTP (step 2) and set the time.

The DPU then joins the DPU cluster with kubelet `v1.34.13` and returns to Ready. A reinstall takes the host's network down.

## 9. Verify

- `kubectl -n dpf-operator-system get dpu`: every DPU `Ready`, on BFB 3.6.0 (or 3.5.0 where pinned).
- The DPU joined the DPU cluster: `kubectl get nodes` in the vCluster.
- Every DPUService `Ready`.
- The host is Ready in NICo with no health alerts, BGP Established on both ports.
- A reservation starts and ends on the host.

## Roll NICo back

Set the earlier NICo tags and restore the NICo Core database from step 1. `v2.4.0` and `v2.4.1` add migration 20261109115300, which an earlier build doesn't know. DPF stays on `v30.0.0`.
