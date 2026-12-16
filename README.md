# New Helm charts

Hourly lists of charts newly added to
[ArtifactHub](https://artifacthub.io/), the discovery hub for cloud-native
packages. Charts are read from the [ArtifactHub search API](
https://artifacthub.io/docs/api/) sorted by last update; because the results
carry no creation timestamp, each candidate is checked against its package
detail endpoint, whose earliest chart version timestamp decides whether the
chart was newly tracked by ArtifactHub inside the window (a first release or
a first sync of the chart).
A GitHub Actions workflow runs every hour, fetches the charts added since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-helm-charts-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-16 08:20 UTC

New charts added between 2026-12-16 07:19 UTC and 2026-12-16 08:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-16T08-20-15-231588Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-16 07:45:10 | [cloudnative-pg-crds](https://artifacthub.io/packages/helm/foomo/cloudnative-pg-crds) | foomo | 0.1.0 | CloudNativePG Custom Resource Definitions |
| 2026-12-16 07:45:10 | [envoy-gateway-crds](https://artifacthub.io/packages/helm/foomo/envoy-gateway-crds) | foomo | 0.1.0 | Envoy Gateway core Custom Resource Definitions (Backend, EnvoyProxy, HTTPRouteF… |
| 2026-12-16 07:45:10 | [envoy-gateway-policy-crds](https://artifacthub.io/packages/helm/foomo/envoy-gateway-policy-crds) | foomo | 0.1.0 | Envoy Gateway policy Custom Resource Definitions (BackendTrafficPolicy, ClientT… |
| 2026-12-16 07:45:10 | [external-secrets-crds](https://artifacthub.io/packages/helm/foomo/external-secrets-crds) | foomo | 0.1.0 | External Secrets Operator Custom Resource Definitions |
| 2026-12-16 07:45:11 | [gateway-api-crds](https://artifacthub.io/packages/helm/foomo/gateway-api-crds) | foomo | 0.1.0 | Gateway API Custom Resource Definitions (standard channel) |
| 2026-12-16 07:45:11 | [mongodb-kubernetes-crds](https://artifacthub.io/packages/helm/foomo/mongodb-kubernetes-crds) | foomo | 0.1.0 | MongoDB Controllers for Kubernetes Custom Resource Definitions |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
