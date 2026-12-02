# MAP — bản đồ 3 thư mục

> Cập nhật mỗi khi tạo, xoá hoặc di chuyển file ở **bất kỳ** thư mục nào. Lần cuối: 2026-12-02 (phiên 27, T-41 done D-112; trước đó phiên 26 final integration D-095). Chỉ Claude Code sửa file này; Codex đề xuất qua `deliverables/codex-inbox/`.
> Gốc: `C:\Users\Dell\Downloads\MomoTechDay\Implements\`

## Tìm / lưu thông tin ở đâu

| Muốn… | Tìm ở | Lưu vào |
| --- | --- | --- |
| Biết dự án, mục tiêu, phân công gốc | `sources/00-project-brief.md` | — (chỉ đọc) |
| Phạm vi, decision table, golden cases, Done theo gate | `SPEC.md` | `SPEC.md` (+ dòng trong `context/decisions.md`) |
| Việc cần làm, trạng thái task | `PLAN.md` | `PLAN.md` |
| Trạng thái contract K01–K12 | `CONTRACT_STATUS.md` | `CONTRACT_STATUS.md` (nơi duy nhất) |
| Chi tiết models/endpoint/policy | `sources/contract-v0.1.md` | Đổi contract → theo `.claude/rules/contract-pending.md` |
| Vì sao làm vậy | `context/decisions.md` | `context/decisions.md` |
| Ai làm gì | `context/team-and-ownership.md` | như cũ |
| Thuật ngữ | `context/glossary.md` | như cũ |
| Kiến thức lâu dài khác | `context/<chủ-đề>.md` | tạo file chủ đề mới + thêm dòng vào MAP |
| Phiên trước làm gì | `deliverables/session-log.md` (10 dòng cuối) | cuối `session-log.md` |
| Báo cáo, ghi chú bàn giao | `deliverables/` | `deliverables/` (`handoff/` cho TV1/TV2) |
| Code, test chính thức, fixtures | REPO | REPO |
| Thử nghiệm nháp | SANDBOX | SANDBOX `YYYY-MM-DD-<slug>/` |
| Branch, commit, worktree, checklist push, đồng bộ máy | `context/git-workflow.md` | như cũ |
| Codex làm gì trong phiên | `deliverables/codex-inbox/` | Codex ghi file mới; Claude Code nhập lúc chốt phiên |
| Dataset thật T-34 (STK tổ chức công khai, QR) và file approval (**dùng `T34_v1.1_approval_cumulative_2026-12-02.json`**, 67 record, D-107; `…_2026-12-01.json` và `…_2026-12-02_supplement_DRAFT.json` chỉ là lịch sử, không dùng riêng) | `Data_staging\` **ngoài** HARNESS/REPO/SANDBOX/Git: handoff đọc qua `FW_DATASET_STAGING` (D-066, D-073); approval ở `Data_staging\approvals\` (D-074) | Chỉ TV3 đặt/di chuyển; agent không chép ra chỗ khác |
| Worktree nào đang mở, ai giữ khoá contract | §4 file này | §4 file này |

## 1. HARNESS — `Agent Workspace\`

Git repo riêng, nhánh `main`, đã có remote, TV3 tự commit và push (commit gần nhất `e508d86`, 01/12). Gồm 3 tầng: nền tảng (AGENTS/CLAUDE/MAP/context/deliverables/sources), vận hành (SPEC/PLAN/CONTRACT_STATUS/.claude), đồng bộ và song song (git, git-workflow, codex-inbox).

| Đường dẫn | Nội dung |
| --- | --- |
| `CLAUDE.md` | Điểm vào cho Claude Code: TV3 là ai, dự án, cách làm việc; import AGENTS, MAP, rules |
| `CLAUDE.local.md` | Sở thích cá nhân của TV3 (gitignored) |
| `AGENTS.md` | Quy tắc chung cho mọi agent (Claude Code, Codex): 3 thư mục, nhãn contract, privacy, quy trình phiên |
| `MAP.md` | File này |
| `README.md` | Hướng dẫn bắt đầu ngắn cho người mới / Codex: 3 tầng, lệnh khởi động 2 agent |
| `SPEC.md` | Phạm vi, mục tiêu đo được, decision table, 11 golden cases, Done theo gate |
| `PLAN.md` | Task T-01…T-37 (có T-04a/b, T-06b/c/d, T-07a, T-22a/b, T-34-A1/A2/A3/B/C) bám gate G1/G2/G3, đường găng G1, trạng thái, phụ thuộc, test chứng minh |
| `CONTRACT_STATUS.md` | Bảng K01–K12 + stub/adapter + câu hỏi mở + lịch sử thay đổi |
| `.gitignore` | Loại CLAUDE.local.md, settings.local.json, `.claude/worktrees/`, .env*, thư mục/file tạm |
| `.claude/settings.json` | additionalDirectories (REPO, SANDBOX, worktrees), allow lệnh an toàn, ask reset/clean/xoá, **deny** `git add/commit/push`, `gh`, đọc/sửa `.env`, sửa `sources/` |
| `.claude/rules/folder-placement.md` | File nào đặt ở HARNESS / REPO / SANDBOX |
| `.claude/rules/contract-pending.md` | Cách làm với PENDING / DRAFT-TV3 / FROZEN, định dạng marker |
| `.claude/rules/privacy-security.md` | Cái gì không bao giờ lưu, secrets (gồm `FW_IDENTITY_HMAC_KEY`, D-078), hash định danh Discord, dữ liệu synthetic |
| `.claude/rules/coding-standards.md` | Python 3.11, FastAPI, Pydantic v2, ruff, pytest, type hints |
| `.claude/rules/definition-of-done.md` | Điều kiện để task được đánh `done` |
| `.claude/rules/git-permissions.md` | Agent chỉ được `git status/diff/log`; không add/commit/push/gh (D-017) |
| `.claude/rules/model-routing.md` | Phân vai Sonnet/Opus, task rủi ro cao, không tự đổi model (D-030); vòng Opus plan → Sonnet subagent implement → Opus review/verify (D-083) |
| `.claude/skills/implement-task/SKILL.md` | Quy trình làm một task T-xx |
| `.claude/skills/contract-audit/SKILL.md` | Đối chiếu marker PENDING trong REPO với CONTRACT_STATUS |
| `.claude/skills/add-golden-case/SKILL.md` | Thêm golden case (fixture + seed + test) |
| `.claude/skills/handoff-note/SKILL.md` | Viết ghi chú bàn giao cho TV1/TV2 vào `deliverables/handoff/` |
| `.claude/skills/sandbox-experiment/SKILL.md` | Thử nghiệm nháp trong SANDBOX |
| `.claude/skills/close-session/SKILL.md` | Chốt phiên (chỉ Claude Code): nhập codex-inbox, cập nhật harness, cho xem git status và gợi ý commit message (TV3 tự commit) |
| `.claude/agents/code-reviewer.md` | Subagent review chỉ đọc |
| `.claude/agents/contract-auditor.md` | Subagent kiểm tra contract trước gate, chỉ đọc |
| `context/decisions.md` | Log quyết định D-001…, có ngày, lý do, người quyết |
| `context/team-and-ownership.md` | Thành viên (TV1 Dũng, TV2 Vinh), module TV3 sở hữu, ba luồng nghiệp vụ (D-077), điểm giao với TV1/TV2 |
| `context/glossary.md` | Thuật ngữ: Claim, C1–C9, verdict, recipient_key, tier, evidence... |
| `context/git-workflow.md` | Branch/commit REPO, .gitignore đề xuất, checklist push, quy tắc worktree, chép .env, đồng bộ máy |
| `deliverables/session-log.md` | Nhật ký phiên (append ở cuối) |
| `deliverables/handoff/2026-11-27-tv2-transfer-risk-contract.md` | Handoff T-06c cho TV2: models, error envelope, 12 fixture, K04 v2, câu hỏi K02/K03/K04/K06/K09–K11 |
| `deliverables/handoff/2026-11-27-tv2-transfer-risk-endpoint-live.md` | Handoff TV2: endpoint chạy thật (12/12 golden), OpenAPI mới, mã lỗi, `X-Request-Id`, hành vi response, lưu ý name inquiry mock là demo |
| `deliverables/handoff/2026-11-27-tv1-contracts-and-claim-context.md` | Handoff T-06c cho TV1: models dùng chung, C7–C9 reserved, K04 v2, câu hỏi K01/K04/K06–K08/K11 |
| `deliverables/handoff/2026-11-27-tv1-recipient-key-and-normalisation.md` | Handoff TV1 cho T-07/T-08/T-09: hàm `fw_common`, quy tắc K01, bảng map lỗi, 4 vector hồi quy, câu hỏi K01 |
| `deliverables/handoff/2026-11-27-k04-d048-claim-pairing.md` | Handoff TV1 + TV2: K04 D-048 (miễn C3 khi khớp official, ghép cặp claim–tài khoản), bảng ca đổi kết quả, 12 golden không đổi |
| `deliverables/2026-11-29-fraud-dataset-v1-research-plan.md` | Research và kế hoạch Vietnam Fraud Intelligence Dataset v1 (bản 3, TV3 duyệt có điều kiện): nguồn, ứng viên, audit, policy `official_accounts_complete` + `valid_from/valid_until`, VA/C3, importer, demo D1–D7, đề xuất PLAN/decision/acceptance (mục 14 thắng khi mâu thuẫn; chưa vào PLAN) |
| `deliverables/2026-11-29-contract-pack-tv1-tv2-g1-g2.md` | Gói contract K01–K12 + quy ước chung cho TV1/TV2 từ G1 đến G2 (giả định họ chưa nhận gì): cần chốt gì, TV3 đã có gì, ai xác nhận, hạn, danh sách handoff, mẫu biên bản T-06d |
| `deliverables/2026-12-01-t34c-import-and-demo-checklist.md` | T-34-C: lệnh validate/import (dry-run, `--apply`, chạy lại idempotent) trên DB demo, 13 ca demo/nghiệm thu (D1–D10: Xanh tài khoản đã duyệt, Đỏ C2 mạo danh, Xám không claim, Vàng org chưa vào registry, 422 BIN chưa hỗ trợ/STK sai, live mode), limitation phải nói khi demo; không có STK thật |
| `deliverables/2026-12-01-tv2-cross-repo-contract-audit.md` | Audit chéo TV2 (`e8dcd86`) ↔ TV3 (`c7c4469`) K01–K12: hiện trạng TV2, ma trận phân loại, bằng chứng file:dòng, mismatch ngữ nghĩa M1–M5, blocker (test TV2 chưa chạy) |
| `deliverables/2026-12-01-k01-k12-tv3-owner-response.md` | Bản nháp phản hồi TV3 cho phiếu `docs/contract-confirmation-request.md` của TV2, tách [ĐÃ XÁC MINH] / [CẦN TV3 DUYỆT]; TV3 chưa ký |
| `deliverables/2026-12-01-t37-identity-helper-plan.md` | Kế hoạch T-37 (TV3 duyệt 01/12 + D-084, cũng là brief giao Sonnet): phạm vi/cấm, khoá `FW_IDENTITY_HMAC_KEY`, canonical Discord ID, công thức `g_`/`m_`/`r_`, đặc tả `channel_hash`/`sender_hash`, fixture IH01, 13 nhóm test (gồm kiểm tự đứng một mình), lệnh nghiệm thu `--basetemp`, điều phối Opus→Sonnet |
| `deliverables/2026-12-01-t06d-open-decisions.md` | Câu hỏi **còn mở** sau D-077…D-083, chia TV1/TV2/chung, P0–P2, mặc định đề xuất + phương án + đánh đổi; bảng tra cứu câu TV3 đã trả lời |
| `deliverables/2026-12-01-final-integration-audit.md` | Final integration audit TV1·TV2·TV3 trên monorepo: kiến trúc thực tế, audit `guardian/`, ma trận K01–K12, blocker X1–X7 (đã kiểm chứng), quyết định Q1–Q10 chờ TV3, trạng thái 3 luồng + AT-01..12, runtime một API process + bot, phân công, thứ tự T, tiêu chí E2E |
| `deliverables/2026-12-02-safetransfer-live-upgrade-audit.md` | Audit SafeTransfer Live (chờ TV3 duyệt, chưa sửa code): nguyên nhân QR (BIN ngoài bảng 10 ngân hàng, Xám `no_data` theo thiết kế), thiết kế Casso Account Lookup + chống dò tên, dataset F01–F11 (79 TK, 15 ngân hàng, 16 TK ở 7 ngân hàng chưa hỗ trợ, TTL 180 ngày từ ngày công bố chỉ 33 còn hạn, F09 không verified), policy `no_known_risk`, task đề xuất T-39…T-44 + T-35 self-hosted, blocker deploy, 12 quyết định cần duyệt; không có STK thô |
| `deliverables/2026-12-02-safetransfer-live-upgrade-decisions-r2.md` | Bản sửa đổi 2 sau review TV3 (thắng bản audit 1): điểm đã duyệt (D-103), `public_warning` → Đỏ/Vàng/Xám theo policy hiện tại, historical warning (lỗ hổng revive `ingestion.py:317–327`, H1/H2), decision table `st-policy-0.3` đề xuất, thay đổi SPEC/contract cần freeze, task T-39…T-44 + T-35, 15 câu hỏi Q1–Q15 chưa duyệt, blocker |
| `deliverables/2026-12-02-t33-eval-report-st-policy-0.2.md` | T-33 (done, D-104): báo cáo eval cuối `st-policy-0.2` (synthetic): r1 98,8% FAIL và r2 165/165 tách riêng, r2 không phải held-out, CI Clopper–Pearson, ground truth, độ phủ, cách tính Xanh sai, nghiệm thu Postgres TV3, hash freeze, output runner cuối; EV-113/114/121 sẽ drift sau T-39 |
| `deliverables/2026-12-02-t41-spec-st-policy-0.3-draft.md` | T-41 bước 1 (bản 2, **FROZEN 02/12 D-110**, §1–6 chép vào §4b SPEC; thêm `screening_state`, đối chiếu Q4 cho 5b, claim absent vs extraction failure, boundary 730 ngày, `account_lookup_invalid`, kiểm consumer, eval A–N ≥ 100 ca): input mới (`historical_verified`, `lookup_ok`, `claim_absent`, `screening_invalid`), bảng 0.3 (luật 3b historical trước luật 4, 5b `no_known_risk`), hai loại XANH + copy, bất biến, thay đổi chủ ý so với 0.2, thiết kế bộ eval bổ sung (ma trận A–J, quy trình 2 labeler Opus + Sonnet), 4 câu hỏi |
| `deliverables/2026-12-02-t41-implementation-brief.md` | T-41 brief Opus → Sonnet (D-083): policy 0.3, reasons/copy, `HISTORY_WINDOW` 730 ngày, migration `0002` (`verified_history_until`), sửa revive, `screening_state`, lookup tuỳ chọn ở service (không nối router, không Casso), runner bổ sung `eval/supplemental.py`, snapshot r2, drift test 0.2, test, lệnh chạy, điều cấm |
| `deliverables/2026-12-01-monorepo-migration-audit.md` | Migration harness sang monorepo `FraudWaveAI` (D-093): tương đương source theo tree hash, rủi ro R1–R6 (Compose project, dependency Guardian, CI), file đã sửa, tài nguyên local + lệnh TV3 chạy, regression, checklist xoá thư mục cũ, lệnh khởi động |
| `deliverables/2026-12-01-contract-freeze-proposal.md` | Đề xuất freeze K01–K12: schema/hằng số (identity K01, K02 upload, K07/K10 `scr_` + fragment), bảng phê duyệt, AT-01..AT-12, ma trận T-26..T-31 (+ đề xuất T-37/T-38), đường găng G2 |
| `deliverables/2026-11-29-t24-eval-acceptance.md` | Biên bản nghiệm thu T-24: baseline r1 98,8% (FAIL) và post-fix r2 165/165 tách riêng, full regression 1805 pass, nguồn gốc nhãn, giới hạn |
| `deliverables/2026-11-29-t24-eval-baseline-and-rca.md` | T-24: baseline eval lần đầu trên Postgres (98,8%, Xanh sai EV-131, Đỏ sai EV-041) và phân tích nguyên nhân, phương án sửa, decision D-070/D-071 đề xuất |
| `deliverables/t23-manual-check.md` | Checklist kiểm tay trang SafeTransfer Check (G2 Xanh, R3 Đỏ, live cách ly, đổi input, lỗi hệ thống); TV3 chạy và ghi lại |
| `deliverables/2026-11-28-gate-g1-acceptance.md` | Biên bản nghiệm thu Gate G1 theo SPEC §6: đối chiếu từng tiêu chí, kết quả test (866 pass trên Postgres), contract-audit |
| `deliverables/handoff/2026-11-28-tv2-health-versions-rate-limit.md` | Handoff TV2: health có version, 429 `rate_limited` + `Retry-After`, thứ tự 401→429→400/422, câu hỏi K03/K12 |
| `deliverables/handoff/2026-11-28-tv1-health-versions.md` | Handoff TV1: G1 đạt, health version, chưa có `model_version` (K08), câu hỏi K08/K11 |
| `deliverables/handoff/2026-11-28-tv1-normalize-fixture-n01.md` | Handoff TV1: fixture N01 (6 cách → 1 key), cấu trúc file, đoạn mã chạy trong CI (đã chạy thử), câu hỏi K01 |
| `deliverables/handoff/2026-11-28-tv2-qr-decode-upload.md` | Handoff TV2: `POST /v1/qr/decode` (multipart một trường `image`), giới hạn, bảng mã lỗi, ví dụ chạy thật, lưu ý `Content-Length`/`filename`, câu hỏi K02/K03 |
| `deliverables/handoff/2026-11-28-tv1-tv2-live-demo-isolation.md` | Handoff TV1 + TV2: `mode=live` bỏ qua org/nhóm/holder synthetic, 12 golden đổi `mode=demo`, bảng ảnh hưởng, việc chờ TV3 (đề xuất D-062) |
| `deliverables/handoff/2026-12-01-tv2-identity-helper-ih01.md` | Handoff TV2 T-37: API helper định danh, bảng đổi `IdentityProvider` (`member_hash` có `guild_id`, `reporter_hash` cho `user_report`), vendor 1 file + IH01, khoá `FW_IDENTITY_HMAC_KEY` (không cần `FW_HMAC_KEY`), quyền/không phải credential, thay đổi sắp tới K09/N1, nghiệm thu IH01-CI/AT-05..07; tương thích chéo chưa kiểm chứng |
| `deliverables/handoff/2026-12-01-tv1-final-integration.md` | Handoff TV1 (D-095; cập nhật 02/12: hai mốc nguồn `8f56db8` audit / `be3ad33` T-37b, Real Checkpoint Integration Tests với checkpoint hiện có, §9 timeout/env/mode/T-29/golden/K08): X2 path dependency, X1 `mode` khi ghi cache, X9 thiếu model không làm sập API, X10 giới hạn đồng thời/timeout suy luận, model thật, X3 bỏ override sau T-31, AT-02/08/10/11, trả lời 5 câu trong `guardian/docs/tv3-integration.md`, K07/K08/K11/K04 cần xác nhận |
| `deliverables/handoff/2026-12-01-tv2-final-integration.md` | Handoff TV2 (D-095; cập nhật 02/12: SHA T-37b `be3ad33` + blob để vendor, hai mốc nguồn, §9 timeout/env/mode/T-29/golden, xác nhận K08 phía consumer): X5 vendor identity (sau T-37b) + đổi `member_hash(guild_id, user_id)`, `sender_hash` = `member_hash`, X7 mode, X6 `#sid=`, bỏ `display_name`, xác nhận `/setup`, bỏ `max_length=500`, env, fixture, AT-01/03–07/09–11, K01/K06/K09/K10 cần xác nhận |
| `deliverables/handoff/2026-12-02-tv1-bootstrap-guide.md` | Fresh clone guide TV1 (02/12, `922bf3e`; D-109: §7 deployment package TV1 sẽ nhận ở T-35): Postgres/migration/seed, X2 path dependency (uv.lock đang ghim `fraudweave` `69eaa9e`), X1, tải checkpoint không train lại, Unified API (`--env-file` 2 file), kiểm shared cache, X3; phân loại Git / TV3 bàn giao / tự cấu hình / chờ; VERIFIED/REPORTED/PENDING |
| `deliverables/handoff/2026-12-02-tv2-bootstrap-guide.md` | Fresh clone guide TV2 (02/12): audit `discord/` (foundation, stub K01/K10, `screening_id` chưa vào `WarningView`, pattern `s_`, không `uv.lock`, chỉ test mock, chưa E2E thật), dựng API, Discord Developer Portal/intent/invite/allowlist, ma trận chạy thật trước/sau X5–X7, acceptance |
| `deliverables/handoff/2026-12-02-tv2-reason-codes-st-policy-0.3.md` | Handoff TV2 T-41: `st-policy-0.3`, 4 reason code mới + copy tiếng Việt, `screening_expired` mọi verdict, disclaimer Xanh, `/v1` chỉ nhận `historical_fraud_report`, việc map nhãn thay vì in mã thô (K03) |
| `deliverables/handoff/2026-12-02-tv1-reason-codes-st-policy-0.3.md` | Handoff TV1 T-41: `st-policy-0.3`, OpenAPI không đổi, migration `0002`, ảnh hưởng `screening_id`, nhắc gói deploy D-109 (T-35) |
| `deliverables/handoff/2026-12-01-tv1-identity-spec.md` | Spec TV1 T-37: công thức chung, `channel_hash`/`sender_hash` (= digest `member_hash`) chỉ đặc tả, khoá, anchor hoãn, K07/K11 còn chờ, câu hỏi B1–B4 |
| `deliverables/handoff/2026-12-01-tv1-tv2-real-org-registry-t34.md` | Handoff TV1 + TV2: registry có 40 org thật / 62 tài khoản (T-34, D-074), dùng ở demo và live, closed-world v0.2 (Đỏ C2), bảng hành vi, câu hỏi K04/K07/K03/K02/K12; cập nhật 02/12 (T-39, D-107): 40 org / 67 tài khoản, bank registry v2 58 ngân hàng, manifest gộp, việc riêng cho TV1 |
| `deliverables/handoff/2026-11-29-tv2-recipient-exclusive-d070.md` | Handoff TV2: bỏ "payload thắng", gửi QR cùng bank/STK → 422 `invalid_recipient` (D-070) |
| `deliverables/handoff/2026-11-28-tv2-group-trust-registry-k09.md` | Handoff TV2 (+ TV1 đọc registry): PUT group trust, GET registry, quyền ghi deny-by-default, bot phải kiểm admin Discord, câu hỏi K09 cho T-06d |
| `deliverables/handoff/2026-11-28-tv1-tv2-evidence-endpoint-k06.md` | Handoff TV1 + TV2: evidence endpoint, chỉ recipient, quyền gửi theo client, bot phải xác minh moderator trước `mod_confirmed`, `source_url`, câu hỏi cho T-06d |
| `deliverables/codex-inbox/README.md` | Quy ước và mẫu ghi chú cuối phiên của Codex; file đã nhập chuyển sang `processed/` |
| `sources/00-project-brief.md` | Brief dự án, nguồn sự thật (chỉ đọc) |
| `sources/contract-v0.1.md` | Integration Contract v0.1; §3 đã bị brief §5 thay thế (chỉ đọc) |
| `sources/pipeline-revised.md` | Sơ đồ Mermaid pipeline + ghi chú sau phân công mới (chỉ đọc) |
| `sources/01-harness-prompts.md` | Bộ prompt dựng harness 4 bước (chỉ đọc) |

