# ansible-roles

Shared, environment-agnostic Ansible role library. All environment-specific values
(hostnames, VIPs, domains, secrets, CA certificates, user lists) live in each
consuming control repo's `group_vars`/`host_vars`/`vault`/`files`, **not** here.

Self-authored roles are **not** published to Ansible Galaxy — they are consumed
directly from Git. Public Galaxy roles/collections may still be pulled normally.

## Consuming this library

Each control repo pulls roles at runtime into a gitignored directory via its own
`requirements.yml`:

```yaml
# requirements.yml (in a control repo)
roles:
  - src: https://<git-host>/ansible-roles.git
    scm: git
    version: main          # pin a tag/sha for reproducible runs
```

```bash
ansible-galaxy install -r requirements.yml -p roles/   # roles/ is gitignored
```

Collections baseline (standardized on the newer set — see migration notes):

```yaml
collections:
  - name: community.docker      # >=5.0.0,<6.0.0
  - name: community.general     # >=12.0.0,<13.0.0
  - name: ansible.posix         # >=2.0.0,<3.0.0
```

## Standards & conventions

Role code in this library follows two short docs:

- [`docs/CONVENTIONS.md`](docs/CONVENTIONS.md) — mechanical line-by-line rules
  (FQCN, lowercase task names, `true`/`false`, quoted file modes, `loop` over
  `with_items`, `role__` registered-var prefixes, documented defaults).
- [`docs/STANDARDS.md`](docs/STANDARDS.md) — role structure (namespacing, variable
  ownership / interface vars, role siloing, lifecycle, multi-distro).

In short: provisioning is idempotent and never upgrades in place (upgrades live in
out-of-band `update.yml` files reached via a control-repo operations playbook), and
every value a role reads has a documented default in its `defaults/main.yml`. The
whole library passes `ansible-lint` at the **production** profile.

---

## Baseline roles

These provide the shared host baseline; control repos typically run
`base` → `custom_ca` (gated) → `accounts` → `docker` (on container hosts) ahead of
service roles.

### `base` — OS baseline
Apt sources (multi-distro, DietPi-aware, deb822 on Debian 13+), sshd hardening
(ed25519 host key, no password auth, no root login), timezone, hostname, and
`/etc/hosts`. Cache-only — never upgrades in place.

| Variable | Example value | Notes |
|---|---|---|
| `base_extra_packages` | `[]` | Packages to install on every host; callers append. |
| `base_timezone` | `America/New_York` | Set in the control repo. The role defaults to `UTC` when omitted. |
| `base_manage_timesyncd` | `true` | Containers automatically skip clock management. Set to `false` on hosts using another NTP client. |
| `base_ntp_servers` | `[]` | Server names or addresses. An empty list restores distro defaults. |

On systemd hosts without an NTP client, base corrects clock skew over five
minutes using the controller's clock before refreshing apt. Keep the controller
synchronized. Base then enables systemd-timesyncd and waits about 30 seconds
for synchronization. Provisioning fails if the clock remains unsynchronized.

### `accounts` — login accounts, sudo, keys, root
Unified list-driven account model (a single primary user is a list of one).
Manages users, the passwordless-sudo admin group, authorized keys, `.hushlogin`,
and the root account.

| Variable | Default | Notes |
|---|---|---|
| `accounts_users` | `[]` | List of `{name, shell?, sudo?, ssh_keys?, hushlogin?}`. |
| `accounts_default_shell` | `/bin/bash` | Applied when an entry omits `shell`. |
| `accounts_admin_group` | `admin` | Created only if some user has `sudo: true`. |
| `accounts_root` | `""` | `""` leaves root untouched; `"lock"` locks it; any other value is set as root's crypted password (supply from vault). |

Example:
```yaml
accounts_users:
  - name: ash
    sudo: true
    ssh_keys: ["{{ vault_ash_ssh_key }}"]
    hushlogin: true
accounts_root: "{{ vault_root_password }}"   # or "lock"
```

### `custom_ca` — custom CA trust
Installs a custom CA certificate into the system trust store. The cert is
environment-specific and **lives in the control repo**, not here — supply it as
inline PEM (`custom_ca_cert_content`) or a file path (`custom_ca_cert_src`);
content wins when both are set.

