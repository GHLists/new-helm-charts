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

## Latest list — 2026-12-27 10:22 UTC

New charts added between 2026-12-27 09:18 UTC and 2026-12-27 10:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-27T10-22-06-316997Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-27 09:23:13 | [koivo-video-metadata](https://artifacthub.io/packages/helm/koivoai/koivo-video-metadata) | koivoai | 0.1.0 | Lightweight FFprobe-ready ConfigMap and Helm metadata template for inspecting M… |
| 2026-12-27 09:42:20 | [dns-health-stack](https://artifacthub.io/packages/helm/quench-dns-health-stack/dns-health-stack) | quench-dns-health-stack | 1.0.2026122700 | Know when the DNS of your cluster fails or slows down, before every app looks b… |
| 2026-12-27 09:54:28 | [common](https://artifacthub.io/packages/helm/cacotopia/common) | cacotopia | 2.31.3 | A Library Helm Chart for grouping common logic between bitnami charts. This cha… |
| 2026-12-27 09:54:28 | [new-api](https://artifacthub.io/packages/helm/cacotopia/new-api) | cacotopia | 0.4.0 | A Helm chart for deploying new-api on Kubernetes |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
