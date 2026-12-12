# Experimental

The NICo build in `versions.yaml`, `v2.4.0-vcluster.exp.4`, is NICo `v2.4.0` plus the upstream PRs and fork changes below.

## Open upstream

| PR | Adds | Database change | Turn it on |
|---|---|---|---|
| [#8244](https://github.com/dsx-ai-factory/infra-controller/pull/8244) | The BIOS step waits until the host boots again after this BIOS attempt; an older boot doesn't count. The DPU restart retries start after the first restart delay | No | Always on. The first DPU restart delay is off unless you set `dpu_first_restart_delay` under `[machine_state_controller]` |
| [#9803](https://github.com/dsx-ai-factory/infra-controller/pull/9803) | Scout ships `nerdctl` and unpacks images for its `native` snapshotter, so container validation plugins start | No | Always on |
| [#9804](https://github.com/dsx-ai-factory/infra-controller/pull/9804) | REST registers a validation plugin with its test, and verifies, approves for full host access, enables and disables a test revision | No | Always on, for the Provider Admin role |
| [libredfish#184](https://github.com/dsx-ai-factory/libredfish/pull/184) | Lenovo: skips the boot order change when the pending order already matches | No | Always on |

## Fork only

| PR | Adds | Database change | Turn it on |
|---|---|---|---|
| [#105](https://github.com/loft-sh/vcluster-platform-nico/pull/105) | Site explorer reads each BMC's clock. More than 60 s off, it raises `BmcClockOutOfSync` and turns BMC NTP back on with the site's servers, at most once every 10 minutes. The skew counts only time outside the BMC's Manager read, so a slow BMC response adds nothing to it. The alert has no classification: it blocks no allocation and leaves the host state alone. A DPU BMC that resets its clock after a reboot is still to prove | No | `ntp_servers` in the NICo site config |
| [#108](https://github.com/loft-sh/vcluster-platform-nico/pull/108) | REST machine validation results take a `validationId` query parameter and return that run only, so a machine with a long result history stays readable | No | Always on |
| [#104](https://github.com/loft-sh/vcluster-platform-nico/pull/104) | Power cycles the host once when the DPU OS stays down for 10 minutes after the BFB installer printed its progress and then `Installation finished` on the DPU console. Without both it never does. BlueField-4 is not covered | No | `host_power_cycle_after_install = true` under `[dpf]`, from `v2.4.1-vcluster.exp.1` on. Keep it `false` on this build, which power cycles while the installer still runs |
| [#84](https://github.com/loft-sh/vcluster-platform-nico/pull/84) | Site checks report result format v2: catalog signal IDs, limits with their source and a result per check | No | Always on |

## Merged on upstream main

| PR | Adds | Database change | Turn it on |
|---|---|---|---|
| [#7777](https://github.com/dsx-ai-factory/infra-controller/pull/7777) | `retainBmcCredentials` on REST expected machines: NICo keeps the BMC password instead of rotating it | Yes. NICo REST adds `expected_machine.retain_bmc_credentials` | `retainBmcCredentials: true` on the expected machine |
| [#8400](https://github.com/dsx-ai-factory/infra-controller/pull/8400) | GPU frequency from the max clock when `nvidia-smi` deprecates applications clocks | No | Always on |
| [#8953](https://github.com/dsx-ai-factory/infra-controller/pull/8953) | Waits instead of restarting the host when the BMC is busy during BIOS setup | No | Always on |
| [#8955](https://github.com/dsx-ai-factory/infra-controller/pull/8955) | Restarts the host for a BIOS change in its own step, so it restarts once | No | Always on |
| [#8960](https://github.com/dsx-ai-factory/infra-controller/pull/8960) | Drops the distrusted emSign roots from the REST images | No | Always on |
| [#8963](https://github.com/dsx-ai-factory/infra-controller/pull/8963) | Checks a host's BIOS and boot order again when its maintenance ends, before it can be allocated | No | `maintenance_end_boot_config_recheck_enabled = true` in `nico.yaml` |
| [#9188](https://github.com/dsx-ai-factory/infra-controller/pull/9188) | NICo logs in to Vault on a Kubernetes auth mount other than `kubernetes` | No | `VAULT_KUBERNETES_AUTH_MOUNT` on `nico-api` |
| [#9257](https://github.com/dsx-ai-factory/infra-controller/pull/9257) | Full-lockdown recovery also covers Lenovo ThinkSystem SR680a V3. A `Ready` host with partial lockdown at the end of boot configuration gets the full lockdown, a restart and a check before it returns to `Ready` | No | `full_lockdown_recovery_enabled = true` under `[machine_state_controller]` in `nico.yaml` |
| [#9258](https://github.com/dsx-ai-factory/infra-controller/pull/9258) | A host firmware run that finds no firmware config for the host locks the host down again before it returns | No | Always on |
| [#9705](https://github.com/dsx-ai-factory/infra-controller/pull/9705) | A full-host validation plugin can be approved before verification, and an on-demand run with `--run-unverified-tests` can pick a disabled revision | No | Always on |

## Database

A database change is one-way. A NICo REST column stays after a downgrade. A NICo Core migration stops any build that doesn't ship it from migrating the database.

This build ships the NICo Core migrations of `v2.4.0` and no others.

Every NICo Core database that ran an earlier vcluster build deletes row 20261108004831 from `_sqlx_migrations` before it rolls to this build:

```sql
DELETE FROM _sqlx_migrations WHERE version = 20261108004831;
```

That row is the Lenovo SR680a V3 validation test migration, which this build drops. With the row in place, `nico-api` stops at startup with `VersionMissing(20261108004831)`.

Our builds on NICo `v2.4.0-rc.1` shipped NICo Core migrations 20261026003843, 20261026040000 and 20261102120000. A site that applied them removes those rows too.

## DPF

NICo `v2.4.0` targets DPF `v30.0.0` ([#9434](https://github.com/dsx-ai-factory/infra-controller/pull/9434)). `versions.yaml` pins the DPF operator at `v30.0.0`. A site that keeps DPF `v26.4.0` runs a mix NICo `v2.4.0` doesn't support.

DPF `v30.0.0` requires `deploymentMode` in the DPFOperatorConfig. The `dpf-config` chart sets `zero-trust`, the mode for Redfish provisioning. It can't change once set.

`v2.4.0` also moves the DPU BFB, HBN and DTS defaults. See [BFB, HBN and DTS versions](dpu-management.md#bfb-hbn-and-dts-versions).

To move a running DPU site, follow [Upgrade a DPU site to NICo 2.4.0 and DPF v30.0.0](upgrade-2.4.0.md).

## vCluster Platform

The global Platform and each site's agent run `ghcr.io/loft-sh/vcluster-platform-experimental:5.0.0-rc.1-next.exp.57` on the stock `5.0.0-rc.1` chart. Both are in `versions.yaml`. For the stock build, set `image` to `ghcr.io/loft-sh/vcluster-platform:5.0.0-rc.1` and run the generator.
