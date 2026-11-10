# Rà soát kế hoạch AI Video Generation và gợi ý xử lý P0–P4

> Ngày rà soát: **2026-10-12** · Checkout: `0c64162` và working tree hiện tại.
> Trạng thái: **ĐỀ XUẤT — chưa phải quyết định nghiệp vụ hoặc thiết kế đã phê duyệt**.
> Phạm vi lượt này: đọc tài liệu và code để đánh giá plan; chỉ tạo file Markdown này. Không triển khai tính năng, gọi provider trả phí, chạy test/build, migration hoặc thay đổi dịch vụ.

## 1. Kết luận

**Plan đã đủ rộng và có chiều sâu để review kiến trúc, nhưng chưa đủ để bắt đầu triển khai toàn bộ tính năng hoặc mở MVP trả phí.** Checklist P0–P4 của yêu cầu bao phủ các nhóm công việc chính. Phần còn thiếu chủ yếu là quyết định đã chốt, hợp đồng triển khai cụ thể, bằng chứng kiểm chứng và điều kiện nghiệm thu từng bước.

File kế hoạch thực tế là [ai-video-workflow-architecture.md](ai-video-workflow-architecture.md) trong `docs/plans/`, không phải `docs/plan/`. File này đã có workflow S0–S11, bảy bảng đề xuất, outbox, scheduler, provider operations, reservation, storage lifecycle, API, timeline, recovery, ADR và backlog B00–B16. Không cần viết lại toàn bộ kiến trúc.

Các việc quan trọng nhất:

1. **Chốt việc bổ sung AI Video Generation vào phạm vi mới.** [System Architecture §2](../System_Architecture.md) và [API Contract phần mở đầu](../API_Contract.md) vẫn loại Creative Production; [AGENTS.md §2.2](../../AGENTS.md) loại cả Image/Video Gen. Plan mới cũng ghi rõ chỉ là đề xuất. Việc tạo báo cáo này không tự sửa các quyết định đó.
2. **Hoàn thiện P0 thành bộ quyết định và bằng chứng có thể kiểm tra.** Đặc biệt là MANUAL/AUTO, checkpoint trước video trả phí, model/account thực tế, payer, giá, retention và xử lý submission chưa biết kết quả.
3. **Làm nền tảng chống mất trạng thái và chi phí trước đường chạy trả phí.** Cancel tối thiểu, concurrency tối thiểu, recovery, fault tests và cảnh báo cơ bản phải đi cùng P1/P2; P3 mở rộng và kiểm chứng sâu hơn.
4. **Tham khảo creative cũ có chọn lọc.** Tái sử dụng ý tưởng, fixture và thành phần phù hợp; không phục hồi nguyên hệ thống Remotion, bảng `production_*`, role Admin/PM hay retry/fallback cũ.

Không đánh dấu hoàn thành các checkbox chỉ vì nội dung đã được mô tả trong plan. “Đã đề cập”, “đã chốt thiết kế” và “đã chạy đạt nghiệm thu” là ba mức khác nhau.

## 2. Nguồn đối chiếu và giới hạn bằng chứng

| Mã | Nguồn đã đối chiếu | Giá trị sử dụng |
|---|---|---|
| R1 | [Plan hiện tại](ai-video-workflow-architecture.md), nhất là §7–§14, §16, §18–§19 | Thiết kế đề xuất và các câu hỏi chưa chốt; không phải khả năng đã triển khai. |
| R2 | [SRS](../SRS.md), [System Architecture](../System_Architecture.md), [Database Design](../Database_Design.md), [API Contract](../API_Contract.md), [response convention](../api-response-convention.md), [AGENTS](../../AGENTS.md) | Baseline nghiệp vụ, module boundary, RBAC, lock, API và các miền bị loại. |
| R3 | Creative cũ: [21 overview](../../transflow_origin/docs/21-creative-production-overview.md), [22 architecture](../../transflow_origin/docs/22-creative-production-architecture.md), [24 schema](../../transflow_origin/docs/24-production-jobs-db-schema.md), [30 decisions](../../transflow_origin/docs/30-creative-decisions.md) | Bài học domain tách riêng, DAG, artifact và quyết định lịch sử. Trạng thái CONFIRMED chỉ thuộc bản origin. |
| R4 | [25 provider registry](../../transflow_origin/docs/25-tool-provider-registry.md), [26 assets/rights](../../transflow_origin/docs/26-research-assets-rights.md), [27 composition](../../transflow_origin/docs/27-composition-rendering.md), [28 governance](../../transflow_origin/docs/28-budget-approval-governance.md), [29 API](../../transflow_origin/docs/29-creative-api-contract.md) | Pricing gate, reserve/reconcile, rights, idempotency và contract render/approval để tham khảo. |
| R5 | [31 task breakdown](../../transflow_origin/docs/31-creative-task-breakdown.md), [32 UI](../../transflow_origin/docs/32-creative-ui-plan.md), [33 tests](../../transflow_origin/docs/33-creative-test-plan.md) | Cách chia milestone có demo, AC và regression; không chuyển nguyên các tiêu chí Text/Remotion sang bản hiện tại. |
| R6 | Code origin: [ProductionDagService](../../transflow_origin/backend-main/src/main/java/com/app/service/production/ProductionDagService.java), [VisualGenerationService](../../transflow_origin/backend-main/src/main/java/com/app/service/production/VisualGenerationService.java), [RealImageGenClient](../../transflow_origin/backend-main/src/main/java/com/app/service/production/RealImageGenClient.java), [publisher](../../transflow_origin/backend-main/src/main/java/com/app/messaging/ProductionStageMessagePublisher.java), [creative API frontend](../../transflow_origin/frontend/src/api/creative.ts) | Xác minh hình dạng code và các giới hạn tái sử dụng; chưa chạy lại các test của origin. |
| R7 | Root: [migrations](../../backend-main/src/main/resources/db/migration/), [application.yaml](../../backend-main/src/main/resources/application.yaml), [retention sweeper](../../backend-main/src/main/java/com/app/modules/media_job/maintenance/MediaRetentionSweeper.java), [CreditService](../../backend-main/src/main/java/com/app/modules/credit/service/CreditService.java), [V1 schema](../../backend-main/src/main/resources/db/migration/V1__init_tables.sql) | Bằng chứng nguồn hiện tại về Flyway, retention, interface credit và ràng buộc QA. Không chứng minh trạng thái DB/VPS đang chạy. |

