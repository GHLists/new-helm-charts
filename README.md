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

## Latest list — 2026-12-08 15:19 UTC

New charts added between 2026-12-08 14:19 UTC and 2026-12-08 15:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-08T15-19-52-908659Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-08 14:35:36 | [lago-data-agent](https://artifacthub.io/packages/helm/lago/lago-data-agent) | lago | 0.5.7 | A Helm chart for Kubernetes |
| 2026-12-08 14:47:53 | [semantic-router](https://artifacthub.io/packages/helm/danchev/semantic-router) | danchev | 0.0.1 | A Helm chart for deploying Semantic Router - an intelligent routing system for… |
| 2026-12-08 14:56:46 | [emuplane](https://artifacthub.io/packages/helm/emuplane/emuplane) | emuplane | 0.14.0 | Emuplane - the console, control API and gateway in front of MiniStack |
| 2026-12-08 14:56:46 | [ministack](https://artifacthub.io/packages/helm/emuplane/ministack) | emuplane | 0.14.0 | MiniStack, the local AWS emulator Emuplane fronts |
| 2026-12-08 15:04:20 | [komodo](https://artifacthub.io/packages/helm/quench-komodo/komodo) | quench-komodo | 1.0.0 | Komodo Core: build and deploy software across many Docker hosts (stacks, deploy… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
