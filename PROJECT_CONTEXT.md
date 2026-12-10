# CodeBench Platform Technical Blueprint

**Workspace scanned:** this repository root (`CodeBench-Previous-Version`), not the separate `codebench_Shivam` folder.  
**Scan date:** 2026-12-10.  
**Deployment target requested:** AWS EC2 on Ubuntu, public application domain `codebenchlabs.tech`, external Aiven PostgreSQL.

This is an inventory of what this workspace documents and configures, plus deployment constraints that follow from that implementation. It is not proof that external Judge0, Aiven, AWS, DNS, SMTP, or the project-runner host is currently reachable. Private environment files and certificate contents were not copied into this document. Whenever a secret value would otherwise be shown, use `[REDACTED_PLACEHOLDER]`.

## 1. Repository & Folder Structure

The application is a Next.js App Router codebase. `app/` contains browser pages and HTTP route handlers; `components/` contains the UI; `lib/` contains shared domain logic and server services; `scripts/` contains separate queue workers and operational checks; and `services/project-runner/` contains the isolated project-execution service. Judge0 is **not** included as a source service in this workspace; it is an external dependency.

The directory tree below is limited to three levels from the repository root. `node_modules/` and `.git/` are omitted. `.next/`, `.data/`, and `.certs/` are shown as local generated/state/certificate directories; their contents are deliberately not reproduced.

```text
.
├── .certs/                         # Local CA certificate mount source; contents omitted
├── .data/                           # Local JSON-backed practice state
├── .next/                           # Generated Next.js build/development output
├── app/
│   ├── admin/
│   ├── api/
│   │   ├── admin/  ai/  assessments/  assessment-versions/  auth/
│   │   ├── candidate/  draft/  evaluations/  invitations/
│   │   ├── practice/  project-drafts/  project-generation-jobs/
│   │   ├── settings/  workspace/
│   ├── candidate/
│   │   ├── assignments/  attempts/
│   ├── dashboard/
│   ├── forgot-password/
│   ├── invitations/
│   │   └── accept/
│   ├── login/
│   ├── practice/
│   │   └── workspace/
│   ├── recruiter/
│   │   ├── assessments/  project-drafts/
│   ├── register/
│   ├── reset-password/
│   ├── settings/
│   ├── theme-preview/
│   └── verify-email/
├── components/
│   ├── attempts/  auth/  auth-v2/  authoring/
│   ├── candidate-v2/  grading/  invitations/
│   ├── landing/  landing-v2/  landing-v3/
│   ├── practice/  project-assessments/  recruiter-v2/
│   └── theme-preview/
├── contracts/
├── docs/
├── handover/
├── lib/
│   ├── ai/
│   │   └── prompts/
│   ├── analysis/  attempts/  auth/  authoring/  grading/
│   ├── invitations/  leaderboard/  proctoring/
│   ├── project-assessments/
│   ├── server/
│   │   ├── project-assessments/  project-runner/
│   └── validation/
├── prisma/
│   └── migrations/
│       ├── 20261016000100_identity_foundation/
│       ├── 20261016000200_auth_rate_limits/
│       ├── 20261016000300_assessment_drafts/
│       ├── 20261016000400_validation_publication/
│       ├── 20261016000500_invitations_email/
│       ├── 20261016000600_candidate_attempts/
│       ├── 20261016000700_candidate_grading/
│       ├── 20261019000100_standalone_email_verification/
│       ├── 20261023000100_recruiter_access_requests/
│       ├── 20261029000100_ai_agent_foundation/
│       ├── 20261103000100_leaderboard_foundation/
│       ├── 20261103000200_function_based_coding/
│       ├── 20261116000100_static_code_metrics/
│       ├── 20261117000100_multilingual_assessments/
│       ├── 20261126000100_validation_policy_version_length/
│       ├── 20261202000100_project_draft_authoring/
│       ├── 20261203000100_project_generation_jobs/
│       ├── 20261203000200_project_assessment_runtime/
│       ├── 20261203000300_project_grade_lifecycle/
│       ├── 20261203000400_project_reference_validation/
│       ├── 20261206000100_project_only_assessment_counts/
│       ├── 20261206000200_proctoring/
│       ├── 20261206000300_assessment_proctor_mode/
│       ├── 20261206000300_password_reset/
│       ├── 20261206000400_proctor_consent_version/
│       ├── 20261208000100_project_grade_job_totals/
│       └── 20261210000100_allow_endpoint_only_grade_retry/
├── public/
│   ├── images/
│   └── monaco/
│       └── vs/
├── scripts/                         # Web/database checks and app queue workers
├── services/
│   └── project-runner/
│       ├── deploy/  runtime/  src/  test/
├── src/
│   └── assets/
│       └── images/
├── tailscale/                       # Funnel/gateway nginx configuration
└── tests/
```

Important root-level files and their roles:

