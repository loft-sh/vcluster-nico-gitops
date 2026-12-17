# Experimental

The NICo build in `versions.yaml`, `v2.4.1-vcluster.exp.7`, is NICo `v2.4.1` plus the upstream PRs below.

## Open upstream

| PR | Adds | Database change | Turn it on |
|---|---|---|---|
| [#8244](https://github.com/dsx-ai-factory/infra-controller/pull/8244) | The BIOS step waits until the host boots again after this BIOS attempt; an older boot doesn't count. The DPU restart retries start after the first restart delay | No | Always on. The first DPU restart delay is off unless you set `dpu_first_restart_delay` under `[machine_state_controller]` |
| [#9803](https://github.com/dsx-ai-factory/infra-controller/pull/9803) | Scout ships `nerdctl` and unpacks images for its `native` snapshotter, so plugin tests start | No | Always on |
| [#9804](https://github.com/dsx-ai-factory/infra-controller/pull/9804) | REST registers a plugin test, and verifies, approves for full host access, enables and disables each revision | No | Always on, for the Provider Admin role |
| [#10449](https://github.com/dsx-ai-factory/infra-controller/pull/10449) | HBN comes last on every DPU port it shares with DHCP and FMDS, so the host keeps its network while the DPU looks up the gateway | No | Always on |
| [#10451](https://github.com/dsx-ai-factory/infra-controller/pull/10451) | REST returns the results of one validation run, so a machine with a long result history stays readable | No | `GET .../machine/{machineId}/validation/{validationId}/result` |
| [#10452](https://github.com/dsx-ai-factory/infra-controller/pull/10452) | A server NICo already knows stays allocatable when only its firmware list can't be read | No | Always on |
| [libredfish#184](https://github.com/dsx-ai-factory/libredfish/pull/184) | Lenovo: skips the boot order change when the pending order already matches | No | Always on |

## Merged upstream

| PR | Adds | Database change | Turn it on |
|---|---|---|---|
| [#7777](https://github.com/dsx-ai-factory/infra-controller/pull/7777) | `retainBmcCredentials` on REST expected machines: NICo keeps the BMC password instead of rotating it | Yes. NICo REST adds `expected_machine.retain_bmc_credentials` | `retainBmcCredentials: true` on the site in `nico-provider.yaml`. See [Keep each server's BMC password](settings.md#keep-each-servers-bmc-password) |
| [#8353](https://github.com/dsx-ai-factory/infra-controller/pull/8353) | The NICo REST images report their version instead of `dev` | No | Always on |
| [#8400](https://github.com/dsx-ai-factory/infra-controller/pull/8400) | GPU frequency from the max clock when `nvidia-smi` deprecates applications clocks | No | Always on |
| [#8953](https://github.com/dsx-ai-factory/infra-controller/pull/8953) | Waits instead of restarting the host when the BMC is busy during BIOS setup | No | Always on |
| [#8955](https://github.com/dsx-ai-factory/infra-controller/pull/8955) | Restarts the host for a BIOS change in its own step, so it restarts once | No | Always on |
| [#8960](https://github.com/dsx-ai-factory/infra-controller/pull/8960) | Drops the distrusted emSign roots from the REST images | No | Always on |
| [#8963](https://github.com/dsx-ai-factory/infra-controller/pull/8963) | Checks a host's BIOS and boot order again when its maintenance ends, before it can be allocated | No | `maintenance_end_boot_config_recheck_enabled = true` in `nico.yaml` |
| [#9188](https://github.com/dsx-ai-factory/infra-controller/pull/9188) | NICo logs in to Vault on a Kubernetes auth mount other than `kubernetes` | No | `VAULT_KUBERNETES_AUTH_MOUNT` on `nico-api` |
| [#9257](https://github.com/dsx-ai-factory/infra-controller/pull/9257) | Full-lockdown recovery also covers Lenovo ThinkSystem SR680a V3. A `Ready` host with partial lockdown at the end of boot configuration gets the full lockdown, a restart and a check before it returns to `Ready` | No | `full_lockdown_recovery_enabled = true` under `[machine_state_controller]` in `nico.yaml` |
| [#9258](https://github.com/dsx-ai-factory/infra-controller/pull/9258) | A host firmware run that finds no firmware config for the host locks the host down again before it returns | No | Always on |
| [#9705](https://github.com/dsx-ai-factory/infra-controller/pull/9705) | A plugin test with full host access can be approved before verification, and an on-demand run with `--run-unverified-tests` can pick a disabled revision | No | Always on |
| [#10537](https://github.com/dsx-ai-factory/infra-controller/pull/10537) | The DPU creates port `p0` with its type and MTU in one step | No | Always on |

## Database

A database change is one-way. A NICo REST column stays after a downgrade. A NICo Core migration stops any build that doesn't ship it from migrating the database.

This build ships the NICo Core migrations of `v2.4.1` and no others.

A NICo Core database that ran any `v2.4.0-rc.11.vcluster` build deletes row 20261108004831 from `_sqlx_migrations` before it rolls to this build:

```sql
DELETE FROM _sqlx_migrations WHERE version = 20261108004831;
```

That row is a Lenovo SR680a V3 validation test migration this build doesn't ship. With the row in place, `nico-api` stops at startup with `VersionMissing(20261108004831)`. A database that only ran `v2.4.0-vcluster` builds has nothing to delete.

Our builds on NICo `v2.4.0-rc.1` shipped NICo Core migrations 20261026003843, 20261026040000 and 20261102120000. A site that applied them removes those rows too.

## DPF

NICo `v2.4.1` targets DPF `v30.0.0` ([#9434](https://github.com/dsx-ai-factory/infra-controller/pull/9434)). `versions.yaml` pins the DPF operator at `v30.0.0`. A site that keeps DPF `v26.4.0` runs a mix NICo `v2.4.1` doesn't support.

DPF `v30.0.0` requires `deploymentMode` in the DPFOperatorConfig. The `dpf-config` chart sets `zero-trust`, the mode for Redfish provisioning. It can't change once set.

The DPU BFB, HBN and DTS versions are in [BFB, HBN and DTS versions](dpu-management.md#bfb-hbn-and-dts-versions).

To move a running site, follow [Upgrade a site to NICo 2.4.1](upgrade-2.4.1.md).

## vCluster Platform

The global Platform and each site's agent run `ghcr.io/loft-sh/vcluster-platform-experimental:5.1.0-alpha.0-next.exp.7` on the stock `5.1.0-alpha.1` chart. Both are in `versions.yaml`. It is the 5.1 code plus:

| Adds | Turn it on |
|---|---|
| Tagged NetBox devices register with NICo | `netBox` and `clusterRef` on the site in `nico-provider.yaml`. See [netbox.md](netbox.md) |
| NICo keeps each server's own BMC password | `retainBmcCredentials` on the site. See [settings.md](settings.md#keep-each-servers-bmc-password) |
| Plugin tests: test containers NICo runs on a server. The Platform tries each new version on one free machine and turns it on only if it passes. A machine that fails isn't handed out | A `ValidationPlugin` object. `disablePluginTests: true` on the site turns them off |
| Plugin test results on the machine page, and a machine action that runs the tests | On with plugin tests |
| Plugin test readings and two dashboards in Fleet Observability | On when Fleet Observability is set up |
| A node claim picks another machine, or waits, when NICo has just taken its machine for an update | Always on |
| A Tenant lists its NICo network environments, and the Platform creates them | `spec.networkEnvironments` on the Tenant, and `siteIPBlockID` on the site |
| The `basic-ubuntu-cloud-init` template puts the node claim's SSH keys on its `ubuntu` user | Always on |
| Metrics and logs carry the sending site as `vcluster_platform_site` | Always on |
| Argo CD gets a new token when it reports a tenant cluster as unauthorized | Always on |
| Deleting an app whose tenant cluster is gone skips the cascade | Always on |

For the stock build, set `image` to `ghcr.io/loft-sh/vcluster-platform:5.1.0-alpha.1` and run the generator. It has none of these.