| Variable | Default | Notes |
|---|---|---|
| `custom_ca_enabled` | `true` | Set `false` for hosts that should not trust the CA; the role then no-ops. |
| `custom_ca_cert_content` | `""` | Inline PEM (e.g. `"{{ vault_root_ca }}"`). Takes precedence over `_src`. |
| `custom_ca_cert_src` | `""` | Path to the control repo's CA cert (e.g. `files/custom-ca.crt`). |
| `custom_ca_cert_name` | `custom-ca.crt` | Filename under `/usr/local/share/ca-certificates/`. |

Provide the cert one way or the other; the role asserts at least one is set when
enabled.

### `docker` — Docker engine
Installs Docker CE from Docker's apt repo (deb822 `.sources` + `/etc/apt/keyrings`),
manages `daemon.json`, the data-root, the service, and docker-group membership.

| Variable | Default | Notes |
|---|---|---|
| `docker_users` | `[]` | Users added to the `docker` group. |
| `docker_data_folder` | `/var/lib/docker/` | |
| `docker_data_folder_mode` | `0710` | Mode for the data-root dir. Matches the `0710` dockerd sets on startup, so the dir stays idempotent. |
| `docker_live_restore` | `true` | Containers survive dockerd restarts (engine upgrades ride the fleet-wide apt run). Disable for swarm mode. |
| `docker_apt_ignore_key_error` | `false` | Fail on signing key download errors unless explicitly overridden. |
| `docker_apt_release_channel` | `stable` | |
| `docker_packages` | docker-ce set | |
| `docker_service_state` / `docker_service_enabled` | `started` / `true` | |

### `firewall` — host ufw manager
Host-level ufw facility for internet-facing hosts. The host declares the complete
set of ports it exposes in a single `firewall_rules` list (one source, no cross-scope
merging); the role allows SSH, applies the rules, and default-denies incoming.
Application roles never touch ufw — they just need their ports in the list.

| Variable | Default | Notes |
|---|---|---|
| `firewall_manage` | `true` | Master switch; `false` no-ops the role. |
| `firewall_allow_ssh` | `true` | Allow inbound SSH (OpenSSH profile) before enabling, so a run can't strand SSH. |
| `firewall_rules` | `[]` | `[{port, proto?, from?, comment?, rule?}]` — `proto` defaults `tcp`, `from` any, `rule` allow. |

Example:
```yaml
firewall_rules:
  - { port: "443", proto: tcp, comment: "https" }
  - { port: "51820", proto: udp, comment: "wireguard" }
  - { port: "2376", proto: tcp, from: "10.9.0.0/24", comment: "docker api (tunnel only)" }
```

### `fastfetch` — system info on ssh login
Installs [fastfetch](https://github.com/fastfetch-cli/fastfetch) (distro package
where one exists, GitHub releases `.deb` otherwise) and shows it on interactive
SSH logins via `/etc/profile.d` — chosen over motd because `~/.hushlogin` (see
`accounts`) silences pam_motd but not profile.d. zsh login shells don't read
`/etc/profile.d`, so a managed block in `/etc/zsh/zprofile` sources the same
snippet where zsh is installed. Provisioning installs once and never upgrades;
the deliberate upgrade is `tasks_from: update.yml` (honors the shared
`github_api_*` globals for the release lookup).

| Variable | Default | Notes |
|---|---|---|
| `fastfetch_install_method` | `auto` | `auto` (apt if available, else GitHub `.deb`), `apt`, or `github`. |
| `fastfetch_github_version` | `latest` | Release for the github path; pin like `"2.53.0"` (no `v` prefix). |
| `fastfetch_login_banner` | `true` | Manage `/etc/profile.d/fastfetch.sh`; `false` removes it. |
| `fastfetch_login_zsh` | `true` | Also hook `/etc/zsh/zprofile` where zsh is present. |
| `fastfetch_login_command` | `fastfetch` | Command the login hook runs (add flags/config here). |
| `fastfetch_config` | `""` | Inline jsonc → `/etc/fastfetch/config.jsonc`; empty = unmanaged. |

---

## Service roles

> Variable tables below list the **key / required** inputs; see each role's
> `defaults/main.yml` for the full surface. Vars marked **vault** must come from
> the control repo's encrypted vault.

