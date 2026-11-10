# TransFlow AI Video Workflow — Architecture Investigation and Implementation Plan

**Review draft · 2026-10-12 · inspected commit `0c64162` plus the existing working tree**

**Planning only.** This document is the sole deliverable. No source, migrations, dependencies, deployment configuration, or running services were changed. No packages were installed, builds/tests executed, providers called, migrations run, or deployments performed. Provider documentation was consulted read-only. Repository tests are evidence of intended coverage, not proof that this checkout passes them.

Evidence labels used throughout:

- **VERIFIED**: directly supported by inspected source/configuration, or explicitly identified official provider documentation. Repository evidence verifies implementation/configuration presence, not live deployment behavior.
- **INFERRED**: interpretation of that evidence; requires runtime or architectural validation.
- **PROPOSED**: design for the extension; not an existing capability or an approved product requirement.
- **UNKNOWN**: not established by this investigation.

All repository paths below are relative to the repository root. The evidence register supplies file and line references for abbreviated citations such as **E06**. Resource numbers are estimates unless explicitly described as configured limits. Secret names may be discussed; secret values are omitted.

## 1. Executive Summary

**VERIFIED:** TransFlow already has much of the platform needed for video generation: Java 21/Spring Boot 3.5.16 orchestration, PostgreSQL-backed jobs and stages, RabbitMQ transport, Redis caches, a stateless FastAPI AI adapter layer, a separate FastAPI/FFmpeg media processor, React 19 with polling, tenant/project access checks, provider key encryption, usage logs, and credit charging. It is a **modular Spring monolith with two specialized processing services**, not an unimplemented architecture diagram. [E02–E16]

**VERIFIED:** Full creative image/video generation is absent from the active application. Python has unused IMAGE/VIDEO capability constants, but the registered adapters, request capability literals, Java capability validation, and database constraints do not support generation. `summary.generative` is an alias for source-video summarization; `generative_compose.py` assembles existing source cuts and narration. Neither is a text-to-video provider integration. [E10, E11, E16, E19]

**PROPOSED primary architecture:** retain the four application services and current infrastructure. Add one Spring module, `com.app.modules.video_generation`, implementing a bounded, versioned task DAG. PostgreSQL owns workflow state, attempts, provider operation IDs, timers, approvals, and accounting. RabbitMQ carries dispatch notifications through a transactional outbox. Spring remains the sole queue consumer and database writer; FastAPI exposes stateless provider submit/status/cancel/download operations; the existing media worker renders a new timeline contract. Use existing five-second client polling initially.

**PROPOSED primary orchestration choice:** PostgreSQL state machine + existing RabbitMQ, with durable due-time scans, leases, outbox publication, and attempt fencing. Do not add Temporal, Redis task queues, Kafka, six agent services, Kubernetes, or a new composition service for the initial extension. Temporal remains an alternative if the bounded workflow grows into a broad workflow platform; it would replace orchestration ownership, not run beside the proposed scheduler.

**VERIFIED scope conflict:** authoritative documents explicitly exclude Creative Production and Image/Video Gen. This task authorizes analysis of a possible extension, not implementation or an implicit revision of the SRS. Any subsequent implementation must first ratify generation scope, modify the authoritative SRS/architecture/database/API documents, allocate new error codes, and preserve the excluded text/TM/voice-cloning/lip-sync domains. [E01]

Highest-priority work after architectural/product approval:

1. Ratify scope and hard budget/retention/approval rules; select one image and one video provider through account-capability validation.
2. Establish generation job/task persistence, reservations, attempt-scoped accounting, durable due times, outbox dispatch, and accepted-but-unrecorded provider recovery **before paid video submission**.
3. Build a 2–3 scene path using existing LLM/TTS/VLM/storage components plus generation adapters and a timeline renderer.
4. Add scene regeneration and bounded QC repair; verify crash recovery, tenant isolation, cancellation, and compatibility with localization/summarization.

## 2. AS-IS TransFlow Architecture

### 2.1 Repository map and authority

| Path | VERIFIED responsibility | Architectural interpretation |
|---|---|---|
| `docs/` | SRS, architecture, database, API, response convention, deployment/security, pricing calculation | Authoritative requirements. Files differ in age; implementation discrepancies are reported rather than silently resolved. |
| `backend-main/` | Java 21, Spring Boot, REST controllers, services, JPA repositories, Flyway, security, AMQP, Redis, S3 SDK | Business/system of record and pipeline execution owner. |
| `backend-ai/` | FastAPI, Pydantic, httpx, provider adapters, prompts, STT/TTS, translation, summary, VLM, separation, tests | Stateless with respect to business state. Has process caches and S3 cache maintenance; “stateless” does not mean no temporary state. |
| `backend-media-worker/` | FastAPI API, FFmpeg/ffprobe, mixing, source-cut composition, callbacks, tests | HTTP processing service, **not** a Python RabbitMQ consumer. In-flight background tasks/cancel flags are process-local. |
| `frontend/` | React 19/Vite/TypeScript/Tailwind 4, TanStack Query, Zustand, routing, desktop and mobile layouts | One SPA with responsive/mobile routes; no separate native iOS/Android application found in active sources. |
| `infra/freellmapi/` | Dockerfile and speech patch for an external proxy image | Optional development proxy; production Compose includes FreeLLMAPI. Not the workflow engine. |
| `deploy/` | VPS deployment script, performance diagnosis, host nginx TLS/proxy templates, fail2ban configuration | Single-host operations scaffolding. |
| `docker-compose.yml` | PostgreSQL 16, Redis 7, RabbitMQ 3.13, SeaweedFS, AI service, media worker; optional FreeLLMAPI; commented Java/frontend containers | Developers can run Java/Vite on host with infrastructure/Python in containers. |
| `docker-compose.prod.yml` | Four application images + infrastructure + FreeLLMAPI + one-shot storage TTL initializer | Configured single-VPS stack; not evidence of current live container health or resource usage. |
| `.github/workflows/` | Java/Python/frontend CI, dependency/security checks, image builds and SSH deployment | Active build contexts are root service directories. |
| `transflow/` | Ignored local historical tree containing older documentation, frontend APIs, and a composition worker | `.gitignore:106` excludes it; `git ls-files transflow` returned zero paths. Root CI/CD does not build it. Do not count it as an active service or restore it wholesale. |
| `backup/`, `.idea/`, `.claude/`, `.serena/`, `.playwright-mcp/`, caches | Present local directories | Not evidence of provisioned infrastructure, backup automation, or application services. Sensitive/local state was not used as product configuration. |

Evidence: [E01–E03, E18, E20, E23]. No standalone shared library package was found in the active build; Java `common/` and Python protocol types are in-service shared code. The Member A/B task-split documents named by AGENTS are **not present in current root `docs/`**; their references cannot be treated as inspected specifications.

### 2.2 Current architecture diagram

**VERIFIED configuration/source topology; UNKNOWN current live deployment.**

```mermaid
flowchart TB
    U[Browser: desktop and mobile SPA] -->|HTTPS| N[Host nginx: TLS and limits]
    N --> FE[Frontend nginx and React SPA]
    FE -->|JSON and job polling| C[Spring Boot modular monolith]
    N -->|Signed GET media URLs| O[SeaweedFS S3-compatible storage]
    C --> PG[(PostgreSQL 16)]
    C --> R[(Redis 7: sessions, cache, limits, callback dedupe)]
    C -->|Publish| Q[RabbitMQ: media.stage.*]
    Q -->|Only Spring consumes| C
    C -->|Internal REST and resolved context| AI[FastAPI AI Gateway]
    C -->|Internal REST; background processing| W[FastAPI Media Worker: FFmpeg]
    W -->|HMAC progress and complete callbacks| C
    C --> O
    W --> O
    AI --> O
    AI --> EXT[External LLM, STT, TTS and Vision APIs]
    AI --> F[FreeLLMAPI proxy]
    F --> EXT
```

### 2.3 Backend design

**VERIFIED:** Controllers wrap JSON responses in `ApiResponse<T>`; Spring `@Service` classes implement business/access rules, JPA repositories persist UUID-based entities, and constructor injection connects layers. Global exception handling uses centralized numeric `ErrorCode`; AI-stage diagnostics have an additional typed provider error representation. Flyway controls schema creation; Hibernate runs `ddl-auto: validate`, with open-in-view disabled. [E02, E04, E05]

Active Java modules are `auth`, `workspace`, `project`, `credit`, `provider`, `preset`, `notification`, `dashboard`, `media_asset`, `media_job`, `summarization`, `batch`, `glossary`, `qa`, plus `platform`, `guide`, and a small `transformation` capability facade. The last three are actual source modules beyond the AGENTS directory example. `transformation` is not a generic creative engine. [E03, E19]

**VERIFIED:** JWT access authentication, refresh sessions/cookies and Google OAuth are present. Workspace roles are Lead/Member/Client; project assignment limits access. Service interfaces such as `WorkspaceAccessService`, `CreditService`, `ProviderResolverService`, `PresetResolverService`, and `NotificationService` already support cross-module reuse. **INFERRED risk:** a method taking both workspace and project identifiers must still prove that the project belongs to that workspace; the Lead early return in `WorkspaceAccessServiceImpl.requireProjectAccess(workspaceId,...)` is not itself that proof. New endpoints must explicitly validate this relationship. [E05, E12]

**VERIFIED:** Spring publishes/consumes durable direct-exchange stage queues, synchronously calls AI REST for STT/summary/translation/TTS/separation, and submits extract/mix/render to HTTP background processing. Redis handles supporting session/rate-limit/provider cooldown/dedupe concerns. `@Async` also appears for email/voice syncing; virtual-thread futures in platform health probes are unrelated to durable media execution. [E06–E09, E14]

**INFERRED classification:** modular monolith at the business core, layered service/repository architecture, message-dispatched linear orchestration, and specialized stateless processing services. There is no evidence of a general event-sourced domain, active Temporal/Kafka/Celery/RQ/BullMQ workflow runtime, or Python queue ownership in the root services. Search results were bounded to active source/configuration, excluding historical/dependency trees.

### 2.4 Existing request and data flow

Trace a localization job with voice-over:

1. SPA authenticates through the fetch API client. Access-token refresh uses a shared in-flight refresh request and the HttpOnly cookie. UI roles are convenience checks; the backend is authoritative. [E05, E17]
2. User uploads 8 MiB chunks through nginx to Spring. `MediaUploadSessionServiceImpl` keeps staging/session files on local disk. Complete probes the actual file and creates a `SOURCE_VIDEO` asset in S3-compatible storage. Uploaded source limits are 500 MiB/30 minutes. Consent references the current terms version. [E13, E18]
3. `POST /api/workspaces/{workspaceId}/media/jobs` checks project access, source asset/consent, recipe, language/voice, selected mode, and credit availability. It snapshots preset/render configuration and initializes eight stage rows, skipping inapplicable stages. [E04, E12, E19]
4. Dispatcher takes the job pessimistic lock, selects the first runnable stage after predecessors/checkpoints/QA settle, sets a new correlation/attempt, marks PROCESSING, and arranges publication **after transaction commit**. [E06, E07]
5. Spring's Rabbit listener runs the stage. For extract/mix/render it sends REST to the worker; for AI stages it resolves BYOK/platform credentials and calls FastAPI with complete context. Provider adapters perform vendor HTTP operations. [E08–E11]
6. AI results include transcript segments, authored scripts/cuts, translations, TTS clips or VLM observations, plus usage/error metadata. Spring persists output refs/subtitle rows, charges credit, records usage, and advances through the callback service. [E10, E14]
7. The media worker downloads assets, runs FFmpeg outside its event loop, validates output before upload, and sends timestamped HMAC callbacks. Spring locks the job and rejects terminal/stale completion results. [E09, E15, E16]
8. Manual checkpoints halt progression; edits mark downstream stages STALE rather than silently buying more AI work. Watchdog/reconciler sweeps recover overdue/idle stages. Cancellation is graceful. [E07, E09, E12]
9. SPA polls approximately every five seconds for active jobs/stages. Export/output-package services verify access and QA gates, then return signed URLs so the browser reads media directly from storage. [E17, E19]

**Limit:** an after-commit publisher is not an atomic database/broker transaction. A crash or failed publish after the database claim can leave no queue delivery. Reconciler/watchdog can eventually recover, but this is not an outbox guarantee. Provider charging can also occur before durable stage completion. These distinctions matter for costly generation. [E06, E09, E14]

### 2.5 Evidence register

Line references describe the inspected working tree, not a permanent line-number API. Linked paths start from this document's `docs/plans/` location.

| ID | Repository evidence and important lines |
|---|---|
| E01 | [AGENTS.md](../../AGENTS.md):46–54 excludes Creative Production/Image/Video Gen; 148–205 defines design authority, module boundaries, service RBAC, statelessness and locks. [SRS](../SRS.md):271–316 scope; [System Architecture](../System_Architecture.md):13–21 invariants, 55–58 excluded domains; [Database Design](../Database_Design.md):3 identifies v3.4. |
| E02 | [Java dependencies](../../backend-main/pom.xml):5–8 Boot 3.5.16, 29–30 Java 21, 66–164 web/security/JPA/Redis/AMQP/Flyway/MinIO/H2. [AI requirements](../../backend-ai/requirements.txt):2–12 FastAPI/Pydantic/httpx/MinIO/tests. [Worker requirements](../../backend-media-worker/requirements.txt):2–14 adds pydub. [Frontend dependencies](../../frontend/package.json):6–45 actual frameworks/tooling. |
| E03 | [.gitignore](../../.gitignore):106 excludes `/transflow/`; [CD workflow](../../.github/workflows/cd.yml):40–47 root image contexts; [legacy README](../../transflow_origin/README.md):56–68, 121 and 181 historical composition/creative description. Java [entry point](../../backend-main/src/main/java/com/app/BackendMainApplication.java):19–20 async/scheduling. |
| E04 | [V1 schema](../../backend-main/src/main/resources/db/migration/V1__init_tables.sql):15–79 users/workspaces/projects; 123–176 credit/providers; 233–443 batch/media/jobs/stages/proposals/subtitles; 462–537 QA/ledger/usage/notifications. [V2 indexes](../../backend-main/src/main/resources/db/migration/V2__init_indexes.sql):53–107 media/QA/usage indexes. Migrations inspected are V1–V9. |
| E05 | [Application YAML](../../backend-main/src/main/resources/application.yaml):17–34 PostgreSQL/JPA/Flyway; 62–82 listeners/scheduling; 90–103 actuator; 114–141 single-instance staging/maintenance; 165–189 storage/internal clients. [SecurityConfig](../../backend-main/src/main/java/com/app/common/security/SecurityConfig.java):82–97 stateless JWT/security policy; 52 and 96 HMAC-only callback path. [CryptoService](../../backend-main/src/main/java/com/app/common/crypto/CryptoService.java):20–28, 55, 74 AES-GCM. [ApiResponse](../../backend-main/src/main/java/com/app/common/dto/ApiResponse.java), [ErrorCode](../../backend-main/src/main/java/com/app/common/exception/ErrorCode.java), [GlobalExceptionHandler](../../backend-main/src/main/java/com/app/common/exception/GlobalExceptionHandler.java). |
| E06 | [Rabbit topology](../../backend-main/src/main/java/com/app/modules/media_job/pipeline/MediaPipelineRabbitConfig.java):22–44 Spring-only durable direct queues; 53–57 template. [Publisher](../../backend-main/src/main/java/com/app/modules/media_job/pipeline/MediaStageMessagePublisher.java):21–38 after-commit send. [Listener](../../backend-main/src/main/java/com/app/modules/media_job/pipeline/MediaStageProcessListener.java):18–26 eight queues. |
| E07 | [Dispatcher](../../backend-main/src/main/java/com/app/modules/media_job/pipeline/MediaPipelineDispatcher.java):81–132 job lock, first runnable stage and correlation; 150–193 graceful worker cancel; 202–265 checkpoint/QA gates. [Job repository](../../backend-main/src/main/java/com/app/modules/media_job/repository/MediaJobRepository.java):22–23 pessimistic write. |
| E08 | [Stage executor](../../backend-main/src/main/java/com/app/modules/media_job/pipeline/MediaStageExecutionService.java):117 process-local runningAttempts; 222–260 validation/routing; 945–1019 separation/STT; 1248–1408 partial TTS recovery; 1625–1678 credit/usage. [REST clients](../../backend-main/src/main/java/com/app/common/config/RestClientConfig.java):37–75 internal clients, 10/16-minute AI waits; 79–83 internal token. |
| E09 | [Recovery service](../../backend-main/src/main/java/com/app/modules/media_job/pipeline/MediaStageRecoveryService.java):37–55 stage budgets/attempt limits; 87–129 locked recovery; 164–194 in-memory deferred timer. [Watchdog](../../backend-main/src/main/java/com/app/modules/media_job/pipeline/MediaStageWatchdog.java):41–69 scheduled sweep/cancel. [Reconciler](../../backend-main/src/main/java/com/app/modules/media_job/maintenance/MediaJobReconciler.java):64 onward. |
| E10 | [AI entry point](../../backend-ai/app/main.py):22–33 routes/token middleware; [AI media API](../../backend-ai/app/api/media.py):43–158 STT/brief/summary/refine/narrative/TTS/VLM routes; [text API](../../backend-ai/app/api/routes.py):73–105 translation; 161–213 QA; 279–351 completion followed by chunked SSE. [Contract](../../backend-ai/app/schemas/contract.py):19–48 protocols/capabilities; 58–61 usage; 167–239 STT/brief/cuts; 244–315 narrative; 321–406 TTS. |
| E11 | [Adapter interface](../../backend-ai/app/services/protocol/adapter.py):111–172 chat/STT/TTS; 240–245 optional hints. [Registry](../../backend-ai/app/services/protocol/registry.py):64–75 six adapters. [Python enum](../../backend-ai/app/services/protocol/types.py):16–23 unused IMAGE/VIDEO/EMBEDDING symbols; 122–174 output types. [OpenAI-compatible adapter](../../backend-ai/app/services/protocol/openai_compatible.py):192–214 supported capabilities. [Java capability map](../../backend-main/src/main/java/com/app/modules/provider/util/ProviderProtocolCapabilities.java):20–27. |
| E12 | [Access service](../../backend-main/src/main/java/com/app/modules/workspace/service/impl/WorkspaceAccessServiceImpl.java):34–79 project access/write; [Job service](../../backend-main/src/main/java/com/app/modules/media_job/service/impl/MediaJobServiceImpl.java):147–182 source/consent/recipe; 282–324 stage setup; 438–469 cancellation; 519–546 ownership/checkpoint; 553–601 rerun; 740–765 staleness. |
| E13 | [Asset service](../../backend-main/src/main/java/com/app/modules/media_asset/service/impl/MediaAssetServiceImpl.java):31–32 limits; 101–136 probe/upload registration; 164–165 source-only listing. [Upload sessions](../../backend-main/src/main/java/com/app/modules/media_asset/service/impl/MediaUploadSessionServiceImpl.java):245 cleanup; [Storage service](../../backend-main/src/main/java/com/app/modules/media_asset/service/impl/MediaStorageServiceImpl.java):41–67 internal/public URL signing; 113–155 listing/deletion; 158–159 legacy providerName; 168–179 writes. |
| E14 | [Credit service](../../backend-main/src/main/java/com/app/modules/credit/service/impl/CreditServiceImpl.java):167–173 affordability; 177–205 locked debit/transaction; 209–216 payer. [Credit account repository](../../backend-main/src/main/java/com/app/modules/credit/repository/CreditAccountRepository.java):23–25 lock. [AI charging](../../backend-main/src/main/java/com/app/modules/media_job/pipeline/MediaStageExecutionService.java):1655–1678 charging separate from best-effort usage logging. [Render callback charging](../../backend-main/src/main/java/com/app/modules/media_job/callback/service/impl/MediaCallbackServiceImpl.java):213–235. |
| E15 | [Callback controller](../../backend-main/src/main/java/com/app/modules/media_job/callback/controller/MediaCallbackController.java):54–85 signature/dedupe; [Callback service](../../backend-main/src/main/java/com/app/modules/media_job/callback/service/impl/MediaCallbackServiceImpl.java):77–96 progress, 107–150 locked terminal/cancel behavior, 186–202 completion correlation. [Redis dedupe](../../backend-main/src/main/java/com/app/modules/media_job/callback/service/impl/CallbackDedupeStoreImpl.java):13–29 24h, separate check/set. [HMAC verifier](../../backend-main/src/main/java/com/app/modules/media_job/callback/util/HmacVerifier.java):24–47 timestamp/raw-body signing. [Python callbacks](../../backend-media-worker/app/services/callback.py):21–48 bounded retries; 51–110 contracts. |
| E16 | [Render API](../../backend-media-worker/app/api/render.py):42 process semaphore; 185–218 source-based request; 231–261 BackgroundTasks/cancel; 548–594 validation; 600–640 random output keys/callback. [FFmpeg](../../backend-media-worker/app/services/ffmpeg.py):148–158 argv subprocess/timeouts; [Mix executor](../../backend-media-worker/app/services/mix_executor.py):40–145 placement/gain/ducking; [Generative compose](../../backend-media-worker/app/services/generative_compose.py):361–459 source-cut/TTS assembly. [Render validators](../../backend-media-worker/app/services/render_validation.py):100–209 duration/streams; 243–297 subtitles. [Cancel registry](../../backend-media-worker/app/services/cancel_registry.py):7–35 process-local flags. |
| E17 | [Media hooks](../../frontend/src/hooks/useMedia.ts):56–95 five-second polling; 283–302 cancellation/output; [API transport](../../frontend/src/lib/api/client.ts):123–170 cookie refresh; 190–276 fetch/XHR/envelope; [Transformation API](../../frontend/src/api/transformation.ts):114–163 media create/get/cancel/export, 644 onward chunk upload; [Auth store](../../frontend/src/store/authStore.ts):12–18 cookie/access token, 28 onward persisted store. [Mobile adapter](../../frontend/src/mobile/routes/MobileWorkspaceAdapter.tsx):81 onward mobile/desktop routes; [SSE hook](../../frontend/src/hooks/useSSE.ts):53–60 legacy authenticated stream utility. |
| E18 | [Production Compose](../../docker-compose.prod.yml):13–18 resource comments; 32–126 DB/cache/storage/broker; 149–214 AI/worker limits/config; 218–308 Spring config/dependencies/health; 310–324 frontend/volumes. [Dev Compose](../../docker-compose.yml):5–80 infrastructure, 124–129 optional proxy, 147–184 worker/commented Spring. [Deployment Network](../Deployment_Network.md):10 historical measurement, 23–69 routing, 204 single-instance upload, 318 onward operational limits. |
| E19 | [Job entity](../../backend-main/src/main/java/com/app/modules/media_job/entity/MediaJob.java):17–19 explicit legacy separation; 27–38 recipes/root source; 124 job enum. [Stage entity](../../backend-main/src/main/java/com/app/modules/media_job/entity/MediaJobStage.java):85–95 fixed stages/statuses. [Controller](../../backend-main/src/main/java/com/app/modules/media_job/controller/MediaJobController.java):56–206 APIs. [Export service](../../backend-main/src/main/java/com/app/modules/media_job/service/impl/MediaExportServiceImpl.java):37–57 signed export; 98–105 publish gate. [Transformation facade](../../backend-main/src/main/java/com/app/modules/transformation/controller/TransformationController.java):11–22 capabilities only. |
| E20 | [CI](../../.github/workflows/ci.yml):39–40 Java tests, 75–82 AI tests, 127–132 worker tests, 169–189 frontend tests/build. [Security CI](../../.github/workflows/security.yml), [CD](../../.github/workflows/cd.yml):40–47 image contexts, 145–165 protected env/SSH deployment; [Deploy script](../../deploy/server-deploy.sh):167–198 health wait/smoke/image pruning. [AI Dockerfile](../../backend-ai/Dockerfile):1 Python 3.11, 10–15 no Torch/Demucs; [GPU Dockerfile](../../backend-ai/Dockerfile.gpu):1 CUDA, 14–16 Torch/Demucs; [Worker Dockerfile](../../backend-media-worker/Dockerfile):1 Python 3.12; [Java Dockerfile](../../backend-main/Dockerfile):3/12 Java 21, 13 FFmpeg; [Frontend Dockerfile](../../frontend/Dockerfile):5 Node 22, 25 nginx. |
| E21 | [Prompt builders](../../backend-ai/app/core/prompts.py):303 translation, 396 QA, 425 script, 620 brief, 759 semantic planner, 930 writer, 1083 multimodal writer. [Narrative gateway](../../backend-ai/app/services/narrative_summarize_gateway.py):11–44 planner/writer/allocator dependencies; [Script gateway](../../backend-ai/app/services/script_gateway.py):213–230 source-range correction; [Structured JSON parser](../../backend-ai/app/api/structured.py):17 onward. [Summary service](../../backend-main/src/main/java/com/app/modules/summarization/service/impl/SummarizationServiceImpl.java):34 five-refine limit, 155 onward refine; [Redis refine store](../../backend-main/src/main/java/com/app/modules/summarization/service/impl/RefineSessionStoreImpl.java). |
| E22 | [TTS gateway](../../backend-ai/app/services/tts_gateway.py):128–197 synthesis/cache/partial errors; 252–328 cache keys and execution info. [Generated cache](../../backend-ai/app/services/generated_asset_cache.py):96 keys, 143 metadata, 359 S3 implementation, 626 maintenance; [VLM gateway](../../backend-ai/app/services/visual/vlm_gateway.py):343 contract, 476–523 semaphore=3/gather; [Visual cache](../../backend-ai/app/services/visual/visual_cache.py); [Config](../../backend-ai/app/core/config.py):81–100 cache; 113–120 misleading image-provider settings; [Demucs adapter](../../backend-ai/app/services/separation/demucs_adapter.py):52–90 GPU/CPU execution. |
| E23 | [Retention sweeper](../../backend-main/src/main/java/com/app/modules/media_job/maintenance/MediaRetentionSweeper.java):27–29 policy, 58 skip prefixes, 113–131 deletion/purge; [Security hardening](../Security_Hardening.md):6–28 controls, 42 onward partially stale follow-up list; [Host nginx](../../deploy/nginx/transflow.conf.template):87 body limit, 100 internal blocked; [Frontend nginx](../../frontend/nginx.conf):36–53 proxy/internal blocked. |
| E24 | [Provider resolver](../../backend-main/src/main/java/com/app/modules/provider/service/impl/ProviderResolverServiceImpl.java):31–36 BYOK/pool, 75–123 resolve, 192–245 weighted availability/decrypt, 258–284 voice checks. [Provider health](../../backend-main/src/main/java/com/app/modules/provider/service/impl/ProviderHealthServiceImpl.java); [Validation gateway](../../backend-ai/app/services/validate_gateway.py):133/176 connection/auth; 236/261/308/356 capabilities; 451 optional features. [QA service](../../backend-main/src/main/java/com/app/modules/qa/service/impl/QaServiceImpl.java):28 non-overridable overlap, 72–104 audited override. |

