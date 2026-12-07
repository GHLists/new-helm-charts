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

## Latest list — 2026-12-07 14:18 UTC

New charts added between 2026-12-07 13:21 UTC and 2026-12-07 14:18 UTC.

[Full CSV](data/new-helm-charts-2026-12-07T14-18-52-261443Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-07 13:33:55 | [rreading-glasses-proxy](https://artifacthub.io/packages/helm/rreading-glasses-proxy/rreading-glasses-proxy) | rreading-glasses-proxy | 0.1.1 | Reverse proxy for rreading-glasses metadata servers with a public-instance fall… |
| 2026-12-07 13:42:19 | [emuplane](https://artifacthub.io/packages/helm/emuplane/emuplane) | emuplane | 0.14.0 | Emuplane - the console, control API and gateway in front of MiniStack |
| 2026-12-07 13:42:19 | [emuplane-bootstrap](https://artifacthub.io/packages/helm/emuplane/emuplane-bootstrap) | emuplane | 0.14.0 | The first-setup Job that creates Emuplane's own tables |
| 2026-12-07 13:42:19 | [emuplane-gateway](https://artifacthub.io/packages/helm/emuplane/emuplane-gateway) | emuplane | 0.14.0 | The Emuplane gateway that fronts MiniStack |
| 2026-12-07 13:42:19 | [emuplane-web](https://artifacthub.io/packages/helm/emuplane/emuplane-web) | emuplane | 0.14.0 | The Emuplane console |
| 2026-12-07 13:42:19 | [ministack](https://artifacthub.io/packages/helm/emuplane/ministack) | emuplane | 0.14.0 | MiniStack, the local AWS emulator Emuplane fronts |
| 2026-12-07 14:04:34 | [tracee](https://artifacthub.io/packages/helm/quench-tracee/tracee) | quench-tracee | 1.0.0 | Tracee eBPF runtime security: an agent on every node that traces syscalls and k… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
