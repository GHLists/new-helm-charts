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

## Latest list — 2026-12-10 11:21 UTC

New charts added between 2026-12-10 10:23 UTC and 2026-12-10 11:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-10T11-21-32-009775Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-10 10:33:38 | [prowlarr](https://artifacthub.io/packages/helm/quench-prowlarr/prowlarr) | quench-prowlarr | 1.0.2026121000 | Prowlarr: indexer manager and proxy for Sonarr, Radarr and the other *arr apps,… |
| 2026-12-10 11:05:10 | [jackett](https://artifacthub.io/packages/helm/quench-jackett/jackett) | quench-jackett | 1.0.2026121000 | Jackett: Torznab and TorrentPotato API proxy for Sonarr, Radarr, Lidarr and dow… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