### `act_runner` — Gitea CI runner
Installs the runner **native** (systemd daemon from the pinned binary, the
default) or as a **container** (`act_runner_install_mode: container` —
`gitea/runner` via docker compose, registered through the image's env-based
auto-registration); the same config interface drives both. Independently,
`act_runner_config_type` (`host`|`container`) selects where CI **jobs** run.
Container install mode needs the `docker` role first. Switch an already-provisioned
host between modes by running the out-of-band `tasks_from: teardown.yml` for the
old mode first (`act_runner_teardown_purge` for a full wipe), then provisioning
the new mode.
Required: `act_runner_gitea_instance_url`, `act_runner_token` (**vault**).
Key: `act_runner_version`, `act_runner_install_mode` (`native`|`container`),
`act_runner_config_type` (`host`|`container`), `act_runner_image`,
`act_runner_compose_dir`, `act_runner_container_networks` (join pre-existing
external docker networks to reach gitea by service name).

Before a native install or upgrade, set `act_runner_sha256` in inventory alongside
`act_runner_version`. Key the map by `act_runner_arch` (for example, `amd64` or
`arm64`). For each version bump, copy the 64-character SHA-256 digest for each
target OS and architecture from the upstream release checksums and commit the
pins with the version. Use separate inventory groups for different operating
systems that share an architecture. The map defaults to empty. Missing or
malformed pins block downloads, and a checksum mismatch leaves the installed
binary untouched. Container deployments and runs that skip the download do
not require pins.

Config ownership: `act_runner_config_owner`/`act_runner_config_group` set who owns
the config dir and `config.yaml` (native) or the compose dir, `config.yaml` and
`compose.yaml` (container). Modes are fixed at `0750` for dirs and `0640` for files.
The defaults are `root` plus the runner's own group (native) or `root:root`
(container), so the runner can read its config but not change it. Both accounts
must already exist (the role creates only `act_runner_user`), and a native
runner must stay able to read `config.yaml`: either it owns the file or the group
is one of its groups. Both are checked up front.
A native runner can start jobs on a daemon other than the host's: point
`act_runner_service_environment` at it (`DOCKER_HOST`), order the unit after it with
`act_runner_service_after`/`act_runner_service_wants`, give the runner user that
daemon's socket group with `act_runner_groups`, and set `act_runner_docker_group: false`
to keep (or take) it out of the host `docker` group.

### `autorestic` — Restic backups
Restic + autorestic with systemd timers and NFS handling (managed on VMs,
assumed-present on LXC). Renders per-host config from `autorestic_services`.
Required: `autorestic_services` (host_vars), `autorestic_restic_password` (**vault**).
Key: `autorestic_nfs_managed`, `autorestic_dest_dir`, `autorestic_schedule`.
A stack whose variables come from a file not named `.env` must set
`compose_env_file` on its entry — compose auto-loads only that one name, so the
stop/start hooks otherwise fail on unset variables.
A service's `volumes:` are resolved under `autorestic_docker_volumes_dir`
(default `/var/lib/docker/volumes`) — the role never reads the docker role's
variables, so a host whose dockerd relocates its data-root must map it in the
consumer: `autorestic_docker_volumes_dir: "{{ docker_data_folder }}/volumes"`.

### `caddy` — reverse proxy / TLS
Caddy, disabled by default. Installs **native** (systemd binary built with xcaddy,
the default) or as a **container** (`caddy_install_mode: container` — the caddy
image via docker compose); the same `caddy_sites` interface drives both, so a
consumer switches modes with one var. Renders sites from `caddy_sites`: each site
reverse-proxies an `upstream`, serves static files from a `root`, **or**
permanently redirects to `redirect_to` (308, path and query kept)
(+ optional `encode`/`headers`), and does ACME, `tls internal`, or
operator-supplied certs via per-site `tls_cert`/`tls_key` (under `caddy_ssl_dir`).
ACME sites pick how they prove domain ownership with `acme_challenge` (see
below); different sites in one deployment can use different challenges.
Container mode needs the `docker` role first and, when any site uses dns-01, an
image with the dns plugin(s): built on the host (`caddy_image_build`) or a
prebuilt `caddy_image` (`caddy_image_has_dns_plugins`); deployments with no dns-01
site run on the stock image.

