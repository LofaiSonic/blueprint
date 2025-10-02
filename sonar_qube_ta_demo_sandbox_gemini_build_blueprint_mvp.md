# SonarQube TA Demo Sandbox — Gemini‑Build Blueprint (MVP)

> **Purpose:** This single document is designed for an AI coding agent (e.g., Gemini) to implement the MVP end‑to‑end with minimal clarifications. It includes scope, architecture, repo layout, APIs, infra scripts, acceptance criteria, and a task breakdown.

---

## 0) Executive Summary
Build a **resettable SonarQube demo sandbox** that lets a Technical Advisor (TA) pick a scenario (e.g., *Java + GitHub Actions*), launch an isolated SonarQube instance preloaded with deterministic findings, and **reset it to a pristine state** after practice or live demos. Keep it minimal, reliable, and fast.

**Primary outcomes**
- One‑click **Launch** and **Reset** per TA.
- Two curated **Scenario Packs** for MVP.
- **Deterministic data** (pre-indexed) so demos are consistent across runs.

---

## 1) Scope & Non‑Goals
**In‑scope (MVP)**
- Web UI: login (simple), scenario picker, Launch & Reset.
- Backend API: orchestrate sandbox lifecycle.
- Infra: Kubernetes + Helm (preferred) *or* Docker Compose fallback.
- State restore: Postgres `db.dump` + SonarQube `data.tar.gz` from object storage.
- 2 Scenarios: **java-github-actions**, **js-monorepo**.

**Out‑of‑scope (MVP)**
- Full SSO/SSO groups (use simple auth or env‑guarded basic auth).
- Dozens of scenarios.
- Multi‑cloud portability (pick one cluster or one VM host).

---

## 2) Success Metrics
- TAs can launch a sandbox in **≤ 5 min cold** / **≤ 2 min warm**.
- Reset returns **GREEN health** in **≤ 120 seconds** 95th percentile.
- Zero stale state between resets (deterministic issue counts match scenario spec).

---

## 3) High‑Level Architecture
```
[Web UI]  ──calls──>  [Backend API]
                          │
                          ├─(K8s) create/teardown namespace per user
                          │     └─ Helm install SonarQube + Postgres
                          │           ├─ init: restore Postgres db.dump
                          │           └─ init: untar data.tar.gz into $SONARQUBE_DATA
                          │
                          └─(Git Provider) ensure demo repos & PRs per scenario

[Object Storage]
  └─ /scenarios/<scenario>/{db.dump,data.tar.gz,config.json,pipelines/...}
```

---

## 4) Tech Choices
- **Frontend:** React + Vite + TypeScript (MVP may ship with minimal components).
- **Backend:** Node.js 20 + Fastify (or Express) + TypeScript.
- **Infra:** Kubernetes + Helm chart for SonarQube, Bitnami Postgres.
- **Storage:** S3‑compatible bucket for scenario snapshots.
- **Auth (MVP):** HTTP Basic (reverse proxy) or shared token via ENV.
- **Logging/Obs:** Minimal JSON logs; simple health pings. (Prometheus scrape optional.)

> If Kubernetes is unavailable, supply a **Docker Compose** fallback that offers the same Launch/Reset primitives on a per‑user basis via namespaced compose project names.

---

## 5) Repository Structure
```
sonar-demo-sandbox/
├─ apps/
│  ├─ frontend/               # React UI
│  └─ backend/                # Fastify API service
├─ infra/
│  ├─ helm-values/
│  │  ├─ base.yaml
│  │  ├─ scenario-java-github-actions.yaml
│  │  └─ scenario-js-monorepo.yaml
│  ├─ k8s-ops/                # scripts for ns lifecycle
│  │  ├─ create_ns.sh
│  │  ├─ reset_ns.sh
│  │  └─ wait_green.sh
│  └─ compose/                # docker-compose fallback
│     ├─ docker-compose.base.yaml
│     ├─ docker-compose.java.yaml
│     └─ docker-compose.js.yaml
├─ scenarios/
│  ├─ java-github-actions/
│  │  ├─ db.dump
│  │  ├─ data.tar.gz
│  │  └─ config.json
│  └─ js-monorepo/
│     ├─ db.dump
│     ├─ data.tar.gz
│     └─ config.json
├─ tools/
│  ├─ gh_seed_repos.ts        # GitHub seeding script
│  ├─ health_check.ts
│  └─ sign_urls.ts            # presign S3 URLs for init containers
├─ docs/
│  └─ runbook.md
├─ Makefile
└─ .env.example
```

