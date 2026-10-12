# Headless and Linux

`MystTiq.HeadlessHost` builds the `mysttiq-server` executable. It owns management operations without requiring the desktop. On Windows the packaged binary is `headless\mysttiq-server.exe`; on Linux it is `headless/mysttiq-server` in the desktop package, or the executable in your headless publish directory.

## First inspection

From the directory containing the Linux executable:

```bash
./mysttiq-server --help
./mysttiq-server probe --json
./mysttiq-server config-show --config /path/to/mysttiq.json
./mysttiq-server config-validate --config /path/to/mysttiq.json
./mysttiq-server status --config /path/to/mysttiq.json --json
```

Generate a current configuration as described in [Configuration](Configuration), replace the example path, and make sure the service account can read/write the configured directories. A missing configuration loads built-in defaults; a successful `config-show` alone does not prove your intended file exists.

## Commands implemented in v1.0.6.1

| Command | Function |
| --- | --- |
| `probe` | Platform, paths, processes and port observations |
| `status` | Observed and persisted server lifecycle state |
| `start`, `stop`, `restart` | Direct lifecycle operations |
| `install-plan` | Print the SteamCMD plan; does not install anything |
| `service-status` | Inspect service state |
| `service-install`, `service-uninstall` | Install/enable or stop/remove service integration |
| `service-unit` | Print a proposed Linux systemd unit without installing it |
| `service-run` | Long-running service supervisor |
| `api-run` | Run the management API interactively |
| `config-show`, `config-validate` | Inspect and validate configuration |
| `config-write-default`, `config-migrate` | Generate or migrate persisted configuration |
| `api-token-create`, `api-tls-create` | Create a protected token or self-signed certificate |
| `api-remote-enable`, `api-remote-disable` | Switch secure remote enrollment on or return to loopback |
| `production-doctor` | Produce environment/readiness findings |

Use exact command names. The parser defaults to `status` when it finds no recognized command; there is no general `backup` CLI verb. Backup operations are available through the desktop and API.

## Foreground operation

```bash
./mysttiq-server api-run --config /path/to/mysttiq.json
```

Keep the process running, then connect the desktop to its configured endpoint. Do not start a second service on the same API port or operate two supervisors against the same server.

Direct lifecycle example, after checking the selected profile:

```bash
./mysttiq-server start --config /path/to/mysttiq.json --server-id default
./mysttiq-server status --config /path/to/mysttiq.json --server-id default --json
./mysttiq-server stop --config /path/to/mysttiq.json --server-id default
```

Without `--server-id`, direct commands target the default profile. Supported overrides include `--server-root`, `--steamcmd`, `--backup-root`, `--runtime-root`, `--fleet-root` and `--api-port`. Use one consistent configuration for diagnostics and actual operation.

## Linux systemd deployment

Use a stable executable location, an existing non-root service account, and persistent configuration/data directories. Prepare permissions before enabling automatic startup. From that stable executable directory, inspect the generated unit first:

```bash
./mysttiq-server service-unit --config /etc/mysttiq/mysttiq.json --service-user mysttiq
```

Here `mysttiq` is an example account name; create/configure it for your host or substitute your existing dedicated service account. When paths and permissions are correct:

```bash
sudo ./mysttiq-server service-install --config /etc/mysttiq/mysttiq.json --service-user mysttiq --start-now
systemctl status mysttiq-palworld --no-pager -l
journalctl -u mysttiq-palworld -b --no-pager
```

`--start-now` starts/restarts the service. `service-uninstall` stops and removes its integration; it is not a backup or data-migration command. For additional server-specific units, inspect the generated name with the same `--server-id` instead of assuming the default unit name.

The repository also contains installation/upgrade helpers, but several print historical v0.3 version labels and assume particular directory layouts. Inspect them before deployment. For example, `Install-MystTiqLinux.sh` expects `mysttiq-server` in its working directory unless `MYSTTIQ_APP` points elsewhere. Do not invoke acceptance scripts against a production world merely because they appear in an older guide.

## Linux scope

The project records Ubuntu Server 24.04.4 x86_64 as a reference environment and later systemd/container tests. Those results do not establish every Linux desktop, mod loader or distribution combination. Use the native Linux server and Linux-compatible mods. Build instructions are in [Installation](Installation).

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Verified against **v1.0.6.1**, source revision `57a75a3`. Sources:

- [src/MystTiq.HeadlessHost/Program.cs](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/src/MystTiq.HeadlessHost/Program.cs)
- [scripts/Install-MystTiqLinux.sh](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/scripts/Install-MystTiqLinux.sh)
- [docs/linux/TESTED_ENVIRONMENT.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/linux/TESTED_ENVIRONMENT.md)
- [docs/architecture/v1.0.2.0-unattended-reliability.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/architecture/v1.0.2.0-unattended-reliability.md)