Switching an already-provisioned host between modes: run the out-of-band
`tasks_from: teardown.yml` for the old mode first (it frees `:80`/`:443`;
`caddy_teardown_purge` for a full wipe), then provision the new mode.
Key: `caddy_enabled`, `caddy_install_mode`, `caddy_sites`
(domain / upstream|root|redirect_to / tls / acme_challenge per entry),
`caddy_dns_challenge_enabled`, `caddy_dns_provider`, `caddy_le_staging`, `caddy_resolvers`,
`caddy_image`, `caddy_image_build`, `caddy_compose_dir`, `caddy_container_networks` (join pre-existing
external docker networks, e.g. to `reverse_proxy server:3000` a sibling stack).

#### Choosing an ACME challenge

`acme_challenge` applies only to sites that get a public certificate over ACME.
Sites with `tls_cert`/`tls_key` or `tls_internal: true` never contact a CA and
ignore it.

| `acme_challenge` | How the CA verifies the domain | Inbound reachability needed | Extra requirements | Wildcards |
| --- | --- | --- | --- | --- |
| `dns-01` | looks up a `_acme-challenge` TXT record that Caddy creates through the DNS provider's API | none | `caddy_dns_challenge_enabled`, provider token, plugin-enabled build/image | yes |
| `http-01` | fetches `http://<domain>/.well-known/acme-challenge/…` | public **:80** reaching Caddy | none | no |
| `auto` | Caddy tries HTTP-01 or TLS-ALPN-01 and falls back to the other on failure | public **:80 or :443** reaching Caddy | for TLS-ALPN-01, :443 must reach Caddy without TLS terminated in front | no |
| *(unset)* | `dns-01` when `caddy_dns_challenge_enabled`, otherwise `auto` | as above | as above | as above |

How they differ:

- **`dns-01`** never needs inbound connections, so it is the only choice for
  wildcard names and for hostnames that resolve publicly but whose host isn't
  reachable from the internet. Every site using it shares the global
  `caddy_dns_provider` and token.
- **`http-01`** uses exactly one, predictable path: plain HTTP on port 80.
  TLS-ALPN-01 is disabled for the site, and DNS-01 is not used even when it is
  enabled for other sites. It works when something in front of Caddy terminates
  TLS on :443 (a proxied CDN record, a TLS-terminating load balancer) as long
  as :80 is forwarded to Caddy. If :80 is blocked, issuance and renewal fail.
- **`auto`** is Caddy's built-in behaviour: HTTP-01 **and** TLS-ALPN-01 are both
  enabled, Caddy picks one and retries with the other on failure.
  TLS-ALPN-01 is a TLS handshake on :443 using
  the `acme-tls/1` protocol, answered by Caddy with a special validation
  certificate, so it only works when that handshake reaches Caddy itself (SNI
  passthrough is fine; TLS termination in front is not). Use it when only one
  of :80/:443 is guaranteed to be open, or as a "just in case" fallback. The
  trade-offs: which challenge ran varies between renewals, and an attempt that
  can't succeed (e.g. TLS-ALPN behind a TLS-terminating proxy) still counts
  toward Let's Encrypt's failed-validation rate limit before Caddy falls back.
  Like `http-01`, it ignores DNS-01 even when that is enabled globally.

Rules of thumb: wildcard or not publicly reachable → `dns-01`; :80 open and
you want predictable validation → `http-01`; unsure which public port will be
open → `auto`.

Port notes: the CA always connects to the standard ports 80/443 on the
domain's public address. In container mode, `caddy_http_port` /
`caddy_https_port` (and any NAT or firewall in between) must route those public
ports to the container for `http-01`/`auto`.

#### dns-01 provider setup

The provider is global; `caddy_dns_token` comes from vault.

| provider | `caddy_dns_plugins` / `caddy_dns_provider` | `caddy_dns_token_env` | `caddy_dns_token` |
| --- | --- | --- | --- |
| Cloudflare | `github.com/caddy-dns/cloudflare` / `cloudflare` | `CLOUDFLARE_API_TOKEN` | API token with Zone → DNS → Edit |
| GoDaddy | `github.com/caddy-dns/godaddy` / `godaddy` | `GODADDY_API_TOKEN` | `<api key>:<api secret>` (production key) |