Không xác minh lại giá, quota, model hay chính sách provider ngoài repository trong lượt này. Mọi thông tin nhà cung cấp trong plan/origin cần được kiểm chứng tại P0.4 bằng tài liệu chính thức và account dự kiến sử dụng; không lấy seed giá hoặc báo cáo mock làm báo giá thực tế.

`transflow_origin/` đang bị ignore trong [.gitignore](../../.gitignore). Các liên kết origin hữu ích ở máy hiện tại nhưng không tự có trên checkout của đồng đội. Khi chốt ADR, đưa phần quyết định và bằng chứng cần thiết vào `docs/`, để thiết kế mới không phụ thuộc thư mục lịch sử bị ignore.

## 3. Đối chiếu creative origin: lấy gì và tránh mang sang gì

| Thành phần origin | Có thể tận dụng | Điều chỉnh cho AI Video Generation hiện tại |
|---|---|---|
| Domain `ProductionJob` tách `MediaJob` — R3 | Tách source-free generation khỏi localization/summarization. | Giữ đề xuất `com.app.modules.video_generation`; không tạo source video giả hoặc mở rộng recipe cũ để chứa generation. |
| `ProductionDagService` — R6 | Ý tưởng fan-out scene, join `ALL_REQUIRED`, dispatch khi dependency sẵn sàng. | Code cũ có nhánh xóa/recreate child khi số scene đổi. Thiết kế mới cần giữ lịch sử attempt, revision và binding; không copy nhánh xóa dữ liệu đó. |
| Artifact supersede — R3/R4 | Bản đang được duyệt không bị mất khi bản mới bị reject; downstream bị stale khi input thay đổi. | Tách rõ bản đang thử, bản được chọn và bản đã duyệt. Approval phải gắn exact revision/hash; kết quả cũ không trở thành kết quả hiện hành. |
| Budget/governance — R4 | Giá phải có trước paid call; reserve → execute → reconcile; giữ reserve khi usage chưa rõ. | Origin thiên về USD/job và BYOK-only. Bản mới cần tích hợp `CreditService`, platform/BYOK, payer snapshot và held funds của cả pipeline cũ. Không dựng ledger song song chỉ để giống origin. |
| `ProductionStageMessagePublisher` — R6 | Tách queue và thông điệp theo domain. | Publisher được đọc vẫn dùng `afterCommit` rồi `convertAndSend`; đây không phải transactional outbox. Không dùng nó làm bằng chứng P1.4 đã giải quyết DB/broker gap. |
| `VisualGenerationService` / `RealImageGenClient` — R6 | Prompt/scene, checksum, provenance, phân biệt synthetic/degraded và cache bytes. | Code có Java gọi Image HTTP trực tiếp và HTTP lỗi có thể chuyển sang ảnh local degraded. Bản mới đặt adapter trong AI Gateway và giữ ambiguity/chi phí; không coi degraded thành thành công provider thực. |
| Image/video capability trong origin | Có enum/config, pricing và điểm nối visual generation để tham khảo. | Nhánh được đọc chủ yếu tạo PNG qua image client. [Báo cáo ImageGen cũ §0](../../transflow_origin/docs/104-real-imagegen-validation.md) cũng ghi Video Gen chưa implement và có mock/fallback. Chưa đủ bằng chứng cho submit/status/cancel/ingest video thật. |
| Remotion/Composition Worker — R3/R4 | Manifest version, allowlist, giới hạn tài nguyên, callback và kiểm tra output. | Không phục hồi service thứ năm cho MVP FFmpeg. CompositionSpec/template animation không tương đương multi-clip timeline cần ở P2.6. |
| Frontend creative — R5/R6 | Wizard, storyboard, board, activity, cost, preview/export; mẫu UI và bài kiểm thử. | API path, enum, workflow mode và quyền cũ khác. Viết typed API mới; chỉ chuyển thành phần sau khi bỏ giả định `ProductionJob`, Admin/PM, GUIDED/QUICK, USD và Remotion. |
| Test plan — R5 | Fault cases cost unknown, duplicate callbacks, live asset/quality gate và regression shared infra. | Thay Text regression bằng localization/summarization/batch hiện tại; thêm crash tại paid submit, lease/fence, storage-before-DB và PostgreSQL thực. |

Hai khác biệt nghiệp vụ không được ánh xạ ngầm:

- `GUIDED_TEAM`/`QUICK_CREATOR` của origin không tự bằng `MANUAL`/`AUTO`. Phải chốt checkpoint và quyền chi tiền ở P0.1.
- Admin/PM/Creator và quyền `BLOCK_COMPOSE`/`BLOCK_EXPORT` của origin không tự trở thành quyền hay action mới. Baseline hiện tại dùng LEAD/MEMBER/CLIENT và `BLOCK_APPROVAL`, `BLOCK_PUBLISH`, `BLOCK_RENDER`.

