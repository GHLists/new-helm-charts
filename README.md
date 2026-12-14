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

## Latest list — 2026-12-14 09:19 UTC

New charts added between 2026-12-14 08:19 UTC and 2026-12-14 09:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-14T09-19-20-526864Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-14 08:26:52 | [gateway-api-stack](https://artifacthub.io/packages/helm/quench-gateway-api-stack/gateway-api-stack) | quench-gateway-api-stack | 1.0.2026121400 | Gateway API ingress in one install: the Gateway API CRDs, Envoy Gateway as the… |
| 2026-12-14 08:27:06 | [otel-stack](https://artifacthub.io/packages/helm/quench-otel-stack/otel-stack) | quench-otel-stack | 1.0.2026121400 | OpenTelemetry in one install: the OpenTelemetry Operator (auto-instrumentation… |
| 2026-12-14 09:17:34 | [appsec-stack](https://artifacthub.io/packages/helm/quench-appsec-stack/appsec-stack) | quench-appsec-stack | 1.0.2026121400 | Application security in one install: DefectDojo as the place findings land and… |
| 2026-12-14 09:17:41 | [autoscaling-stack](https://artifacthub.io/packages/helm/quench-autoscaling-stack/autoscaling-stack) | quench-autoscaling-stack | 1.0.2026121400 | Kubernetes autoscaling in one install: metrics-server for the resource metrics… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
