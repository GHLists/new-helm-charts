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

## Latest list — 2026-12-15 05:19 UTC

New charts added between 2026-12-15 04:22 UTC and 2026-12-15 05:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-15T05-19-43-579195Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-15 04:42:34 | [csi-driver-smb](https://artifacthub.io/packages/helm/quench-csi-driver-smb/csi-driver-smb) | quench-csi-driver-smb | 1.0.2026121500 | Kubernetes CSI driver for SMB/CIFS: provisions PersistentVolumes as subdirector… |
| 2026-12-15 04:42:43 | [samba](https://artifacthub.io/packages/helm/quench-samba/samba) | quench-samba | 1.0.2026121500 | Samba's smbd as a standalone SMB file server: one share on a PersistentVolume f… |
| 2026-12-15 04:42:47 | [volsync](https://artifacthub.io/packages/helm/quench-volsync/volsync) | quench-volsync | 1.0.2026121500 | VolSync: asynchronous replication and backup of PersistentVolumeClaims through… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