| Files/folders | Role |
|---|---|
| `app/`, `components/`, `lib/` | Frontend, API route handlers, application/domain backend |
| `scripts/` | Validation, grading, email, AI-generation, analysis and attempt workers; DB and runtime checks |
| `prisma/schema.prisma`, `prisma/migrations/` | PostgreSQL data model and ordered schema migrations |
| `services/project-runner/` | Separate Node.js runner, gVisor Docker integration, runtime adapters and PTY terminal |
| `compose*.yaml`, `Dockerfile.dev`, `Dockerfile.team` | Multiple local/development/optional service configurations; see section 3 |
| `.env.example`, `services/project-runner/.env.example` | Non-secret configuration-name examples |
| `.env.local`, `.env.aiven`, `.env.aiven.web`, `.env.mail`, `.env.migrations` | Private local configuration; values intentionally not included |
| `.certs/` | Local CA mount source; certificate contents intentionally not included |
| `README.md`, `TEAM-AIVEN.md`, `PROJECT_MAP.md`, `docs/` | Setup, workflow and architecture documentation |

## 2. Tech Stack & Runtimes

| Component | Technologies and versions evidenced in this workspace |
|---|---|
| Main web application | TypeScript, React `19.3.1`, Next.js `16.4.6` App Router, Zod `4.6.7`, Node.js 24 container image (`node:24-bookworm-slim`), npm/package-lock |
| Application ORM/database client | Prisma CLI and `@prisma/client` `6.12.0`; PostgreSQL via `DATABASE_URL` |
| Main development host | README requires Node 22+; this workspace scan host reported Node `v22.23.5` and npm `10.9.9`. Docker app image uses Node 24, so host Node and container Node are not the same runtime |
| Application tests/tooling | TypeScript `5.9.3`, `tsx`, Node test runner; Playwright `1.64.1` for browser smoke tests |
| Project runner service | JavaScript ES modules, Node.js engine `>=24 <25`; runner package is `services/project-runner/package.json` |
| Project sandbox: Node HTTP/function | Node.js 20 images (`node:20-bookworm-slim`) |
| Project sandbox: React/Vite | Node.js 24 image (`node:24-bookworm-slim`); image provides pinned browser/test dependencies for the browser adapter |
| Project sandbox: Python | Python `3.12` (`python:3.12-slim`) |
| Project sandbox: Java | Java 21 using Maven and a Temurin 21 build/runtime image |
| Assessment languages through Judge0 | Python, JavaScript, TypeScript, C, C++, C#, Java, Go, Rust, Kotlin, PHP, Swift and SQL have language-ID configuration names. Those are Judge0 capabilities, not proof that matching language runtimes are installed or enabled on a particular Judge0 server |
| Package managers | npm for the web app and Node-based runner; Maven for Java sandbox setup; Python uses the Python 3.12 runtime. No root Go or Rust service/package manifest was found |
| Queue/state systems | App queues are persisted in PostgreSQL and claimed by separate Node workers. The isolated project runner has its own SQLite queue/state file. There is no application Redis service in this workspace |

The exact Judge0 version and its internal runtime versions are not pinned in this workspace. The `judge0-v1131_default` network name is only a network identifier and does not prove which Judge0 release is running.

## 3. Dockerfiles & Compose Breakdown

### Dockerfiles

| Dockerfile | Base/runtime and purpose |
|---|---|
| `Dockerfile.dev` | `node:24-bookworm-slim`; main app image; working directory `/app`; exposes container port 3000; development Next.js command |
| `Dockerfile.team` | Node 24 app image for an alternative/legacy team setup; not the documented current default |
| `services/project-runner/Dockerfile.node-http` | Node.js 20 sandbox adapter image for HTTP-style project cases; non-root UID/GID `65532:65532` |
| `services/project-runner/Dockerfile.node-function` | Node.js 20 sandbox adapter image for function-style cases; non-root UID/GID `65532:65532` |
| `services/project-runner/Dockerfile.react` | Node.js 24 React/Vite browser-grading and terminal image; non-root UID/GID `65532:65532` |
| `services/project-runner/Dockerfile.python` | Python 3.12 sandbox image; non-root UID/GID `65532:65532` |
| `services/project-runner/Dockerfile.java` | Multi-stage Maven/Temurin Java 21 sandbox image; non-root UID/GID `65532:65532` |

The five `services/project-runner/Dockerfile.*` files are **not built by the application Compose files**. They are built on the isolated Ubuntu runner host and pinned by immutable digest/image ID as described in `services/project-runner/README.md`.

### Compose service inventory

There are 20 active-named `compose*.yaml` files and a `compose.yaml.backup`. There are no first-party `compose*.yml` files in this workspace. No service sets `container_name`; no service uses a Compose `entrypoint` or `depends_on`. The base services use `init: true` where declared.

