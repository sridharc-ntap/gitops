# Jenkins

The Argo CD Application is defined in `applications/prod.yaml` and deploys the
local chart into the existing `infra` namespace. The Jenkins web UI is exposed
through the nginx Ingress at `jenkins.dummydomain.com`; the agent port remains
internal.

The chart preserves the resource names and settings from
`infra/apps/gcp/jenkins.yaml`, including the `jenkins-pvc` claim, so Argo CD can
adopt the existing installation. The PVC is excluded from pruning to protect Jenkins home data. The service
remains internal (`ClusterIP`), with only the web UI routed through Ingress.

After Argo CD adopts the resources, manage Jenkins through Argo CD rather than
reapplying the standalone manifest.
