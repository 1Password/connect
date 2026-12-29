# Docker Compose

The `docker-compose.yaml` file in this directory is a simple example of how to run 1Password Connect using Docker Compose.

## Getting Started

Before you begin, make sure you have your Connect server's `1password-credentials.json` file on your machine. If the credentials file is not located in the same directory as the `docker-compose.yaml` file, update the `volumes` section for both the Sync and API containers:

```yaml
volumes:
  - "<filepath_here>/1password-credentials.json:/home/opuser/.op/1password-credentials.json:ro"
```

### File permissions (UID 999)

Both Connect containers run as `opuser` (UID and GID `999` in the 1.8.5 images). On Linux, check which host UID maps to the container user and whether that UID belongs to another account before granting access.

Keep the original credentials file private. If the mapped UID is dedicated to Connect, mount a separate copy readable only by that UID and update the read-only bind mount in both services to use the copy. Otherwise, use the environment variable option below.

Alternatively, remove the credentials file bind mount from both services and keep the shared data volume. Use your deployment’s secret management tooling to supply `OP_SESSION` to **both** containers with the single-line Base64URL encoding of `1password-credentials.json`. Keep this value out of source control. See [configuration.md](../../../docs/configuration.md) for details.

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
- `GET http://localhost:8080/health` (readiness). Check the status of each entry in `dependencies` in the JSON response. An HTTP 200 alone does not mean all dependencies are ready.

For production deployments, put Connect behind a reverse proxy that terminates TLS and set `OP_METRICS_PORT` (v1.8.5+) to keep `/metrics` off the API port.