## 4. Các khoảng trống cần xử lý trước implementation

### G01 — Scope và tiêu chí MVP còn ở mức đề xuất

Plan §19 đã liệt kê các câu hỏi đúng, nhưng chưa có decision record đã chốt. P0.1 cần trả lời: use case đầu tiên, số scene tối đa, độ dài từng clip/tổng video, aspect/resolution, ngôn ngữ, narration/native audio, provider source, hard budget, quyền mutation và các checkpoint.

**Gợi ý để review:** một luồng brief-first, 2–3 scene, một output profile 720p, CUT, một Image API + một Video API, narration riêng, preview/download nội bộ. Đây là ứng viên MVP từ plan, không phải default đã được chấp thuận. Character library, stock research, social publishing, full editor và Remotion không nằm trong phần cắt MVP này.

### G02 — Approval/version đã có ý tưởng nhưng chưa thành contract đầy đủ

Plan §7/§19 nói đến duyệt script, reference pack, image và scene; API §12 hiện mới thể hiện rõ scene approval. Chưa đủ để suy ra endpoint edit/review/reject của script/reference hoặc checkpoint nào chặn VIDEO_SUBMIT.

P0.6/P1.3 cần bổ sung ma trận `mode × artifact × action × role`, điều kiện mở khóa downstream và cách persist actor/time/reason/revision/hash. P0.2 bổ sung public/internal contracts tương ứng. Chọn cách lưu phù hợp với asset/task/audit hiện có; không bắt buộc thêm một framework approval tổng quát.

Đặc biệt: bản approved cũ được giữ trong lịch sử/deliverable nhưng không tự thỏa dependency của revision mới; reject draft mới không xóa bằng chứng cũ; approval cũ không áp dụng cho script/image đã đổi.

### G03 — State machine chưa đủ chi tiết để code trực tiếp

Plan §11 có danh sách trạng thái job/scene/task/operation và §13.4 có sơ đồ scene. Cần thêm bảng transition cho từng loại, guard, transaction, event và ưu tiên aggregate khi vừa paused/cancelled vừa còn billing unknown.

Chốt rõ: task đã terminal tạo attempt mới; status read không tăng paid attempt; retry rebind successor; scene-order edit có invalidation nào; fan-in chỉ đọc bindings hiện hành; deadline và lease expiry không chứng minh provider chưa nhận request. `COMPLETED` về kỹ thuật và trạng thái tài chính cần được hiển thị riêng nếu còn reconciliation.

Theo Rule 6 hiện hành, **pessimistic locking vẫn bắt buộc tại mutation job/credit/callback**. `row_version`/If-Match hỗ trợ chống edit stale; optimistic locking không thay thế lock bắt buộc đó.

### G04 — Schema là bản mô tả, chưa phải bộ constraint/DDL hoàn chỉnh

P0.6 cần chốt các điểm còn phải cụ thể hóa từ plan §11:

- `current_action` và `action_sequence` đã được nêu trong prose nhưng chưa hiện rõ trong bảng fields của task; đưa vào schema/transport thống nhất.
- Dependency binding hiện hành và lịch sử graph khi retry/regenerate cần quy tắc lưu và unique guard cụ thể. Chỉ `attempt_no` unique chưa chứng minh có đúng một binding được chọn.
- Account admission slot được yêu cầu durable ở §8.4 nhưng chưa có storage/claim/release contract cụ thể. Có thể dùng operation rows và khóa account phù hợp; không mặc định phải thêm bảng semaphore.
- Một operation/task có đủ không khi một TTS task gọi nhiều segment hoặc schema-repair gọi LLM lần nữa? Chọn subtask cho mỗi invocation trả phí hoặc mô hình invocation phù hợp; mọi lần phát sinh phí đều có identity và usage/settlement riêng.
- Idempotency cho approval/regeneration/render/pause/cancel ngoài create cần nơi lưu command key/hash/outcome và retention; không chỉ nói “idempotent”.
- Chốt `NOT NULL`, enum CHECK, money precision, nonnegative amount/duration, same-job/tenant FK, selected-asset producer/revision, delete/cascade và index theo query thật.
- Ghi rõ schemaVersion/definitionVersion/promptVersion/renderer digest được snapshot ở đâu; payload JSONB có validator và giới hạn kích thước.

Bảy bảng là thiết kế khởi đầu, không phải mục tiêu phải giữ bằng mọi giá. Chỉ thêm bảng nếu invariant và query cần nó; không copy toàn bộ schema creative cũ.

### G05 — QA và error allocation cần ADR riêng

Plan §11.3 đề xuất mở rộng `qa_issues`; origin chọn `production_quality_issues` riêng. Root V1 và entity hiện vẫn ràng buộc issue với subtitle segment. Đây là lựa chọn có ảnh hưởng regression, không nên để đến P3.5 mới quyết định.

**Gợi ý:** MVP lưu technical QC report ở task/asset và expose qua interface rõ ràng; nếu cần persistent issue/override cho generation thì review giữa mở rộng QA subject và bảng domain riêng. Ghi quyết định, mapping ba blocking actions hiện hành và lỗi kỹ thuật không được override vào ADR trước migration.

Phân dải `ErrorCode` mới sau khi rà toàn enum/API Contract. Ví dụ nhóm 3400 đã có Guide/Legal trong tài liệu hiện hành; không lấy một dải “có vẻ trống” từ AGENTS hoặc mang string error code origin sang numeric envelope.

