# Audit contract chéo TV2 ↔ TV3 (K01–K12), chuẩn bị T-06d

> Ngày 2026-12-01, phiên 23 (Opus). Chỉ đọc, không sửa code TV2/TV3, không đổi trạng thái K nào.
> Nhãn: [ĐÃ XÁC MINH] = đã đọc source/đã chạy; [GIẢ ĐỊNH] = suy luận, TV3 cần duyệt; [CHƯA KIỂM CHỨNG] = chưa có nguồn hoặc chưa chạy.
> Phân loại: MATCHED (hai bên khớp, **không** có nghĩa FROZEN hay E2E) · MISMATCH · PARTIAL · STUB · PENDING OWNER · MISSING · VERIFIED E2E (không K nào đạt).

## Cập nhật sau review TV3 (01/12)

- TV3 chốt phần của mình ở D-077…D-083 (xem `context/decisions.md`). Đề xuất trong bài audit này về khoá `FW_ID_HMAC_KEY`, bỏ `s_`, `is_anchor` phía server, key riêng cho screening **không** còn hiệu lực; thay bằng D-078, D-079.
- Phát hiện thêm khi audit prompt T-06d [ĐÃ XÁC MINH đọc code `c7c4469`]:
  - **N1** (`evidence/ingestion.py:102-117`, `:254-265`): `mod_confirmed`/`user_report` cho STK dải `999000…` chưa có dòng nào tạo evidence **thật** (`is_synthetic=false`), có thể ra Đỏ C5 ở live. Đưa vào T-27 (D-080(5)).
  - **N2** (`safetransfer/claim_providers.py:57-75`): entry cache chỉ có `ClaimContext`, không có mode → có thể dùng chéo demo/live. Đưa vào T-26 (D-081(2)).
  - K09: server hiện chấp nhận `declared_accounts_only` + quỹ rỗng; seed golden và 3 seed eval không có nhóm rỗng. Xử lý ở Stage 3 (D-082(3)).
- Topology REPO: `main` = `69eaa9e` là tổ tiên trực tiếp của `c7c4469` (kém 1 commit T-34), chuỗi `tv3/*` tuyến tính.

## 0. Snapshot

| Repo | Nhánh | Commit | Ghi chú |
| --- | --- | --- | --- |
| TV3 REPO `FraudWaveAI-Momo` | `tv3/dataset-registry-import` | `c7c4469788bddf29106d096d89d4684f3030ef80` | Working tree sạch [ĐÃ XÁC MINH] |
| HARNESS | `main` | `e508d86` | Có thay đổi chưa commit ở `MAP.md`, `session-log.md` từ phiên trước |
| TV2 `vqvbku24/TV2` (bản local `Integration_References/TV2`) | `discord-foundation` | `e8dcd867b40341d96ac6fac78c7c9bd00f65b090` (30/11 14:14 +07) | Local khớp `origin/discord-foundation` theo lần fetch gần nhất; chưa fetch lại nên **chưa chắc remote không có commit mới hơn** [CHƯA KIỂM CHỨNG] |

Phạm vi đọc TV2: `README.md`, `docs/{contract-blockers,contract-confirmation-request,demo-runbook}.md`, toàn bộ `src/fraudweave_tv2/*.py`, `tests/*.py` (6 file, 43 hàm test, một hàm parametrize), `.github/workflows/ci.yml`, `pyproject.toml`, `.env.example` (template, không phải secret). Không đọc `.env`.

**Test TV2 chưa chạy** [CHƯA KIỂM CHỨNG]: lệnh tạo venv tạm ở scratchpad để chạy pytest bị auto-mode chặn. Mọi kết luận về test TV2 dưới đây dựa trên **đọc source test**. TV3 có thể chạy theo README của TV2 (`py -3.11 -m venv .venv`, `pip install -e ".[dev]"`, `pytest -q`), lưu ý lệnh này ghi `.venv` vào thư mục reference.

TV1: **không có source code** trong workspace. Mọi điểm về TV1 là câu hỏi, không suy đoán implementation.

