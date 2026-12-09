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

## Latest list — 2026-12-09 12:20 UTC

New charts added between 2026-12-09 11:21 UTC and 2026-12-09 12:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-09T12-20-42-977377Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-09 11:37:44 | [radar-graylog](https://artifacthub.io/packages/helm/radar-base/radar-graylog) | radar-base | 0.1.0 | A Graylog Helm chart for RADAR-base. Graylog is the centralized log management… |
| 2026-12-09 11:37:45 | [radar-minio](https://artifacthub.io/packages/helm/radar-base/radar-minio) | radar-base | 0.1.0 | A MinIO(R) Helm chart for RADAR-base. MinIO is an object storage server, compat… |
| 2026-12-09 11:48:15 | [jupyter-imagepuller](https://artifacthub.io/packages/helm/jupyter-jsc/jupyter-imagepuller) | jupyter-jsc | 1.0.0 | A Helm chart for Kubernetes |
| 2026-12-09 12:04:46 | [yamtrack](https://artifacthub.io/packages/helm/quench-yamtrack/yamtrack) | quench-yamtrack | 1.0.0 | Yamtrack: track the movies, shows, anime, manga, games and books you watch and… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
