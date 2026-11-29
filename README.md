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

## Latest list — 2026-11-29 21:20 UTC

New charts added between 2026-11-29 20:21 UTC and 2026-11-29 21:20 UTC.

[Full CSV](data/new-helm-charts-2026-11-29T21-20-54-797821Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-11-29 20:22:42 | [voimain-relay](https://artifacthub.io/packages/helm/biatec-repo/voimain-relay) | biatec-repo | 5.1.1 | VOI relay node for voimain-1.0 blockchain. |
| 2026-11-29 20:57:38 | [algorand-indexer](https://artifacthub.io/packages/helm/biatec-repo/algorand-indexer) | biatec-repo | 3.11.1 | Algorand indexer (follower node, conduit, postgres and indexer API) for the Alg… |
| 2026-11-29 20:57:38 | [voimain-indexer](https://artifacthub.io/packages/helm/biatec-repo/voimain-indexer) | biatec-repo | 3.11.1 | Voi indexer (follower node, conduit, postgres and indexer API) for the Voi main… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
