# Pizzaro application chart

Shared Kubernetes Deployment and ClusterIP Service. One Helm release per application. Teams maintain values.yaml in their own repositories. The environment pins a published chart release.

Set image to an immutable application image tag. Optional env, secretName, extraVolumes and extraVolumeMounts follow the chart schema. Keep credentials in Kubernetes Secrets. Release names must match internal DNS names.

Validate with helm lint . -f ../catalog-service/values.yaml. Package with helm package . and attach the archive to the matching version tag. Publish breaking template or values changes under a new major version.
