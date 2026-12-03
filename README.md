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

## Latest list — 2026-12-03 22:22 UTC

New charts added between 2026-12-03 21:22 UTC and 2026-12-03 22:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-03T22-22-13-133521Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-03 22:06:19 | [matrix-arr](https://artifacthub.io/packages/helm/t-v-charts-matrix-arr/matrix-arr) | t-v-charts-matrix-arr | 0.1.0 | matrix-arr - turns *arr Webhook events into rich Matrix messages. The *arr apps… |
| 2026-12-03 22:06:19 | [navidrome](https://artifacthub.io/packages/helm/t-v-charts-navidrome/navidrome) | t-v-charts-navidrome | 0.1.0 | Self-hosted music streaming server with a Subsonic-compatible API |
| 2026-12-03 22:06:19 | [netbootxyz](https://artifacthub.io/packages/helm/t-v-charts-netbootxyz/netbootxyz) | t-v-charts-netbootxyz | 0.1.0 | Network boot (PXE/iPXE/TFTP) server for OS installers, with a customizable boot… |
| 2026-12-03 22:06:19 | [ntfy](https://artifacthub.io/packages/helm/t-v-charts-ntfy/ntfy) | t-v-charts-ntfy | 0.1.0 | Pub/sub push notification server - publish with HTTP, receive on phone, desktop… |
| 2026-12-03 22:06:20 | [omnibus](https://artifacthub.io/packages/helm/t-v-charts-omnibus/omnibus) | t-v-charts-omnibus | 0.1.1 | Comic and manga acquisition, library management and metadata, with native OIDC |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
