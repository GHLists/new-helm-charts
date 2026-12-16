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

## Latest list — 2026-12-16 12:20 UTC

New charts added between 2026-12-16 11:19 UTC and 2026-12-16 12:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-16T12-20-38-682581Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-16 11:28:40 | [kamaji-crds](https://artifacthub.io/packages/helm/clastix/kamaji-crds) | clastix | 0.0.0+latest | Kamaji is the Hosted Control Plane Manager for Kubernetes. |
| 2026-12-16 11:40:44 | [hlo-allocator](https://artifacthub.io/packages/helm/eclipse-aerios/hlo-allocator) | eclipse-aerios | 3.0.0 | A Helm chart for Kubernetes |
| 2026-12-16 11:40:44 | [hlo-data-aggregator](https://artifacthub.io/packages/helm/eclipse-aerios/hlo-data-aggregator) | eclipse-aerios | 3.0.0 | A Helm chart for Kubernetes |
| 2026-12-16 11:40:44 | [hlo-deployment-engine](https://artifacthub.io/packages/helm/eclipse-aerios/hlo-deployment-engine) | eclipse-aerios | 3.0.0 | A Helm chart for Kubernetes |
| 2026-12-16 11:40:44 | [hlo-fe-engine](https://artifacthub.io/packages/helm/eclipse-aerios/hlo-fe-engine) | eclipse-aerios | 3.0.0 | A Helm chart for Kubernetes |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