## 3. Existing Feature and Component Inventory

### 3.1 AI/media capability inventory

All rows describe **active root source** unless marked otherwise. API-key context is internal only.

| Capability | VERIFIED implementation and input → output | Dependencies | Limitation and reuse decision |
|---|---|---|---|
| LLM text | `llm_gateway.chat`, registry and OpenAI-compatible/Anthropic/DashScope adapters; provider + system/user prompt → text, usage, finish reason/request ID. [E10, E11] | httpx, typed errors, runtime provider/model resolution | Reuse for planning/writing. Do not interpret a protocol as proof a specific model supports every capability. |
| Translation + glossary | `/ai/translate`; language/text/segments/glossary/context → translated text/segments and usage. [E10, E21] | XML-tagged prompts, structured parser, TEXT adapters | Existing language service can localize generated narration; source-video timing logic is not a creative storyboard. |
| Script-first summary | `/media/summarize/script`, `/refine`; transcript + requested duration + provider → authored script, source-linked segments/cut plan and usage. [E10, E21] | prompts, timeline/coverage/narration logic, source grounding | Reuse structured prompting and pacing helpers; new creative contracts must not require source timestamps or invent transcript evidence. |
| Hybrid cut summary | `/media/summarize`; timed transcript → proposals containing cut ranges/reasoning/duration. [E10] | LLM, deterministic duration checks | Source-selection only; reuse validation patterns, not its source-coverage business rules. |
| Content brief | `/media/understand/brief`; transcript → content brief + usage. [E10] | LLM prompt | Extracts a brief from source material. Add prompt-to-creative-brief service alongside it rather than misusing transcript input. |
| Narrative planning/writing | `/media/summarize/narrative`, planner/writer/allocator modules; transcript + intent/duration/optional VLM evidence → narrative sections, refs, warnings. [E21] | stateless LLM calls, deterministic allocation, structured contracts | Logical planning pipeline already exists; no persistent autonomous agent framework. Reuse patterns/pure pacing helpers with new generation schemas. |
| STT | `/media/stt`; audio ref/URL, optional source language/duration, provider → detected language, timed segments, audio-seconds usage. [E10] | compressed/chunked audio handling, OpenAI-compatible/DashScope/Azure/ElevenLabs adapters | Reuse for optional narration verification/subtitle alignment fallback. Not needed before creative planning. |
| TTS | `/media/tts`; voice ID + segment text + provider → per-segment bytes/ref/base64, duration, status/error, usage/execution info. [E10, E22] | registered speech adapters, audio normalization/probing, cache | Reuse adapter/gateway and voice catalogue; add reference-based binary output and optional alignment fields for generation. Existing per-scene duration policy must be explicit. |
| Voice discovery | `/media/tts/voices`; provider context → normalized voices/languages/discovery mode. [E10, E11, E24] | Azure/Google/ElevenLabs/static/manual strategies | Reuse language gates and UI VoiceSelector. Piper is present in frontend compatibility types/tests, but not active registry support; Amazon Polly literal also lacks a registered adapter. |
| Multimodal understanding | `/media/understand/visual`; video/ref/URL + sample settings + provider → sampled observations/scenes/context/cost/usage. [E10, E22] | ffmpeg frames, TEXT+VISION adapter support, token budget, process cache, semaphore=3 | Reuse for sampled continuity/QC; it is visual analysis, not image synthesis. Image-provider settings do not establish generation. |
| Separation | `/media/source-separate`; source audio facts + engine/model context → stem/manifest refs. [E22] | local Demucs on GPU image; CPU fallback path, FFmpeg and object storage | Existing CPU image omits Torch/Demucs. Do not describe CPU fallback as real vocal separation. New narration/music can mix directly; generation requires no Demucs or GPU. |
| TTS asset cache | Content-addressed S3 optimization with provenance, capacity/maintenance and fail-open behavior. [E22] | MinIO client against S3-compatible storage | Reuse fingerprint/provenance patterns. Cache objects are evictable and not the authoritative generated-asset catalogue; tenant policy needs review. |
| Media extraction/probe | Worker extract/probe/frame APIs; object ref → audio/frames/media facts. [E13, E16] | FFmpeg/ffprobe, local temp disk, S3 | Reuse for asset ingestion/QC/thumbnail selection. |
| Mixing | MixPlan V1 input tracks/placements/gain/ducking → mixed WAV/duration/warnings. [E16] | pydub/FFmpeg, downloads, memory for decoded audio | Reuse plan/compiler structure. Long multi-track content can amplify memory; validate track types and consider FFmpeg streaming where needed. |
| Rendering/composition | Render source ref, cuts, subtitle track, audio context, aspect and optional generative beats → MP4/sidecars/validation/probe via callbacks. [E16] | FFmpeg, semaphore, BackgroundTasks, S3 | Strong reuse of primitives. Current contract assumes one source video; generated clips need a new versioned timeline entry point. |
| Translation QA + render QA | `/ai/qa` returns structured issues; Spring stores severity/block actions/overrides; render validators verify streams/duration/subtitles. [E10, E16, E24] | LLM + deterministic validators + service gates | Reuse rules and audited overrides; current QA table requires a subtitle segment, so visual/scene/render findings require a generalized subject. |
| Usage and credit | Measured tokens/audio-seconds/characters/render-seconds mapped to pricing and ledger; BYOK and payer policy separate. [E04, E14] | PostgreSQL locks, pricing versions, dashboard/read models | Reuse ledger/payer/pricing. No active reservation API, attempt-scoped unique charge, actual vendor monetary ledger or image/video units found. |
| Streaming/tool calling | AI translation SSE completes an LLM call then yields text chunks; DashScope speech handles vendor streaming. Frontend SSE utility exists but has no active `useSSE` consumer found. [E10, E11, E17] | StreamingResponse/httpx/SSE helper | Not an end-to-end workflow event stream. Tool calling hints are false; no active agent/tool execution loop found. Do not add one for the workflow. |
| Image/video generation | **VERIFIED absence** of active generation routes/adapters; tests explicitly reject OpenAI/Anthropic IMAGE/VIDEO support. [E11, E22; `backend-ai/tests/test_protocol_adapters.py:58–66`] | None implemented | Requires new adapter methods/contracts and capability/schema extensions. Historical composition code is outside the active build. |

### 3.2 Persistence, async and frontend inventory

**VERIFIED:** V1–V9 migrations define users/auth sessions, workspace/project membership, terms/consents, provider/voice configuration, credit packages/accounts/pricing/purchases/transactions, media presets/assets/jobs/stages, batches, summary proposals/segments, subtitles, glossary, QA/overrides, usage logs, notifications, guides/legal documents, platform audit and user activity logs. Job/stage JSONB refs hold execution metadata; generated binaries usually live in object storage and stage refs. Merely declaring asset types in schema does not mean every derived output is registered as a `media_assets` row: the inspected executor/callback chiefly persists output refs, while asset upload registration is source-focused. [E04, E08, E13, E15]

**VERIFIED:** there is concurrency across jobs through configured Rabbit consumers, and limited parallelism inside VLM sampling. There is no scene-level durable fan-out/fan-in graph. Durable job states are PENDING/PROCESSING/COMPLETED/FAILED/CANCELLED; stage states include STALE, SKIPPED and cancellation variants. [E05–E09, E19, E22]

**VERIFIED:** UI building blocks include JobsTable, PipelineStepper, StageBadge, CancelJobModal, ProposalPanel, NarrativePlanViewer, MediaQaPanel, ReviewVideoPane, ExportPanel, RenderPreparationPanel, VoiceSelector, subtitle styling and preset pickers. Reuse their presentation patterns; they contain assumptions about existing stage enums/recipes and cannot simply be pointed at arbitrary DAG data. Client request abort is distinct from server job cancellation. [E17; `frontend/src/components/media-studio/`]

### 3.3 Verification and uncertainty

The filesystem inventory found 82 Java `*Test.java` files, 55 AI `test_*.py` files, 19 media-worker test files, and 98 frontend `.test.ts/.test.tsx` files. These are **file counts, not test-case counts or pass results**. CI runs the relevant suites/build, but neither CI status nor local runtime was evaluated. [E20]

Important documentation drift: older docs describe MinIO while Compose uses SeaweedFS; Database_Design mentions historical V11/V13+ versions while root migration files are V1–V9; Security_Hardening includes older nginx/refresh/dependency follow-ups despite newer source/configuration. The task-split files referenced in AGENTS are missing. Live migration history, configured credentials/models, backups, actual traffic, deployed version, current memory consumption, broker policy and object-versioning support remain **UNKNOWN**. No live credential/configuration file was opened to resolve them.

## 4. Reusable Components

| Existing component | Current responsibility | Potential AI video role | Reuse strategy | Required changes |
|---|---|---|---|---|
| Spring `common/` [E05] | API/security/configuration/exception infrastructure | Same public service/API foundation | Use directly | Ratify error codes; typed generation errors and input limits. |
| Workspace/project/access [E12] | Tenancy, assignment, ownership rules | Generation authorization | Public service interfaces | Enforce workspace/project relation and new ownership policy explicitly. |
| Provider resolver/crypto/health [E24] | BYOK/pool choice, key encryption, cooldown, voice checks | Resolve generation credentials | Extend interfaces/capability maps | Pin accepted task to provider/account; generation model metadata and credentials lifecycle. |
| LLM adapters/prompts/JSON parsing [E11, E21] | Text/narrative generation | S1–S4 planning and review | Extend stateless services | New generation schemas/prompts, prompt version/fingerprints; no transcript-only constraint. |
| Existing stage dispatcher/recovery [E07, E09] | Linear stage progression and recovery | Proven patterns for generation task transitions | Reuse locking, error taxonomy, checkpoint concepts; add a sibling bounded DAG scheduler | Durable due times, leases, outbox, graph dependencies, immutable attempts. Preserve current recipe dispatch. |
| RabbitMQ [E06] | Stage dispatch | Generation task actions | Same broker, separate exchange/queues | Confirms/mandatory return handling, DLQ, fair routing; bounded listeners. |
| Credit/pricing/usage/dashboard [E14] | Debit/ledger/payer and usage reporting | Reserved budgets, scene/provider spend | Extend module A services | Reservations, unit-aware rate snapshots, unique settlement keys, generation references. |
| MediaStorageService / S3 [E13, E18] | Binaries and presigned access | All generated assets/deliverables | Keep SeaweedFS and client library | Register immutable asset versions, lifecycle pins and per-asset expiry; controlled provider ingress. |
| TTS/voice catalogue/cache [E10, E22] | Synthesized narration and resume | S7 scene narration/subtitles | Call existing gateway/adapters | Optional alignment, generation asset outputs; immutable owned copies rather than cache-only refs. |
| Worker FFmpeg/mix/probe/validation [E16] | Audio mixing, cuts, subtitle/aspect render | S8–S10 assembly/render/technical QC | Add timeline API in same service | Multi-clip inputs, canonical profile, transitions/thumbnails, attempt fencing/result manifest. |
| QA policy/override service [E24] | Blocking and audit | Scene/render QC approvals | Extend public interfaces | Generalized issue subjects and technical non-overridable rules. |
| SPA auth/query/media components [E17] | Authenticated jobs/review/polling/export | Generation job and scene UI | Same app shell/query transport | New typed hooks/routes/scene grid/cost panels; responsive views. |
| Notifications/platform health [E03, E04] | User completion/failure and admin views | Generation alerts/operational visibility | Existing services | New ref types, metrics/read models and reconciliation warnings. |
| CI/Compose/nginx [E18, E20, E23] | Build/deploy/testing/network boundaries | Incremental rollout | Existing pipeline and VPS patterns | Feature flag, worker routing/resource limits, backup/monitoring runbooks. |

## 5. Architecture Gaps

| Requirement | Classification | Evidence and implication | Priority |
|---|---|---|---|
| Authentication, service RBAC, object storage, LLM/TTS, separate FFmpeg service | Already supported | [E05, E11–E18]; validate new subject/tenant paths | Reuse |
| Multiple concurrent jobs | Supported with modification | Current consumer=3/prefetch=1; long synchronous calls compete [E05, E08] | P1 |
| Persistent job state/checkpoints/cancel/recovery | Supported with modification | Current linear rows/locks/watchdog are useful; no general DAG [E07, E09, E19] | P0 |
| Source-free job creation | Missing and requires implementation | Non-null root asset, two recipes and source validation [E04, E12] | P0 |
| Parallel scene processing/regeneration/versions | Missing and requires implementation | Unique one-stage-per-job and order 1–8 [E04, E19] | P0 |
| Image/video provider calls | Missing and requires implementation | No registered methods/routes; unsupported capability maps [E11] | P0 |
| External operation persistence and delayed completion | Missing and requires implementation | Internal REST currently returns completed AI results [E08, E10] | P0 |
| Atomic DB/queue dispatch | Missing and requires implementation | After-commit hook lacks outbox and explicit confirms [E06] | P0 |
| Cluster-safe execution leases | Missing and requires implementation | `runningAttempts` and worker cancellation are process-local [E08, E16] | P0 before scale |
| Durable retry/poll timers | Supported with modification | Deferred timer is in-memory, retryAt in diagnostics [E09] | P0 |
| Budget reservation/unique settlement/vendor dollars | Missing and requires implementation | Check then debit; no holds, no unique attempt ledger [E04, E14] | P0 |
| Provider rate/concurrency quotas | Supported with modification | Health/cooldown/rate-limit primitives exist; not generation inflight quotas [E24] | P0 |
| Timeline of independently generated clips | Supported with modification | FFmpeg building blocks; single-source contract [E16] | P1 |
| Visual continuity/QC and targeted repair | Supported with modification | VLM/render QA exists, QA subject is subtitle-only [E04, E22, E24] | P1/P2 |
| Job progress | Supported with modification | Polling exists; need scene/revision aggregates [E17] | P1 |
| Retention of paid assets and version reachability | Supported with modification | Age sweep defaults P3D and cache eviction [E05, E23] | P0 |
| Multi-instance upload/maintenance | Supported with modification | Local disk staging and single-instance jobs [E05, E18] | Before API replicas |
| Traces/metrics/alerts/backups/SLOs | Requires further investigation + proposed additions | Actuator health/info/log rotation and platform probes exist, no full stack established [E05, E18, E20] | P1 |
| Provider accounts/regions/billing/webhook semantics | Requires further investigation | No runtime account validation performed | Provider selection gate |
| Approved product scope | Missing product decision | Creative generation currently excluded [E01] | Approval gate |

**INFERRED critical risk:** ordinary retries that are acceptable for inexpensive text processing can submit a second paid video operation after a timeout, platform failover or restart. The generation path must distinguish “safe to retry request” from “accepted operation with unknown outcome.” Existing recovery limits are not sufficient evidence of external exactly-once semantics.

## 6. Proposed TO-BE Architecture

### 6.1 Service granularity and boundaries

**PROPOSED:** one new business module, not one service per stage. Name the aggregate `video_generation_jobs` to distinguish source-free generation from existing `media_jobs`. This extra aggregate is justified by the current mandatory source asset, source-consent logic, recipe CHECKs and fixed eight-stage uniqueness. Stretching those tables would affect every localization/summarization switch, DTO, QA/export query and dashboard. Reuse underlying services and infrastructure while preserving existing contracts. [E04, E12, E19]

New Spring locations:

```text
backend-main/src/main/java/com/app/modules/video_generation/
  controller/ dto/ entity/ repository/
  service/                 # public job/scene/access/asset orchestration contracts
  workflow/                # bounded DAG, dependency readiness, leases, due scans, outbox
  provider/                # persistent operation coordination, not vendor HTTP adapters
  callback/                # generation worker and optional provider event ingestion
```

Extend module A through its public interfaces for provider resolution/credit/access/presets/notifications. Module B owns the generation workflow, assets, media and QA integration. No generation service directly injects module A entities/repositories. `backend-ai/app/services/generation/`, new schemas/API routes and protocol methods hold vendor-independent creative execution and vendor adapters. `backend-media-worker/app/api/timeline.py` and `services/timeline_render.py` are proposed additions in the **existing** worker. These paths are guidance, not newly created files.

### 6.2 Proposed architecture diagram

```mermaid
flowchart TB
    UI[Existing React SPA plus generation scenes UI] -->|JSON polling| CORE[Spring Core: existing modules plus video_generation]
    HOOK[Optional verified provider webhooks] -->|Public narrow verified endpoint| CORE
    CORE --> PG[(PostgreSQL: jobs, scenes, tasks, due times, operations, outbox, costs)]
    PG -->|Spring outbox relay and due scans| CORE
    CORE -->|Confirmed task notifications| MQ[Existing RabbitMQ: generation queues]
    MQ -->|Spring-only bounded consumers| CORE
    CORE -->|Resolved context: submit, status, cancel, ingest| AI[Existing FastAPI: LLM, image, video, speech and vision adapters]
    AI --> PROVIDERS[External image, video, LLM and speech APIs]
    CORE -->|Timeline render and technical QC HTTP| MW[Existing Media Worker: isolated FFmpeg executions]
    MW -->|Attempt-scoped HMAC results and heartbeats| CORE
    AI --> OBJ[Existing S3-compatible storage: immutable owned assets]
    MW --> OBJ
    CORE --> OBJ
    CORE --> REDIS[(Existing Redis: cache and admission-rate coordination)]
    UI -->|Authorized signed GET| OBJ
```

There are no long-lived sleeping video workers. The task remains WAITING_PROVIDER in PostgreSQL; a due timer triggers one brief status check and reschedules if necessary. Task graph and job progress are business state, not Redis/broker state. The old media pipeline continues to run under its existing owner; shared reliability improvements may be introduced later as separately validated changes.

### 6.3 AS-IS versus TO-BE

