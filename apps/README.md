# Applications

| App | What it is | Status |
|---|---|---|
| [`api/`](api/) | FastAPI service with `/health`, `/metrics` and JSON logs. Built and scanned by CI, pushed to ECR, deployed by Argo CD, monitored with Prometheus and shipped to Elasticsearch. | Done |
| [`assistant/`](assistant/) | **ExitZero**, the Stage 4 troubleshooting assistant: paste an error, get the tool, cause, fix and copyable commands from a 248-entry knowledge base ([`assistant/knowledge/`](assistant/knowledge/)). Web UI and API run locally. | In progress |

`assistant/` has hybrid retrieval, an evaluation set, Claude agent mode through the Anthropic API, a hardened Dockerfile and an Argo CD deployment on kind (`k8s/assistant/`). Next: the same deployment on EKS. See the [main README](../README.md#troubleshooting-assistant-exitzero-stage-4).
