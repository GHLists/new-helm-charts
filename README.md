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

## Latest list — 2026-11-28 20:20 UTC

New charts added between 2026-11-28 19:19 UTC and 2026-11-28 20:20 UTC.

[Full CSV](data/new-helm-charts-2026-11-28T20-20-09-070898Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-11-28 19:28:18 | [wireguard-exporter](https://artifacthub.io/packages/helm/wireguard-exporter/wireguard-exporter) | wireguard-exporter | 0.3.3 | Prometheus exporter for WireGuard (kernel netlink), deployed as a DaemonSet |
| 2026-11-28 19:30:56 | [config-portal](https://artifacthub.io/packages/helm/envmap/config-portal) | envmap | 0.7.77 | Self-hosted DevOps control plane — GitOps config editing, cluster visibility an… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
