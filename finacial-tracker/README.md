# Portfolio on the Jetson cluster

The existing root reconciler owns the namespace and local-storage class. It creates a separate Flux Kustomization named portfolio watching this directory. Keep the existing directory spelling. No second bootstrap or Git source is required.

## Prepare before merge

Back up any existing data first. Browser versions: Settings → Export JSON backup, then import after the new dashboard is ready. The original SQLite database is not migrated. Keep its PVC. If an existing PostgreSQL claim is already bound, stop and adapt the storage template to that claim; do not move a live database to a new node.

1. Run `kubectl get nodes -L kubernetes.io/hostname` and choose a schedulable node with at least 5 GiB free on persistent disk. On that node, prepare a NEW empty directory:

```bash
sudo install -d -m 0700 -o 999 -g 999 /var/lib/portfolio-postgres
```

The static PV is reserved for data-portfolio-postgres-0 and retained on removal. Local storage is tied to this host; 5 GiB is advertised capacity, not a filesystem quota. Keep backups off-node. Do not change POSTGRES_NODE after initialization.

2. Check the namespace and credentials. For a fresh installation only, use Bash in a terminal with kubectl. Skip creation of any existing Secret; verify its keys instead. Save passwords in your password manager. Use different strong passwords. Never commit them. The database roles are created on first initialization only.

```bash
kubectl get ns portfolio
kubectl -n portfolio get secrets
read -rsp 'Web password: ' web; echo
read -rsp 'Postgres admin password: ' admin; echo
read -rsp 'Database app password: ' app; echo
printf 'PORTFOLIO_PASSWORD=%s\n' "$web" | kubectl -n portfolio create secret generic portfolio-auth --from-env-file=/dev/stdin
printf 'POSTGRES_PASSWORD=%s\nPGAPP_PASSWORD=%s\n' "$admin" "$app" | kubectl -n portfolio create secret generic portfolio-postgres-auth --from-env-file=/dev/stdin
unset web admin app
```

If Docker Hub repositories are private, create dockerhub-auth in portfolio with read-only registry credentials and add imagePullSecrets to both pod templates before merging. The GitHub build token is not a cluster pull secret.

3. Set the two required values (PowerShell or Bash). Use your lowercase Docker Hub namespace and the exact hostname label from step 1. GitHub Actions settings are not available to Flux.

```sh
kubectl -n flux-system create configmap portfolio-settings --from-literal=DOCKERHUB_USERNAME=yourusername --from-literal=POSTGRES_NODE=jetson-02
```

## Deploy and check

Merge the GitOps PR. Flux automatically reconciles main. To trigger it immediately:

```sh
flux reconcile kustomization flux-system --with-source
flux reconcile kustomization portfolio
flux get kustomizations
kubectl -n portfolio get pods,pvc,svc
kubectl -n portfolio port-forward svc/portfolio-tracker 8080:80
```

Open http://localhost:8080 as portfolio. No public ingress. Check the PostgreSQL and web logs if readiness fails. For future releases update only newTag in this folder's kustomization.yaml to the verified sha- tag. Revert that tag commit to roll back the web deployment. The PostgreSQL mirror uses a mutable major-version tag; restart/upgrade the DB separately with a backup.
