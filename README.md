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

## Latest list — 2026-12-10 12:21 UTC

New charts added between 2026-12-10 11:21 UTC and 2026-12-10 12:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-10T12-21-27-346723Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-10 12:04:53 | [autobrr](https://artifacthub.io/packages/helm/quench-autobrr/autobrr) | quench-autobrr | 1.0.2026121000 | autobrr: release automation from IRC announces and RSS feeds to download client… |
| 2026-12-10 12:04:56 | [bazarr](https://artifacthub.io/packages/helm/quench-bazarr/bazarr) | quench-bazarr | 1.0.2026121000 | Bazarr: subtitle manager for Sonarr and Radarr libraries, on SQLite. Hardened b… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