### G06 — Credit integration phải bảo vệ cả pipeline hiện hữu

Plan §14.2 đã nêu đúng yêu cầu legacy debit phải respect holds. P1.7 cần mở rộng kiểm thử đến **mọi đường giảm balance**, gồm usage và admin adjustment; không chỉ test generation reserve/capture.

P0.1/P0.6 phải chốt payer khi workspace đổi Lead/cost mode hoặc creator bị gỡ quyền, giá snapshot, thiếu giá, chênh actual/estimate, rounding, refund và unknown exposure. Reservation không phải debit; `uncertain` là phần trong hold, không cộng đôi. Vendor USD/BYOK bill không tự tương đương credit.

Actual vượt mức dự phòng hoặc thiếu usage evidence phải đi vào chính sách reconciliation đã chốt; không tự clamp actual, release toàn bộ hold hoặc tự cam kết trần vendor spend khi provider không bảo đảm được.

### G07 — Security/rights/storage cần task và AC riêng trong checklist

Plan §14.3 đã đề cập khá đầy đủ, nhưng checklist hiện gộp vào storage/RBAC nên dễ bị bỏ sót lúc triển khai. Gắn vào P0.1/P0.2 và P1.8/P1.9:

- Terms/version cho brief/reference, provenance và giấy phép asset; không tạo consent source video giả.
- Authorized asset ID trước ký URL; validate media type/bytes/pixels/duration; chống SSRF khi ingest provider output, kể cả redirect.
- HMAC raw body + timestamp ±5 phút; task/attempt/action/revision/fence guards; terminal callbacks không làm lùi trạng thái.
- Không lưu key trong task/outbox, không log signed URL/raw credential; pin account và chốt chính sách rotation/revocation cho accepted operation.
- FFmpeg chỉ nhận asset đã cho phép, profile/operation allowlist và argv; không nhận shell/filter expression tùy ý từ người dùng.
- Protect paid assets và cả manifest dependencies khỏi sweep; hiển thị expiry, orphan cleanup, delete/restore và re-render guarantee.

Root sweeper mặc định `P3D`, dựa vào source-media jobs và prefix exception. Sự tồn tại của MinIO SDK không chứng minh storage runtime là MinIO; plan ghi Compose dùng SeaweedFS. P0.3 xác minh backend storage và lifecycle thật trước thiết kế cleanup.

### G08 — Vị trí P3 trong checklist dễ làm chậm phần bắt buộc cho MVP trả phí

Plan §16 đã ghi tối thiểu reliability phải có trước paid MVP. Cần đưa nội dung này vào ngay từng checkbox:

| Hạng mục đang ở P3 | Phần phải có trước paid E2E | Phần có thể hoàn thiện tại P3 |
|---|---|---|
| P3.1 Regeneration | Revision/binding/attempt fencing ngay P1; không mất asset tốt khi branch fail. | UX repair branch linh hoạt, tối ưu invalidation/reuse. |
| P3.2 Pause/Resume/Cancel | Cancel durable, chặn new spend và reconcile accepted requests. | Đầy đủ UX pause/resume và các trường hợp cạnh tranh. Nếu MANUAL cần pause thì làm trong P2. |
| P3.3 Recovery | Startup recovery, due/outbox/lease scan, unknown submission và upload-before-DB adoption. | Reconciliation sâu, quy trình hỗ trợ, restore scenarios đầy đủ. |
| P3.4 Concurrency | Provider/account inflight cap, status quota và shared heavy-render slot. | Fairness nâng cao, nhiều workspace/node và tuning. |
| P3.6 Fault tests | Crash sau acceptance, duplicate dispatch/settlement và stale result rejection. | Ma trận outage/race kéo dài, soak tests. |
| P3.7 Observability | Correlation log, alert stuck/outbox/unknown/expiry/cost và người xử lý. | Tracing/dashboard tổng hợp, SLO tuning. |

### G09 — Baseline và evidence chưa được thực thi

Plan cũng không chạy các test/build hoặc xác minh VPS/live DB. Review này giữ nguyên giới hạn đó. Local migrations hiện có V1–V9, trong khi Database Design có tham chiếu V11 và plan cảnh báo drift khác. Không chọn số migration chỉ bằng cách nhìn tài liệu.

P0.3 cần evidence ghi môi trường, commit/image, lệnh, exit code, kết quả và owner xử lý fail; xác minh `flyway_schema_history` ở môi trường đích, Compose/network/health, CPU/RAM/scratch/storage, backup. Không đổi `out-of-order`/`validate-on-migrate` hoặc chạy repair chỉ để baseline “xanh”.

P0.5 trả phí là spike riêng có ngân sách được chốt; không chạy ngầm trong review plan. Spike được phép đơn giản hơn P1 nhưng phải ghi request/operation ID ngay khi nhận được, không retry tự động paid POST và dừng để điều tra khi timeout chưa rõ kết quả.

### G10 — Backlog cần owner, dependency và rollout gate

Checklist hiện là danh sách phạm vi, chưa có Definition of Done từng task. Plan B00–B16 đã cung cấp dependency tốt; sử dụng lại, gắn 35 checkbox bên dưới vào task có owner/reviewer, artifact và AC.

Chia trách nhiệm rõ: domain generation/orchestrator; platform Credit/Provider/RBAC; AI adapters; media worker; frontend; vận hành. Giao tiếp A/B qua public service interfaces, không inject entity/repository của module bên kia.

