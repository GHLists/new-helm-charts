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

## Latest list — 2026-12-15 03:18 UTC

New charts added between 2026-12-15 02:20 UTC and 2026-12-15 03:18 UTC.

[Full CSV](data/new-helm-charts-2026-12-15T03-18-55-23551Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-15 03:02:25 | [csi-driver-nfs](https://artifacthub.io/packages/helm/quench-csi-driver-nfs/csi-driver-nfs) | quench-csi-driver-nfs | 1.0.2026121500 | Kubernetes CSI driver for NFS: provisions PersistentVolumes as subdirectories o… |
| 2026-12-15 03:02:42 | [local-path-provisioner](https://artifacthub.io/packages/helm/quench-local-path-provisioner/local-path-provisioner) | quench-local-path-provi… | 1.0.2026121500 | Rancher local-path-provisioner: dynamic hostPath PersistentVolumes on each node… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
