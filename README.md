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

## Latest list — 2026-12-17 09:21 UTC

New charts added between 2026-12-17 08:18 UTC and 2026-12-17 09:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-17T09-21-10-896348Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-17 08:23:59 | [ambit](https://artifacthub.io/packages/helm/ambit/ambit) | ambit | 0.6.0 | The enterprise control proxy for AI agents, built on agentgateway. |
| 2026-12-17 08:24:00 | [ambit-crds](https://artifacthub.io/packages/helm/ambit-crds/ambit-crds) | ambit-crds | 0.2.1 | CRDs for Ambit. Install before the ambit chart. |
| 2026-12-17 09:15:44 | [lodia](https://artifacthub.io/packages/helm/lodia/lodia) | lodia | 0.1.0-alpha.5 | Hosted Kubernetes control planes, as pods on a management cluster: one ControlP… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
