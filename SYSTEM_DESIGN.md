# System Design & Tradeoffs

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────┐
│                        Ingress / NodePort                    │
│               (nginx / Traefik / NodePort)                   │
└────────┬─────────────────────────────┬───────────────────────┘
         │  /store /admin /auth /app   │  /  (everything else)
         ▼                             ▼
┌─────────────────┐          ┌─────────────────────┐
│  Medusa Backend  │          │  Next.js Storefront  │
│  (Node 20)       │          │  (Node 20 / SSR)     │
│  Port 9000       │          │  Port 8000            │
└───────┬──┬──────┘          └────────┬─────────────┘
        │  │                          │
        │  │   MEDUSA_BACKEND_URL     │
        │  │◄─────────────────────────┘
        │  │
   ┌────┘  └─────┐
   ▼              ▼
┌────────┐   ┌────────┐
│Postgres│   │ Redis  │
│  15    │   │   7    │
└────────┘   └────────┘
```

### Components

| Component | Role | Scaling |
|-----------|------|---------|
| **Medusa Backend** | REST/Admin API, workflow engine, order processing, admin dashboard (SPA embedded at `/app`) | Horizontal (stateless; DB + Redis handle state) |
| **Next.js Storefront** | SSR customer-facing pages, product browsing, cart, checkout | Horizontal (stateless; fetches from backend) |
| **PostgreSQL 15** | Primary datastore for products, orders, customers, inventory | Vertical (single writer); use managed DB in production |
| **Redis 7** | Session cache, Medusa event bus, workflow state | Vertical; use managed Redis in production |

### Why This Architecture

1. **Medusa v2 is headless** — the backend exposes a well-documented REST API. Keeping the storefront separate allows independent deployments and technology choices.

2. **Single Helm chart, two values files** — one chart describes the full stack. `values.yaml` targets local development (NodePort, `imagePullPolicy: Never`, weak secrets). `values-prod.yaml` overlays production settings (real registry, TLS, strong secrets, replicas). This avoids chart duplication while keeping environments clearly separated.

3. **Docker Compose for the fast path** — developers who don't need Kubernetes can `docker compose up` and have the entire stack running in under two minutes. The Compose file mirrors the Helm topology 1:1, so behavior is consistent.

4. **k3s for production** — k3s provides a full Kubernetes API on a single VPS with minimal overhead (~512 MB RAM). It ships with Traefik (ingress) and `local-path-provisioner` (PVs) out of the box, making it a practical choice for small-to-medium deployments without the cost of a managed Kubernetes service.

---

## Idempotency / Failure Handling / Cleanup

### Database Migrations

- The backend Deployment uses an **init container** that runs `npx medusa db:migrate` before the main container starts. Medusa migrations are idempotent — re-running them on an already-migrated database is a no-op. If the migration fails, the init container exits non-zero and Kubernetes will retry (with backoff), preventing the app from serving traffic against an incompatible schema.

### Seed Script

- The seed script (`src/scripts/seed.ts`) uses Medusa's built-in workflows (`createRegionsWorkflow`, `createProductsWorkflow`, etc.). Each workflow step checks for existing entities before creating new ones (e.g., it queries for an existing sales channel named "Default Sales Channel" and skips creation if found). This makes re-running the seed largely safe, though creating the exact same products twice would produce duplicates — seed is intended to run once.

### Helm Upgrades

- `helm upgrade --install` is idempotent. Kubernetes Deployments use a rolling update strategy by default: new pods are created before old pods are terminated, ensuring zero-downtime deploys. If a new image fails health checks, the rollout stalls and old pods continue serving traffic.

### Health Checks

- **Backend**: HTTP readiness/liveness probes on `/health` (Medusa's built-in endpoint). `initialDelaySeconds: 30` gives the Node process time to boot and connect to PostgreSQL.
- **Frontend**: TCP socket probes on port 8000. The Next.js dev server doesn't expose a `/health` route, so a TCP check confirms the process is listening.
- **PostgreSQL**: `pg_isready` exec probe.
- **Redis**: `redis-cli ping` exec probe.

If any probe fails, Kubernetes removes the pod from service (readiness) or restarts it (liveness).

### Cleanup

- `helm uninstall medusa-shop` removes all Kubernetes resources **except** PersistentVolumeClaims (by design, to protect data). Run `kubectl delete pvc postgres-pvc` to wipe the database.
- `docker compose down -v` removes containers **and** volumes (full cleanup).

---

## What Changes for Production

| Concern | Local | Production |
|---------|-------|------------|
| **Image source** | Built locally, `imagePullPolicy: Never` | Pushed to a container registry, `imagePullPolicy: Always` |
| **Secrets** | Hardcoded in values.yaml (`supersecret`, `Anand12`) | Use Kubernetes Secrets or a secret manager (Sealed Secrets, SOPS, Vault). Reference via `secretKeyRef` in Deployment env vars. |
| **DNS & Ingress** | `store.local` in `/etc/hosts`, NodePort access | Real domain with A record pointing to VPS IP. Ingress with TLS termination. |
| **TLS** | None | cert-manager + Let's Encrypt (automatic certificate issuance and renewal) |
| **Storage class** | Cluster default (Docker Desktop hostpath) | `local-path` (k3s) or cloud-provider PV (e.g., `do-block-storage`, `gp3`) |
| **Storage size** | 1 Gi | 10+ Gi depending on catalog size |
| **Database** | PostgreSQL in a pod (no backups) | Managed PostgreSQL (RDS, DigitalOcean Managed DB) **or** pod-based with regular `pg_dump` backups to object storage |
| **Redis** | Redis in a pod (ephemeral) | Managed Redis (ElastiCache, etc.) or pod-based with AOF persistence |
| **Replicas** | 1 per service | 2+ backend replicas, 2+ frontend replicas for availability |
| **Storefront build** | `npm run dev` (development server) | `npm run build && npm run start` (production Next.js server with SSR caching) |
| **CORS origins** | `localhost:*` | Only the production domain |
| **Logging & monitoring** | `kubectl logs` | Centralized logging (Loki, ELK), metrics (Prometheus + Grafana), uptime checks |
| **Resource limits** | None set | Set CPU/memory requests and limits on all containers |
| **Node.js `NODE_ENV`** | `local` | `production` (enables optimizations, disables dev tooling) |

### Recommended Production Additions

1. **Kubernetes Secrets**: Move `JWT_SECRET`, `COOKIE_SECRET`, `postgres.password`, and `REVALIDATE_SECRET` into Kubernetes Secret objects. Reference them via `valueFrom.secretKeyRef` in the Deployment manifests instead of plain `value:`.

2. **Horizontal Pod Autoscaler (HPA)**: Add HPA manifests targeting CPU/memory for backend and frontend Deployments.

3. **PodDisruptionBudgets**: Ensure at least one pod is always available during voluntary disruptions (node drain, upgrades).

4. **Network Policies**: Restrict traffic so only the backend can reach PostgreSQL and Redis, and only the frontend/ingress can reach the backend.

5. **Backup CronJob**: A Kubernetes CronJob that runs `pg_dump` and uploads to S3/MinIO.

6. **Production Storefront Dockerfile**: Replace `npm run dev` with a multi-stage build that runs `npm run build` and then `npm run start` for optimized SSR.

---

## Key Design Decisions — Summary

| Decision | Rationale |
|----------|-----------|
| Monorepo with backend + storefront + chart | Single source of truth; easy to version together |
| Helm over raw manifests | Templating, values layering (local vs prod), upgrade/rollback |
| NodePort services | Works everywhere (Docker Desktop, k3s, bare metal) without a cloud load balancer |
| Init container for migrations | Guarantees schema is up-to-date before serving traffic; idempotent |
| Manual payment provider | Simplifies local testing; swap for Stripe/PayPal in production |
| Seed script via Medusa workflows | Uses the same transactional workflow engine as the app; partially idempotent |
| Single-node k3s for prod | Right-sized for small-to-medium stores; upgrade to multi-node or managed K8s as traffic grows |
