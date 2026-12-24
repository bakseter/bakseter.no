---
title: "WHPAH: a small Kubernetes platform on Hetzner"
description: "A beginner-friendly guide to running Talos Linux, OpenTofu, Cilium, Envoy Gateway and Argo CD on a small ARM cluster."
---

[WHPAH](https://github.com/bakseter/whpah) — **We Have Platform At Home** — is a small Kubernetes platform for people who want to learn cloud-native infrastructure without operating a large homelab. It replaces the project's original k3s/MicroOS setup with Talos Linux and OpenTofu.

This guide explains what gets created and how to deploy it for the first time. It is intentionally a **small, non-HA platform**, not a production reference architecture.

## What you get

The default cluster has three ARM64 virtual machines in Hetzner Cloud:

- one control plane, which runs Kubernetes and etcd;
- two workers, which run your applications;
- a private network for traffic between the machines.

Talos Linux is the operating system on every machine. It is immutable and API-managed: there is no SSH shell to configure and no Packer image pipeline to maintain. OpenTofu creates the machines, network, firewall and Talos configuration.

The platform also installs:

- **Cilium** for pod networking and network policy;
- **Hetzner Cloud Controller Manager** for node and route integration;
- **Envoy Gateway** for HTTP/HTTPS ingress using Gateway API;
- **cert-manager** for Let's Encrypt certificates;
- **Argo CD** for GitOps;
- **Sealed Secrets** for encrypting application secrets in Git.

Storage is optional. You can use node-local volumes with Rancher Local Path Provisioner or separately billed Hetzner Cloud Volumes. **CloudNativePG is not installed.**

## Before you start

You need:

- a Hetzner Cloud account and project;
- a Hetzner API token with read/write access;
- a domain and access to its DNS records;
- a public Git repository for your configuration and applications;
- [OpenTofu](https://opentofu.org/) 1.11 or newer;
- `kubectl` and `talosctl` for administering the cluster;
- [Helm](https://helm.sh/) if you want to run the chart render checks.

You should also be comfortable running commands in a terminal and editing YAML/HCL files. No prior Talos experience is required, but Kubernetes basics such as pods, Deployments, Services and namespaces will help.

### Cost and availability warning

The three servers and their public IPv4 addresses cost money every month. Check current Hetzner pricing before applying. Optional Hetzner Volumes and snapshots can add more cost.

The default has **one control plane**, single-replica platform services, direct worker-IP ingress and no replicated storage. A control-plane or worker failure can interrupt the cluster or your applications. Use it for learning and small experiments, not for workloads that require high availability.

## 1. Get the configuration

Fork or clone [the WHPAH repository](https://github.com/bakseter/whpah), then enter it:

```bash
git clone https://github.com/bakseter/whpah.git
cd whpah
```

Create your local variables file without making it world-readable:

```bash
umask 077
cp tofu/terraform.tfvars.example tofu/terraform.tfvars
chmod 600 tofu/terraform.tfvars
```

Open `tofu/terraform.tfvars` and set at least:

```hcl
hcloud_token = "<your-hetzner-read-write-token>"

admin_source_cidrs = [
  "203.0.113.10/32", # replace with your public IP
]

git_repository_url = "https://github.com/<you>/whpah.git"
argocd_host        = "argocd.example.com"
letsencrypt_email  = "you@example.com"

git_revision = "<a-commit-or-tag-you-have-reviewed>"
deploy_addons = false

enable_local_path_provisioner = false
enable_hcloud_csi = false
```

`admin_source_cidrs` is an allowlist for the Kubernetes API (port 6443) and Talos API (port 50000). Use your current public IP in CIDR notation, not the example address. If your IP changes, update this list or you will lock yourself out.

`argocd_host` must be a hostname you control. You will point its DNS A record at a worker later.

`git_revision` must identify a commit or tag you have reviewed. The second deployment stage rejects the mutable value `HEAD` so Argo CD cannot accidentally deploy an unreviewed revision.

### Protect the OpenTofu state

The state contains cluster credentials and the Hetzner token. Create a long, random encryption passphrase and store it outside Git:

```bash
printf 'TF_VAR_state_encryption_passphrase=%q\n' 'replace-with-a-long-random-passphrase' > tofu/state.env
chmod 600 tofu/state.env
source tofu/state.env
```

Keep `tofu/terraform.tfvars`, `tofu/state.env` and `tofu/terraform.tfstate` private. Back them up securely. For anything important, configure an encrypted remote state backend instead of relying only on a laptop.

## 2. Deploy the cluster first

Initialize OpenTofu and inspect the plan:

```bash
tofu -chdir=tofu init
source tofu/state.env
tofu -chdir=tofu plan
```

With `deploy_addons = false`, the first apply:

1. imports the pinned ARM64 Talos image using a temporary rescue server;
2. creates the private network, firewall and three servers;
3. bootstraps Talos and Kubernetes;
4. installs Cilium and Hetzner Cloud Controller Manager.

Apply it only after reviewing the planned resources:

```bash
tofu -chdir=tofu apply
```

The image importer is alpha-quality upstream. Afterward, check the Hetzner project for temporary importer resources. The Talos snapshot has destroy protection enabled; remove that protection deliberately if you later want to delete it.

Save the generated credentials outside the repository:

```bash
install -d -m 700 "$HOME/.talos" "$HOME/.kube"
tofu -chdir=tofu output -raw talosconfig > "$HOME/.talos/config"
tofu -chdir=tofu output -raw kubeconfig > "$HOME/.kube/whpah-config"
chmod 600 "$HOME/.talos/config" "$HOME/.kube/whpah-config"

export TALOSCONFIG="$HOME/.talos/config"
export KUBECONFIG="$HOME/.kube/whpah-config"

talosctl get members
kubectl get nodes -o wide
kubectl get pods -A
```

At this point you have a Kubernetes cluster, but not yet the ingress and GitOps add-ons.

## 3. Install the platform add-ons

Push your reviewed configuration to your Git repository and record its commit hash. Set that hash as `git_revision`, then change:

```hcl
deploy_addons = true
```

Run the plan and apply again:

```bash
tofu -chdir=tofu plan
tofu -chdir=tofu apply
```

This stage waits for Cilium and Hetzner CCM to become ready, then installs Envoy Gateway, cert-manager, Sealed Secrets, Argo CD and the root ApplicationSet. Another rollout check waits for the Envoy controller and data plane.

## 4. Connect DNS and open Argo CD

List the worker addresses:

```bash
tofu -chdir=tofu output worker_ipv4_addresses
```

Create an A record for `argocd.example.com` (or your chosen `argocd_host`) pointing to one of those workers. With multiple workers you can use round-robin DNS, but there is no automatic failover between worker IPs.

Get the initial Argo CD admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d; printf '\n'
```

Open `https://argocd.example.com` and sign in with username `admin` and that password. If DNS or the certificate is not ready yet, use a temporary port-forward instead:

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:80
```

Then visit `http://localhost:8080`.

Configure your OIDC provider and disable the local admin user once you have confirmed access. Do not leave the dashboard publicly accessible with only the initial credentials.

## 5. Deploy your first application

Argo CD watches these directories in your Git repository:

```text
manifests/applications/*
manifests/cluster-addons/*
```

Each immediate child directory becomes one Application. Nested YAML files are included recursively. Directory names must be unique because they also determine Application and namespace names.

For a minimal web application, create `manifests/applications/hello/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello
  namespace: hello
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hello
  template:
    metadata:
      labels:
        app: hello
    spec:
      containers:
        - name: hello
          image: nginx:1.29.5
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 10m
              memory: 16Mi
            limits:
              memory: 64Mi
---
apiVersion: v1
kind: Service
metadata:
  name: hello
  namespace: hello
spec:
  selector:
    app: hello
  ports:
    - port: 80
      targetPort: 80
```

Create `manifests/applications/hello/httproute.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: hello
  namespace: hello
spec:
  parentRefs:
    - name: public
      namespace: envoy-gateway-system
      sectionName: https
  hostnames:
    - hello.example.com
  rules:
    - backendRefs:
        - name: hello
          port: 80
```

The shared Gateway currently has an HTTPS listener only for `argocd_host`. For another hostname, add an HTTPS listener and certificate reference in `tofu/manifests/envoy-gateway.yaml` and apply that OpenTofu change, or use a wildcard hostname with a DNS-01 issuer. Then point `hello.example.com` at a worker and commit both application files.

Argo CD creates the `hello` namespace, Deployment and Service automatically. HTTP redirects to HTTPS, and cert-manager handles the ACME HTTP-01 challenge through temporary HTTPRoutes.

## Optional: node-local storage

For simple persistent volumes, Local Path Provisioner can use a dedicated partition on each worker. It must be enabled **before the first cluster apply**, because changing the disk layout later cannot repartition existing machines.

Set:

```hcl
enable_local_path_provisioner = true
local_path_layout_id = "<64-character-fingerprint>"
deploy_addons = false
```

Run `tofu plan`. If the fingerprint is missing or wrong, the layout guard prints the expected value. Copy that exact value into `local_path_layout_id` and keep it unchanged for every later apply.

Applications must explicitly request the class:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
  namespace: hello
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 2Gi
```

The class uses node-affine `local` volumes, `WaitForFirstConsumer` and `reclaimPolicy: Retain`. It is not the default StorageClass, and expansion is disabled.

**Local data is not replicated or backed up.** If the worker or disk fails, the data can be lost. `Retain` only prevents automatic cleanup when a PVC is deleted. Use application-level backups and avoid critical single-copy databases here without a recovery plan.

For independently billed zonal block storage, use `enable_hcloud_csi = true` and `storageClassName: hcloud-volumes` instead. That is also not replicated or a backup.

## Operating and cleanup

Run the local checks before changing infrastructure:

```bash
tofu -chdir=tofu fmt -check -recursive
tofu -chdir=tofu init -backend=false
TF_VAR_hcloud_token=dummy \
TF_VAR_admin_source_cidrs='["203.0.113.10/32"]' \
TF_VAR_state_encryption_passphrase=dummy-passphrase-123 \
  tofu -chdir=tofu validate
./scripts/render.sh
```

Changing `talos_version`, `kubernetes_version` or the image does **not** upgrade existing servers in place. Follow Talos's upgrade procedure and test it on a disposable cluster first.

Before `tofu destroy`, review the plan carefully. It can delete servers, networking, primary IPs and the Talos snapshot. Retained volumes and backups need separate handling. The root ApplicationSet is apply-only, so it and its generated Applications remain and require deliberate manual cleanup.

## Where to go next

- Read the [WHPAH README](https://github.com/bakseter/whpah) for all configuration variables and migration notes.
- Learn [Gateway API](https://gateway-api.sigs.k8s.io/) and [Argo CD](https://argo-cd.readthedocs.io/) before adding more applications.
- Add monitoring and backups before storing anything important.
- Move to three control planes, redundant ingress and replicated or backed-up storage if you need high availability.
