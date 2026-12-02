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

## Latest list — 2026-12-02 23:22 UTC

New charts added between 2026-12-02 22:19 UTC and 2026-12-02 23:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-02T23-22-33-858763Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-02 22:57:15 | [adguard](https://artifacthub.io/packages/helm/t-v-charts-adguard/adguard) | t-v-charts-adguard | 0.1.0 | Network-wide ad and tracker blocking DNS server with a web UI |
| 2026-12-02 22:57:15 | [adguardhome-sync](https://artifacthub.io/packages/helm/t-v-charts-adguardhome-sync/adguardhome-sync) | t-v-charts-adguardhome-… | 0.1.0 | Replicates AdGuard Home configuration from one authoritative instance to one or… |
| 2026-12-02 22:57:15 | [flaresolverr](https://artifacthub.io/packages/helm/t-v-charts-flaresolverr/flaresolverr) | t-v-charts-flaresolverr | 0.1.0 | A proxy server that bypasses Cloudflare and DDoS-Guard protection, using a head… |
| 2026-12-02 22:57:16 | [metube](https://artifacthub.io/packages/helm/t-v-charts-metube/metube) | t-v-charts-metube | 0.1.0 | A web UI for youtube-dl / yt-dlp, letting you queue downloads from a browser |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
