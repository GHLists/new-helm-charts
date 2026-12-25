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

## Latest list — 2026-12-25 05:20 UTC

New charts added between 2026-12-25 04:21 UTC and 2026-12-25 05:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-25T05-20-20-662738Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-25 04:59:14 | [quiesce](https://artifacthub.io/packages/helm/quiesce/quiesce) | quiesce | 0.1.1 | Declarative, PDB-aware maintenance windows for Kubernetes nodes |
| 2026-12-25 05:02:54 | [wikihub](https://artifacthub.io/packages/helm/wikihub/wikihub) | wikihub | 0.4.3 | Open-source, self-hosted Confluence & Notion alternative with Spaces, real-time… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