Plan §2.1 còn ghi cây lịch sử là `transflow/`, trong khi bằng chứng README và yêu cầu này dùng `transflow_origin/`. Sửa evidence register và đường dẫn trong lần chỉnh plan tiếp theo; không coi thư mục cũ là service active hoặc mã được CI build.

## 5. Checklist P0–P4 có đầu ra và nghiệm thu đề xuất

Tất cả checkbox dưới đây giữ **chưa hoàn thành**. Cột “Đối chiếu” là vị trí đã có định hướng; cột cuối là nội dung cần cụ thể hóa/thực thi. Mỗi task hoàn thành cần link artifact, evidence và người review.

### P0 — Trước khi viết tính năng

| Task | Đối chiếu | Gợi ý xử lý và điều kiện hoàn thành |
|---|---|---|
| [ ] **P0.1 Xác nhận phạm vi AI Video Generation** | Plan §16 approval, §19; origin 30 | Lập decision matrix từ G01/G02/G06/G07: MANUAL/AUTO, checkpoint, scene/duration/profile, provider source, budget/payer, quyền và retention. **AC:** từng quyết định P0 có đáp án, owner và trạng thái approved; không dùng default ngầm. |
| [ ] **P0.2 Cập nhật tài liệu kiến trúc** | Plan §18; R2 | Đồng bộ SRS, Architecture, Database, API, response/error convention, ADR và hướng dẫn AGENTS liên quan; phân công module. **AC:** scope/API/schema/status/error/RBAC khớp, QA decision rõ, ADR accepted; không hồi sinh miền bị loại ngoài yêu cầu mới. |
| [ ] **P0.3 Kiểm tra baseline hệ thống** | Plan §3.3, §11.6, §15, §16.2; R7 | Chạy suite/build hiện tại; kiểm tra Flyway/live revision, Compose, health/network, storage lifecycle và headroom VPS. **AC:** có baseline report và danh sách fail được xử lý hoặc phân loại; không tuyên bố deployment ready từ config file. |
| [ ] **P0.4 Xác minh AI provider** | Plan §9.3–9.4, §10 | Một image + một video account/model: auth, region, format/ref/duration constraints, giá/quota, billing, status/cancel, result expiry, recovery/idempotency. **AC:** capability/pricing sheet có nguồn chính thức, ngày kiểm tra và UNKNOWN còn lại; paid probes tách health check. |
| [ ] **P0.5 Thử nghiệm kỹ thuật nhỏ** | Plan §13, §16 phase 2; R6 | Spike một ảnh và clip dưới cap đã chốt; FFmpeg ghép 2–3 fixture clip khác fps/resolution/audio. **AC:** request/operation ID, output checksum/probe, usage/cost evidence hoặc nhãn uncertain; không auto resubmit khi mất response; render có narration/captions và profile dự kiến. |
| [ ] **P0.6 Chốt persistence/recovery** | Plan §8–§9, §11, §14 | Viết transition/transaction matrix, constraint spec, command identity, paid invocation granularity, lock order, fence/lease/action sequence, admission và unknown flow. **AC:** review qua crash/duplicate/race scenarios; network không nằm trong row-lock transaction; owner QA/credit/provider xác nhận integration. |

P0.3 có thể khảo sát read-only và chạy regression độc lập với quyết định scope. P0.4 kiểm tra tài liệu/account metadata có thể làm sớm. P0.5 chỉ gọi API trả phí sau khi cap và account được xác nhận; fake/local render có thể thử trước. Spike không đồng nghĩa bật tính năng sản phẩm.

### P1 — Nền tảng backend và dữ liệu

| Task | Đối chiếu | Gợi ý xử lý và điều kiện hoàn thành |
|---|---|---|
| [ ] **P1.1 Module video_generation** | Plan §6, §12; B03 | Controller/service/DTO/domain/repository trong package chuẩn; dùng interface Workspace/Provider/Credit/Storage. **AC:** create/read/progress bằng fake tasks, numeric envelope, source-free, tenant/ownership service gates; feature off chặn mutation. |
| [ ] **P1.2 Database migration** | Plan §11; B03/B04 | Chuyển schema G04 sang migration additive sau baseline; expand/backfill/check/index, audit delete policy. **AC:** migrate DB mới và DB chứa media data; real PostgreSQL constraint tests; migration version đúng môi trường đích; không sửa V1 hoặc import V40+ origin. |
| [ ] **P1.3 Job/Scene State Machine** | Plan §7, §8, §13.4; B05 | Compiler DAG bounded, guard/aggregate, selected attempts, revision/approval invalidation, pessimistic locks và optimistic edit precondition. **AC:** cycle/cross-job bị reject, stale output/approval không được chọn, fan-in/attempt retry đúng, mọi mode có checkpoint rõ. |
| [ ] **P1.4 Queue Dispatch** | Plan §8.3; B06 | Transactional outbox, persistent routing, mandatory returns, confirms, bounded relay và DLQ. **AC:** broker down/publish-then-crash không mất intent; redelivery không tạo submit/debit trùng; DLQ có quy trình replay an toàn. |
| [ ] **P1.5 Durable scheduler** | Plan §8.3–8.4, §11.2; B06 | DB due scanner, retry timer, action_sequence, lease/fence, short claims và startup scan. **AC:** restart giữ due time, hai scanner không cùng execute action, expired lease không tự tạo paid attempt mới; status polling không giữ consumer ngủ. |
| [ ] **P1.6 Provider Operation Manager** | Plan §9.4, §10.2; B07 | Persist intent trước submit; pin account/model; submit/status/cancel/ingest; safe retry versus unknown. **AC:** crash trước/sau acceptance, response loss, poll timeout, rotation/revocation, late response được xử lý; không hứa external exactly-once. |
| [ ] **P1.7 Credit và Usage** | Plan §11.3, §14.2; B04 | Holds/capture/release qua CreditService; unique settlement, unit pricing, price/payer snapshot, BYOK/vendor evidence; legacy debit và admin deduction respect holds. **AC:** concurrent mixed spending/duplicate completion không vượt available funds hoặc capture hai lần; unknown giữ liability; capture không trừ hold hai lần. |
| [ ] **P1.8 Media Asset Storage** | Plan §11.5, §14.3; B08 | Public registration/retention API, immutable assets, ownership/hash/probe, pins, SSRF-safe ingress, signed URLs, deletion/orphan flow. **AC:** sweep không xóa manifest dependency; upload trước DB commit có thể adopt; expired URL renew được; cross-tenant asset bị từ chối. |
| [ ] **P1.9 RBAC và feature flag** | Plan §12, §14.3; B00/B03 | Áp role đã chốt tại service cho từng command; Client read-only; exact-job creator rule; staged rollout allowlist. **AC:** forged workspace/project/scene IDs bị chặn; disable ngăn new spend nhưng status/ingest/reconcile accepted work vẫn tiếp tục. |

