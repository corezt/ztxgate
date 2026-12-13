# ZTXGate Installation Guide

This guide covers installation of the ZTXGate Debian package, first-run configuration with the interactive setup wizard, and removal of ZTXGate from an Ubuntu server.

> **Platform:** This guide assumes a 64-bit Ubuntu host and an `amd64` package. The current ZTXGate deployment baseline is Ubuntu 26.04 LTS. Use the package build supplied for your release.

## 1. Install the Debian Package

### 1.1 Prepare the server

Before installing ZTXGate:

- Provision a supported Ubuntu server with administrative (`sudo`) access.
- Assign a stable public IP address or DNS name to the server. For production deployments, use a public fully qualified domain name (FQDN) that resolves to the server.
- Ensure you have the ZTXGate `.deb` package and the license file supplied for the deployment.
- Review the network and firewall requirements in [Section 2.4](#24-network-and-firewall-configuration).

### 1.2 Install the package

Copy the package to the server. From the directory containing the package, update the package index and install the local Debian package:

```bash
sudo apt update
sudo apt install ./ztxgate_<version>_amd64.deb
```

Replace `<version>` with the version in the supplied package filename. Using `apt install` with the local `.deb` allows APT to resolve and install package dependencies.

Confirm the package is registered with the Debian package manager:

```bash
dpkg-query -W -f='${Package} ${Version}\n' ztxgate
```

The package installation and the first-run configuration are separate operations. Continue with the setup wizard in Section 2 before treating the gateway as ready for service.

## 2. Configure ZTXGate Using the Setup Script

### 2.1 Prepare the license and launch the wizard

The setup wizard requires a valid ZTXGate license before it makes configuration changes. It checks for a license in the following order:

1. `/etc/ztx-gateway/license/license.ztx`
2. `ztx-license.ztx` or `license.ztx` in the current working directory
3. `/tmp/ztx-license.ztx` or `/tmp/license.ztx`

When a license is found outside the canonical location, the wizard copies it to `/etc/ztx-gateway/license/license.ztx`. The original source file is left in place. The installed copy is owned by `root`, belongs to the `ztx-gateway` group, and is assigned restrictive permissions.

Place the supplied license in one of the supported locations, then run the wizard as root:

```bash
sudo ztx-setup.sh
```

The wizard will abort before starting setup if it cannot find a license. Resolve the license location and run the command again.

### 2.2 Choose where setup should start

At each launch, the wizard displays the complete list of setup steps and asks where to begin.

- **New installation:** accept the default, which starts at Step 1.
- **Interrupted installation:** accept the suggested resume step to continue from the saved progress point.
- **Existing installation:** the wizard normally defaults to `q` (quit). Select a specific step only when you intend to re-run that part of setup.

Starting again from Step 1 can overwrite existing configuration. Regenerating the WireGuard private key will require existing devices to be re-enrolled. Do not skip earlier steps unless their configuration and output files already exist; later steps assume those outputs are present.

### 2.3 Complete the interactive setup

The wizard contains the following steps. Prompts may vary slightly by package version.

#### Step 1 — Network configuration

Provide the network details for this gateway:

- **Public IP family:** select IPv4-only or dual-stack for the public-facing enrollment service. Dual-stack requires working IPv6 on the server's public interface.
- **Enrollment TLS termination:** select native GnuTLS HTTPS on the gateway (default) or HAProxy HTTPS frontend (hybrid PQ TLS). The latter requires installing and setting up HAProxy after setup is complete, using a provided script.
- **WireGuard endpoint:** enter the public IP address or DNS hostname that enrolled devices will use to reach the gateway.
- **WireGuard listen port:** the default is UDP `51820`. Change it only if your network design requires a different port.
- **Expected device count:** enter the expected number of enrolled devices (WireGuard peers), not the number of users. The wizard calculates a suitable tunnel subnet size.
- **Tunnel subnet and gateway IP:** accept the suggested values or provide an address range that does not conflict with the networks used by your organization or its clients.
- **Upstream DNS server:** specify the resolver that the gateway should use for upstream DNS queries.
- **Public hostname:** enter the FQDN used for the public enrollment service and, where configured, SCIM. For production, use a DNS name that resolves to this server.

Review the endpoint, subnet, gateway IP, and listen port carefully. These values are written into the gateway configuration and are used when devices are enrolled.

#### Step 2 — Generate WireGuard keys

The wizard generates the gateway's WireGuard private key and displays its public key. If a private key already exists, the wizard asks whether it should be regenerated.

Keep the existing key unless key rotation is intentional. Regeneration changes the gateway's WireGuard identity and requires enrolled devices to receive updated peer configurations.

#### Step 3 — Gateway configuration and certificates

The wizard creates the gateway configuration and provisions certificates for the internal and public-facing portals.

**Internal portal certificate authority**

Choose one of the following:

- **Self-managed CA:** the wizard creates an internal CA and signs the internal portal certificates with it. Import the generated CA certificate into the appropriate client/browser trust stores to avoid certificate warnings when accessing the internal portals.
- **Bring your own intermediate:** provide the PEM certificate and private key for an intermediate CA issued by your organization's root PKI. Clients that already trust the organization's root can then validate the portal certificate chain.

The user portal uses HTTPS by default. Its default tunnel-side address is `https://portal.ztx:8446`.

**Public enrollment certificate**

For a public FQDN, the wizard can request a publicly trusted certificate using ACME DNS-01. You will be asked for an ACME contact email, a supported Lego DNS provider, and the provider credentials or workload-identity details required by that provider. Credential values are entered without terminal echo and stored in a protected credentials file. For the two-stage `acmedns` registration and CNAME process, see [ACME-DNS: two-stage certificate setup](#acme-dns-two-stage-certificate-setup).

Where possible, delegate the `_acme-challenge` DNS name to a separate validation zone using a CNAME, and restrict the DNS API token to the records required for certificate validation. Provider-specific requirements are documented in the [Lego DNS provider documentation](https://go-acme.github.io/lego/dns/).

If you decline public ACME certificate issuance, the wizard can use a certificate signed by the internal CA. This certificate is **not publicly trusted**: external users may see a browser warning, and external identity providers will not accept it for SCIM. If you select public ACME issuance and it fails, setup stops; correct the DNS/provider issue and resume the same setup step rather than continuing with an internal-CA certificate.

#### Step 4 — Admin portal and central management

The wizard generates the admin portal's secrets and TLS certificate, then asks whether the deployment should use central management for over-the-air updates and license renewal.

- **CoreZT managed hub:** use the configured CoreZT hub endpoint and the system trust store.
- **None:** disables central check-ins. This is appropriate for air-gapped or manually maintained deployments; updates must then be applied manually.

The wizard currently identifies the self-hosted hub option as **not implemented**. Do not select it for a production deployment.

The admin portal is configured for tunnel-side access at `https://admin.ztx:8445`. OIDC single sign-on is configured later through the admin portal; it does not require the SCIM listener setup step.

#### Step 5 — Identity federation (optional SCIM listener)

Choose whether to provision a SCIM 2.0 listener for identity-provider user provisioning. The default listener port is TCP `8447`.

This step provisions the listener settings, certificate paths, and firewall rule. It does **not** enable SCIM provisioning itself. After setup, enable it in the admin portal under **Federation → SCIM → SCIM Provisioning** when the identity-provider integration is ready.

SCIM requires a publicly trusted TLS certificate. The public certificate provisioned in Step 3 is shared by the enrollment endpoint and SCIM; an internal-CA certificate is not accepted by external identity providers such as Microsoft Entra ID or Okta.

#### Step 6 — Database initialization

The wizard initializes the gateway database and audit database when they do not already exist. Existing databases are retained; schema initialization is skipped when the gateway database is already present.

#### Step 7 — WireGuard interface

The wizard applies the WireGuard/AppArmor compatibility configuration and creates the `wg0` interface when it does not already exist. If the interface is already present, setup skips its creation.

#### Step 8 — First administrator account

For a new database, enter the first administrator's login ID, display name, email address, and device name. The wizard creates the administrator account and can provision WireGuard credentials for the administrator's device.

If a WireGuard configuration file is generated, it contains a private key. Transfer it to the device over a secure channel, import it into the WireGuard client, and remove the temporary server-side copy after successful transfer.

The wizard displays the initial administrator password in the terminal. Store it securely and use it for the first login. If an administrator already exists, the wizard can retain the account or offer to reset its password.

#### Step 9 — SSH hardening (optional)

The wizard can harden the host's SSH daemon. The proposed settings include a configurable SSH port, disabling root login, preferring public-key authentication, limiting authentication attempts, and disabling selected forwarding features.

Before applying these changes:

- Confirm that public-key SSH access works for an authorized administrator.
- Record the SSH port you intend to use.
- Keep the current SSH session open while testing a second session using the new settings.
- Do not disable password authentication until you have confirmed that a working SSH key is available.

The wizard validates the SSH configuration before reloading the daemon and creates a timestamped backup of the existing configuration.

#### Step 10 — Host firewall (optional)

The wizard can configure a host firewall using nftables. It asks for the public/LAN interface, the SSH port to permit, and optionally an allowed source CIDR for SSH.

The generated rules allow the configured SSH port, the WireGuard UDP port, ZTXBAS UDP `9443`, and the public enrollment TCP port `8444`. If SCIM was provisioned, its selected TCP port is also allowed. Traffic on `wg0` is handled separately by the gateway. Other inbound traffic on the selected public/LAN interface is dropped by the generated rules.

The wizard applies the rules with a timed rollback. Confirm that the server remains reachable before the confirmation period expires; if connectivity is lost, the rules are designed to revert automatically. When persistence is configured, the wizard writes `/etc/nftables.d/ztxgate.conf` and adds an include to `/etc/nftables.conf` for the nftables service.

**Cloud firewall/security group:** configure the cloud provider's network firewall separately. The host firewall configured by the wizard does not automatically create cloud-level ingress rules.

For a standard deployment, review these inbound requirements:

| Service | Protocol / port | Exposure |
|---|---:|---|
| WireGuard gateway | UDP `51820` by default (or the port selected in Step 1) | Public |
| ZTXBAS mobile authenticator | UDP `9443` | Public, where used |
| Enrollment portal | TCP `8444` | Public |
| Admin portal | TCP `8445` | WireGuard tunnel only |
| User portal | TCP `8446` | WireGuard tunnel only |
| SCIM listener | TCP `8447` by default (or the selected port) | Public, only when provisioned |
| Clientless reverse proxy | TCP `443` | Public, only when enabled in Step 13 |
| SSH | The port selected for SSH | Restrict to trusted source addresses where possible |

Do not expose the admin or user portal ports directly to the public Internet. If you select a non-default WireGuard or SCIM port, use that port consistently in host and cloud firewall rules.

#### Step 11 — Start services

The wizard can enable and start the `ztx-gateway` and `ztx-admin` services. If ACME DNS-01 lineages are configured, it also enables the ACME renewal timer.

If you choose not to start the services during setup, start them after configuration is complete:

```bash
sudo systemctl enable --now ztx-gateway.service
sudo systemctl enable --now ztx-admin.service
```

#### Step 12 — Seed the FOTA rollback cache

The wizard attempts to seed the local rollback cache with the Debian package used for this installation. When prompted, provide the path to the original `.deb` package if it is not detected automatically. Retain a copy of the release package in a controlled location for recovery purposes.

#### Step 13 — Clientless HTTPS reverse proxy (optional)

If the installed package includes the clientless component, the wizard offers to enable the clientless HTTPS reverse proxy. This feature requires the `clientless` license entitlement.

When enabling it, provide the parent domain and launcher subdomain, then either request a wildcard certificate through ACME DNS-01 or provide an existing wildcard certificate and private key. The wizard deploys the certificate, writes the clientless environment configuration, opens TCP `443` in the host firewall, and enables the clientless service. For the ACME-DNS bootstrap and retry procedure, see [ACME-DNS: two-stage certificate setup](#acme-dns-two-stage-certificate-setup).

If the package does not include the clientless component, this step is skipped. If the license does not include the `clientless` feature, the service may remain dormant and will not serve the public listener.

#### Step 14 — Backup encryption key

The wizard creates the backup encryption key if one does not already exist. It displays the key in the terminal and stores it at:

```text
/etc/ztx-gateway/backup-encryption.key
```

The file is root-owned with mode `600`. **Copy the key to secure off-server storage immediately.** It is required to decrypt encrypted backups. Do not store it inside a backup or alongside the encrypted backup file. The wizard does not automatically replace an existing valid key on subsequent runs.

#### ACME-DNS: two-stage certificate setup

When you select `acmedns` as the Lego DNS provider, certificate setup normally takes **two runs for each ACME-DNS domain**:

1. **Register and create the DNS delegation.** On the first run, Lego registers an ACME-DNS account and reports the required CNAME target (a generated hostname under `auth.acme-dns.io`). This first attempt cannot issue the certificate until the CNAME exists. Create the exact CNAME shown in the error/output: `_acme-challenge.<domain>` pointing to the generated target. ACME-DNS does not require you to enter a DNS-provider API token.
2. **Resume and issue the certificate.** Allow the CNAME to become visible in public DNS, then run `sudo ztx-setup.sh` again and select the same step (Step 3 for the public enrollment certificate or Step 13 for the clientless wildcard certificate). Lego reuses the saved ACME-DNS registration and proceeds with DNS-01 validation. Before retrying, you can verify the CNAME with `dig +short CNAME _acme-challenge.<domain> @1.1.1.1`.

The two certificate lineages have separate ACME-DNS registrations and usually require **separate CNAME records**, even when both names are in the same DNS zone:

- **Enrollment and SCIM (Step 3):** the public certificate is shared by the enrollment FQDN and the SCIM listener. Create the CNAME for `_acme-challenge.<enrollment-fqdn>`.
- **Clientless (Step 13):** create a separate CNAME for `_acme-challenge.<clientless-parent-domain>`. The clientless certificate covers both the parent name and its wildcard (`<clientless-parent-domain>` and `*.<clientless-parent-domain>`). They use the same challenge owner, so **one CNAME** is required for the parent domain—not a separate CNAME for the wildcard.

The ACME-DNS account registrations are stored in `/var/lib/ztx-acme/acmedns-accounts.json`. Do not delete this file between the first and second runs; it contains the registrations needed for Lego to reuse the generated CNAME targets. If a retry still fails, compare the CNAME returned by public DNS with the exact target shown in the ACME-DNS account/output, and check that the local resolver is not returning an older cached CNAME.

### 2.4 Verify the installation

At completion, the wizard displays the gateway endpoint, portal URLs, certificate status, administrator identity, and key file locations. Record these details in the deployment handover documentation.

The standard portal addresses are:

| Portal | Address | Access path |
|---|---|---|
| Admin portal | `https://admin.ztx:8445` | WireGuard tunnel |
| User portal | `https://portal.ztx:8446` | WireGuard tunnel |
| Enrollment portal | `https://<public-hostname>:8444` | Public |
| Clientless portal | `https://<launcher>.<parent-domain>` | Public; only when enabled |

Connect an administrator device using its WireGuard profile, verify that the admin portal is reachable through the tunnel, and complete the first login. Confirm that the public enrollment endpoint and any optional SCIM or clientless endpoints are reachable only on the intended ports.

Useful service checks:

```bash
sudo systemctl status ztx-gateway.service
sudo systemctl status ztx-admin.service
sudo systemctl status ztx-clientless.service   # only if installed/enabled
sudo journalctl -u ztx-gateway.service -n 100 --no-pager
sudo journalctl -u ztx-admin.service -n 100 --no-pager
```

For a self-managed internal CA, ensure the CA certificate has been distributed to the client trust stores that need to access the internal portals.

## 3. Uninstall ZTXGate

Uninstallation has two separate parts: removing the Debian package and, when required, deleting deployment data and undoing host-level changes. Removing the package alone should not be treated as secure deletion of customer data, certificates, credentials, or firewall configuration.

### 3.1 Prepare for removal

Before uninstalling a production gateway:

1. Schedule a maintenance window and notify users that gateway access will stop.
2. Export or securely retain any required gateway and audit data, customer configuration, and deployment records.
3. Preserve the backup encryption key at `/etc/ztx-gateway/backup-encryption.key` in secure off-server storage if any encrypted backups must remain recoverable. Without this key, those backups cannot be decrypted.
4. Securely retain any license, certificate, private-key, ACME account, and WireGuard material required for migration or audit purposes.
5. Update cloud security groups and external firewalls as appropriate. Remove public DNS records only when the associated services are no longer required.

### 3.2 Stop ZTXGate services and remove the package

Review the installed ZTXGate units first:

```bash
systemctl list-unit-files 'ztx-*'
```

Stop and disable the core services:

```bash
sudo systemctl disable --now ztx-gateway.service ztx-admin.service
```

If the corresponding optional components are installed, stop and disable them as well:

```bash
sudo systemctl disable --now ztx-clientless.service 2>/dev/null || true
sudo systemctl disable --now ztx-acme-renew.timer 2>/dev/null || true
sudo systemctl disable --now ztx-cert-renew.timer 2>/dev/null || true
sudo systemctl disable --now ztx-update-agent.path 2>/dev/null || true
sudo systemctl disable --now ztx-tproxy-route.path 2>/dev/null || true
sudo systemctl disable --now ztx-clientless-license.path 2>/dev/null || true
```

Remove the Debian package:

```bash
sudo apt remove ztxgate
```

Confirm the package is no longer installed:

```bash
if dpkg-query -W -f='${Status}\n' ztxgate 2>/dev/null | grep -q 'install ok installed'; then
  echo 'ztxgate is still installed'
else
  echo 'ztxgate is not installed'
fi
```

The `ztxgate` package name is used by the setup wizard when checking the installed package version. Review the package manager's output for any remaining package-managed files or dependencies. Do not use `apt purge` until you have checked the purge behavior of the specific package release and have secured all required data.

### 3.3 Review and remove retained ZTXGate data (optional)

The setup wizard creates or uses the following locations. Some may contain configuration, credentials, keys, databases, certificates, customer data, or rollback packages:

| Location | Contents / purpose |
|---|---|
| `/etc/ztx-gateway/` | Gateway configuration, license, internal PKI material, WireGuard private key, and backup encryption key |
| `/etc/ztx-admin/` | Admin portal environment configuration and TLS material |
| `/etc/ztx-clientless/` | Clientless configuration and TLS material, if enabled |
| `/etc/ztx-acme/` | ACME lineage configuration and DNS provider credentials, if configured |
| `/var/lib/ztx-gateway/` | Gateway and audit databases, peer configurations, setup state, and update data |
| `/var/lib/ztx-acme/` | ACME account and certificate state, if configured |
| `/var/cache/ztxgate-updates/` | Debian packages retained for FOTA rollback |

Inspect these paths and retain anything required by your retention, recovery, or migration policy. After confirming that all required data has been backed up and that deletion is authorized, remove the residual deployment data:

```bash
sudo rm -rf \
  /etc/ztx-gateway \
  /etc/ztx-admin \
  /etc/ztx-clientless \
  /etc/ztx-acme \
  /var/lib/ztx-gateway \
  /var/lib/ztx-acme \
  /var/cache/ztxgate-updates
```

> **Destructive operation:** This permanently removes the listed configuration, databases, credentials, certificates, WireGuard material, and backup encryption key. Do not run it when you need to retain customer data or decrypt existing backups. Verify each path on the target host before deletion.

### 3.4 Review host-level changes

The setup wizard can modify host configuration outside the Debian package's application files. Review these changes separately; do not assume that removing the package automatically reverses them.

- **nftables:** when host firewall setup was enabled, the wizard writes `/etc/nftables.d/ztxgate.conf`, adds an include to `/etc/nftables.conf`, and creates the `inet ztxgate_host` ruleset. Before removing these rules, ensure another firewall policy protects the host. Remove only the ZTXGate-specific include and configuration after confirming the replacement policy, and remove the active `inet ztxgate_host` table only when it is safe to do so.
- **SSH:** when SSH hardening was enabled, the wizard may create `/etc/ssh/sshd_config.d/99-ztxgate.conf` or edit `/etc/ssh/sshd_config`. Restore the intended SSH configuration only after confirming an alternate working administrative access method. Validate changes with `sudo sshd -t` before reloading SSH.
- **Network and cloud firewall:** remove ZTXGate-specific ingress rules and DNS records only after the associated services have been decommissioned. Confirm that no unrelated workloads depend on shared firewall or DNS configuration.
- **WireGuard:** verify that the ZTXGate `wg0` interface and any provisioned peer configurations are no longer required. Remove remaining interface or peer state through the network-management procedure used by the host.

After these checks, verify that no ZTXGate services remain active and that the host's intended firewall and SSH policies are still in effect.
