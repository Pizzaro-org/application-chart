# Pizzaro application chart

Shared Kubernetes Deployment, ClusterIP Service and optional Ingress. One Helm release per application. Teams maintain values.yaml in their own repositories. The environment pins a published chart release.

Set image to an immutable application image tag. Optional env, secretName, extraVolumes and extraVolumeMounts follow the chart schema. Keep credentials in Kubernetes Secrets. Release names must match internal DNS names.

Validate with helm lint . -f ../catalog-service/values.yaml. Package with helm package . and attach the archive to the matching version tag. Publish breaking template or values changes under a new major version.

## Ingress

Ingress is disabled by default. Set `ingress.enabled` to `true` to expose the release Service through an Ingress controller. The default class is `haproxy` and the default host is `localhost`. Override `ingress.className` and `ingress.host` for the environment. The route uses the `/` prefix and the Service's `http` port.

## Private images

Set `imagePullSecrets` to a list of Kubernetes Secret references in the release namespace, for example

```yaml
imagePullSecrets:
  - name: ghcr-credentials
```

The default is an empty list. Create the registry Secret separately and keep credentials out of values files and Git.