```yaml
# control repo group_vars, e.g. GoDaddy in container mode
caddy_dns_plugins: [github.com/caddy-dns/godaddy]
caddy_dns_provider: godaddy
caddy_dns_token_env: GODADDY_API_TOKEN
caddy_dns_token: "{{ vault_caddy_dns_token }}"
caddy_image: caddy:2.11.9-alpine
caddy_image_build: true
```

Native mode builds these plugins itself. In container mode, `caddy_image_build: true`
builds the image on the host: xcaddy runs in the matching builder image
(`caddy_image_build_builder`, derived from `caddy_image`'s tag) and the binary is
copied onto `caddy_image`. The stack runs `caddy-dns:<caddy_image tag>-<hash>`,
where the hash covers the rendered Dockerfile, so bumping `caddy_image` or
`caddy_dns_plugins` builds a new image on the next provisioning run and an
unchanged one is never rebuilt. The build fails if `caddy_dns_provider`'s module is
missing from the binary. `tasks_from: update.yml` rebuilds on freshly pulled base
images.

To use an image built elsewhere instead, point `caddy_image` at it and set
`caddy_image_has_dns_plugins: true`; it can be built with, e.g.:

```dockerfile
FROM caddy:2-builder AS builder
RUN xcaddy build --with github.com/caddy-dns/cloudflare --with github.com/caddy-dns/godaddy
FROM caddy:2-alpine
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
```

### `gitea` — self-hosted git host
Compose stack (gitea + its own postgres). **Standalone by default**: reachable
directly on the host, optionally terminating its own TLS (`gitea_tls_enabled`),
no proxy or runner assumed. Front it with the `caddy` role and add CI with the
`act_runner` role by composing them in a **playbook** — the role stays
proxy-agnostic. Self-contained "seed": depends only on `docker`. Config is mostly
first-class `gitea_*` vars (deployments differ freely), with `gitea_extra_config`
(`{section: {KEY: value}}`) as an escape hatch for anything not exposed.
Required (**vault**): `gitea_postgres_password`, `gitea_secret_key`,
`gitea_internal_token`, `gitea_jwt_secret`, `gitea_lfs_jwt_secret`.
Key: `gitea_domain`, `gitea_version`, `gitea_uid`/`gitea_gid`, `gitea_http_bind`,
`gitea_tls_enabled` (+ `gitea_tls_cert`/`_key`), `gitea_postgres_data_dir`
(pg18 → `/var/lib/postgresql`), `gitea_data_bind`/`_volume_opts` (host path or NFS),
`gitea_container_networks` (join pre-existing external docker networks so siblings
reach `server`/`db` by name), `gitea_extra_config`.
Set `gitea_session_lifetime` in seconds to control `SESSION_LIFE_TIME` in
`[session]`. The default is `3600` (one hour).

Other settings are available in [the role defaults](roles/gitea/defaults/main.yml).

- Set `gitea_ssh_enabled: false` to disable Git over SSH and omit its Compose port.
- Set `gitea_reverse_proxy_limit` alongside `gitea_reverse_proxy_trusted_proxies`.
- Use `gitea_repository_default_merge_style` and `gitea_repository_default_trust_model`
  for pull requests and signed commits.
- Configure `gitea_log_mode`, `gitea_log_level`, `gitea_db_log_sql` and
  `gitea_update_checker_enabled` independently.
- With the mailer enabled, set `gitea_mailer_protocol` and optionally enable
  `gitea_register_email_confirm`. `gitea_enable_notify_mail` follows
  `gitea_mailer_enabled` by default. Set it to false to send confirmation
  emails without enabling notification mail.

### `nfs_mount` — NFS client mounts
Mounts a list of NFS shares in the guest and keeps `/etc/fstab` in step. No
credentials — auth is the server-side export rule for this host's IP, so every
export must already exist and be readable (writable, for a rw entry) by this host
before the role runs. Each entry that omits `opts` inherits `nfs_mount_default_opts`,
tuned for a read-mostly share (`ro`, `soft`, `x-systemd.automount`); a read-write
consumer (e.g. a backup target) sets its own `opts` per entry (drop `ro`, prefer
`hard`). Also makes `network-online.target` truthful so `_netdev` ordering actually
holds at boot — it probes the active network manager and fixes the matching gap
(systemd-networkd: enable `systemd-networkd-wait-online`; ifupdown: promote the
default-route interface from `allow-hotplug` to `auto`). Requires gathered facts
for the interface name.

| Variable | Default | Notes |
|---|---|---|
| `nfs_mount_enabled` | `false` | Master switch (caddy pattern); `false` no-ops the role. |
| `nfs_mount_shares` | `[]` | `[{src, path, opts?}]` — `src` is `server:/export/path`, `path` the local mountpoint; `opts` optional (inherits the default below). Falls back to a bare `nfs_mounts` var. |
| `nfs_mount_default_opts` | `_netdev,nofail,noatime,ro,soft,timeo=100,retrans=3,x-systemd.automount` | Applied to any entry without its own `opts`; read-mostly defaults. |
| `nfs_mount_manage_wait_online` | `true` | Fix `network-online.target` for the active network manager so boot-time mounts don't race a dead nic. |

Example:
```yaml
nfs_mount_enabled: true
nfs_mount_shares:
  - { src: "nas.example:/tank/media", path: "/mnt/media" }
  - { src: "nas.example:/tank/backups", path: "/backups", opts: "_netdev,nofail,noatime,hard,x-systemd.automount" }
```

### `openvpn` — OpenVPN server
Routed (`tun`) OpenVPN **server** with a self-contained easy-rsa PKI: issues a CA,
a server cert, and one cert per client, renders the server config, enables
forwarding + NAT, and (with `openvpn_sync_certs`) writes inline `.ovpn` profiles and
fetches them back to the controller. PKI material is generated when absent and
reused when present — supply your own CA/keys via the `openvpn_*_content` vars
(**vault**) to sign under an existing CA. A drop-in for the common
`ansible-role-openvpn` interface: `openvpn_clients` defaults to the unprefixed
`clients` var, so a `clients: [...]` playbook works unchanged.
Key: `openvpn_server_hostname` (address clients dial), `clients` /
`openvpn_clients`, `openvpn_proto`/`openvpn_port`, `openvpn_server_network`/`_netmask`
(+ `openvpn_server_subnet` for the NAT rule), `openvpn_redirect_gateway`,
`openvpn_compression`, `openvpn_sync_certs` (+ `openvpn_fetch_client_configs_dir`),
`openvpn_revoke_these_certs`. NAT masquerade is applied but not reboot-persisted —
pair with `firewall`/netfilter-persistent if it must survive a reboot.

### `rootless_dockerd` — rootless Docker daemon for untrusted containers
A rootless Docker daemon as a system service under its own account, for containers
that should not reach a root daemon (CI jobs): a container's root is that account on
the host and its other ids a subordinate range. Clients connect through
`<rootless_dockerd_runtime_dir>/docker.sock` as members of the account's group; the
daemon does not separate its containers from each other, so a client that must survive
an escape runs as another account. Needs the `docker` role first (apt repo),
`/dev/net/tun` and a uid map covering the range; it checks each and confirms the daemon
came up rootless. The daemon sees `/etc` and `/run` as they were when it started, so a
host path its containers bind-mount belongs elsewhere (e.g. `/var/lib`): one created
under those later stays invisible to them until a restart.
Key: `rootless_dockerd_user`, `rootless_dockerd_runtime_dir`, `rootless_dockerd_service`,
`rootless_dockerd_subid_start`/`_count` (must not overlap another account's range).

### `wireguard` — VPN overlay
`wg-quick` mesh between the play's hosts: every host peers with every other play
host; hosts outside Ansible join via `wireguard_unmanaged_peers`. Auto-generates
a keypair if absent and reuses the deployed key thereafter (key handling `no_log`).
Required: `wireguard_addresses` (per host, host_vars).
Key: `wireguard_interface` (`wg0`), `wireguard_port` (`51820`),
`wireguard_private_key` (optional; supply from **vault** or let it generate),
`wireguard_endpoint` (`""` = client-only host), `wireguard_service_enabled`/`_state`.

---

## License

[MIT](LICENSE).
