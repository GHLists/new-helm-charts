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

## Latest list — 2026-12-03 16:19 UTC

New charts added between 2026-12-03 15:21 UTC and 2026-12-03 16:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-03T16-19-27-79042Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-03 15:30:13 | [azimuth-caas-operator](https://artifacthub.io/packages/helm/azimuth-caas-operator/azimuth-caas-operator) | azimuth-caas-operator | 0.24.4 | Helm chart for deploying the Azimuth Cluster-as-a-Service operator. |
| 2026-12-03 15:34:36 | [libretranslate](https://artifacthub.io/packages/helm/t-v-charts-libretranslate/libretranslate) | t-v-charts-libretransla… | 0.1.0 | Self-hosted, offline-capable translation API |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
