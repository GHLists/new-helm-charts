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

## Latest list — 2026-12-11 16:21 UTC

New charts added between 2026-12-11 15:19 UTC and 2026-12-11 16:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-11T16-21-31-867123Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-11 15:33:44 | [ibm-integration-monitoring](https://artifacthub.io/packages/helm/ibm-helm/ibm-integration-monitoring) | ibm-helm | 1.0.3 | Helm chart for the IBM Integration end-to-end monitoring operator, for non-Open… |
| 2026-12-11 15:41:09 | [dps-dsx-agent](https://artifacthub.io/packages/helm/gpu-operator/dps-dsx-agent) | gpu-operator | 0.10.1 | NVIDIA DPS DSX Exchange integration agent |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
