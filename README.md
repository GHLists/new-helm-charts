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

## Latest list — 2026-12-31 13:22 UTC

New charts added between 2026-12-31 12:20 UTC and 2026-12-31 13:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-31T13-22-36-296166Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-31 13:20:40 | [dexaflow](https://artifacthub.io/packages/helm/dexaflow/dexaflow) | dexaflow | 0.6.5-rc.3 | Dexaflow control plane, a GitOps-first, container-native workflow orchestrator… |
| 2026-12-31 13:21:27 | [kretto-mcp](https://artifacthub.io/packages/helm/kretto-mcp/kretto-mcp) | kretto-mcp | 0.31.0 | MCP server for kretto: exposes kretto jobs, executions, cronjobs and Actions to… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