| Dimension | VERIFIED AS-IS | PROPOSED TO-BE |
|---|---|---|
| Product input | Uploaded source video, consent | Creative brief plus optional authorized refs; new terms/rights rules |
| Orchestration | Linear eight-stage source-media dispatcher | Separate bounded task DAG sharing PostgreSQL/RabbitMQ patterns |
| Parallelism | Across jobs; selected in-call VLM sampling | Across scenes and scene audio/visual branches, bounded by quotas |
| AI output | Transcript, script/cuts, translation, speech, observations | Adds images/keyframes and external generated video operations |
| Async provider lifecycle | Synchronous AI REST result; HTTP worker callbacks | Submit → persist operation → due polls/verified events → owned ingestion |
| Recovery | Watchdog/reconciler and process timers | Durable due times, outbox, leases/fencing, uncertain-submission handling |
| Assets | Source assets plus many output refs/cache objects | All generation outputs registered and immutable, pinned by selected revisions |
| Cost | Affordability then debit; usage logs | Reservations, attempt-scoped settlement, vendor-unit/currency reporting |
| Rendering | Source cuts and narration | Versioned multi-clip timeline, reproducible render recipes |
| UI | Source job steps/review and polling | Scene grid, revision approvals, targeted regeneration, costs; same auth/polling |
| Deployment | Single VPS/four application containers | Same MVP topology; role-specific replicas and remote render nodes when justified |

## 7. Detailed AI Video Workflow

All definitions in this section are **PROPOSED**. Stages are logical responsibilities, not mandatory microservices or one-to-one agent processes. S7 may run earlier than its numeric position to constrain narration length. Generation model durations/ratios/reference limits are validated against the chosen provider's actual model capabilities.

### 7.1 Common schemas and stage policy

Use typed JSON contracts with `schemaVersion`; IDs are UUIDs, durations integer milliseconds, costs decimal strings, language BCP-47, and all asset references server-authorized IDs. `AssetRef = {assetId, sha256, mediaType, durationMs?, width?, height?}`. Persistent inputs use asset IDs/object keys, not expiring signed URLs. Worker envelopes carry `jobId, taskId, sceneId?, sceneRevision?, attemptId, fenceToken, inputHash, schemaVersion, deadlineAt, traceId`. Credentials exist only in an ephemeral internal provider context supplied by Spring.

Identity convention: `task_key` identifies a logical DAG node; the task table's UUID identifies one immutable attempt. In transport examples, `taskId` and `attemptId` refer to that same attempt-row UUID, not two execution records. An implementation can expose just `taskId` plus `attemptNo` if preferred. `actionSequence` identifies each submit/poll/ingest coordination action within that attempt and is separate from the paid attempt number.

`StageResult = {status, output, assetRefs[], usage[], providerRequestId?, warnings[], error?}`. Errors have a safe code, retryable flag, reason and retry-after; no provider raw secrets/URLs. The retry controller owns attempts and budgets. Transport retries only repeat safe reads or submissions with verified idempotency.

Planning estimates: small JSON/LLM orchestration typically adds <100 MiB working memory per active request, with a 512 MiB–1 GiB AI-service base allowance; media transfer/decoding can add 128–512 MiB per active operation; FFmpeg has a separate 1–2.5 GiB starting allowance. These are **unmeasured planning envelopes**, not reservations per stage or guarantees. Exact estimates are in §15. Use deadlines per task type and model rather than inheriting current source-pipeline budgets.

### S0 — Request Validation and Job Initialization

| Item | Proposed contract/behavior |
|---|---|
| Responsibility | Validate brief, tenant/project, ownership, language, duration/aspect, provider capability, reference rights, budget and idempotency; initialize durable job. |
| Input | `CreateVideoJob {projectId, brief:{goal,audience,topic,tone,language,constraints[]}, requestedDurationMs, aspectRatio, referenceAssetIds[], workflowMode, voiceSelection?, providerPolicy, maxCredit, termsVersion}`. |
| Output | `JobInitialized {jobId,status:PENDING,planRevision:1,costEstimate,policySnapshot,createdAt}`. |
| Reuse | WorkspaceAccessService, common validation/API envelope, ProviderResolverService, CreditService, preset resolution and storage access [E05, E12–E14, E24]. |
| New modules/location | GenerationJobService/controller/DTOs in `video_generation`; reservation API inside `credit`. |
| Provider/dependencies | No paid generation call; optional capability metadata checks from configured provider catalog. First stage. |
| Sync/parallel | Synchronous bounded validation/transaction; asynchronous planning queued afterward. Concurrent requests allowed under idempotency/account locks. |
| Persistence | Job/request hash, policy/price snapshots, initial task+outbox and budget hold in one transaction. |
| Failure/retry | Validation rejects before charge; same idempotency key/body returns same job; conflicting body returns 409. Broker unavailable leaves outbox pending. |
| Resources | CPU-light, target <1s excluding DB contention; small JSON. Request-size/brief-length limits required. |

### S1 — Creative Planning

| Item | Proposed contract/behavior |
|---|---|
| Responsibility | Convert brief to a feasible creative direction and production constraints. |
| Input | `PlanningInput {brief,requestedDurationMs,aspectRatio,providerCapabilitySnapshot,brandReferenceAssetIds[],budgetEnvelope}`. |
| Output | `CreativePlan {schemaVersion,title,premise,visualStyle,language,sceneCount,targetDurationMs,characterSpecs[],contentWarnings[],productionConstraints[]}`. |
| Reuse | LLM gateway/registry, prompt builders' tagging/structured parser, narrative planning patterns [E11, E21]. |
| New modules/location | `backend-ai/app/services/generation/planning.py`, generation prompts/schema; Spring task handler. |
| Provider/dependencies | Existing selected TEXT provider; requires S0. |
| Sync/parallel | Asynchronous task, bounded LLM call; independent jobs parallel. One plan per job/revision. |
| Persistence | Immutable plan JSON asset + task output metadata; prompt/model/input fingerprint. |
| Failure/retry | Max 2 transient retries; one bounded schema-repair call within budget; policy refusal/nonrepairable input → review/failure. |
| Resources | Remote inference; <100 MiB incremental target, 30–120s initial deadline estimate. |

### S2 — Script Generation

| Item | Proposed contract/behavior |
|---|---|
| Responsibility | Write narration/dialogue in chosen language with a duration budget and ordered beats. |
| Input | `ScriptInput {creativePlanAssetId,brief,language,narrationPacing,pronunciationGlossary,prohibitedClaims[]}`. |
| Output | `Script {schemaVersion,title,beats:[{beatId,text,speakerId?,targetDurationMs,visualIntent}],estimatedDurationMs,warnings[]}`. |
| Reuse | LLM adapters, script/narrative writer/pacing helpers, glossary context, existing language support [E10, E21]. |
| New modules/location | `generation/script.py` and prompt/schema; generation task type SCRIPT. |
| Provider/dependencies | Existing TEXT provider; S1. |
| Sync/parallel | Async bounded call; parallel across jobs. MVP whole-script generation avoids inconsistent isolated writing. |
| Persistence | Immutable script artifact/version and task fingerprint; no summary_proposals row tied to a source stage. |
| Failure/retry | Validate language, beat IDs/text, content/duration; bounded repair then WAITING_REVIEW. Do not silently shorten essential claims. |
| Resources | Remote inference, small JSON; 30–120s deadline estimate. |

### S3 — Storyboard and Scene Planning

| Item | Proposed contract/behavior |
|---|---|
| Responsibility | Compile script into renderable scene specifications, shot constraints and initial task graph. |
| Input | `StoryboardInput {scriptAssetId,creativePlanAssetId,modelCapabilities,outputProfile}`. |
| Output | `Storyboard {schemaVersion,scenes:[{sceneId,sequence,scriptBeatIds[],description,camera,motion,targetDurationMs,characterIds[],referenceNeeds[],transitionOut}],totalDurationMs}`. |
| Reuse | Structured LLM calls, deterministic budget validation, narrative viewer concepts [E21, E17]. |
| New modules/location | `generation/storyboard.py`; Spring scene/task DAG compiler under `video_generation/workflow`. |
| Provider/dependencies | TEXT provider; S2 and S1. |
| Sync/parallel | Async planning, then short transactional scene creation. Fan-out becomes possible after graph compilation. |
| Persistence | Storyboard JSON asset plus stable scene rows/current revisions and explicit dependency edges. |
| Failure/retry | Reject unsupported durations/scene counts/ratios before S5/S6; retry malformed output once, otherwise user review. |
| Resources | Small JSON/DB work; 30–120s remote-call estimate. |

### S4 — Character and Style Consistency

| Item | Proposed contract/behavior |
|---|---|
| Responsibility | Freeze a character/style bible and approved reference assets reused by every scene. No cloning or lip-sync. |
| Input | `ConsistencyInput {creativePlan,storyboard,authorizedReferenceAssets[],characterSpecs[],stylePolicy}`. |
| Output | `ReferencePack {schemaVersion,characterSheets:[{characterId,description,assetIds[],revision}],style:{palette,lighting,wardrobe,negativeConstraints},styleAssetIds[],consistencyRules[]}`. |
| Reuse | LLM/VLM, storage/asset access, QA severity/approval patterns [E11–E13, E22, E24]. |
| New modules/location | `generation/consistency.py`; reference generation uses the same new image adapter as S5, not another service. |
| Provider/dependencies | TEXT + optional VISION and IMAGE; S1–S3. MVP may use a style pack with no recurring human character. |
| Sync/parallel | Async; separate character sheets can parallelize; dependent scenes wait for approved pack. |
| Persistence | Versioned reference-pack JSON/image assets; approval pins revision/hash. |
| Failure/retry | Review image/reference consistency before expensive videos; bounded regenerate one reference. Changed reference pack invalidates dependent scene visuals and approvals. |
| Resources | Remote inference; images/decoding 128–512 MiB incremental estimate. No local GPU. |

### S5 — Image/Keyframe Generation

| Item | Proposed contract/behavior |
|---|---|
| Responsibility | Create per-scene keyframes and visual prompts using the approved reference pack. |
| Input | `ImageTask {sceneId,sceneRevision,sceneSpec,referencePackAssetId,prompt,negativePrompt?,aspectRatio,quality,seed?,referenceAssetIds[]}`. |
| Output | `KeyframeSet {sceneId,sceneRevision,images:[AssetRef],effectivePrompt,model,seed?,usage,reviewFindings[]}`. |
| Reuse | Registry/provider resolution/validation, storage, VLM review, cache fingerprint patterns [E11, E13, E22, E24]. |
| New modules/location | New IMAGE methods/typed results and vendor image adapters; `generation/images.py`, generation schemas/API. |
| Provider/dependencies | One validated OpenAI image or Google image candidate; S3 + S4. Direct text-video mode could bypass S5 only by explicit job policy. |
| Sync/parallel | Job-level async. Provider HTTP may return bytes synchronously; async-provider mode uses submit/status protocol. Scenes parallel within budgets/quotas. |
| Persistence | Task attempt + immutable owned image assets and provenance; any operation ID persisted by Spring. |
| Failure/retry | Distinguish safe transient retry from ambiguous billable submission; refuse unsafe duplicates. Targeted regeneration creates a new revision/attempt, never overwrites selected asset. |
| Resources | Remote generation, streamed/limited ingestion; 128–512 MiB image-buffer estimate. 2–5-minute deadline initial estimate. |

### S6 — AI Video Generation

| Item | Proposed contract/behavior |
|---|---|
| Responsibility | Submit short scene clips, track delayed completion, download/validate provider output. |
| Input | `VideoTask {sceneId,sceneRevision,keyframeAssetIds[],referencePackAssetId,prompt,motion,camera,durationMs,aspectRatio,resolution,seed?,audioPolicy}`. |
| Output | `VideoClipSet {clips:[AssetRef],providerOperationId,effectiveDurationMs,nativeAudioPresent,usage,billingStatus,provenance}`. |
| Reuse | Core/provider/key/storage/access infrastructure and worker probe [E11–E16, E24]. |
| New modules/location | VIDEO submit/status/cancel/ingest adapter; Spring ProviderOperationService/due scheduler; `generation/video.py`. |
| Provider/dependencies | Runway or Google Veo candidate; S5/S4 and final scene spec. S7 duration facts may be used before submission when narration fit is critical. |
| Sync/parallel | Async remote task; brief submit/status requests only. Fan-out across scenes with provider-account and workspace limits. |
| Persistence | PREPARED intent before submission; pinned provider/model/account, external operation ID, due time/deadline/response checksum; owned clips after ingestion. |
| Failure/retry | Poll transient errors without new generation; accepted-but-unrecorded → RECONCILING/UNKNOWN_SUBMISSION. Terminal failures/regenerations consume new budgeted attempts; cancellation does not imply vendor refund. |
| Resources | Minimal waiting resources; network/disk streaming and validation dominate local work. Minutes of remote latency; initial operation deadline 20–30 min must be model-calibrated. |

### S7 — Voice, Audio and Subtitle Generation

| Item | Proposed contract/behavior |
|---|---|
| Responsibility | Produce scene narration, optional licensed music/SFX tracks and timed captions. |
| Input | `AudioTask {sceneId,sceneRevision,scriptText,language,voiceBinding,pronunciationHints,targetDurationMs,musicAssetId?,sfxAssetIds[],nativeAudioPolicy}`. |
| Output | `AudioBundle {narration:AssetRef,measuredDurationMs,alignment:[{text,startMs,endMs,quality}],subtitleAssetIds[],musicAssetId?,mixSettings,warnings[]}`. |
| Reuse | Existing TTS gateway/adapters/voice language guards, duration probing, STT fallback, subtitle builders and MixPlan [E10, E16, E22, E24]. |
| New modules/location | Generation scene audio coordinator; optional alignment adapter outputs; generation subtitle compiler using reusable pure helpers. |
| Provider/dependencies | Existing Azure/ElevenLabs/Google/OpenAI-compatible speech; S2/S3 and frozen voice. Can start alongside S4/S5/S6 after scene script is frozen. |
| Sync/parallel | Async bounded speech calls; scenes parallel. Shared music selection independent. No thread sleeps waiting for provider-side jobs. |
| Persistence | Immutable narration/caption assets, exact voice/model/text hash, measured timing; cache copied/pinned into job-owned assets. |
| Failure/retry | Reuse successful narration only for matching input hash; retry missing pieces with accounting. If narration does not fit, bounded explicit pacing/trim/rewrite decision; no silent truncation. |
| Resources | Remote TTS; 128–512 MiB media handling estimate; mixing may enter worker heavy pool. MVP licensed supplied tracks rather than music generation. |

### S8 — Timeline Assembly

| Item | Proposed contract/behavior |
|---|---|
| Responsibility | Deterministically assemble approved scene revisions and audio into an immutable render manifest. |
| Input | `AssemblyInput {approvedSceneBindings[],measuredClipFacts[],audioBundles[],outputProfile,transitionPolicy,subtitleStyleSnapshot}`. |
| Output | `TimelineManifest {schemaVersion,revision,tracks,outputs,assetBindings,rendererSpec,manifestHash}`; example in §13. |
| Reuse | Existing render/audio plan patterns, subtitle presentation/presets, duration fitting concepts [E16, E21]. |
| New modules/location | Pure manifest/compiler service in `video_generation`; no LLM for frame-accurate assembly. |
| Provider/dependencies | No external generation API; fan-in of current S6/S7 outputs, reference/scene approvals and budget policy. |
| Sync/parallel | Short background deterministic task. Separate output variants can compile in parallel. |
| Persistence | Manifest as immutable JSON asset plus task output; selected source hashes and render profile pinned. |
| Failure/retry | Missing/stale assets or impossible audio timing → review/repair, not paid regeneration. Deterministic retries safe. |
| Resources | CPU-light; no binary load into Spring memory. Typically <100 MiB incremental target. |

### S9 — FFmpeg Rendering

| Item | Proposed contract/behavior |
|---|---|
| Responsibility | Normalize clips; assemble timeline, voice/music/SFX/subtitles/transitions/thumbnail; export MP4. |
| Input | `TimelineRenderRequest {taskEnvelope,manifestAssetId,manifestHash,outputProfile,expectedAssetHashes[],resultKey}`. |
| Output | `RenderResult {video:AssetRef,thumbnail:AssetRef,subtitleAssets[],technicalReport,manifestHash,rendererVersion,renderDurationMs}`. |
| Reuse | Existing media worker, S3 transfers, FFmpeg/mix/probe/validation, HMAC and graceful cancellation [E15, E16]. |
| New modules/location | Timeline API and renderer in existing worker; generation-specific callback contract in Spring. |
| Provider/dependencies | None; S8. |
| Sync/parallel | HTTP accepts only admitted work; async FFmpeg subprocess. MVP one heavy operation globally per host; distinct variants parallel only on separate capacity. |
| Persistence | Spring lease/worker binding, manifest/hash, deterministic task-attempt output key and result manifest; worker temp disk is disposable. |
| Failure/retry | Retry transient worker/disk/network failures under budget; malformed manifest deterministic failure; late results fenced. Recover uploaded result manifest before re-rendering. |
| Resources | Initial 2–3 vCPU / 1–2.5 GiB / 5–15 GiB scratch for short 720p/1080p samples; benchmark actual codecs/filtergraphs. |

### S10 — Quality Control and Targeted Repair

| Item | Proposed contract/behavior |
|---|---|
| Responsibility | Check technical validity, narration/captions, visual continuity, policy and approved brief; propose bounded repair. |
| Input | `QcInput {renderAssetId,manifestAssetId,sceneBindings[],referencePackAssetId,scriptAssetId,rulesVersion,remainingRepairBudget}`. |
| Output | `QcReport {findings:[{subjectType,subjectId,sceneRevision?,severity,code,blockingActions[],evidenceAssetIds[],suggestedRepair}],passed,repairPlan?}`. |
| Reuse | Render validators, VLM sampling/cost governance, STT verification, QA gate/override audit [E10, E16, E22, E24]. |
| New modules/location | Generation QC coordinator, generalized QA subjects; worker technical checks and AI sampled review. |
| Provider/dependencies | Optional VISION/TEXT/STT; S9, or scene checks earlier at S5/S6. |
| Sync/parallel | Async; scene technical/sample reviews parallel. Technical QC can run as part of render before upload; semantic QC independent afterward. |
| Persistence | Versioned QC artifact + normalized QA rows tied to exact scene/render revisions; counters and repair decision persisted. |
| Failure/retry | Max explicit repair rounds/budget. Replace only affected task branch and reassemble/render. Critical technical/security findings cannot be overridden. Reviewer outage → WAITING_REVIEW, not fabricated pass. |
| Resources | ffprobe/light sampled decode plus remote VLM; heavy decode uses worker capacity; 128–512 MiB typical incremental target. |

### S11 — Storage, Delivery and Publishing

| Item | Proposed contract/behavior |
|---|---|
| Responsibility | Select validated deliverable version, finalize accounting, expose authorized signed downloads and notifications. |
| Input | `DeliveryInput {renderAssetId,qcReportAssetId,jobRevision,publishApproval?,settlementState}`. |
| Output | `DeliveryPackage {version,videoAssetId,thumbnailAssetId,subtitleAssetIds[],expiresAt,costSummary,availability}`; URLs generated only when requested. |
| Reuse | MediaStorageService signer, export/package UI patterns, notifications, QA service gates, tenant access [E13, E17, E19, E24]. |
| New modules/location | GenerationDeliveryService/controller; generation asset registration/service interface. |
| Provider/dependencies | No mandatory external publishing API; S10 success/current approvals. Social publishing is a separate unapproved optional extension. |
| Sync/parallel | Async finalization transaction, sync authorized URL issuance. Multiple outputs independently delivered. |
| Persistence | Selected final asset/version, completion, QC/approval references; release only reconciled unused holds, retaining uncertain amounts. |
| Failure/retry | Transactional/idempotent delivery; notification failure must not regenerate media. Expired URL refreshes; expired asset reports unavailable without silent paid regeneration. |
| Resources | DB/signing/light HTTP. Final video binary bypasses Java on download. |

### 7.2 End-to-end DAG and repair semantics

```mermaid
flowchart TD
    S0[S0 validate and initialize] --> S1[S1 creative plan]
    S1 --> S2[S2 script]
    S2 --> S3[S3 storyboard and scenes]
    S3 --> S4[S4 reference and style pack]
    S3 --> A1[S7 audio scene 1]
    S3 --> A2[S7 audio scene 2]
    S4 --> I1[S5 image scene 1]
    S4 --> I2[S5 image scene 2]
    I1 --> V1[S6 video scene 1]
    I2 --> V2[S6 video scene 2]
    A1 --> S8[S8 current approved revisions fan-in]
    A2 --> S8
    V1 --> S8
    V2 --> S8
    S8 --> S9[S9 render]
    S9 --> S10[S10 QC]
    S10 -->|Pass and approval| S11[S11 delivery]
    S10 -->|Bounded repair request| R[Create affected branch at new revision]
    R --> I2
```

The logical repair loop creates **new task/revision nodes**. Each stored execution DAG remains acyclic. If S7 measurement is required to choose video length, add the scene's AUDIO → VIDEO dependency; otherwise audio/visual branches run independently. Default MVP supports narration within provider-supported clip durations rather than making arbitrary generated-video extensions.

Scene regeneration invalidates its prior approval, downstream manifest/render/QC selection and any dependent consistency findings. It does not invalidate other scenes or unchanged narration automatically. A new immutable timeline selects old unaffected asset versions and the new affected version. Old render deliverables remain identifiable as previous versions, never mislabeled as current.

## 8. Orchestration and Queue Recommendation

### 8.1 Decision matrix

**PROPOSED assessment**, relative to this repository and constrained MVP. Reliability entries describe what would be built, not guarantees already present.

