# AWS Retail Store — GitOps, Helm & Progressive Delivery

![Helm](https://img.shields.io/badge/Helm-v2%20Chart-0F1689?logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-Auto--Sync-EF7B4D?logo=argo&logoColor=white)
![Argo Rollouts](https://img.shields.io/badge/Argo%20Rollouts-Canary-EF7B4D?logo=argo&logoColor=white)
![Istio](https://img.shields.io/badge/Istio-Traffic%20Splitting-466BB0?logo=istio&logoColor=white)
![External Secrets](https://img.shields.io/badge/External%20Secrets-v1-326CE5?logo=kubernetes&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Prometheus-F46800?logo=grafana&logoColor=white)

Declarative Kubernetes deployment repository for the **AWS Retail Store Enterprise Platform**, managing `retail-dev` and `retail-prod` through Helm, Argo CD, Istio service mesh, Argo Rollouts Canary traffic shifting, External Secrets Operator (`v1`), IRSA, and AWS ALB Ingress with WAFv2.

> **Related Repositories:**
> - Infrastructure & Main Architecture Hub: **[retail-store-infra](https://github.com/mataz96/retail-store-infra)**
> - Microservices, Lambda & App CI: **[retail-store-app](https://github.com/mataz96/retail-store-app)**

![Argo CD Healthy and Synced Apps](https://raw.githubusercontent.com/mataz96/retail-store-infra/main/docs/screenshots/05-argocd-apps.png)

---

## Repository Structure

```text
retail-store-gitops/
├── argocd/
│   ├── app-dev.yaml          # Argo CD Application -> namespace retail-dev (values-dev.yaml)
│   └── app-prod.yaml         # Argo CD Application -> namespace retail-prod (values-prod.yaml)
└── charts/retail-store/
    ├── Chart.yaml            # Helm v2 chart (v1.0.0)
    ├── values-dev.yaml       # Dev config (theme, replicas, IRSA ARN, RDS secret, ALB + WAFv2)
    ├── values-prod.yaml      # Prod config (ingress.enabled: false to share cluster ALB in demo)
    └── templates/
        ├── catalog.yaml      # Catalog Deployment + Service
        ├── checkout.yaml     # Checkout Deployment + Service (orders endpoint wired)
        ├── cart.yaml         # Cart Deployment + Service + IRSA ServiceAccount (cart-sa)
        ├── orders.yaml       # Orders Deployment + Service + ExternalSecret (v1)
        ├── ui-rollout.yaml   # Argo Rollout Canary + ui-stable / ui-canary Services
        ├── istio-canary.yaml # Istio Gateway (retail-gateway) + VirtualService (ui-vsvc)
        └── ingress.yaml      # AWS ALB Ingress (internet-facing, instance mode, WAFv2 ACL)
```

---

## Key Features

- **Automated GitOps Sync:** Both Argo CD applications run with `automated.prune: true`, `automated.selfHeal: true`, and `CreateNamespace=true`.
- **Istio + Argo Rollouts Canary (`ui`):** Changes to `ui.theme` (e.g., `default` / `green` / `orange` / `teal`) or container image trigger progressive shifting through `VirtualService/ui-vsvc`:
  - `20%` canary weight → **manual pause** (`pause: {}`)
  - `50%` canary weight → `30s` bake window
  - `100%` promotion to stable
- **Zero Static Secrets:** `orders.yaml` syncs RDS PostgreSQL credentials from AWS Secrets Manager every `1h` using `external-secrets.io/v1` and maps them to `RETAIL_ORDERS_PERSISTENCE_{ENDPOINT,NAME,USERNAME,PASSWORD}`.
- **Pod-Level IAM (IRSA):** `cart.yaml` binds `ServiceAccount/cart-sa` to the scoped DynamoDB IAM role provisioned by `retail-store-infra`.
- **Edge Security:** `ingress.yaml` attaches the regional AWS WAFv2 ACL directly to `retail-store-alb` in `istio-system`, forwarding to `istio-ingressgateway`.

---

## Observing Accurate Canary Percentages in Grafana

When `ui-stable` and `ui-canary` both select a single pod after rollout completion, mixing `reporter="source"` and `reporter="destination"` Envoy metrics causes double counting (a `50%/50%` artifact in Kiali). Use this PromQL query in **Grafana → Explore → Prometheus** to measure the true ingress traffic split:

```promql
100 * sum(rate(istio_requests_total{reporter="source",destination_service_namespace="retail-dev",destination_service_name=~"ui-.*"}[1m])) by (destination_service_name)
/
scalar(sum(rate(istio_requests_total{reporter="source",destination_service_namespace="retail-dev",destination_service_name=~"ui-.*"}[1m])))
```

![Grafana Canary Traffic Graph](https://raw.githubusercontent.com/mataz96/retail-store-infra/main/docs/screenshots/06-grafana-canary.png)

---

## Common Operations

```bash
# Deploy both Argo CD applications
kubectl apply -f argocd/app-dev.yaml
kubectl apply -f argocd/app-prod.yaml

# Watch a live Canary rollout
kubectl argo rollouts get rollout ui -n retail-dev --watch

# Promote a paused Canary rollout (from 20% -> 50% -> 100%)
kubectl argo rollouts promote ui -n retail-dev

# Abort and roll back immediately
kubectl argo rollouts abort ui -n retail-dev

# Force Argo CD hard refresh
kubectl annotate application retail-store-dev -n argocd argocd.argoproj.io/refresh=hard --overwrite

# Validate Helm rendering locally
helm template retail-store-dev charts/retail-store -f charts/retail-store/values-dev.yaml
helm template retail-store-prod charts/retail-store -f charts/retail-store/values-prod.yaml
```

---

## Cluster Snapshot

![EKS Nodes, Pods, and External Secrets](https://raw.githubusercontent.com/mataz96/retail-store-infra/main/docs/screenshots/07-eks-pods-secrets.png)

For full architecture diagrams, Terraform infrastructure, security proofs, and safe teardown instructions, see **[retail-store-infra](https://github.com/mataz96/retail-store-infra)**.
