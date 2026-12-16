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

## Latest list — 2026-12-16 14:22 UTC

New charts added between 2026-12-16 13:18 UTC and 2026-12-16 14:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-16T14-22-35-854317Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-16 13:33:24 | [wazuh](https://artifacthub.io/packages/helm/quench-wazuh/wazuh) | quench-wazuh | 1.0.2026121600 | Wazuh SIEM and XDR: the indexer and the manager (agent listener, analysis engin… |
| 2026-12-16 13:35:49 | [tracegres-chart](https://artifacthub.io/packages/helm/tracegres/tracegres-chart) | tracegres | 0.1.0 | LLM tracing, scores, prompts and experiments on your own Postgres |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
