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

## Latest list — 2026-12-03 07:20 UTC

New charts added between 2026-12-03 06:21 UTC and 2026-12-03 07:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-03T07-20-04-694381Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-03 06:27:37 | [sonarqube](https://artifacthub.io/packages/helm/quench-sonarqube/sonarqube) | quench-sonarqube | 0.0.1 | SonarQube Community Build: continuous code-quality and security inspection, wit… |
| 2026-12-03 06:31:23 | [keyfold](https://artifacthub.io/packages/helm/keyfold/keyfold) | keyfold | 0.12.0 | Controller for the GitSecret CRD: reconciles GPG-wrapped ciphertext carried inl… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