**Milestone P1:** fake-provider job sống qua restart/broker outage; local settlement đúng một lần; command replay và cross-tenant tests đạt; accepted unknown không bị tự resubmit; paid asset không bị sweep nhầm. Chưa cần provider thật để chứng minh milestone này.

### P2 — Pipeline tạo video MVP

| Task | Đối chiếu | Gợi ý xử lý và điều kiện hoàn thành |
|---|---|---|
| [ ] **P2.1 Creative Planning & Script** | Plan S1/S2, §10.1; B09 | Dùng LLM hiện có, prompt version/structured schema, planning/script review theo mode; mỗi schema-repair trả phí có usage identity. **AC:** fixture đúng ngôn ngữ/duration/constraints; refusal và malformed output có nhánh hữu hạn; không có autonomous tool loop chi tiền. |
| [ ] **P2.2 Storyboard & Scene Compiler** | Plan S3/S4; B05/B09 | Storyboard hợp model constraints; frozen style pack tối thiểu và asset references; compile bounded DAG. **AC:** số scene, timing, dependency và budget hợp lệ trước image/video; đổi pack làm stale đúng phạm vi. Character library vẫn để P4.2. |
| [ ] **P2.3 Image Adapter** | Plan S5, §10.2; B10 | Một provider, keyframe/reference, paid response ambiguity, owned asset ingestion. **AC:** auth/unsupported params/quota/refusal/response loss có contract tests; result có hash/provenance; mock/degraded không bị gắn nhãn ảnh provider thật. |
| [ ] **P2.4 Video Adapter** | Plan S6, §9.3–9.4; B10 | Một provider asynchronous, task status normalization, durable polling và ingest trước output expiry. **AC:** pin operation/account, terminal status không hồi sinh; poll retry không submit mới; supported cancel và unsupported cancel được phân biệt. |
| [ ] **P2.5 TTS & Subtitle** | Plan S7, §10.3; B10 | Reuse Azure/ElevenLabs path được chọn; quyết định alignment endpoint/cue policy; pin audio/subtitle assets. **AC:** timing theo audio đo được, không cắt lời âm thầm; mismatch hữu hạn; segment retry chỉ tính phí phần thực sự gọi lại. |
| [ ] **P2.6 Timeline & FFmpeg** | Plan S8/S9, §13; B11 | Versioned manifest, normalized clips, CUT, một output profile, narration/native-audio policy/captions; shared heavy admission. **AC:** hash/asset permissions đúng; 2–3 clip ghép được với duration/streams/profile hợp lệ; re-render không gọi Image/Video API. |
| [ ] **P2.7 Technical QC & Delivery** | Plan S10/S11, §13; B11 | Probe/decode/timing/audio/caption/thumbnail, QC subject theo ADR, gate render/delivery, retained signed output. **AC:** file corrupt/missing track/invalid timing bị chặn; không đạt kỹ thuật không được override thành thành công; renewal URL không mất file. |
| [ ] **P2.8 Frontend AI Video Studio** | Plan §12.4; B12; origin 32 | Brief/budget confirmation, script/reference/scene gates đã chốt, cost/unknown/stale/revision, progress/preview/download. **AC:** refresh/network replay không nhân job, expired URL refresh, approval cũ trả conflict; Client không mutation; fake mode có nhãn rõ. |
| [ ] **P2.9 E2E** | Plan §16 phase 2, §16.2; B10–B13 | Trước hết fake-provider 2–3 scene E2E qua DB/broker/worker/SPA; sau đó opt-in capped paid smoke. **AC:** đầy đủ request/operation→assets→manifest→render/QC→usage/credit evidence; fault gate tối thiểu ở §7 đạt trước paid product path. |

**Milestone P2:** từ brief đến MP4, thumbnail và captions, theo đúng mode/giá/quyền đã chốt; một đường thật được kiểm chứng dưới cap. P0.5 là spike độc lập; P2.9 mới là bằng chứng tích hợp trong sản phẩm. Paid MVP chỉ mở cho allowlist sau gate §6/§7.

### P3 — Hoàn thiện độ tin cậy

