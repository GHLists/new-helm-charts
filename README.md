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

## Latest list — 2026-12-10 14:20 UTC

New charts added between 2026-12-10 13:19 UTC and 2026-12-10 14:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-10T14-20-16-225081Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-10 13:36:40 | [cross-seed](https://artifacthub.io/packages/helm/quench-cross-seed/cross-seed) | quench-cross-seed | 1.0.2026121000 | cross-seed: finds torrents on your indexers that match data you already seed an… |
| 2026-12-10 13:37:19 | [recyclarr](https://artifacthub.io/packages/helm/quench-recyclarr/recyclarr) | quench-recyclarr | 1.0.2026121000 | Recyclarr: syncs TRaSH Guides quality profiles, custom formats and naming into… |
| 2026-12-10 13:37:27 | [transmission](https://artifacthub.io/packages/helm/quench-transmission/transmission) | quench-transmission | 1.0.2026121000 | Transmission: BitTorrent client with a web UI and the RPC API Sonarr, Radarr an… |
| 2026-12-10 13:41:57 | [firecrawl](https://artifacthub.io/packages/helm/empathyco/firecrawl) | empathyco | 0.1.0 | A Helm chart for self-hosted Firecrawl (API, workers, Playwright, Redis, Rabbit… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