| Compose file | Services and role | Image/build, ports, mounts and command notes |
|---|---|---|
| `compose.yaml` | `web`, `validation-worker`, `grading-worker`, `analysis-worker`, `attempt-worker`, `mail-worker` | `web` builds `.` with `Dockerfile.dev`, image `recruitlab-development-web:latest`, maps host loopback `127.0.0.1:3001` to container `3000`, bind-mounts `.:/app`, CA read-only at `/run/secrets/aiven-ca.pem`, named Node modules and `.next` volumes. It runs vendor generation, Prisma generation, then Next dev bound to `0.0.0.0`. Workers use the same image, no published ports, `.:/app`, read-only CA mount and named Node modules volume; each runs its respective `scripts/*-worker.ts` through `node --conditions=react-server --import tsx`. Web/validation/grading attach to the external Judge0 network and use `JUDGE0_URL` on port 2358. |
| `compose.yaml.backup` | Same six base service names | Historical backup; similar image/volumes/ports. Its web startup command omits the current `npm run predev` step. Do not use it as the default without deliberate comparison. |
| `compose.dev.yaml` | `web` | Base development web definition: builds from `.` using `Dockerfile.dev`; host loopback port `3001` to container `3000`; mounts source, read-only CA, named Node modules and Next output. Dev server listens on `0.0.0.0:3000` inside the container. |
| `compose.aiven.yaml` | `web` overlay | Adds the read-only Aiven CA mount and Aiven environment-file configuration; does not define a separate image or published port. |
| `compose.worker.yaml` | `validation-worker` | Standalone worker definition using the existing app image; no published port; source, CA and Node modules mounts; starts validation worker. |
| `compose.worker.aiven.yaml` | `validation-worker` overlay | Adds Aiven configuration and the CA mount. |
| `compose.grading.yaml` | `grading-worker`, `analysis-worker` | App image; no published ports; source, CA and Node modules mounts; starts grading and static-analysis worker scripts. |
| `compose.grading.aiven.yaml` | `grading-worker`, `analysis-worker` overlays | Adds Aiven environment/configuration and read-only CA mounts. |
| `compose.attempts.yaml` | `attempt-worker` | App image; no published port; source, CA and Node modules mounts; starts attempt worker. |
| `compose.attempts.aiven.yaml` | `attempt-worker` overlay | Adds Aiven configuration and CA mount. |
| `compose.mail.yaml` | `mail-worker` | App image; no published port; source and worker dependencies mounts; starts mail worker. |
| `compose.mail.aiven.yaml` | `mail-worker` overlay | Adds Aiven configuration and CA mount. |
| `compose.mail.dependencies.yaml` | `mail-worker` overlay | Adds a read-only named mount for patched mail dependencies under `/app/node_modules`. |
| `compose.mail.funnel.yaml` | `mail-worker` overlay | Alters the mail worker's public-origin configuration for the Funnel scenario. |
| `compose.ai-generation.yaml` | `web`, `ai-generation-worker`, `project-generation-worker` | Adds AI worker services to the app image. AI worker runs `scripts/ai-generation-worker.ts`; project worker runs Prisma client generation followed by `worker:project-generation`. Includes host-gateway mapping for model-provider access where configured. No application ports are added by the workers. |
| `compose.ai-generation.aiven.yaml` | `ai-generation-worker`, `project-generation-worker` overlays | Adds Aiven configuration and read-only CA mounts. |
| `compose.migrations.yaml` | `migrate` | One-shot app-image service; mounts source, CA and Node modules; runs `node scripts/db-migrate.mjs check` by default. No port. Apply migrations only with the documented migration command and maintainer approval. |
| `compose.funnel.yaml` | `web` overlay | Switches web startup from Next dev to Next production `start` and uses named Next/Node module volumes. No host port is declared in this overlay. |
| `compose.funnel-gateway.yaml` | `funnel-gateway` | `nginx:stable-alpine`; publishes `127.0.0.1:3002` to container port `8080`; mounts `tailscale/nginx-funnel.conf` read-only. This is the app-facing Funnel gateway, not the project runner. |
| `compose.practice.yaml` | `web` overlay | Adds separate named Node modules and Next output volumes for the practice setup. |
| `compose.team.yaml` | No service | Contains an empty services mapping; it is not an active app stack. |

### Main Compose policy, health and resource settings

The default `compose.yaml` has no explicit `container_name` for any service. It sets `restart: unless-stopped` for all six services and `init: true` for each one. The service-specific operational settings are:

| Service | Resource limits | Health check | Networks / extra hosts | Environment files |
|---|---|---|---|---|
| `web` | No `mem_limit` or `cpus` in this file | Fetches `http://127.0.0.1:3000/`; 30-second interval, 10-second timeout, 90-second start period, 3 retries | `default` and external `judge0`; host-gateway entries for `host.docker.internal` and the configured private development hostname | `.env.local`, `.env.aiven`, `.env.aiven.web` |
| `validation-worker` | 512 MiB, 0.5 CPU | Validation heartbeat younger than 180 seconds; 30-second interval, 5-second timeout, 30-second start period, 3 retries | `default` and external `judge0`; same host-gateway entries as web | `.env.local`, `.env.aiven`, `.env.aiven.web` |
| `grading-worker` | 512 MiB, 0.5 CPU | Grading heartbeat younger than 180 seconds; 30-second interval, 5-second timeout, 30-second start period, 3 retries | `default` and external `judge0`; same host-gateway entries as web | `.env.local`, `.env.aiven`, `.env.aiven.web` |
| `analysis-worker` | 256 MiB, 0.5 CPU | Analysis heartbeat younger than 180 seconds; 30-second interval, 5-second timeout, 30-second start period, 3 retries | Default network only; no explicit `extra_hosts` | `.env.local`, `.env.aiven` |
| `attempt-worker` | 256 MiB, 0.5 CPU | Attempt heartbeat younger than 60 seconds; 20-second interval, 5-second timeout, 30-second start period, 3 retries | Default network only; no explicit `extra_hosts` | `.env.local`, `.env.aiven` |
| `mail-worker` | 384 MiB, 0.5 CPU | Mail heartbeat younger than 180 seconds; 30-second interval, 5-second timeout, 30-second start period, 3 retries | Default network only; no explicit `extra_hosts` | `.env.local`, `.env.aiven`, `.env.mail` |

