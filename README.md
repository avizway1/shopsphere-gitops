# shopsphere-gitops

Everything that runs ShopSphere on Amazon EKS. Argo CD deploys this repository; nobody runs `kubectl apply` by hand.

| Folder | Owner | What it holds |
|---|---|---|
| `cluster/` | Platform team | The eksctl cluster file (node group, add-ons, Pod Identity, logging) |
| `bootstrap/` | Platform team | Applied once by hand: the root Argo CD Application and the Helm-chart repository |
| `apps/` | Platform team | One Argo CD Application per component (app of apps) |
| `foundation/` | Platform team | Namespaces, Pod Security, quotas, RBAC, the gp3 StorageClass |
| `shop/` | Backend team | Network policies, carts settings, nightly backup CronJob |
| `storefront/` | Frontend team | The UI: Rollout (canary), Service, Ingress, HPA, PDB, PodMonitor (Kustomize) |
| `loadtest/` | QA team | Black Friday traffic. Applied by hand for the test only |

Secrets (database passwords) are **not** in Git. Create them with kubectl as the guide shows.

## Before you use it

1. Create the S3 bucket and put its name in `shop/catalog-backup.yaml` (replace `shopsphere-backups-CHANGE-ME`).
2. Using your own fork? Replace `avizway1` with your GitHub user name in `bootstrap/root-app.yaml` and `apps/*.yaml`.
3. Create the two database Secrets with kubectl, then `kubectl apply -f bootstrap/`.

The full step-by-step guide is the **ShopSphere Capstone** (Aviz Academy).
