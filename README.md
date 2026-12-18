# helm-raw

Render raw Kubernetes manifests managed by a Helm release.

This is a copy of the `raw` chart from
[bedag/helm-charts](https://github.com/bedag/helm-charts/tree/master/charts/raw)
by Bedag Informatik AG, published unmodified under the
[Apache License 2.0](LICENSE). See [NOTICE](NOTICE).
Chart documentation and values: [charts/raw/README.md](charts/raw/README.md).

## Usage

```sh
helm repo add oddy-raw https://oddyeu.github.io/helm-raw
helm install x oddy-raw/raw --version 2.0.2 -f values.yaml
```

`values.yaml` lists the manifests under `resources`:

```yaml
resources:
  - apiVersion: v1
    kind: ConfigMap
    metadata:
      name: example
    data:
      key: value
```

## In Oddy

Add a Helm chart service with:

| Field      | Value                               |
|------------|-------------------------------------|
| Chart repo | `https://oddyeu.github.io/helm-raw` |
| Chart      | `raw`                               |
| Version    | `2.0.2`                             |

and put the manifests under `resources` in the chart values.

## Releases

Every push to `main` that changes `charts/**` runs
[chart-releaser](https://github.com/helm/chart-releaser-action): each new
chart version becomes a GitHub release `raw-<version>` with the packaged
`.tgz`, and `index.yaml` on the `gh-pages` branch is served by GitHub Pages.
