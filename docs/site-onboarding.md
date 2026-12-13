# Adding a site

1. Install the site with `siteId` empty. The site agent restarts until step 2.
2. Register it, with a token the Platform signs:
   ```bash
   kubectl --context <global> -n nico-rest port-forward svc/nico-rest-api 8388
   ```
   ```bash
   NICO_TOKEN=$(scripts/platform-token.sh --context <global> --platform-host platform.example.com --org <nicoOrg>) \
   scripts/register-site.sh --global-context <global> --site-context <site> --org <nicoOrg> \
     --name <site> --rest-url http://localhost:8388 \
     --creds-url https://site-manager.example.com:8100/v1/sitecreds
   ```
3. Put the printed site ID in the site's `settings.yaml`.
4. Connect the site cluster to the Platform. The site's Platform agent restarts until you do.
   ```bash
   scripts/connect-site.sh --global-context <global> --site-context <site> --name <site>
   ```
5. Add the site to the global `nico-provider.yaml` override, with its node types. Instance type IDs come from `GET /v2/org/<org>/nico/instance/type?siteId=<id>`. For network environments, also set `siteIPBlockID`: the site's parent IP block in NICo REST (`POST /v2/org/<org>/nico/ipblock`), which the Platform carves each tenant's addresses from.
6. For a DPU site, add it to the global `dpu-cluster.yaml` override. See [dpu-management.md](dpu-management.md).
7. Optional: register its machines from NetBox. See [netbox.md](netbox.md).
8. Optional: serial consoles from the Platform, through the site's `nico-ssh-console-rs`.
   1. Turn on the site's serial console in NICo REST: `PATCH /v2/org/<org>/nico/site/<id>` with `isSerialConsoleEnabled: true` and `serialConsoleHostname`, a name the Platform reaches on port 22. When the Platform runs in the site's cluster, that can be `nico-ssh-console-rs.nico-system.svc.cluster.local`. The Platform opens no console for a site whose serial console is off.
   2. Set the site's `sshConsole` in `nico-provider.yaml`: `hostKey`, the console's SSH host key in `authorized_keys` format (`ssh_host_ed25519_key_pub` of the site's `ssh-host-key` Secret), and `role`, a name of your choice. Add `address` only when the Platform reaches the console under another name than `serialConsoleHostname`. The chart then renders the provider with `endpoints.api` in place of the deprecated `endpoint`.
   3. Once that syncs, the NodeProvider's `status.nico.sshConsole.userCAFingerprint` names the CA the Platform signs its certificates with. In the site's `nico.yaml` override, set `nico-ssh-console-rs.sshConsole.opensshCertificateCaFingerprints` to it and `adminCertificateRole` to the same role, then restart `nico-ssh-console-rs`: it reads its config only when it starts.

Don't add a second issuer for the provider org in `nico-rest.yaml`. That reserves the org name and the Platform can no longer use it.

Removing a node type deletes its claims. Only remove one nobody uses.
