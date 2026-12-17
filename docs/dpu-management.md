# DPU management

The `site-dpu` layer installs DPF, which NICo uses to manage BlueField DPUs. All of it is public.

DPF's DPU cluster is a vCluster with private nodes. The global layer creates one per DPU site through the Platform.

## Turn it on

1. Run `scripts/bootstrap-site-secrets.sh` with `--dpu`.
2. Set the DPU keys in `settings.yaml`.
3. In `overrides/nico.yaml`, set `nico-api.dpf.rbacCreate: true` and `[dpf] enabled = true`. Copy the rest from the `site-dpu-1` example.
4. Install `site-dpu` before NICo first starts. The Flux example does this for you. With Argo CD, let `dpf-operator` and `dpf-config` go healthy first.
5. Connect the site to the Platform. See [site-onboarding.md](site-onboarding.md).
6. Add the site to the global `dpu-cluster.yaml` override:
   ```yaml
   sites:
     - cluster: site-dpu-1
       endpoint: 10.0.0.20
       addressPool: dpu-cluster
       dnsForwards:
         - zone: forge
           to: 10.0.0.53
   ```
   `cluster` is the site's cluster name in the Platform. `endpoint` is a free address in the MetalLB pool `addressPool`. `dnsForwards` is optional.

Choose `num_of_vfs` before onboarding DPUs. Changing it later reprovisions every DPU.

DPF uses the site BMC root credential from Vault at `<kv>/machines/bmc/site/root`.

## BFB, HBN and DTS versions

The board family is what `bffamily` prints on the DPU OS. All of these are public.

| | BlueField-3, every family but `Moonraker` | BlueField-3 `Moonraker` |
|---|---|---|
| Set in `nico.yaml` | nothing, these are the defaults of NICo `v2.4.1` | the pins below |
| BFB | `bf-bundle-3.6.0-86_26.10_ubuntu-24.04_64k_prod.bfb` | `bf-bundle-3.5.0-89_26.07_ubuntu-24.04_64k_prod.bfb` |
| HBN chart | `doca-hbn` `3.6.0` | `doca-hbn` `3.4.0` |
| HBN image | `nvcr.io/nvidia/doca/doca_hbn:3.6.0-doca3.6.0` | `nvcr.io/nvidia/doca/doca_hbn:3.4.0-doca3.4.0` |
| DTS chart, which sets its own image | `doca-telemetry` `1.27.8` | `doca-telemetry` `1.25.5` |
| NICo's own DPU services | `2.4.1-vcluster.exp.7`, from `versions.yaml` | the same |

- The BFBs are at `https://content.mellanox.com/BlueField/BFBs/Ubuntu24.04/`, the HBN and DTS charts at `https://helm.ngc.nvidia.com/nvidia/doca`.
- NICo's own DPU services are `dpu_agent`, `dhcp_server`, `fmds` and `otel`. Each has its chart and image version under `[dpf.services.<service>]` in `nico.yaml`. Copy them from the `site-dpu-1` example, and change them with each release.
- One site runs one BlueField-3 BFB. A site with both kinds of board uses the `Moonraker` pins.

BFB 3.6.0's UEFI 4.17 drops the IPMB bus `i2c-5` on a `Moonraker` BlueField-3, so its DPU never reports its OS version to the BMC and DPF's firmware check blocks it. Pin all three in `nicoApiSiteConfig` in `overrides/nico.yaml`:

```toml
[dpf.deployments.bf3]
bfb_url = "https://content.mellanox.com/BlueField/BFBs/Ubuntu24.04/bf-bundle-3.5.0-89_26.07_ubuntu-24.04_64k_prod.bfb"
flavor_name = "carbide-dpu-flavor"
deployment_name = "nico-deployment-v2"
node_label_key = "carbide.nvidia.com/controlled.node.v2"

[dpf.services.doca_hbn]
helm_version = "3.4.0"
docker_image_tag = "3.4.0-doca3.4.0"

[dpf.services.dts]
helm_version = "1.25.5"
```

- `bfb_url` sits in `[dpf.deployments.bf3]`. A written block needs all four keys. The last three are NICo's defaults.
- `helm_version` and `docker_image_tag` sit in `[dpf.services.<service>]`, here `doca_hbn` and `dts`. Each entry overlays NICo's defaults, so its other fields stay.
- NICo's `crates/api-core/src/cfg/README.md` lists every key, under `DpfConfig` and `DpfDeploymentConfig`.

## DPU cluster

| Item | Value |
|---|---|
| vCluster | `dpu-cluster-<cluster>` in the Platform project `default`, namespace `dpu-cluster` on the site |
| Versions | vCluster chart `0.38.0`, Kubernetes `v1.36.6`, from `versions.yaml` |
| API | `https://<endpoint>:443` |
| DPUCluster | `carbide-dpf-cluster`, type `static` |
| Kubeconfig | `dpf-operator-system/carbide-dpf-cluster-vcluster-admin`, key `super-admin.conf` |

- DPUs join with DPF's `kubeadm join` as private nodes.
- The vCluster exports its admin kubeconfig to `dpu-cluster/dpu-cluster-admin`. External Secrets copies it to the key DPF reads.
- The Platform creates the `dpu-cluster` namespace, with the Role that lets External Secrets read it.
- CoreDNS listens on `1053`, the port vCluster's kube-dns targets.
- Konnectivity is off. The API server reaches DPU kubelets on port `10250`, so logs and exec work.
- Auto-upgrade, flannel, local-path and the cloud controller are off. DPF installs flannel and multus.
- The kubelet config leaves out `crashLoopBackOff` and `imagePullCredentialsVerificationPolicy` and turns off `KubeletCrashLoopBackOffMax` and `KubeletEnsureSecretPulledImages`, as DPF does for its own clusters. A v1.34 DPU kubelet refuses both fields with those gates at their default.

## Move a Kamaji site to the vCluster

A DPUCluster's `spec.kubeconfig` can't change, and deleting a DPUCluster waits for its DPUs. DPU services deploy to every DPUCluster, so run one at a time.

1. Suspend the site's `nico-site-dpu`: `flux suspend kustomization nico-site-dpu`, or turn off auto-sync on `nico-site-dpu` in Argo CD.
2. Move the global layer to this release and add the site to `dpu-cluster.yaml`. Wait for `dpu-cluster/dpu-cluster-admin` on the site.
3. Force-delete or reprovision the site's hosts, so DPF releases their DPUs. Wait until `kubectl -n dpf-operator-system get dpus` is empty.
4. Delete the Kamaji DPUCluster while Kamaji's cluster manager still runs:
   ```bash
   kubectl -n dpf-operator-system delete dpucluster carbide-dpf-cluster
   ```
5. Move the site to this release, with the new DPU settings, and resume `nico-site-dpu`. It turns Kamaji off, copies the kubeconfig and applies the static DPUCluster.
6. The hosts onboard again. Their DPUs reinstall and join the vCluster.

Kamaji's CRDs, its `default` DataStore and its etcd volumes stay. Delete them once the DPUs have joined.