## 1. TV2 hiện có gì (tóm tắt)

- Bot `discord.py` một process (`main.py`), gọi API TV3 qua `ApiClient` (`api.py`): HTTPS bắt buộc ngoài localhost, `X-API-Key`, `X-Request-Id` tự sinh, không retry, timeout 5 s (QR 35 s), 5xx/timeout → `ApiFailure` → câu "Không kiểm tra được lúc này; chưa có kết quả đánh giá." (`api.py:52-66`, `:141-160`).
- Lệnh: `/transfer` (mở Web Check, không truyền ID), `/report` (`user_report`), `/confirm` + nút "Moderator xác nhận" (`mod_confirmed`), `/setup` (admin, thay toàn bộ), `/check-qr` (decode → transfer-risk chỉ bằng `vietqr_payload`).
- Guardian: mọi tin nhắn trong kênh allowlist → `POST /v1/screen` **cùng `API_BASE_URL` và cùng API key** với TV3 (`api.py:169-176`). Hiện luôn fail-closed vì `UnconfiguredIdentityProvider` (`identity.py:31-43`).
- Giới hạn cục bộ: 10 req/phút/user, 3 QR/phút/user, 60 req/phút toàn bot, 1 QR decode đồng thời + 4 chờ, chống trùng event 10 phút (`services.py:41-45`, `limits.py`).
- Không có Banking Simulator trong source [ĐÃ XÁC MINH: không file nào ngoài `src/fraudweave_tv2/` 11 module]. Không deploy, không token, chưa gọi API thật lần nào (`docs/contract-blockers.md:41`).

## 2. Ma trận K01–K12

| K | Trạng thái HARNESS | TV3 thực tế | TV2 thực tế | Phân loại | Owner quyết |
| --- | --- | --- | --- | --- | --- |
| K01 | DRAFT-TV3 | `recipient_key` có; **không có helper nào cho `guild/channel/sender/member/reporter_hash`**, chỉ có regex `g_`/`m_`/`r_` | `IdentityProvider` interface + stub luôn raise | **MISSING** (identity) · recipient_key MATCHED | TV3 (+ TV1 dùng) |
| K02 | DRAFT-TV3 | `/v1/qr/decode` chạy thật | Gửi đúng multipart `image`, PNG/JPEG theo chữ ký, 5 MiB, 1 decode/lúc, đọc `Retry-After` | **MATCHED** | TV3; TV2 (giữ `/check-qr`?) |
| K03 | DRAFT-TV3 | `/v1/transfer-risk` chạy thật | Model con của response TV3, D-070 ở tầng model, `mode="live"` cứng | **MATCHED** (2 điểm nhỏ) | TV3 |
| K04 | DRAFT-TV3 (v2 proposed) | `st-policy-0.2` | Chỉ render verdict server | **MATCHED** · bảng chờ duyệt = PENDING OWNER | Cả nhóm |
| K05 | DRAFT-TV3 | `/v1/evidence` chạy thật | Request/response khớp schema (tập con `source`) | **MATCHED** | TV3 |
| K06 | PENDING | Grants deny-by-default, không có retract/idempotency | `user_report` gửi được (thiếu `reporter_hash`); `mod_confirmed` bị chặn vì K01 | **PARTIAL** | TV3 + TV2 (+ TV1) |
| K07 | PENDING | Cache in-memory, không ai ghi | Field `screening_id` có, không gửi | **STUB** · PENDING OWNER | TV1 (schema) + TV3 (cache) |
| K08 | PENDING | Không implement (đúng phân công) | Adapter draft theo ví dụ v0.1 | **MISSING** (TV1) · TV2 STUB | TV1 |
| K09 | PENDING | `PUT /v1/groups/{g}/trust` chạy thật | Payload khớp từng field; bị chặn vì K01 | **MATCHED** (schema) · blocked by K01 | TV2 (UX/quyền) + TV3 (API) |
| K10 | PENDING | Web Check `/web` chạy, **không nhận `screening_id`** | Mở URL Web Check không tham số; từ chối truyền ID | **PARTIAL** · simulator **MISSING** | TV2 + TV3 |
| K11 | PENDING | Một FastAPI app, 1 worker | Bot process riêng; giả định `/v1/screen` cùng origin với TV3 | **PENDING OWNER** (hai bên đang ngầm khớp) | TV1 + cả nhóm |
| K12 | PENDING | Local only; blocker body limit `/v1/*` | Local only | **MISSING** | Cả nhóm |

