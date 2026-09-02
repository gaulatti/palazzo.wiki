# Deployment

Lifecycle-enabled production deployment requires the private
`broadcast-control` Docker network and a non-empty
`/etc/palazzo/control-token` on the host, plus the repository Actions variable
`PROGRAM_ID`. The workflow fails closed when a prerequisite is absent, mounts
the token read-only, and never creates or rotates production credentials.

## Docker Compose (Recommended)

```bash
cp .env.example .env
# edit .env with your configuration
docker compose up -d
```

The API will be available at `http://localhost:3100` and the stream at `http://localhost:8000/stream`.

### Docker Compose Configuration

```yaml
# compose.yml
name: palazzo

services:
  palazzo:
    build:
      context: .
    env_file: .env
    environment:
      - PALAZZO_PORT=3100
      - PALAZZO_INSTANCE_ID=${PALAZZO_INSTANCE_ID:-palazzo-local}
      - ICECAST_PORT=${ICECAST_PORT:-8000}
      - ICECAST_SOURCE_PASSWORD=${ICECAST_SOURCE_PASSWORD:-palazzo-source}
    ports:
      - "127.0.0.1:${PALAZZO_PORT:-3100}:3100"
      - "127.0.0.1:${ICECAST_PORT:-8000}:${ICECAST_PORT:-8000}"
    restart: unless-stopped
```

The Icecast port is bound to `127.0.0.1` on the host for security. If you need public access to the stream, change to port mapping to remove the bind address (or use a reverse proxy).

### Watch Mode (Development)

The Compose file includes `develop.watch` rules that automatically rebuild the container when source files, `package.json`, or TypeScript config change. Use `docker compose watch` instead of `docker compose up` to enable this.

## Standalone Docker

```bash
docker build -t palazzo .
docker run -d --name palazzo \
  --network broadcast-control \
  --env-file .env \
  --volume /etc/palazzo/control-token:/run/secrets/palazzo-control-token:ro \
  -p 127.0.0.1:3100:3100 \
  -p 127.0.0.1:8000:8000 \
  palazzo
```

## Container Structure

```
┌─────────────────────────────────────────────┐
│                  Container                   │
│                                             │
│  docker-entrypoint.sh                       │
│  ├─ Write /etc/icecast2/icecast.xml         │
│  ├─ Start icecast2 daemon (port 8000)       │
│  └─ exec node dist/main.js (port 3100)      │
│       └─ Spawn liquidsoap (port 14000)      │
│                                             │
│  /app/                                      │
│  ├─ dist/           compiled NestJS         │
│  ├─ node_modules/                           │
│  └─ package.json                            │
│                                             │
│  /tmp/palazzo/                              │
│  └─ stream.liq     generated Liquidsoap cfg │
│                                             │
│  /etc/icecast2/                             │
│  └─ icecast.xml    generated Icecast cfg    │
└─────────────────────────────────────────────┘
```

## CI/CD (GitHub Actions)

Push to `main` triggers automatic build and deployment. Repository variable
`ON_PREMISES=true` selects the established SSH path. When the variable is false
or absent, the workflow assumes `palazzo-github-deploy`, discovers exactly one
running instance tagged `Name=macondo-services`, and deploys to Cumulus through
SSM. Both paths fail closed when their prerequisites are unavailable.

Bootstrap and update the service-owned AWS resources from `infra`; see
`infra/README.md`. Macondo provides only the generic Cumulus host identifiers
consumed by this stack and owns no Palazzo-specific resources or permissions.

The service-owned CDK stack in `infra` creates the retained broadcast-control
and Icecast secrets, the `palazzo-github-deploy` role, the Palazzo log group,
the host-role grants, and `palazzo.gaulatti.com`. Macondo grants no
Palazzo-specific permissions. Secret values are read only by the Cumulus
instance role. The deploy creates the private `broadcast-control` network,
keeps the control API on loopback/private Docker networking, exposes only the
Icecast stream through nginx, and preserves the candidate health check and
rollback contract.

```mermaid
flowchart LR
    Push["Push to main"] --> Build["Build Job"]
    Build --> GHCR["ghcr.io/.../palazzo:latest"]
    GHCR --> Deploy["Deploy Job"]
    Deploy --> Gate{"ON_PREMISES=true?"}
    Gate -->|yes| Host["SSH to on-premises host"]
    Gate -->|no| Cumulus["OIDC and SSM to Cumulus"]
    Host --> Pull["docker pull"]
    Cumulus --> Pull
    Pull --> Stop["docker stop/rm old"]
    Stop --> Run["docker run new"]
```

### Build Job

- Checks out code
- Logs into `ghcr.io` using `DEPLOYMENT_TOKEN` secret
- Builds Docker image: `ghcr.io/<repo>/palazzo:latest`
- Injects the Git commit SHA as the bounded `palazzo_build_info` version
- Pushes to GitHub Container Registry

### Deploy Job

- Uses SSH and `DEPLOY_SSH_KEY` when `ON_PREMISES=true`
- Otherwise uses GitHub OIDC, Route 53, and SSM for Cumulus
- Pulls the latest image
- Stops and removes the existing `palazzo` container
- Starts a new container with:
  - Port `PALAZZO_PORT` bound to `127.0.0.1` and mapped to internal `3100`
  - Port `ICECAST_PORT` bound to `127.0.0.1` mapped to internal `8000`
  - `ICECAST_SOURCE_PASSWORD` from secrets
  - `/etc/palazzo/control-token` mounted read-only for lifecycle and metrics authentication
  - membership in the private `broadcast-control` network
  - `--restart=always`

The image pins Liquidsoap 2.4.5 and Node 22.22.0 by immutable
multi-architecture image digests. The build verifies both runtime versions.
Update these digests deliberately and validate the generated script with the
new Liquidsoap version before deployment.

### Required Secrets & Variables

| Secret | Purpose |
|--------|---------|
| `DEPLOYMENT_TOKEN` | GitHub personal access token for GHCR |
| `DEPLOY_HOST` | Deployment target hostname/IP |
| `DEPLOY_USER` | SSH username |
| `DEPLOY_SSH_KEY` | SSH private key for authentication |
| `ICECAST_SOURCE_PASSWORD` | Icecast source password |

| Variable | Purpose |
|----------|---------|
| `PALAZZO_PORT` | Host port for the API |
| `ICECAST_PORT` | Host port for Icecast |
| `PROGRAM_ID` | Alcantara program owned by this Palazzo instance |

## Prometheus scrape dependency

Application instrumentation and the authenticated endpoint live in Palazzo.
The central `gaulatti/prometheus` deployment owns scrape configuration,
storage, dashboards, and alerts. It must join `broadcast-control`, mount the
same control token read-only, and scrape:

```text
http://palazzo:3100/metrics
```

Send the token in the `Authorization: Bearer ...` header. Do not put it in the
URL, labels, logs, or repository configuration, and do not publish port 3100
for scraping.

## Reverse Proxy

The API runs on port `3100` and the stream on port `8000`. Both are plain HTTP — use a reverse proxy like nginx or Caddy if you need HTTPS.

Example nginx snippet:

```nginx
server {
    listen 443 ssl;
    server_name radio.example.com;

    location / {
        proxy_pass http://127.0.0.1:3100;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    location /stream {
        proxy_pass http://127.0.0.1:8000;
    }
}
```
