# Docker Hub and Flux deployment

The custom image contains the React portal and ASP.NET Core API together.
PostgreSQL 17.7 and Keycloak 26.8.2 are separate vendor services, not additional
application builds. The Helm chart deploys the portal/API; the infrastructure YAML deploys dedicated
PostgreSQL and Keycloak services.
The Compose database, identity credentials and `start-dev` are development-only.

## Build and publish

The Container images workflow builds on native AMD64 and ARM64 runners.
Pull requests build and validate both images without registry credentials.
Publishing loads and pushes the exact images validated in that workflow run.

1. Create `bojewell/saas-platform` on Docker Hub with your chosen visibility.
   Use a private repository if the application image must remain private.
2. In SaaS Platform repository Settings > Secrets and variables > Actions, add
   repository secret `DOCKERHUB_TOKEN` (Docker Hub access token with Read/Write).
   Optional variables `DOCKERHUB_USERNAME` and `DOCKERHUB_NAMESPACE` default to
   `bojewell`. Never commit the token or paste it into a pull request.
3. Merge the changes after both Platform CI and Container images pass.
4. Run Actions > Container images > Run workflow on main; enable `publish`.
   Verify Platform CI succeeded for that same main commit before publishing.
5. The image tag is `docker.io/bojewell/saas-platform:sha-<full Git commit>`.
   The run summary and published-image-manifest artifact record the registry
   digest. Both linux/amd64 and linux/arm64 must appear. No latest tag is used.

A successful build alone does not mean the image was pushed. Confirm the publish
job succeeded. Keep the architecture tags available: the combined manifest
references their contents. Use a previous successfully published commit tag to
roll back the application; database changes may require a separate restore.

## Cluster prerequisites

The supplied HelmRelease is deliberately suspended and contains placeholders.
The infrastructure is also suspended until storage and Secrets are configured.

- Namespace `saas-platform` already exists in the current cluster GitOps repo.
- The PostgreSQL StatefulSet initializes separate platform and Keycloak databases
  and roles on its first start. Fill the matching secret values described in
  `deploy/gitops/infrastructure/secrets.example.yaml` using your secret manager.
  Updating these Secrets later does not rotate existing database passwords;
  coordinate SQL role password rotation with application Secrets.
- The included Keycloak Deployment uses production `start`, PostgreSQL and the
  `/identity` path. Its HTTPRoute handles that path ahead of the application
  catch-all. NetworkPolicy limits HTTP ingress to the gateway namespace;
  management port 9000 has no Service. The image builds its server configuration
  at startup and therefore needs a writable container filesystem.
- Realm `saas` and confidential client `saas-portal` are imported on first start.
  The redirect URI is `https://portal.brett-oj.com/signin-oidc`. Configure SMTP
  in the realm before registration: email verification is enabled. Replace the
  bootstrap admin with a permanent named administrator and remove bootstrap
  credentials from the Secret afterward. Existing realms are not overwritten
  by subsequent imports: use the Keycloak admin interface for later changes.
  Keep the realm JSON `${OIDC_CLIENT_SECRET}` placeholder literal; do not enable
  Flux postBuild substitution on this infrastructure without escaping it.
- Create Secret `saas-platform-secrets` in namespace `saas-platform` with keys
  `ConnectionStrings__Platform` (Npgsql connection string) and
  `Oidc__ClientSecret`. Use External Secrets or encrypted SOPS manifests; do
  not put real values in Git. Supply the database connection with the database
  provider's required TLS options.
- For a private Docker Hub repository create `registry-read` in that namespace
  using a read-only registry credential. Remove imagePullSecrets for a public
  repository if no credential is needed.
- The `local-storage` class has no dynamic provisioner. Supply a retained local
  PV with at least 1Gi, RWO, correct node affinity and claimRef
  `saas-platform/saas-platform-keys`. Prepare its directory writable by UID/GID
  1654. Back up these ASP.NET data-protection keys. They must survive upgrades.
  Local storage pins the application to its storage node and is not HA.
- Check Istio injection policy. The existing namespace enables injection.
  The migration Job must terminate successfully: use supported native sidecars,
  or disable injection for this Job with a compatible mesh traffic policy.
  Verify PostgreSQL connectivity under the cluster's actual mTLS policy.
- Update the gateway's `portal.brett-oj.com` listener allowedRoutes namespace
  selector: it currently permits `portal`, whereas this release uses
  `saas-platform`. Preserve the portfolio and rme listeners.
- Ensure DNS resolves from browsers AND pods and the certificate is ready.
  The API needs HTTPS access to the external OIDC issuer, including hairpin
  routing when that hostname resolves to the external gateway.
- Set trustedProxyNetworks to the actual gateway source ranges, and egress to
  the external identity destination ranges (443). Infrastructure NetworkPolicy
  separately permits the platform and migration Job to reach PostgreSQL. Confirm how your CNI applies
  policies before/after Service NAT. Empty chart egress blocks the external identity endpoint.

## Connect Flux

1. Copy `deploy/gitops/`, including its infrastructure folder, into a new
   `saas-platform/` folder in
   `BrettOJ/tf-az-landing-zone-l3-k8s`.
2. The SaaS source repo is private. Create a read-only GitHub deploy key for it
   and a Flux SSH Secret `saas-source-auth` in `flux-system` containing
   `identity`, `identity.pub`, and verified `known_hosts`. An existing deploy
   key scoped to the cluster repository will not grant SaaS source access.
3. Fill `infrastructure/volumes.example.yaml` with the real node name and add it
   to `infrastructure/kustomization.yaml`. On that node create directories:
   ```sh
   sudo install -d -o 999 -g 999 -m 0700 /var/lib/saas-platform/postgres
   sudo install -d -o 1654 -g 1654 -m 0700 /var/lib/saas-platform/keys
   ```
   Provision Secrets securely; never include secrets.example.yaml as-is.
   Copy `bootstrap.example.yaml` to the cluster repo root as `saas-sync.yaml`
   and add that file to its root kustomization resources. Keep the HelmRelease
   suspended until prerequisites and the published tag are configured.
4. Commit the concrete image tag, authority, network settings and gateway
   adjustment. Resume saas-infrastructure first by setting its suspend to false.
   Once PostgreSQL and Keycloak are ready, set the HelmRelease suspend to false.
   Flux runs the migration hook before starting the application.
5. Check:
   ```sh
   flux get sources git -A
   flux get helmreleases -n saas-platform
   kubectl get pods,pvc,jobs -n saas-platform
   kubectl get httproute -n saas-platform
   ```
   Require Ready HelmRelease, Bound PVC, completed migration, and HTTPRoute
   Accepted/ResolvedRefs. Test login, registration and tenant creation over HTTPS.

Deployments remain single-replica while using a local RWO key volume. Back up the
database before upgrades; Helm rollback cannot undo database migrations.
