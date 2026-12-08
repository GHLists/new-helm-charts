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

## Latest list — 2026-12-08 22:19 UTC

New charts added between 2026-12-08 21:19 UTC and 2026-12-08 22:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-08T22-19-19-268203Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-08 21:30:55 | [app](https://artifacthub.io/packages/helm/devopscoop/app) | devopscoop | 0.8.0 | A generic, reusable application chart for Kubernetes — extends the default helm… |
| 2026-12-08 21:33:38 | [spoolman](https://artifacthub.io/packages/helm/quench-spoolman/spoolman) | quench-spoolman | 1.0.0 | Spoolman: keeps track of 3D-printer filament spools, filaments and vendors, wit… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
