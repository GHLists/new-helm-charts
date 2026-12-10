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

## Latest list — 2026-12-10 01:19 UTC

New charts added between 2026-12-10 00:21 UTC and 2026-12-10 01:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-10T01-19-18-419151Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-10 01:01:45 | [cert-manager-alidns-webhook](https://artifacthub.io/packages/helm/cert-manager-alidns-webhook/cert-manager-alidns-webhook) | cert-manager-alidns-web… | 0.1.5 | AliDNS Webhook for cert-manager - A cert-manager webhook solver for Alibaba Clo… |
| 2026-12-10 01:05:24 | [rest-server](https://artifacthub.io/packages/helm/quench-rest-server/rest-server) | quench-rest-server | 0.0.2 | Restic REST Server: an HTTP backup target for restic with a generated htpasswd… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
