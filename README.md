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

## Latest list — 2026-12-14 22:21 UTC

New charts added between 2026-12-14 21:22 UTC and 2026-12-14 22:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-14T22-21-36-044722Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-14 21:39:07 | [uchiyomi](https://artifacthub.io/packages/helm/alekc/uchiyomi) | alekc | 0.1.0 | Self-hosted manga and webtoon reader with automatic downloads, scanlator prefer… |
| 2026-12-14 21:54:50 | [autotouch-cli](https://artifacthub.io/packages/helm/autotouch/autotouch-cli) | autotouch | 0.1.0 | Official Helm chart for running the Autotouch AI CLI in Kubernetes as a CronJob… |
| 2026-12-14 22:02:42 | [tubearchivist](https://artifacthub.io/packages/helm/quench-tubearchivist/tubearchivist) | quench-tubearchivist | 1.0.2026121400 | TubeArchivist: a self-hosted YouTube archive that subscribes to channels and pl… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
