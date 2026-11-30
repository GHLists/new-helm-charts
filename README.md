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

## Latest list — 2026-11-30 23:21 UTC

New charts added between 2026-11-30 22:21 UTC and 2026-11-30 23:21 UTC.

[Full CSV](data/new-helm-charts-2026-11-30T23-21-45-596022Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-11-30 22:31:17 | [havewa](https://artifacthub.io/packages/helm/havewa/havewa) | havewa | 0.1.0 | Helm chart for HaVeWa, an open-source property management (Hausverwaltung / WEG… |
| 2026-11-30 22:40:29 | [kubepilot](https://artifacthub.io/packages/helm/kubepilot/kubepilot) | kubepilot | 0.3.0 | Strictly read-only Kubernetes and GenAI root-cause diagnosis service, Web Conso… |
| 2026-11-30 23:03:28 | [ella-smsc](https://artifacthub.io/packages/helm/openshift/ella-smsc) | openshift | 0.1.4 | Ella SMSC, an SMS service center for private 4G and 5G networks. |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
