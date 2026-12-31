# Changelog

Written for people running the image. The technical detail is in the pull
requests linked from each release on GitHub.

## [1.8.12]

iRedMail 1.8.12. Existing data is used as is: nothing to migrate.

### Security

- iRedAPD 6.8 (the policy service that checks every message) fixes a
  critical SQL injection vulnerability.
- iRedAdmin 2.9 fixes two ways around its login IP allowlist, for those
  who configured one.

### Fixed

- `admin restore` and `admin import-legacy` refuse to run until the first
  start of a new container has finished. Run too early, a restore could stop
  the new container for good, or leave its initial domain next to the
  restored ones. Wait for `healthy`, or just run the command again.
- Greylisting no longer delays mail from a server that the sender's SPF
  record allows through certain IPv4 ranges.

### Changed

- `:1.8.11` stays published but is no longer refreshed; switch to
  `:1.8.12` (or `latest`).

## [1.8.11]

iRedMail 1.8.11. Existing data is used as is: nothing to migrate.

### Security

- Webmail (Roundcube) 1.7.7, which fixes 12 security vulnerabilities
  (https://roundcube.net/news/2026/11/23/security-updates-1.6.22-and-1.7.7).

### Fixed

- Right after a (re)start, the container no longer reports `healthy`
  before sending works: it now also waits for the spam/virus filter, which
  until then made every sent message fail with "451 4.3.0 queue file write
  error". Anything that waits for `healthy` (a deploy, a reverse proxy)
  now gets a server that sends mail.

### Changed

- `:1.8.10` stays published but is no longer refreshed; switch to
  `:1.8.11` (or `latest`).

## [1.8.10]

iRedMail 1.8.10. Existing data is used as is: nothing to migrate.

### Security

- Webmail (Roundcube) 1.7.6, which fixes 17 security vulnerabilities
  (https://roundcube.net/news/2026/11/09/security-updates-1.6.21-and-1.7.6).

### Changed

- The image no longer builds from 1.8.9 (iRedMail's installer refuses to
  run once a newer release exists), so `:1.8.9` stays published but is no
  longer refreshed; switch to `:1.8.10` (or `latest`). From 1.8.10 on, a
  new iRedMail release no longer stops the weekly security refresh of the
  current tag.

## [1.8.9]

iRedMail 1.8.9. Existing data is used as is: nothing to migrate.

### Security

- Webmail (Roundcube) 1.7.5, which fixes 20 security vulnerabilities
  (https://roundcube.net/news/2026/10/19/security-updates-1.6.20-and-1.7.5).

### Changed

- iRedAPD (the policy server) 6.4: accepts more special characters in email
  addresses.
- The image no longer builds from 1.8.8: iRedMail's installer refuses to run
  once a newer release exists. `:1.8.8-2` stays published but is no longer
  refreshed; switch to `:1.8.9` (or `latest`).

## [1.8.8-2]

Same iRedMail 1.8.8, rebuilt with fixes for restarts. If you run `:1.8.8`,
switch to `:1.8.8-2` (or `latest`): the weekly security refresh only
rebuilds the latest release.

### Fixed

- After a restart of the container, logins (IMAP, SMTP, ActiveSync) could be
  refused with "temporary authentication failure" for minutes, up to half an
  hour, since the Debian Dovecot security update of 28 September 2026. The
  mail server now waits for its database before accepting logins.
- After a restart of the container, sending mail from a mail client could be
  refused with "451 queue file write error" until the next restart, because
  the virus and spam filter refused to start. It now starts reliably.
- The weekly rebuild really picks up Debian security updates again: the
  build cache had kept the package-upgrade step from the first build, so
  e.g. PHP 8.4 stayed at a version with a known fix available.

### Added

- Security refreshes under the same tag: the latest release (now `1.8.8-2`,
  and `latest`) is rebuilt weekly with current packages, tested, and
  re-published, so a `docker pull` brings the security updates without
  changing tags. Each build also gets an immutable `<version>-<YYYYMMDD>`
  tag (e.g. `1.8.8-2-20261012`) for pinning.

## [1.8.8]

The last feature release of this image. **For new deployments the
maintainer recommends [Stalwart](https://stalw.art) instead** - see the
README. This release exists so that people who already run this image get a
buildable, tested, current one.

### Changed

- Base image is `debian:13-slim` (was CentOS 7, end-of-life since 2024 and
  no longer buildable); iRedMail is 1.8.8 (was 1.3.1 on `master`, 1.6.1 in
  a side directory). Image published on GHCR and Docker Hub tagged with the iRedMail
  version (`1.8.8`, `latest`) and rebuilt weekly for security updates.
- The container runs without `--privileged`; Fail2ban is gone (host's job);
  ClamAV is **on by default** (`CLAMAV=0` is an explicit opt-out, saving
  about 1 GB RAM) - restores the old `lejmr/iredmail` image's behaviour.
  The container only reports healthy once ClamAV's database has finished
  loading, when it is on.
- Spam is tagged (`X-Spam-Flag: YES`) and filed to the Junk folder, never
  silently discarded; a virus gets a live SMTP `5xx` on the sender's own
  connection, never silently dropped (previously both were silently
  discarded with iRedMail's own defaults).
- Data lives in five named volumes (`/data/mysql`, `/data/vmail`,
  `/data/certs`, `/data/secrets`, `/data/overrides`); the container refuses
  to start if one is not mounted.
- Management is the `admin` command (domains, users, quotas, DKIM records,
  backup, restore, `import-legacy`) plus iRedAdmin.
- `admin import-legacy <dump.sql> <vmail.tar>` moves a `lejmr/iredmail:mysql-1.3*`
  server (the old CentOS 7 image) onto this one in one command: domains,
  users, aliases, quotas and mail all carry over, old passwords work
  unchanged - see the README's "Upgrade" section (row 21).
- Configuration overrides that survive upgrades: `overrides/postfix/main.cf.d/*.cf`
  and `overrides/dovecot/*.conf`.
- Schema migrations run automatically on start (`versions` table).

### Fixed

- Multiple domains on one server, each with its own DKIM key (#92, #50).
- `POSTMASTER_PASSWORD` no longer resets the mailbox password on every
  restart (#47).
- A missing volume mount is refused instead of silently losing data (#84).
- Technical database accounts limited to their own databases (#57).
- Every container gets its own DKIM keys (#17).
- Relay attempts without authentication get a hard `554`, not a temporary
  defer.
- Quotas are enforced for authenticated senders (`552 5.2.2` when over).
- Backups contain the mail; `backup`/`restore` exit codes are correct.
- Only 25, 465, 587, 993, 443 (+80) are reachable from the network.
- SpamAssassin's Bayes database and other state persist across restarts (#86).
- Every acceptance row is required in CI, and a skipped row is a failure -
  nmap and Trivy (rows 16, 15) now run from their own containers so neither
  the row nor its result ever depends on what is installed on the runner.

### Known limitations (not planned)

- Image size ≈ 2 GB.
- amd64 only (SOGo has no arm64 build).
- No OAuth2, no LDAP, no Kubernetes manifests.

## Older

`mysql-1.3.1` (2020) and the unreleased `Update to 1.6.1` directory (2022)
were CentOS 7 / Rocky 8 based; see git history.
