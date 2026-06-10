# Better Auth

Euromobilia auth federation service.

Identity sources:
- Google Workspace OIDC for operators
- Email + password fallback for tenant-facing users

Endpoints:
- `/api/auth/*` — Better Auth core
- `/api/auth/forward-auth` — Caddy forward-auth check
- `/.well-known/openid-configuration` — OIDC discovery
- `/jwks.json` — Public JWKS for Agent JWT verification

---

# Better Auth

Standalone deployable service extracted from [`levinnovation/agentyx-vertical-assets`](https://github.com/levinnovation/agentyx-vertical-assets).

## Railway

| Field | Value |
|-------|-------|
| Project | `client-levinnovation-agentyx` |
| Service | `agx-demo-better-auth` |
| Image | `ghcr.io/levinnovation/agentyx-better-auth` |
| Health | `/health` |

## Deploy

Push to `main` triggers `.github/workflows/deploy.yml`:

1. Build Docker image
2. Push to GHCR (`:latest` + commit SHA)
3. Update Railway service source to GHCR image and redeploy

Manual deploy:

```bash
export RAILWAY_TOKEN=...
export IMAGE_TAG=ghcr.io/levinnovation/agentyx-better-auth:latest
bash scripts/railway-deploy.sh
```

## Local development

See `.env.example` if present. Build and run:

```bash
docker build -t agentyx-better-auth .
docker run --rm -p 3000:3000 --env-file .env agentyx-better-auth
```

## Monorepo origin

Previously lived at `services/better-auth` in `agentyx-vertical-assets`. Architectural decisions and tenant env vars are documented in the monorepo under `knowledge/` and `tenants/*/assets/deploy/railway/`.

## Required GitHub secrets

| Secret | Purpose |
|--------|---------|
| `RAILWAY_TOKEN` | Railway project token for deploy workflow |
| `GHCR_TOKEN` | Optional; falls back to `GITHUB_TOKEN` for package push |

