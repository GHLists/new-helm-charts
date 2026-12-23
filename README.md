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

## Latest list — 2026-12-23 09:21 UTC

New charts added between 2026-12-23 08:20 UTC and 2026-12-23 09:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-23T09-21-35-370192Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-23 08:22:48 | [forward-auth-stack](https://artifacthub.io/packages/helm/quench-forward-auth-stack/forward-auth-stack) | quench-forward-auth-sta… | 1.0.2026122301 | One sign-in, with an optional second factor, in front of apps that have no logi… |
| 2026-12-23 08:22:50 | [image-build-stack](https://artifacthub.io/packages/helm/quench-image-build-stack/image-build-stack) | quench-image-build-stack | 1.0.2026122300 | Build container images in the cluster without a Docker socket: rootless BuildKi… |
| 2026-12-23 08:38:18 | [cpanel-exporter](https://artifacthub.io/packages/helm/cpanel-exporter/cpanel-exporter) | cpanel-exporter | 1.0.0 | Prometheus exporter for cPanel hosting accounts. Disk, files, bandwidth, mailbo… |
| 2026-12-23 09:16:06 | [load-test-stack](https://artifacthub.io/packages/helm/quench-load-test-stack/load-test-stack) | quench-load-test-stack | 1.0.2026122300 | Load tests that leave a record: k6 runs your script by hand or on a schedule, P… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
