# Strapi Base

Production-ready Strapi 5.67.0 base image for HelmForge charts.

## Features

- **Strapi 5.67.0** - Packaged stable release
- **Node.js 22 Alpine** - LTS base
- **Hardened runtime** - Build-only npm and Vite tooling removed from the final image
- **Multi-database** - SQLite, PostgreSQL, MySQL
- **Multi-arch** - linux/amd64, linux/arm64
- **Security hardened** - Non-root, minimal Alpine
- **Health check** - `/_health` endpoint
- **Signed** - Cosign keyless signing
- **SBOM** - Software Bill of Materials included

## Quick Start

### Docker

```bash
docker pull helmforge/strapi-base:5.67.0

docker run -p 1337:1337 \
  -e APP_KEYS="key1,key2,key3,key4" \
  -e API_TOKEN_SALT="your-salt" \
  -e ADMIN_JWT_SECRET="your-secret" \
  -e JWT_SECRET="your-secret" \
  -e TRANSFER_TOKEN_SALT="your-salt" \
  -e ENCRYPTION_KEY="your-encryption-key" \
  helmforge/strapi-base:5.67.0
```

### Docker Compose

```bash
docker-compose up -d
```

Access:

- Admin panel: <http://localhost:1337/admin>
- API: <http://localhost:1337/api>
- Adminer (DB): <http://localhost:9090>

### Kubernetes

```bash
helm repo add helmforge https://repo.helmforge.dev
helm install strapi helmforge/strapi
```

## Development vs Production

**Development** (Content-Type Builder enabled):

```bash
docker run -e NODE_ENV=development helmforge/strapi-base:5.67.0
```

**Production** (optimized, schema fixed):

```bash
docker run -e NODE_ENV=production helmforge/strapi-base:5.67.0
```

## Environment Variables

See [.env.example](.env.example) for all configuration options.

### Required

- `APP_KEYS` - Session keys (comma-separated, 4 keys minimum)
- `API_TOKEN_SALT` - API token salt
- `ADMIN_JWT_SECRET` - Admin JWT secret
- `JWT_SECRET` - User JWT secret
- `TRANSFER_TOKEN_SALT` - Transfer token salt
- `ENCRYPTION_KEY` - Admin encryption key

### Database (PostgreSQL)

- `DATABASE_CLIENT=postgres`
- `DATABASE_HOST` - Database host
- `DATABASE_PORT=5432`
- `DATABASE_NAME` - Database name
- `DATABASE_USERNAME` - Database user
- `DATABASE_PASSWORD` - Database password
- `DATABASE_POOL_MIN=0` - Important for Docker!

## Health Check

```bash
curl http://localhost:1337/_health
```

Response:

```json
{
  "status": "ok",
  "timestamp": "2026-04-10T02:00:00.000Z",
  "uptime": 123.45,
  "database": "connected",
  "version": "5.67.0"
}
```

## Upgrading to 5.67.0

Review the upstream [5.62.0](https://github.com/strapi/strapi/releases/tag/v5.62.0),
[5.63.0](https://github.com/strapi/strapi/releases/tag/v5.63.0),
[5.64.0](https://github.com/strapi/strapi/releases/tag/v5.64.0),
[5.65.0](https://github.com/strapi/strapi/releases/tag/v5.65.0),
[5.66.0](https://github.com/strapi/strapi/releases/tag/v5.66.0), and
[5.67.0](https://github.com/strapi/strapi/releases/tag/v5.67.0) releases.
Back up the database and uploaded media before upgrading. Changes include stricter
filter validation, relationship validation at startup, and upload provider method
handling. Custom schemas and upload providers should be tested with the new
release before deploying the image to a production environment.

## Building

```bash
# Development
docker build -t strapi-base:dev .

# Production
docker build -t strapi-base:prod -f Dockerfile.prod .
```

## Built With

- [strapi-community/strapi-tool-dockerize](https://github.com/strapi-community/strapi-tool-dockerize)
- GitHub Actions for CI/CD
- Cosign for image signing
- Syft for SBOM generation
- Trivy for vulnerability scanning

## Documentation

- Chart: <https://helmforge.dev/docs/charts/strapi>
- Strapi: <https://docs.strapi.io>

## License

Apache-2.0
