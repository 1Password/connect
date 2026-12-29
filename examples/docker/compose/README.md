# Docker Compose

The `docker-compose.yaml` file in this directory is a simple example of how to run 1Password Connect using Docker Compose.

## Getting Started

Before you begin, make sure you have your Connect server's `1password-credentials.json` file on your machine. If the credentials file is not located in the same directory as the `docker-compose.yaml` file, update the `volumes` section for both the Sync and API containers:

```yaml
volumes:
  - "<filepath_here>/1password-credentials.json:/home/opuser/.op/1password-credentials.json:ro"
```

### File permissions (UID 999)

The `1password/connect-api` and `1password/connect-sync` containers run as user `opuser` (UID `999`, GID `999`). On Linux hosts, `1password-credentials.json` is often created with mode `0600` owned by your host user, which causes a `permission denied` error at startup. Ensure the container user can read the file:

```bash
sudo chown 999:999 1password-credentials.json
sudo chmod 400 1password-credentials.json
```

If you cannot change file ownership on your host, pass the credentials as a single-line base64-encoded string in the `OP_SESSION` environment variable instead. See [configuration.md](../../../docs/configuration.md) for details.

### Start the Docker containers:
```bash
docker compose up -d
```

The Connect API will be accessible on `127.0.0.1:8080` on the host machine:
```bash
curl \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $OP_API_TOKEN" \
  http://localhost:8080/v1/vaults
```

### Health checks

The Connect images are minimal and do not include a shell (`sh`/`bash`) or `curl`, so container-internal `healthcheck` commands cannot run directly inside them. Check container health externally by polling:

- `GET http://localhost:8080/heartbeat` (liveness)
- `GET http://localhost:8080/health` (readiness and dependency status)

For production deployments, put Connect behind a reverse proxy that terminates TLS and set `OP_METRICS_PORT` (v1.8.5+) to keep `/metrics` off the API port.