| Option | Complexity | Operational overhead | Reliability | Implementation effort | Resource use | Horizontal scale | Compatibility | Migration risk |
|---|---|---|---|---|---|---|---|---|
| Extend current linear dispatcher only | Low initially | Existing | Insufficient scene DAG/operation semantics | Low then rising ad hoc | Low | Limited/process-local | High transport reuse, poor graph fit | Medium regression risk across recipes |
| **PostgreSQL DAG + existing RabbitMQ + outbox** | Moderate, bounded graph | Existing services; own scheduler | Durable state/timers/leases; external ambiguity explicit | Moderate; own transition/recovery tests | Low incremental service overhead | Good with locks/leases/sharded claims | Highest; matches DB/consumer ownership | Low–medium; additive module |
| PostgreSQL-only task queue | Moderate | Less broker use but two dispatch patterns | Strong with leases/due scans | Moderate | Extra DB polling/load | Good at bounded volume | Good state fit, duplicates dispatch approach | Medium if replacing existing broker |
| RabbitMQ as workflow source of truth | Moderate→high | Broker policies/timers complexity | Cannot alone represent authoritative DAG/approvals/cost | High once DB consistency added | Existing broker plus complexity | Strong transport only | Conflicts with DB source of truth | High |
| Redis queue/Celery/RQ | Moderate | New queue execution runtime | Still needs durable business state/operation reconciliation | Moderate–high cross-language bridge | Additional processes/Redis load | Good worker scale | Poor: Python queue owner violates current boundary | High |
| Temporal Cloud | High integration shift | Managed workflow service plus cost/vendor dependency | Strong durable history/timers; provider side effects still need idempotency | Moderate–high with learning/migration | Low local server overhead, billable service | Strong | New orchestration model beside existing broker | Medium–high |
| Self-hosted Temporal | High | Additional production service, persistence/visibility/upgrades | Strong durable workflow semantics | High operations + SDK migration | Additional unmeasured service footprint | Strong | Possible, but more than current MVP needs | High |
| Kafka | High | Cluster/topic/consumer operations | Good event log; not by itself a workflow timer/approval engine | High | Poor match for small VPS | Strong at large event volume | No active dependency/use case | High |

Temporal's durable execution and self-hosting obligations are documented by [Temporal overview](https://docs.temporal.io/temporal) and [self-hosting guide](https://docs.temporal.io/self-hosted-guide). The repository has no Temporal client/server dependency. This plan's operational comparisons are architectural inferences, not benchmark measurements.

### 8.2 One primary solution and responsibility ownership

**PROPOSED:** choose PostgreSQL DAG + existing RabbitMQ. The workflow is bounded (12 logical stages, limited scenes, a small set of task types). Reusing current SQL locks, recovery knowledge, provider resolution and queue ownership reduces deployment cost and migration risk. Accept that the team owns a real scheduler; an outbox alone does not supply graph semantics or recovery.

| Concern | Sole authority |
|---|---|
| Workflow/task state, dependencies, selected revisions, approvals | PostgreSQL rows written through Spring generation services |
| Runnable-task selection, retries, repair decisions, job aggregation | Spring generation workflow scheduler |
| Dispatch transport and delivery redelivery | RabbitMQ; consumers are Spring-owned |
| Atomic intent-to-dispatch | PostgreSQL outbox, Spring relay with broker confirms/returns |
| Durable timers | PostgreSQL `next_action_at`/deadlines/lease expiry; due scanner claims with locks |
| Provider operation truth | Persisted pinned operation + observed vendor status; vendor authoritative for its task/billing |
| Job status/progress | PostgreSQL projection computed from current revision task bindings |
| Client updates | Existing authenticated polling; SSE optional later, same projection |
| Credit balances/reservations/settlements | Credit module transactions in PostgreSQL |
| Cache and rate coordination | Redis optimization/admission checks; never workflow/cost authority |
| FFmpeg work | Existing media worker under Spring-issued lease/correlation |

No Rabbit delayed-plugin timers, Redis delayed jobs, or Temporal workflow state in parallel. Rabbit redelivery can replay a notification; it cannot create a new paid attempt. Business retry counts exclude status polling and message-redelivery counts.

### 8.3 Task execution algorithm

1. Validate command/tenant, lock job, recheck desired/current revisions and budget, and create/update required tasks/dependencies. Write outbox event in the same transaction. Avoid network calls while locks are held.
2. Outbox relay claims a short batch with `FOR UPDATE SKIP LOCKED`, publishes persistent messages with confirms and mandatory return handling, and marks confirmed delivery. Crash between publish and mark yields duplicate notifications; consumers are idempotent. Unroutable/failed messages stay pending and alert on age.
3. Consumer locks job → scene if relevant → task in fixed order; validates expected revision, dependency satisfaction, due time and task state. Acquires durable task lease/fence; duplicate active/terminal notifications return without another submission. Provider admission is budgeted and limited before side effects.
4. Persist PREPARED provider intent/request hash and reservation before invoking a short stateless gateway call outside transaction. Submit once; persist accepted ID/account/model and WAITING_PROVIDER in a new transaction. If response is ambiguous, transition RECONCILING, not a new attempt.
5. Scheduler scans due operations (e.g. every 5–10s), reserves a brief poll action lease and writes a dispatch event. A status handler performs one provider read, persists status and next due time, and returns. Initial polling every 10–20s with jitter, relaxing to 30–60s when provider guidance permits. These intervals are proposed tuning values, not vendor guarantees.
6. Provider completion triggers owned asset ingestion and technical probe, then an atomic result/usage/settlement/task transition. Re-evaluate fan-in and publish newly runnable actions using the outbox.
7. Crash recovery scans expired action leases, due times and incomplete outboxes. Reconcile known external operations before any new generation. Completed assets can be adopted from deterministic result manifests if producer/revision/hash matches.

### 8.4 Pause, cancellation, deadlines and fairness

Pause means stop dispatching **new paid work** after current admitted actions settle; keep observing accepted provider operations and securing their outputs. Resume checks assets, approvals, remaining budget and provider credentials again. WAITING_REVIEW and PAUSED are durable states, not sleeping consumers.

Cancel sets a durable request immediately, prevents new submissions, marks undispatched tasks CANCELLED, sends supported provider/worker cancellation, and continues reconciliation of accepted costs/results. A provider timeout is an observation deadline, not proof the generation never existed. Report unresolved cancellation/billing explicitly. Graceful media cancel waits for a subprocess-safe boundary and cleanup; leases/fences prevent old results from publishing.

Use fair admission by workspace/job and limits for total queued jobs, scenes/job, remote inflight operations/account, HTTP status concurrency, provider request rate, and heavy worker slots. Example starting limits: 3 concurrent scene submissions globally, 2/job, 1 heavy render/mix/decode per VPS. Quota metadata and load tests determine real values. Reserve accepted remote slots in PostgreSQL; Redis can implement request-rate tokens with TTL but cannot free an accepted-operation slot incorrectly after restart. Gate new paid work closed when admission/accounting cannot be verified.

Store task hard deadline, per-call timeout, lease expiry, next action time, retry/repair budget separately. Lease expiry reclaims coordination work; it does not authorize duplicate non-idempotent generation. DLQs contain malformed/unrecognized notifications for operator inspection; business terminal failures belong in task rows and do not rely on poison-message broker retries.

## 9. Worker Design

### 9.1 Logical workers, routing and deployment

All entries are **PROPOSED execution roles**, not six new containers. Messages contain IDs/fingerprints only. Spring resolves context just before internal REST calls. Inputs/results use the common envelope in §7.1; successful outputs are immutable assets and typed metadata, not provider-owned URLs exposed to clients.

| Logical worker | Responsibility and input → output | Queue/action routing | Resources and concurrency | Retry/failure policy | Deployment and reuse |
|---|---|---|---|---|---|
| Planning | Brief/plan/script → typed creative plan/script/storyboard/reference descriptions | `generation.plan`; actions PLAN, SCRIPT, STORYBOARD, REFERENCE_PLAN | Remote inference, small memory; bounded HTTP request concurrency, separate quota from speech/video | ≤2 transient retries and 1 schema repair; track every charged invocation; policy refusal → review | Spring consumer plus `backend-ai` generation functions; reuse LLM/JSON/prompt infrastructure [E10, E11, E21] |
| Image | Scene/style/reference input → owned keyframes/reference sheets | `generation.image`; IMAGE_SUBMIT, IMAGE_STATUS, IMAGE_INGEST | Remote inference; 1–3 simultaneous requests initially, bounded image dimensions/bytes | Safe transient retry only; ambiguous paid response reconciles; explicit regeneration new attempt | Existing AI container with image adapter; stream downloads or offload ingestion to existing worker [E13, E22] |
| Video | Keyframes/prompt/model parameters → operation ID, then owned clips | `generation.video`; VIDEO_SUBMIT, VIDEO_STATUS, VIDEO_CANCEL, VIDEO_INGEST | No local model/GPU; account inflight cap; status-check HTTP concurrency separate from submissions | Known operation never resubmitted on poll failure; unknown submission blocks automatic duplicate; terminal repair has explicit budget | Existing AI container stateless submit/read/cancel; Spring durable coordinator [E08, E24] |
| Audio | Scene narration/voice/authorized tracks → narration/timings/captions | `generation.audio`; TTS, ALIGN, AUDIO_INGEST | Existing speech calls; bounded segments/request; reuse clips; mixing uses heavy slot | Partial piece failures independent; exact text/model/voice hash needed for reuse; bounded timing repair | Existing AI speech adapters + media worker MixPlan [E10, E16, E22] |
| Render | Manifest/hash/assets/profile → MP4/sidecars/thumbnail/technical report | `generation.render`; RENDER_SUBMIT, RENDER_STATUS, RENDER_CANCEL | One heavy operation per small host; 2–3 CPU, 1–2.5 GiB, scratch quota as initial estimate | Deterministic invalid manifest fails; transient crash ≤1–2 re-renders; recover result manifest before retry | Existing worker service, new timeline entry point; route by worker identity [E16] |
| QC | Scene/render/script/reference inputs → findings and repair suggestions | `generation.qc`; TECHNICAL_QC, VISUAL_QC, AUDIO_QC | ffprobe/sample decode in worker; VLM remote; ≤3 sampled image calls initially | Transient reads retry; semantic refusal/unavailability → review; bounded repair rounds/cost | Existing render validators/VLM/QA plus generation coordination [E16, E22, E24] |

S8 assembly and S11 delivery execute as inexpensive Spring task handlers; they do not need dedicated worker deployments. Queues use the same broker but listeners are separated by workload/admission so rendering/long text cannot consume all status-check capacity. `generation.video` actions are short; do not acknowledge a submit message before its durable submission outcome or reconciliation state has been written. For HTTP BackgroundTasks, persist accepted dispatch and release the queue handler promptly; completion is still Spring-owned.

### 9.2 Worker lifecycle, idempotency and tracing

Each task action uses `attemptId` plus `fenceToken`; handler results include these and `inputHash`. Spring accepts a result only for the active attempt/revision/lease. Worker output keys are deterministic per immutable attempt, for example `generation/{workspaceId}/{jobId}/tasks/{attemptId}/output.mp4`, with an associated `result.json` containing hash/probe/manifest version. Avoid current render's random-only keys for recoverable generation work. [E16]

A worker can have an ephemeral active-attempt set to suppress same-process duplicates, but PostgreSQL lease/fence checks supply correctness across restarts. Before expensive FFmpeg phases, heartbeat/verify admission through an authenticated Spring endpoint; expired attempt/fence stops safely. On crash, another worker may reclaim after expiry; stale writes cannot become selected results. Allow one worker instance binding for the lease, route cancel/status to that instance, and record worker address/ID. A load-balanced cancel against process-local flags is insufficient. [E08, E16]

**PROPOSED admission improvement:** existing worker HTTP routes accept background tasks before the render semaphore is acquired. Bound the new timeline endpoint's admission, return BUSY before enqueuing unbounded work, and include shared heavy capacity for render/mix/QC. Otherwise multiple accepted tasks can consume waiting budget even while no CPU slot is available. On SIGTERM, stop admissions, drain bounded active work up to a configured grace window and leave unresolved leases for Spring reconciliation. Worker temp files are per-attempt and deleted after successful handoff/failure; crash leftovers need startup/periodic cleanup with safety checks.

Log structured `traceId, jobId, sceneId, sceneRevision, taskId, attemptId, fenceToken, providerId, providerRequestId, operationId, action, durationMs, safeErrorCode`. Never log decrypted key/context, signed URL query, raw request body, generated private script or unrestricted stderr. A provider-operation span ends after submit; a later poll/ingest has another linked span instead of keeping a span open for minutes. Use server-authored trace IDs or sanitized client IDs to avoid log injection.

### 9.3 Callback/webhook versus polling

**VERIFIED external documentation, not repository support:** Google Veo's Gemini API starts an operation and documents polling until `done`. Generated videos have a two-day provider retention period, so completed output must be downloaded promptly. [Google Veo operations and retention](https://ai.google.dev/gemini-api/docs/veo)

**VERIFIED external documentation:** Runway's official index documents asynchronous generation task IDs and `GET /v1/tasks/{id}` status polling; the reference lists cancel/delete task operations. Request parameters depend on the selected model, and requests require API-version handling. [Runway task lifecycle](https://docs.dev.runwayml.com/llms.txt), [Runway API reference](https://docs.dev.runwayml.com/api/)

**UNKNOWN:** supported generation webhooks, signature algorithm, event retries, create idempotency, operation listing/lookup by client token, cancel guarantees and account-specific access for the chosen video provider. Accessible sources did not establish those properties. Runway candidate webhook/task-polling pages could not be fetched; that is not proof webhooks are unavailable. Do not implement guessed webhook fields or claim support.

**PROPOSED MVP:** durable polling for Veo/Runway through brief gateway status requests, with a separate timer per operation. If a chosen provider later proves signed event support, a narrow public Spring webhook verifies raw payload/signature/timestamp, matches the pinned provider/account/task, commits the normalized observation and action intent, then returns success. Unrecognized early events require a bounded quarantined correlation path if that vendor supports client tokens; never create a workflow from an arbitrary webhook. Polling remains a reconciliation fallback using the same transition service, not another workflow owner. Raw provider HMAC formats are vendor-specific; existing internal worker HMAC is not automatically valid for provider events.

### 9.4 Crash after acceptance but before persistence

The database/provider boundary cannot be made atomic by RabbitMQ, outbox or a workflow engine alone.

1. Before submission, persist an intent row with stable idempotency/client token, request hash, exact provider account/model, reservation and PREPARED status. Mark SUBMITTING immediately before the side effect. Never retain decrypted keys in this row.
2. If the provider has **verified** create idempotency, reuse the same token and exact body to recover the existing operation. Validate vendor token lifetime and body-conflict behavior.
3. If the provider has verified client-token lookup/history or correlatable signed events, recover by that mechanism and attach the original operation.
4. If the gateway received an ID but Spring was briefly unavailable, it can retry delivery within its bounded request lifetime; a process crash still leaves the same fundamental ambiguity. An in-memory retry is not durable proof.
5. If neither provider recovery facility is available, persist UNKNOWN_SUBMISSION/RECONCILING and retain maximum possible liability. Do not blindly submit again or fail over to a different key/provider. Operations staff/user can approve a duplicate-risk new attempt only after the product's agreed reconciliation policy. Record evidence and possible double spend.
6. A known operation is polled/downloaded with the submitting credential/account context, including after pause/cancel/restart. Do not use the weighted platform resolver again for status; another key may lack access or produce a different task.

For synchronous image/TTS calls, response loss after acceptance can likewise be billable. Owned output/result manifests reduce rework after ingestion, but cannot recover an ID that was never received unless the vendor supports recovery. Therefore promise **idempotent local state/settlement and at-least-once transport**, not universal exactly-once external generation.

## 10. AI Agent and Provider Design

### 10.1 Agent granularity

**VERIFIED:** active AI code already uses stateless semantic planning, writing, structured prompts and deterministic allocation. No agent framework with persistent memory, autonomous tool loops or dedicated creative-agent servers was found. [E10, E11, E21]

**PROPOSED least-complex approach:** structured stateless prompt functions with validated outputs, invoked by the deterministic workflow. “Creative Director” and similar names describe responsibility, not independent applications.

| Logical responsibility | Recommended realization | Stored output/control |
|---|---|---|
| Creative Director | Planning prompt/function in S1 | Typed creative plan and constraints; human review when requested |
| Script Writer | Script prompt/function in S2 | Language/duration-validated script; immutable revision |
| Storyboard Planner | S3 prompt plus deterministic scene compiler | Scene specs/model-feasible timings and DAG |
| Visual Prompt Engineer | S4/S5 prompt transformation + approved reference pack | Image/video prompts, negative constraints and version |
| Continuity Reviewer | Sampled VLM check comparing scene frames to selected references | Evidence-bearing findings, no direct regeneration tools |
| Quality Reviewer | Deterministic technical rules first; optional VLM/TEXT review | Suggested bounded repairs; workflow enforces cost/approval gates |

Do not let an LLM select credentials, authorize spend, modify the database, execute arbitrary FFmpeg commands, fetch arbitrary URLs or decide unbounded repairs. No new vector store, TM, embedding lookup, long-term agent memory or sandbox/composition service is needed. A shared visual bible/reference pack is explicit job state, not inferred agent memory.

### 10.2 Provider abstraction

**PROPOSED:** extend the existing protocol registry with typed capability ports instead of vendor branches inside Spring workflow logic. Existing TEXT/STT/TTS/VISION ports remain compatible. Add IMAGE/VIDEO at request, Java validation, schema constraints and UI levels together. The unused Python enum values alone are insufficient. [E04, E11]

Conceptual operations:

| Port | Input | Normalized result |
|---|---|---|
| `describe_generation_capabilities` | provider/model configuration | Supports sync/async, image refs, seed, native audio, allowed ratios/resolutions/durations, reference limits, cancel/event/idempotency support and evidence/version |
| `generate_image` / `submit_image` | typed ImageTask + internal credentials + stable token | Completed binary/owned ref or accepted operation; effective model/usage/request ID |
| `submit_video` | typed VideoTask + internal credentials + stable token | Accepted operation ID/status and vendor context, no polling loop |
| `get_generation_status` | pinned operation/account/model | QUEUED/RUNNING/SUCCEEDED/FAILED/CANCELLED/UNKNOWN, outputs/usage/error and optional retryAfter |
| `cancel_generation` | pinned operation and account | Requested/not-supported/confirmed state; no implied refund |
| `ingest_generation_outputs` | verified output descriptors + authorized target prefix | Owned asset refs/hash/probe facts; expiring vendor URLs remain internal |
| `synthesize` / optional `synthesize_with_alignment` | existing speech context/text/voice | Existing audio result plus optional normalized character/word timings |

Ports may be optional; capability flags are false/UNKNOWN until vendor/account validation proves support. Preserve raw operation names internally when required; normalized statuses do not discard the vendor's status/error/request ID. All model constraints/pricing are runtime metadata with snapshots. Different authentication protocols (Google speech versus Gemini/Vertex generation) get separate adapters/credential handling; sharing a vendor name does not make the endpoints compatible.

Use existing 4-phase validation structure, but expensive image/video probes must be opt-in and budgeted, not automatic health checks. Probe auth/catalog/connectivity cheaply where supported; mark paid execution validation separately. Tests against fakes verify wire contracts, while a gated provider smoke test verifies real account/region/model/constraints at implementation time.

### 10.3 Candidate evaluation

Provider selections below are **PROPOSED**, API facts cite official documentation, and real account availability/limits/pricing are **UNKNOWN**. No model is hardcoded by this plan and no live provider calls were made.

