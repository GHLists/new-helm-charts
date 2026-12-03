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

## Latest list — 2026-12-03 14:19 UTC

New charts added between 2026-12-03 13:21 UTC and 2026-12-03 14:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-03T14-19-32-523193Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-03 13:29:31 | [immich](https://artifacthub.io/packages/helm/t-v-charts-immich/immich) | t-v-charts-immich | 0.1.0 | Self-hosted photo and video management with CLIP/face-recognition search |
| 2026-12-03 13:57:00 | [buildkit](https://artifacthub.io/packages/helm/spnngl-buildkit/buildkit) | spnngl-buildkit | 0.1.0 | Rootless BuildKit daemon (buildkitd) with mTLS, a local cache volume and every… |
| 2026-12-03 13:57:27 | [jellyfin](https://artifacthub.io/packages/helm/t-v-charts-jellyfin/jellyfin) | t-v-charts-jellyfin | 0.1.2 | Jellyfin media server. Independent chart rather than the upstream jellyfin/jell… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
