# Kubernetes log ingestion

This is a separate Argo CD application from Elasticsearch/Kibana. It installs
Fluent Bit as a DaemonSet in the `es-kibana` namespace and reads container logs
from each GKE Autopilot node. The `/var/log` hostPath is mounted read-only;
Fluent Bit's tail database and buffers use a writable `emptyDir`.

Fluent Bit sends logs to the internal `elasticsearch` Service, not the public
Ingress. It writes daily `kubernetes-logs-YYYY.MM.DD` indices. A Sync hook
creates a dedicated `fluent-bit` Elasticsearch user and role, an index
template, and an ILM policy that deletes indices after seven days. The agent
does not use the Elasticsearch superuser credentials for writes.

The collector currently includes all namespaces as requested. This can ingest
credentials or other sensitive values printed by workloads to stdout/stderr;
avoid logging secrets.

## Prerequisites

The Elasticsearch Argo CD application must be healthy in the `es-kibana`
namespace, and the `es-kibana-credentials` Secret must exist with:

- `elastic-password` for setup of the index lifecycle, template, and writer user
- `fluent-bit-password` for the Fluent Bit writer account

Add a generated writer password to the existing Secret without replacing its
other keys:

```bash
FLUENT_BIT_PASSWORD="$(openssl rand -hex 32)"
kubectl -n es-kibana patch secret es-kibana-credentials \
  --type merge \
  -p "{\"stringData\":{\"fluent-bit-password\":\"${FLUENT_BIT_PASSWORD}\"}}"
unset FLUENT_BIT_PASSWORD
```

Apply the Argo CD application after Elasticsearch is ready:

```bash
kubectl apply -f apps/fluent-bit/application.yaml
```

Verify collection in Elasticsearch:

```bash
kubectl -n es-kibana port-forward service/elasticsearch 9200:9200
```

In another terminal, query an index with the `elastic` username and the
`elastic-password` from the Kubernetes Secret:

```bash
curl -u elastic:'<elastic-password>' \
  'http://localhost:9200/kubernetes-logs-*/_search?pretty'
```

GKE Autopilot permits read-only `/var/log` hostPath access; the DaemonSet
intentionally does not request privileged mode or writable host paths.