| Task | Đối chiếu | Gợi ý xử lý và điều kiện hoàn thành |
|---|---|---|
| [ ] **P3.1 Scene Regeneration** | Plan §7.2, §12, §13.3; B13 | Branch IMAGE/VIDEO/AUDIO/caption/render, incremental quote/reserve và revision invalidation. **AC:** scene tốt giữ asset ID/hash; downstream đúng bị rebuild; late callback của revision trước chỉ được archive/settle, không select. |
| [ ] **P3.2 Pause/Resume/Cancel** | Plan §8.4; B13 | Mở rộng durable cancel đã có từ P1/P2; pause không dừng quan sát provider; resume revalidate. **AC:** race approve/submit/cancel không phát sinh work ngoài gate; accepted charges/outputs được quản lý tới reconciliation. |
| [ ] **P3.3 Recovery & Reconciliation** | Plan §9.4, §14.1; B13/B15 | Luồng hỗ trợ unknown, deadline, out-of-order callbacks, orphan adoption, partial ingest và restore. **AC:** có owner/runbook và safe resolution action có audit; không giải phóng unknown liability chỉ vì hết TTL. |
| [ ] **P3.4 Concurrency & Rate Limiting** | Plan §8.4, §9.2; B06/B13 | Fairness/account slots/workspace quota, Retry-After, status pool riêng, render admission và load tuning. **AC:** không vượt cap dưới race/restart; generation không chiếm hết năng lực localization/summarization; memory/scratch có headroom đo được. |
| [ ] **P3.5 Advanced QC** | Plan S10, §13.3; B14 | Visual/semantic checks theo scene và approved references, capped repair dưới remaining budget. **AC:** finding có evidence/revision; repair counter/budget hữu hạn; refusal/không chắc chuyển review; không loop sửa toàn video. |
| [ ] **P3.6 Fault Injection** | Plan §14.1, §16.2; R5 | Mở rộng test tối thiểu từ P1/P2 sang DB/broker/provider/storage outage và multi-action races. **AC:** assert trạng thái/chi phí/selected output sau khôi phục; no duplicate local capture, no blind paid resubmit; failure có kết quả hữu hạn hoặc trạng thái chờ xử lý rõ. |
| [ ] **P3.7 Observability** | Plan §14.4; B15 | Metrics/tracing/cost/stuck/outbox/expiry dashboard, structured safe logs và alert routing. **AC:** drill một stuck/unknown/cost alert có người tiếp nhận và xử lý; số liệu phù hợp DB; IDs không thành metric labels cardinality cao. |

### P4 — Mở rộng sau MVP

| Task | Đối chiếu | Gợi ý xử lý và điều kiện hoàn thành |
|---|---|---|
| [ ] **P4.1 Advanced Timeline Editing** | Plan §12, §13; B14 | Trim/fade/crossfade/multi-track/variants theo nhu cầu thật. **AC:** overlap/frame math đúng, revision mới và giữ source assets; sửa timeline chỉ thu chi phí render đã chốt, không tái generate visual. |
| [ ] **P4.2 Character Consistency** | Plan S4, §19 | Nâng frozen style pack MVP thành reference library/review nâng cao khi có use case. **AC:** ownership, consent/rights, pack version và scene dependency rõ; không đưa voice cloning/lip-sync vào phạm vi. |
| [ ] **P4.3 Multi-provider Routing** | Plan §10, §14; origin 25 | Fallback/model/cost routing cho request chưa submit; accepted operation vẫn pin account. **AC:** không failover unknown sang provider/key mới để “cứu job”; retry có budget/evidence; không đổi BYOK sang platform ngầm. |
| [ ] **P4.4 Scaling & Operations** | Plan §15, §16 phase 5; B15/B16 | Benchmark và tách render node trước khi cân nhắc nhiều core/node. **AC:** cancel/status route đúng worker, distributed leases/uploads/maintenance hợp lệ, mixed-load/restore drill đạt. **Backup tối thiểu và owner vận hành phải có trước release; multi-node để sau khi có nhu cầu đo được.** |

## 6. Thứ tự thực hiện và gate

| Gate | Cần đạt | Công việc được mở tiếp |
|---|---|---|
| **A — Chốt sản phẩm/thiết kế** | P0.1/P0.2, provider feasibility P0.4 và persistence/recovery P0.6 approved; baseline P0.3 được kiểm chứng. | Migration/module và public API implementation. Spike trả phí P0.5 có cap riêng được xác nhận. |
| **B — Nền tảng bằng fake provider** | P1.1–P1.9 + fault cases tối thiểu; holds/outbox/scheduler/unknown/admission/retention/RBAC đúng. | Kết nối adapter vào product path P2; chưa mở đại trà. |
| **C — E2E và paid pilot** | P2.1–P2.9; regression shared modules, manifest/render/QC đúng, stop-spend switch, alerts/runbook và backup tối thiểu. | Pilot allowlist với cap/concurrency nhỏ đã chốt. |
| **D — Đủ tin cậy để release rộng** | P3 và mixed-load/restore evidence; accepted tasks vẫn recover/reconcile khi deploy/disable feature. | Release theo mục tiêu vận hành đã chốt; triển khai P4 theo nhu cầu. |

Dependency gợi ý:

1. P0 decision/schema/contracts; baseline và provider metadata khảo sát song song khi không phụ thuộc quyết định.
2. P1.1/P1.2/P1.3/P1.9 làm khung; P1.7 và provider/asset public contracts được review cùng các owner platform.
3. P1.4/P1.5/P1.6/P1.8/P1.7 tích hợp qua fake provider; không bắt đầu paid product calls chỉ vì đã có controller.
4. P2.1–P2.5 tạo inputs/assets; P2.6–P2.7 render/delivery. FE có thể làm từ contract đã review nhưng nút chỉ bật khi backend đủ capability.
5. P2.9 fake E2E → fault gate → paid smoke → allowlist pilot; P3 mở rộng, P4 tối ưu/mở rộng.

