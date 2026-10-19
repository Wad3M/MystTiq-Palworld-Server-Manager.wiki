# Docker

The repository includes a Linux headless container recipe. It runs MystTiq and the native Linux Palworld server inside the container, with persistent data under `/data`. This is not a Windows game-server image and not a remote Docker orchestration provider.

## 📦 Load the released image

Download the Docker archive and checksums from [v1.1.1.2](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/releases/tag/v1.1.1.2), verify the checksum, then load it:

```bash
docker load -i MystTiqPalworldServer_v1.1.1.2_Docker-linux-x64.tar.gz
```

The image is named `mysttiq-headless:1.1.1.2`. Continue with persistent storage below. No public image-registry address is documented; a source build is an alternative.

## Build an image

From a Bash shell at the repository root:

```bash
mkdir -p artifacts/docker-wiki/app
dotnet publish src/MystTiq.HeadlessHost/MystTiq.HeadlessHost.csproj -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=true -p:PublishTrimmed=false -o artifacts/docker-wiki/app
cp deploy/docker/Dockerfile deploy/docker/entrypoint.sh artifacts/docker-wiki/
docker build -t mysttiq-headless:1.1.1.2 --build-arg VERSION=1.1.1.2 artifacts/docker-wiki
```

Use source matching the version tag and LF line endings for `entrypoint.sh`. This procedure follows the repository's publish/build recipe; it was not executed as part of authoring this wiki.

## Start with persistent storage

```bash
docker volume create mysttiq-data
docker run -d --name mysttiq --restart unless-stopped -p 127.0.0.1:8213:8213 -p 8211:8211/udp -v mysttiq-data:/data mysttiq-headless:1.1.1.2
docker logs mysttiq
```

This example publishes the management API only to the Docker host's loopback interface. For authorized remote administration, deliberately choose the host interface/firewall policy and configure certificate trust. The game port is published separately as UDP. Do not delete the volume when replacing a container.

The entrypoint's first run generates configuration, a bearer token and a self-signed TLS certificate, enables authenticated HTTPS on container port 8213, then runs `api-run`. Subsequent starts reuse the stored configuration. Server installation is a separate action through MystTiq's setup/distribution workflow; creating the container alone does not download all game files.

| Persistent location | Contents |
| --- | --- |
| `/data/mysttiq.json` | Manager configuration |
| `/data/server` | Server files and saves |
| `/data/steamcmd` | SteamCMD |
| `/data/backups` | Managed backups |
| `/data/runtime`, `/data/fleet` | Runtime and shared state |
| `/data/secrets`, `/data/certs` | Authentication and TLS material |

Handle the token at `/data/secrets/api-token` privately when configuring the first desktop connection. The service uses a non-root `mysttiq` account; permission errors on mounted storage must be corrected for that account.

## Operational limits

- Use a named Docker volume. The project records a failed game start with a Windows folder bind mount, while its volume-based test worked.
- The container health check checks the service, not whether players can join a running world.
- The generated certificate is self-signed. Browser access requires a trusted certificate configuration; simply opening `/web` does not bypass trust checks.
- Back up persistent data and secrets separately from the image. A managed save ZIP is not a complete container backup.
- `scripts/Test-v1.0.3.0-Docker.ps1` is an acceptance test that removes its test container/volume afterward. It is not a persistent production deployment script.

See [Remote access](Remote-Access-and-API), [Backups](Backups-and-Restore), and [Updates](Updates-and-Releases).

---

[Home](Home) · [Documentation scope](Documentation-Scope)

Image download and version examples refreshed from [v1.1.1.2 release notes](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/35a220ebd0526bf9693085496443beb3b6422763/release-notes/v1.1.1.2.md) on October 19, 2026. Container internals retain the earlier source references below; no container was run during this refresh:

- [deploy/docker/Dockerfile](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/deploy/docker/Dockerfile)
- [deploy/docker/entrypoint.sh](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/deploy/docker/entrypoint.sh)
- [scripts/Test-v1.0.3.0-Docker.ps1](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/scripts/Test-v1.0.3.0-Docker.ps1)
- [docs/architecture/v1.0.3.0-packaging-and-read-only-access.md](https://github.com/Wad3M/MystTiq-Palworld-Server-Manager/blob/57a75a31aea29a1a6eeb18d421151cfdf04208f3/docs/architecture/v1.0.3.0-packaging-and-read-only-access.md)