---

## 6) Environment Variables
Create `.env` for backend and scripts (populate via CI/CD or secret store):
```
# generic
NODE_ENV=production
BASE_DOMAIN=sq-demo.example.com          # e.g., <user>.<scenario>.<BASE_DOMAIN>
AUTH_SHARED_TOKEN=replace-me

# k8s
KUBECONFIG=/path/to/kubeconfig
HELM_RELEASE_PREFIX=sandbox
HELM_CHART_SONAR=sonarqube/sonarqube
HELM_CHART_POSTGRES=bitnami/postgresql
K8S_NAMESPACE_PREFIX=sandbox-

# storage
SCENARIO_BUCKET=sq-scenarios
S3_ENDPOINT=https://s3.example.com
S3_ACCESS_KEY=...
S3_SECRET_KEY=...

# git provider (start with GitHub)
GITHUB_APP_ID=...
GITHUB_INSTALLATION_ID=...
GITHUB_PRIVATE_KEY_BASE64=...
GITHUB_DEMO_ORG=sonar-demos
```

---

## 7) Scenario Pack Contract
Each scenario folder must include:
```
/scenarios/<name>/
  db.dump            # Postgres snapshot
  data.tar.gz        # SonarQube data dir snapshot (pre-indexed)
  config.json        # metadata used by UI and backend
  pipelines/         # (optional) example repos/templates
```
**config.json schema**
```json
{
  "id": "java-github-actions",
  "displayName": "Java + GitHub Actions",
  "edition": "developer",
  "expected": {
    "projects": 2,
    "criticalVulns": 3,
    "qualityGate": "FAIL"
  },
  "links": {
    "runOfShow": "https://.../doc",
    "focusIssues": [
      "/project/issues?id=...&types=VULNERABILITY&severities=CRITICAL"
    ]
  },
  "git": {
    "templates": [
      {"repo": "demo-java-app", "prBranches": ["feat/unsafe-io"]}
    ]
  }
}
```

---

## 8) Backend API Spec (Fastify)
**Auth:** `Authorization: Bearer <AUTH_SHARED_TOKEN>`

### `POST /api/launch`
**Body**
```json
{ "user": "bryan", "scenario": "java-github-actions" }
```
**Response 200**
```json
{
  "namespace": "sandbox-bryan",
  "sonarqubeUrl": "https://bryan.java.sq-demo.example.com",
  "status": "provisioning",
  "links": {
    "repos": [
      {"name": "demo-java-app", "url": "https://github.com/sonar-demos/demo-java-app"}
    ],
    "focus": ["/project/issues?id=..."]
  }
}
```

### `POST /api/reset`
**Body**
```json
{ "user": "bryan", "scenario": "java-github-actions" }
```
**Response 200**
```json
{ "namespace": "sandbox-bryan", "status": "resetting" }
```

### `GET /api/health/:namespace`
**Response 200**
```json
{ "namespace": "sandbox-bryan", "health": "GREEN" }
```

**Notes**
- Backend shells out to `helm`/`kubectl` (or calls the K8s API) and streams logs.
- Provide idempotency: repeated `launch` on same user performs a reset.

---

## 9) Frontend Spec
**Pages/States**
- **Login** (shared token gate or basic auth)
- **Dashboard**
  - User field (prefilled from token if available)
  - Scenario selector (dropdown)
  - Buttons: **Launch**, **Reset**
  - Status panel: provisioning logs + live health
  - Useful links: SonarQube URL, repo links, “Run of Show” doc

**UX Rules**
- Disable actions while an operation is in flight.
- Poll `/api/health/:ns` every 3s until `GREEN`.
- Show expected counts from `config.json` to let TA verify determinism.

---

## 10) Kubernetes Implementation Details
Use the official SonarQube Helm chart with **extra init containers** to restore snapshots.

