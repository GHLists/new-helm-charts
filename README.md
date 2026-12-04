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

## Latest list — 2026-12-04 21:19 UTC

New charts added between 2026-12-04 20:20 UTC and 2026-12-04 21:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-04T21-19-40-712235Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-04 20:30:16 | [aviz-operator](https://artifacthub.io/packages/helm/aviz-operator/aviz-operator) | aviz-operator | 0.1.0 | Kubernetes operator for Aviz ONES AI fabrics: tenants, GPU allocations and VPC… |
| 2026-12-04 20:31:14 | [cicd-subsystem-application](https://artifacthub.io/packages/helm/exordis/cicd-subsystem-application) | exordis | 0.35.1 | Base helm-chart for deployment of application as a part of subsystem |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
