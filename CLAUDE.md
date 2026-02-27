# CLAUDE.md — AI Assistant Guide for argocd-test

## Project Overview

This is a **GitOps repository** that manages Kubernetes infrastructure using [ArgoCD](https://argo-cd.readthedocs.io/). It follows the GitOps principle: this repository is the single source of truth for the cluster's desired state. ArgoCD continuously watches this repo and reconciles any drift.

**Current scope:** A monitoring stack (Prometheus + Grafana) deployed via Helm.

---

## Repository Structure

```
argocd-test/
├── CLAUDE.md            # This file
└── monitoring/
    └── app.yaml         # ArgoCD Application manifest for kube-prometheus-stack
```

There is no application source code — only declarative Kubernetes/ArgoCD configuration.

---

## Key File: monitoring/app.yaml

This is an ArgoCD `Application` custom resource. Key fields:

| Field | Value | Notes |
|-------|-------|-------|
| `metadata.name` | `kube-prometheus-stack` | ArgoCD application name |
| `metadata.namespace` | `argocd` | Must be in the ArgoCD namespace |
| `spec.source.repoURL` | prometheus-community Helm chart repo | Official Helm chart source |
| `spec.source.chart` | `kube-prometheus-stack` | Helm chart name |
| `spec.source.targetRevision` | `61.7.0` | Pinned Helm chart version |
| `spec.destination.namespace` | `monitoring` | Where resources are deployed |
| `spec.syncPolicy.automated.prune` | `true` | Deletes resources removed from Git |
| `spec.syncPolicy.automated.selfHeal` | `true` | Re-syncs on cluster drift |
| `syncOptions: ServerSideApply=true` | enabled | Avoids CRD annotation size issues |
| `syncOptions: CreateNamespace=true` | enabled | Auto-creates the `monitoring` namespace |

### Enabled Components (Helm values)

```yaml
prometheusOperator:
  createCustomResource: true
grafana:
  enabled: true
```

---

## Development Workflow

### Making Changes

This is a configuration-only repo. Most changes involve editing YAML files:

1. **Edit** the relevant manifest (e.g., `monitoring/app.yaml`)
2. **Validate** your YAML syntax before committing (see Validation below)
3. **Commit** with a descriptive message
4. **Push** to your feature branch
5. ArgoCD will automatically detect and apply changes (no manual `kubectl apply` needed)

### Branch Strategy

- `master` / `main` — production-ready state; ArgoCD syncs from this
- `claude/<description>-<id>` — AI assistant feature branches

### Commit Message Convention

Use imperative, descriptive messages:
```
Update kube-prometheus-stack to chart version 62.0.0
Add Alertmanager configuration with PagerDuty receiver
Enable persistent storage for Prometheus
```

---

## Validation (No CI Configured)

There is no CI pipeline. Validate changes manually before pushing:

```bash
# Lint YAML syntax
yamllint monitoring/app.yaml

# Validate Kubernetes manifest structure (requires kubectl)
kubectl apply --dry-run=client -f monitoring/app.yaml

# Validate ArgoCD Application spec (requires argocd CLI)
argocd app lint monitoring/app.yaml

# Render Helm values against the chart to check for errors
helm show values kube-prometheus-stack \
  --repo https://prometheus-community.github.io/helm-charts \
  --version 61.7.0
```

---

## Common Tasks

### Upgrade the Helm Chart Version

1. Check available versions:
   ```bash
   helm search repo prometheus-community/kube-prometheus-stack --versions
   ```
2. Update `spec.source.targetRevision` in `monitoring/app.yaml`
3. Review the chart's changelog for breaking changes before upgrading

### Add a New Application

Create a new YAML file following the same ArgoCD `Application` pattern:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: <app-name>
  namespace: argocd
spec:
  project: default
  source:
    repoURL: <helm-repo-or-git-url>
    chart: <chart-name>         # for Helm sources
    targetRevision: <version>
  destination:
    server: https://kubernetes.default.svc
    namespace: <target-namespace>
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Place the file in a descriptive directory (e.g., `logging/app.yaml`, `ingress/app.yaml`).

### Customize Helm Values

Add inline values under `spec.source.helm.values` as a YAML block scalar:

```yaml
helm:
  values: |
    grafana:
      adminPassword: "changeme"
      persistence:
        enabled: true
        size: 10Gi
```

For sensitive values, use ArgoCD's `valueFiles` pointing to a Kubernetes Secret or use an external secrets manager instead of inline values.

---

## Key Conventions

1. **One Application per file** — Keep each ArgoCD Application in its own file for clarity.
2. **Pin chart versions** — Always specify `targetRevision` explicitly; never use `latest`.
3. **No raw Kubernetes manifests** — Prefer Helm charts for complex applications; use `kustomize` for simple patches.
4. **Prune + selfHeal always on** — Ensures the cluster stays in sync with this repo.
5. **Use `ServerSideApply=true`** — Required for Helm charts that include large CRDs (like Prometheus Operator).
6. **Namespace isolation** — Each application should target its own namespace.
7. **No secrets in Git** — Never commit passwords, tokens, or certificates. Use Kubernetes Secrets populated out-of-band or an external secrets operator.

---

## Infrastructure Context

- **ArgoCD namespace**: `argocd`
- **Monitoring namespace**: `monitoring`
- **Cluster**: In-cluster (`https://kubernetes.default.svc`)
- **Helm chart source**: `https://prometheus-community.github.io/helm-charts`

---

## ArgoCD Sync Behavior

Because `automated.prune: true` and `automated.selfHeal: true` are both enabled:

- Pushing a change to the target branch **automatically deploys** to the cluster within ~3 minutes (ArgoCD's default poll interval).
- Manually changing cluster resources **will be reverted** by ArgoCD's self-heal.
- Deleting a resource from this repo **will delete it from the cluster** (prune).

Be deliberate when removing resources — ArgoCD will destroy them in the cluster.