Đếm: MATCHED 5 (K02, K03, K04 phần render, K05, K09 schema) · PARTIAL 2 (K06, K10) · STUB 1 (K07) · MISSING 3 (K01 identity, K08, K12) · PENDING OWNER 1 thuần (K11; ngoài ra K04, K07, K08 cũng chờ owner) · MISMATCH schema: **0** · MISMATCH ngữ nghĩa/tài liệu: 3 (mục 4) · VERIFIED E2E: **0**.

## 3. Chi tiết từng contract

### K01 — Shared identity và `recipient_key`
- **Yêu cầu hiện hành:** contract §4.1 `recipient_key = rk_ + HMAC(FW_HMAC_KEY, "acct:{bin}:{account_no}")[:32]`; contract §5.2/§5.3/§5.4 chỉ nêu ví dụ `g_…`, `c_…`, `s_…` ("salted, rotates"), `m_…`, `r_…`; contract §8 dòng 405: "only salted hashes, **salt rotated per deploy**". Không có định nghĩa thuật toán identity hash ở đâu cả [ĐÃ XÁC MINH grep `sources/contract-v0.1.md`].
- **TV3:** `common/hashing.py:41-50` (`recipient_key`), `hmac_key_from_env` `:27-38`. Identity: chỉ có regex `GUILD_HASH_PATTERN`, `MEMBER_HASH_PATTERN` (`common/contracts.py:244-245`), `REPORTER_HASH_RE` (`evidence/ingestion.py:53`). **Không có hàm sinh `g_/c_/s_/m_/r_`, không có `c_`/`s_` pattern** [ĐÃ XÁC MINH grep `src/fraudweave`]. Anchor được lưu (`registry/repository.py:54,127-138`) nhưng **policy không đọc anchor** (không có `is_anchor`/`sender_hash` trong `safetransfer/`) [ĐÃ XÁC MINH].
- **TV2:** `identity.py:21-28` Protocol `for_message(guild_id, channel_id, user_id) -> MessageIdentity(guild_hash, channel_hash, sender_hash, is_anchor)`, `guild_hash`, `member_hash(user_id)`, `reporter_hash(user_id)`; stub `:31-43` luôn raise `ContractPendingError`. Regex prefix ở `flows.py:15-19`, `bot.py:33-38` giống hệt TV3 (`^x_[A-Za-z0-9_-]{1,62}$`). TV2 **không tính `recipient_key`** (server tính) → không cần import `FW_HMAC_KEY` [ĐÃ XÁC MINH].
- **Tests:** TV3 `tests/unit/test_hashing.py`, fixture N01; TV2 `test_flows.py:32` (stub fail-closed), `:38` (setup hash trước khi gửi, dùng `FakeIdentity`), `:58` (prefix sai bị chặn).
- **Mismatch:** (1) TV2 interface `member_hash(user_id)` không có `guild_id` → member hash toàn cục, liên kết được người dùng giữa các server; (2) `is_anchor` do TV2 tự tính nhưng TV2 **không có nguồn** danh sách anchor (không lưu payload `/setup`, TV3 không có GET group trust) → hiện không tính được; (3) contract "salt rotated per deploy" mâu thuẫn với việc `guild_hash`/`member_hash` được lưu lâu dài trong `groups`, `group_anchors` và `reporter_hash` trong `evidence_reporters`: xoay salt thì mọi `/setup` mất hiệu lực và đếm reporter sai.
- **Đề xuất:** `fraudweave.common.identity` stdlib-only + fixture vector `IH01` (chi tiết ở freeze proposal §2.1). Không đổi `recipient_key`. Cần TV3 duyệt trước khi viết.
- **Thiếu trước FROZEN:** quyết định thuật toán/khoá/scope/rotation; helper + vector; TV2 adapter qua vector; TV1 xác nhận đọc `m_` để resolve anchor (nếu chọn phương án server-side).
- **Acceptance:** IH01 vector chạy trong CI TV3 và TV2; test "Discord ID thô không bao giờ khớp pattern"; test domain separation (`g_` ≠ `m_` cho cùng số); test cùng user ở 2 guild → 2 `m_` khác nhau (nếu chọn scope theo guild).

