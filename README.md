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

## Latest list — 2026-12-15 07:19 UTC

New charts added between 2026-12-15 06:20 UTC and 2026-12-15 07:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-15T07-19-50-753905Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-15 06:25:12 | [juicefs-csi-driver](https://artifacthub.io/packages/helm/quench-juicefs-csi-driver/juicefs-csi-driver) | quench-juicefs-csi-driv… | 1.0.2026121500 | JuiceFS CSI driver: ReadWriteMany volumes from JuiceFS, a POSIX file system ove… |
| 2026-12-15 07:16:36 | [pihole](https://artifacthub.io/packages/helm/quench-pihole/pihole) | quench-pihole | 1.0.2026121500 | Pi-hole: network-wide DNS ad blocking with a web UI and API, blocklists (gravit… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
