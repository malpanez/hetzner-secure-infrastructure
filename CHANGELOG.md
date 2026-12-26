# Changelog

All notable changes to this project are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/) · Versioning: [SemVer](https://semver.org/).

## [1.1.0] - 2026-12-26

### Security

- **`cloudflare_origin_ssl`: the shipped Cloudflare origin-pull CA was not Cloudflare's.**
  `files/cloudflare-origin-ca.pem` carried the subject and serial number of the Authenticated
  Origin Pulls CA, but a different key and an invalid self-signature (`openssl verify
  -check_ss_sig` fails; without that flag it passes). The role copied it to every host, but no
  nginx configuration in this repo used it. It is exactly the file `ssl_client_certificate`
  takes: with `ssl_verify_client on`, nginx would reject every request from Cloudflare's edge.
  The file is now the CA Cloudflare publishes (valid to 2029-11-01). Before writing anything to
  the host, the role compares the SHA-256 of the whole file with the new
  `cloudflare_origin_ssl_ca_sha256` and stops on a mismatch. The check carries the `install`
  tag, so `--skip-tags validate` does not bypass it, and a second certificate appended to the
  file changes the hash too.
  **You are affected if** you built a client-certificate check on the old file. Re-run the
  role, then check the deployed `/etc/ssl/cloudflare/cloudflare-origin-ca.pem` before enabling
  `ssl_verify_client`. The CA copy now also notifies `reload nginx`.

### Fixed

- **`fail2ban`: `fail2ban_ignoreip` was split into single characters.** The default was the
  string `"127.0.0.1/8 ::1"` and the template joined it as a list, so `jail.local` read
  `ignoreip = 1 2 7 . 0 . ...` and the whitelist matched no real address. The default is now
  a list; a space-separated string still renders correctly. **You are affected** on every
  release up to 1.0.10 unless you already set a list. Re-run the role and check with
  `fail2ban-client get sshd ignoreip`.
- **`apparmor`: with `apparmor_enforce_mode: true` the fail2ban profile blocked bans and the
  sshd jail's input.** It allows `nft` but not the shell that runs fail2ban's actions, so a ban
  was logged and no firewall rule created; and it has no rule for the journal, so the
  `sshd` jail (`backend = systemd`) never saw a failure. The profile now allows `dash`,
  `sed` and `grep` with `ix` (the nftables actions, Debian's default) and reads the journal and
  `/etc/machine-id`; the `xtables` path uses `@{multiarch}` instead of `x86_64-linux-gnu`.
  Tested on a Debian 13.8 VM with the profile enforced: three failed logins now ban the
  source in nftables, where before the jail counted none and a forced ban never reached
  the firewall. The iptables actions stay unfixed: `/usr/sbin/iptables` resolves to
  `xtables-nft-multi`, so the profile's `Cx -> iptables` never matches.
  **You are affected** only if you enforce that profile (the role defaults to complain mode).
  Re-run the role: it reloads the profile. The role now creates the `local/` stubs before the
  profiles and validates the fail2ban profile with `apparmor_parser` before installing it, so a
  rule in `/etc/apparmor.d/local/usr.bin.fail2ban-server` that conflicts with ours (for example
  `/usr/bin/dash Ux,`) fails the run at that task and leaves the working profile in place.
  **If your local override has exec rules for `dash`, `sed` or `grep`, remove them**, or the role
  fails with the parser's error.

### Changed

- Molecule scenarios of `cloudflare_origin_ssl`, `fail2ban` and `apparmor` pin the Debian 13
  image by digest, and their `verify.yml` now checks behaviour (CA hash and refusal of
  a wrong one, the ignore list as `fail2ban-client` parses it, the profile as `apparmor_parser`
  preprocesses it).

## [1.0.10] - 2026-11-09

### Added

- **`object-storage`: abort incomplete multipart uploads on the backups bucket.** A new
  bucket-wide rule, `abort-multipart`, aborts an unfinished multipart upload and deletes its
  parts after `abort_incomplete_multipart_upload_days` (default `7`, whole days, at least 1).
  Before, an upload cut off mid-way left its parts in the bucket, billed and never expired,
  because no `expire-*` rule matches them. The `CKV_AWS_300` waiver is gone.
  **Your next plan shows one in-place update** of `aws_s3_bucket_lifecycle_configuration.backups`
  (a fourth rule, first in the list); the three retention rules do not change. Expect the
  provider's consistency-wait timeout on that apply even when the PUT lands: check
  `get-bucket-lifecycle-configuration` before re-applying. The rule is declared with
  `prefix = ""`, not `filter {}`, and its id sorts first, so Ceph-based endpoints read it back
  without a phantom diff; the provider prints a deprecation warning for `prefix`.
- `object-storage`: `tofu test` suite (`tests/lifecycle.tftest.hcl`, mocked provider) for the
  rule order, the abort rule and the unchanged retention.

## [1.0.9] - 2026-10-12

### Security

- **`cloudflare-config`: the 1-hour HTML cache rule can serve one user's page to another.
  Exclude session-dependent hosts with the new `html_cache_excluded_hosts`.** The cache
  ruleset is zone-wide, so rule 5 (`/` and `*.html`) matches on every proxied host of the
  zone, and its `override_origin` TTL discards the origin's `Cache-Control: no-store, private`.
  Measured on a live zone that also serves a login-walled site on a subdomain: an anonymous
  request for `/` got `200` with `cf-cache-status: HIT` and another session's personalised
  front page, while the origin answers that same request with a `302` to the login page.
  **You are affected, on every release up to 1.0.8, if any host of your zone renders `/` or a
  `*.html` URL differently per session** (membership site, LMS, account area). Upgrade, list
  those hosts, apply, then purge the edge cache for them. The default is unchanged: nothing
  is excluded until you set the variable.

### Added

- `html_cache_excluded_hosts` (default `[]`) — full lowercase hostnames left out of rule 5,
  e.g. `["members.example.com", "lms.example.com"]`. With the default the rule's expression
  is byte-identical to 1.0.8, so existing consumers see no diff in their plan. Entries are
  validated as plain hostnames (no scheme, port, path, wildcard or uppercase) because they are
  interpolated into the rule expression. Only rule 5 changes: the `/wp-content/`,
  static-extension and `extra_cache_path_prefixes` rules still cache on every host, so a file
  that needs a login must not be served from those paths.

## [1.0.8] - 2026-09-17

### Changed

- **BREAKING — `enable_cloudflare_access` is gone; use `wp_admin_access_emails`.** The old
  boolean created a single Access application, on the apex only, with **no policy attached**.
  An Access application with zero policies denies everyone, so the flag that read like
  "turn on 2FA for admins" actually locked the operators out of their own `/wp-admin`.
  Setting emails is now what creates the gate; an empty list creates nothing.
- **`hotlink_protection` is now a variable (default `"on"`, unchanged behaviour).** Turn it
  off on any site whose `og:image` is shared on social networks. Measured on a live zone with
  it on: `Referer: l.instagram.com` -> 403, `Referer: google.com` -> 403, own site -> 200 —
  every shared link renders its preview without the image.

### Added

- `wp_admin_access_hosts` — one Access application matches ONE host, so a WordPress install
  on a subdomain needs its own entry.
- `wp_admin_access_login_hosts` — opt IN per host to also gate `/wp-login.php`. Leave out any
  host whose users reset passwords: the reset link is `/wp-login.php?action=rp&key=...`,
  Access matches by **path** and has no query-string condition, so gating that path breaks
  every password reset.
- Automatic **Bypass** applications for `admin-ajax.php` and `admin-post.php`. Both live under
  `/wp-admin/` and are used by logged-OUT visitors (WooCommerce carts; any front-end form
  posting to `admin-post.php`). Without them the public site answers a login prompt to
  machines. They are separate applications, not policies, because Cloudflare resolves
  overlapping paths by taking the more specific application.
- `wp_admin_access_break_glass_ips` — a way back in when the identity provider is unreachable.
- `wp_admin_access_session_duration` (default `168h`) — long on purpose: the people behind
  this gate are instructors, not operators.
- `monitoring_access_include_alertmanager` (default `false`) — opt-in gate for
  `alertmanager.<domain>`. Alertmanager has no authentication and, unlike Prometheus, is not
  read-only: its API **silences alerts**. Publishing it ungated hands an attacker the ability
  to mute the alerting and then work unobserved. Never create its DNS record first.

## [1.1.0] - 2026-07-09

### Added

- **New `nginx` role: application-agnostic nginx install + hardening.** Installs and configures
  nginx (official nginx.org repo with distro-package fallback), TLS via Let's Encrypt/Cloudflare
  DNS-01 (disabled by default — most deployments terminate with a Cloudflare Origin CA cert
  instead), and global hardening drop-ins (Cloudflare real-IP trust, rate limiting zones,
  security headers, JSON access logging, a local-only stub_status endpoint) plus reusable
  snippets (SSL params, gzip, static-asset caching) and a systemd startup self-heal drop-in. Zero
  application awareness — vhosts, backend pools, and app-specific cache paths are a consumer
  role's concern. Ships a standalone Molecule scenario and a runnable example
  (`examples/nginx-standalone/`).

## [1.0.4] - 2026-07-04

### Added

- **`cloudflare-config`: two WAF rules that block WordPress user enumeration.**
  Rule 5 blocks author enumeration via `?author=N` (WordPress redirects it to
  `/author/<username>/`, leaking valid usernames for brute-force lists). Rule 6
  blocks anonymous user enumeration via the REST API `/wp-json/wp/v2/users`,
  gated on the `wordpress_logged_in` cookie so logged-in editors (the block
  editor) still work. Both default to enabled. They close the gaps left by the
  existing xmlrpc / wp-config / traversal rules and stop scanners that reach the
  origin *through* Cloudflare — where an origin-side per-IP block only ever sees
  Cloudflare's addresses, not the real client.

## [1.0.3] - 2026-06-14

### Added

- **`cloudflare-config`: new `extra_cache_path_prefixes` variable.** A list of
  URL path prefixes that each get an aggressive 30-day edge-cache rule in the
  `cache_rules` ruleset. Intended for reverse-proxied assets served outside
  `/wp-content/` (e.g. a `/media/` proxy in front of object storage), where the
  default rules don't apply. Cloudflare serves Range requests from the cached
  object, so large media seek/streaming works from the edge. Defaults to `[]`
  (no behavior change for existing consumers). Objects must be within the
  Cloudflare plan's max cacheable size (512 MB on Free/Pro).

## [1.0.2] - 2026-06-12

### Fixed

- **`object-storage`: lifecycle rules are now declared in alphabetical `id`
  order.** Ceph-based S3 endpoints (Hetzner Object Storage and most
  S3-compatibles) return lifecycle rules sorted by rule id regardless of the
  order they were submitted in, and the AWS provider diffs `rule` blocks as an
  ordered list. With any other declaration order every plan after the first
  refresh shows a permanent phantom in-place update swapping the rules —
  applying it never converges, because the endpoint re-sorts on the next read.
  If you consume this module against Hetzner/Ceph, keep any rules you add in
  alphabetical id order too.

## [1.0.1] - 2026-06-12

### Fixed

- **`object-storage`: ignore `transition_default_minimum_object_size` drift.**
  The AWS provider sends this provider-side default on create/update and then
  polls the bucket until the returned lifecycle configuration matches.
  S3-compatible endpoints (Hetzner Object Storage) never echo the attribute
  back, so the consistency wait fails with
  `timeout while waiting for state to become 'true'` (3m) **even though the
  PUT succeeded**, and every later refresh shows a phantom in-place update
  re-adding it. The module now sets
  `lifecycle { ignore_changes = [transition_default_minimum_object_size] }` —
  safe because it defines no transition rules, which makes the attribute
  inert. If a create still times out against such an endpoint, verify with
  `aws s3api get-bucket-lifecycle-configuration` and, if the rules are live,
  `terraform import` (or `tofu import`) the resource instead of re-applying.

## [1.0.0] - 2026-06-11

### Added

- Initial public release: Terraform/OpenTofu modules (`hetzner-server`,
  `cloudflare-config`, `object-storage`), 13 Ansible roles with Molecule
  scenarios, runnable examples, and the full lint/test tooling.

[1.0.2]: https://github.com/malpanez/hetzner-secure-infrastructure/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/malpanez/hetzner-secure-infrastructure/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/malpanez/hetzner-secure-infrastructure/releases/tag/v1.0.0
