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

## Latest list — 2026-12-09 22:18 UTC

New charts added between 2026-12-09 21:21 UTC and 2026-12-09 22:18 UTC.

[Full CSV](data/new-helm-charts-2026-12-09T22-18-53-519339Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-09 21:33:21 | [pykmip](https://artifacthub.io/packages/helm/pykmip-oci/pykmip) | pykmip-oci | 0.1.0 | PyKMIP KMIP server for lab and test use |
| 2026-12-09 21:38:19 | [bosshorn-lineup-reference](https://artifacthub.io/packages/helm/bosshorn-charts/bosshorn-lineup-reference) | bosshorn-charts | 0.1.0 | A small read-only web page listing the BossHorn portable train horn lineup (tru… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