`compose.yaml` declares neither PostgreSQL nor Redis. Its external `judge0` network is named `judge0-v1131_default`; the network must already exist for services attached to it. The named network does not create or version a Judge0 service.

### Ports, volumes and security boundaries

- Declared app host port: **127.0.0.1:3001 → container 3000**. Funnel gateway: **127.0.0.1:3002 → container 8080**. The app worker services publish no host ports, and Compose declares no `expose` entries.
- App source is shared into containers with `.:/app`. The development stack uses named volumes for Node dependencies and `.next` output. This is a local development pattern, not a recommended immutable production image layout.
- Aiven overlays mount `./.certs/aiven-ca.pem` read-only at `/run/secrets/aiven-ca.pem`.
- `compose.mail.dependencies.yaml` mounts a named dependencies volume read-only. `compose.funnel-gateway.yaml` mounts the Nginx config read-only.
- No application Compose service mounts `/var/run/docker.sock`. The project runner accesses the **host** Docker socket through its systemd unit; candidate sandboxes do not receive the socket.
- Compose does not declare `privileged: true`, `runtime: runsc`, `cgroup`, `cap_add`, `security_opt`, `tmpfs` or `ulimits` for its app services. Those sandbox restrictions are applied by the separate project-runner service when it starts per-case containers, not by the app Compose file.
- Judge0, Redis and an application PostgreSQL container are not defined by the active workspace Compose files. The app uses external Aiven PostgreSQL; Judge0 is documented as an existing external service/VM.
- There is no `compose.judge0.yaml`, `judge0.conf`, or Judge0 Dockerfile in this workspace. Do not interpret the network name as an included Judge0 stack.

### Documented default vs alternatives

`README.md` identifies `Start-Project.ps1` plus the default `compose.yaml` as the current Aiven-only local workflow. Other Compose files are overlays, isolated workers, optional public/Funnel setup, team/handover, practice, or historical alternatives. Combining overlays changes environment, ports, mounts and commands: use the exact documented command set rather than mixing arbitrary `compose*.yaml` files.

## 4. Judge0 & Code Execution Pipeline

### What is and is not pinned here

- The application has a Judge0 HTTP client in `lib/server/judge.ts` and Compose sets `JUDGE0_URL` to `http://host.docker.internal:2358` for web and execution workers.
- The main Compose file references the external network name `judge0-v1131_default`; the README says to start the existing Judge0 VM and SSH tunnel separately.
- This workspace does **not** contain the Judge0 Compose stack, `judge0.conf`, Dockerfile, Redis config, PostgreSQL config, or worker-count config. Therefore the exact deployed Judge0 version, Judge0 workers/concurrency, Redis version/password, and Judge0 database settings cannot be established from this repository. Do not claim a version from the external network's name.

### Application-to-Judge0 flow

1. Recruiter validation is queued in PostgreSQL with the assessment revision, snapshot, digest and execution settings.
2. The separate validation worker reads the saved reference solution and test case. It does not execute candidate code in the Next.js web process.
3. The worker submits a bounded execution to the configured Judge0 endpoint on port `2358` and polls the returned submission token.
4. The client sends `X-Auth-Token` only when `JUDGE0_AUTH_TOKEN` is configured. The token value is secret and must be represented as `[REDACTED_PLACEHOLDER]`.
5. The worker compares returned output to the expected output and persists a validation verdict. Infrastructure/configuration statuses are distinct from reference-code failures.
6. Final candidate coding submissions are handled by the separate grading worker with the same configured Judge0 service. Multi-file projects use the isolated project-runner path in section 5, not a single-file Judge0 submission.

Required configured Judge0 language IDs include Python and JavaScript for the existing practice/assessment flows. Optional assessment IDs in `.env.example` are:
`JUDGE0_TYPESCRIPT_ID`, `JUDGE0_C_ID`, `JUDGE0_CPP_ID`, `JUDGE0_CSHARP_ID`, `JUDGE0_JAVA_ID`, `JUDGE0_GO_ID`, `JUDGE0_RUST_ID`, `JUDGE0_KOTLIN_ID`, `JUDGE0_PHP_ID`, `JUDGE0_SWIFT_ID`, and `JUDGE0_SQL_ID`. IDs must be checked against the actual external Judge0 instance's `/languages` endpoint.

