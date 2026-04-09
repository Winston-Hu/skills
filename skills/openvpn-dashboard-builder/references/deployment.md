# Deployment Notes

Target deployment:
- repository developed locally under `~/github_repos/openvpn-dashboard`
- deployed on the server under `~/apps/openvpn-dashboard`

## Production expectations

The dashboard should support:
- install dependencies
- build for production
- run as a long-lived service
- restart cleanly
- read local OpenVPN state from the host

## Recommended production shape

- app directory: `~/apps/openvpn-dashboard`
- env file: `~/apps/openvpn-dashboard/.env`
- logs via systemd journal
- reverse proxy optional but recommended for friendly access

## Environment design

At minimum, support environment variables for:
- app port
- session secret
- bootstrap admin username
- bootstrap admin password
- absolute path to `openvpn-install.sh`
- absolute path to `manual-client-ovpn.sh`
- absolute path to `.ovpn` output directory

Even though the current accepted default credentials are:
- `admin`
- `3.1415926Pidashboad`

the app should still support overriding them via env.

## systemd

The repo should eventually include a service file or template equivalent to:
- working directory under `~/apps/openvpn-dashboard`
- production startup command
- restart policy
- environment file loading

## Reverse proxy

If exposing over HTTP(S), support a reverse proxy in front of the app.

Keep the app independent of the proxy choice. Nginx or Caddy are both fine.

For this product shape, prefer:
- app bound to localhost or otherwise shielded from public access
- reverse proxy on `80/443`
- HTTPS for normal use

VPN-only plain HTTP on an IP address is acceptable for debugging, but not a stable long-term target for browser compatibility.

### Recommended real deployment pattern

- dashboard app running under systemd
- app serving on `127.0.0.1:3000`
- Caddy or Nginx on `443`
- a real hostname such as `vpndashboard.example.com`
- VPN-internal DNS override so the hostname resolves to the VPN IP for connected clients
- host firewall allowing:
  - `80/tcp` for ACME validation
  - `443/tcp` only from the VPN subnet
  - `3000/tcp` only from localhost

### Caddy-specific note

If using Caddy + ACME:
- make sure DNS already resolves to the EC2/public IP
- make sure the cloud firewall/security group allows `80/tcp` and `443/tcp`
- make sure host firewall rules do not block ACME validation on `80/tcp`

Successful issuance should be confirmed in logs with a message equivalent to:
- `certificate obtained successfully`

### Internal DNS pattern

If the site must stay VPN-only while keeping a real hostname and valid public certificate:
- public DNS should still resolve the hostname to the public IP
- VPN clients should receive an internal DNS server from OpenVPN
- that internal DNS server should override the hostname to the VPN IP, e.g. `10.188.0.1`

This avoids per-device `hosts` file edits and is the correct long-term enterprise shape.

### Next.js standalone note

If the app is started from `.next/standalone/server.js`, verify that static assets are available under:
- `.next/standalone/.next/static`

If they are missing, browsers will show bare HTML, JS/CSS requests under `/_next/static/...` will 404, and login flows may appear broken even when authentication is working.

## Permissions

The dashboard process will need access to:
- OpenVPN status information
- PKI files needed for client metadata
- `.ovpn` export directory
- privileged management commands

Design carefully so privileged operations are explicit and auditable.

Operationally important details:
- the dashboard process user often cannot read OpenVPN paths by default
- `issued/*.crt` may need to be readable for certificate expiry display
- `ccd/*` must be readable by the OpenVPN daemon itself, not just the dashboard process
- if the OpenVPN daemon runs as `nobody:nogroup`, unreadable `ccd/*` will cause `ifconfig-push` to be ignored and clients will fall back to pool-assigned addresses

If firewall rules are added for VPN-only access, persist them:
- `iptables-persistent` / `netfilter-persistent` on Ubuntu is a straightforward option
- document that rules must be saved after changes

## Release checklist

Before production deployment:
- verify the app can authenticate
- verify it can read live OpenVPN status
- verify it can create a client
- verify it can download/view a generated `.ovpn`
- verify revoke/disconnect works
- verify audit entries are written for all mutating actions