Rollback feature: chặn create/regenerate/submit mới, giữ đọc/status/ingest/settlement/cleanup/reconciliation cho accepted work. Code rollback chỉ dùng bản còn hiểu schema/status đã tạo; không drop dữ liệu hoặc down-migrate job đang có nghĩa vụ tài chính.

## 7. Ma trận kiểm thử tối thiểu trước paid product E2E

Các scenario này thuộc AC của P1/P2. P3.6 mở rộng phạm vi và độ dài kiểm thử.

| Scenario | Kết quả bắt buộc |
|---|---|
| Create/regenerate/render replay cùng key/body; key khác body | Một command/resource/attempt; khác hash trả conflict theo contract; không reserve thêm. |
| DB commit rồi broker down; publish thành công rồi relay crash | Intent được recovery; duplicate notification không tạo thêm paid operation. |
| Hai scanner/consumer claim cùng action | Một lease hiện hành; fence/action sequence cũ không execute/select output. |
| Provider nhận request nhưng response/ID không tới Spring | UNKNOWN_SUBMISSION/RECONCILING, giữ liability, không submit/failover ngầm. |
| Known operation có poll timeout hoặc status 429 | Retry status theo durable due time; không tạo generation attempt/hold mới. |
| HMAC sai/timestamp quá ±5 phút; callback trùng hoặc cũ | Từ chối theo auth contract hoặc ack no-op cho replay hợp lệ; không thay đổi selected output/charge. |
| Cancel/disable feature đua với submit | Durable gate được recheck trước side effect; nếu đã admit/accept thì quan sát, ingest và settle; không refund tự suy đoán. |
| Generation reserve đua legacy debit/admin deduction | Quyết định balance serialized; không tiêu held funds; capture chỉ một lần, release không cộng balance. |
| Approval/reject/regeneration đua late result | Approval exact hash/revision; không select input cũ; draft reject giữ lịch sử approved. |
| Storage upload xong nhưng transaction/callback thất bại | Stable result manifest cho adoption; không tự tái generate; orphan xử lý theo retention. |
| Retention sweep đua render/re-render | Manifest dependencies vẫn được pin; expired/missing asset báo rõ, không âm thầm paid regenerate. |
| Worker restart/crash và stale completion | Lease recovery; không select stale callback; result keys/fencing không cho worker cũ ghi đè output hiện hành. |
| Cross-workspace job/scene/asset/provider IDs | Gate ở service và relation constraints; không có signed URL/credit action cross-tenant. |
| Provider trả URL redirect nội bộ hoặc media vượt giới hạn | Ingest bị chặn; không fetch internal metadata; trạng thái/usage được reconcile, không coi unknown fee là zero. |
| Ghép fixture khác fps/size/audio; narration quá dài | Normalization và duration/stream/caption validation đạt hoặc fail rõ theo policy; không cắt lời âm thầm. |

Dùng PostgreSQL thực cho locking/partial unique/FK/`SKIP LOCKED`, broker thật cho outbox/confirm/redelivery integration, fake HTTP provider cho paid-boundary faults và FFmpeg thực với clip nhỏ cho render. Mỗi scenario assertion vào hành vi quan sát được, không chỉ mock method đã được gọi.

Lệnh regression sau khi triển khai, theo AGENTS và môi trường đã chuẩn bị:

- `backend-main/`: `./mvnw clean compile` (Windows: `./mvnw.cmd clean compile`) và Java tests liên quan; chạy đầy đủ suite khi thay shared credit/provider/QA/storage/queue.
- `backend-ai/`: `python -m pytest`.
- `backend-media-worker/`: `python -m pytest`.
- `frontend/`: `npm run build` và frontend tests liên quan đến flow thay đổi.

**Các lệnh trên chưa được chạy trong lượt rà soát tài liệu này.** Baseline P0.3 và test-pass status vẫn cần evidence riêng.

## 8. Cách cập nhật plan gốc sau review

- [ ] Sửa `transflow/` → `transflow_origin/` tại inventory/evidence phù hợp; giữ ghi chú ignored historical reference.
- [ ] Chuyển câu hỏi P0 §19 thành decision register: ID, owner, answer, status, evidence, affected docs.
- [ ] Cụ thể hóa G02–G06 vào §11/§12/ADR: approval contracts, full transition matrix, schema fields/constraints, invocation identity, admission, QA/error và command idempotency.
- [ ] Bổ sung milestone/AC/owner của 35 task P0–P4 vào §16; đánh dấu phần P3 tối thiểu bắt buộc trong P1/P2.
- [ ] Chốt cut MVP cho style/reference/narration/profile/CUT/preview-download; endpoints advanced timeline chỉ mở ở milestone có capability.
- [ ] Tách evidence của spike P0.5, fake E2E và paid product smoke P2.9; không dùng ảnh local/mock hoặc render animation làm bằng chứng Video API thật.
- [ ] Thêm test matrix, rollout/rollback, stop-spend switch, reconciliation owner, backup/restore và retention gate.
- [ ] Giữ plan ở trạng thái đề xuất tới khi docs authoritative/ADR được cập nhật và phê duyệt; trạng thái task chỉ đổi khi có bằng chứng nghiệm thu.

**Khuyến nghị tiếp theo:** xử lý bộ quyết định P0 và hoàn thiện contract/schema/invariants, sau đó xây một milestone fake-provider durable. Không cần thêm engine hay phục hồi creative origin để bắt đầu thiết kế này.