### Judge0 database and Redis

No Judge0-to-Redis or Judge0-to-database configuration is present in this workspace. The current CodeBench default uses Aiven for its own PostgreSQL. If the external Judge0 deployment needs PostgreSQL/Redis, those belong to that external deployment and must be recovered from its own reviewed configuration; this repository does not provide or prove their versions, credentials, topology or worker count.

## 5. gVisor Multi-File Runner & PTY Terminal Details

### Runner deployment boundary

- The runner is a separate **Node.js 24 systemd service on Ubuntu**, not a Compose service. It runs as a dedicated `codebench-runner` user with supplementary `docker` group access.
- The systemd unit explicitly selects the system Docker CLI/socket (`DOCKER_BIN`, `DOCKER_HOST=unix:///var/run/docker.sock`, `DOCKER_CONTEXT=default`). Docker socket access is effectively host-administrator access. Never grant that access to the Next.js web process, Judge0 or candidate code.
- The runner listens on host loopback `127.0.0.1:8080`. `deploy/Caddyfile.example` shows a private TLS reverse proxy in front; its example listener is 8443 and it restricts callers to an application network. Do not publish runner port 8080 to the public internet.
- The runner uses a local SQLite queue/state database configured by `PROJECT_RUNNER_DB`. Its queue is single-writer; the documented deployment starts one runner worker/instance. This SQLite state is separate from application data in Aiven.
- The runner encrypts durable payloads with AES-256-GCM using `PROJECT_RUNNER_ENCRYPTION_KEY`; API requests authenticate with `PROJECT_RUNNER_TOKEN`. Values must be kept in the host's protected environment file and represented in docs as `[REDACTED_PLACEHOLDER]`.

### gVisor sandboxing and runtime images

Before any grading or terminal start, the runner fails closed unless the Docker daemon is the verified system daemon, uses systemd cgroups and cgroup v2, and exposes the gVisor `runsc` runtime. It does not fall back to the default runtime.

Each grading case starts a fresh, digest-pinned sandbox image. Images are built separately using the five project-runner Dockerfiles (Node HTTP, Node function, React/Vite, Python and Java). The React single-host example image is tagged `codebench-project-react:initial`; the runner verifies that the local tag still resolves to its configured immutable image ID. Registry deployments use exact image digests. Execution uses `--pull=never`; the runner does not fetch arbitrary images at job time.

Sandbox execution uses, among other restrictions:

- gVisor `--runtime=runsc` and `--network=none`;
- read-only container root and candidate/reference source mount;
- non-root UID/GID `65532:65532`, `--cap-drop=ALL`, and `no-new-privileges`;
- PID limits, CPU and memory limits, file descriptor limits, and bounded output;
- a bounded `/tmp` tmpfs (`noexec,nosuid`);
- no Docker socket, host source directories, database credentials, private grader files or network access inside candidate code.

Standard grading wall timeout is 10 seconds, Java is 20 seconds, and browser-based React/Vite grading is 45 seconds. Timeouts/output overflow terminate the container; containers use automatic removal and staged workspaces are removed in cleanup paths. The trusted runner retains expected answers and other private test cases, and only returns bounded case verdicts, timing and error codes.

### Interactive PTY terminal

- The authenticated CodeBench API proxies the candidate terminal; the browser never receives the runner bearer token and never calls the runner directly.
- The runner starts `/bin/sh` under util-linux `script` inside a disposable gVisor container to create a real PTY. Terminal size is fixed at 80 columns × 24 rows; resize negotiation and browser preview are not implemented.
- Terminal containers have no network, a read-only root and a temporary writable workspace. Only candidate files and visible-test files are sent; reference solutions, private graders and application secrets are excluded.
- Maximum four concurrent terminal sessions; session lifetime is at most 10 minutes or the remaining attempt time, whichever is shorter. Output is capped at 2 MiB; input is bounded (4 KiB per request, 256 KiB total).
- Stop, shell exit and timeout kill the container and clean workspace. Startup performs best-effort cleanup of stale `cb-term-` containers/staging directories. Restarting the runner ends active sessions.
- Terminal output is transported over authenticated **Server-Sent Events (SSE)**; input uses a separate HTTP POST. There is no WebSocket endpoint.

## 6. Frontend-to-Backend Routing & WebSockets

### Same-origin frontend/API layout

The browser uses relative same-origin `/api/...` fetches; there is no separate API hostname configured for the frontend. The workspace contains 78 Next.js App Router `route.ts` handlers under these API prefixes:

| Prefix | Main responsibility |
|---|---|
| `/api/admin` | Organization and administrator operations |
| `/api/ai` | Assessment/AI generation operations |
| `/api/assessment-versions` | Versioned authoring, validation, publication and related lifecycle |
| `/api/assessments` | Assessment reads and operations |
| `/api/auth` | Registration, login, verification and session operations |
| `/api/candidate` | Candidate assignments, attempts, submissions and terminal proxy |
| `/api/draft` | Draft workflows |
| `/api/evaluations` | Evaluation/scoring workflows |
| `/api/invitations` | Invitation creation, acceptance and lookup |
| `/api/practice` | Standalone practice/editor APIs |
| `/api/project-drafts` | Multi-file project draft/file APIs |
| `/api/project-generation-jobs` | Project-bundle generation jobs and review |
| `/api/settings` | Account/settings endpoints |
| `/api/workspace` | Legacy/curated workspace endpoints |