**Base Helm values (merge with scenario values)**
```yaml
sonarqube:
  service:
    type: ClusterIP
  resources:
    requests: { cpu: "500m", memory: "2Gi" }
    limits:   { cpu: "2",    memory: "6Gi" }
  env:
    - name: SONARQUBE_JDBC_URL
      value: jdbc:postgresql://postgresql:5432/sonar
    - name: SONARQUBE_JDBC_USERNAME
      valueFrom:
        secretKeyRef: { name: sq-db, key: user }
    - name: SONARQUBE_JDBC_PASSWORD
      valueFrom:
        secretKeyRef: { name: sq-db, key: pass }
  persistence:
    enabled: true
    size: 20Gi
extraInitContainers:
  - name: restore-db
    image: bitnami/postgresql:16
    command: ["/bin/sh","-lc","psql -h postgresql -U $POSTGRES_USER -d sonar < /snapshots/db.dump"]
    env:
      - name: POSTGRES_USER
        valueFrom: { secretKeyRef: { name: sq-db, key: user } }
      - name: PGPASSWORD
        valueFrom: { secretKeyRef: { name: sq-db, key: pass } }
    volumeMounts:
      - name: snapshots
        mountPath: /snapshots
  - name: restore-data
    image: alpine
    command: ["/bin/sh","-lc","rm -rf /opt/sonarqube/data/* && tar -xzf /snapshots/data.tar.gz -C /opt/sonarqube/data"]
    volumeMounts:
      - { name: sonarqube,  mountPath: /opt/sonarqube/data }
      - { name: snapshots,  mountPath: /snapshots }
extraVolumes:
  - name: snapshots
    persistentVolumeClaim: { claimName: scenario-snapshots-pvc }
```

**Namespace lifecycle scripts** (`infra/k8s-ops/`)
```bash
# create_ns.sh
NS=$1; kubectl get ns $NS >/dev/null 2>&1 || kubectl create ns $NS

# reset_ns.sh
NS=$1; helm uninstall $NS -n $NS >/dev/null 2>&1 || true
helm install $NS sonarqube/sonarqube -n $NS -f infra/helm-values/base.yaml -f infra/helm-values/$SCENARIO_VALUES

# wait_green.sh
NS=$1; HOST=$2
until curl -fsS https://$HOST/api/system/health | jq -e '.health=="GREEN"'; do sleep 3; done
```

**Ingress**
- Host pattern: `<user>.<scenario>.<BASE_DOMAIN>`
- TLS via wildcard cert (dev) or cert‑manager.

---

## 11) Docker Compose Fallback
Provide compose files per scenario that mount snapshots and run reset script.

`infra/compose/docker-compose.base.yaml`
```yaml
services:
  postgres:
    image: bitnami/postgresql:16
    environment:
      POSTGRES_DB: sonar
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonar
    volumes:
      - ./volumes/${USER_NS}/pg:/bitnami/postgresql
  sonarqube:
    image: sonarqube:latest
    environment:
      - SONARQUBE_JDBC_URL=jdbc:postgresql://postgres:5432/sonar
      - SONARQUBE_JDBC_USERNAME=sonar
      - SONARQUBE_JDBC_PASSWORD=sonar
    volumes:
      - ./volumes/${USER_NS}/data:/opt/sonarqube/data
    ports:
      - "${PUBLIC_PORT}:9000"
```

Reset script replaces `volumes/${USER_NS}/pg` and `.../data` from scenario snapshots.

---

## 12) GitHub Seeding Script (tools/gh_seed_repos.ts)
Responsibilities:
- Authenticate via App installation.
- Ensure demo repos exist from templates.
- Force‑push branches for known diffs.
- Open PRs named after branches in `config.json`.
- Output repo and PR URLs to backend which returns to UI.

Pseudo‑flow:
```ts
for (const t of scenario.git.templates) {
  ensureRepoExists(org, t.repo);
  for (const br of t.prBranches) {
    pushBranchFromFixture(t.repo, br);
    ensurePrOpen(t.repo, br, "main");
  }
}
```

---

## 13) Security & Compliance
- Do **not** store long‑lived tokens in images or snapshots.
- All secrets via K8s Secrets or external manager; mount at runtime.
- Snapshots must contain **no customer data**; only synthetic demo data.
- Nightly cleanup job deletes namespaces idle > 24h (configurable).