### K02 — `POST /v1/qr/decode`
- **Yêu cầu (D-053/D-054/D-055):** multipart một trường `image`, `filename` khác rỗng, PNG/JPEG theo chữ ký, ≤ 5 MiB, ≤ 16 MP, `Content-Length` bắt buộc, không `Transfer-Encoding`; upload ≤ 15 s; decode 3 s trong process con, 2 worker, chờ 4/2 s; 1 decode đang chạy mỗi client → 429 `Retry-After: 3`; quá tải/timeout → 503 `engine_unavailable`; ảnh/QR hỏng → 422 `invalid_qr`; response `QrDecodeResponse{vietqr_payload, recipient}` + `no-store`.
- **TV3:** `api/routers/qr.py:66-69`, `:146-152`; `common/vietqr/decode_image.py:25-26,32-55`; `api/qr_decoder.py:38-42`; `api/rate_limit.py:84`; `api/deps.py:100-102` (bucket QR riêng 60/phút/client) [ĐÃ XÁC MINH].
- **TV2:** `api.py:34,220-231` (5 MiB, chỉ `image/png|jpeg`, filename `qr-upload.png/.jpg`, timeout 35 s); `bot.py:327-337` (5 MiB trước khi tải, 3 QR/phút/user), `:358-363` (MIME theo chữ ký, `QrRequestGate` 1 đồng thời + 4 chờ), `:664-669`; payload chỉ trong bộ nhớ, `del` ở `finally` `:387-393` [ĐÃ XÁC MINH].
- **Tests TV2:** `test_api.py:127` (một trường `image`, có `Content-Length`, timeout 35), `:275` (ảnh quá cỡ chặn trước HTTP), `:287` (422 `invalid_qr` có hướng dẫn), `test_bot_helpers.py:67`, `test_limits_rendering.py:88` (gate).
- **Khác biệt nhỏ:** TV2 không kiểm 16 MP (server làm, chấp nhận được); TV2 không validate response bằng model (chỉ đọc `vietqr_payload` là chuỗi, `bot.py:364-366`) — nit; TV2 dùng 1 gate cho cả bot nên 429 do concurrency gate server chỉ xảy ra khi có client khác dùng chung key [GIẢ ĐỊNH].
- **Còn mở:** TV2 có giữ `/check-qr` khi Web Check đã có QR UI không (TV2 quyết); K02 vẫn không FROZEN được vì chưa có spec NAPAS chính thức (D-043) — có thể freeze **riêng phần giao diện upload** (đề xuất ở freeze proposal).
- **Acceptance:** chạy `/check-qr` với 3 ảnh demo của `scripts/gen_demo_qr.py` trên API thật: G1 payload → 200 + transfer-risk; ảnh không có QR → 422 `invalid_qr`; 2 lệnh song song từ hai user → lệnh thứ hai chờ ở gate TV2, không ra verdict.

