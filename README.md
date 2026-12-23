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

## Latest list — 2026-12-23 14:23 UTC

New charts added between 2026-12-23 13:22 UTC and 2026-12-23 14:23 UTC.

[Full CSV](data/new-helm-charts-2026-12-23T14-23-15-540153Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-23 13:28:57 | [events-stack](https://artifacthub.io/packages/helm/quench-events-stack/events-stack) | quench-events-stack | 1.0.2026122300 | Keep the events of the cluster: Kubernetes deletes them after an hour. Fluent B… |
| 2026-12-23 13:30:02 | [cockpit](https://artifacthub.io/packages/helm/stackable-cockpit/cockpit) | stackable-cockpit | 26.11.0 | Stackable Cockpit, the UI for the Stackable Data Platform (SDP) |
| 2026-12-23 14:10:25 | [kratix](https://artifacthub.io/packages/helm/syntasso/kratix) | syntasso | 0.0.1 | A Helm chart for installing Kratix (https://kratix.io) |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
