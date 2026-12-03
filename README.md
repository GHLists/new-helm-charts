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

## Latest list — 2026-12-03 10:20 UTC

New charts added between 2026-12-03 09:21 UTC and 2026-12-03 10:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-03T10-20-28-623663Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-03 09:28:13 | [audiobookshelf](https://artifacthub.io/packages/helm/t-v-charts-audiobookshelf/audiobookshelf) | t-v-charts-audiobookshe… | 0.1.4 | Self-hosted audiobook, podcast and ebook server with progress sync across web a… |
| 2026-12-03 09:28:13 | [aurral](https://artifacthub.io/packages/helm/t-v-charts-aurral/aurral) | t-v-charts-aurral | 0.1.3 | Self-hosted music discovery, request and download manager |
| 2026-12-03 09:28:13 | [autobrr](https://artifacthub.io/packages/helm/t-v-charts-autobrr/autobrr) | t-v-charts-autobrr | 0.1.3 | Download automation for torrents and Usenet, built around indexer IRC/RSS feeds |
| 2026-12-03 09:28:13 | [bazarr](https://artifacthub.io/packages/helm/t-v-charts-bazarr/bazarr) | t-v-charts-bazarr | 0.1.2 | Subtitle manager for Sonarr and Radarr libraries |
| 2026-12-03 09:28:13 | [beets](https://artifacthub.io/packages/helm/t-v-charts-beets/beets) | t-v-charts-beets | 0.2.2 | Scheduled lyrics fetcher for a music library - writes .lrc sidecars and embedde… |
| 2026-12-03 09:28:13 | [bindery](https://artifacthub.io/packages/helm/t-v-charts-bindery/bindery) | t-v-charts-bindery | 0.1.2 | Self-hosted ebook and audiobook collection manager - a Readarr alternative with… |
| 2026-12-03 09:28:13 | [byparr](https://artifacthub.io/packages/helm/t-v-charts-byparr/byparr) | t-v-charts-byparr | 0.1.1 | A proxy server that bypasses Cloudflare and DDoS-Guard protection, using a head… |
| 2026-12-03 09:28:13 | [cleanuparr](https://artifacthub.io/packages/helm/t-v-charts-cleanuparr/cleanuparr) | t-v-charts-cleanuparr | 0.1.1 | Advanced download cleanup manager for the Servarr ecosystem |
| 2026-12-03 09:28:13 | [ddns-updater](https://artifacthub.io/packages/helm/t-v-charts-ddns-updater/ddns-updater) | t-v-charts-ddns-updater | 0.1.1 | Dynamic DNS updater for many providers in one pod, with a status web UI |
| 2026-12-03 09:28:14 | [deluge](https://artifacthub.io/packages/helm/t-v-charts-deluge/deluge) | t-v-charts-deluge | 0.1.1 | Lightweight BitTorrent client with a web UI, daemon/client model |
| 2026-12-03 09:28:14 | [element](https://artifacthub.io/packages/helm/t-v-charts-element/element) | t-v-charts-element | 0.2.1 | Element Web - a Matrix chat client, served as a static bundle by nginx |
| 2026-12-03 09:28:14 | [fetcharr](https://artifacthub.io/packages/helm/t-v-charts-fetcharr/fetcharr) | t-v-charts-fetcharr | 0.1.1 | Periodically forces Radarr/Sonarr/Lidarr/Readarr to search for missing or below… |
| 2026-12-03 09:28:14 | [fileflows](https://artifacthub.io/packages/helm/t-v-charts-fileflows/fileflows) | t-v-charts-fileflows | 0.1.2 | Rule-based media processing and transcoding, with a shipped health-check-and-re… |
| 2026-12-03 09:28:14 | [floppy](https://artifacthub.io/packages/helm/t-v-charts-floppy/floppy) | t-v-charts-floppy | 0.1.1 | Self-hosted media tracker and diary (Trakt / Letterboxd / TV Time alternative) |
| 2026-12-03 09:57:12 | [garage](https://artifacthub.io/packages/helm/t-v-charts-garage/garage) | t-v-charts-garage | 0.1.0 | Garage - S3-compatible distributed object storage, tailored for self-hosting. V… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