### K03 — `POST /v1/transfer-risk`
- **TV3:** request `common/contracts.py:150-157` (`extra=forbid`, `mode="live"` mặc định), response `:186-203`, D-070 thực thi trong normalisation (`safetransfer/service.py`, `require_one_recipient_form`), response serialize đủ field (không có `exclude_*` trong `api/`) [ĐÃ XÁC MINH].
- **TV2:** `contracts.py:35-57` request (`claim_context` là `dict` thả lỏng), response tối thiểu `:70-76` (`extra=ignore`), render `rendering.py:20-48`. D-070 ở tầng model, kể cả chuỗi rỗng (`contracts.py:40-48`), test `test_api.py:239` [ĐÃ XÁC MINH bằng đọc test; chưa chạy].
- **Điểm cần biết:**
  1. `Contradiction.message_vi` có `max_length=500` ở TV2 (`contracts.py:67`). TV3 không giới hạn; template dài nhất 426 ký tự, template có `{subject}` ngắn (~80) nhưng `orgs.name` là `Text` không giới hạn → nếu vượt, TV2 coi response sai schema và **hiện "không kiểm tra được" thay cho Đỏ** [GIẢ ĐỊNH rủi ro thấp]. Đề xuất TV2 bỏ `max_length` (cắt ở tầng render như đã làm `[:4000]`).
  2. `mode="live"` cứng ở `/check-qr` (`bot.py:374-377`). Live bỏ qua org/nhóm synthetic (D-062): đúng cho môi trường thật, nhưng kịch bản demo dùng nhóm/org synthetic sẽ ra Xám/Vàng. `/setup` từ Discord tạo nhóm **không synthetic** nên dùng được ở live [ĐÃ XÁC MINH `registry/service.py` `is_synthetic=False`]. Cần quyết định cấu hình mode theo môi trường (open decision P1).
  3. `/check-qr` không gửi claim → không bao giờ Xanh (Xanh cần claim, D-035); chỉ Đỏ khi có evidence verified. Đúng thiết kế, cần ghi trong demo.
  4. TV2 hiển thị `reason_codes` thô (tiếng Anh) cho người dùng (`rendering.py:39-44`) — UX nit, không sai contract.
- **Acceptance:** 12 golden gửi từ `ApiClient` TV2 (mode `demo`) tới API thật → verdict/action khớp `expected`; 1 ca 503 giả lập → không verdict; 1 ca D-070 → 422 `invalid_recipient` (chặn ở model TV2 trước khi gửi).

### K04 — Policy
- **TV3:** `st-policy-0.2`, bảng v2 proposed, D-073 closed-world (giữ). Registry thật 40 org / 62 tài khoản đã import (D-074/D-076) [ĐÃ XÁC MINH theo HARNESS; chưa đọc DB].
- **TV2:** không có logic verdict nào; chỉ map nhãn (`rendering.py:7-17`); Xanh = "XANH — Theo kết quả kiểm tra", không chữ "an toàn" [ĐÃ XÁC MINH]. `warning_action` tier 0–3 (`rendering.py:61-70`) là mapping **Guardian**, không phải K04.
- **Lưu ý closed-world:** org T-34 resolve được ở cả demo và live nếu dùng chung DB → claim org thật + tài khoản ngoài registry → Đỏ C2, kể cả tài khoản thật chưa import (D-073(6)). TV2 không cần làm gì, nhưng demo phải nói rõ.
- **Không mở lại v0.3.** Còn chờ TV1/TV2 duyệt bảng v2 và 4 câu hỏi cũ (amount_band, group mismatch hard/soft, phạm vi never_asks, C7–C9).

