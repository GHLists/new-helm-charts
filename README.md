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

## Latest list — 2026-12-29 23:22 UTC

New charts added between 2026-12-29 22:21 UTC and 2026-12-29 23:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-29T23-22-24-653643Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-29 23:12:28 | [answer](https://artifacthub.io/packages/helm/quench-answer/answer) | quench-answer | 1.0.2026123000 | Apache Answer: a question and answer site for your team, product or community,… |
| 2026-12-29 23:18:55 | [verdictan](https://artifacthub.io/packages/helm/verdictan/verdictan) | verdictan | 0.6.97 | Run the Verdictan AI governance gateway with a local policy file |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