### PTY transport and WebSockets

No Socket.IO or WebSocket route/client was found. Candidate PTY routes are nested under:

```text
/api/candidate/attempts/[id]/projects/[projectItemId]/terminal
```

The terminal base route creates/stops a session; a nested `.../[sessionId]/events` GET streams `text/event-stream`; a nested `.../[sessionId]/input` POST forwards input. The backend then talks to the private runner API (`/v1/runs`, `/v1/terminals` and their event/input operations). This is HTTP/SSE, not a WebSocket protocol.

### Origins, localhost and target-domain routing

- The app enforces an exact `Origin` allowlist for mutations using `APP_ORIGIN` and `APP_ALLOWED_ORIGINS`; the fallback is `http://localhost:3000`. There is no general `Access-Control-Allow-Origin` CORS middleware. Auth also requires `APP_ORIGIN`, and plain HTTP is accepted only for loopback.
- For `codebenchlabs.tech`, set the production `APP_ORIGIN` to the canonical HTTPS origin and allow only the exact production browser origin in `APP_ALLOWED_ORIGINS`. Set `MAIL_PUBLIC_ORIGIN` consistently so verification/invitation links do not point to localhost. Do not use a public wildcard origin.
- Browser calls remain relative `/api/...`; they normally need no frontend API URL rewrite. Put TLS/DNS/reverse-proxy routing in front of the web service and preserve same-origin paths.
- Local/development references include `127.0.0.1:3001` app publishing, `127.0.0.1:3002` Funnel gateway, `host.docker.internal:2358` for the external Judge0 tunnel, and loopback defaults in the standalone `npm start`/runner configuration. `package.json`'s standalone `start` script binds Next to `127.0.0.1`; Compose's development command binds inside its container to `0.0.0.0`. `next.config.ts`'s `allowedDevOrigins` is a development setting, not a production CORS policy. These are local routing values, not production public endpoints.
- The runner must use a private HTTPS endpoint reachable from the app/worker network; it must not use a browser-visible host or public port 8080. The sample Caddy config and Tailscale/Funnel files are examples/optional local public-access paths, not an AWS ALB configuration.
- No EC2 Terraform, production AWS load balancer config, DNS automation, or production app reverse-proxy config is present in this workspace. These must be configured separately for `codebenchlabs.tech`.

## 7. Environment Variables & Aiven Database Setup

The table below includes names found in source, Compose declarations, root `.env.example`, runner `.env.example`, and the names-only inventory of local env files. No environment values are included. Secrets, passwords, bearer tokens, API keys, database credentials and encryption keys must be stored outside source control; any illustrative secret value is `[REDACTED_PLACEHOLDER]`.