### K05/K06 — Evidence
- **Schema:** TV2 `EvidenceCreateRequest` (`contracts.py:102-109`) = TV3 (`common/contracts.py:223-230`) với `source` thu hẹp về `mod_confirmed|user_report`, `indicator_input` chỉ `recipient`; response `:112-116` khớp TV3 `:233-237` → **MATCHED**.
- **TV3 hành vi:** status do server đặt (`ingestion.py:57-67`); `user_report` mở cho mọi client, nguồn khác cần grant `FW_EVIDENCE_GRANTS` (`:173-181`); từ chối trả **403 với code `bad_request`** (`:181`); `reporter_hash` phải khớp `r_…` nếu có (`:146-149`); merge chỉ nâng status, retracted không đổi, real/synthetic không trộn (`:254-320`); `screening_id` trong request **được nhận nhưng bị bỏ qua, không lưu** [ĐÃ XÁC MINH grep]; **không có endpoint retract** [ĐÃ XÁC MINH].
- **TV2 hành vi:** `/report` và nút "Báo cáo" gửi `user_report` **không có `reporter_hash`** (`flows.py:68-79`) → TV3 lưu `distinct_reporters=0`, không gia hạn TTL; `/confirm` và nút moderator kiểm quyền `administrator or manage_messages` **lúc gọi và lúc submit modal** (`bot.py:234-238`, `:444-449`, `:465-469`, `:568-572`), rồi cần `reporter_hash` → hiện luôn dừng ở K01. Modal nhập `scam_type` tự do (`bot.py:459`) → sai enum = "Dữ liệu không hợp lệ" (UX nit). `evidence_candidate` của Guardian **không bao giờ được tự động gửi** (chỉ khai báo ở `contracts.py:93`) [ĐÃ XÁC MINH] → đúng nguyên tắc "AI không tự thành verified".
- **Tests TV2:** `test_flows.py:74` (user_report không nhận status), `:82` (mod cần hash), `test_bot_interactions.py:80,102,137` (recheck quyền trước khi ghi), `test_api.py:150,252` (response validate).
- **Rủi ro nghiệp vụ** [GIẢ ĐỊNH]: nếu cấp `mod_confirmed` cho key bot, **bất kỳ moderator Discord nào** trong guild allowlist tạo được evidence verified → Đỏ C5 cho mọi người kiểm tra STK đó, trong khi không có retract qua API. Cần quyết định phạm vi (open decision P0).
- **Còn thiếu trước FROZEN:** grants cho client bot; `reporter_hash` (sau K01); retract (ai, cách nào); `confirmation_id`; mã `forbidden`; event nào Guardian (TV1) gửi evidence (nếu có).

### K07/K08 — Guardian
- **TV3:** `ClaimContext` (`common/contracts.py:109-116`, marker K07), `screening_id` trong request (`:153-154`); `InMemoryScreeningCache` TTL 30 phút, chỉ test ghi (`safetransfer/claim_providers.py:29,55-75`); `resolve_claim`: ID thắng `claim_context`, ID lạ/hết hạn → bỏ qua + `screening_expired`, dùng `claim_context` nếu có (`:126-159`). Eval runner dùng cache rỗng (`eval/runner.py:112`). Không có router `/v1/screen` [ĐÃ XÁC MINH].
- **Contract v0.1 đã giao:** cache owner **TV3**, TV1 ghi, SafeTransfer đọc; engine TV1 giao dưới dạng **package import được**, router `/v1/screen` nằm **trong app shell của TV3** (contract §3 bảng owner, dòng 102-103, 115) [ĐÃ XÁC MINH].
- **TV2:** `ScreeningRequest` (`contracts.py:79-84`) gửi `guild_hash`, `channel_hash`, `message{text, edited, qr_payloads:[], has_attachments}`, `sender{sender_hash, display_name, is_anchor, account_age_days, joined_age_days}` (`bot.py:575-607`); `ScreeningResponse` (`contracts.py:87-95`) với `tier` 0–3, `contradictions`, `claim_context`, `evidence_candidate`, `screening_id` tuỳ chọn. Mapping tier → hành động (`rendering.py:61-70`) là đề xuất TV2. Tin nhắn sửa cũng được screen lại (`bot.py:81-83`).
- **Vấn đề cần TV1 trả lời:** schema cuối; `screening_id` sinh ở đâu; có cần `display_name` thô không (dữ liệu cá nhân gửi qua API); attachment/QR trong tin nhắn (TV2 gửi `qr_payloads: []`); mapping tier; `model_version`; ngưỡng; latency; engine đọc registry/group/evidence bằng repository TV3 hay cache. Không suy đoán thay TV1.
- **Rủi ro vận hành** [GIẢ ĐỊNH]: TV2 screen **mọi** tin nhắn bằng **cùng API key** với transfer-risk/evidence; server giới hạn 60 req/phút/client (`api/rate_limit.py:17`) → kênh đông người sẽ làm `transfer-risk` dính 429. Cần tách key hoặc bucket cho `/v1/screen` (open decision P1).

