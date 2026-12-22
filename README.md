# Docker Registry + Joxit UI

Private Docker image registry (upstream `registry` image, pinned via
`REGISTRY_VERSION`) with the Joxit web UI, served behind the shared Caddy
reverse proxy. No host ports are published; all traffic flows through the
proxy network.

## Architecture

- `registry` — upstream `registry` image, pinned via `REGISTRY_VERSION`
  (default 2.8.3), storage on the `registry-data` named volume, exposed on
  container port 5000.
- `registry-ui` — upstream `joxit/docker-registry-ui` image (stateless,
  pinned via `REGISTRY_UI_VERSION`, default 2.6.0), with `PULL_URL=https://registry.<BASE_DOMAIN>`,
  exposed on container port 80.
- No custom builds: both services use 3rd-party upstream images as-is, so
  there are no per-service build directories, Dockerfiles, or entrypoints.
  Upstream images manage their own users; no PUID/PGID handling applies.
- Ingress: each service opts in through `caddy.*` labels
  (`caddy`, `caddy.tls`, `caddy.reverse_proxy`). TLS defaults to Caddy's
  internal CA for the LAN variant. For an internet-facing deployment with
  real ACME certificates, uncomment `REGISTRY_CADDY_TLS` /
  `REGISTRY_UI_CADDY_TLS` in `.env` and set them to an empty value.

## Quickstart

```sh
cp env.example .env
chmod 600 .env
# edit .env accordingly before starting the cluster
# (make sure the proxy cluster is up first so the web-proxy network exists)
docker compose config
docker compose up -d
docker compose ps
```

## Operational notes

- Start the Caddy proxy cluster before this stack (external `web-proxy`
  network).
- Registry data persists in the `registry-data` named volume (local driver by
  default). For NFS-backed storage, set
  `COMPOSE_FILE=docker-compose.yml:docker-compose.nfs.yml` in `.env` and
  fill in `NFS_DEVICE` / `NFS_OPTS`; the override file redefines only the
  volume driver.
- The UI talks to the registry server-side through its nginx proxy
  (`NGINX_PROXY_PASS_URL=http://registry:5000`, `SINGLE_REGISTRY=true`), so
  the browser never contacts the registry directly and no CORS setup is
  needed. `PULL_URL` only controls the hostname shown in `docker pull`
  commands. `BASE_DOMAIN` defaults to `localhost`, which always resolves
  and needs no DNS setup for local testing.
- Deleting images from the UI requires both toggles to be enabled:
  `REGISTRY_UI_DELETE_IMAGES=true` (UI) and
  `REGISTRY_STORAGE_DELETE_ENABLED=true` (registry). Both default to
  `false`; the `.env` keys are commented out in `env.example`.

- Large pushes go through the proxy. Caddy does not impose a default
  request body limit, so no per-service override is needed; if a limit is
  wanted later it can be set with a `caddy.request_body` label.

## Garbage collection

Deleting tags through the UI leaves empty repository directories behind
(the catalog still lists them, and tag lookups log 404 `NAME_UNKNOWN`).
Prune them with the registry's garbage collector:

```sh
bin/garbage-collect.sh
```

The script stops the registry first (it must not be running while it
collects), runs the collector, and restarts the registry afterwards —
equivalent to:

```sh
docker compose stop registry
docker compose run --rm registry registry garbage-collect /etc/docker/registry/config.yml
docker compose start registry
```

`docker compose run` reuses the service's volumes and environment (including
the NFS override when `COMPOSE_FILE` selects it), so storage resolves the
same way as the running container. A `Path not found:
/docker/registry/v2/repositories` error simply means storage is empty and
there is nothing to collect.
