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

## Permissions

The dashboard process will need access to:
- OpenVPN status information
- PKI files needed for client metadata
- `.ovpn` export directory
- privileged management commands

Design carefully so privileged operations are explicit and auditable.

## Release checklist

Before production deployment:
- verify the app can authenticate
- verify it can read live OpenVPN status
- verify it can create a client
- verify it can download/view a generated `.ovpn`
- verify revoke/disconnect works
- verify audit entries are written for all mutating actions