### K09 — Group Trust
- **So khớp schema** [ĐÃ XÁC MINH đọc hai bên]:

| Field | TV3 | TV2 |
| --- | --- | --- |
| path `guild_hash` | `^g_[A-Za-z0-9_-]{1,62}$` (`contracts.py:244`, router `groups.py:34`) | cùng regex (`api.py:199`) |
| `anchors[]` | ≤ 20, `role` 8 giá trị, `member_hash` `m_`, `display_name` ≤ 100 tuỳ chọn, cặp (member, role) không trùng | ≤ 20, cùng enum role, `m_`, **không gửi `display_name`**, không kiểm trùng |
| `declared_fund_accounts[]` | ≤ 10, `bank`/`account_no` min 1 | ≤ 10, chuỗi |
| `payment_policy` | `declared_accounts_only` \| `none` | cùng |
| `set_by_hash` | `m_` | `m_` (hash của admin gọi lệnh) |
| Response | `guild_hash, payment_policy, anchors, declared_fund_accounts{account_masked, recipient_key}, updated_at` | cùng |
| Ngữ nghĩa | thay toàn bộ trong 1 transaction, nhóm synthetic khoá (400) | thay toàn bộ (`bot.py:310-313`) |
| Quyền | client trong `FW_GROUP_TRUST_WRITERS` (`registry/service.py` hàm `put`), deny mặc định, 403 `bad_request` | chỉ Discord `administrator` (`bot.py:281-285`, `:564-565`) |

- **Khác nhỏ:** TV2 trùng anchor → TV3 trả 422 (validation), TV2 hiện "Dữ liệu không hợp lệ" chung; nhập anchor bằng JSON chứa Discord user ID thô trong tham số slash command (`bot.py:276-277`, `:620-641`) — không lưu, nhưng nằm trong payload interaction Discord; UX nặng [GIẢ ĐỊNH chấp nhận cho MVP].
- **Còn mở:** rỗng tài khoản + `declared_accounts_only` (hiện TV3 nhận → mọi claim nhóm ra Đỏ C2); `set_by_hash` có phải anchor hiện có không; `display_name` có lưu không; nhóm thu hộ cho tổ chức (D-048(2)); anchor có tác dụng gì (policy 0.2 không đọc anchor).
- **Tests TV2:** `test_bot_helpers.py:45,56`, `test_bot_interactions.py:137` (member bị từ chối trước API), `:190` (admin gửi payload thay toàn bộ, không lộ ID thô), `test_api.py:180`.
- **Acceptance đề xuất:** (a) admin `/setup` 1 anchor teacher + quỹ B → 200, sau đó G2-style `transfer-risk` live với claim teacher + guild → Xanh `matches_declared_account`; (b) member không admin → không có request HTTP nào; (c) key không trong `FW_GROUP_TRUST_WRITERS` → 403; (d) PUT lần 2 rỗng → anchors/quỹ bị xoá hết.

### K10 — Transfer handoff
- **TV3:** Web Check `/web` + BFF `/web/api/{config,check,qr,orgs}`, `mode` do server (`FW_WEB_MODE`); `web/safetransfer-check/app.js` **không đọc URL** (không `location`/`URLSearchParams`), body check không có `screening_id` [ĐÃ XÁC MINH grep].
- **TV2:** `SafeTransferHandoff.build_url` (`flows.py:32-65`) chỉ trả URL gốc, raise `ContractPendingError` nếu có `screening_id` (`:62-64`); nút link ở `/transfer` (`bot.py:176-191`) và trên cảnh báo Guardian (`:416-426`). Test `test_flows.py:93,100`.
- **Banking Simulator:** brief §5 (thắng contract §3) giao **TV2**; Web Check tối giản là **TV3**. **Không có simulator trong source TV2** → MISSING [ĐÃ XÁC MINH]. Contract §3 dòng 110 ghi "Banking simulator / web FraudWeave Check — owner TV2": mâu thuẫn tài liệu, brief thắng.
- **Đề xuất MVP:** fragment `#sid=scr_…` (chi tiết ở freeze proposal §2.4) — không đi vào log server, không vào `Referer`.

