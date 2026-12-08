# helm-charts

Reusable Helm charts, published to `oci://ghcr.io/cristianpsg/charts`.

## generic-service

A Deployment, Service and optional Ingress for a stateless HTTP service. The defaults run as a non-root user with a read-only root filesystem and probe `/health`.

Minimum values:

```yaml
image:
  repository: ghcr.io/cristianpsg/my-service
  tag: "1.0.0"
```

Common overrides: `containerPort`, `env`, `envFrom`, `ingress`, `resources`, `imagePullSecrets`, `readinessProbe`, `livenessProbe`, `volumes`, `volumeMounts`. See [values.yaml](charts/generic-service/values.yaml).

## Releasing

1. Open a PR with a `feat:` or `fix:` title. CI lints and renders the charts.
2. Squash merge. release-please opens a release PR.
3. Merge the release PR to publish the chart.

Requires Settings > Actions > General: allow GitHub Actions to create and approve pull requests.
