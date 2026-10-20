# Remote access and API

MystTiq's management API is separate from Palworld's REST/RCON interfaces. Its default endpoint is `http://127.0.0.1:8213`. That loopback configuration is local-only and has authentication/TLS disabled by default.

## Enroll a remote service

Non-loopback binding requires a literal IP address, authentication and TLS. Prepare the service configuration first and protect the secret files. The following Linux example uses documentation address `192.0.2.10`; replace it with the host's real bind address and replace the DNS name with one clients actually use:

```bash
sudo ./mysttiq-server api-token-create --token-file /etc/mysttiq/secrets/api-token
sudo ./mysttiq-server api-tls-create --bind-address 192.0.2.10 --dns-name your-server.example --certificate-file /etc/mysttiq/certs/mysttiq.pfx --certificate-password-file /etc/mysttiq/secrets/certificate-password
sudo ./mysttiq-server api-remote-enable --config /etc/mysttiq/mysttiq.json --bind-address 192.0.2.10 --api-port 8213 --token-file /etc/mysttiq/secrets/api-token --certificate-file /etc/mysttiq/certs/mysttiq.pfx --certificate-password-file /etc/mysttiq/secrets/certificate-password
```

The certificate command creates a **self-signed** certificate. Give the non-root service account access to the protected files; do not solve access failures by making secrets world-readable. Restart the running service after enrollment so its listener uses the new configuration. Firewall access is a separate administrator decision; Linux enrollment does not silently open ports.

For normal trusted HTTPS clients, provision a certificate with a trusted chain and correct host names. For the desktop's pinned-certificate workflow, verify the expected fingerprint independently before accepting it. Do not make certificate-validation bypass a permanent connection setting.

To return the configuration to loopback:

```bash
sudo ./mysttiq-server api-remote-disable --config /etc/mysttiq/mysttiq.json
```

Restart the service and review any firewall rule you previously added.

## Desktop connection and accounts

Add a remote connection pointing to `https://<host>:<port>`. Use the shared owner token for initial authorized setup or an existing named account/scoped token, then grant team members only the access they need. Accounts are managed by an Owner through the Security page. See [Security](Security) for roles and storage behavior.

## Read-only browser view

Open `https://<host>:<port>/web` and sign in with an existing MystTiq account. Authentication must be enabled; browser sign-in is refused when it is off. The initial static page contains no server data or token.

The browser shows server status, players and backups. Its session is enforced as read-only by the service, even if the account is an Owner. It cannot start/stop a server, restore a world, or change settings. The browser must trust the certificate; desktop certificate pinning does not automatically establish browser trust.

## API structure

| Route | Meaning |
| --- | --- |
| `GET /healthz` | Service health/version; not proof of game readiness |
| `GET /api/v1/service` | Management service status |
| `GET /api/v1/servers` | Fleet profiles |
| `GET /api/v1/servers/{id}/status` | Selected server lifecycle state |
| `POST /api/v1/servers/{id}/server/start` | Start the selected server |
| `POST /api/v1/servers/{id}/server/stop` | Stop the selected server |
| `POST /api/v1/servers/{id}/server/restart` | Restart the selected server |
| `POST /api/v1/auth/login` | Named-account desktop/API sign-in |
| `POST /api/v1/auth/browser-login` | Read-only browser sign-in |
| `POST /api/v1/auth/logout` | End the session |

The default profile also has legacy `/api/v1/...` aliases. Prefer explicit server IDs in fleet tooling. Authenticated requests use `Authorization: Bearer <token>`; never paste real tokens into shared scripts, issues or shell history. Inspect `LocalManagementApiHost.cs` for exact request/response types before writing an integration; this table is a starting point, not a complete API contract.

Expect missing/invalid authentication to be refused, insufficient roles/scopes to produce forbidden responses, and state/validation errors to prevent unsafe operations. Browser session restrictions apply in addition to ordinary role checks.

## API additions included in v1.1.4.0

The release notes identify server update status, job status and start-update routes (`GET /server/update`, `GET /server/update/job`, `POST /server/update`, relative to the server API route prefix). The update action requires Admin access and is executed by the service. Check the current source contract before integrating; the read-only browser session cannot become an administration client through these routes.

Stopped-server status includes `lastStopReason` and `lastStopAt`. Stop, force-stop and restart requests can include a `reason` query parameter; activity records include the caller. Process status entries now include parent-process information.


Source for these additions: [v1.1.4.0 release notes](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.1.4.0) and [v1.1.2.0 notes](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/454557685deede82b21cc9a3e51f7ce6f0785595/v1.1.2.0.md), reviewed October 20, 2026. Earlier sections retain the baselines below.

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [src/MystTiq.HeadlessHost/Program.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/Program.cs)
- [src/MystTiq.HeadlessHost/LocalManagementApiHost.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/LocalManagementApiHost.cs)
- [src/MystTiq.HeadlessHost/BrowserView.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/BrowserView.cs)
- [SECURITY.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/SECURITY.md)