### K11/K12 — Runtime và deploy
- **Hiện trạng:** TV3 một FastAPI app, rate limit/QR gate/cache trong bộ nhớ → **bắt buộc 1 worker** (D-051, D-055); `--no-access-log --no-proxy-headers` (D-064); trang `/web` mặc định tắt. TV2 một process bot, limiter cục bộ (README dòng 70-71). TV2 gọi `/v1/screen` ở cùng origin → **khớp ngầm với contract §3 (router TV1 trong app TV3)** [ĐÃ XÁC MINH cả hai phía; TV1 chưa xác nhận].
- **Blocker deploy công khai:** không có giới hạn body cho JSON `/v1/*` (trừ `qr/decode`) — FastAPI đọc hết body trước auth (PLAN ghi chú D-054) [ĐÃ XÁC MINH qua PLAN; chưa đo]. Khi `/v1/screen` nhận text tin nhắn, cần trần riêng (ví dụ 64 KiB).
- **Chưa có:** hosting, TLS, trusted proxy, cấp/thu hồi key, quy trình restart. TV2 yêu cầu HTTPS khi không phải localhost (`config.py:97-98`) → môi trường demo chung **phải có TLS** hoặc chạy cùng máy.

## 4. Mismatch ngữ nghĩa/tài liệu (không phải schema)

| # | Mô tả | Bằng chứng | Hệ quả |
| --- | --- | --- | --- |
| M1 | Contract §8 "salt rotated per deploy" vs hash được lưu lâu dài (`groups`, `group_anchors`, `evidence_reporters`) | `contract-v0.1.md:271,405`; `storage/models.py` | Xoay salt = mất cấu hình `/setup`, đếm reporter sai. Cần quyết định (P0) |
| M2 | `is_anchor` do TV2 gửi nhưng TV2 không có dữ liệu anchor; TV3 có anchor nhưng không đọc | `bot.py:603`; `registry/repository.py:127-138` | Trường luôn sai/không tính được; cần chọn nơi resolve (P0) |
| M3 | Owner Banking Simulator / Web Check: contract §3 nói TV2, brief §5 tách TV3 (Check) / TV2 (simulator) | `contract-v0.1.md:110`; `team-and-ownership.md` | Brief thắng; TV2 chưa có simulator |
| M4 | 403 trả `code=bad_request`; TV2 allowlist có `forbidden` (TV3 chưa phát) | `ingestion.py:181`; `api.py:23-33` | Không lỗi, nhưng TV2 không phân biệt được "không có quyền" — đề xuất additive `forbidden` (P2) |
| M5 | `screening_id` trong `/v1/evidence` được nhận nhưng không lưu | grep `screening_id` | Nếu TV1/TV2 tưởng evidence được liên kết với sự kiện Guardian là sai; cần nói rõ |

## 5. Blocker theo độ ưu tiên

1. **K01 identity helper chưa tồn tại** → chặn Guardian (I01–I02), `mod_confirmed` (I06), `/setup` (I03), và mọi `reporter_hash`. Owner TV3.
2. **K08 không có code TV1** → chặn I01–I02 và luồng G2. Owner TV1.
3. **K07/K10 chưa có writer cache + handoff** → chặn I07–I08 (Chuyển khoản mang claim). Owner TV1 (schema) + TV3 (cache, T-26, T-29) + TV2 (URL).
4. **K06 grants/trust của moderator** → chặn I05–I06 trên API thật. Owner TV3 + TV2.
5. **K12 môi trường chạy chung + credentials** (Discord app, API key cho bot, TLS nếu khác máy) → chặn mọi E2E. Owner cả nhóm.
6. Rate limit chung 60/phút cho mọi traffic của bot (K11/K12), body limit `/v1/*` (K12, trước public).
