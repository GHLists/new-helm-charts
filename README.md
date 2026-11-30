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

## Latest list — 2026-11-30 21:19 UTC

New charts added between 2026-11-30 20:20 UTC and 2026-11-30 21:19 UTC.

[Full CSV](data/new-helm-charts-2026-11-30T21-19-40-497223Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-11-30 20:21:33 | [qrep](https://artifacthub.io/packages/helm/ibm-helm/qrep) | ibm-helm | 1.0.0 | Helm chart to deploy QRep for a Db2 instance |
| 2026-11-30 20:21:33 | [qrep-rbac](https://artifacthub.io/packages/helm/ibm-helm/qrep-rbac) | ibm-helm | 1.0.0 | Helm chart for QRep shared RBAC resources |
| 2026-11-30 20:55:56 | [flyte-devbox](https://artifacthub.io/packages/helm/flyte/flyte-devbox) | flyte | 0.1.0 | A Helm chart for the Flyte local demo cluster |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
