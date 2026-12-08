# Changelog

## v3.1.0 — 2026-12-08

### Security & NGINX Fixes

- **NGINX 1.31.10** — Rebuilt custom base image on Debian Trixie with `nginx 1.31.10`, `LuaJIT2` (`v2.1-20261117`), `ngx_devel_kit` (`v0.3.6`), `lua-nginx-module` (`v0.10.32rc8`), `lua-resty-core` (`v0.1.35rc3`), `lua-resty-lrucache` (`v0.15`), and `Node 26`, resolving `nginx2root` HTTP/2 vulnerabilities (**CVE-2026-123007**, **CVE-2026-123633**), `ssl_early_data` DoS (**CVE-2026-132779**), and earlier 2026 NGINX CVEs (**CVE-2026-8711**, **CVE-2026-9256**, **CVE-2026-15176**, **CVE-2026-95101**).
- **Rate Limiting & Anti-Oracle Auth** — Added per-IP/identity rate limiters on `/tokens` and `/tokens/2fa` backed by `X-NPM-Peer-Addr` / `X-NPM-Peer-Secret` (`45-admin-port.sh`), timing-safe dummy password verification, and automatic JWT revocation on password changes.
- **NGINX Config Hardening** — Merged upstream `NginxProxyManager` fixes including `$forward_host` port preservation (`proxy-variables.conf`), isolated asset cache keys, strict host/access-list value validation (`nginx-values.js`), deny-all fallback when an access list fails to load, and stream `reuseport`.

### Upstream Sync (`NginxProxyManager` v2.15.0 – v2.17.1+)

- Merged upstream `NginxProxyManager/nginx-proxy-manager` (`develop` / `v2.17.1+`) while preserving all Better NPM features (LDAP/AD, SSO, 2FA, Uptime Monitor, Live Traffic, Docker Container Selector, Sidebar UI, Docsify docs).
- Added Log Viewer UI (`/logs` and per-host log modal), per-path Access Lists in Proxy Hosts, sortable tables (`@tanstack/react-table` v9), local QR code generation for 2FA, unsaved-changes confirmation (`FormModal`), `NPM_ADMIN_PORT` support, `s6-overlay` `3.2.3.2`, updated Certbot DNS plugins, and new translations (`az`, `et`, `fa`, `pt-br`, `uk`, `zh-tw`).

---

## v3.0.4 — 2026-05-15

### Security

- Custom base image with OpenResty compiled against nginx 1.31.0 (fixes CVE-2026-42945)

---

## v3.0.3 — 2026-05-15

### Security

- **CVE-2026-42945** — Patched critical heap buffer overflow in NGINX `ngx_http_rewrite_module`. Upgraded nginx to 1.31.0 in both production and dev Dockerfiles. Vulnerable versions (< 1.31.0) could allow unauthenticated attackers to crash the worker process or achieve RCE on systems without ASLR.

---

## v3.0.0 — Better NPM

Major rewrite of the LDAP Edition into **Better NPM** with new features, branding, and UI.

### New Features

- **SSO / Trusted Header Authentication** — Auto-login via Authelia, Authentik, Keycloak using `Remote-Email`, `Remote-User`, `Remote-Name`, `Remote-Groups` headers
- **Two-Factor Authentication (2FA)** — TOTP-based 2FA with QR code setup, backup codes, regeneration, and per-user management
- **Multi-LDAP Server Failover** — Configure multiple LDAP servers with priority-based failover for high availability
- **LDAP Avatar Support** — Automatically extract and display `thumbnailPhoto` / `jpegPhoto` from LDAP with MIME type detection
- **Internationalization (i18n)** — Full English and German translations for all UI strings, extensible to more languages
- **Modern Sidebar UI** — Complete UI redesign with vertical sidebar navigation, responsive mobile overlay, and modernized dashboard
- **SSO Admin Emails** — Comma-separated list of email addresses that always receive admin role via SSO
- **SSO Logout Redirect** — Redirect users to SSO provider logout endpoint on NPM logout
- **Connection Status Badge** — Live LDAP connection status with multi-server info in Settings

### Improvements

- Branding updated to "Better NPM" across all frontend, backend, Dockerfile, and documentation
- Gravatar/external avatar dependencies removed — all avatars generated locally (initials SVG) or from LDAP
- Telemetry and external phone-home calls removed
- Version rollover logic: patch 0–99 → minor bumps, minor 0–9 → major bumps
- `camelizeKeys` bug fixed for nested LDAP config objects
- Nginx `proxy_set_header` inheritance fixed for SSO header forwarding
- Auth source tracking (`internal`, `ldap`, `sso`) shown in user list
- Docker image now published to `ghcr.io/snxrcs/better-npm`

### Documentation

- VitePress documentation site with GitHub Pages deployment
- New docs: LDAP Configuration, SSO Setup, 2FA, Multi-LDAP, Environment Variables
- GitHub Actions workflow for automatic docs deployment on push

### CI/CD

- Auto-version bump on push to main with rollover logic
- Multi-arch Docker build (amd64 + arm64) via GitHub Actions
- Automatic GitHub Release creation with changelog
- Docs deployment to GitHub Pages

---

## v2.x — LDAP Edition

Initial LDAP integration fork with three authentication modes, LDAP group mapping, user sync, connection testing, and proxy-level LDAP auth.