---

## 14) Observability
- Backend logs structured JSON with correlation id per request.
- Emit duration metrics for `launch`, `reset`, and `green_health_time`.
- Optional: /metrics endpoint (Prometheus format) if time allows.

---

## 15) Acceptance Criteria & Test Plan
**A. Functional**
1. *Launch happy path*: Given `user=bryan` & `scenario=java-github-actions`, API returns provisioning status and a URL; health becomes `GREEN` ≤ 120s.
2. *Reset idempotency*: Calling `/api/launch` twice yields identical expected counts (from `config.json.expected`).
3. *Determinism check*: Visiting focus links shows the exact number of issues/hotspots specified.
4. *Repo seeding*: PRs listed in `config.json.git.templates[].prBranches` exist and render PR decoration when scanned.

**B. Error handling**
5. If scenario id is unknown → 400 with helpful message.
6. If health not GREEN within timeout → 504 and cleanup occurs.
7. If Git provider throttles → exponential backoff and user‑visible warning.

**C. Security**
8. Requests without valid bearer token → 401.
9. Secrets are never logged; redaction in logs is verified.

**D. Fallback**
10. Compose flow mirrors launch/reset behavior locally for a single user namespace.

---

## 16) Runbook (Developer & Ops)
**Local dev (backend)**
```bash
cd apps/backend
pnpm i
pnpm dev
```
**Local dev (frontend)**
```bash
cd apps/frontend
pnpm i
pnpm dev
```
**K8s deploy (MVP)**
```bash
export NS=sandbox-bryan
./infra/k8s-ops/create_ns.sh $NS
SCENARIO_VALUES=scenario-java-github-actions.yaml \
  ./infra/k8s-ops/reset_ns.sh $NS
./infra/k8s-ops/wait_green.sh $NS bryan.java.${BASE_DOMAIN}
```

---

## 17) Backlog → Milestones
**M1 – Skeleton (1–2 days)**
- Repo scaffolding, CI, linting, Makefile.
- Backend Fastify with `/health` and token auth.
- Frontend bare UI with Launch/Reset stubs.

**M2 – K8s wiring (2–3 days)**
- Helm install/uninstall from backend.
- InitContainers to restore snapshots.
- Health polling to GREEN.

**M3 – Scenarios (2–3 days)**
- Package two scenario snapshots and `config.json`.
- Frontend shows expected counts & focus links.

**M4 – Git seeding (1–2 days)**
- GitHub App auth & repo/PR creation.
- Return repo/PR links in API response.

**M5 – Hardening (1–2 days)**
- Error handling, timeouts, idempotency.
- Basic docs and runbook.

---

## 18) Future Enhancements
- SSO (OIDC) & RBAC per team.
- Multi‑provider CI samples (Azure DevOps, GitLab CI).
- Nightly cleanup & cost guardrails.
- Scenario Designer UI (export new snapshots from a live env).
- Call‑script overlay (expansion play prompts) per scenario.

---

## 19) Single‑Prompt Header for Gemini
> **Instruction to Agent:** Implement the MVP as specified in this blueprint. Prioritize determinism and reset reliability. Use Kubernetes + Helm as primary path; provide Docker Compose fallback. Expose the exact API endpoints, follow acceptance criteria, and commit code into the repo structure shown. Ask **no questions**; make reasonable defaults consistent with this document.

**Deliverables**
- `apps/frontend/` React app with scenario picker and status view.
- `apps/backend/` Fastify API with `/api/launch`, `/api/reset`, `/api/health/:ns`.
- `infra/` scripts for K8s and Compose.
- Two scenario packs with `config.json`, `db.dump`, `data.tar.gz` placeholders & README on how to build real snapshots.
- `docs/runbook.md` explaining local and cluster flows.

---

## 20) Notes on Building Snapshots (for the team)
- Build a pristine SonarQube with desired edition and rules.
- Import projects, run full analyses.
- Verify counts and PR decoration.
- Stop services, dump Postgres, tar `data` dir.
- Store both in `scenarios/<id>/` and update `config.json.expected` accordingly.

