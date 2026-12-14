# Ansible Role: nginx reverse proxy

Puts nginx in front of HTTP(S) services as a TLS-terminating reverse proxy —
the pattern Home Assistant's NGINX add-on uses, for anything.

- **One server block per site**, from a list. Sites removed from the list have
  their configuration removed too; nothing else in the nginx include directory
  is touched.
- **Websockets** on by default, **HTTP → HTTPS redirect**, Mozilla
  "intermediate" TLS settings, optional HSTS, and `X-Forwarded-*` headers.
- **ACME HTTP-01 webroot** served on port 80, so
  [treykee.acme_certificate](https://github.com/treykee/ansible-role-acme-certificate)
  (or any ACME client) can issue certificates for the sites.
- **Placeholder certificates.** If a site's certificate does not exist yet, a
  one-day self-signed certificate lets nginx start; an ACME client sees it as
  due and replaces it.
- **Port-conflict preflight.** If something other than nginx already listens
  on a port a site needs, the role stops and names it.
- **Validated before reload** with `nginx -t`.
- **Firewall and SELinux**: opens the site ports in firewalld or ufw, and sets
  `httpd_can_network_connect` so nginx may reach upstreams.

## Requirements

Debian, Ubuntu, RHEL and its rebuilds, Fedora or Alpine. Collections, pinned
to majors that still support ansible-core 2.16:

```yaml
collections:
  - name: ansible.posix
    version: ">=1.5.0,<3.0.0"
  - name: community.crypto
    version: ">=2.18.0,<3.0.0"
  - name: community.general
    version: ">=9.0.0,<12.0.0"
```

## Role Variables

All defaults are documented in `defaults/main.yml`. A site needs five keys:

```yaml
nginx_reverse_proxy_sites:
  - name: console
    server_names:
      - console.example.com
    upstream: https://127.0.0.1:11443
    certificate: /etc/ssl/acme/console/fullchain.pem
    certificate_key: /etc/ssl/acme/console/privkey.pem
```

Optional per-site keys, each defaulting to the role-wide variable
`nginx_reverse_proxy_<key>`:

| Key | Default | Notes |
| --- | --- | --- |
| `https_port` | `443` | |
| `http_port` | `80` | `null` turns off port 80 (no redirect, no HTTP-01) |
| `websockets` | `true` | |
| `client_max_body_size` | `100m` | |
| `proxy_read_timeout` | `1h` | Also the send timeout; long for websockets |
| `upstream_tls_verify` | `false` | Turn on for upstreams not on loopback |
| `upstream_tls_trusted_certificate` | `""` | CA bundle for the above |
| `hsts_max_age` | `0` | Seconds; `0` sends no header |
| `acme_webroot` | `/var/www/acme-challenge` | `""` disables the HTTP-01 location |
| `proxy_set_headers` | `{}` | Extra headers; quote values with spaces |
| `extra_config` | `""` | Raw directives appended to the HTTPS server block |

Role-wide switches:

```yaml
nginx_reverse_proxy_ssl_protocols: [TLSv1.2, TLSv1.3]
nginx_reverse_proxy_ssl_ciphers: [...]            # Mozilla intermediate
nginx_reverse_proxy_placeholder_certificates: true
nginx_reverse_proxy_check_port_conflicts: true
nginx_reverse_proxy_remove_default_site: true
nginx_reverse_proxy_manage_firewall: true
nginx_reverse_proxy_firewalld_zone: public
nginx_reverse_proxy_manage_selinux: true
nginx_reverse_proxy_ipv6: null                    # null: follow the kernel's IPv6 setting
nginx_reverse_proxy_server_tokens: false
```

### Compatibility notes

- `http2 on;` is used on nginx 1.25.1 and later, `listen … http2` before that
  (Ubuntu 24.04, EL 9 and Debian 12 ship older nginx).
- `listen [::]` is only written when IPv6 is enabled in the kernel, because
  nginx refuses to start where it is disabled.
- Distributions differ in where `server` blocks go; the role uses
  `/etc/nginx/conf.d` (Debian family, EL, Fedora) or `/etc/nginx/http.d`
  (Alpine).

## Dependencies

None. Pair it with `treykee.acme_certificate` for certificates.

## Example Playbook

A UniFi OS Server console on 443 with a ZeroSSL certificate obtained through
Cloudflare DNS:

```yaml
- hosts: unifi
  vars_files:
    - secrets.vault.yml
  vars:
    console_name: unifi.example.com
    acme_certificate_terms_agreed: true
    acme_certificate_account_email: admin@example.com
    acme_certificate_certificates:
      - name: unifi
        domains: ["{{ console_name }}"]
        reload_services: [nginx]
    nginx_reverse_proxy_sites:
      - name: unifi
        server_names: ["{{ console_name }}"]
        upstream: https://127.0.0.1:11443
        certificate: /etc/ssl/acme/unifi/fullchain.pem
        certificate_key: /etc/ssl/acme/unifi/privkey.pem
  roles:
    - treykee.nginx_reverse_proxy
    - treykee.acme_certificate
```

nginx runs first so the site exists (on a placeholder certificate) before the
ACME role issues the real one and reloads nginx.

## Development

```console
make converge    # one Debian 13 container: backend, proxy, role
make verify      # HTTPS through the proxy, redirect, HTTP-01 webroot
make test        # full sequence, single container
make test-all    # Debian 13, Ubuntu 24.04, Rocky 9, Fedora 42
make lint
make check
```

The Molecule `prepare` step starts a small HTTP backend on `127.0.0.1:8081`;
`verify` fetches it through the proxy over HTTPS, follows the redirect from
HTTP, and reads a token from the ACME webroot.

## License

MIT

## Author Information

This role was created in 2026 by [Trey Keenon](https://www.treykee.me/).
