# Self-managed Elasticsearch and Kibana

This is a small Helm deployment of the official Elasticsearch and Kibana
containers, managed by Argo CD. It does not install ECK or use a hosted Elastic
service.

- Namespace: `es-kibana`
- Workloads: one Elasticsearch StatefulSet and one Kibana Deployment
- Elasticsearch storage: 50 Gi on GKE's `dynamic-rwo` StorageClass
- Ingress: `http://es.dummydomain.com` and `http://kibana.dummydomain.com`
- Authentication: Elasticsearch security enabled; passwords are supplied by a
  Kubernetes Secret, not stored in Git

Ingress is intentionally HTTP-only for now. Authentication credentials and
requests are transmitted without encryption; use this only for learning and
non-sensitive data until TLS is configured.

This single-node setup is for learning and development use. It is not highly
available. The GKE `dynamic-rwo` StorageClass uses a delete reclaim policy, so
do not remove the Elasticsearch PVC if the data needs to be retained.

## Prerequisites

The DNS records for `es.dummydomain.com` and `kibana.dummydomain.com` must point
to the nginx Ingress load balancer. Its current address is `35.200.197.95`;
verify it has not changed before updating DNS.

Create the credentials Secret before syncing the Argo CD application. Keep the
generated `elastic-password` safe; it is the password for the `elastic` user
used to sign in to Kibana.

```bash
kubectl create namespace es-kibana
kubectl -n es-kibana create secret generic es-kibana-credentials \
  --from-literal=elastic-password="$(openssl rand -hex 32)" \
  --from-literal=kibana-system-password="$(openssl rand -hex 32)"
```

Once public DNS and the Secret are ready, install the workload application:

```bash
kubectl apply -f apps/es-kibana/application.yaml
```

Argo CD manages the Helm chart in `chart/`. The Kibana init container waits for
Elasticsearch and configures the `kibana_system` service user's password from
the Secret before Kibana starts.
