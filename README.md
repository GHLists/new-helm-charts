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

## Latest list — 2026-12-28 16:20 UTC

New charts added between 2026-12-28 15:19 UTC and 2026-12-28 16:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-28T16-20-23-319585Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-28 16:02:51 | [document-stack](https://artifacthub.io/packages/helm/quench-document-stack/document-stack) | quench-document-stack | 1.0.2026122800 | A paperless office with single sign-on, connected after one install: Paperless-… |
| 2026-12-28 16:03:54 | [photo-stack](https://artifacthub.io/packages/helm/quench-photo-stack/photo-stack) | quench-photo-stack | 1.0.2026122800 | Your photos and videos with single sign-on, connected after one install: Immich… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
