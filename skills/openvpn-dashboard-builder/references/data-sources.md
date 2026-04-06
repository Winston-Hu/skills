# OpenVPN Data Sources

Use these existing host-level sources instead of inventing new ones.

## Preferred command integrations

### Connected clients

Preferred source:

```bash
./openvpn-install.sh server status --format json
```

Why:
- already implemented
- easier and safer than parsing everything from scratch
- gives structured connected-client data

If the dashboard is deployed outside the installer repo, call the script by absolute path or make the path configurable.

## Files and directories

- OpenVPN server config:
  - `/etc/openvpn/server/server.conf`
- Status log:
  - `/var/log/openvpn/status.log`
- Management socket:
  - `/var/run/openvpn-server/server.sock`
- CCD directory:
  - `/etc/openvpn/server/ccd/`
- Easy-RSA root:
  - `/etc/openvpn/server/easy-rsa/`
- CA:
  - `/etc/openvpn/server/easy-rsa/pki/ca.crt`
- Issued certs:
  - `/etc/openvpn/server/easy-rsa/pki/issued/`
- Private keys:
  - `/etc/openvpn/server/easy-rsa/pki/private/`

## Client creation

Preferred source if available:

```bash
manual-client-ovpn.sh --client <name> [--ifconfig-push <ip>] [--iroute <network> --iroute-mask <mask>]
```

Expected effects:
- create client cert/key
- write `.ovpn`
- optionally write `/etc/openvpn/server/ccd/<client>`

If this helper is not present in deployment, either:
- deploy it alongside the dashboard, or
- reproduce its exact operational behavior carefully

## Client revoke and disconnect

Prefer existing installer commands when possible:

```bash
openvpn-install.sh client revoke <name>
```

For disconnecting an active client, the management socket is the source of truth. The installer already uses `socat` to issue kill commands. Reuse the same pattern or call the existing installer wrapper if one exists in the deployment environment.

## Client detail model

A useful client detail page should combine:
- client name
- cert presence and status
- cert expiry
- connected/not connected
- real remote address if connected
- VPN IP if connected
- `.ovpn` file path if managed by the dashboard
- CCD content if present
- `ifconfig-push` value if present
- `iroute` values if present

## Operational guidance

- Prefer absolute paths in production integrations
- Surface shell stderr back to the UI in a safe summarized form
- Treat shell integrations as privileged operations and audit them