| Variable(s) | Service(s) | Purpose / handling |
|---|---|---|
| `APP_ORIGIN`, `APP_ALLOWED_ORIGINS` | Web; mutation/auth policy | Canonical app URL and exact allowed mutation origins. Use HTTPS `codebenchlabs.tech` origin in production; no wildcard. |
| `DATABASE_URL` | Web and all PostgreSQL-backed workers | PostgreSQL credential-bearing connection string; value `[REDACTED_PLACEHOLDER]`. Main runtime uses Aiven. |
| `SHADOW_DATABASE_URL` | Migration/check tooling | Prisma shadow DB connection; value `[REDACTED_PLACEHOLDER]`. Migration credentials must not be the normal app account unless specifically approved. |
| `AI_ENABLED`, `AI_PROVIDER`, `AI_MODEL`, `AI_TIMEOUT_MS` | Web, AI generation worker, project-generation worker | AI provider selection/model/time budget. Keep consistent in every process that handles the associated job. |
| `OLLAMA_BASE_URL` | Web and AI/project-generation workers | Private/local Ollama API endpoint when using Ollama; never expose it to candidate browsers. |
| `GEMINI_API_KEY` | Web/AI provider (if Gemini is enabled) | Provider credential; value `[REDACTED_PLACEHOLDER]`. |
| `JUDGE0_URL`, `JUDGE0_AUTH_TOKEN` | Web, validation worker, grading worker | External Judge0 base URL and optional `X-Auth-Token`; token value `[REDACTED_PLACEHOLDER]`. |
| `JUDGE0_PYTHON_ID`, `JUDGE0_JAVASCRIPT_ID`, `JUDGE0_TYPESCRIPT_ID`, `JUDGE0_C_ID`, `JUDGE0_CPP_ID`, `JUDGE0_CSHARP_ID`, `JUDGE0_JAVA_ID`, `JUDGE0_GO_ID`, `JUDGE0_RUST_ID`, `JUDGE0_KOTLIN_ID`, `JUDGE0_PHP_ID`, `JUDGE0_SWIFT_ID`, `JUDGE0_SQL_ID` | Web, validation/grading workers as selected | Judge0 instance-specific language IDs. Confirm them against that instance's `/languages`; IDs are configuration, not portable version constants. |
| `MAIL_OUTBOX_KEY` | Web and mail worker | Encrypts queued mail payloads; value `[REDACTED_PLACEHOLDER]`. |
| `MAIL_PUBLIC_ORIGIN` | Web/mail worker | Origin used to construct public links; align with `APP_ORIGIN`. |
| `SMTP_USER`, `SMTP_APP_PASSWORD` | Mail worker only | SMTP account and app password; password value `[REDACTED_PLACEHOLDER]`. The mail worker owns actual delivery credentials. |
| `PROJECT_RUNNER_URL`, `PROJECT_RUNNER_TOKEN` | Web, validation worker, grading worker | Private runner HTTPS endpoint and bearer credential; token value `[REDACTED_PLACEHOLDER]`. |
| `PROJECT_RUNTIME_IMAGE_DIGESTS`, `PROJECT_RUNTIME_VERIFIED_PROFILES` | Web and validation/grading workers | Deployment gate mapping runtime profile IDs to immutable images and explicitly verified profiles. Apply consistently and restart all consuming processes after changes. |
| `PROJECT_RUNTIME_PROFILE_ID`, `PROJECT_RUNTIME_IMAGE_DIGEST` | Runtime qualification script | Selects/verifies the one runtime profile and expected image for qualification; not a candidate-provided setting. |
| `PROJECT_RUNNER_ENCRYPTION_KEY`, `PROJECT_RUNNER_DB`, `PROJECT_RUNNER_PROFILE_IMAGES` | Standalone runner only | Queue encryption key, local SQLite database path and immutable runtime image mapping. Encryption key value `[REDACTED_PLACEHOLDER]`; protect runner env file and SQLite state. |
| `PROJECT_RUNNER_DEBUG_EXECUTION` | Standalone runner only | Optional diagnostic toggle; keep disabled for production unless controlled debugging requires it. |
| `DOCKER_BIN`, `DOCKER_HOST`, `DOCKER_CONTEXT` | Standalone runner/systemd unit | Pins Docker executable, system daemon socket and context. Use the reviewed system Docker + gVisor configuration, not a rootless context. |
| `HOST`, `PORT` | Standalone runner | Runner bind address/port; documented default is loopback `127.0.0.1:8080`. |
| `NODE_ENV` | App and runner | Runtime mode. |
| `NEXT_TELEMETRY_DISABLED`, `WATCHPACK_POLLING` | Web Compose | Next telemetry and development file watching. Usually development-only. |
| `PROCTORING_ENABLED`, `PROCTOR_RETENTION_DAYS` | App/proctor retention script | Proctoring enablement and retention policy settings. |
| `CHROMIUM_PATH` | Browser smoke test only | Optional Chromium executable path for test execution. |
| `PATH`, `HOME`, `TERM`, `MAVEN_OPTS`, `MAVEN_ARGS` | Runner subprocess/sandbox | Runtime environment for fixed sandbox/PTY launch; these are not application secrets. |

#### Env files and secret handling

The workspace has `.env.local`, `.env.aiven`, `.env.aiven.web`, `.env.mail`, `.env.migrations`, root `.env.example`, and `services/project-runner/.env.example`. The actual values in private env files are not reproduced here. The runner's private host env file is documented outside the repository under `/etc/codebench/`; do not commit it.

#### Aiven TLS/CA setup

The Aiven overlays mount host `./.certs/aiven-ca.pem` read-only into app containers as `/run/secrets/aiven-ca.pem`. `DATABASE_URL` is consumed by Prisma (`env("DATABASE_URL")` in `prisma/schema.prisma`). The Aiven check script expects SSL query options equivalent to `sslmode=require`, `sslaccept=strict`, `sslcert=/run/secrets/aiven-ca.pem`, and `connection_limit=1`; separately reconcile total per-process pools against the Aiven connection budget before production. Use the approved account configuration without placing credentials in this document.

For EC2, install the Aiven CA file through a protected deployment mechanism and mount it read-only at the same container path. Add the EC2's fixed egress/public IP to the Aiven allowlist, keep certificate verification enabled, and use the least-privilege app account. Use a separate approved migration account/connection for schema changes. Never use `prisma db push` against the shared production database.

#### Is Redis or a local database required on EC2?

- **CodeBench app:** no local PostgreSQL or Redis is declared by the current default Compose. PostgreSQL is external Aiven; the app's persisted queues use that database.
- **Project runner:** requires its own durable local SQLite file (`PROJECT_RUNNER_DB`) on the runner host. Protect/back up this state according to the runner's queue-retention requirements.
- **Judge0:** not deployed/configured by this workspace. If the separately operated Judge0 service needs PostgreSQL and Redis, its own deployment must supply them; this repository does not describe whether those are local to the Judge0 host or managed elsewhere.
- Therefore, do not add Redis to the CodeBench EC2 stack merely because Judge0 may use Redis internally. Confirm the external Judge0 operator's topology separately.

