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

## Latest list — 2026-12-28 04:22 UTC

New charts added between 2026-12-28 03:22 UTC and 2026-12-28 04:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-28T04-22-43-483473Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-28 03:23:23 | [atlassian-mcp](https://artifacthub.io/packages/helm/mcp-helm-charts/atlassian-mcp) | mcp-helm-charts | 0.1.0 | mcp-atlassian, a community MCP server for Jira and Confluence, on Kubernetes ov… |
| 2026-12-28 03:23:23 | [github-mcp](https://artifacthub.io/packages/helm/mcp-helm-charts/github-mcp) | mcp-helm-charts | 0.1.0 | The GitHub MCP server over HTTP, where each client sends its own GitHub token |
| 2026-12-28 03:23:24 | [mcp-common](https://artifacthub.io/packages/helm/mcp-helm-charts/mcp-common) | mcp-helm-charts | 0.1.0 | Library chart with the templates and defaults of the Model Context Protocol (MC… |
| 2026-12-28 03:23:24 | [perses-mcp](https://artifacthub.io/packages/helm/mcp-helm-charts/perses-mcp) | mcp-helm-charts | 0.1.0 | The Perses MCP server, read-only by default, with no authentication of its own |
| 2026-12-28 03:23:24 | [toolbox-mcp](https://artifacthub.io/packages/helm/mcp-helm-charts/toolbox-mcp) | mcp-helm-charts | 0.1.0 | MCP Toolbox on a scratch SQLite database that anyone who reaches it can query |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
