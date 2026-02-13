# Medusa Shop

A full-stack e-commerce application built on **Medusa v2 (2.13.1)** with a Next.js 15 storefront, Kubernetes orchestration via Helm, and Docker Compose for local development.

```
medusa-shop/
├── store/                  # Medusa v2 backend (Node 20, TypeScript)
├── store-storefront/       # Next.js 15 storefront (React 19, Tailwind CSS)
├── chart/                  # Helm chart (backend + storefront + PostgreSQL + Redis)
│   ├── values.yaml         # Local / dev overrides
│   └── values-prod.yaml    # Production / VPS overrides
├── docker-compose.yml      # One-command local stack
└── SYSTEM_DESIGN.md        # Architecture & tradeoffs
```

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Local Setup (Docker Compose)](#local-setup-docker-compose)
3. [Local Setup (Kubernetes — Docker Desktop)](#local-setup-kubernetes--docker-desktop)
4. [VPS / Production Setup (k3s)](#vps--production-setup-k3s)
5. [Creating a Store & Placing an Order](#creating-a-store--placing-an-order)
6. [Project Structure](#project-structure)
7. [Environment Variables](#environment-variables)
8. [Useful Commands](#useful-commands)

---

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| **Node.js** | >= 20 | Backend and storefront builds |
| **Docker** | >= 24 | Container builds |
| **Docker Compose** | v2 | Bundled with Docker Desktop |
| **kubectl** | >= 1.28 | Kubernetes CLI |
| **Helm** | >= 3.12 | Kubernetes package manager |
| **k3s** *(prod only)* | >= 1.28 | Lightweight Kubernetes for VPS |

---

## Local Setup (Docker Compose)

The fastest way to get everything running locally.

### 1. Clone and start

```bash
git clone <repo-url> medusa-shop
cd medusa-shop
docker compose up --build -d
```

This starts four services:

| Service | URL | Purpose |
|---------|-----|---------|
| PostgreSQL | `localhost:5433` | Database |
| Redis | `localhost:6380` | Cache / events |
| Medusa Backend | `http://localhost:9000` | API + Admin dashboard |
| Storefront | `http://localhost:8000` | Customer-facing store |

### 2. Wait for backend to be healthy

```bash
# Watch logs until you see "Medusa is ready"
docker compose logs -f medusa-backend
```

The backend runs `db:migrate` automatically on startup.

### 3. Create an admin user

```bash
docker compose exec medusa-backend npx medusa user -e admin@example.com -p supersecret
```

### 4. Seed demo data (optional)

```bash
docker compose exec medusa-backend npx medusa exec ./src/scripts/seed.ts
```

This creates regions (Europe), products (T-Shirt, Sweatshirt, Sweatpants, Shorts), shipping options, inventory, and a publishable API key.

### 5. Open the apps

- **Admin dashboard**: http://localhost:9000/app  
- **Storefront**: http://localhost:8000

> **Note:** After seeding, copy the publishable API key from the Admin dashboard  
> (Settings -> API Key Management -> Webshop) and set it as  
> `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` in `docker-compose.yml`, then restart the storefront.

### Tear down

```bash
docker compose down -v   # -v removes volumes (database data)
```

---

## Local Setup (Kubernetes — Docker Desktop)

Use the Helm chart against a local Kubernetes cluster (Docker Desktop or Rancher Desktop).

### 1. Enable Kubernetes

In Docker Desktop: Settings -> Kubernetes -> Enable Kubernetes.

### 2. Build container images locally

```bash
docker build -t medusa-shop-medusa-backend:latest  ./store
docker build -t medusa-shop-medusa-storefront:latest  ./store-storefront
```

### 3. Install the Helm chart

```bash
helm upgrade --install medusa-shop ./chart -f chart/values.yaml
```

### 4. Verify pods are running

```bash
kubectl get pods -w
```

Wait until all pods show `Running` and `READY 1/1`.

### 5. Access the apps via NodePort

| Service | URL |
|---------|-----|
| Backend | http://localhost:30090 |
| Storefront | http://localhost:30080 |
| Admin Dashboard | http://localhost:30090/app |

### 6. (Optional) Use Ingress with a local hostname

Add to your hosts file (`C:\Windows\System32\drivers\etc\hosts` or `/etc/hosts`):

```
127.0.0.1  store.local
```

Enable an ingress controller (e.g., nginx):

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
```

Then access http://store.local.

### 7. Create admin user and seed data

```bash
kubectl exec deploy/backend -- npx medusa user -e admin@example.com -p supersecret
kubectl exec deploy/backend -- npx medusa exec ./src/scripts/seed.ts
```

### Uninstall

```bash
helm uninstall medusa-shop
kubectl delete pvc postgres-pvc    # if you want to wipe data
```

---

## VPS / Production Setup (k3s)

Deploy to a single VPS (e.g., Hetzner, DigitalOcean, AWS Lightsail) using k3s.

### 1. Install k3s on the VPS

```bash
ssh root@your-vps
curl -sfL https://get.k3s.io | sh -
```

k3s ships with Traefik ingress controller and `local-path` storage provisioner out of the box.

### 2. Copy kubeconfig locally (optional)

```bash
scp root@your-vps:/etc/rancher/k3s/k3s.yaml ~/.kube/config-vps
# Edit the file: replace 127.0.0.1 with your VPS public IP
export KUBECONFIG=~/.kube/config-vps
```

### 3. Push images to a registry

```bash
# Build and push (example: Docker Hub or a private registry)
docker build -t registry.example.com/medusa-shop/backend:latest  ./store
docker build -t registry.example.com/medusa-shop/storefront:latest  ./store-storefront

docker push registry.example.com/medusa-shop/backend:latest
docker push registry.example.com/medusa-shop/storefront:latest
```

### 4. Update production values

Edit `chart/values-prod.yaml`:
- Set your real **image names** (matching the registry you pushed to)
- Set a real **domain** in `ingress.host` (e.g., `store.example.com`)
- Generate strong random secrets for `JWT_SECRET`, `COOKIE_SECRET`, `REVALIDATE_SECRET`, and `postgres.password`
- Set the storefront's `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` after seeding

### 5. Set up DNS

Point your domain (e.g., `store.example.com`) to your VPS public IP via an A record.

### 6. Install with Helm

```bash
helm upgrade --install medusa-shop ./chart \
  -f chart/values.yaml \
  -f chart/values-prod.yaml
```

The prod values file overrides the local defaults (stronger secrets, real registry images, TLS, etc.).

### 7. TLS with cert-manager (recommended)

```bash
# Install cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml

# Create a ClusterIssuer for Let's Encrypt
cat <<EOF | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: you@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            class: traefik
EOF
```

Add this annotation to the ingress (or update `chart/templates/ingress.yaml`):

```yaml
cert-manager.io/cluster-issuer: letsencrypt-prod
```

### 8. Create admin user and seed

```bash
kubectl exec deploy/backend -- npx medusa user -e admin@example.com -p <strong-password>
kubectl exec deploy/backend -- npx medusa exec ./src/scripts/seed.ts
```

### 9. Retrieve the publishable API key

Open the admin dashboard at `https://store.example.com/app`, log in, and go to  
**Settings -> API Key Management -> Webshop**. Copy the key.

Then update `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` in `values-prod.yaml` and redeploy:

```bash
helm upgrade medusa-shop ./chart \
  -f chart/values.yaml \
  -f chart/values-prod.yaml
```

---

## Creating a Store & Placing an Order

### Step 1: Create an admin account

```bash
# Docker Compose
docker compose exec medusa-backend npx medusa user -e admin@example.com -p supersecret

# Kubernetes
kubectl exec deploy/backend -- npx medusa user -e admin@example.com -p supersecret
```

### Step 2: Seed the store (quick start)

```bash
# Docker Compose
docker compose exec medusa-backend npx medusa exec ./src/scripts/seed.ts

# Kubernetes
kubectl exec deploy/backend -- npx medusa exec ./src/scripts/seed.ts
```

The seed script creates:
- **Currencies**: EUR (default), USD
- **Region**: Europe (GB, DE, DK, SE, FR, ES, IT)
- **Tax regions** for each country
- **Stock location**: European Warehouse (Copenhagen)
- **Fulfillment**: Manual provider with Standard and Express shipping
- **Product categories**: Shirts, Sweatshirts, Pants, Merch
- **Products**: Medusa T-Shirt, Sweatshirt, Sweatpants, Shorts (multiple sizes/colors)
- **Inventory**: 1,000,000 units per variant
- **Publishable API key**: linked to the default sales channel

### Step 3: (Alternative) Create a store manually via Admin UI

1. Open the Admin dashboard (`/app`)
2. Log in with your admin credentials
3. Navigate to **Products -> Create Product**
4. Fill in title, description, variants, prices
5. Set status to **Published**
6. Go to **Settings -> Regions** and configure regions/countries
7. Go to **Settings -> Shipping** and create shipping options
8. Go to **Settings -> API Key Management** and create/copy a publishable API key

### Step 4: Place an order via the Storefront

1. Open the storefront (http://localhost:8000 locally, or your domain)
2. Browse products and click on one
3. Select a size/variant and click **Add to Cart**
4. Click the cart icon and then **Go to Checkout**
5. Fill in shipping details:
   - Email, first name, last name
   - Address, city, postal code, country
6. Select a shipping method (Standard or Express)
7. For payment, the default "manual" provider is used — just click **Place Order**
8. You'll see an order confirmation with an order number

### Step 5: Verify the order in Admin

1. Open the Admin dashboard (`/app`)
2. Go to **Orders** — you'll see the new order
3. Click on it to see full details (items, shipping, payment status)

---

## Project Structure

### `store/` — Medusa Backend

| Path | Description |
|------|-------------|
| `medusa-config.ts` | Main configuration (DB, Redis, CORS, secrets) |
| `src/scripts/seed.ts` | Demo data seeder |
| `src/api/store/custom/route.ts` | Custom store API route |
| `src/api/admin/custom/route.ts` | Custom admin API route |
| `src/admin/` | Admin UI customizations |
| `src/workflows/` | Medusa workflow extensions |
| `src/subscribers/` | Event subscribers |
| `src/modules/` | Custom modules |
| `Dockerfile` | Production-ready multi-stage build |

### `store-storefront/` — Next.js Storefront

| Path | Description |
|------|-------------|
| `src/app/[countryCode]/(main)/` | Main store pages (home, products, cart, account) |
| `src/app/[countryCode]/(checkout)/` | Checkout flow |
| `src/lib/data/` | Server-side data fetching helpers |
| `src/modules/` | UI feature modules (cart, checkout, products, etc.) |
| `middleware.ts` | Region/country detection and routing |
| `Dockerfile` | Dev-mode container (runs `npm run dev`) |

### `chart/` — Helm Chart

| File | Description |
|------|-------------|
| `Chart.yaml` | Chart metadata (v0.2.0, app v2.13.1) |
| `values.yaml` | Local development values |
| `values-prod.yaml` | Production / VPS values |
| `templates/backend-*` | Backend Deployment + NodePort Service |
| `templates/frontend-*` | Frontend Deployment + NodePort Service |
| `templates/postgres-*` | PostgreSQL Deployment + PVC + Service |
| `templates/redis-*` | Redis Deployment + Service |
| `templates/ingress.yaml` | Ingress (conditional TLS) |

---

## Environment Variables

### Backend (`store/`)

| Variable | Description | Example |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgres://user:pass@host:5432/db` |
| `REDIS_URL` | Redis connection string | `redis://host:6379` |
| `STORE_CORS` | Allowed CORS origins for store API | `http://localhost:8000` |
| `ADMIN_CORS` | Allowed CORS origins for admin API | `http://localhost:9000` |
| `AUTH_CORS` | Allowed CORS origins for auth API | `http://localhost:9000` |
| `JWT_SECRET` | Secret for JWT token signing | Random 64-char string |
| `COOKIE_SECRET` | Secret for cookie signing | Random 64-char string |
| `NODE_ENV` | Environment mode | `local`, `development`, `production` |

### Storefront (`store-storefront/`)

| Variable | Description | Example |
|----------|-------------|---------|
| `MEDUSA_BACKEND_URL` | Internal URL to the Medusa backend | `http://backend:9000` |
| `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` | Publishable API key from Medusa | `pk_...` |
| `NEXT_PUBLIC_BASE_URL` | Public URL of the storefront | `https://store.example.com` |
| `NEXT_PUBLIC_DEFAULT_REGION` | Default region code | `us` |
| `REVALIDATE_SECRET` | Secret for ISR revalidation | Random string |

---

## Useful Commands

```bash
# === Docker Compose ===
docker compose up --build -d          # Start all services
docker compose logs -f medusa-backend # Follow backend logs
docker compose down -v                # Stop and remove volumes

# === Kubernetes / Helm ===
helm upgrade --install medusa-shop ./chart -f chart/values.yaml
helm upgrade --install medusa-shop ./chart -f chart/values.yaml -f chart/values-prod.yaml
kubectl get pods -w                   # Watch pod status
kubectl logs deploy/backend -f        # Follow backend logs
kubectl exec deploy/backend -- npx medusa user -e admin@example.com -p pass
kubectl exec deploy/backend -- npx medusa exec ./src/scripts/seed.ts
helm uninstall medusa-shop

# === Local development (without Docker) ===
cd store && npm install && npm run dev      # Backend on :9000
cd store-storefront && npm install && npm run dev  # Storefront on :8000
```
