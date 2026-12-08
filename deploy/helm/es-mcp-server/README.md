# Elasticsearch MCP server

This Argo CD application deploys Elastic's Elasticsearch MCP container in the
`es-mcp-server-staging` namespace. It uses streamable HTTP, a ClusterIP
Service, and an nginx Ingress at:

```text
http://es-mcp-server-staging.dummydomain.com/mcp
```

The MCP server connects to the `es-kibana` Elasticsearch Service with a
read-only API key limited to `logs-k8s-*`. Create the Secret before
syncing the application.

The ingress currently has no TLS or client authentication. The MCP endpoint
can be called by anyone who can reach the hostname, and its tools can read the
logs allowed by the Elasticsearch API key. Use only non-sensitive logs and
enable TLS and an access control before using this beyond learning.
`/etc/hosts` changes affect only the machine where they are configured; for
other clients, public DNS must point this hostname to the nginx Ingress IP.

## Create the read-only API key and Kubernetes Secret

First, port-forward Elasticsearch in one terminal:

```bash
kubectl -n es-kibana port-forward service/elasticsearch 9200:9200
```

In another terminal, generate a 90-day API key and store its encoded value
directly in the Kubernetes Secret. The key can read the Kubernetes log indices
and inspect cluster metadata; it cannot write to Elasticsearch.

```bash
ES_PASSWORD="$(kubectl -n es-kibana get secret es-kibana-credentials \
  -o go-template='{{index .data "elastic-password" | base64decode}}')"

ES_API_KEY="$(
  curl --silent --show-error --fail \
    --user "elastic:xxxx" \
    --header 'Content-Type: application/json' \
    --request POST \
    --data '{
      "name": "es-mcp-logs-reader",
      "expiration": "90d",
      "role_descriptors": {
        "es_mcp_logs_reader": {
          "cluster": ["monitor"],
          "indices": [
            {
              "names": ["logs-k8s*"],
              "privileges": ["read", "view_index_metadata", "monitor"]
            }
          ]
        }
      }
    }' \
    http://es.dummydomain.com/_security/api_key |
python3 -c 'import json,sys; print(json.load(sys.stdin)["encoded"])')"

kubectl create namespace es-mcp-server-staging \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl -n es-mcp-server-staging create secret generic es-mcp-secret \
  --from-literal=ES_URL=http://elasticsearch.es-kibana.svc.cluster.local:9200 \
  --from-literal=ES_API_KEY="${ES_API_KEY}" \
  --dry-run=client -o yaml | kubectl apply -f -

unset ES_PASSWORD ES_API_KEY
```

## Deploy and test

After Elasticsearch is healthy and the Secret exists:

```bash
kubectl apply -f apps/es-mcp-server/application.yaml
```

Check the pod and `/ping` health probe:

```bash
kubectl -n es-mcp-server-staging get pods,service
kubectl -n es-mcp-server-staging port-forward service/es-mcp 8080:8080
curl http://127.0.0.1:8080/ping
```

The MCP endpoint is available at `http://127.0.0.1:8080/mcp` through the
port-forward, or through the Ingress hostname above.

## Maintenance note

Elastic's upstream README marks this standalone MCP server deprecated and says
it will receive critical security updates only. It points to the Elasticsearch
Agent Builder MCP endpoint as its successor. This deployment pins image
`0.4.6`; review the upstream project before using it beyond learning/testing.
