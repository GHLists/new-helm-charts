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

## Latest list — 2026-12-03 17:19 UTC

New charts added between 2026-12-03 16:19 UTC and 2026-12-03 17:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-03T17-19-41-711192Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-03 16:28:52 | [lidarr](https://artifacthub.io/packages/helm/t-v-charts-lidarr/lidarr) | t-v-charts-lidarr | 0.1.0 | Music collection manager for Usenet and BitTorrent users |
| 2026-12-03 16:29:02 | [kratix](https://artifacthub.io/packages/helm/syntasso/kratix) | syntasso | 0.0.1 | A Helm chart for installing Kratix (https://kratix.io) |
| 2026-12-03 16:29:06 | [cosmotech-asset-data-layer-api](https://artifacthub.io/packages/helm/cosmotech-api/cosmotech-asset-data-layer-api) | cosmotech-api | 1.0.0 | A Helm chart for the Cosmo Tech Asset Data Layer API |
| 2026-12-03 16:57:28 | [lingarr](https://artifacthub.io/packages/helm/t-v-charts-lingarr/lingarr) | t-v-charts-lingarr | 0.1.0 | Automated subtitle translation for Sonarr and Radarr libraries |
| 2026-12-03 17:05:32 | [livekit](https://artifacthub.io/packages/helm/t-v-charts-livekit/livekit) | t-v-charts-livekit | 0.1.0 | Open source WebRTC SFU, the media server behind MatrixRTC (Element Call) and si… |
| 2026-12-03 17:05:32 | [lk-jwt-service](https://artifacthub.io/packages/helm/t-v-charts-lk-jwt-service/lk-jwt-service) | t-v-charts-lk-jwt-servi… | 0.1.0 | MatrixRTC authorization service - mints LiveKit JWTs for Matrix room members |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
