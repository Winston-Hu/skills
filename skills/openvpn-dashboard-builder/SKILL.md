---
name: openvpn-dashboard-builder
description: Build and maintain a production-grade OpenVPN dashboard application in a separate repository, especially when the repo is intended to live under apps/ and provide a modern SaaS-style UI for read-only monitoring plus client management. Use this skill when the task involves OpenVPN dashboard architecture, frontend/backend implementation, integrating with angristan/openvpn-install outputs, client lifecycle operations, audit logging, local account authentication, .ovpn download/view flows, or deployment as a long-running service.
---

# OpenVPN Dashboard Builder

Use this skill when working in the separate `openvpn-dashboard` repository. Do not fold dashboard code into `openvpn-install`; treat the installer repo as an external operational dependency.

## Product Boundary

The dashboard scope is:
- Read-only monitoring of OpenVPN server state
- Client management
- Local account authentication
- Audit logging
- Download, view, and copy `.ovpn` configs

Out of scope unless the user explicitly expands scope:
- Editing global OpenVPN server configuration
- Reinstalling OpenVPN
- Full infrastructure automation

## Required Product Requirements

Build for these fixed requirements unless the user changes them:
- Separate repo, deployed under `~/apps/openvpn-dashboard`
- Modern SaaS-style UI, not a plain sysadmin table page
- Local login with default bootstrap credentials:
  - username: `admin`
  - password: `3.1415926Pidashboad`
- Support:
  - dashboard overview
  - online client list
  - all clients list
  - client detail view
  - create client
  - optional `ifconfig-push`
  - optional `iroute`
  - revoke client
  - disconnect connected client
  - download `.ovpn`
  - view/copy client config
  - audit log of admin actions

## Recommended Stack

Prefer a single TypeScript codebase for long-term maintenance:
- `Next.js` App Router
- React
- Tailwind CSS
- SQLite via Prisma
- NextAuth-style local credential auth or a simple custom session layer backed by SQLite
- Server Actions or route handlers for privileged operations

Why:
- Good long-term maintainability
- One deployable app for frontend + backend
- Easy protected routes, API handlers, file download endpoints, and admin UI
- SQLite is sufficient for local auth + audit log + dashboard metadata

Do not introduce a separate frontend repo and backend repo unless the user asks for that split.

## OpenVPN Data Sources

Read and integrate with the existing OpenVPN host state. Do not recreate PKI logic unless necessary.

Primary sources:
- `openvpn-install.sh server status --format json`
- `/var/log/openvpn/status.log`
- `/var/run/openvpn-server/server.sock`
- `/etc/openvpn/server/server.conf`
- `/etc/openvpn/server/ccd/`
- `/etc/openvpn/server/easy-rsa/pki/issued/`
- `/etc/openvpn/server/easy-rsa/pki/private/`
- `/etc/openvpn/server/easy-rsa/pki/ca.crt`

If available, reuse:
- `manual-client-ovpn.sh`
- `openvpn-install.sh client ...`
- `openvpn-install.sh server status --format json`

Prefer existing operational scripts over re-implementing fragile shell behavior in Node.

Read [references/data-sources.md](references/data-sources.md) when implementing system integration.

## Required UX Areas

Implement these pages or views:
- Login
- Overview dashboard
- Online clients table
- Clients inventory table
- Client detail drawer or detail page
- Create client flow
- Audit log view
- Settings/info page for current OpenVPN environment

The UI should feel like a real SaaS admin panel:
- strong information hierarchy
- clear status colors
- high readability
- polished empty states
- meaningful refresh behavior
- responsive layout for laptop and desktop

Use the `frontend-design` skill if UI work is substantial.

## Backend Behavior

The backend must support:
- authenticated session handling
- listing connected clients
- listing known clients and certificate status
- reading client details from PKI + CCD
- creating clients via shell/script integration
- revoking clients
- disconnecting connected clients
- serving `.ovpn` download responses
- returning config text for view/copy
- writing audit events for all admin actions

Every mutating action should:
1. validate input
2. execute the shell/script step
3. capture stdout/stderr
4. record an audit log row
5. return a clear success/failure result

## Security Rules

- Never expose private keys or raw config downloads to unauthenticated users
- Protect every management page behind login
- Store the default password as a bootstrap value only; prefer hashing in the database on first init
- Allow later override through environment variables
- Add confirmation UI for revoke/disconnect actions
- Avoid writing shell commands through unsafe interpolation; escape arguments defensively
- Treat OpenVPN filesystem permissions as part of the product:
  - the dashboard process may need read access to `status.log`, `issued/*.crt`, and `ccd/`
  - the OpenVPN daemon itself must be able to read `ccd/*`; if `ifconfig-push` appears ignored, check filesystem permissions before changing routing logic
- If host firewall rules are used for VPN-only access, make the deployment include persistence (`iptables-persistent` / `netfilter-persistent` or equivalent), otherwise a reboot may silently remove access restrictions

## Deployment Shape

Target deployment path:
- app code in `~/apps/openvpn-dashboard`

Support:
- production build
- systemd service
- environment file
- optional reverse proxy

Read [references/deployment.md](references/deployment.md) when implementing deployment files.

For real multi-browser use, prefer:
- HTTPS
- a real domain
- reverse proxy via Caddy or Nginx
- VPN-internal DNS override for the dashboard hostname

Do not assume `http://10.188.0.1:3000` is a sufficient long-term deployment shape.
It is acceptable for short debugging, but browsers like Safari may behave inconsistently with HTTP + IP + cookie sessions.

If the hostname should remain VPN-only, prefer:
- public DNS for certificate issuance
- internal DNS override over the VPN so the same hostname resolves to the VPN address for connected clients

Do not default to per-device `hosts` file edits if the user wants a professional long-term deployment.

## Execution Style

When working in this repository:
- prefer autonomous execution over asking for confirmation
- do not pause for approval on routine implementation decisions
- proceed end-to-end unless blocked by a real technical ambiguity, destructive action, or an external permission boundary
- if a reasonable default exists, choose it and continue
- batch related implementation steps together before reporting back
- do not stop after planning if implementation can proceed immediately
- avoid asking "should I continue?" unless there is a real blocker
- prefer making a defensible engineering choice and documenting it afterward

Only ask the user questions when:
- a product decision is genuinely unclear
- a destructive or irreversible action is required
- deployment credentials or external access are missing
- the sandbox or tool policy requires approval

## Suggested Build Order

Implement in this order unless the task requires a different slice:
1. App skeleton, auth, database, protected layout
2. Overview + online clients using read-only data
3. Client inventory + detail pages
4. Create/download/view/copy client flows
5. Revoke/disconnect actions
6. Audit logging
7. Deployment artifacts and hardening

## Validation

Before claiming completion:
- run lint/typecheck/tests if present
- verify auth works
- verify online status data renders from real or fixture data
- verify create client writes audit logs
- verify `.ovpn` download works
- verify revoke/disconnect actions are confirmed and logged
- verify production start instructions are accurate
- if HTTPS is used, verify certificate issuance succeeds against the real hostname
- verify at least one browser path on HTTPS, not only HTTP-over-VPN-IP
- verify the documented firewall model still permits ACME on `80/tcp` while restricting application access on `443/tcp`
- if deploying from Next.js standalone output, verify `/_next/static/...` actually returns `200`; if not, the standalone package is missing copied static assets

## References

- [references/data-sources.md](references/data-sources.md)
- [references/deployment.md](references/deployment.md)
