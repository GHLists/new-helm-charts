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

## Latest list — 2026-12-05 13:21 UTC

New charts added between 2026-12-05 12:19 UTC and 2026-12-05 13:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-05T13-21-32-827388Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-05 12:25:30 | [advanced-fabric](https://artifacthub.io/packages/helm/advanced-fabric/advanced-fabric) | advanced-fabric | 1.0.0-rc.10 | Public, observe-first Cilium and FRR fabric control and network evidence API |
| 2026-12-05 12:32:20 | [olo](https://artifacthub.io/packages/helm/olo/olo) | olo | 2.0.0 | Cloud-neutral OLO orchestration with Control, Gateway, LangGraph and optional s… |
| 2026-12-05 12:32:25 | [olo-toolgate](https://artifacthub.io/packages/helm/olo-toolgate/olo-toolgate) | olo-toolgate | 0.10.0-dev.40685675… | OLO ToolGate foundation chart; intentionally contains no workloads |
| 2026-12-05 12:38:15 | [connectool](https://artifacthub.io/packages/helm/connectool/connectool) | connectool | 0.1.4 | ConnecTool packages Dex authentication, ToolHive MCP/Skill distribution, and Co… |
| 2026-12-05 13:03:44 | [connectool](https://artifacthub.io/packages/helm/pillars-connectool/connectool) | pillars-connectool | 0.6.8 | ConnecTool packages identity, ToolHive MCP/Skill publication, and cross-platfor… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
