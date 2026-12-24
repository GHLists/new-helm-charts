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

## Latest list — 2026-12-24 19:21 UTC

New charts added between 2026-12-24 18:23 UTC and 2026-12-24 19:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-24T19-21-30-807444Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-24 18:55:49 | [qorkv](https://artifacthub.io/packages/helm/qorkv/qorkv) | qorkv | 1.7.0 | Zero-Trust Hybrid RAM + AES-256-GCM Warm Disk KV, SQL, Vector & Queue Engine in… |
| 2026-12-24 18:57:13 | [certificate-stack](https://artifacthub.io/packages/helm/quench-certificate-stack/certificate-stack) | quench-certificate-stack | 1.0.2026122400 | Know before a TLS certificate expires: alerts for every host with an Ingress an… |
| 2026-12-24 18:59:34 | [forgejo-runner](https://artifacthub.io/packages/helm/vmtlw/forgejo-runner) | vmtlw | 13.3.0-rc.1 | Forgejo Runner with a Podman backend for Talos Kubernetes |
| 2026-12-24 19:13:58 | [mongo-portal-helm](https://artifacthub.io/packages/helm/mongo-portal/mongo-portal-helm) | mongo-portal | 0.0.14 | Manage MongoDB on Kubernetes and OpenShift with individual database identities,… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
