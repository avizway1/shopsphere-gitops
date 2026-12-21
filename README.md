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

## Use it

```bash
git clone https://github.com/avizway1/shopsphere-gitops.git
cd shopsphere-gitops
```

Nothing needs editing. Argo CD reads this repository at `https://github.com/avizway1/shopsphere-gitops.git`, and the backup job writes to the S3 bucket `shopsphere-backups-<your AWS account ID>`, which you create in the guide's Lab 0.

Working from your own fork? Replace the user name once, then commit and push:

```bash
grep -rl avizway1 apps bootstrap | xargs sed -i.bak "s#avizway1#<your-github-user>#g" && find . -name '*.bak' -delete
```

The full step-by-step guide is the **ShopSphere Capstone** (Aviz Academy).
