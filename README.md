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

## Latest list — 2026-12-17 21:21 UTC

New charts added between 2026-12-17 20:21 UTC and 2026-12-17 21:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-17T21-21-37-738595Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-17 20:45:30 | [cluster-gitlab-runner](https://artifacthub.io/packages/helm/startx/cluster-gitlab-runner) | startx | 12.45.0 | Helm chart used to configure Gitlab-runner at the cluster level |
| 2026-12-17 20:45:31 | [cluster-ocs](https://artifacthub.io/packages/helm/startx/cluster-ocs) | startx | 11.7.97 | Helm chart used to configure Openshift Container Storage at the cluster level |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
