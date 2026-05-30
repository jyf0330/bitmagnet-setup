# bitmagnet local setup

This directory contains a minimal local deployment for `bitmagnet`.

It uses Docker named volumes by default, so it does not depend on macOS folder sharing settings.

## Start

```sh
cd /Users/ywh/Documents/Codex/bitmagnet-setup
docker compose up -d
```

Open:

- Web UI: <http://localhost:3333>

## Stop

```sh
cd /Users/ywh/Documents/Codex/bitmagnet-setup
docker compose down
```

## Logs

```sh
cd /Users/ywh/Documents/Codex/bitmagnet-setup
docker compose logs -f bitmagnet
```

## CLI

```sh
docker exec -it bitmagnet bitmagnet --help
```

## Update

```sh
cd /Users/ywh/Documents/Codex/bitmagnet-setup
docker compose down bitmagnet
docker pull ghcr.io/bitmagnet-io/bitmagnet:latest
docker compose up -d bitmagnet
```
