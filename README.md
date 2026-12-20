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

## Latest list — 2026-12-20 06:20 UTC

New charts added between 2026-12-20 05:20 UTC and 2026-12-20 06:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-20T06-20-56-633402Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-20 05:22:13 | [harp-proxy](https://artifacthub.io/packages/helm/harp/harp-proxy) | harp | 0.14.1 | HTTP API Runtime Proxy |
| 2026-12-20 05:53:10 | [openstack-cinder-csi](https://artifacthub.io/packages/helm/appscode/openstack-cinder-csi) | appscode | 0.1.0 | Cinder CSI Chart for OpenStack |
| 2026-12-20 06:00:12 | [stowfinder](https://artifacthub.io/packages/helm/stowfinder/stowfinder) | stowfinder | 1.0.0 | StowFinder - Frontend & Backend deployment |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
