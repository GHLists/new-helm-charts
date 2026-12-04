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

## Latest list — 2026-12-04 09:20 UTC

New charts added between 2026-12-04 08:20 UTC and 2026-12-04 09:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-04T09-20-59-739389Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-04 09:05:10 | [qbittorrent](https://artifacthub.io/packages/helm/t-v-charts-qbittorrent/qbittorrent) | t-v-charts-qbittorrent | 0.1.0 | BitTorrent client with a web UI |
| 2026-12-04 09:05:10 | [questarr](https://artifacthub.io/packages/helm/t-v-charts-questarr/questarr) | t-v-charts-questarr | 0.1.0 | Arr-inspired game manager - discover, track and automatically download the game… |
| 2026-12-04 09:05:10 | [radarr](https://artifacthub.io/packages/helm/t-v-charts-radarr/radarr) | t-v-charts-radarr | 0.1.0 | Movie collection manager for Usenet and BitTorrent users |
| 2026-12-04 09:05:10 | [rensaio](https://artifacthub.io/packages/helm/t-v-charts-rensaio/rensaio) | t-v-charts-rensaio | 0.1.0 | Manga series manager and downloader using Mihon/Tachiyomi extensions, with nati… |
| 2026-12-04 09:05:10 | [rflood](https://artifacthub.io/packages/helm/t-v-charts-rflood/rflood) | t-v-charts-rflood | 0.1.0 | rTorrent with the Flood web UI |
| 2026-12-04 09:05:10 | [sonarr](https://artifacthub.io/packages/helm/t-v-charts-sonarr/sonarr) | t-v-charts-sonarr | 0.1.0 | TV collection manager for Usenet and BitTorrent users |
| 2026-12-04 09:05:11 | [speedtest-tracker](https://artifacthub.io/packages/helm/t-v-charts-speedtest-tracker/speedtest-tracker) | t-v-charts-speedtest-tr… | 0.1.0 | Self-hosted internet speed test monitoring, scheduled runs via the Ookla Speedt… |
| 2026-12-04 09:05:12 | [themerr](https://artifacthub.io/packages/helm/t-v-charts-themerr/themerr) | t-v-charts-themerr | 0.1.0 | Theme song and trailer manager for Plex and Jellyfin using ThemerrDB |
| 2026-12-04 09:05:13 | [suwayomi](https://artifacthub.io/packages/helm/t-v-charts-suwayomi/suwayomi) | t-v-charts-suwayomi | 0.1.0 | Manga reader server running Mihon/Tachiyomi extensions |
| 2026-12-04 09:05:13 | [synapse](https://artifacthub.io/packages/helm/t-v-charts-synapse/synapse) | t-v-charts-synapse | 0.1.1 | Synapse - the Matrix homeserver |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