## 8. Current Local Build & Run Steps

These are the repository's documented local steps, not an assertion that all external services are bundled or that this is already a hardened EC2 production deployment.

### Minimal UI only

```sh
npm ci
npm run dev
```

This starts the Next development server on `http://127.0.0.1:3000`. Landing/practice UI can be opened without the database; account/assessment flows need PostgreSQL, configuration and their relevant workers.

### Documented Aiven local workflow

The README's normal default is `Start-Project.ps1` with Docker Desktop in Linux-container mode. First initialization is maintenance-gated because it checks shared queue state and changes the local mode:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Start-Project.ps1 -Initialize -MaintenanceConfirmed
```

Subsequent starts use:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Start-Project.ps1
```

The script validates Compose, builds the web image, verifies queue/database access without applying migrations, checks Aiven models and Judge0 configuration, starts `web`, waits for health, then starts the configured validation/grading/analysis/attempt/mail workers. Keep the existing Judge0 VM/SSH tunnel running. Do not use this script for the production Funnel path.

Equivalent documented manual web startup for shared Aiven is:

```sh
docker compose -f compose.dev.yaml -f compose.aiven.yaml config --quiet
docker compose -f compose.dev.yaml -f compose.aiven.yaml up -d --build web
docker compose -f compose.dev.yaml -f compose.aiven.yaml exec web node scripts/db-check.mjs
docker compose -f compose.dev.yaml -f compose.aiven.yaml exec web node scripts/check-aiven-judge.mjs
```

Start only the workers owned/coordinated for that environment. For example, validation/grading use `compose.worker.yaml` and `compose.grading.yaml` plus their Aiven overlays; attempt/mail/analysis have separate Compose files. AI generation requires its migration and AI provider configuration before starting the AI workers. Project generation additionally regenerates Prisma Client before polling.

### Migration ordering

Migrations are reviewed and applied by the designated database maintainer, not automatically by web startup:

```sh
docker compose -f compose.dev.yaml -f compose.aiven.yaml -f compose.migrations.yaml run --rm migrate node scripts/db-migrate.mjs check
docker compose -f compose.dev.yaml -f compose.aiven.yaml -f compose.migrations.yaml run --rm migrate node scripts/db-migrate.mjs apply
```

Do not run these against Aiven without approval. Use the migration connection from the protected migration environment file; never paste its URL into chat, terminal transcripts intended for sharing, or this document.

### Optional components and startup dependencies

1. **Aiven:** network allowlist, CA file, app DB connection and approved migrations must be ready before DB-backed workflows.
2. **Judge0:** separately provisioned VM/service and SSH tunnel/network path must be active before validation, grading or sample code execution. The repository has no Judge0 stack/config to start.
3. **Web and workers:** web must pass health and Aiven/Judge0 checks before the queue workers are started. Workers must receive the same provider/runtime/CA configuration as the web service.
4. **AI:** configure either the selected provider endpoint/model or provider key securely; make the endpoint reachable from the web and corresponding worker containers. AI-generation migrations precede queue use.
5. **Mail:** configure SMTP only in the mail worker and keep `MAIL_PUBLIC_ORIGIN` consistent with the production `APP_ORIGIN`.
6. **Project execution:** install and qualify the standalone runner, system Docker + gVisor `runsc`, and immutable runtime images before enabling project runtime profiles. This is not a Compose startup dependency and must not be replaced with direct execution in the web container.

### EC2 / `codebenchlabs.tech` deployment boundary

This workspace's Compose defaults are development-oriented: source bind mounts, Next dev, loopback host ports, and local worker overlays. It does not include AWS infrastructure-as-code or a complete production EC2 ingress/firewall setup. Before using it for the domain:

1. Build/run the app in production mode behind a TLS reverse proxy or AWS load balancer; publish only HTTPS ingress. Do not expose app workers, database, runner port 8080 or Docker socket publicly.
2. Set `APP_ORIGIN` and `MAIL_PUBLIC_ORIGIN` to the canonical HTTPS `codebenchlabs.tech` origin and `APP_ALLOWED_ORIGINS` to the exact allowed browser origin. Frontend APIs remain same-origin.
3. Connect EC2 to Aiven using a protected CA mount and least-privilege database credentials; allowlist a stable EC2 egress IP and verify TLS.
4. Provision Judge0 separately and verify its version, authentication, language IDs, worker capacity, Redis/PostgreSQL requirements and private network reachability. Those facts are not in this checkout.
5. Run the project runner as its dedicated hardened systemd service on the isolated Ubuntu host; verify `runsc`, pinned image digests, Caddy/private HTTPS reachability, timeouts and cleanup before enabling any runtime profile.
6. Persist/backup the runner SQLite queue and other required state. Review the `.data/` practice JSON persistence before scaling to multiple web replicas; ephemeral container files are not shared durable storage.
7. Keep production secrets in an approved secret manager or protected files, not Compose literals or source. Every secret value in copied documentation/examples must be `[REDACTED_PLACEHOLDER]`.
