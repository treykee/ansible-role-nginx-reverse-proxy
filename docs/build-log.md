# Build log

## 2026-12-13 — Initial role

Built to serve a self-hosted UniFi OS Server console on 443 with a real
certificate, the way Home Assistant's NGINX add-on fronts Home Assistant,
written to front any HTTP(S) service.

### Decisions

- **Own file per site, prefixed.** Everything the role writes starts with
  `reverse-proxy-`, so sites dropped from `nginx_reverse_proxy_sites` can be
  found and deleted without touching other files in `conf.d`.
- **TLS settings per server block, not at `http` level.** Debian's
  `nginx.conf` already sets `ssl_protocols` and friends at `http` level, and
  some directives may not be repeated there. Server-level settings override
  cleanly. Only a `map` (uniquely named) lives at `http` level.
- **`http2 on` vs `listen … http2`** chosen from `nginx -v`: the directive
  arrived in 1.25.1 and older releases reject it.
- **IPv6 listeners only where the kernel has IPv6 enabled.** `listen [::]`
  fails hard on hosts with IPv6 disabled, common on small appliances. The
  check reads `net.ipv6.conf.all.disable_ipv6` rather than looking for an
  address, which can appear seconds after boot and made the config flip
  between runs.
- **Port-conflict preflight.** `ss -tlnp` names whoever holds a needed port.
  Motivating case: UniFi OS Server can bind 443 for its own HTTPS redirect.
- **Placeholder certificates valid for one day.** nginx refuses to start
  without its certificate files, but HTTP-01 needs nginx running first. A
  one-day self-signed certificate breaks the cycle, and its short life means
  an ACME client using `remaining_days` replaces it on its first run. An
  existing key is never regenerated (`regenerate: never`).
- **Upstream TLS verification off by default**, since the common case is a
  loopback backend with a self-signed certificate; SNI is only sent when
  verifying.
- **`nginx -t` before reload**, so a bad template fails the run while the old
  configuration keeps serving.
- **No backslashes inside Jinja** (ansible-core 2.16 doubles them);
  `tests/validate_role.py` enforces it.

### Verified

Molecule runs a real request path in containers: a Python backend on
`127.0.0.1:8081`, the proxy on 80/443 with a placeholder certificate, HTTPS
content and HSTS through the proxy, the HTTP redirect with path and query, and
an HTTP-01 token from the webroot.