## 2. REPO — `FraudWaveAI\safetransfer\` (module TV3 trong monorepo, D-093)

**Git root sản phẩm (monorepo):** `FraudWaveAI\`, remote `origin` = `github.com/ThanhNhanNguyen2508/FraudWaveAI`, nhánh `main` = `8f56db8` [ĐÃ XÁC MINH 01/12]. Ba module, mỗi module có `pyproject.toml`, `.gitignore`, `.env.example` riêng; gốc chỉ có `README.md`:

| Thư mục | Chủ | Nguồn import [ĐÃ XÁC MINH bằng tree hash 01/12] | Agent TV3 |
| --- | --- | --- | --- |
| `safetransfer/` | TV3 | = tree của `tv3/main` `b022fb6` (PR #1 `tv3/screening-cache-isolation` + `docs/demo-script.md`), subtree từ `69eaa9e` + merge | Đọc/sửa (= REPO) |
| `discord/` | TV2 | = tree `e8dcd86` (`vqvbku24/TV2`, `discord-foundation`; bản đã audit chéo) | Chỉ đọc (deny Edit trong settings) |
| `guardian/` | TV1 | = tree `26afd66` (`danny2507/fraudweave-guardian` `main`) | Chỉ đọc (deny Edit trong settings) |

Repo SafeTransfer cũ (local `Source code-SafeTransfer\FraudWaveAI-Momo`, remote đổi tên `FraudWaveAI_SafeTransfer`) và bản tham chiếu `Integration_References\TV2` là **lịch sử**, không còn là nơi làm việc; migration nghiệm thu PASS (D-094); **TV3 đã xoá cả hai thư mục** (kiểm 01/12, phiên 26), chỉ còn là provenance trong tài liệu cũ. Danh sách file dưới đây giữ nguyên, đường dẫn tương đối với `safetransfer/`. SHA nhánh `tv3/*` cũ vẫn có trong lịch sử monorepo.

| Đường dẫn | Nội dung |
| --- | --- |
| `README.md` | Mục tiêu, quick start, sơ đồ Mermaid, layout, trạng thái contract, privacy (tiếng Anh) |
| `AGENTS.md` | ≤ 40 dòng cho đồng đội/agent: layout, lệnh, 8 quy tắc (không trỏ tới HARNESS) |
| `pyproject.toml` | Project `fraudweave` (hatchling, version lấy từ `__init__`), deps fastapi + uvicorn, dev: pytest, ruff, httpx2; cấu hình ruff/pytest |
| `.python-version` | `3.11` cho uv |
| `uv.lock` | Lockfile do `uv sync` sinh (commit; không bị `.gitignore` chặn) |
| `.gitignore` | Theo git-workflow §3 (secrets, Python/uv, caches, tmp, editor) |
| `.env.example` | Placeholder: APP_MODE, FW_HMAC_KEY, DATABASE_URL, POSTGRES_PASSWORD, API_KEYS |
| `docker-compose.yml` | Postgres 16 local cho dev/test; bắt buộc có `POSTGRES_PASSWORD` trong `.env` |
| `src/fraudweave/__init__.py` | `__version__` (nguồn version duy nhất) |
| `src/fraudweave/api/main.py` | `create_app()` + mount router dưới `/v1` |
| `src/fraudweave/api/routers/health.py` | `GET /v1/health` → `{status, app_version, policy_version, contract_version}`, không cần key, không bị rate limit (T-25) |
| `src/fraudweave/api/rate_limit.py` | `RateLimiter` sliding window trong bộ nhớ, 60 req/phút/client (contract §7); `enforce_rate_limit` trong `deps.py` → 429 `rate_limited` + `Retry-After` (T-25); `ConcurrencyGate`: tối đa 1 QR decode đang xử lý hoặc chờ mỗi client, khoá là tên client, không phải key thô (T-12, D-055) |
| `src/fraudweave/common/contracts.py` | Pydantic contracts §4.2 + transfer-risk (K03) + evidence (K05); marker K06/K07 (T-05) |
| `src/fraudweave/api/errors.py` | Error envelope §7: `ApiError`, `ErrorCode`, handlers (T-05) |
| `src/fraudweave/api/openapi.py` | Sinh OpenAPI kèm mọi contract model (T-05) |
| `scripts/export_openapi.py` | Ghi `contracts/openapi.json`; `--check` để kiểm drift (T-05) |
| `contracts/openapi.json` | OpenAPI sinh tự động (T-05) |
| `tests/contract/test_{models,errors,openapi,privacy}.py` | Contract tests T-05 (privacy: STK thô không lọt vào log/response/error) |
| `src/fraudweave/common/golden.py` | Model `GoldenCase`/`GoldenExpected` + `load_golden_cases()` cho golden fixtures (T-06) |
| `contracts/fixtures/transfer/*.json` | 12 golden case G1, G2, R1–R4, A1–A4, Y1, E1 (A4 ngoài contract §8, proposed D-040); có `*_forbidden`, `evidence_verified_min` (synthetic, STK dải `999000…`; A3 dùng A′ `9990000000010` để không trùng request G1), expected dạng "phải chứa" (T-06) |
| `contracts/CONTRACT_STATUS.md` | Bản sao gọn K01–K12 (tiếng Anh) cho đồng đội + ghi chú K03 cho consumer (T-06) |
| `tests/contract/test_fixtures_schema.py` | Fixture parse được, khớp bảng golden, bất biến "Xanh cần claim", bản sao status khớp marker (T-06) |
| `.gitattributes` | `contracts/**/*.json` luôn LF (test so byte của openapi.json) |
| `src/fraudweave/common/banks.py` | Bảng ngân hàng (T-07; T-39, D-104(C)/D-105): `Bank` (code, `institution_type`, `decode/transfer/lookup_supported`, `verification`, `bin_source`), `BankTable` (`banks` = 58 mục được chấp nhận, `all_institutions` = 76, `snapshot`), kiểm va chạm trên mọi mục kể cả mục bị từ chối, `load_bank_table` bắt buộc đủ shape v2; khớp chính xác |
| `src/fraudweave/common/data/bank_aliases.json` | Snapshot `api.vietqr.io/v2/banks` 76 mục (T-39: ngày 2026-12-02, SHA-256, version), cờ capability, `bin_source` (10 BIN cũ SBV PRIMARY, 66 mục VietQR SECONDARY); eval 0.2 theo dõi file này như external (drift chủ ý) |
| `tests/unit/test_bank_registry_v2.py` | T-39: 10 ngân hàng cũ không đổi, key input `acct:{bin}:{account}`, round-trip encode/parse + parity QR/nhập tay cho 58 mục, 18 mục bị từ chối + BIN vắng mặt → `unknown_bank`, luật `institution_type`, snapshot SHA/76/ngày ghim cứng |
| `src/fraudweave/common/normalize.py` | Chuẩn hoá STK (`normalize_account_number`), che số (`mask_account`), `normalize_manual_recipient()` → `NormalizedRecipient`; `InvalidRecipientError` (T-08) |
| `src/fraudweave/common/hashing.py` | `recipient_key()` HMAC-SHA256, `hmac_key_from_env()`, `InvalidHmacKeyError` (T-08) |
| `tests/conftest.py` | Fixture `hmac_key` giả; `qr_image`, `two_codes_image`, `adversarial_png` (lưới QR 1200 px ~23 KB làm OpenCV chạy ~15 s) sinh ảnh synthetic (byte mode, vì OpenCV không đọc UTF-8 ở chế độ trộn) |
| `src/fraudweave/safetransfer/policy.py` | Decision table thuần: `PolicyInput` (kiểm nhất quán; T-41 thêm `historical_verified`, `screening_state`, `lookup_status`, thuộc tính `claim_absent`), `decide()` → `PolicyDecision`, `POLICY_VERSION = st-policy-0.3` (luật 3b, 5b, reason lookup ở luật 6, `screening_expired` mọi verdict), `never_asks_transfer()` (T-17, T-41) |
| `src/fraudweave/common/reasons.py` | Reason codes + toàn bộ copy tiếng Việt cho người dùng (`message_vi`, `build_contradiction`) (T-17) |
| `tests/unit/test_{policy,reasons}.py` | Golden inputs viết tay + 7 luật + bất biến chạy vét cạn 7.290 tổ hợp (T-17) |
| `src/fraudweave/common/text.py` | `normalize_text()` chuẩn hoá alias (chữ thường, bỏ dấu, gộp khoảng trắng); T-18 dùng lại |
| `src/fraudweave/common/vietqr/encode.py` | `encode_vietqr(bank_bin, account_no, *, amount, memo)` → payload + CRC, nghịch đảo của parser; cùng phạm vi D-042/D-043; tag theo thứ tự ID tăng dần, `01` = 11 (tĩnh) hoặc 12 (có amount) (T-11) |
| `src/fraudweave/common/vietqr/decode_image.py` | `decode_qr_image(bytes) -> str`: kiểm kích thước, chữ ký PNG/JPEG, số pixel từ header (chống ảnh nén "bom"), rồi OpenCV `QRCodeDetector` (trình đọc đa + đơn); từ chối ảnh có hai mã hoặc một mã không đọc được; lỗi `InvalidImageError` thông báo cố định (T-12) |
| `src/fraudweave/api/qr_decoder.py` | `ProcessQrDecoder`: decode trong process con (AnyIO `to_process`, `cancellable=True`), 2 worker, timeout 3 s kill thật, hàng đợi chặn (4 chờ, 2,0 s), lỗi `QrDecodeTimeout`/`QrDecoderOverloaded`/`QrDecoderUnavailable`; ghi giới hạn worker kế thừa môi trường (T-12, D-054) |
| `src/fraudweave/api/routers/qr.py` | `POST /v1/qr/decode`: parser multipart tự dựng (đếm byte thật, giữ file trong bộ nhớ, không ghi đĩa) để auth + rate limit + kiểm Content-Length chạy **trước** khi đọc body; dùng lại `normalize_recipient`; gate 1 decode mỗi client (429 + `Retry-After: 3`), đã xác định ảnh/mã hỏng → 422, quá tải/timeout/worker chết → 503; trả `QrDecodeResponse`, `Cache-Control: no-store` (T-12, D-054) |
| `tests/unit/test_qr_decoder.py`, `tests/contract/test_qr_endpoint_{resources,pool}.py` | T-12: tiến trình thật (psutil): kill khi quá hạn, slot trả lại, hủy request, hàng đợi chặn, worker chết, không sót tiến trình; đếm byte khi `Content-Length` nói dối, ngắt kết nối, không file tạm; transfer-risk nhanh khi 2 worker bận; `ConcurrencyGate` (giữ chỗ từ lúc nhận request, nhả khi thành công/lỗi/timeout/huỷ, khoá là tên client) |
| `tests/unit/test_decode_image.py`, `tests/contract/test_qr_endpoint.py` | T-12: ảnh PNG/JPEG sinh từ T-11, giới hạn dung lượng/pixel, ảnh hỏng, không QR, 2 mã, không phải VietQR, 12 fixture QR lỗi → cùng mã lỗi như transfer-risk, auth, rate limit riêng, quyền riêng tư, OpenAPI |
| `scripts/gen_demo_qr.py` | Ghi 3 ảnh PNG QR demo (STK synthetic của golden G1, R1, G2) vào `out/demo_qr` (git-ignored); từ chối STK ngoài dải `999000` (T-11) |
| `tests/unit/test_{vietqr_roundtrip,gen_demo_qr}.py` | T-11: `parse(encode(x)) == x` cho cả 10 BIN, khớp Q01/Q03 từng byte và Q02 theo nội dung, lỗi đầu vào, script (PNG hợp lệ, không in STK) |
| `tests/unit/test_evidence_origin.py` | T-27 (D-088): nguồn gốc evidence do server quyết (dải `999000`, cả QR), `curated_feed`/`public_warning` trên STK synthetic → 400, grant `mod_confirmed`, `vietqr_account_number`; Postgres: vòng đời Báo cáo → Vàng → Xác nhận → Đỏ trên cùng STK `9990000000900` + cùng `scam_type`, live bỏ qua, gộp bị từ chối hai chiều |
| `src/fraudweave/common/vietqr/parse.py` | `parse_vietqr(payload, hmac_key)` → `NormalizedRecipient`; `InvalidQrError` (T-10); `vietqr_account_number(payload)` dùng chung đường parse, STK chỉ trong bộ nhớ (T-27, D-088) |
| `contracts/fixtures/qr/*.json` | 17 payload VietQR synthetic (Q01–Q05 hợp lệ, Q10–Q21 lỗi) + kết quả mong đợi (T-10) |
| `tests/unit/test_vietqr_parse.py`, `tests/contract/test_qr_fixtures.py` | Test parser và fixture QR, trích ID `VQ-xx` (T-10) |
| `src/fraudweave/common/vietqr/crc.py`, `tlv.py` | CRC-16/CCITT-FALSE (`append_crc`, `crc_matches`) và TLV EMVCo (`parse_tlv`, `encode_tlv`, `TlvError`) (T-09) |
| `tests/unit/test_{banks,text,crc,tlv}.py` | Test T-07 và T-09, trích ID `VQ-xx` |
| `tests/unit/test_{normalize,hashing}.py` | Test T-08: separators, 6–19 số, số 0 đầu, mask, vector hồi quy HMAC, không log/echo STK |
| `docs/vietqr-spec-notes.md` | T-07a: quy tắc parse VietQR VQ-01…VQ-14 (mỗi dòng có `source_url` + nhãn PRIMARY/SECONDARY/LOCAL), nguồn BIN (NHNN 31/12/2023 + VietQR.IO), cảnh báo alias ngân hàng |
| `tests/unit/test_vietqr_spec_notes.py` | Mỗi dòng VQ có nhãn + https source; BIN 6 số `9704…` không trùng (T-07a) |
| `tests/unit/test_health.py` | Test health: đủ 3 version, không cần key/cấu hình (T-25) |
| `tests/unit/test_rate_limit.py` | Test limiter (cửa sổ trượt, Retry-After, tách client) + 429 trên `transfer-risk` (T-25) |
| `alembic.ini` | Cấu hình Alembic; URL không nằm trong file (T-14) |
| `migrations/env.py`, `script.py.mako`, `versions/0001_initial_schema.py` | Alembic: env đọc `DATABASE_URL` hoặc URL do test truyền; migration đầu tạo 8 bảng + bật RLS (T-14) |
| `src/fraudweave/storage/db.py` | `to_sqlalchemy_url` (psycopg 3), `database_url_from_env`, `make_engine`, `make_session_factory`; không kết nối lúc import (T-14) |
| `src/fraudweave/storage/models.py` | SQLAlchemy: `orgs`, `org_official_accounts`, `groups`, `group_anchors`, `group_fund_accounts`, `evidence`, `evidence_reporters`, `audit_log`; CHECK cho enum, `rk_`, `public_warning` cần `source_url`, simulation (T-14) |
| `tests/unit/test_db.py`, `test_migrations.py` | T-14: URL/model hygiene (không cần DB); migration upgrade/downgrade, drift, RLS, ràng buộc trên Postgres local (cần `FW_TEST_DATABASE_URL` tên `*_test`, không thì skip) |
| `data/seed/{orgs,groups,evidence}.json` | Seed synthetic cho 12 golden (3 org, 1 group, 3 evidence); STK dải `999000…`, mọi bản ghi `synthetic: true`, `source_url` là `example.invalid` (T-15) |
| `src/fraudweave/storage/seed.py` | `load_seed()` (pydantic, `extra=forbid`) + `apply_seed()` idempotent; tính `recipient_key` trong bộ nhớ, chỉ ghi key + số đã che (T-15) |
| `scripts/seed_db.py` | CLI nạp seed (cần `DATABASE_URL`, `FW_HMAC_KEY`); chỉ in số lượng (T-15) |
| `src/fraudweave/registry/repository.py` | `find_org_by_claim` (khớp chính xác sau `normalize_text`, trùng 2 org → None), `get_org`, `get_group_trust`; trả dataclass frozen (T-16) |
| `src/fraudweave/evidence/repository.py` | `lookup_account_evidence`: bỏ retracted/hết hạn; simulation chỉ tính ở `mode=demo` (như verified, `demo_data_used`); top 3 record (T-16) |
| `tests/unit/test_seed.py`, `test_repositories.py` | T-15/T-16 (phần DB cần `FW_TEST_DATABASE_URL`); `tests/conftest.py` có fixture `test_database_url`, `alembic_config`, `clean_db` dùng chung |
| `data/mock/name_inquiry.json` | Name inquiry mock: 5 tài khoản synthetic (STK `999000…`) → `holder_type`; không có trong file = `unknown` (T-18) |
| `src/fraudweave/safetransfer/name_inquiry_mock.py` | `NameInquiryMock.from_file` (pydantic, tính key trong bộ nhớ), `UNKNOWN_HOLDER` (T-18) |
| `src/fraudweave/safetransfer/account_lookup.py` | T-40 (D-104(G), contract Casso chính thức 02/12): `LookupResult`/`LookupStatus` (`ok`, `account_invalid`, `unsupported_bank`, `not_applicable`, `timeout`, `quota_exhausted`, `unavailable`, `auth_error`, `disabled`), `CassoAccountLookup` (token `/oauth/token` cache theo `expires_in`, `/paykit/v1/lookup` với `bin` kiểu số + `accountNumber` chuỗi 6–19 số; mã 00 ok, 42/21 `account_invalid` (không phải bằng chứng lừa đảo), 41/22 `unsupported_bank`, 10 `unavailable`, 43/45/502/503 retry tối đa 1 lần trong deadline + quota, 503 `upstream_not_configured` mở breaker), `DisabledAccountLookup`, `MockAccountLookup`, `GuardedAccountLookup` (mỗi request lookup gửi đi tính một slot kể cả retry; token không tính; quota 5/phút + 30/ngày mỗi client, 50/ngày toàn cục, ngân sách + dự trữ; bộ đếm trong bộ nhớ, reset khi restart, một worker); không log/repr tên, STK, secret, token; chưa nối vào verdict (T-41/T-42) |
| `tests/unit/test_account_lookup.py`, `tests/integration/test_casso_live.py` | T-40: 125 test không mạng (kiểu JSON, mapping mã/HTTP, retry một lần, token, deadline, guard, quota, privacy, config); test Casso thật skip trừ khi `FW_CASSO_LIVE_TEST=1` + credential + BIN/STK thử của TV3, tối đa 2 lượt (khi có retry), không in tên/token/STK |
| `src/fraudweave/safetransfer/claim_providers.py` | `resolve_declared_claim`, `resolve_claim` (screening_id thắng, lạ/hết hạn → bỏ qua + `screening_expired`), `InMemoryScreeningCache` stub K07 (T-18) |
| `docs/demo-script.md` | T-36(a) (01/12): kịch bản demo SafeTransfer độc lập, tiếng Anh, demo mode: Part A golden G2/R3/EVN-demo, B upload QR (3 ảnh `gen_demo_qr`), C registry thật tuỳ chọn (không có STK/đường dẫn staging), D fail-closed + rate limit, limitation, run log (chưa chạy thử) |
| `tests/unit/test_screening_cache.py` | T-26 (D-081, N2): vòng đời cache (TTL, không gia hạn khi đọc, dùng lại), entry theo mode (sai mode = ID lạ, không evict), copy sâu, dọn hết hạn; 3 test `resolve_claim` cần Postgres. `claim_providers.py`: `put`/`get` có `mode` bắt buộc; T-31 (X8, D-099): lock, sửa tại chỗ, trần `MAX_SCREENING_ENTRIES` 20.000 evict cũ nhất, `__len__`; test ghi song song 8×500, trần, re-put |
| `tests/unit/test_app_screening_cache.py` | T-31 (X3, D-099): mỗi app đúng một `app.state.screening_cache`, cache inject được, service dựng lười dùng đúng instance (kể cả khi bị thay trước request đầu), `src/` không import Guardian/torch; không cần DB |
| `tests/unit/test_app_lifespan.py` | T-29 (sửa leak): rời `with TestClient(app)` thì lifespan dispose `app.state.engine` đúng 1 lần (engine giả), app chưa mở engine start/stop sạch; không cần DB. Bằng chứng hồi quy chính là assert teardown của fixture `sid_page` trong `tests/golden/test_web_check.py` (pool không còn kết nối) |
| `tests/golden/test_screening_cache_hook.py` | T-31 (X3): Postgres, không inject service: ghi qua `app.state.screening_cache.put(..., mode=)` → `transfer-risk` Xanh như golden G1 với `claim_used.source=discord_message`; lệch mode / ID lạ / hết hạn → `screening_expired`, không Xanh |
| `src/fraudweave/safetransfer/service.py` | `TransferRiskService.assess`: normalise → claim → evidence → name inquiry → `decide` → response + audit; lỗi DB = `ApiError` 503 (T-19) |
| `src/fraudweave/config.py` | `Settings.from_env` (DATABASE_URL, FW_HMAC_KEY, API_KEYS, FW_NAME_INQUIRY_FILE tuỳ chọn), `parse_api_keys`, `client_for_key` so sánh hằng thời gian; secret không hiện trong repr (T-19) |
| `src/fraudweave/api/deps.py`, `routers/transfer.py` | `require_api_key` (`X-API-Key`), T-31: `init_app_state`/`create_app(screening_cache=)` tạo một `app.state.screening_cache`, `get_service` dựng lười (thiếu cấu hình = 500, không có verdict), `POST /v1/transfer-risk`; `api/main.py` có `create_app(settings, service)` (T-19); từ T-21 `deps.py` có `get_evidence_service` và engine dùng chung cho hai service |
| `tests/golden/test_golden_preconditions.py` | T-20: không cần DB; đối chiếu từng điều kiện tiền đề của 12 golden theo SPEC §5 với seed, name inquiry mock và fixture (R2 cá nhân + org không `never_asks`, R3 cùng group G2, R4 `never_asks=[transfer]`, A2/A4/Y1, A3 official + verified...) |
| `tests/golden/test_transfer_golden.py` | 12 golden qua HTTP trên Postgres thật (Gate G1: G1, R1, Y1, E1) (T-19) |
| `src/fraudweave/evidence/ingestion.py` | `EvidenceIngestionService.ingest(request, request_id, client)` (T-21, K05; marker K06): **Source Authorization** (client từ API key, mặc định từ chối trừ `user_report`, grant qua `FW_EVIDENCE_GRANTS` trong `config.py`), kiểm `source_url` (không credentials/query/fragment), simulation chỉ dải `999000…`, status do server đặt từ `source`, dedup `(key, scam_type)` bằng INSERT ON CONFLICT + `FOR UPDATE`, merge chỉ nâng status, reporter mới gia hạn unverified, `retracted` không đổi, simulation không trộn với real; chỉ indicator `recipient`; lỗi DB = 503 (D-057 đề xuất) |
| `src/fraudweave/evidence/lifecycle.py` | TTL verified 180 ngày / unverified 30 ngày / simulation 2999-12-31, `expires_at()`; dùng chung với seed (T-21) |
| `src/fraudweave/api/routers/evidence.py` | `POST /v1/evidence`: `enforce_rate_limit`, 201 mới / 200 merge, `X-Request-Id` (T-21) |
| `tests/unit/test_ingestion.py`, `tests/contract/test_evidence_endpoint.py` | T-21: quy tắc không cần DB (status, TTL, 400 trước DB, 503 không lộ STK) + 29 test cần Postgres (merge, race 6 luồng, 2 test ép nhánh lost-race, retracted, simulation, hết hạn sống lại, gia hạn, report độ tin thấp không đổi provenance); endpoint: 201/200, 401, 429, 400/422 không echo input, OpenAPI |
| `src/fraudweave/registry/service.py` | `GroupTrustService.put` (T-22, marker K09): quyền ghi deny-by-default (`FW_GROUP_TRUST_WRITERS`), thay toàn bộ anchors + fund accounts, nhóm synthetic không sửa được; `OrgRegistryService.search`; lỗi DB = 503 (D-060 đề xuất) |
| `src/fraudweave/api/routers/groups.py`, `routers/registry.py` | `PUT /v1/groups/{guild_hash}/trust` (path `g_...`), `GET /v1/registry/orgs?q=`; đều `enforce_rate_limit` (T-22) |
| `tests/unit/test_group_trust_service.py`, `tests/contract/test_{groups,registry}_endpoint.py` | T-22: quyền ghi, hash sai dạng/Discord ID thô, 400/422 không echo, nhóm synthetic bị khoá, thay toàn bộ, đua ghi, claim khớp quỹ khai → Xanh, tìm kiếm không phân biệt dấu; phần cần Postgres: 26 test (gồm test ép tranh chấp khoá) |
| `tests/golden/test_live_isolation.py`, `tests/unit/test_live_demo_wiring.py` | T-22a: 11 golden gửi `mode=live` không nhận gì từ org/nhóm/holder synthetic, không Xanh khi có claim; `mode=demo` vẫn đúng verdict; wiring `mode` + Name Inquiry Mock chỉ ở demo (5 test không cần DB); `claim_providers`/`repository` có tham số `include_synthetic`, `mode` bắt buộc ở `resolve_claim` |
| `src/fraudweave/api/web_guard.py`, `web_models.py`, `routers/web.py` | T-29 (D-100): `WebCheckRequest.screening_id` (pattern `scr_`+22, marker K10), `post_check` chuyển ID vào `TransferRiskRequest`, claim form làm fallback. T-23 (D-064): trang `/web` và API riêng `/web/api/{config,check,qr,orgs}`, ngoài `/v1` và OpenAPI; `FW_WEB_MODE` off/demo/live do server quyết, guard Origin + `X-Requested-With`, khách = HMAC(IP) có tiền tố tách miền (không tin `X-Forwarded-For`), ngân sách theo khách và toàn trang, gọi thẳng `post_transfer_risk`/`post_qr_decode`; `RateLimiter` có trần số khách và dọn bucket hết hạn |
| `src/fraudweave/api/web_body_limit.py` | T-23: middleware chỉ cho `POST /web/api/check`: guard không cần body chạy trước, `Content-Length` khai báo, đếm byte thật, 413 khi > 16 KiB, phát lại body; `/web/api/qr` và `/v1` không đổi |
| `src/fraudweave/eval/{__init__,dataset,scoring,runner}.py` | T-24: model file eval (ca, design, nhãn có phiếu L1/L2, FREEZE), kiểm tra freeze bằng SHA-256, chấm điểm (accuracy, valid/invalid, Xanh sai, Đỏ sai, sạch/nhiễu, đồng thuận labeler, kappa), runner qua HTTP/ASGI trên DB `_test` rỗng, đồng hồ cố định; không bao giờ ghi file |
| `src/fraudweave/eval/supplemental.py`, `scripts/run_eval_v03.py` | T-41: runner bộ bổ sung 0.3 ở mức service (kiểm hash `FREEZE.json`, guard DB `_test` rỗng, dựng world, evidence từng ca với `scam_type` riêng, trạng thái screening cache, `MockAccountLookup` cho kênh web, đồng hồ cố định); `/web` qua HTTP thuộc T-42; script exit 2 khi freeze bị từ chối |
| `migrations/versions/0002_evidence_verified_history.py` | T-41 (D-104(F)): cột nullable `evidence.verified_history_until` giữ mốc verified khi dòng hết hạn bị báo cáo mới đặt lại; downgrade xoá cột; cột provenance dời T-43 |
| `contracts/fixtures/eval_history/r2-d071/` | T-41: snapshot baseline 0.2 revision 2 (`labels.json`, `FREEZE.json` giống từng byte bản live, `baseline-report.md` 165/165) |
| `tests/unit/test_{evidence_history,transfer_service_lookup,eval_supplemental}.py`, `tests/golden/test_eval_v03.py` | T-41: biên khung 730 ngày, revive, `demo_data_used` lịch sử synthetic; lookup ở service (live + `999000` không gọi, exception → `unavailable`, privacy, 503 sau lookup ok); freeze bộ bổ sung; Postgres 118/118. `test_policy.py` mở rộng vét cạn §4b.5; `test_eval_set.py` thành drift test 0.2 → 0.3 |
| `contracts/fixtures/eval_v03/` | T-41 (D-111): bộ eval bổ sung `st-policy-0.3` FROZEN: `cases.json` (118 ca, 14 nhóm A–N, chỉ dải `999000`/`999100`), `world.json` (org/nhóm/mock), `labels.json` (ground truth + phiếu L1 Opus/L2 Sonnet + phân xử P1–P9), `design.json` (nhóm, nhiễu, ý đồ), `FREEZE.json` (SHA-256 từng file); synthetic, nhãn AI-assisted, không phải held-out |
| `contracts/fixtures/eval_history/r1-d069/` | T-24: snapshot bất biến của revision 1 (D-069): `labels.json`, `FREEZE.json`, `baseline-report.md` (98,8%); revision 2 trỏ về bằng `supersedes` (D-071) |
| `tests/unit/test_config_env_isolation.py` | Test không phụ thuộc terminal: fixture `no_config_env` (`tests/conftest.py`) phủ mọi biến `Settings.from_env` đọc; tái hiện rò rỉ `API_KEYS` (401/503 thay vì 500) |
| `tests/unit/test_recipient_exclusive.py`, `tests/unit/test_eval_history.py` | D-070: QR + bank/STK → 422 trên transfer-risk, web check, evidence (không DB); D-071: snapshot r1 nguyên vẹn, r2 chỉ đổi `labels.json`, mọi thay đổi nhãn có bản ghi |
| `src/fraudweave/dataset/{__init__,handoff,approval}.py` | T-34-A1 (D-073): đọc handoff dataset thật từ `FW_DATASET_STAGING` (ngoài Git), kiểm SHA-256 mọi file, file lạ, path traversal, UTF-8, schema `extra=forbid` + kiểu chuỗi chặt (giữ số 0 đầu); lỗi/`repr` không chứa STK/payload; approval JSON mới (P3), template legacy rỗng = 0 duyệt |
| `src/fraudweave/dataset/validate.py` | T-34-A1: kiểm tra chỉ đọc bằng module product: định dạng STK, BIN, nhãn bank, decode PNG tách khỏi parse, parity key QR ↔ nhập tay, QR tĩnh, cờ staging; tham chiếu record/org/source, trùng BIN+STK/key, va chạm alias (seed + DB); `eligible` = class không phải excluded (standard hoặc restricted) + mọi kiểm tra (D-073 sửa 01/12); cảnh báo closed-world D-073(6); `approval_issues`; `db_collisions` trong transaction READ ONLY |
| `scripts/dataset_validate.py` | T-34-A1: in số đếm + `record_id` (không STK/payload/key/đường dẫn), `--approval`, `--check-db` (cần `DATABASE_URL` + `FW_HMAC_KEY` thật); exit 1 khi có issue |
| `tests/unit/test_dataset_{handoff,validate,validate_script}.py` | T-34-A1: handoff synthetic (fixture `handoff_content`/`synthetic_handoff`/`handoff_writer` trong `tests/conftest.py`, dải `999000`, PNG sinh lúc chạy); 2 test Postgres (va chạm, READ ONLY); 1 test dữ liệu thật v1.1 chỉ chạy khi có `FW_DATASET_STAGING` (số đếm, không dữ liệu) |
| `src/fraudweave/dataset/importer.py` | T-34-A3 (D-074): `build_import_plan` thuần (kiểm lại handoff + approval, org chỉ khi có tài khoản được duyệt, `source_url` đại diện, từ chối dải `999000`), `apply_plan` trong transaction của caller (LOCK, so sánh unchanged/xung đột, chỉ INSERT, không xoá, không evidence) |
| `scripts/dataset_import.py` | T-34-A3: dry-run mặc định, `--apply` một transaction; cần `DATABASE_URL` + `FW_HMAC_KEY` thật; in số đếm + `record_id`; lỗi DB chỉ in tên loại lỗi |
| `tests/unit/test_dataset_importer.py` | T-34-A3: plan (không DB, dải `999100` qua fixture `importable_handoff_content`), script; Postgres: ghi + idempotent, dry-run không ghi, xung đột không ghi gì, alias trùng seed, tài khoản của org khác, verdict Xanh/Đỏ C2 ở demo và live |
| `scripts/run_eval.py` | T-24: chạy eval đã freeze, dòng đầu là cảnh báo synthetic, báo cáo vào `out/eval/` |
| `scripts/freeze_eval.py` | T-24: ghi `FREEZE.json` (SHA-256 mọi file eval, policy, `evaluation_instant`, tuổi seed, HARNESS/REPO revision, hash `bank_aliases.json`); không ghi đè freeze cũ, từ chối file CRLF |
| `contracts/fixtures/eval/` | T-24: `cases.json` (165 ca, chỉ đầu vào), `design.json` (nhiễu + chủ đề, không đưa cho labeler), `seed/{current,aged_45d,aged_200d}/`, `holders.json`, `labels.json` (nhãn AI-assisted + phiếu L1/L2 + ghi chú phân xử), `FREEZE.json` (D-069, đã freeze 29/11) |
| `tests/unit/test_eval_{dataset,scoring,freeze}.py`, `tests/golden/test_eval_{set,runner}.py` | T-24: dữ liệu (≥150 ca, ≥30% nhiễu, dải synthetic, alias), khoá freeze, guard DB, chấm điểm; test Postgres ≥95% và 0 Xanh sai chỉ chạy sau freeze |
| `tests/unit/test_run_eval_script.py` | T-33: `scripts/run_eval.py` in cảnh báo synthetic tiếng Việt không crash trên stream cp1252 hoặc stream không có `reconfigure` (không cần DB). `scoring.py` T-33: `clopper_pearson` (log-space), `non_green_labels`, `green_wrong_reason`, phân tầng theo mode/topic/nhiễu |
| `web/safetransfer-check/{index.html,app.js,style.css}` | T-23: trang tĩnh mobile-first, không secret, không CDN, CSP chặt, chỉ DOM node/text, xoá kết quả cũ khi đổi input, Xám khác "Không kiểm tra được"; T-29 (D-100): đọc `#sid=` trước mọi lệnh mạng, xoá fragment bằng `replaceState`, ID chỉ trong bộ nhớ và body `/web/api/check`, khoá ô tự xưng khi ID hợp lệ, `parseSidFragment` thuần (Node check trong SANDBOX) |
| `tests/contract/test_web_{api,body_limit}.py`, `tests/unit/test_{web_guard,web_static}.py`, `tests/golden/test_web_check.py` | T-23: công tắc off, guard, mode do server quyết, giới hạn theo khách/toàn trang, QR, privacy, file tĩnh (không key/URL ngoài/innerHTML), ca mẫu = golden G2/R3; phần cần Postgres: 6 test (G2 Xanh, R3 Đỏ qua form, live cách ly); T-29: 8 test `#sid=` trên Postgres qua fixture `sid_page` (`with TestClient` + assert pool không còn kết nối sau teardown) |
| `tests/unit/test_{claim_providers,name_inquiry_mock,transfer_service,config}.py`, `tests/contract/test_transfer_endpoint.py` | T-18/T-19: alias chính xác, mock, service + audit + privacy + fail-closed, auth/envelope |
| `contracts/fixtures/normalize/n01_same_recipient_six_ways.json` | T-13: 1 người nhận synthetic (VCB `999000…0777`) viết 6 cách (4 nhập tay, 2 VietQR tĩnh, một có amount) → 1 `recipient_key`; khoá HMAC giả công khai trong file; 3 ca `must_differ`; TV1 chạy trong CI của họ |
| `tests/contract/test_normalize_fixtures.py` | T-13: tính lại key bằng `hmac` thư viện chuẩn (không dùng `hashing.py`), chạy `normalize_manual_recipient` + `parse_vietqr` trên từng input |
| `.gitkeep` | `src/fraudweave/integrations` (chưa dùng); `tests/golden/.gitkeep` còn sót dù thư mục đã có test (dọn khi tiện) |

| `src/fraudweave/common/identity.py` | T-37 (D-078, D-084): `guild_hash`, `member_hash`, `reporter_hash`; T-37b (D-095, D-096, done 02/12): `channel_hash` (`c_`, scope guild), không có `sender_hash` (= `member_hash`) (HMAC-SHA256, `FW_IDENTITY_HMAC_KEY`, tách domain, canonical Discord ID uint64); chỉ thư viện chuẩn, không import `fraudweave` (TV2 vendor được một file); không đọc `FW_HMAC_KEY`, không log. Nhánh `tv3/identity-helper` (T-37 done, D-085) |
| `contracts/fixtures/identity/ih01_identity_vectors.json` | T-37: fixture IH01 synthetic (khoá giả công khai, 10 vector + 3 vector `channel_hash` T-37b, `must_equal`/`must_differ`, 10 ID sai); TV1/TV2 chạy trong CI; LF |
| `tests/unit/test_identity.py`, `tests/contract/test_identity_fixtures.py` | T-37: 13 nhóm test (tất định, cô lập guild, reporter chung, tách domain, canonical, khoá, privacy, định dạng, validator, endpoint group trust không DB, không hồi quy N01, tự đứng một mình); contract test tính lại IH01 độc lập bằng `hmac` chuẩn |

Chưa có (theo PLAN): `.worktreeinclude`, `scripts/new_worktree.ps1`, `check_prepush.ps1` (T-04b).

## 3. SANDBOX — `Test-for-agent\`

Hiện trống. Mỗi thử nghiệm là một thư mục `YYYY-MM-DD-<slug>/` có README 3 dòng; ghi một dòng vào đây khi tạo.

| Đường dẫn | Nội dung |
| --- | --- |
| `2026-12-01-guardian-compat/` | Final audit: chạy test `guardian/` với lock TV1 (57 pass) và với `safetransfer` hiện tại (3 fail, `put()` thiếu `mode`), bản vá thử `guardian-mode-patch.diff` (57 pass), test `discord/` (44 pass); bản sao lấy bằng `git archive`, venv riêng (~270 MB, xoá được) |
| `2026-12-02-fresh-clone/` | Fresh Clone Readiness Audit: clone GitHub `922bf3e`, Postgres riêng (project `fwfresh`, cổng 55432, secret ngẫu nhiên sandbox), full test SafeTransfer, Guardian nguyên trạng / X2 / X2+X1 thử, Discord 44 pass (mock), app gộp shared cache trên Postgres; T-33 audit: `eval-run.log` (eval r2 165/165 trên Postgres sandbox); ~1 GB venv, xoá được |
| `2026-12-02-t41-eval-authoring/` | T-41: `gen_cases.py` (sinh 118 ca eval bổ sung 0.3, chạy bằng venv REPO để lấy payload VietQR), `design.json` (nhóm/nhiễu/ý đồ, ẩn với labeler), `ref_labels.py` + `ref_labels.json` (nhãn tham chiếu tác giả theo SPEC, không import code sản phẩm) |
| `2026-12-02-t41-labeling/` | T-41: `packet/` (brief, SPEC trích §4/§4.1/§4b, `world.json`, `cases.json`; hash `packet.sha256`), `L1/` (Opus), `L2/` (Sonnet), agreement/adjudication sau khi có đủ nhãn |
| `2026-12-02-t29-fragment/` | T-29: `check_fragment.mjs` trích đúng khối `parseSidFragment` từ `app.js` (giữa marker `sid-fragment:begin/end`) và chạy 19 ca trên Node v24 (rỗng, `#sid=`, 21/23 ký tự, ký tự lạ, `%2F`/`+`, nhiều tham số, trùng `sid`); 19/19 pass |
| `2026-12-02-t31-mutants/` | T-31: mutant `put` cũ (dựng lại dict, không lock) chạy kịch bản 8×500 ghi song song: mutant mất entry 20/20 lần (tối đa 2732), code mới 0/20; `guardian-compat` chạy lại: Guardian (bản vá X1) 57 pass / 6 skip trên code T-31, `install_guardian` giữ cache TV3 |
| `2026-12-01-t26-mutants/` | Script mutation T-26 trên bản sao REPO: 4 mutant của screening cache (bỏ kiểm mode, gia hạn khi đọc, chia sẻ context, evict khi sai mode); không cần DB; agent đã chạy 4/4 killed |
| `2026-11-29-t24-eval-authoring/` | Script sinh ca/dữ liệu eval T-24, gộp nhãn L1/L2, dựng `labels.json` theo phân xử TV3, đối chiếu độc lập nhãn–dữ liệu (`check_labels.py`, tự cài quy tắc theo đặc tả); không chạy policy |
| `2026-11-29-t24-labeling/` | Gói đầu vào cho labeler (`packet/`), nhãn `L1/`, `L2/`, `agreement.json`, `adjudication.md`, `labels.draft.json`; chờ TV3 phân xử |
| `2026-11-28-t23-mutants/` | Script mutation T-23: 45 mutant của guard (Origin, Host), giới hạn body, mode, giới hạn, visitor id, CSP, config; không cần DB; agent đã chạy |
| `2026-11-28-t22a-mutants/` | Script mutation T-22a trên bản sao REPO: 24 mutant, 13 không cần DB (agent chạy) và 11 cần Postgres; TV3 đã chạy 24/24 killed |
| `2026-11-28-t22-db-mutants/` | Script chạy 3 mutant T-22 chỉ test DB bắt được (N13, N14, N16) trên bản sao REPO, cần Postgres; TV3 chạy, chưa chạy bởi agent |

## 4. WORKTREES — `worktrees\`

Worktree của **monorepo** cho phiên song song (`context/git-workflow.md` §5; REPO của phiên = `<worktree>\safetransfer`, D-093). Thư mục chưa tồn tại; script tạo khi cần. Mở hoặc đóng worktree thì sửa bảng này.

| Nhánh | Đường dẫn | Vùng module | Task | Agent | Giữ khoá contract? |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |
