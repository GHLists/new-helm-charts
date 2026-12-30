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

## Latest list — 2026-12-30 01:22 UTC

New charts added between 2026-12-30 00:20 UTC and 2026-12-30 01:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-30T01-22-34-093238Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-30 00:45:30 | [wardrowbe](https://artifacthub.io/packages/helm/jeffresc/wardrowbe) | jeffresc | 0.1.0 | Self-hosted wardrobe manager with AI-powered outfit suggestions |
| 2026-12-30 00:52:41 | [invoiceshelf](https://artifacthub.io/packages/helm/quench-invoiceshelf/invoiceshelf) | quench-invoiceshelf | 1.0.2026123000 | InvoiceShelf: invoices, estimates, payments and expenses for freelancers and sm… |
| 2026-12-30 01:07:38 | [forgejo-runner-rs](https://artifacthub.io/packages/helm/forgejo-runner-rs/forgejo-runner-rs) | forgejo-runner-rs | 1.0.0-rc.3 | Forgejo Actions runner written in Rust, with Docker or Podman next to it |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
