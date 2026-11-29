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

## Latest list — 2026-11-29 12:19 UTC

New charts added between 2026-11-29 11:18 UTC and 2026-11-29 12:19 UTC.

[Full CSV](data/new-helm-charts-2026-11-29T12-19-51-575136Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-11-29 11:21:00 | [graphiti-mcp](https://artifacthub.io/packages/helm/upstreamyard/graphiti-mcp) | upstreamyard | 0.1.0 | Graphiti MCP server Helm chart for Kubernetes. Zep's open-source temporal knowl… |
| 2026-11-29 11:44:08 | [voimain-relay](https://artifacthub.io/packages/helm/biatec-repo/voimain-relay) | biatec-repo | 5.1.1 | VOI relay node for voimain-1.0 blockchain. |
| 2026-11-29 11:47:22 | [algorand-indexer](https://artifacthub.io/packages/helm/biatec-repo/algorand-indexer) | biatec-repo | 3.11.1 | Algorand indexer (follower node, conduit, postgres and indexer API) for the Alg… |
| 2026-11-29 11:47:22 | [voimain-indexer](https://artifacthub.io/packages/helm/biatec-repo/voimain-indexer) | biatec-repo | 3.11.1 | Voi indexer (follower node, conduit, postgres and indexer API) for the Voi main… |
| 2026-11-29 11:57:14 | [vss](https://artifacthub.io/packages/helm/vss/vss) | vss | 0.1.0-beta.1 | Vesicle Server Suite (VSS), a Matrix homeserver built as microservices. |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
