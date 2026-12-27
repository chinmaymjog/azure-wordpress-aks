# ☁️ Azure WordPress on AKS

A containerized WordPress deployment for Azure Kubernetes Service - the application layer for the [azure-wordpress-aks-infra](https://github.com/chinmaymjog/azure-wordpress-aks-infra) platform. WordPress is the reference workload; the point of this repo is the platform pattern around it: a layered container build and a Helm chart driving Kubernetes deployment.

## System Docs

- Project specification: [docs/project-spec.md](docs/project-spec.md)
- Architecture decisions: [docs/architecture.md](docs/architecture.md)
- Execution tracker: [docs/tasks.md](docs/tasks.md)

## 📦 Structure

```
containers/
  docker-base/     # Hardened WordPress + PHP-FPM/Apache runtime image
  static-assets/    # Common pool of themes/plugins, packaged separately
                     # so content updates don't require rebuilding the base
charts/
  Dockerfile         # Site image: docker-base + static-assets + this site's
                      # own wp-content
  deploy/             # The Helm chart itself
  src/                 # This site's wp-config.php and wp-content overrides
  pkg-mgr/              # Which of static-assets' plugins/themes this site ships
scripts/
  db-create, db-dump, db-restore,       # MySQL lifecycle
  fileshare-create, file-upload,        # Azure Files provisioning
  container-create, assets-sync         # Blob snapshot storage, env-to-env asset sync
.github/workflows/
  helm-lint.yml   # helm lint + helm template on every push/PR - no cloud
                # credentials needed
```

See each subdirectory's own README for details. The companion
[azure-wordpress-aks-infra](https://github.com/chinmaymjog/azure-wordpress-aks-infra)
repo provisions everything this deploys onto: the AKS cluster, ACR, and
managed MySQL database.

Want automated CI/CD instead of running the commands below by hand? Check
out the [`advanced` branch](https://github.com/chinmaymjog/azure-wordpress-aks/tree/advanced)
- GitHub Actions workflows that build/push/deploy via OIDC, with a
dev/preprod/prod environment model.

## 🏗️ How It Fits Together

```mermaid
graph LR
    A[docker-base image] --> C[site image]
    B[static-assets image] --> C
    C -->|az acr build| D[Azure Container Registry]
    D -->|kubelet AcrPull identity| E[AKS]
    F[Helm chart] -->|helm upgrade| E
    E --> G[Azure Files PVC]
    E --> H[Azure MySQL Flexible Server]
```

- AKS pulls images via its kubelet identity's `AcrPull` role (see the infra repo) - no image pull secret needed.
- WordPress uploads persist on an Azure Files share mounted as a PVC, shared across web replicas.

## 🚀 Local Development

```bash
cd charts
docker compose up --build
```

Before the first run copy `.env.example` to `.env` (git-ignored) and set
`MYSQL_ROOT_PASSWORD` (for example `openssl rand -hex 16`); compose refuses to
start without it. The same applies to `containers/docker-base`.

Brings up MySQL and the site image locally at `http://localhost`. This
builds `charts/Dockerfile`, which has no default base images: you must pass
`STATIC_ASSETS_IMAGE` and `DOCKER_BASE_IMAGE` explicitly, pinned to a version
tag or digest (not `:latest`). With compose, export them first:
```bash
export STATIC_ASSETS_IMAGE=<registry>/static-assets:<tag>
export DOCKER_BASE_IMAGE=<registry>/docker-base:<tag>
```
With plain `docker build`, use `--build-arg STATIC_ASSETS_IMAGE=... --build-arg DOCKER_BASE_IMAGE=...`.

`docker-base` pins wp-cli (`WP_CLI_VERSION`) and verifies its published
sha512 (`WP_CLI_SHA512`); override both `--build-arg`s together to upgrade.

## ☁️ Deploy to Your AKS Cluster

You need `az`, `terraform`, `docker`, `kubectl` and `helm`. First deploy
[azure-wordpress-aks-infra](https://github.com/chinmaymjog/azure-wordpress-aks-infra).
Then run everything below from this repo's root, in one shell, from a machine
whose public IP is in `authorized_ip_range`:
```bash
INFRA=../azure-wordpress-aks-infra   # your clone of the infra repo
PROJECT=<project>                    # as set in its global.auto.tfvars
source $INFRA/.env                   # Terraform needs these to read its state

ACR_NAME=$(terraform -chdir=$INFRA/hub output -raw acrname)
DB_HOST=$(terraform -chdir=$INFRA/database output -raw mysql_fqdn)
DB_SERVER=$(terraform -chdir=$INFRA/database output -raw mysql_server_name)
DB_RG=$(terraform -chdir=$INFRA/database output -raw resource_group_name)
STORAGE_ACCOUNT=$(terraform -chdir=$INFRA/database output -raw storage_account_name)
DB_USER=$(az keyvault secret show --vault-name kv-$PROJECT-hub-eus2 --name mysql-$PROJECT-main-user --query value -o tsv)
DB_PASS=$(az keyvault secret show --vault-name kv-$PROJECT-hub-eus2 --name mysql-$PROJECT-main-secret --query value -o tsv)
```

### 1. Build & push the three images
The registry only accepts your IP, so build here and not with `az acr build`,
whose build agents are outside that allow list.
```bash
TAG=v1.0.0   # use a unique, immutable tag per build, not "latest"
REGISTRY=$ACR_NAME.azurecr.io
az acr login --name "$ACR_NAME"

docker build --platform linux/amd64 -t $REGISTRY/docker-base:$TAG containers/docker-base
docker build --platform linux/amd64 -t $REGISTRY/static-assets:$TAG containers/static-assets
docker build --platform linux/amd64 -t $REGISTRY/wordpress:$TAG \
  --build-arg STATIC_ASSETS_IMAGE=$REGISTRY/static-assets:$TAG \
  --build-arg DOCKER_BASE_IMAGE=$REGISTRY/docker-base:$TAG \
  charts

docker push $REGISTRY/docker-base:$TAG
docker push $REGISTRY/static-assets:$TAG
docker push $REGISTRY/wordpress:$TAG
```

### 2. Prepare the database and file share
Create the database:
```bash
az mysql flexible-server db create --resource-group "$DB_RG" --server-name "$DB_SERVER" --database-name wordpress
```

Create the share, its `uploads` folder and the `.htaccess` file the pod mounts:
```bash
STORAGE_KEY=$(az storage account keys list --account-name "$STORAGE_ACCOUNT" --query '[0].value' -o tsv)
./scripts/fileshare-create --staccount "$STORAGE_ACCOUNT" --stkey "$STORAGE_KEY" --stfileshare wordpress --dir uploads
az storage file upload --account-name "$STORAGE_ACCOUNT" --account-key "$STORAGE_KEY" \
  --share-name wordpress --source containers/docker-base/src/sample.htaccess --path wordpress.htaccess
```

Let the cluster reach the storage account. Print the node subnet ID:
```bash
az network vnet subnet show --resource-group rg-aks-$PROJECT-main-eus2 \
  --vnet-name vnet-aks-$PROJECT-main-eus2 --name subnet-aks-$PROJECT-main-eus2 --query id -o tsv
```
In the infra repo, set `storage_subnet_ids = ["<that ID>"]` in
`database/database-main-terraform.tfvars`, then run `./deploy.sh db apply`
there. Without this the pod stays in `ContainerCreating` with a mount error.

### 3. Install the ingress controller (once per cluster)

The chart's Ingress uses the `nginx` class, and AKS has no controller for it by
default. This installs [Traefik](https://doc.traefik.io/traefik/) on the static
public IP that the infra repo created:
```bash
az aks get-credentials --resource-group rg-aks-$PROJECT-main-eus2 --name aks-$PROJECT-main-eus2 --admin

kubectl apply -f ingress/ingressclass.yaml
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm upgrade --install traefik traefik/traefik --version 43.4.0 \
  --namespace traefik --create-namespace \
  -f ingress/traefik-values.yaml \
  --set-string "service.annotations.service\.beta\.kubernetes\.io/azure-load-balancer-resource-group=rg-aks-$PROJECT-main-eus2" \
  --set-string "service.annotations.service\.beta\.kubernetes\.io/azure-pip-name=inbound-aks-$PROJECT-main-eus2"

kubectl get service traefik -n traefik --watch   # Ctrl+C once EXTERNAL-IP appears
```
`EXTERNAL-IP` must equal the infra repo's `ingress_public_ip` output
(`terraform -chdir=$INFRA/aks output -raw ingress_public_ip`). Without a domain of your
own, use `<that-ip>.nip.io` as the host below. The site is served over HTTP, and
HTTPS only with Traefik's self-signed certificate.

`--admin` uses the cluster's local admin credential. If the cluster was created
before the infra repo granted `Network Contributor`, run `./deploy.sh aks apply`
there again, or the IP stays `<pending>`.

### 4. Deploy with Helm
```bash
helm upgrade --install wordpress ./charts/deploy \
  --namespace wordpress --create-namespace \
  --set app.createNamespace=false \
  --set app.image.registry="$REGISTRY" \
  --set app.image.repository=wordpress \
  --set app.image.tag=$TAG \
  --set app.pvc.share=wordpress \
  --set "app.hosts[0].host=<your-domain-or-ip.nip.io>" \
  --set database.db_host="$DB_HOST" \
  --set database.db_name=wordpress \
  --set database.db_user="$DB_USER" \
  --set-string database.db_pass="$DB_PASS" \
  --set azureStorage.accountName="$STORAGE_ACCOUNT" \
  --set azureStorage.accountKey="$STORAGE_KEY"
```

The chart stores `db_pass` in a Secret named `<app.name>-db` (key `db-password`) and the pod reads it via `secretKeyRef`, so it does not appear in the pod spec. All `database.*` values are rendered as quoted strings, so special characters are safe.

### 5. Verify
```bash
kubectl get pods -n wordpress
kubectl get ingress -n wordpress
```
Then open `http://<your host>/` to finish the WordPress installer. Do it at once:
until then anyone who reaches the site can claim it.

## 🛡️ License
Distributed under the MIT License. See `LICENSE` in each subdirectory.

---
*Maintained by [Chinmay Jog](https://github.com/chinmaymjog) | 📖 [Read my articles on Medium](https://medium.com/@chinmaymjog)*
