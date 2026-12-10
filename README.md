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

## Latest list — 2026-12-10 21:20 UTC

New charts added between 2026-12-10 20:21 UTC and 2026-12-10 21:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-10T21-20-53-213662Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-10 20:38:54 | [cluster-lasuite](https://artifacthub.io/packages/helm/startx/cluster-lasuite) | startx | 21.3.430 | Helm chart used to install the La Suite numerique operator (lsn-operator) and t… |
| 2026-12-10 20:38:57 | [cluster-opensearch](https://artifacthub.io/packages/helm/startx/cluster-opensearch) | startx | 21.3.430 | Helm chart used to deploy the OpenSearch operator and the cluster prerequisites… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
