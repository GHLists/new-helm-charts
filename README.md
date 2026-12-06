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

## Latest list — 2026-12-06 16:19 UTC

New charts added between 2026-12-06 15:21 UTC and 2026-12-06 16:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-06T16-19-29-664591Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-06 15:31:35 | [k9w](https://artifacthub.io/packages/helm/k9w/k9w) | k9w | 0.1.0 | k9s for the browser. A keyboard-first Kubernetes web UI with local accounts, TO… |
| 2026-12-06 15:32:08 | [needreload](https://artifacthub.io/packages/helm/needreload/needreload) | needreload | 0.1.0 | Zero-blindspot Rust DaemonSet auditing runtime TLS reload drift, subPath inode… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
