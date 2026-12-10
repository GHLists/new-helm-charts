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

## Latest list — 2026-12-10 10:23 UTC

New charts added between 2026-12-10 09:20 UTC and 2026-12-10 10:23 UTC.

[Full CSV](data/new-helm-charts-2026-12-10T10-23-03-110352Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-10 09:33:28 | [karakeep](https://artifacthub.io/packages/helm/quench-karakeep/karakeep) | quench-karakeep | 1.0.2026121000 | Karakeep: bookmark-everything app for links, notes and images, with full-text s… |
| 2026-12-10 09:45:51 | [emuplane](https://artifacthub.io/packages/helm/emuplane/emuplane) | emuplane | 0.14.0 | Emuplane - the console, control API and gateway in front of MiniStack |
| 2026-12-10 09:45:51 | [ministack](https://artifacthub.io/packages/helm/emuplane/ministack) | emuplane | 0.14.0 | MiniStack, the local AWS emulator Emuplane fronts |
| 2026-12-10 10:04:34 | [tautulli](https://artifacthub.io/packages/helm/quench-tautulli/tautulli) | quench-tautulli | 1.0.2026121000 | Tautulli: monitoring, history, statistics and notifications for a Plex Media Se… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
