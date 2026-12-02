# Rune

**Self-hosted task execution control plane.** Dispatch shell commands across any number of machines from a single UI: scheduling, retries, fan-out, approvals and live output included.

This repository holds Rune's releases. Rune is free to use under the [Rune license](LICENSE); its source is not public.

**Rune is not released yet.** Its first release is on the way. To hear when it is out, watch this repository for releases. The commands below work from that release on.

- [Website and docs](https://getrune.github.io/get-rune/)
- [Releases](https://github.com/getrune/get-rune/releases): the server, the `rune` binary, and the files to install them
- Image: `ghcr.io/getrune/rune`
- [Issues](https://github.com/getrune/get-rune/issues): bugs and questions

## What it does

Rune runs shell commands on your machines. It doesn't care what the command is: `kubectl`, `aws`, `ansible-playbook`, `apt-get upgrade`, a backup script, anything that runs in a shell. It handles the **when** (schedules, dependencies, retries), the **where** (your own machine, a shared worker, or a protected one), **who** may do it and who must agree first, and **what happened** (live output, history, an audit log).

Workers connect out to the server over HTTPS, so they need no open ports and can live anywhere: your LAN, a VPN, a Tailscale mesh.

## Install the server

The server and workers run on Linux, amd64 or arm64.

On a Linux machine with Docker and a domain name pointing at it:

```bash
curl -fsSL https://github.com/getrune/get-rune/releases/latest/download/install.sh | sudo bash
```

The installer asks for the domain, checks the machine, writes the secrets to `/opt/rune/.env`, starts Rune with Postgres and Caddy for HTTPS, and prints the link for creating the first account. It can also install Rune as a systemd service instead. Run it again to upgrade. To answer without being asked: `RUNE_YES=1 RUNE_DOMAIN=rune.example.com`.

A domain of `localhost` or `*.localhost` installs in **test mode**, for development and trying Rune out. Only that machine can reach it, and Caddy signs its own certificate, which the installer says how to trust. **Never use test mode in production.**

The installer does the steps below. To do them yourself:

### With Docker

You need a machine with Docker and a domain name pointing at it.

```bash
mkdir rune && cd rune
for f in compose.yaml Caddyfile env.example; do curl -fsSLO "https://github.com/getrune/get-rune/releases/latest/download/$f"; done
mv env.example .env
```

Fill in `.env`, then:

```bash
docker compose up -d
docker compose logs rune
```

The log shows a link for creating the first account. Caddy gets the HTTPS certificate by itself. Back up the `db` volume and keep a copy of `SESSION_SECRET`: variables cannot be read without it.

To upgrade, set `RUNE_VERSION` in `.env` to the release you want, then:

```bash
docker compose pull && docker compose up -d
```

### Without Docker

`install-server.sh` installs a release as a systemd service. It needs an empty Postgres database and an HTTPS proxy in front that does not buffer responses.

```bash
curl -fsSL https://github.com/getrune/get-rune/releases/latest/download/install-server.sh | sudo DATABASE_URL=postgres://… PUBLIC_URL=https://rune.example.com bash
```

Run it again to upgrade; `RUNE_VERSION=0.1.1` picks a release. It keeps the configuration it wrote the first time, in `/etc/rune/server.env`.

## Connect a worker

In Rune, **Workers → Add worker** gives a command to run once on that machine. The server hands out the agent itself, so workers always match it, and an agent older than the server can upgrade itself from there.

## The command line

`rune` is the server, the agent and the command line in one binary. Get it from your server, or from the release of the same version:

```bash
curl -fsSL "https://rune.example.com/api/agent/binary?os=darwin&arch=arm64" -o rune && chmod +x rune && sudo mv rune /usr/local/bin/
rune login --server https://rune.example.com
rune get tasks
rune help
```

## Checking a download

Each release has `SHA256SUMS`. In the folder you downloaded to:

```bash
curl -fsSLO https://github.com/getrune/get-rune/releases/latest/download/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

## License

Rune is free to use under the terms in [LICENSE](LICENSE). The code it is built from is under its own licenses, listed in `THIRD_PARTY_NOTICES.txt` in each release and in `/app/notices` in the image.