| Candidate | Current TransFlow support | Evidence-backed fit | Change and decision |
|---|---|---|---|
| OpenAI image generation | OpenAI-compatible TEXT/STT/TTS/VISION only | Official Image API supports generation/editing and reference images; visual consistency still needs review. [OpenAI image guide](https://developers.openai.com/api/docs/guides/image-generation) | Good first image candidate because transport/error patterns exist. Add explicit native image operations; generic compatible proxies must separately prove image support. |
| Google image generation | `google_speech` is TTS only; no generation adapter | Gemini image generation/editing is documented; Imagen is another generation option. [Gemini image guide](https://ai.google.dev/gemini-api/docs/image-generation), [Imagen guide](https://ai.google.dev/gemini-api/docs/imagen) | Alternative if image references/style and account economics fit. New Google generation adapter; do not reuse Google Speech URLs/auth assumptions. |
| Runway video | None | Asynchronous task API and image/text-to-video entry points; task reads and cancel/delete listed. [Runway lifecycle](https://docs.dev.runwayml.com/llms.txt), [API](https://docs.dev.runwayml.com/api/) | Recommended first video integration candidate due explicit task lifecycle. Final selection conditional on regional access, reference fidelity, idempotency risk and cost tests. |
| Google Veo | None | Long-running generation operations, image/reference options with model constraints, and expiring provider outputs. [Veo guide](https://ai.google.dev/gemini-api/docs/veo) | Strong alternative; operation polling integrates cleanly. Choose Gemini versus Vertex explicitly; this investigation verified Gemini documentation, not interchangeable Vertex credentials. |
| Azure AI Speech | Existing adapter + voice discovery, TTS/STT capability | REST TTS returns synthesized audio using selected output format/voice. [Azure REST TTS](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/rest-text-to-speech) | Reuse existing adapter/catalog for MVP narration. Exact word-boundary timing requires further SDK/endpoint evaluation; current REST contract does not establish it. |
| ElevenLabs | Existing native TTS/STT adapter and voice discovery | Timing endpoint can return speech with character alignment. [ElevenLabs speech with timing](https://elevenlabs.io/docs/api-reference/text-to-speech/convert-with-timestamps/) | Reuse existing TTS; optional adapter method exposes timing for subtitles. Current registered support does not imply its separate music/video APIs are integrated. |
| Existing Anthropic/DashScope/text pool | Registered for relevant TEXT and selected speech/vision capabilities | Repository-supported prompts/text completion [E11, E24] | Reuse for planning/review if account/model validation passes; no new mandatory LLM vendor. |

A practical first path is existing TEXT + Azure/ElevenLabs TTS + OpenAI image candidate + Runway video candidate. This is an implementation shortlist, **not** a procurement/quality ranking. Account gates can select Google equivalents without changing workflow business logic. Avoid building all adapters before one end-to-end path is validated. Native provider audio is a selectable track policy; separate narration default avoids conflicting synthesized voices, with provider costs reflecting any native audio that cannot be disabled.

## 11. Database and Storage Design

### 11.1 Current schema suitability

**VERIFIED:** PostgreSQL supports the existing transactions, JSONB refs and pessimistic locks. It can support long-running workflows without open transactions spanning their lifetime. Current job/stage schema cannot represent source-free scene generation without invasive changes: root_asset_id is required, recipes constrained, stage names/order fixed, and one stage row unique per name/order. QA and usage FKs also assume existing media jobs/subtitle segments. [E04, E19]

**PROPOSED smallest practical extension:** seven new tables, with existing media assets/QA/credit/usage/presets/provider tables extended rather than duplicated. Do not introduce separate WorkflowExecution, SceneGenerationAttempt, RenderVersion, UsageLedger or Character tables at MVP: task attempts, immutable assets and reference-pack JSON already represent those concerns. A task row is an immutable execution attempt; logical identity is a stable `task_key` plus input revision, with numbered attempts.

This count deliberately includes dependency edges, outbox and reservations; avoiding those to minimize table count would leave durability/cost requirements unfulfilled. A future cross-job character library can add its own model only when product scope requires it.

### 11.2 New tables

All fields/statuses below are **PROPOSED**, not migration DDL. Common timestamps are `timestamptz`; money/credit uses exact `numeric`, never float. Optional fields are stated. Every task/scene/provider operation must resolve back to a validated job/workspace/project. Use composite FK/unique constraints where needed to prevent a scene/task from another job being associated accidentally.

| Table | Purpose and fields | Keys/relationships | Indexes and status values | Transaction/migration considerations |
|---|---|---|---|---|
| `video_generation_jobs` | Durable aggregate: `id`, `workspace_id`, `project_id`, immutable `created_by_user_id`, `performed_by_user_id`, frozen `payer_user_id`, `status`, `workflow_mode`, `plan_revision`, `definition_version`, `brief` JSONB, `policy_snapshot` JSONB, `provider_policy` JSONB without keys, `language`, `requested_duration_ms`, `aspect_ratio`, `price_snapshot` JSONB, `max_credit`, `vendor_budget_currency?`, `max_vendor_amount?`, `request_key`, `request_hash`, selected `plan_asset_id?`, `script_asset_id?`, `storyboard_asset_id?`, `reference_pack_asset_id?`, `timeline_asset_id?`, `final_asset_id?`, `pause_requested_at?`, `cancel_requested_at?`, `retention_until`, `terms_version`, `accepted_terms_at`, `row_version`, timestamps | PK UUID; FKs users/workspace/project/terms/media assets. Composite project/workspace relation enforced. Unique `(workspace_id,created_by_user_id,request_key)`; key scoped to authenticated creator | `(workspace_id,project_id,created_at DESC)`, `(status,updated_at)`. PENDING, PROCESSING, WAITING_REVIEW, PAUSED, RECONCILING, COMPLETED, FAILED, CANCEL_REQUESTED, CANCELLED | Create with hold/tasks/outbox atomically; lock before mutations and completion/approval/cancel. Keep prior output references in immutable timeline/assets. No required SOURCE_VIDEO. |
| `video_generation_scenes` | Stable scene slot: `id`, `job_id`, `sequence`, `current_revision`, `spec` JSONB, `status`, `selected_image_asset_id?`, `selected_video_asset_id?`, `selected_audio_asset_id?`, `approved_revision?`, `approved_by?`, `approved_at?`, `failure_summary?`, timestamps | PK UUID; FK job/assets/users; unique `(job_id,sequence)` and `(job_id,id)` for composite task FK | `(job_id,status)`. PLANNED, GENERATING, WAITING_REVIEW, APPROVED, FAILED, RECONCILING, CANCEL_REQUESTED, CANCELLED, STALE | Regeneration increments revision under job/scene lock, archives immutable inputs in new task snapshots and invalidates approval. Old task/asset history remains. Cross-scene order stable. |
| `video_generation_tasks` | Attempt history/execution: `id` (attempt ID), `job_id`, optional `scene_id`, `scene_revision?`, `task_key`, `task_type`, `input_revision`, `attempt_no`, `input_hash`, `input` JSONB immutable, `output` JSONB?, `status`, `progress_percent?`, `next_action_at?`, `deadline_at`, `lease_owner?`, `lease_expires_at?`, `fence_token`, `worker_id?`, `worker_endpoint_id?`, `provider_operation_id?`, `error_code?`, safe `error_detail` JSONB?, `retry_policy` JSONB, `supersedes_task_id?`, `created_at`, `started_at?`, `completed_at?` | PK UUID; FK job, scene in same job, optional operation, previous task; unique `(job_id,task_key,input_revision,attempt_no)`; unique `(job_id,id)` for dependency checks | `(status,next_action_at)` for due work, `(status,lease_expires_at)` expired actions, `(job_id,scene_id,scene_revision,task_type)`. BLOCKED, READY, DISPATCHED, RUNNING, WAITING_PROVIDER, WAITING_REVIEW, RETRY_WAIT, SUCCEEDED, FAILED, RECONCILING, CANCEL_REQUESTED, CANCELLED, SUPERSEDED, SKIPPED | Terminal attempt is not reset for retry: insert next numbered attempt and explicitly rebind successors. Mutable execution fields, immutable request snapshot/output assets. Job-current bindings decide which successful attempts satisfy fan-in. External network outside locks. |
| `video_generation_task_dependencies` | Durable DAG edges: `job_id`, `task_id`, `depends_on_task_id`, `required_outcome` default SUCCESS | PK `(task_id,depends_on_task_id)`; composite FKs `(job_id,task_id)` and `(job_id,depends_on_task_id)` to tasks, CHECK no self edge. Allowed outcomes SUCCESS or SUCCESS_OR_SKIPPED | Reverse `(depends_on_task_id,task_id)` for fan-in. No independent status | DAG compiler validates acyclic graph and same job. When retry/repair creates a new attempt, dependency bindings are revised atomically before successor dispatch. Keep immutable old graph snapshots in manifest/task input for audit; active bindings have clear revision. |
| `video_generation_provider_operations` | External lifecycle: `id`, `task_id`, `provider_source` USER/PLATFORM, `provider_id`, `provider_account_fingerprint`, `credential_version_ref?`, `protocol`, `model`, `api_version?`, `request_token`, `request_hash`, `request_summary` redacted JSONB, `external_operation_id?`, `provider_request_id?`, `status`, `vendor_status?`, `submitted_at?`, `last_observed_at?`, `next_poll_at?`, `provider_deadline_at`, `output_descriptor` redacted JSONB?, `billing_state`, `usage_evidence` JSONB?, timestamps | PK UUID; FK task, unique task ID at MVP one remote generation/task; unique `(provider_account_fingerprint,request_token)`; partial unique `(provider_account_fingerprint,external_operation_id)` when known. Provider ID uses existing polymorphic source convention; access checked through resolver service, never a false FK to only one provider table | `(status,next_poll_at)`, `(status,submitted_at)`. PREPARED, SUBMITTING, ACCEPTED, RUNNING, SUCCEEDED, FAILED, CANCEL_REQUESTED, CANCELLED, UNKNOWN_SUBMISSION, RECONCILING. Billing: UNBILLED, ESTIMATED, CONFIRMED, UNCERTAIN, RECONCILED | Persist before submit and pin account. Preserve ability to observe disabled/rotated credentials per approved key lifecycle. Circular task/operation link added after both tables exist or omit task-side pointer in favor of unique operation.task_id. |
| `workflow_outbox` | Durable dispatch intent: `id`, `aggregate_type`, `aggregate_id`, `task_id?`, `event_key`, `event_type`, `route`, minimal `payload` JSONB, `available_at`, `publish_attempts`, `lease_owner?`, `lease_expires_at?`, `published_at?`, `last_error_code?`, `created_at` | PK UUID; unique `event_key` containing task+action+action-generation/fence. Task FK optional if used for other workflows | Partial `(available_at,created_at)` where unpublished, lease index. PENDING/LEASED/PUBLISHED derived from fields, not competing job status | Write with workflow transition; relay publishes outside DB lock and marks confirmed afterward. Duplicate delivery expected. Partition/archive only after required recovery retention. Initially generation use only. |
| `credit_reservations` | Credit module-owned hold: `id`, `user_id` payer, `workspace_id`, `generation_job_id`, optional `task_id`, `reservation_key`, `amount_reserved`, `amount_captured`, `amount_released`, `price_snapshot` JSONB, `status`, `expires_at?`, `created_at`, `updated_at` | PK UUID; FKs account user/workspace/job/task, unique reservation_key. Job-envelope hold and optional per-task allocation must not both count as separate available-balance deductions | `(user_id,status)`, `(generation_job_id,status)`, expiry index. ACTIVE, PARTIALLY_CAPTURED, CAPTURED, RELEASED, RECONCILING | Lock account and atomically reserve; enforce nonnegative captured/released and sum≤reserved. Unknown liability retains hold. Expiry must trigger reconciliation, not automatic release of accepted uncertain spend. Public CreditService owns all operations. |

Use `video_generation_tasks.next_action_at` as the **authoritative durable action time**. Provider operation `next_poll_at` is a query/debug projection updated in the same transaction, not a second scheduler. Fixed lock order for transitions is job → scene/task/operation as applicable → payer account/reservation; cross-module operations must follow this order consistently. Due scanner and outbox relay claim short work without holding locks across HTTP. For account-only activity, no later job lock is acquired; avoid inversion with legacy charging paths and test deadlocks.

Persist `current_action` and monotonically increasing `action_sequence` on task execution metadata. Outbox event keys include attempt UUID, action and sequence; repeated transport delivery uses the same sequence, while the next poll increments it. The action lease lasts only through one short HTTP/coordination operation. A task can remain WAITING_PROVIDER for minutes without holding that lease or a consumer thread; the accepted provider-operation admission slot remains reserved until its lifecycle is reconciled.

### 11.3 Modifications to existing tables/interfaces

| Existing table/component | Proposed additions/change | Constraints/indexes and compatibility |
|---|---|---|
| `media_assets` | Add generation types `GENERATED_IMAGE`, `GENERATED_VIDEO_CLIP`, `CHARACTER_REFERENCE`, `STYLE_REFERENCE`, `GENERATED_AUDIO`, `SUBTITLE_FILE`, `TIMELINE_MANIFEST`, `WORKFLOW_DOCUMENT`, `QC_REPORT`, `THUMBNAIL`; retain RENDERED_VIDEO. Add nullable `generation_job_id`, `producer_task_id`, `logical_key`, `asset_version`, `sha256`, `metadata` JSONB, `expires_at`, `pinned_until`, `delete_status` | FK generation job/task with same-job/tenant checks; partial unique `(generation_job_id,logical_key,asset_version)`; existing storage/object uniqueness stays. Index generation job/type and `(expires_at)` for lifecycle. Keep old rows/behavior and source upload 500MiB/30min rules. Generated output limits must be ratified if exceeding the current table-wide CHECK; no silent removal. |
| `ai_usage_logs` + `AiUsageLogService` | Nullable generation job/task/scene/operation refs; `usage_key`, `unit_type`, `quantity`, `currency?`, `vendor_amount_estimated?`, `vendor_amount_actual?`, `billing_state`, model/price-version metadata | New operation CHECK values PLANNING, SCRIPT, STORYBOARD, IMAGE, VIDEO, QC as ratified. Partial unique usage_key for attempt-operation-unit entries; `(generation_job_id,scene_id,created_at)` index. Existing media_job_id and operation values preserved. One attempt can have multiple usage-unit rows; credit debit aggregated once per settlement. |
| `credit_transactions` + `CreditService` | Nullable unique `settlement_key`, reservation/job/task correlation and existing `ref_id` populated | Preserve AI_USAGE debit convention; holds do not appear as debits or grants. Unique settlement key prevents duplicate captures. Add reserve/capture/release/reconcile public methods; atomic usage/result/settlement for generation. Existing source jobs continue existing charging until separately approved migration. |
| `credit_pricing_config` + pricing APIs | New generation operations, unit metadata/price snapshot source and relevant provider scope | Keep existing x/y rules for established capabilities. Images/video cannot be disguised as “tokens.” Token/character/image/video-second/resolution/audio pricing must be explicit, versioned and product-approved. Coverage validation must include new operations. |
| `user_ai_providers`, `platform_ai_providers`, defaults/model overrides | IMAGE/VIDEO capabilities and chosen vendor protocols; optional credential type/version/region metadata | Extend CHECKs, Java `ProviderProtocolCapabilities`, Python Literal/registry, validation DTOs, resolver/UI together. Existing credential encryption retained; account/service identity extensions only if chosen API requires them. |
| `qa_issues` / `qa_issue_overrides` | Allow nullable subtitle subject, add `generation_job_id?`, `scene_id?`, `scene_revision?`, `render_asset_id?`, `task_id?`, `subject_type` | Exactly one valid subject family; existing subtitle rows backfilled as SUBTITLE. FK/check same-job relationships; unresolved index by generation job/subject. Existing severities/actions unchanged. Audited override reason stays; approvals bind exact revision. QA module interface abstracts subject access. |
| `media_presets`, notifications and dashboards | Versioned generation configuration namespace in JSON snapshot; new notification ref/type mappings and generation usage queries | Do not mutate meaning of existing recipe defaults or old enum values. Existing template access remains. Generation output/preset validity checked by new DTOs. |
| Terms/consent and legal service | New terms version/content and explicit brief/reference-use consent fields/snapshot | Existing `media_consents` requires root asset. Do not create a fake source merely to satisfy consent; rights authorization for supplied refs is recorded with the generation job. Product decides exact requirements. |

**PROPOSED no separate financial UsageLedger:** extend current usage/credit tables, because they already power dashboard/payer behavior. A reservation is not an actual vendor charge. Store currency amounts and credits separately; no implicit currency conversion or guarantee of vendor budget ceilings without enforceable maximum charges.

### 11.4 Proposed ER diagram

```mermaid
erDiagram
    USERS ||--o{ VIDEO_GENERATION_JOBS : creates
    WORKSPACES ||--o{ PROJECTS : owns
    PROJECTS ||--o{ VIDEO_GENERATION_JOBS : scopes
    VIDEO_GENERATION_JOBS ||--o{ VIDEO_GENERATION_SCENES : contains
    VIDEO_GENERATION_JOBS ||--o{ VIDEO_GENERATION_TASKS : executes
    VIDEO_GENERATION_SCENES o|--o{ VIDEO_GENERATION_TASKS : scopes
    VIDEO_GENERATION_TASKS ||--o{ VIDEO_GENERATION_TASK_DEPENDENCIES : waits_on
    VIDEO_GENERATION_TASKS ||--o| VIDEO_GENERATION_PROVIDER_OPERATIONS : submits
    VIDEO_GENERATION_TASKS ||--o{ MEDIA_ASSETS : produces
    VIDEO_GENERATION_JOBS ||--o{ MEDIA_ASSETS : owns
    MEDIA_ASSETS o|--o{ MEDIA_ASSETS : parent_version_lineage
    VIDEO_GENERATION_JOBS ||--o{ WORKFLOW_OUTBOX : emits
    USERS ||--|| CREDIT_ACCOUNTS : has
    CREDIT_ACCOUNTS ||--o{ CREDIT_RESERVATIONS : reserves
    VIDEO_GENERATION_JOBS ||--o{ CREDIT_RESERVATIONS : budgets
    CREDIT_ACCOUNTS ||--o{ CREDIT_TRANSACTIONS : settles
    VIDEO_GENERATION_TASKS ||--o{ AI_USAGE_LOGS : measures
    VIDEO_GENERATION_JOBS ||--o{ QA_ISSUES : reviewed
    VIDEO_GENERATION_SCENES o|--o{ QA_ISSUES : subject
    MEDIA_ASSETS o|--o{ QA_ISSUES : render_subject
    QA_ISSUES ||--o{ QA_ISSUE_OVERRIDES : audits
```

The account-reservation/transaction join uses existing unique `user_id`; diagram lines simplify composite/polymorphic constraints described above. Current subtitle QA relationships remain. “Version lineage” via parent assets is optional; the authoritative provenance is task inputs/manifest and checksums, not an assertion that all generated assets share one uploaded parent.

### 11.5 Asset placement, versioning and lifecycle

Keep the current SeaweedFS S3-compatible store; MinIO SDK usage and legacy providerName `minio` do not require a storage migration. [E13, E18] **UNKNOWN:** deployment durability, replication, bucket versioning, lifecycle API parity and restore guarantees. Do not rely on unverified S3 VersionId semantics. Application immutable keys are sufficient for versioning.

| Content | Relational storage | Object storage |
|---|---|---|
| User creative brief | Original bounded JSON and policy/terms snapshot on job | Optional immutable document copy for artifact version |
| Plans/scripts/storyboards/reference bible | Selected asset IDs, task input/output metadata, searchable bounded summaries | Immutable JSON/text workflow-document assets, checksums |
| Character/style reference images | Asset rows, selected reference-pack revision/rights metadata | Job-owned images and reference-pack manifest |
| Keyframes/generated clips/audio/music/SFX | Asset kind, producer/scene/revision, size/duration/probe/checksum, provenance | Binary image/MP4/WAV/MP3 files; licensed inputs retain rights/expiry metadata |
| Subtitles | Optional bounded cue summary/quality data in task result | Versioned SRT/VTT/ASS sidecar assets |
| Timeline manifests/render recipes | Selected manifest ID/hash/revision, task result links | Immutable canonical JSON manifest plus renderer version |
| Rendered video/thumbnail/QC evidence | Asset/version/selection/access/retention metadata | MP4/thumbnail/QC JSON and sampled evidence |
| Provider tasks/billing | Operation rows, request IDs/hash/status, usage/ledger/reservation | Redacted large vendor payload evidence only if needed and policy-approved |

Generated key pattern: `generation/{workspaceId}/{projectId}/{jobId}/{sceneId-or-global}/r{revision}/{taskId}/{assetId}.{ext}`. Keys are server-generated; clients cannot supply arbitrary bucket/object paths. Version changes add assets, never overwrite paid outputs. Key determinism per task/asset supports crash reconciliation; content hashes verify provenance/deduplicate only within approved privacy boundaries.

Assets selected by an active job, approved scene/reference pack or retained deliverable are pinned. Re-renderability requires preserving **all manifest-referenced originals and renderer metadata** for the advertised retention window. Expose expiry in UI/API. Old rejected attempts get a shorter policy; uncertain-operation evidence and financial audit get independently agreed retention. Do not store paid outputs solely under evictable `generated-assets/` TTS cache prefixes. [E22, E23]

**Required before enabling generation:** change retention integration so the existing P3D bucket-age sweep does not purge generation assets without their lifecycle checks. Use a separate protected generation prefix with a generation lifecycle service, then consolidate through a public asset-retention API when validated. Prefix exemption alone must not become permanent unbounded retention. Reference-aware marking/lease pin checks, two-phase DELETE_PENDING → storage deletion → PURGED, retries and orphan scans handle nontransactional storage deletes. Current `markPurged`/object deletion is not enough evidence of generation reachability management. [E23]

Provider outputs are downloaded immediately to owned storage and verified for expected type, size, decodeability, duration and checksum before task success. Asset registration + task output selection + cost settlement commits atomically after upload; storage upload cannot join SQL transaction, so deterministic unpublished objects/result manifests permit adoption or later orphan cleanup. Keep short presigned URL TTLs for users; existing TTL defaults to an hour, while generation/provider URLs may need separate bounded lifetimes. [E13, E18]

Provider input URLs must remain usable until the vendor fetches them. Generate least-access URLs with TTL sufficient for the model's documented ingestion behavior; refresh/re-upload through provider asset APIs if needed, rather than making the bucket public. Access checks precede every URL issuance and re-check project membership; signed URLs are bearer capabilities and may remain usable until expiry after membership revocation. If product requires immediate revocation, use an authenticated proxy/token exchange for that access class. Do not embed signed URLs in durable manifests or logs.

### 11.6 Migration and transaction plan

Do not edit/rewrite V1. Add new versioned Flyway migrations above the verified V9 baseline only after confirming live migration history; root docs' historical V11/V13/V17 references are not a safe numbering source. Current `validate-on-migrate:false` and `out-of-order:true` merit a deployment audit before production schema rollout. [E05]

Use expand/backfill/validate constraints, then enable generation behind a feature flag. Old constructors/DTOs/API behavior remain compatible. FK cycles are added after referenced tables exist. New indexes on large existing tables may require concurrent builds in a deliberately nontransactional migration rather than blocking the VPS; measure actual table sizes first. Do not introduce Postgres RLS as a prerequisite; service isolation remains current policy, strengthened by relationship constraints and isolation tests. A later RLS decision is independent. [E23]

Transactional units: job+hold+initial task+outbox; dependency readiness+lease claim; provider observation+timer/outbox; asset registration+usage+unique capture+task completion; scene regeneration+approval invalidation+new branch; delivery selection+hold release. Keep all external HTTP/storage/FFmpeg outside row-lock transactions. Retry serialization/deadlock errors only for safe database work. Financial changes use CreditService interfaces and established account locking.

## 12. API and Frontend Integration

### 12.1 Proposed API surface

Existing workspace-scoped routes and numeric `ApiResponse<T>` are preserved. [E05, E19] All listed endpoints are **PROPOSED**. Base `G = /api/workspaces/{workspaceId}/video-generation/jobs`. API responses use camelCase; internal Python schemas may use snake_case through explicit alias mapping. New numeric error allocation requires API_Contract review; do not reuse existing media error numbers with changed meanings or claim unallocated numbers exist.

| Method/path | Purpose | Authorization and semantics |
|---|---|---|
| `POST G/estimate` | Nonbinding price/capability estimate | Lead/Member with project write access; no paid generation. Estimates have expiry/price version/uncertainty. |
| `POST G` | Create generation job | Lead/assigned Member; mandatory Idempotency-Key; reserve budget then return HTTP 202 envelope. Client denied. |
| `GET /api/workspaces/{workspaceId}/projects/{projectId}/video-generation/jobs` | Paginated job list | Project read access; filter/status/page limits; never unbounded job list. |
| `GET G/{jobId}` | Details/current outputs/policy/cost summary | Project read, verified job→workspace→project association. |
| `GET G/{jobId}/progress` | Compact scene/stage/progress/revision projection | Project read; five-second poll, ETag/conditional responses; no detailed prompts/keys. |
| `GET G/{jobId}/scenes` | Scene list/current revisions/approval | Project read; paginated when needed. |
| `GET G/{jobId}/scenes/{sceneId}/assets` | Versioned scene assets | Same-job scene and project read; authorized URLs generated on demand. |
| `POST G/{jobId}/scenes/{sceneId}/regenerations` | Regenerate IMAGE/VIDEO/AUDIO or explicit branch | Lead or creator Member with project write; revision precondition and idempotency key; re-estimate/reserve extra work. |
| `POST G/{jobId}/scenes/{sceneId}/approval` | Approve exact revision/assets | Lead or creator Member; expected revision/hash required; 409 if stale; QA BLOCK_APPROVAL enforced. |
| `POST G/{jobId}/pause`, `/resume` | Stop/resume new work | Same mutation/ownership rule proposed; keep accepted provider reconciliation active. |
| `POST G/{jobId}/cancel` | Durable cancellation request | Same mutation/ownership rule proposed; HTTP 202 for pending cancellation; repeated commands idempotent. |
| `PUT G/{jobId}/timeline` | Edit validated timeline draft/create new manifest | Same mutation rule; If-Match revision; only authorized asset IDs/edit operations. |
| `POST G/{jobId}/renders` | Render selected manifest/profile | Same mutation rule; idempotent manifest/profile hash; reserve rendering cost; no image/video regeneration. |
| `GET G/{jobId}/deliverables` | List current/prior authorized output versions | Project read; publish gate as applicable; label historical/stale versions. |
| `GET G/{jobId}/deliverables/{assetId}/download` | Final video/thumbnail/subtitle signed URL | Verify asset belongs to job, still retained and allowed by QA/delivery policy. |
| `GET G/{jobId}/costs` | Estimate/reserved/actual/uncertain and per-scene spend | Project/financial visibility policy must be ratified; no provider credentials or billing account identifier leakage. |

For new mutation types the ownership rule is a **PROPOSED consistent default** extending current checkpoint/QA behavior: Lead any job, Member own job, Client read-only. Product must ratify whether cancellation/editing another Member's job is allowed; do not silently infer this from existing cancellation behavior. [E01, E12]

Add internal generation routes for provider submit/status/cancel, worker timeline admission/status/cancel/heartbeat and attempt-scoped result callbacks. Existing `/internal/media/**` payloads remain unchanged. New internal endpoints require verified token/HMAC/mTLS policy and explicit Spring security matching; do not rely on public permitAll without controller authentication. A public provider webhook, if implemented, lives outside nginx's blocked `/internal/` tree and requires its own verifier. [E05, E15, E23]

### 12.2 Sample contracts

These are **PROPOSED application contracts**, not raw provider requests. IDs shortened to readable placeholders in examples denote UUID values in real requests; prices are illustrative, not provider quotes.

Create request:

```http
POST /api/workspaces/ws-uuid/video-generation/jobs
Authorization: Bearer <access-token>
Idempotency-Key: create-key-uuid
Content-Type: application/json
```

```json
{
  "projectId": "project-uuid",
  "brief": {
    "goal": "Explain how rooftop solar works",
    "audience": "First-time homeowners",
    "topic": "Solar electricity",
    "tone": "Clear and friendly",
    "language": "en-US",
    "constraints": ["No unsupported savings claims"]
  },
  "requestedDurationMs": 24000,
  "aspectRatio": "16:9",
  "referenceAssetIds": [],
  "workflowMode": "MANUAL",
  "voiceSelection": {"providerId": "provider-uuid", "voiceId": "voice-row-uuid"},
  "providerPolicy": {"imageProviderId": "image-provider-uuid", "videoProviderId": "video-provider-uuid"},
  "maxCredit": "120.0000",
  "termsVersion": "generation-terms-v1"
}
```

HTTP 202 create response, using existing success code:

```json
{
  "code": 1000,
  "message": "Video generation request accepted",
  "data": {
    "jobId": "job-uuid",
    "status": "PENDING",
    "revision": 1,
    "estimatedCredit": "85.0000",
    "reservedCredit": "120.0000",
    "estimateConfidence": "PRELIMINARY",
    "progressUrl": "/api/workspaces/ws-uuid/video-generation/jobs/job-uuid/progress"
  }
}
```

Progress response:

```json
{
  "code": 1000,
  "message": "Success",
  "data": {
    "jobId": "job-uuid",
    "revision": 2,
    "status": "PROCESSING",
    "progress": {"percent": 58, "basis": "WEIGHTED_TASKS", "isEstimate": true},
    "stages": [
      {"name": "STORYBOARD", "status": "SUCCEEDED"},
      {"name": "VIDEO", "status": "WAITING_PROVIDER", "completedScenes": 1, "totalScenes": 3}
    ],
    "scenes": [
      {"sceneId": "scene-1-uuid", "revision": 1, "status": "APPROVED"},
      {"sceneId": "scene-2-uuid", "revision": 2, "status": "GENERATING", "taskState": "WAITING_PROVIDER", "providerProgressPercent": null},
      {"sceneId": "scene-3-uuid", "revision": 1, "status": "WAITING_REVIEW"}
    ],
    "cost": {"actualCredit": "31.4000", "heldCredit": "88.6000", "uncertainCredit": "0.0000"},
    "updatedAt": "2026-10-12T08:00:00Z"
  }
}
```

Do not fabricate vendor completion percentages. Weighted progress is an estimate and may reset for a new revision; show revision and scene counters so users understand regeneration. Generate an ETag from revision/update sequence; 304 conditional responses may be empty transport responses, while JSON responses retain envelope conventions. Stop fast polling for terminal/paused/review states, unless a provider/billing reconciliation is still active.

Scene regeneration request:

```json
{
  "expectedSceneRevision": 1,
  "regenerate": ["VIDEO"],
  "feedback": "Use a slower camera move",
  "reuseImageAssetId": "approved-image-uuid",
  "additionalMaxCredit": "20.0000"
}
```

Response contains `sceneRevision:2`, created task IDs, invalidated approval/render flags and incremental reservation. Same idempotency key/body must not create revision 3 on retry. Approval body includes `sceneRevision`, selected asset IDs/hashes and an optional review note. Cancel response distinguishes CANCEL_REQUESTED from CANCELLED and exposes `providerOperationsPending`/uncertain billing.

Cost response:

```json
{
  "code": 1000,
  "message": "Success",
  "data": {
    "maxCredit": "120.0000",
    "estimatedCredit": "85.0000",
    "actualCredit": "62.0000",
    "activeReservedCredit": "18.0000",
    "releasedCredit": "40.0000",
    "uncertainCredit": "5.0000",
    "billingStatus": "RECONCILING",
    "vendorCosts": [{"currency": "USD", "estimated": "3.10", "confirmed": "2.70", "uncertain": "0.40"}],
    "scenes": [{"sceneId": "scene-2-uuid", "actualCredit": "24.0000", "retryCredit": "8.0000"}]
  }
}
```

`uncertainCredit` is included within activeReservedCredit, not added again. The sample satisfies actual + active reserved + released = max; it is a budget envelope example, not financial reconciliation evidence. Distinguish platform credit billing from external BYOK charges.

### 12.3 Polling versus SSE/WebSocket

| Option | Compatibility/benefit | Cost and decision |
|---|---|---|
| **Existing periodic polling** | Already implemented authenticated query lifecycle; simplest restart/refresh recovery, seconds-level updates | Recommended MVP. Compact projection/ETag/jitter, pause hidden tabs, batch list requests, avoid one poll loop per scene. |
| SSE | Useful for later lower-latency one-way state changes; legacy hook can inform implementation but is not an active pipeline endpoint | Requires event IDs/replay/token-refresh/proxy timeout handling and multi-instance delivery. Add only when measured polling load/latency justifies it. DB remains authoritative and polling fallback. |
| WebSocket | Supports bidirectional collaborative timeline editing | Adds connection/auth/pubsub/session operations unnecessary for job progress. Defer absent a concrete collaboration requirement. |

At 100 simultaneously viewed jobs, 5-second polling is about 20 requests/s before list batching, hidden-tab pause or 304s; this is a load estimate, not observed usage. Existing nginx user/API limits and DB query cost should be tested before increasing viewers. [E17, E23]

### 12.4 Frontend/mobile work

Add `frontend/src/types/videoGeneration.ts`, `api/videoGeneration.ts`, `hooks/useVideoGeneration.ts`, generation list/create/job pages and scene/reference review/timeline/cost components. Use `frontend/src/lib/api/client.ts`, existing app auth guards, TanStack Query keys, Zustand UI state, shared modal/status/progress/video preview patterns, VoiceSelector and preset/subtitle panels. Do not mix new DAG states into old media enums without explicit compatibility adapters. [E17]

New UX: validated brief/budget form, estimated-cost confirmation in the creation flow, scene grid with current/previous assets, exact-revision approval, targeted regenerate with incremental estimate, timeline audio/aspect controls, explicit WAITING_PROVIDER/RECONCILING/WAITING_REVIEW, cancel/pause/resume, retained output versions and expiring URL refresh. Creation and retry buttons keep one idempotency key for the same command. A failed network response must not cause a new job/regeneration key automatically.

The existing mobile adapter/layout can expose generation list/status/review cards. No separate native mobile backend or push service is justified by current evidence. For MVP, simplified responsive scene review is sufficient; complex timeline editing can require a desktop-sized viewport with an explicit product decision. Client role still cannot mutate through APIs even if it bypasses UI restrictions.

## 13. Render and QC Pipeline

### 13.1 FFmpeg integration

**VERIFIED:** the existing worker already cuts/concatenates source media, composes narration, mixes/ducks tracks, handles hard/soft subtitles, applies aspect presentation, probes output and validates streams/duration. It uses argv subprocesses, temp directories, thread offload and bounded rendering. Its current request has one `source_video_ref` and ranges. [E16]

**PROPOSED:** extend that worker with a versioned multi-asset timeline endpoint. Keep rendering outside Spring and the lightweight AI API. Add no Remotion/Composition Worker; the ignored historical service is not needed for an FFmpeg timeline. A timeline compiler produces allowlisted renderer operations, never arbitrary user code/filtergraphs/commands.

| Required capability | Reuse/change |
|---|---|
| Normalize video | Reuse probing/FFmpeg; new deterministic canonical frame-size/fps/pixel-format/timebase/color/audio profile for all clips |
| Concatenate scenes | Reuse concat helpers after normalization; new per-clip asset inputs rather than cuts of one source |
| Timeline assembly | New deterministic manifest compiler on Spring; timing invariants before worker admission |
| Voice synchronization | Reuse measured TTS durations/placement and bounded tempo fitting; explicit pad/trim/freeze/loop rules from manifest |
| Background music | Reuse MixPlan input/gain/ducking; license/loop/fade rules and output loudness checks |
| Sound effects | Existing mixing primitives usable; define effect track role/placement/limits rather than inventing AI sound generation requirement |
| Subtitles | Reuse style/cue builders and ASS/SRT/VTT/hard/soft handling; use narration/word timing, not fake source timestamps |
| Transitions | New allowlisted CUT/FADE/CROSSFADE compiler; normalized streams and exact overlap math; MVP CUT only |
| Thumbnail | Reuse frame extraction; add thumbnail export/crop/selection and registered asset |
| MP4 export | Reuse worker encode/mux/probe/faststart; initial profile H.264/AAC, yuv420p, web-compatible dimensions; license/platform needs ratified |
| QC | Reuse technical validators; add per-scene hashes/dimensions/frame continuity, audio levels, subtitle coverage and final-manifest checks |

### 13.2 Versioned timeline manifest example

**PROPOSED schema v1.** This is an illustrative 16-second two-scene CUT timeline, so overlap arithmetic is unambiguous. Checksums stand for real asset hashes; the compiler rejects mismatches. Signed URLs never enter this artifact.

```json
{
  "schemaVersion": "transflow.timeline.v1",
  "jobId": "job-uuid",
  "revision": 3,
  "language": "en-US",
  "timebase": {"unit": "ms", "fpsNumerator": 30, "fpsDenominator": 1},
  "durationMs": 16000,
  "assetBindings": [
    {"assetId": "clip-1-uuid", "sha256": "clip-1-sha256", "sceneRevision": 1},
    {"assetId": "clip-2-uuid", "sha256": "clip-2-sha256", "sceneRevision": 2},
    {"assetId": "voice-1-uuid", "sha256": "voice-1-sha256"},
    {"assetId": "voice-2-uuid", "sha256": "voice-2-sha256"},
    {"assetId": "music-uuid", "sha256": "music-sha256"},
    {"assetId": "sfx-uuid", "sha256": "sfx-sha256"},
    {"assetId": "captions-uuid", "sha256": "captions-sha256"},
    {"assetId": "style-asset-uuid", "sha256": "style-sha256"}
  ],
  "videoTrack": [
    {"sceneId": "scene-1-uuid", "sceneRevision": 1, "assetId": "clip-1-uuid", "sourceInMs": 0, "sourceOutMs": 8000, "timelineStartMs": 0, "timelineDurationMs": 8000, "speed": "1.0", "fit": "PAD", "transitionOut": {"type": "CUT", "durationMs": 0}},
    {"sceneId": "scene-2-uuid", "sceneRevision": 2, "assetId": "clip-2-uuid", "sourceInMs": 0, "sourceOutMs": 8000, "timelineStartMs": 8000, "timelineDurationMs": 8000, "speed": "1.0", "fit": "PAD", "transitionOut": {"type": "CUT", "durationMs": 0}}
  ],
  "audioTracks": [
    {"id": "voice", "role": "NARRATION", "clips": [
      {"assetId": "voice-1-uuid", "timelineStartMs": 0, "sourceInMs": 0, "durationMs": 7200, "gainDb": 0, "tempo": "1.0"},
      {"assetId": "voice-2-uuid", "timelineStartMs": 8000, "sourceInMs": 0, "durationMs": 7500, "gainDb": 0, "tempo": "1.0"}
    ]},
    {"id": "music", "role": "MUSIC", "clips": [{"assetId": "music-uuid", "timelineStartMs": 0, "sourceInMs": 0, "durationMs": 16000, "gainDb": -18, "loop": false, "fadeInMs": 500, "fadeOutMs": 1000}], "ducking": {"speechTrackId": "voice", "duckGainDb": -8}},
    {"id": "effects", "role": "SFX", "clips": [{"assetId": "sfx-uuid", "timelineStartMs": 8100, "sourceInMs": 0, "durationMs": 800, "gainDb": -6}]}
  ],
  "nativeVideoAudio": "MUTE",
  "subtitleTrack": {"assetId": "captions-uuid", "format": "ASS", "language": "en-US", "mode": "HARD_SUB", "styleSnapshotId": "style-asset-uuid"},
  "outputs": [
    {"id": "landscape", "width": 1280, "height": 720, "aspectRatio": "16:9", "fit": "PAD"},
    {"id": "portrait", "width": 720, "height": 1280, "aspectRatio": "9:16", "fit": "PAD"}
  ],
  "thumbnail": {"atMs": 2000, "outputId": "landscape"},
  "rendererSpec": {"revision": "renderer-build-digest", "profile": "mp4-h264-aac-v1", "videoCodec": "h264", "audioCodec": "aac", "pixelFormat": "yuv420p", "audioSampleRate": 48000, "threads": 2, "faststart": true},
  "policy": {"allowSilencePad": true, "maxTempoChangePercent": 10, "allowFreezeFrame": false},
  "manifestHash": "computed-canonical-json-sha256"
}
```

The manifest hash is computed over canonical content **excluding its own manifestHash field**. All referenced assets, including the subtitle-style snapshot, appear in assetBindings and are validated/materialized by the compiler. Renderer build digest pins FFmpeg version, fonts, encoder parameters, filter compiler and style assets. Language/profile/normalization choices participate in the hash.

Replacing scene 2 updates its selected immutable clip binding and creates manifest revision 4; scene 1/unchanged narration/music are reused. Audio gain/offset edits create a new manifest without a provider call. Aspect variants can crop/pad the same assets under explicit fit policy; this is not a guarantee that a model's source framing looks good in every ratio. Re-render selects retained exact assets and renderer recipe. Byte-for-byte identical output requires deterministic codecs/build/settings and must be tested; otherwise promise reproducible content/timing with audited render provenance, not universal binary determinism.

For crossfades, compute effective duration as scene spans minus transition overlaps and use explicit frame-rounded boundaries. Validate no unintended gaps/overlaps, negative duration, out-of-range trim, narration crossing approved scene boundaries, or unsupported aspect/profile. Crossfade work is deferred until CUT rendering is accepted.

### 13.3 Render execution and quality loop

1. Validate manifest/schema/asset permissions/hashes and freeze renderer profile under job lock; reserve render budget and enqueue admission.
2. Worker streams approved assets to a per-attempt directory, verifies hashes and probes actual streams; unexpected downloaded media fails before encode.
3. Normalize clips individually, cache normalized intermediates within job/output-profile retention, then concatenate/filter transitions. Avoid loading the entire film into Python memory.
4. Assemble measured narration/music/SFX, choose native-video audio policy, apply gain/duck/fades, and validate output peak/loudness according to ratified rules. Existing pydub mixing may need a streaming FFmpeg path for long many-track jobs.
5. Compose subtitles after aspect normalization, encode/mux MP4, and generate thumbnail/sidecars.
6. Run stream/duration/subtitle checks before upload; add final aspect/fps and expected frame-range checks. Upload result with manifest metadata, then deliver an attempt-scoped signed callback.
7. Optional sampled VLM/narration QC returns scene-linked evidence. Deterministic failures such as corrupt/missing streams are not overridden; aesthetic findings follow approval policy.
8. Repair only the affected input/branch: bad subtitle timing → subtitle/manifest/render; audio clipping → mix/render; wrong visual → scene image/video/render; continuity pack change → explicitly list dependent scenes. New paid repairs must pass the remaining budget and max-round gates.

No unconditional LLM repair loop. Set an initial proposed cap of 1 automatic repair/scene and 2 QC rounds/job, with separate retry/repair counters and an explicit cost cap; final values need product approval. Manual user regeneration can increase these only through a new authorized budget envelope. An optional review gate failure must not be relabeled as technical render success.

### 13.4 Scene lifecycle state machine

```mermaid
stateDiagram-v2
    [*] --> PLANNED
    PLANNED --> GENERATING: Dependencies and budget ready
    GENERATING --> WAITING_REVIEW: Current assets ingested and checked
    GENERATING --> FAILED: Terminal failure or exhausted budget
    GENERATING --> RECONCILING: Submission outcome uncertain
    RECONCILING --> GENERATING: Original operation recovered
    RECONCILING --> WAITING_REVIEW: Recovered output ingested
    RECONCILING --> FAILED: Outcome reconciled as failed
    WAITING_REVIEW --> APPROVED: Approve exact current revision
    WAITING_REVIEW --> GENERATING: New revision authorized
    APPROVED --> STALE: Referenced plan or style changed
    APPROVED --> GENERATING: Explicit regeneration creates new revision
    FAILED --> GENERATING: New budgeted attempt authorized
    STALE --> GENERATING: Approved repair scope
    PLANNED --> CANCELLED: Cancel before execution
    GENERATING --> CANCEL_REQUESTED: Job cancel
    WAITING_REVIEW --> CANCELLED: No operation in flight
    RECONCILING --> CANCEL_REQUESTED: Cancel but retain liability
    CANCEL_REQUESTED --> CANCELLED: Execution settled or cancel outcome reconciled
```

WAITING_PROVIDER is a task/operation substate of scene GENERATING; separate visual and audio tasks can have different states concurrently. Job aggregation uses current scene/task bindings and makes unresolved provider billing visible even after rendering/delivery. Scene pause is inherited from the job dispatch gate rather than duplicating PAUSED in every scene.

## 14. Reliability, Security and Cost Management

### 14.1 Failure scenarios and recovery

| Scenario | VERIFIED current support/limitation | Proposed recovery/invariant |
|---|---|---|
| User double-click/network create replay | Existing upload complete is idempotent; no active general generation create key [E13] | Unique scoped Idempotency-Key + request hash; same response; conflicting hash 409. |
| DB commits but broker publication lost | After-commit send + eventual recovery [E06, E09] | Transactional outbox retry/confirm; lag alert; no new task/charge on replay. |
| Consumer duplicate or two replicas | Current process runningAttempts and DB claim correlation [E08] | Durable action lease/fence + locked state; duplicate notification cannot submit paid work. |
| Worker crash before/after output upload | In-memory background work; watchdog reruns [E09, E16] | Lease expiry, stable result keys/result manifest adoption; discard stale selection, orphan cleanup. |
| Gateway crash after provider acceptance | No persistent asynchronous operation lifecycle [E08] | Prepared intent/token, vendor-supported recovery; UNKNOWN_SUBMISSION if recovery unavailable; hold liability. |
| Accepted video runs longer than deadline | Current stage timeout creates new attempt [E09] | Known external operation remains under reconciliation; no immediate resubmit; user sees overdue state. |
| Provider 429/outage | Typed errors, cooldown, deferred backoff, platform failover [E09, E24] | Retry-After+jitter; durable timer; account rate gate; no failover of already accepted work; BYOK never silently shifts funding source. |
| Poll HTTP timeout | Current synchronous AI call timeout/retry patterns [E08] | Repeat status read; do not increment paid generation attempt or reserve again. |
| Webhook duplicate/out-of-order/forged | Worker HMAC and Redis completion dedupe [E15] | Vendor verifier; pinned operation + locked monotonic transitions/event identity; terminal fencing. Optional durable event receipt can be added if chosen vendor semantics require more than row transition dedupe. |
| Stale progress callback | Current completion checks correlation; progress controller does not pass correlation to service [E15] | New progress/result includes explicit attempt/fence and monotonic sequence; old attempt cannot revive READY or reduce progress. |
| Partial scene failure | Source TTS resumes successful clips [E08] | Keep unaffected scene assets; fail/pause only downstream dependencies; budgeted retry of failed scene branch. |
| Cancel during provider call | Graceful source-pipeline cancel [E07, E15, E16] | Prevent new work; supported vendor cancel; track accepted liability/download safety; no automatic refund claim. |
| Restart loses in-memory delay | Current reconciler eventually redispatches [E09] | Due-at columns preserve remaining delay; scan/reconcile immediately after startup; no premature retry. |
| Asset deleted/expired | P3D sweep + purged flag/source expiry [E23] | Reachability pins/lifecycle transaction, explicit unavailable result; no implicit paid regeneration. |
| Scene revision races approval/result | Current job lock/ownership pattern [E07, E12] | Expected revision and selected hashes; new revision invalidates prior approval; stale results archived but never selected. |
| Usage/debit completed but task completion lost | AI charge precedes completion and usage logging is best effort [E14] | Unique attempt settlement; atomic generation result+usage+debit; reconcile missing evidence, not double-charge/recompute. |
| Retry budget exhausted | Current attempt caps and safe errors [E09] | FAILED or WAITING_REVIEW with recovery options/cost; no unbounded automatic retry/failover loop. |
| Storage/network unavailable | Internal service typed errors/health checks [E05, E16] | Preserve provider status/results pending ingestion, retry within output expiry; alert before vendor TTL; avoid treating temporary HEAD error as absence. |

Internal callback Redis dedupe is a useful accelerator but its separate check/set and 24-hour TTL are not transactional exactly-once guarantees. Existing completion's terminal-state/job lock helps prevent duplicate render charges; it does not establish durable external submission idempotency or attempt-scoped AI usage. [E14, E15]

### 14.2 Budget and usage model

**VERIFIED:** current payer rules distinguish performed user from charged user, with BYOK affecting credit formula separately. Credit debit is pessimistically locked; preflight affordability is a read and cannot reserve competing jobs' future spend. Current pricing already uses units other than tokens (audio seconds/characters/render seconds), but schema/log naming often says tokens. Generation must formalize units rather than fake a video as a token amount. [E04, E14]

**PROPOSED financial invariants:**

- Available account balance = ledger balance − sum of remaining active/reconciling holds. Capture decreases both ledger balance and remaining hold; release only decreases hold. No debit at reservation time. All balance-changing/reservation decisions lock the payer account.
- Job budget exposure = captured credits + remaining allocated/held liability ≤ authorized maxCredit. At submission, reserve a conservative maximum for that request including permitted retry/repair policy. Unused allocations are available only after confirmed release.
- An attempt settlement has a stable unique key. Confirmed API usage evidence may contain several units; capture sums its approved pricing once and logs each unit without repeated debit.
- Pin payer/cost mode and price snapshot at job creation, with product-approved behavior for membership/billing changes. Prior source jobs keep current rules. An accepted provider operation pins credential/account/model; later key rotation cannot silently lose operation access.
- Vendor spend and TransFlow credit are distinct ledgers. BYOK vendor charges happen outside the platform's account; report estimates/evidence honestly. Credits may include infrastructure margin and are not asserted to equal USD.

Estimate by provider/model/resolution/quality/clip duration/image count, language/text length and expected render output duration, plus a bounded repair allowance. Snapshot effective rate/version/date/currency and estimation confidence. Do not hardcode current prices in orchestration; this investigation did not verify contracted per-account pricing. Provider-specific pricing/procurement is an implementation selection gate.

Per scene report planning allocation, image, video, voice, QC, render share, retries and repairs separately; raw job-wide planning/render costs can remain job-global rather than inventing exact scene allocation. Record actual provider usage/request IDs and invoice-reconciled cost when obtainable. Unknown outcomes hold maximum possible liability and show UNCERTAIN, not zero. If a provider cannot establish a finite maximum fee or reliable charge dimensions, a strict max-spend guarantee cannot be offered for that operation; require a supported bounded model/policy before automated paid use.

Protect both concurrent jobs in the same account and legacy pipeline charges: once reservations are added, **existing `chargeUsage` must respect active held funds**, or legacy jobs could consume generation holds. Conversely, generation capture must use its own hold instead of failing a generic available-balance check that subtracts the same hold twice. This shared-credit change requires focused compatibility/concurrency tests even though generation job tables are additive.

On cancel, release only unsent/uncommitted allocations. Continue settling accepted tasks and uncertain spend. Invoice adjustments/refunds use append-only ledger adjustments with evidence, not edits of old transactions. Explicit regeneration increments budgeted spend, while re-rendering from existing assets incurs only agreed render/infrastructure costs.

### 14.3 Security controls and extensions

| Concern | VERIFIED existing foundation | Proposed generation-specific requirement |
|---|---|---|
| Authentication/session | JWT, HttpOnly refresh cookie, internal service token [E05, E17] | Use same auth flow. Never expose AI service directly to end users. Verify current refresh-revocation behavior from source when changing auth; stale security notes are not proof of gaps. |
| Tenant/project isolation | Service access and job ownership [E12] | Verify every job/scene/task/asset FK association, workspace-project match, and creator ownership for mutations. Async context is server-derived; clients cannot inject user/workspace IDs in internal requests. |
| Provider keys | AES-GCM at rest, resolver decrypt, startup validation [E05, E24] | Short-lived internal context, no DB task/outbox key, no raw HTTP payload logging. Credential version/access rotation policy for accepted jobs; least privilege. |
| Worker callbacks | Raw-body HMAC/timestamp ±300s [E15] | Explicit task attempt/fence/inputHash and replay/monotonic guards; separate secret scope/rotation plan for generation callbacks. |
| Provider webhooks | No verified generation webhook support | Vendor-specific signatures, replay/event IDs, size/rate limits, account correlation; callback URL endpoint must be narrowly exposed by nginx. |
| File access | Signed GET with internal/public storage endpoints [E13] | Authorize asset IDs before signing; generation refs/private bucket; short TTL, avoid URL logs; referential expiry pins. |
| External URLs/SSRF | Provider base URLs are runtime configuration [E11, E24] | Generation downloads/ref fetches allowlist configured vendor/storage hosts, reject private/link-local/metadata IPs and redirect escapes, enforce bytes/time/content limits. Existing checks are not assumed to cover new ingress. |
| Prompts/private data | XML tagging/structured output patterns [E21] | Treat brief/refs/LLM responses as data; version prompts, validate outputs, no tools with mutation privileges. Avoid unnecessary prompt/media logging; agree vendor data/region retention. |
| Safe FFmpeg | argv execution/timeouts/non-root worker [E16, E20] | Allowlisted profiles/filter operations, local approved input files, protocol/path/font allowlists, strict bytes/duration/pixels/disk/CPU caps, no user shell/filter command strings. Sanitize stderr. |
| Content/rights/policies | Source consent/terms and QA controls [E04, E12] | Ratify generation terms/reference licensing/content restrictions; respect provider refusals/watermarks/provenance and uploaded likeness rights; no cloning/lip-sync. Licensed music/SFX proof. |
| Secrets/network | production env references, loopback management ports, internal nginx block [E18, E23] | Keep public surface at frontend/API/storage; restrict render-node access. TLS/private networking or mTLS for cross-host internal traffic; no new publicly reachable worker. |
| Permissions after creation | Existing service checks | Revalidate at approval/download/mutation; cancellation/account settlement continues under server authority when creator loses membership, following ratified policy. Never leave accepted paid tasks unmanaged. |

Compliance/content policy requirements are product/provider integration decisions, not claims of existing moderation machinery. Do not implement a general creative studio or autonomous publishing without scope approval.

### 14.4 Observability and operational targets

**VERIFIED foundation:** logs, Compose rotation/healthchecks, actuator health/info exposure, application platform health probes/audit and AI execution metadata exist. No active OpenTelemetry/Prometheus/Grafana collector stack or distributed trace propagation was established. [E05, E18, E20, E22]

**PROPOSED:** begin with structured logs and metrics exported by existing services, then one collector/host monitoring solution if operations needs justify it. Dashboard views can reuse platform health/usage modules. Avoid adding a monitoring cluster to the VPS.

| Signal | Dimensions/source | Alert/use |
|---|---|---|
| Job/scene/task trace | jobId/sceneRevision/task/attempt/operation IDs, service spans | Explain scene failures without sensitive prompt logging |
| Queue depth and oldest age | generation route, broker | Admission starvation/consumer health; exclude large-cardinality IDs from metric labels |
| Outbox age/failure/returns | event type/route | Lost-route/broker outage; recover committed intents |
| Task due-time lag and lease expiry | task type/status | Stuck scheduler/worker; distinguish intentional human wait |
| Provider request latency/rate/errors/inflight | protocol/model/account grouping | Quota/circuit-breaker policy and outage fallback where safe |
| Video operation pending/unknown age | provider/status; IDs in logs not metric labels | Reconcile before vendor output expiry; alert uncertain submissions |
| Worker CPU/RSS/scratch/headroom | worker/node/profile | Admission/capacity; kill-safe memory/disk protection |
| Render wall time/output seconds/real-time factor | profile/resolution/transition type | Estimate render queues and validate CPU budgets |
| QC failure/repair rate | rules version/subject/severity | Repeated prompt/model problems; capped spend |
| Credit holds/settlement gaps/cost | capability/provider/billing state | Budget violations/uncertain invoices; detect usage without selected outputs |
| API/job progress query latency | endpoint/status | Polling DB efficiency; rate-limit experience |
| Retention/orphans/delete failures | asset type/prefix/status | Disk/paid-output safety and cleanup health |

Proposed initial operational objectives for review: accepted job appears in UI within 5–10s; due polling actions normally dispatched within 10s; committed dispatch intents recover within 60s of broker availability; new worker leases recover within one configured lease window; no duplicate local capture in replay tests; no paid submit above reserved maximum. These are acceptance targets to load-test, not current SLOs. Remote video latency is provider-controlled; show a range rather than guaranteeing completion time.

## 15. Infrastructure and Deployment

### 15.1 What deployment files actually establish

**VERIFIED configuration:** production Compose has PostgreSQL 16, Redis 7 with AOF/password, RabbitMQ 3.13 with a one-hour consumer timeout, SeaweedFS `weed mini` with a persistent data volume, FreeLLMAPI, AI, media worker, Spring and frontend. Persistent named volumes are pgdata, redisdata, seaweedfs-data, rabbitmqdata and freellmapi-data. Frontend and storage bind loopback for host nginx; Python/Spring/DB/broker application traffic stays on the Docker network. Administrative interfaces are loopback/SSH-tunnel-oriented. Healthchecks and `unless-stopped` restart are configured. [E18]

**VERIFIED configured limits, not consumption:** Spring container defaults to 2 GiB, AI to 1536 MiB/2 CPUs, worker to 2560 MiB/3 CPUs with render_max_concurrency=1. Those memory ceilings total about **6 GiB before PostgreSQL/Redis/RabbitMQ/storage/proxy/frontend/host overhead**. Other services have no configured memory ceiling in this file. CPU quota ceilings sum above four CPUs; cpu_shares affect contention but do not establish a hard one-core reservation for API/DB. [E18]

**VERIFIED deployment documentation claim, not fresh measurement:** Deployment_Network records an EC2 c5a.xlarge 4-vCPU/8-GB deployment and a historical diagnosis with 5.6 GB free RAM/mostly idle CPU. User-supplied historical 3–4 GB usage is context only. This investigation did not connect to the VPS, inspect Docker stats, run perf-diagnose, inspect cloud resources or verify DNS/security-group state. [E18]

Docker runtimes differ: default AI Python 3.11, media worker Python 3.12, Java 21, Node 22 build, non-root runtime users. GPU AI Dockerfile installs Torch/Demucs, but production Compose uses the ordinary AI image. No local generation GPU or model server is provisioned. [E20]

CI builds root services and runs Java/Python/frontend suites/security checks; CD builds four app images and invokes VPS deployment through SSH, writes environment secrets from protected CI inputs and waits for Spring health. No verified backup/restore automation, HA database/broker/storage setup or automated rollout rollback was found in these inspected deployment files. Docker restart is not crash-consistent business recovery, backup or high availability. [E20]

### 15.2 Development

**PROPOSED minimal environment:** existing dev Compose infrastructure (PostgreSQL/Redis/RabbitMQ/SeaweedFS), Java/Vite on host, existing AI/worker containers or local Python services. Existing FreeLLMAPI profile optional; provider calls mocked by deterministic fakes for most development. No Temporal/Kafka/Kubernetes/GPU. Use a 2–3 scene, 16–24 second sample with one supported provider clip duration and 720p output.

Start with existing mocked adapter conventions and generated synthetic fixtures. Provider real-call tests remain explicit opt-in with capped spend/credentials managed outside repository. Developers working only on UI can use mocked API contracts without full media services. Minimal nonrender development may fit roughly 3–5 GiB depending on JVM/developer tools; the complete stack plus IDE/rendering is more comfortable at 8–16 GiB. **Estimates only**, not new environment settings.

### 15.3 MVP / constrained deployment

**PROPOSED:** preserve single-VPS Compose and existing nginx/CI pattern. Configure generation feature flag, one Spring instance, one AI service and one media worker; external paid models perform heavy image/video inference. Start with one global FFmpeg-heavy slot and bounded remote scene submissions; use provider polling tasks that release threads after one read.

| Workload | Starting allowance estimate | Notes |
|---|---|---|
| Spring API/orchestrator | 1–1.5 GiB steady working-set budget; container ceiling may remain 2 GiB | Benchmark queue/poll/DB connections and JVM heap/native memory; protect against long text consumers monopolizing generation status handlers |
| PostgreSQL | 0.3–0.7 GiB initial small workload | Tune connections/buffers only after measurement; durable state and indexes matter more than raw polling count |
| RabbitMQ | 0.2–0.5 GiB | Tiny ID messages; no binary payloads; memory alarm/disk-free monitoring |
| Redis | 0.06–0.2 GiB | Bound caches/rate keys; AOF and queue-independent correctness |
| SeaweedFS single-host | 0.15–0.4 GiB initial metadata/load estimate | Large media resides on disk; persistent capacity/throughput are separate from RAM |
| AI gateway | 0.25–0.6 GiB idle/light HTTP; cap near existing 1.5 GiB | Media buffers/FFmpeg STT/VLM burst; generation downloads streamed with byte caps |
| Media worker | 0.1–0.25 GiB idle plus roughly 1–2.5 GiB active render/mix | Depends strongly on decoded frame buffers/resolution/filtergraphs/audio; serialize heavy work |
| Proxy/frontend/host/optional FreeLLMAPI | 0.8–1.5 GiB combined allowance | Proxy footprint/profile unmeasured; FreeLLMAPI optional for generation if native text provider exists |

These independent ranges are **not a measured total**. Their high ends can exceed 8 GiB. Before release, benchmark realistic concurrent source-media and generation activity with OS headroom and configure admission/resources from observed peaks. A historical 3–4 GB steady footprint does not predict FFmpeg bursts. On 4 GB RAM, the full configured stack with rendering is a poor production target; reduce active services for development or use an existing worker image on a separate render host rather than relying on swap/optimistic overcommit. A 4-vCPU/8-GB VPS is plausible for a limited pilot, not a concurrency SLA.

Estimated scratch allowance: 5–15 GiB for short 720p/1080p jobs, higher with decoded/intermediate audio/video or multiple variants. Size admission from input/output/intermediate byte estimates plus minimum free-space floor. Persistent storage planning: at 8 Mb/s, a 24-second video is about 24 MB (decimal) before thumbnails/audio/reference images/retries; 100 such jobs with several versions can consume tens of GB. Codec bitrate, scene variants and retention dominate; collect actual byte metrics and alert early. No provider generation runs locally on the VPS.

### 15.4 Production scaling and boundaries

**PROPOSED incremental production:** separate render nodes first when CPU/disk contention is measured. Use the same worker code/image with worker IDs and durable admission leases, private networking/TLS, per-node capacity and status/cancel routing. Keep lightweight provider adapter API replicas distinct from CPU-heavy media replicas; role-specific image/entrypoint settings can reuse the same application instead of creating new business services.

Spring remains the queue owner. Later separate deployment roles of the same Spring build can consume planning/image/video/audio/QC queues independently and disable unrelated cron/API roles explicitly. This requires task leases, due-scan claims, outbox leases, distributed-safe maintenance and provider/global quotas first. Scaling the existing monolith by simply increasing replicas is unsafe because current stage runningAttempts, scheduled maintenance and upload staging are process/local-host dependent. [E05, E08, E18]

For API replicas, replace local upload staging with storage multipart/shared durable sessions or retain dedicated/sticky upload ownership with an explicitly tested failure model. Existing fixed `container_name` Compose services also need a role/service naming change before replica scaling. New generation reference-image ingress must be designed; existing source-video-only upload is not a general asset-upload capability. Keep PostgreSQL authoritative and private; managed or independently backed-up DB/storage/broker is a production option, not a claim that these resources already exist.

```mermaid
flowchart TB
    B[Browser SPA] --> EDGE[Existing nginx TLS ingress]
    EDGE --> WEB[Frontend and API role]
    EDGE --> STORE[S3-compatible media endpoint]
    subgraph COREHOST[Small deployment: one host; production can separate durable services]
        WEB --> S[Spring generation API and scheduling]
        S --> DB[(PostgreSQL durable state)]
        S --> MQ[RabbitMQ dispatch]
        S --> RC[(Redis cache and rate limits)]
        S --> STORE
        MQ --> SC[Spring consumer roles]
        SC --> AG[Lightweight AI gateway replicas]
    end
    AG --> P[External AI provider infrastructure]
    AG --> STORE
    subgraph RENDERPOOL[Render capacity: same worker image, one or more nodes]
        W1[FFmpeg worker 1: CPU and scratch limits]
        W2[FFmpeg worker 2: optional later]
    end
    SC -->|Private authenticated HTTP and worker binding| W1
    SC --> W2
    W1 -->|Signed callbacks| S
    W2 -->|Signed callbacks| S
    W1 --> STORE
    W2 --> STORE
    DB --> BK[Proposed tested DB and object backups]
    STORE --> BK
```

No Kubernetes is necessary for the pilot or a few independently scaled workers. Ordinary Docker Compose on each host plus explicit networking/routing can work; additional discovery/load balancing becomes justified at fleet scale. Do not label a single-host broker or SeaweedFS mini as HA.

### 15.5 Operations, startup/shutdown and secrets

Existing environment naming is retained where compatible; proposed new knobs include `GENERATION_ENABLED`, maximum scenes/job, active operations/provider/account, poll/deadline intervals, per-workspace admission, render scratch/slots, output retention and repair caps. Credentials remain in existing encrypted provider records/runtime secret handling, not a new plaintext generation `.env` namespace. .env example files describe shape, not actual deployed values.

At startup validate schema/code version and secrets, recover durable due work/leases/outbox, refresh capabilities cheaply and refuse paid dispatch when accounting cannot be read. At shutdown stop new claims, drain short submit calls/results within a grace deadline, preserve timers/accepted operations, and allow media cleanup/lease recovery. Outbox/lease restart tests must cover deployments during provider acceptance and output ingestion.

Production readiness requires encrypted, access-controlled PostgreSQL backup plus object storage backup/replication policy, WAL/PITR if the agreed RPO needs it, versioned render metadata, and an actual restore drill. Define RPO/RTO before claiming availability. Pending provider operations survive a core restart, but a restored database older than paid submissions can reintroduce ambiguity; stable provider tokens/audit evidence/reconciliation procedures address that gap. Keep infrastructure/CLI backups from printing keys or signed URLs.

## 16. Phased Implementation Roadmap

**PROPOSED only. No implementation has started.** Sequence puts the durability/cost foundation before paid video calls. The requested Phase 3 features cannot all be postponed until after a paid MVP: minimal scene attempts, operation persistence, budget enforcement and cancellation boundaries are prerequisites; Phase 3 hardens and broadens them.

### Approval prerequisite — ratify product/design baseline

Confirm scope change from E01, mutation/approval/cost visibility, billing/retention, candidate-provider feasibility and new error-code allocation. Update SRS, System_Architecture, Database_Design, API_Contract and response convention coherently as an authorized later task. Resolve root-doc/migration drift and missing task-split references. Architect reviews this report before any migrations/adapters are written. No estimate of delivery dates is justified without team capacity.

### Phase 1 — Core Infrastructure

| Item | Plan |
|---|---|
| Objective | Add additive generation domain with durable task/operation dispatch and safe finances behind a disabled feature flag. |
| Existing reuse | `common/`, WorkspaceAccessService, ProviderResolverService/CryptoService, CreditService/pricing/usage, MediaStorageService, Rabbit configuration patterns, existing QA/access and CI [E05–E15, E24]. |
| Likely changed files/modules | `credit/service/CreditService.java` and implementation; pricing/usage entities/services; provider capability/validation/util/DTOs; media_asset public registration/retention interface; `application.yaml` proposed knobs; frontend typed contracts later; authoritative docs. Existing pipeline behavior reviewed only where shared credit affects it. |
| New components | `video_generation` aggregate/controller/service, bounded DAG/readiness logic, task leases, ProviderOperationService, due scanner, outbox relay, generation internal callback verifier. |
| Database changes | Seven tables in §11; compatible asset/usage/credit/QA/provider columns/checks/indexes; migration versions chosen after live baseline validation. |
| API changes | Estimate/create/get/progress/cancel/pause/resume contracts; internal task/lease/result contracts; capability metadata extension. |
| Infrastructure | Same services; generation exchange/queues/DLQ/confirm settings, bounded listeners, feature flag; no new engine. |
| Dependencies | Product/architect ratification; provider-account/idempotency capability review; migration baseline. |
| Risks | Shared ledger behavior, deadlock order, outbox DB/broker gap, scene binding semantics, documentation drift. |
| Testing strategy | State transition/dependency/acyclicity tests; real PostgreSQL concurrency/constraint tests; broker publish-loss/redelivery tests; account holds vs simultaneous generation and legacy debits; RBAC and cross-tenant IDs. Existing source-media tests stay green. |
| Acceptance criteria | Fake-provider jobs survive restarts; exactly one local settlement on duplicates; no submit after cancel/budget exhaustion; due times/outbox recover; old media APIs/localization/summary unchanged; feature can be disabled safely. |

### Phase 2 — Minimum Viable Video Pipeline

| Item | Plan |
|---|---|
| Objective | Produce one 2–3 scene, short 720p MP4 from a brief with narration and sidecar captions. |
| Existing reuse | LLM gateway/JSON/prompts/pacing, TTS/voice catalogue, VLM optional review, S3, worker probe/FFmpeg/mix/validation, React media components. |
| Likely changed files/modules | `backend-ai/app/services/protocol/adapter.py`, `registry.py`, `types.py`, `schemas/contract.py`; new generation schemas/API/prompts; Spring generation task handlers/provider resolution; worker render support added through new timeline API; frontend router/types/api/hooks and scene pages. |
| New components | One selected image adapter, one selected video adapter, creative/script/storyboard prompt functions, style pack, immutable timeline compiler/renderer, generation UI/output package. |
| Database changes | Use Phase 1 schema; seed approved generation pricing/capability metadata only after selection. No separate Agent/Character/RenderVersion tables. |
| API changes | Scene list/assets/approval/regeneration skeleton, delivery/cost endpoints; basic timeline/render command; strict revision contracts. |
| Infrastructure | Same containers; short video status actions, owned output ingress and temp disk quotas; one render slot. |
| Dependencies | Phase 1 accepted; paid integration capability tests/credit rates/account gates; media reference consent and native audio policy. |
| Risks | Provider unsupported durations/ratios/access, narration overflow, reference fidelity, output expiry, scene/video costs. |
| Testing strategy | Fake provider end-to-end plus explicitly opt-in capped real provider smoke; actual small FFmpeg render/ffprobe fixture tests; JSON cross-language contract tests; frontend create/review/export flow. |
| Acceptance criteria | Brief → plan/script/scenes → refs/images/videos/audio → manifest/render/QC → signed output; persisted operation ID and usage; desktop/mobile progress after refresh; no local generation GPU or new composition service. |

### Phase 3 — Reliable Scene Processing

| Item | Plan |
|---|---|
| Objective | Prove recovery, independent scene attempts, budget settlement, fair concurrency, cancellation and targeted regeneration under faults. |
| Existing reuse | Recovery/watchdog error taxonomy, TTS resume fingerprint pattern, QA/checkpoint ownership and account locks; do not apply old resubmit-on-timeout blindly. |
| Likely changed files/modules | Generation workflow/ProviderOperationService/outbox/scanners; credit reservations/usage capture; media worker admission/heartbeat/result manifest; generation UI revision/progress/cost display; existing retention integration. |
| New components | Unknown-submission reconciliation UI/admin action, attempt-scoped cost projection, slot admission, deterministic result adoption, orphan/lifecycle sweep. |
| Database changes | Phase 1 fields/indexes tuned using actual volume; optional provider event receipt table only if chosen webhook semantics require durable independent event history. |
| API changes | Complete scene regeneration/cancel/pause/resume, revision/precondition errors, reconciliation/cost visibility; optional verified webhooks. |
| Infrastructure | Queue/fairness and provider-account limits, callback access/worker binding, crash/redeploy fault harness; no extra orchestrator. |
| Dependencies | Stable Phase 2 contracts; measured provider/broker/storage behavior; financial reconciliation policy. |
| Risks | Ambiguous external charges, lease heartbeat loss, mixed legacy/generation account spend, cancel-to-provider semantics, old approval reuse. |
| Testing strategy | Kill core/gateway/worker at each boundary including accepted-before-ID-save and uploaded-before-callback; duplicate/out-of-order events; broker/storage/provider outages; retries/429/deadlines; two consumers same task; simultaneous approval/regeneration; retention racing active render. |
| Acceptance criteria | Unaffected scenes reused; no duplicate selected result/debit; no automatic paid resubmit for unknown operation; restart preserves timers/holds; cancellation halts new spend; bounded retries; expired asset/failed scene has explicit recovery UX. |

### Phase 4 — Advanced Video Workflow

| Item | Plan |
|---|---|
| Objective | Improve consistency, scene repair, measured audio alignment, reusable style/character references, timeline editing and output variants. |
| Existing reuse | VLM sampling/cost cap, narrative/pacing helpers, subtitle styles/presets, audio MixPlan, frame extraction, QA overrides. |
| Likely changed files/modules | Generation reference/script/storyboard/QC services, optional timing adapter methods, timeline renderer/compiler, generalized QA services/UI; preset JSON namespace and output variant components. |
| New components | Reference-pack review/reuse, visual continuity checks, capped automatic repair coordinator, validated audio/timeline edit operations, transition compiler, optional character library only if separately approved. |
| Database changes | Primarily JSON schema/version evolution and indexes; add CharacterLibrary only if cross-job reusable-character lifecycle/access is ratified, not by default. |
| API changes | Reference-pack approval/reuse, timeline revision edits/output variants, generalized QA issues/overrides and repair proposal acceptance. |
| Infrastructure | Same topology; greater decoding/render cost requires capacity/admission measurements; paid probes still gated. |
| Dependencies | Phase 3 reliability accepted; quality metrics/product thresholds; music/SFX/reference licenses and repair budget policy. |
| Risks | Unreliable identity/brand continuity, subjective QC, cascading ref changes, render nondeterminism, disproportionate repair spend. |
| Testing strategy | Golden timeline/media fixtures for aspect/transition/subtitle/audio timing, human-reviewed provider sample set, VLM false-positive/false-negative analysis, revision invalidation and exact asset reuse; enforce max QC rounds. |
| Acceptance criteria | Changing scene/video does not rebuy unaffected audio/visual assets; audio edits re-render only; supported output ratios; evidence-based bounded repair; approval binds current assets; no promise of guaranteed character fidelity. |

### Phase 5 — Production Readiness

| Item | Plan |
|---|---|
| Objective | Validate load/cost/security/restore boundaries and scale processing independently where measurements justify it. |
| Existing reuse | Compose/CD/nginx/fail2ban/security CI, platform health/usage/audit, non-root worker images and existing env/secret handling. |
| Likely changed files/modules | Deployment role flags/routing, worker images/config/admission, Spring shared maintenance and upload staging for replicas, instrumentation/config; CI integration/fault suites and runbooks; secret redaction paths. |
| New components | Minimal metrics/alerts, backup/restore automation/runbook, role-specific worker/core deployments and capacity reports; capability/pricing validation jobs without automatic paid generation. |
| Database changes | Online index/partition/retention tuning only when actual growth warrants; credential-version metadata if required; no speculative general event store. |
| API changes | Operational reconciliation/read views and clear user errors; optional SSE only after polling metrics justify it. |
| Infrastructure | Optional separate render host first; HA/managed DB/object/broker according to SLA; private/TLS traffic, independent limits; no Kubernetes requirement. |
| Dependencies | Phases 1–3 at minimum; measured peaks/traffic; agreed SLA/RPO/RTO and operations ownership. |
| Risks | Single-host failure, undefined provider billing, storage exhaustion, gateway buffers, shared cron/upload state, external task loss after stale backup restore. |
| Testing strategy | Full regression, PostgreSQL+Rabbit integration, soak/mixed-workload peak tests, security/SSRF/media validation, credential rotation, render-node loss/drain, actual DB/object restore drill, migration compatibility/rollback-disable rehearsal. |
| Acceptance criteria | Resource headroom measured under agreed concurrency; alerting catches stuck/outbox/unknown/expiry cases; restored jobs reconcile; no cross-tenant leaks; provider spend bounded as contractually possible; owner/runbooks exist; all required regression suites pass. |

### 16.1 Dependency-ordered backlog

| Order | Backlog item | Depends on | Completion evidence |
|---|---|---|---|
| B00 | Scope/ownership/budget/terms/retention/QA acceptance and error-code ADR ratification | Architect/product review | Approved authoritative design amendment |
| B01 | Verify root/live migration history and current deployment facts safely | B00 | Baseline checklist; no guessed migration versions/resources |
| B02 | Validate one image/video account/model/protocol, pricing maxima and idempotency/recovery semantics | B00 | Official contract links + later capped smoke evidence; unknowns explicit |
| B03 | Generation tables/relationships/status DTOs and job-access service | B01 | Constraints + tenant/RBAC tests |
| B04 | Credit holds/unit pricing/unique capture and usage logging across existing/generation jobs | B02, B03 | Concurrent mixed-spend/duplicate settlement tests |
| B05 | Task compiler/dependency bindings/attempt leases/revision fencing | B03 | DAG/attempt/race tests |
| B06 | Outbox relay/confirms/DLQ and durable due scanners/admission | B05 | Lost-publication/restart/fairness tests |
| B07 | Persistent provider operations, short submit/read/cancel and ambiguity reconciliation | B02, B04, B06 | Acceptance-crash recovery without automatic duplicate |
| B08 | Generation asset registration/immutable versions/pins/owned ingress | B03, B07 | Upload-before-commit/expiry/SSRF checks and orphan recovery |
| B09 | Creative/script/storyboard prompts and frozen style pack | B05, B04 | Validated duration/language/model-feasible output fixtures |
| B10 | Selected IMAGE/VIDEO adapters + TTS reuse and timing | B07–B09 | Provider wire contracts + opt-in capped smoke |
| B11 | Timeline compiler + existing-worker multi-clip rendering/technical QC | B08, B10 | 2–3 scene rendered fixture with probe/hash/sidecars |
| B12 | SPA brief/scene/job polling/approval/delivery/cost/mobile cards | Stable API B03–B11 | Refresh/network retry/role/revision UI flows |
| B13 | Targeted regeneration/cancel/pause/resume and mixed-failure integration | B07–B12 | Core/gateway/worker fault matrix |
| B14 | Generalized QA/continuity/repair/timeline edits/output variants | B13 | Capped repair, approved asset reuse and timing quality evidence |
| B15 | Observability/retention/backup/restore and deployment hardening | B06–B13 | Operational drill + mixed-load headroom |
| B16 | Independent render nodes/core roles and cluster-safe maintenance/uploads | B15 + measured scale need | Multi-instance fault/concurrency tests; no process-local correctness dependency |

B08 retention protections, B04 reservations, B06 durable dispatch and B07 uncertainty handling are release prerequisites, not optional polish. UI/API work can proceed from reviewed contracts in parallel within future authorized engineering work; this analysis made no such changes.

### 16.2 Test reuse and required verification

Existing suites worth extending: `backend-main/src/test/java/com/app/modules/media_job/pipeline/MediaStageRecoveryServiceTest.java`, `MediaStageResilienceTest.java`, `MediaPipelineDispatcherQaGateTest.java`, callback/ownership tests, and `modules/credit/CreditServiceTest.java`; `backend-ai/tests/test_protocol_adapters.py`, `test_provider_http_error_contract.py`, `test_generated_asset_cache.py`, `test_script_duration_fit.py`, `test_visual_understanding.py`; worker `test_render.py`, `test_render_validation.py`, `test_output_aspect.py`, `test_callback_contract.py`, `test_generative_compose.py`; frontend media/voice/review/upload/auth tests. [E20]

Add generation-specific tests rather than modifying old fixtures to pretend source jobs are creative jobs. Real PostgreSQL tests are needed for `SKIP LOCKED`, unique partial indexes, JSONB, locks and financial concurrency; existing H2 dependency alone cannot prove PostgreSQL behavior. Broker/HTTP provider fakes permit paid-boundary failure injection. FFmpeg fixtures should validate observable media duration/streams/timing, not mirror compiler internals.

After implementation authorization, repository-required commands are `./mvnw clean compile` plus relevant Java tests, `python -m pytest` in both Python services, and `npm run build`/frontend tests. No commands in this paragraph were executed for this planning task. No test-pass claim is made.

## 17. Technical Risks and Tradeoffs

| Risk/tradeoff | Severity | Mitigation and residual uncertainty |
|---|---|---|
| Creative generation conflicts with current approved MVP | Blocking product decision | Explicit SRS/architecture amendment before implementation; keep text/TM/voice-clone/lip-sync excluded. |
| Custom DAG scheduler versus Temporal | High engineering ownership | Bound task types/graph, version definitions, own fault/concurrency tests and runbooks. Reconsider Temporal if scheduler complexity dominates product work. |
| Extra generation aggregate rather than expanding MediaJob | Moderate code duplication risk | Reuse platform services/worker primitives/public QA policy. Avoid fake sources/rewriting fixed source pipeline. Extract pure helpers only when actually shared. |
| Paid provider acceptance ambiguity | Critical cost risk | Verified vendor tokens/history when available; pinned operations/holds; unknown state and manual resolution. No universal exactly-once claim. |
| Financial reservations affect old jobs | Critical regression risk | Shared CreditService updates respect holds; mixed existing/generation concurrency tests and transaction order review. |
| Provider key/model/account replacement | High | Freeze accepted operation identity/model. Separate fallback before submission from reconciliation after acceptance. Verify rotated credential access. |
| Character/style fidelity and QC subjectivity | High product risk | Reference pack/human approval/evidence-based checks; budgeted repair, pilot evaluation. No guaranteed continuity across arbitrary models. |
| Provider language/region/aspect/duration policies | High feasibility risk | Validate selected account/model metadata at quote/create; reject unsupported requests; avoid hardcoded examples becoming model promises. |
| Single-host RAM/CPU/disk contention | High operations risk | One heavy slot/shared admission, streamed transfers and retained peak data; remote render capacity first when needed. Config ceilings do not prove 8 GB is enough. |
| Current age-based retention/cache semantics | Critical paid-asset risk | Generation prefix protection plus authoritative lifecycle service; manifest pins, cleanup race tests and output expiry alerts. |
| Outbox/lease/timer implementation defects | High | Confirm/return handling, redelivery idempotency, monotonic fences, DB due checks and failure injection. |
| Process-local upload/cancel/cron state limits replicas | High scale risk | Explicit worker binding, distributed claims, multipart/shared upload sessions before API replicas. |
| Generated input SSRF/malicious media | High security risk | Controlled vendor ingress, redirect/IP checks, byte/pixel/time caps, worker isolation and argv compiler. |
| Metadata/schema/document drift | Moderate migration risk | Verify real Flyway history and baseline, reconcile documentation and missing references before new migration numbers. |
| Reproducible render versus identical AI assets | Moderate expectation risk | Immutable asset selection and build/profile hashes; seeded model output not assumed deterministic; exact bytes depend on tested rendering stack. |
| External provider dependency/outages | High | Durable wait/read retry and finite deadline; authenticated historical deliverables usable; no unsupported cross-provider automatic recovery. |
| Monitoring/backup guarantees absent | High | Operations owner, measured SLO, backups/restore drills and reconciliation after restore. |

**INFERRED design boundary:** maximizing reuse means reusing working services and primitives, not forcing new source-free business semantics into every old recipe. Seven tables and one module are more schema than a toy queue, but less infrastructure and migration risk than a new standalone application. The bounded DAG is still meaningful engineering work; it is not “RabbitMQ already solves this.”

## 18. Architecture Decision Records

All decisions are **PROPOSED / pending architect ratification**.

| ADR | Decision | Repository rationale | Alternatives/tradeoff | Revisit trigger |
|---|---|---|---|---|
| ADR-AV-01 Scope | Plan generation as explicit extension; implement only after authoritative scope amendment | AGENTS/SRS exclude it [E01] | Silent restoration of historical creative studio rejected | Approved new SRS/product scope |
| ADR-AV-02 Domain boundary | Add `video_generation` aggregate/module; retain current MediaJob recipes | Mandatory source + two recipes + eight stages [E04, E19] | Expanding old schema risks source functionality; separate application wastes platform reuse | A reviewed generic workflow convergence with migration need |
| ADR-AV-03 Orchestration | PostgreSQL bounded DAG + RabbitMQ dispatch/outbox/durable due times | Current DB/broker/consumer ownership [E06–E09] | Temporal capable but adds model/operations; Redis/Kafka not needed | Broad reusable workflows, scheduler complexity/ops failures exceed team capacity |
| ADR-AV-04 Queue/DB owner | Spring alone consumes queues and writes DB | Current invariant and source implementation [E01, E06] | Python Celery workers would change ownership and business transaction boundaries | Explicit architecture amendment with clear SoT/credit ownership |
| ADR-AV-05 Provider async | Stateless submit/status/cancel; durable operation in Spring; polling first | Current stateless gateway, documented candidate operation lifecycle [E10, E11] | Long sleeping handlers waste capacity; unverified webhooks cannot be assumed | Verified signed provider events improve latency/limits |
| ADR-AV-06 Financial correctness | Reuse ledger, add holds/attempt settlement and unit-aware usage | Existing account locks/payer/pricing [E14] | Separate vendor-money ledger plus duplicate CreditAccount rejected | Finance requirements need independent invoice reconciliation product |
| ADR-AV-07 Asset versioning | Existing SeaweedFS with immutable application asset versions | Compose/storage SDK already S3-compatible [E13, E18] | New blob vendor/bucket versioning dependency unnecessary | Measured durability/capacity/SLA requires replicated/managed storage |
| ADR-AV-08 Rendering | Extend existing FFmpeg worker with timeline contract | Source render/mix/probe/QC primitives [E16] | New Remotion/Composition Worker adds excluded scope and resources | Product needs complex animation/templates not expressible safely in current renderer |
| ADR-AV-09 Agents | Structured stateless prompt pipeline plus deterministic control | Existing planner/writer/registry, no active tool-agent loop [E11, E21] | Six agent services/autonomous tool loops add unreliable control/spend | Validated planning task needs bounded tool use with explicit controls |
| ADR-AV-10 Progress | Reuse authenticated polling/ETags; no WebSocket MVP | Existing five-second queries and source design [E17] | SSE improves latency but adds stream replay/auth/scale work | Measured viewer load/latency or collaboration requirements |
| ADR-AV-11 Deployment | Current Compose/VPS pilot; separate heavy workers before cluster platform | Actual root deploy/resource configuration [E18, E20] | Kubernetes has no current operational requirement | Multi-node fleet operations justify orchestrator ownership/cost |
| ADR-AV-12 Recovery guarantees | Never promise external exactly-once; reconcile unknown paid outcome | Current post-charge completion boundary [E14]; candidate recovery unknown | Blind retry cheaper to implement but risks double spend | Chosen vendor proves durable idempotency/lookup with tested guarantees |

## 19. Open Questions Requiring Product Decisions

These are review questions, **not requests to start implementation or proposed hidden defaults**. Proposed defaults in earlier sections remain unratified.

| Priority | Decision required | Suggested starting option and architectural effect |
|---|---|---|
| P0 | Does the product explicitly add AI creative generation despite current exclusions? | Separate generation feature in existing workspace; amend SRS/architecture/API/schema together. No revival of TM/text/voice cloning/lip-sync. |
| P0 | First use case and acceptable output quality? | Short narrated explainer with 2–3 scenes, CUT transitions, supported clip length/720p; identify pilot quality rubric. |
| P0 | Provider account/region/model and pricing access? | Validate one image/video vendor and one existing speech path; shortlist OpenAI image + Runway video, Google alternatives. This investigation did not establish real access/quotes. |
| P0 | Hard credit budget versus vendor spend guarantee, including BYOK? | Hard platform-credit reservations; disclose vendor uncertainty and prohibit models without finite maximum exposure for strict spend mode. Define taxes/FX/margin/rates. |
| P0 | What happens after an unknown paid submission? | Pause automatic resubmission, hold possible liability and reconcile; define staff escalation deadline and who may approve duplicate-risk retry. |
| P0 | Who pays/controls spend when workspace billing or membership changes mid-job? | Freeze payer/cost mode/price at creation, retain server reconciliation after access loss; product/finance must ratify. |
| P0 | Scene/reference/script approval gates in MANUAL/AUTO? | Manual review references/scenes before expensive finalization; auto only with clear QC/budget policy. Define whether video submission waits for image approval. |
| P0 | Mutation rights beyond current QA/checkpoint ownership? | Lead any job; assigned Member own job; Client read-only. Decide shared edits/cancel/financial visibility explicitly. |
| P0 | Generated/reference/output rights and terms? | New generation terms/version and authorized-reference metadata; supplied licensed music/SFX; no automatic rights assumption. |
| P0 | Retention window, historical versions and re-render guarantee? | Paid selected assets kept through stated expiry; rejected attempts shorter; financial evidence separate. Existing three-day sweep unsuitable without lifecycle change. |
| P1 | Native video audio versus TTS? | Default muted native video audio with separately chosen narration/music; optional native-audio mode needs script/subtitle/QC and pricing rules. |
| P1 | Narration mismatch policy? | Bounded small tempo change/silence pad; explicit rewrite/clip alteration approval; never silent speech truncation. |
| P1 | Character/style consistency target and repair cap? | Approved reference pack, human review; limited automatic repair plus per-job maximum cost. Cross-job character library deferred. |
| P1 | Generalized QA thresholds/non-overridable failures? | Technical decode/stream/timing/security failures block; aesthetic review override audited with reason/current revision. |
| P1 | Duration/size/aspect limits for generated media? | Keep pilot short and within current asset limits; formalize separate generated-output limits before relaxing table-wide CHECKs. |
| P1 | Localization/summarization of generated outputs? | MVP users can use existing download/upload/consent path. Later add explicit authorized import-as-source linkage with retained provenance and source limits/consent; current source-only/parent-root checks prohibit pretending a generated asset is already a valid source. |
| P1 | Delivery versus external social publishing? | Authenticated in-app preview/download only first. Social integrations require separate requirements and OAuth/platform API review. |
| P1 | Concurrency/SLA/RPO/RTO and operations owner? | Pilot one render/global plus bounded remote jobs; determine metrics and restore targets before production/HA claims. |
| P1 | Mobile scope and collaboration? | Responsive create/status/scene approval; advanced timeline desktop first. Live collaboration could justify WebSocket later. |
| P1 | Provider prompt/media data residency and retention? | Account-specific vendor policy review and configurable routing; no assumed zero-retention guarantee. |

Further technical evidence needed before implementation: deployed Git/image revision, live Flyway history/table sizes, actual existing test results, broker confirm/persistence policies, SeaweedFS lifecycle/versioning/backup behavior, runtime credential formats, provider task recovery/webhook/cancel semantics, expected request/scene count, mixed-workload memory/scratch measurements and secret-rotation strategy. No credentials should be exposed while collecting those facts.

## 20. Final Recommendation

Evolve TransFlow incrementally. Keep Spring as the business/database/queue owner; reuse PostgreSQL, RabbitMQ, Redis, SeaweedFS, the AI adapter/prompts/speech/vision layer, the existing FFmpeg worker and the SPA's auth/review/polling components. Add a source-free generation module with a bounded versioned task DAG, immutable scene attempts/assets, durable operation IDs/timers, transactional outbox dispatch and budget reservations/unique settlements. Use structured LLM functions rather than autonomous agent services, and start with one validated image/video provider pair.

The release-critical gaps are **provider submission ambiguity, reserved-budget enforcement, scene/revision fencing, durable dispatch/timers and retention protection**. Build and fault-test these before paid automated video generation. Existing localization/summarization API behavior stays compatible; shared credit/QA/provider changes require synchronized documentation and regression verification.

The current repository can support this evolution without a new application, mandatory GPU, Temporal/Kafka/Redis queue stack, Remotion service or Kubernetes. A constrained VPS pilot is credible only after measured peak resource/admission validation; independently scale the existing render worker first when required.

**Stop point:** this report is ready for architect/product review. Current SRS exclusions remain in force. No implementation, schema migration, dependency installation, deployment or source refactor is authorized or performed by this planning document.
