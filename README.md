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

## Latest list — 2026-12-14 20:22 UTC

New charts added between 2026-12-14 19:18 UTC and 2026-12-14 20:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-14T20-22-51-56092Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-14 19:30:42 | [video-dl-bot](https://artifacthub.io/packages/helm/video-dl-bot/video-dl-bot) | video-dl-bot | 2.0.0-alpha1 | Telegram bot that downloads videos via yt-dlp |
| 2026-12-14 20:20:13 | [qbittorrent](https://artifacthub.io/packages/helm/quench-qbittorrent/qbittorrent) | quench-qbittorrent | 1.0.2026121400 | qBittorrent: headless BitTorrent client (qbittorrent-nox) with its web UI and W… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
