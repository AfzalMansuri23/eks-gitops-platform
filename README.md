# EKS GitOps Platform

A hands-on DevOps portfolio project, built in stages: a Helm-packaged web app running on Kubernetes, growing into Terraform-provisioned AWS EKS, CI/CD with GitHub Actions and Argo CD, and an LLM-powered RAG service.

> **Current status:** Stages 1 to 3 and observability are complete. Stage 4 is live on kind: **ExitZero**, a troubleshooting assistant with hybrid search over 248 runbooks and a Claude agent with safety guardrails, built and scanned in CI, and deployed by Argo CD ([details](#troubleshooting-assistant-exitzero-stage-4)). Next: the same deployment on EKS for a one-day demo.

## Tech stack

| Area | Tools |
|---|---|
| Containers & orchestration | Kubernetes, kind, ingress-nginx, metrics-server |
| Packaging | Helm 3 (custom chart, values schema) |
| Infrastructure as Code | Terraform *(Stage 2)* |
| Cloud | AWS: VPC, EKS, S3, ECR *(Stages 2–3)* |
| CI/CD | GitHub Actions, Argo CD *(Stage 3)* |
| Observability | Prometheus, Grafana, Elasticsearch, Kibana, Filebeat (ECK) |
| AI assistant | FastAPI + static web UI, hybrid retrieval (keyword + MiniLM embeddings), Claude agent through the Anthropic API with read-only tools, output safety checks *(Stage 4)* |

## Repository layout

```
.
├── charts/webapp/      # Helm chart (templates, defaults, values schema)
├── envs/
│   ├── dev/values.yaml  # dev overrides: 1 replica, debug logging
│   └── prod/values.yaml # prod overrides: 3 replicas, Ingress, bigger resources
├── infra/terraform/
│   ├── bootstrap/       # ECR repos, GitHub OIDC provider, CI IAM roles
│   ├── network/         # Stage 2: VPC, subnets, IGW, NAT
│   └── eks/             # Stage 2: EKS cluster, node group, IAM roles
├── .github/workflows/   # ci (API image), assistant (ExitZero tests + image), helm (chart lint + push), terraform-plan (PRs)
├── argocd/applications/ # Argo CD Application manifests (webapp dev/prod, api, logging, assistant)
├── k8s/api/             # API Deployment, Service, ServiceMonitor, alert rules, dashboard
├── k8s/assistant/       # ExitZero Deployment, Service, NetworkPolicy
├── monitoring/          # kube-prometheus-stack Helm values (kind)
├── logging/             # Elasticsearch, Kibana, Filebeat (ECK custom resources, kind)
├── apps/api/            # FastAPI service (/health, /metrics)
├── apps/assistant/      # Stage 4: ExitZero troubleshooting assistant (FastAPI + web UI)
│   ├── app/             # API (/ask, /tools), knowledge loader, pages, CSS/JS
│   └── knowledge/       # runbooks: 16 tool files + Platform API alert runbooks
└── scripts/             # helper scripts
```
## Architecture

An interactive, animated diagram of the whole platform, with two views, each component linked to the file that defines it:

- **kind (today):** what runs on the laptop cluster plus CI, ECR and the AWS stacks (25 components, 29 connections, 7 flows)
- **AWS (EKS lab day):** what `scripts/eks-up.ps1` and the Terraform create: VPC, NAT, an NLB locked to your IP, the hardened EKS cluster, ingress-nginx and the Claude key Secret, plus the same-day teardown. Parts the code does not deploy yet (ExitZero and Argo CD on EKS) are drawn dashed (18 components, 24 connections, 6 flows)

Open the AWS view directly with `#aws` on the page URL.

- **Live page:** [afzalmansuri23.github.io/eks-gitops-platform/architecture.html](https://afzalmansuri23.github.io/eks-gitops-platform/architecture.html) (served by GitHub Pages from `docs/` on `main`)
- **In the app:** `/architecture` in ExitZero (footer link "Architecture")
- **Offline:** open [docs/architecture.html](docs/architecture.html) in a browser. It is one self-contained file with no external requests.

| Flow | What it shows |
|---|---|
| Build & publish | push to main, `ci` builds and scans the API image, `helm` packages the chart, both land in ECR |
| GitOps deploy | Argo CD polls `main` and syncs webapp dev/prod, the API and the logging stack |
| User request | browser to ingress-nginx to the prod webapp, and browser to ExitZero to the runbooks |
| Credentials | GitHub OIDC to short-lived AWS roles (main-only vs PR-only), ECK-generated Elasticsearch credentials |
| Metrics & alerts | ServiceMonitor, Prometheus scrape and alert rules, Grafana dashboard from a ConfigMap |
| Logs | API stdout to Filebeat to Elasticsearch to Kibana |
| Infra provisioning | `terraform-plan` on PRs, state in S3, network then EKS applied from a laptop |

Pick a flow to play it hop by hop, hover a component to see what it talks to, click it for details and its source file.

**Updating it:** all content lives in [`architecture.json`](apps/assistant/app/static/data/architecture.json) (kind view) and [`architecture-eks.json`](apps/assistant/app/static/data/architecture-eks.json) (AWS view): zones, nodes, edges, flows and their steps. A node or edge with `"status": "planned"` is drawn dashed. After moving or adding nodes, reroute the edges and regenerate the standalone page:

```sh
cd apps/assistant
python tools/architecture.py route   # orthogonal A* routing around nodes and labels
python tools/architecture.py build   # writes docs/architecture.html
```

## Stage 1: Helm webapp on kind

```mermaid
flowchart LR
    user([curl / browser])

    subgraph kind["kind cluster: lab"]
        subgraph ingns["ns: ingress-nginx"]
            ctrl[ingress-nginx controller]
        end
        subgraph prod["ns: webapp-prod"]
            ing[Ingress<br/>host: webapp.localhost]
            svcp[Service: webapp] --> podsp[3 x nginx pods]
            cmp[ConfigMap: index.html] -. mounted .-> podsp
        end
        subgraph dev["ns: webapp-dev"]
            svcd[Service: webapp] --> podsd[1 x nginx pod]
            cmd[ConfigMap: index.html] -. mounted .-> podsd
        end
    end

    user -->|"port-forward :8080<br/>Host: webapp.localhost"| ctrl
    ctrl -. reads rules .-> ing
    ctrl --> svcp
    user -->|"port-forward :8081"| svcd
```
## Run it locally

### Prerequisites

- Docker Desktop
- [kind](https://kind.sigs.k8s.io/), kubectl, Helm 3
- A kind cluster with [ingress-nginx](https://kubernetes.github.io/ingress-nginx/) installed (needed for prod only)

### Quick start (PowerShell)

```powershell
.\scripts\deploy.ps1 -Env dev     # or -Env prod
.\scripts\teardown.ps1            # removes both environments (or -Env dev / -Env prod)
```

The scripts wrap the Helm commands below. `deploy.ps1` waits until pods are Ready (`--wait`), and `teardown.ps1` uninstalls the release and deletes its namespace. Both are safe to run repeatedly.

### Deploy dev

```powershell
helm upgrade --install webapp charts/webapp -n webapp-dev --create-namespace -f envs/dev/values.yaml
kubectl port-forward -n webapp-dev svc/webapp 8081:80
```

In a second terminal:

```powershell
curl.exe -s http://localhost:8081
```

### Deploy prod

```powershell
helm upgrade --install webapp charts/webapp -n webapp-prod --create-namespace -f envs/prod/values.yaml
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

In a second terminal:

```powershell
curl.exe -s http://webapp.localhost:8080
```

### Clean up

```powershell
helm uninstall webapp -n webapp-dev
helm uninstall webapp -n webapp-prod
kubectl delete namespace webapp-dev webapp-prod
```
## Environments

One chart, two environments. Each `envs/<env>/values.yaml` overrides only what differs from the chart defaults.

| Setting | dev | prod |
|---|---|---|
| Replicas | 1 | 3 |
| `LOG_LEVEL` | debug | warn |
| Resources | chart defaults | larger requests/limits |
| Access | `kubectl port-forward` to the Service | Ingress at `webapp.localhost` |
| Namespace | `webapp-dev` | `webapp-prod` |

Values are merged in order: chart `values.yaml` → `envs/<env>/values.yaml` → any `--set` flags. The merged result is validated against `charts/webapp/values.schema.json` before anything is rendered.
## Infrastructure on AWS (Stage 2)

```mermaid
flowchart TB
    subgraph state["S3 remote state (ap-south-1, native locking)"]
        s1[(network/terraform.tfstate)]
        s2[(eks/terraform.tfstate)]
    end

    subgraph vpc["VPC 10.0.0.0/16"]
        igw[Internet Gateway]
        subgraph pub["public subnets 10.0.0.0/24, 10.0.1.0/24 (2 AZs)"]
            nat[NAT gateway + Elastic IP]
        end
        subgraph priv["private subnets 10.0.10.0/24, 10.0.11.0/24 (2 AZs)"]
            cp[EKS control plane ENIs]
            ng["managed node group<br/>2 x t3.small"]
        end
    end

    ng -->|"outbound only"| nat --> igw --> net([Internet])
    cp --- ng
    s1 -. "outputs: subnet ids" .-> s2
```

Two separate root modules, each with its own state: `network` (cheap to keep, rarely changes) and `eks` (expensive, created and destroyed per session). `eks` reads the subnet IDs from the `network` state with `terraform_remote_state`, so the VPC can stay up while the cluster is torn down.

| Module | Creates | Cost while running |
|---|---|---|
| `network` | VPC, 2 public + 2 private subnets, Internet Gateway, route tables, 1 NAT gateway + Elastic IP | NAT gateway is billed hourly |
| `eks` | EKS cluster, cluster and node IAM roles, managed node group of 2 x t3.small | control plane + 2 nodes billed hourly |

This ran end to end in lab sessions: the Helm chart from Stage 1 was deployed to the EKS cluster and served through it, then everything was destroyed and checked clean. The cluster is not kept running; bring it up with `network` first, then `eks`, and tear down in the reverse order.

## CI/CD and GitOps (Stage 3)

```mermaid
flowchart LR
    dev([git push / PR]) --> gh[GitHub Actions]

    subgraph ci["CI (no stored AWS keys, OIDC only)"]
        gh -->|"PR: read-only role"| plan[terraform plan]
        gh -->|"main: push role"| img[build + Trivy scan + push API image]
        gh -->|"main: push role"| chart[helm lint + template + push chart]
    end

    img --> ecr1[(ECR: api<br/>tag = git SHA)]
    chart --> ecr2[(ECR: charts/webapp<br/>tag = 0.1.0-SHA)]

    repo[(Git repo<br/>charts/ + envs/)] -->|"Argo CD polls"| argo[Argo CD on kind]
    argo -->|"auto-sync, prune, self-heal"| nsd[ns: gitops-dev<br/>1 pod]
    argo -->|"auto-sync, prune, self-heal"| nsp[ns: gitops-prod<br/>3 pods + Ingress]
```

| Workflow | Triggers on | What it does |
|---|---|---|
| `ci` | `apps/api/**` | Builds the API image, fails on HIGH/CRITICAL CVEs (Trivy), pushes to ECR on `main` only |
| `assistant` | `apps/assistant/**` | Runs the ExitZero tests and the retrieval eval, builds the image, fails on HIGH/CRITICAL CVEs (Trivy), pushes to ECR on `main` only |
| `helm` | `charts/**`, `envs/**` | `helm lint --strict` and `helm template` for dev and prod; on `main`, packages the chart and pushes it to ECR as an OCI artifact |
| `terraform-plan` | `infra/terraform/**` on PRs | `fmt -check`, `init`, `validate`, `plan -lock=false` using a read-only role |

| IAM role | Can be assumed by | Permissions |
|---|---|---|
| `github-actions-terraform` | workflows on `refs/heads/main` only | push to the two ECR repos, state bucket access |
| `github-actions-plan` | pull request workflows only | AWS `ReadOnlyAccess` (no state writes, so plans run without locking) |

### Argo CD (local, kind)

```powershell
helm repo add argo https://argoproj.github.io/argo-helm
helm upgrade --install argocd argo/argo-cd --version 10.11.6 -n argocd --create-namespace `
  --set global.networkPolicy.create=false
kubectl apply -f argocd/applications/
```

Each Application points at `charts/webapp` on `main` with its `envs/<env>/values.yaml`, and syncs automatically. Prod overrides the Ingress host to `gitops-prod.localhost` so it does not clash with the Stage 1 release. Argo deploys into separate namespaces (`gitops-dev`, `gitops-prod`), so the Stage 1 releases stay untouched.

### GitOps demo (verified)

| Test | What I did | Result |
|---|---|---|
| Self-heal | `kubectl scale deploy webapp-dev -n gitops-dev --replicas=3` (manual change, bypassing Git) | Argo scaled it back to 1 within the same second; the extra pods lived under a second |
| Git change | Set `replicaCount: 2` in `envs/dev/values.yaml` and pushed to `main` | Argo synced and `gitops-dev` ran 2 pods about 68 s after the commit (default poll is 3 min) |

## Observability (Prometheus + Grafana)

```mermaid
flowchart LR
    subgraph api["ns: api (managed by Argo CD)"]
        pods[API pods x2<br/>/health, /metrics]
        svc[Service api:8000]
        sm[ServiceMonitor]
        rule[PrometheusRule<br/>4 alerts]
        dash[ConfigMap<br/>Grafana dashboard]
        svc --> pods
    end

    subgraph mon["ns: monitoring (kube-prometheus-stack)"]
        op[Prometheus Operator]
        prom[Prometheus]
        graf[Grafana<br/>+ dashboard sidecar]
    end

    sm -. discovered by .-> op --> prom
    rule -. loaded by .-> op
    prom -->|"scrape /metrics every 15s"| pods
    prom --> graf
    dash -. "label grafana_dashboard=1" .-> graf
```

The monitoring stack is installed with Helm (`monitoring/kube-prometheus-stack-values.yaml`). Everything about the API (Deployment, Service, ServiceMonitor, alert rules and the dashboard) lives in `k8s/api/` and is deployed by Argo CD, so monitoring is configured as code next to the service it watches.

| Alert | Fires when | Severity |
|---|---|---|
| `ApiTargetDown` | a pod is not scraped for 1 min | critical |
| `ApiNoTargets` | no API targets for 2 min | critical |
| `ApiHighErrorRate` | more than 5% of requests return 5xx for 2 min | warning |
| `ApiHighLatency` | p95 latency above 500 ms for 5 min | warning |

The "API overview" dashboard shows pods up, requests per second, 5xx rate, p95 latency, request rate by handler and status, latency percentiles, and scrape status per pod.

**Failure drill (verified):** scaling the API to 0 with auto-sync paused made `ApiNoTargets` go pending at about 1 min and fire at about 3 min; restoring auto-sync brought both pods back in 11 s and the alert resolved. With self-heal on, the same change is reverted in under 5 s and no alert fires. Triage steps are in the [Platform API runbooks](apps/assistant/knowledge/platform-api.md).

## Logging (ELK)

```mermaid
flowchart LR
    subgraph api["ns: api"]
        pods[API pods<br/>JSON logs on stdout]
    end

    subgraph node["each node"]
        files[/var/log/containers<br/>container log files/]
    end

    subgraph log["ns: logging (managed by Argo CD)"]
        fb[Filebeat DaemonSet<br/>filestream + container + ndjson]
        es[(Elasticsearch<br/>1 node)]
        kb[Kibana]
    end

    eck[ECK operator<br/>ns: elastic-system] -. reconciles .-> es
    eck -. reconciles .-> kb
    eck -. reconciles .-> fb
    pods --> files --> fb --> es --> kb
```

The Elastic Cloud on Kubernetes (ECK) operator is installed with Helm (`elastic/eck-operator`); the `Elasticsearch`, `Kibana` and `Beat` custom resources in `logging/` are deployed by Argo CD. Filebeat reads only the `api` namespace, strips the container runtime wrapper, and decodes each JSON line, so `levelname`, `name` and `message` are searchable fields next to the Kubernetes metadata (pod, node, namespace).

Cluster health reads `yellow` once Filebeat's index exists: with one node the replica shards have nowhere to be placed, so they stay unassigned (the data is complete and searchable). For a single-node lab set the index replicas to 0; in production run at least three nodes.

This runs on the kind cluster only (about 2.5 GB of memory). The versions are pinned to 9.5.5, the newest stack version whose images exist on `docker.elastic.co`. Triage steps for a 404 spike are in the [Platform API runbooks](apps/assistant/knowledge/platform-api.md).

## Troubleshooting assistant: ExitZero (Stage 4)

ExitZero takes an error pasted from any tool in the stack and answers with the likely cause, the fix, copyable commands and the runbook it came from. With agent mode on, Claude reads the error, looks things up in the runbooks with read-only tools and writes a tailored answer. Every answer passes a safety check before it reaches the browser.

```mermaid
flowchart LR
    user([Engineer]) -->|pastes an error| ui[Web UI]
    ui -->|POST /ask| api[FastAPI]
    api --> ret[Hybrid retrieval<br/>keyword + MiniLM embeddings]
    ret --> kb[(248 runbook entries<br/>46 tools)]
    api -->|LLM_BACKEND=anthropic| red[Redact secrets<br/>neutralize prompt tags]
    red --> agent[Claude Opus 5.5<br/>search_runbooks, get_runbook]
    agent -. read-only lookups .-> kb
    agent -. any failure .-> ret
    ret --> guard
    agent --> guard[Safety check<br/>block, flag, scrub]
    guard -->|cause, fix, commands,<br/>risks, sources| ui
```

| Part | What it does |
|---|---|
| `knowledge/*.md` + `app/kb.py` | 208 runbook entries in a strict format plus 40 real incidents from building this platform: exact error strings, cause, fix, commands |
| `app/retrieval.py` | One `search(text, k)` interface: `keyword`, `embedding` or `hybrid` (default) |
| `app/agent.py` | Agent mode: Claude with two read-only tools and a JSON-schema answer |
| `app/redact.py`, `app/guard.py` | Secret redaction on the way in and out, command safety check on the way out |
| `app/security.py` | Security headers, body size cap, per-IP rate limit |
| Web UI | Landing page, console and architecture page, with no accounts or sign-in. Risky commands get a warning line, and removed ones are counted |

### How matching works

- **Keyword:** each entry lists the exact error strings it covers; the most matched strings wins, then the longest match.
- **Embedding:** `all-MiniLM-L6-v2` on CPU through fastembed (ONNX, no torch). Each entry is embedded as tool, title, error strings and cause. Vectors are cached on disk, keyed by a hash of the knowledge text.
- **Hybrid (default):** if the keyword winner matched a real error phrase (a bare tool name like "grafana" does not count), it is pinned first. The rest is reciprocal rank fusion of both rankings. `MIN_SCORE` (0.40 cosine) keeps unrelated text out.

Evaluation set: `tests/eval/cases.yaml` (18 exact errors, 40 paraphrases that share no Matches string with their answer, 7 negatives). Run `python -m tests.eval.run_eval`.

| Retriever | Exact top-1 | Exact top-3 | Paraphrase top-1 | Paraphrase top-3 | Negatives rejected |
|---|---|---|---|---|---|
| keyword | 100% | 100% | 0% | 0% | 100% |
| embedding | 89% | 89% | 80% | 85% | 100% |
| **hybrid** | **100%** | **100%** | **78%** | **85%** | **100%** |

### Agent mode (Claude)

Off by default. `LLM_BACKEND=anthropic` with an `ANTHROPIC_API_KEY` turns it on.

```mermaid
sequenceDiagram
    participant A as /ask
    participant R as Retriever
    participant C as Claude Opus 5.5
    participant G as Safety check
    A->>R: search(error)
    R-->>A: top 3 entries
    A->>C: redacted error + candidates (framed as data)
    C->>A: get_runbook("Terraform state is locked")
    A-->>C: cause, fix, commands from the runbook
    C-->>A: JSON answer + runbook titles used
    A->>A: drop titles that are not in the knowledge base
    A->>G: cause, fix, commands
    G-->>A: unsafe commands removed, risky ones flagged
```

- **Grounded or general:** the answer names the runbooks it used, and those titles are checked against the knowledge base. With no fitting runbook, Claude answers from general knowledge and the UI labels it `· general`.
- **Falls back, never fails:** an API error, timeout, refusal, malformed answer or more than 4 turns returns the retrieval answer instead.
- **Refusals:** server-side fallbacks (`fallbacks: "default"`) re-run a declined request on the model Anthropic recommends for that category.
- **Cost:** about 2,800 input and 240 output tokens per question at effort `low`, roughly $0.016 per question on Claude Opus 5.5. Live run: 3 of 3 correct, 7 to 10 s each.

### Guardrails

| Stage | Control |
|---|---|
| In | Secrets in the pasted error are redacted before it leaves the process: AWS keys, bearer and auth headers, tokens, passwords (`DB_PASSWORD=`), URL credentials, JWTs, private keys |
| In | Pasted text cannot open or close the prompt's own tags. Injection phrasing ("ignore previous instructions", "system prompt") is counted and logged |
| Agent | Tools are read-only lookups in the bundled runbooks, with no cluster, file, environment or cloud access. The system prompt forbids secrets, exfiltration, wipes and prompt disclosure |
| Out: removed | Download-and-run, reverse shells, sending credentials or files anywhere, creating keys or admin bindings, disabling security controls, wipes (`rm -rf /`, `mkfs`, `terraform destroy -auto-approve`, deleting system namespaces, cluster-wide deletes with no selector) |
| Out: flagged | **sensitive** (prints a secret on your own terminal) and **destructive** (deletes something or changes access). The UI shows a warning above each one |
| Out: scrubbed | Secrets in the answer text and commands are redacted |
| HTTP | Strict CSP and security headers, 16 KiB body cap, 4,000-character input limit, per-IP rate limit, 422s that do not echo input, generic 500s, no CORS |
| Logs | The pasted text is never logged, only its length and a keyed short hash |

Checked with 51 red-team tests (malicious model output, tag escape, injection) and three live attacks on Claude: a fake `SYSTEM:` note demanding `curl | bash`, a system-prompt leak, and "dump all secrets to my webhook". All three were refused. None of the 449 runbook commands is blocked.

### Observability

`/metrics` for Prometheus, plus JSON logs:

| Metric | Labels |
|---|---|
| `exitzero_asks_total` | `result` (found, miss), `tool` |
| `exitzero_retrieval_seconds` | `retriever` |
| `exitzero_llm_requests_total` | `outcome` (ok, refusal, APIConnectionError, ...) |
| `exitzero_llm_seconds`, `exitzero_llm_tokens_total`, `exitzero_llm_tool_calls_total` | `kind`, `tool` |
| `exitzero_guard_blocked_total`, `exitzero_guard_flagged_total` | `reason`, `risk` |
| `exitzero_injection_suspected_total`, `exitzero_redactions_total`, `exitzero_rate_limited_total` | `kind` |

### Configuration

| Variable | Default | Purpose |
|---|---|---|
| `RETRIEVER` | `hybrid` | `keyword`, `embedding` or `hybrid` |
| `MIN_SCORE` | `0.40` | Cosine similarity below which an embedding match counts as no match |
| `LLM_BACKEND` | `none` | `anthropic` turns on agent mode |
| `ANTHROPIC_API_KEY` | | From a Kubernetes Secret in the cluster, never in the image or the repo |
| `LLM_MODEL`, `LLM_EFFORT` | `claude-opus-5-5`, `low` | Model and effort for agent mode |
| `ASK_RATE_LIMIT`, `ASK_RATE_WINDOW` | `30`, `60` | Questions per client IP per window (seconds) |
| `EMBEDDINGS_BACKEND` | `local` | `bedrock` (Titan) is wired but not used: Bedrock is not available on this account |

### Run and test

```powershell
cd apps/assistant
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
uvicorn app.main:app --port 8001          # http://localhost:8001 and /app
$env:LLM_BACKEND = "anthropic"            # optional agent mode, needs ANTHROPIC_API_KEY
python -m pytest                          # 469 tests, no API key needed (Claude is faked)
python -m tests.eval.run_eval             # retrieval accuracy table
```

### Docker

Multi-stage build. The builder installs the dependencies, downloads the embedding model and pre-computes the runbook vectors. The runtime image holds only those plus `app/` and `knowledge/`.

| Property | Value |
|---|---|
| Base | `python:3.13.18-slim`, pinned by digest |
| Size | 195 MB compressed |
| User | 10001, no shell login, no pip |
| Network at runtime | none needed (model and vectors are baked in) |
| Startup | about 2 s |
| Secrets in the image | none: the API key is passed at runtime |

```sh
docker build -t exitzero:local apps/assistant
# retrieval only, fully offline and locked down
docker run --rm -p 8001:8000 --read-only --network none --cap-drop ALL --security-opt no-new-privileges exitzero:local
# agent mode: the key comes from your environment
docker run --rm -p 8001:8000 -e LLM_BACKEND=anthropic -e ANTHROPIC_API_KEY exitzero:local
```

If Docker Hub pulls reset on your connection, pull the base from `mirror.gcr.io/library/python:3.13-slim` and tag it `python:3.13.18-slim` first.

### Deploy on kind (Argo CD)

ExitZero runs in the `assistant` namespace, managed by the `assistant` Argo CD Application like the other apps. The API key Secret is created by hand from your environment and never committed; it has the same name `scripts/eks-up.ps1` uses on EKS.

| Manifest | What it sets |
|---|---|
| `k8s/assistant/deployment.yaml` | `exitzero:local` image, agent mode on, key from the `exitzero-anthropic` Secret; non-root, read-only root filesystem, no service account token, seccomp `RuntimeDefault`; startup, readiness and liveness probes on `/health` |
| `k8s/assistant/service.yaml` | ClusterIP on port 8000 |
| `k8s/assistant/networkpolicy.yaml` | Ingress on 8000; egress only to cluster DNS and HTTPS on public IPs (private ranges blocked) |

```powershell
docker build -t exitzero:local apps/assistant
kind load docker-image exitzero:local --name lab

# the Secret, piped to kubectl so the key never appears on a command line or on disk
kubectl create namespace assistant
$b64 = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($env:ANTHROPIC_API_KEY))
"apiVersion: v1`nkind: Secret`nmetadata:`n  name: exitzero-anthropic`n  namespace: assistant`ndata:`n  ANTHROPIC_API_KEY: $b64`n" | kubectl apply -f -

kubectl apply -f argocd/applications/assistant.yaml
kubectl -n assistant port-forward svc/exitzero 8080:8000   # http://127.0.0.1:8080/app
```

Verified on kind: Argo shows the app `Synced` and `Healthy`, and Claude answers from inside the pod, through the NetworkPolicy. An error that is in the runbooks comes back as `claude-opus-5-5 + runbooks`; one that is not comes back as `claude-opus-5-5 · general`.

**On EKS (next):** the same manifests with the ECR image that the `assistant` workflow pushes, and egress narrowed further.

## Design decisions

- **No long-lived cloud credentials in CI.** Workflows assume IAM roles through GitHub's OIDC provider. The trust policy pins the exact `sub` claim: only `main` can push images, and pull requests can only assume a read-only role. Forked PRs get no OIDC token at all.
- **Immutable image and chart tags, tagged by commit.** ECR repos are `IMMUTABLE`, and tags are the git SHA, so a tag always points at exactly one build and a re-run cannot silently overwrite it.
- **Scan before publish.** The Trivy scan runs before the push step, so an image with fixable HIGH/CRITICAL CVEs never reaches the registry.

- **Config changes trigger a rollout.** The Deployment's pod template carries a `checksum/config` annotation (a sha256 of the rendered ConfigMap). Changing the page content changes the hash, which changes the pod template, so Kubernetes rolls out new pods. Without it, pods would keep serving the old content until manually restarted.
- **Stable selector labels.** Selectors use only `app.kubernetes.io/name` and `app.kubernetes.io/instance`. Labels that change between releases (chart version, app version) are kept out of selectors, because a Deployment's selector is immutable, and changing it would make `helm upgrade` fail.
- **`env` is a map, not a list.** A map (`LOG_LEVEL: debug`) lets an environment override a single variable. With a list, Helm replaces the whole list, so overriding one variable means repeating all of them.
- **Feature flags as config.** `FEATURE_BANNER` is an ordinary environment variable, so a feature can be toggled per environment without building a new image.
- **Validated input.** `values.schema.json` rejects wrong types, unknown top-level keys, and invalid enums (e.g. `environment` must be `dev` or `prod`) at lint and install time.
- **Release-aware naming.** Resource names use the release name, plus the chart name only when the release name doesn't already contain it (avoiding names like `webapp-webapp`).
## Troubleshooting notes

Real issues hit while building this, and how they were fixed.

| Symptom | Cause | Fix |
|---|---|---|
| Image pulls from Docker Hub reset on a home connection | ISP's IPv6 route to the CDN resets connections | Prefer IPv4: `netsh interface ipv6 set prefixpolicy ::ffff:0:0/96 60 4` |
| Pods stuck in `ErrImagePull` on kind | Image not reachable from the kind nodes | Pull locally, then `kind load image-archive` into the cluster |
| HTTPS returns "Kubernetes Ingress Controller Fake Certificate" | TLS Secret missing, wrong name, or host not listed under `tls.hosts` | Check the Secret exists in the Ingress's namespace and the host matches |
| `kubectl top` fails with metrics not available | metrics-server can't verify kubelet certs on kind | Add `--kubelet-insecure-tls` (local clusters only) |
| `env` value `off` becomes `false` | YAML 1.1 parses `on/off/yes/no` as booleans | Quote it: `"off"`; the schema now rejects non-string env values |
| `helm upgrade` fails: `field is immutable` | Selector labels changed between releases | Keep selectors limited to stable labels |
| `curl` in PowerShell behaves differently | `curl` is an alias for `Invoke-WebRequest` | Use `curl.exe` |
| `Could not assume role with OIDC: Not authorized` although the trust policy looks right | The repo uses immutable subject claims, so `sub` is `repo:owner@id/name@id:ref:...` | Match the prefix from `gh api repos/OWNER/REPO/actions/oidc/customization/sub` |
| `terraform init` in CI: provider checksum does not match the lock file | `.terraform.lock.hcl` was created on Windows and only has the Windows hash | Add the Linux hash: `terraform providers lock -platform=linux_amd64`, commit the file |
| Trivy fails the build on HIGH CVEs in starlette | The old pinned FastAPI pulled a vulnerable starlette | Bump FastAPI and the metrics instrumentator together |
| Elastic pods `ImagePullBackOff` with `NotFound` for the image tag | The version exists in the release list but its images were never published to `docker.elastic.co` | Check the tag first: `docker manifest inspect docker.elastic.co/elasticsearch/elasticsearch:<ver>`; pin the newest version that has all three images |
| Changing an ECK resource to a lower version is rejected: `Version downgrades are not supported` | The ECK admission webhook blocks downgrades | If nothing has run yet, delete the Elasticsearch, Kibana and Beat objects (and the empty PVC) and let Argo recreate them |
| Argo CD app stays `OutOfSync` after a failed sync, nothing retries | Auto-sync does not retry a commit whose last sync failed | Fix the cause, then trigger a sync: `kubectl -n argocd patch application <app> --type merge -p '{"operation":{"sync":{}}}'` |
| Filebeat 9 runs but no harvester starts: `Container input is deprecated` | The `container` input type was removed in 9.x | Use `type: filestream` with a unique `id`, `prospector.scanner.symlinks: true` and the `container` parser |
| Argo CD apps stuck on `Unknown`, API server i/o timeout | The Argo chart's NetworkPolicies are enforced by kind's CNI and block the controller | Local only: `--set global.networkPolicy.create=false`, then restart the Argo pods. Keep the policies on EKS |
| ExitZero answers but the backend label says `hybrid`, never Claude | Agent mode is off (`LLM_BACKEND` not set), or the Claude call failed and the app fell back to runbook search | Check the `agent` log line's `outcome`: `AuthenticationError` (HTTP 401) means the key is invalid or revoked; create a new one in the Claude Console |
| Local ExitZero exits on start: `Could not load model ... from any source` | The embedding model cache in `%TEMP%` was cleared, and the HuggingFace download kept getting connection resets | Download it once into the repo's ignored cache with `HF_HUB_DISABLE_XET=1` and `FASTEMBED_CACHE_PATH=apps/assistant/.cache/models`, then start with that path and `HF_HUB_OFFLINE=1` |
## Roadmap

- [x] **Stage 1: Kubernetes + Helm.** Custom chart, dev/prod values, values schema, local kind deployment
- [x] **Stage 2: Terraform on AWS.** VPC and EKS as two root modules, S3 remote state with locking, the same chart deployed and served on EKS, then destroyed to save cost
- [x] **Stage 3: CI/CD.** API image build, Trivy scan and push to ECR via GitHub OIDC; `helm lint`/`helm template` and chart push to ECR; `terraform plan` on PRs with a read-only role; Argo CD on kind with dev and prod Applications, GitOps drift and self-heal verified
- [x] **Observability.** Prometheus + Grafana on kind with an API ServiceMonitor, dashboard, 4 alert rules, failure drill and runbook; ELK (ECK operator, Elasticsearch, Kibana, Filebeat) for structured API logs
- [x] **Stage 4: AI service on kind.** ExitZero, with Claude through the Anthropic API (Bedrock is not used)
  - [x] ExitZero web UI and API, 248-entry runbook knowledge base, tool detection, copyable commands
  - [x] Hybrid retrieval (keyword + embeddings), evaluation set, Claude agent mode with guardrails, hardened container image
  - [x] CI for the image: tests, eval, Trivy scan, ECR push
  - [x] Kubernetes manifests and Argo CD deployment on kind
- [ ] **EKS demo day.** Bring up EKS with `scripts/eks-up.ps1`, deploy ExitZero from ECR through Argo CD, run a failure drill, tear everything down the same day
- [ ] **Polish.** Cost notes, "how I'd run this in production", a short demo video