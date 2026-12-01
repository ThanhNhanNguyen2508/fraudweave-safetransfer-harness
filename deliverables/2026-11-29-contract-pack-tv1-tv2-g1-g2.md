# Gói contract cần thống nhất với TV1 và TV2 (từ đầu Gate 1 đến hết Gate 2)

> Ngày 2026-11-29. Soạn cho TV3 làm **agenda họp T-06d** (trước 30/11) và làm tài liệu gửi đồng đội, **giả định TV1/TV2 chưa nhận bất kỳ thông tin nào**. Nguồn trạng thái: `CONTRACT_STATUS.md` (nơi duy nhất, D-006), `SPEC.md`, `context/decisions.md`, các handoff trong `deliverables/handoff/`.
> Nhãn: [ĐÃ XÁC MINH] = đã có trong code/test/tài liệu HARNESS, đã chạy trên Postgres (TV3 xác nhận). [GIẢ ĐỊNH] = đề xuất, cần họ duyệt. [CHƯA KIỂM CHỨNG] = chưa có nguồn hoặc chưa chạy.
> Chưa có hạng mục nào **FROZEN**. Mọi thứ là DRAFT-TV3 (TV3 tự quyết, có thể đổi, phải báo) hoặc PENDING (cần họ chốt; TV3 chạy bằng stub).

## 0. Hai việc cần TV3 quyết trước khi họp
1. **Mốc G2 (5/12) theo SPEC:** "K06–K10 đã chốt hoặc có adapter thật thay stub; TV2 gọi API thật; luồng Discord → cảnh báo → Chuyển khoản → Đỏ chạy end-to-end". Phần TV3 đã xong (G1 đạt 28/11; evidence, group trust, qr decode, web Check, eval). Phần còn lại phụ thuộc TV1/TV2 (mục 3).
2. **Cách đóng băng:** đề xuất chỉ **freeze từng hạng mục sau khi cả hai bên xác nhận** (K06–K10 là bắt buộc cho G2); K02 chưa freeze được (thiếu spec NAPAS chính thức), K04 giữ DRAFT-TV3 kèm v0.3 (D-065) đang chờ code.

## 1. Quy ước chung (áp dụng mọi endpoint, cả hai bên cần biết)

| Chủ đề | Quy ước hiện tại | Trạng thái |
| --- | --- | --- |
| Phiên bản | `contract_version=0.1`, `policy_version=st-policy-0.2`; `GET /v1/health` (không cần key, không rate limit) trả `status, app_version, policy_version, contract_version`; **chưa có `model_version`** (chờ K08) | [ĐÃ XÁC MINH] D-051 |
| Base path, auth | `/v1/...`; header `X-API-Key`; mỗi client một key (`API_KEYS=client:key,...`); tên client lấy từ key, **không** từ body | [ĐÃ XÁC MINH] |
| Error envelope | `{ "error": { "code", "message" } }`. Mã đang dùng: `invalid_api_key` (401), `rate_limited` (429, kèm `Retry-After`), `invalid_recipient` / `unknown_bank` / `invalid_qr` (422, **chỉ cho lỗi nhập sai**), `bad_request` (400, kể cả 403 tạm thời), `engine_unavailable` (503), `internal_error` (500/503). Request sai cú pháp JSON → 400; thứ tự kiểm 401 → 429 → 400/422 | [ĐÃ XÁC MINH] D-033, D-057 |
| `X-Request-Id` | Trả cả khi thành công | [ĐÃ XÁC MINH] |
| Rate limit | 60 request/phút/client (contract §7), trong bộ nhớ một process (cần **1 worker**); QR decode có bucket riêng và tối đa 1 decode đang xử lý/client | [ĐÃ XÁC MINH] D-051, D-055 |
| Lỗi hệ thống | 5xx/timeout **không bao giờ** ra verdict, càng không Xanh; client hiển thị "Không kiểm tra được" | [ĐÃ XÁC MINH] |
| Privacy | Không lưu hoặc log: nội dung tin nhắn, STK thô, Discord user/guild ID thô, số tiền chính xác, `transfer_memo`. Chỉ lưu `recipient_key` (HMAC), số che, `amount_band`, hash có tiền tố (`g_` guild, `m_` member, `r_` reporter). **Một ngoại lệ có điều kiện:** `qr/decode` trả `vietqr_payload` thô cho đúng người gọi (D-054) | [ĐÃ XÁC MINH] |
| Dữ liệu demo | Luôn synthetic và có cờ; STK dải `999000…`; **mode do client gửi** (`demo`/`live`), `live` **bỏ qua** org/nhóm/holder/evidence synthetic (D-062, D-063); `demo_data_used=true` khi dữ liệu synthetic **thực sự được dùng** (nghĩa rộng hơn contract §6) | [ĐÃ XÁC MINH] |
| Chữ cho người dùng | Xanh **không** dùng chữ "an toàn"; copy tiếng Việt nằm ở server (`common/reasons.py`), `reason_codes` là chuỗi (sẽ thành enum) | [ĐÃ XÁC MINH] D-032 |
| Fixtures | 12 golden `contracts/fixtures/transfer/*.json` (TV2 dùng làm mock), 17 fixture QR, fixture chuẩn hoá N01 (TV1 chạy trong CI); OpenAPI sinh từ Pydantic (`contracts/openapi.json`) | [ĐÃ XÁC MINH] |

## 2. Bảng K01 đến K12: cần chốt gì, với ai

Cột "TV3 đã có" là bằng chứng đã chạy; cột "Cần họ" là việc phải có để đóng.

### K01: chuẩn hoá STK/ngân hàng và `recipient_key` (TV1)
- **TV3 đã có:** `fw_common` gồm `normalize_account_number`, `resolve_bank`, `hmac_key_from_env`, `recipient_key`, `mask_account`, `normalize_manual_recipient` (D-044, D-045); fixture N01 (6 cách viết → 1 key).
- **Quy tắc phải theo:** `recipient_key = "rk_" + hex(HMAC_SHA256(FW_HMAC_KEY, "acct:{bin}:{account_no}"))[:32]`; khoá HMAC = bytes UTF-8 của chuỗi env (không giải hex), tối thiểu 32 ký tự; STK: bỏ khoảng trắng, `.`, `-`, còn lại 6 đến 19 chữ số ASCII, giữ số 0 đầu; ngân hàng khớp chính xác (không fuzzy), 10 ngân hàng (VCB, ICB, BIDV, VBA, TCB, MB, ACB, VPB, STB, TPB); **không tự viết lại**.
- **Cần TV1:** xác nhận import `fw_common` và chạy fixture N01 trong CI của họ; dùng chung một `FW_HMAC_KEY` (không rotate trong thời gian thi).
- **Từ 29/11 (D-070):** `RecipientInput` loại trừ nhau, xem K03.
- Handoff: `2026-11-27-tv1-recipient-key-and-normalisation.md`, `2026-11-28-tv1-normalize-fixture-n01.md`. Hạn: trước 1/12.

### K02: VietQR parse/encode/decode và `POST /v1/qr/decode` (TV2; TV1 nếu Guardian đọc QR)
- **TV3 đã có:** parser (CRC, TLV, 17 fixture), encoder, `POST /v1/qr/decode` chạy thật (multipart **một trường `image`**, PNG/JPEG, 5 MiB, 16 MP, `Content-Length` bắt buộc, không `Transfer-Encoding`; decode trong process con, timeout 3 s; 422 `invalid_qr` cho ảnh/QR hỏng; 503 `engine_unavailable` khi hạ tầng quá tải; mỗi client tối đa 1 decode, 429 + `Retry-After: 3`; response có `vietqr_payload` thô, `Cache-Control: no-store`) (D-054, D-055).
- **Phạm vi:** chỉ `QRIBFTTA` (chuyển vào tài khoản), 10 BIN, amount số nguyên dương, tag `01` = 11/12 (D-042, D-043, D-046, D-047, D-052).
- **Giới hạn đã biết:** quy tắc tag chỉ có nguồn thứ cấp; **chưa kiểm chứng với app ngân hàng thật**; chưa FROZEN vì không đọc được spec NAPAS/EMVCo chính thức [CHƯA KIỂM CHỨNG].
- **Cần TV2:** (1) xác nhận định dạng upload multipart một trường `image`; (2) **rate limit theo từng Discord user ở phía TV2** (server chỉ giới hạn theo key/client); (3) gửi payload nhận được sang `transfer-risk` **chỉ dưới dạng `vietqr_payload`**.
- Handoff: `2026-11-28-tv2-qr-decode-upload.md`. Hạn: trước G2.

### K03: `POST /v1/transfer-risk` request/response (TV2)
- **TV3 đã có:** chạy thật trên Postgres (12/12 golden), auth, rate limit, audit log.
- **Request:** `recipient` **hoặc** `vietqr_payload` hoặc `bank`+`account_no`; `amount_band` (`lt_1m`, `1m_10m`, `10m_50m`, `gt_50m`); `claim_context` (claimed_org_raw/claimed_org_id/claimed_role/guild_hash/source); `screening_id` (K07); `transfer_memo` (không dùng cho verdict, không lưu); `mode` (`live` mặc định, `demo`). `extra=forbid` (field lạ → lỗi).
- **Thay đổi mới cần báo (D-070, 29/11):** gửi `vietqr_payload` **cùng** `bank` hoặc `account_no` (kể cả chuỗi rỗng) → **422 `invalid_recipient`**, không còn quy tắc "payload thắng" của handoff 27/11. `null` coi như không gửi. Cũng áp dụng cho `/v1/evidence`.
- **Response:** `verdict` (`red/amber/grey/green`), `recommended_action` (`cancel/verify_by_call/proceed`), `contradictions[]` (chỉ mâu thuẫn hiệu lực, chỉ khi đỏ), `reason_codes`, `evidence_summary`, `claim_used`, `official_alternative`, `recipient` (số che, `bank_short`), `demo_data_used`, `policy_version`, `latency`. Response `extra=ignore` (thêm field mới không phá client).
- **Cần TV2:** liệt kê trường UI cần hiển thị (còn mở), xác nhận mapping lỗi (422 chỉ nhập sai; còn lại 400), hiển thị lỗi hệ thống như "Không kiểm tra được". Dùng 12 golden làm mock.
- Handoff: `2026-11-27-tv2-transfer-risk-contract.md`, `…-endpoint-live.md`, `2026-11-28-tv2-health-versions-rate-limit.md`, `2026-11-29-tv2-recipient-exclusive-d070.md`. Hạn: T-06d.

### K04: bảng quyết định Đỏ/Vàng/Xám/Xanh (cả nhóm)
- **Trạng thái:** DRAFT-TV3, **bảng MVP v2 đang "proposed", chờ TV1/TV2 duyệt**. `st-policy-0.2`, first match wins:
  1. hard C2/C3/C6 → Đỏ; 2. khớp tài khoản của chính claim + có evidence verified → Vàng `registry_conflict` (không liệt kê C5); 3. evidence verified (C5) → Đỏ; 4. khớp tài khoản của chính claim → Xanh; 5. evidence unverified hoặc org không có trong registry → Vàng; 6. còn lại → Xám `no_data`.
- **Quy tắc kèm theo:** Xanh **luôn cần claim**; C3 cần org resolve **hoặc** vai trò org_staff/bank_staff/police, miễn khi khớp official của đúng org (D-036, D-041, D-048); ghép cặp claim–tài khoản (claim org ↔ official, claim nhóm ↔ quỹ đã khai) (D-048); `never_asks` chỉ token `transfer` (D-038); alias org khớp chính xác sau chuẩn hoá (không fuzzy); C7–C9 **reserved**, không ảnh hưởng verdict (D-039).
- **Câu hỏi cần cả nhóm trả lời:** (1) `amount_band` có bao giờ đổi verdict hay chỉ đổi lời khuyên (hiện: không); (2) nhóm `declared_accounts_only` mismatch là hard (Đỏ, hiện tại) hay soft; (3) `never_asks` có cần phạm vi áp dụng (role/kênh/loại giao dịch) không; (4) bao giờ thêm C7–C9.
- **Sắp đổi (D-065, chưa code):** `st-policy-0.3` với cờ `official_accounts_complete` (mặc định false) → với org thật chưa biết hết tài khoản, không khớp ra **Vàng** `org_accounts_unconfirmed` thay vì Đỏ C2; `valid_from/valid_until` ở tài khoản official. `RegistryOrg` sẽ có thêm cờ (additive). Eval đã freeze theo v0.2 (D-067). **TV1/TV2 cần biết trước khi xây UI/Guardian trên registry.**
- Handoff: `2026-11-27-k04-d048-claim-pairing.md`, hai handoff contract 27/11. Hạn: T-06d.

### K05: evidence schema và `POST /v1/evidence` (TV1, TV2 là consumer)
- **TV3 đã có:** chạy thật (201 mới / 200 merge), D-057 đến D-059.
- **Quy tắc:** `status` do **server** đặt theo `source` (`mod_confirmed`, `curated_feed`, `public_warning` → verified; `user_report` → unverified; `simulation` → simulation); `public_warning` bắt buộc `source_url`; TTL verified 180 ngày / unverified 30 / simulation vô hạn; dedup `(recipient_key, scam_type)`; chỉ nâng status; reporter mới (`reporter_hash` dạng `r_…`) mới gia hạn unverified; retracted không đổi; chỉ indicator **recipient** (phone/url chưa hỗ trợ); simulation chỉ dải `999000…`; real và synthetic **không trộn** (400).
- **Câu hỏi mở:** (1) thêm mã lỗi `forbidden` (403) vào envelope (hiện dùng `bad_request`); (2) `confirmation_id`/idempotency để phân biệt xác nhận lại thật với retry; (3) hỗ trợ phone/url; (4) **ai được retract** (chỉ admin TV3 hay cả server mod).
- Handoff: `2026-11-28-tv1-tv2-evidence-endpoint-k06.md`. Hạn: T-06d.

### K06: ai gửi evidence và quyền gửi (TV1 Guardian, TV2 mod confirm/nút Báo cáo) PENDING
- **Stub hiện có:** quyền theo client bằng `FW_EVIDENCE_GRANTS` (mặc định chỉ `user_report` ai cũng gửi được; nguồn khác phải cấp quyền); chưa có adapter.
- **Cần TV1:** Guardian gửi evidence ở sự kiện nào, `source` nào (`mod_confirmed` hay `user_report`), `scam_type` nào, có `source_url` không.
- **Cần TV2:** **bot phải xác minh người bấm là moderator trước khi gửi `mod_confirmed`**; nút "Báo cáo" gửi `user_report` kèm `reporter_hash` (r_…); không gửi STK thô vào log.
- **Cần cả hai:** danh sách client và nguồn mỗi client được phép (để TV3 cấu hình grants); payload cuối (hiện dùng contract §5.3 làm tạm).
- Hạn: **T-06d, bắt buộc cho G2**.

### K07: claim context từ Discord, `screening_id`, cache 30 phút (TV1) PENDING
- **Stub hiện có:** `InMemoryScreeningCache` (TTL 30 phút), **chưa có gì ghi vào ngoài test**. `screening_id` lạ/hết hạn: bỏ qua, thêm reason `screening_expired`, dùng `claim_context` nếu có. Khi có cả `screening_id` hợp lệ và `claim_context`, **`screening_id` thắng** (D-050).
- **Cần TV1:** (1) các trường `ClaimContext` thật (claimed_org_raw/id, claimed_role, guild_hash, source, soft_signals); (2) **ai ghi cache**: TV1 gọi API của TV3, hay dùng kho dùng chung (Redis/DB)? (cache in-process không dùng được nếu hai process); (3) định dạng `screening_id`; (4) TTL 30 phút có đúng không.
- Hạn: **T-06d, bắt buộc cho G2** (luồng Chuyển khoản dùng `screening_id`).

### K08: `POST /v1/screen` (TV1 là owner) PENDING
- TV3 **không implement**, chỉ chừa chỗ mount router. Cần TV1: request/response, `model_version` (health sẽ thêm), cách mount (K11), engine đọc Postgres qua repository của TV3 hay cache nạp lúc khởi động.
- Hạn: trước G2.

### K09: payload Group Trust từ `/setup` (TV2) PENDING
- **TV3 đã có (bản tạm theo §5.4):** `PUT /v1/groups/{guild_hash}/trust` (path `g_…`; anchor `m_…`; thay toàn bộ anchors và quỹ khai báo; nhóm synthetic không sửa được; quyền ghi deny-by-default qua `FW_GROUP_TRUST_WRITERS`) và `GET /v1/registry/orgs?q=` (tìm org không phân biệt dấu).
- **Cần TV2:** (1) payload `/setup` thực; (2) **bot phải kiểm admin Discord trước khi ghi** (server chỉ biết client, không biết admin); (3) khi sửa nhóm đã có, có yêu cầu `set_by_hash` là anchor hiện có không; (4) `display_name` có lưu không; (5) `declared_accounts_only` không có tài khoản nào có chấp nhận không; (6) nhóm có được khai "thu hộ cho tổ chức" không (liên quan D-048(2)).
- Handoff: `2026-11-28-tv2-group-trust-registry-k09.md`. Hạn: **T-06d, bắt buộc cho G2**.

### K10: nút "Chuyển khoản" → simulator, truyền `screening_id` (TV2) PENDING
- Phía TV3: `screening_id` optional trong `transfer-risk`; web Check (T-29, chưa làm) dự kiến nhận qua query param [GIẢ ĐỊNH].
- **Cần TV2:** cách bot/simulator truyền `screening_id` (query/URL/postMessage), simulator có gọi `transfer-risk` trực tiếp hay qua web Check, ai hiển thị verdict Đỏ.
- Hạn: **T-06d, bắt buộc cho G2** (luồng E2E).

### K11: stack chung (TV1, TV2) PENDING
- TV3 dùng Python 3.11, FastAPI, Pydantic v2, SQLAlchemy 2 + Alembic + psycopg 3, uv, ruff, một app FastAPI. **Cần chốt:** một app (mount router `/v1/screen`) hay hai process; nếu hai process thì cache `screening_id` và rate limit trong bộ nhớ không dùng chung được.
- Hạn: trước G2.

### K12: hosting/deploy cho demo (cả nhóm) PENDING
- Hiện chạy local. **Ràng buộc đã có:** không nạp seed synthetic vào live (D-049); chạy uvicorn `--no-access-log --no-proxy-headers`, **1 worker**; trang `/web` mặc định tắt (`FW_WEB_MODE=off`).
- **Trước khi deploy công khai (chưa làm):** (1) giới hạn dung lượng body cho `/v1/*` (blocker, TV3); (2) proxy tin cậy và origin công khai cho web Check; (3) không đưa API key vào frontend (BFF cùng origin đã làm cho `/web`); (4) Supabase cho môi trường demo (T-35); (5) giữ `FW_HMAC_KEY` ổn định.
- **Cần cả nhóm:** deploy ở đâu, ai giữ secret, workers.

## 3. Ma trận theo gate

### Gate 1 (29/11): đã đạt phía TV3, cần đồng đội xác nhận
| Việc | TV1 | TV2 |
| --- | --- | --- |
| Biên bản G1 `deliverables/2026-11-28-gate-g1-acceptance.md` | đọc | đọc |
| K01 import `fw_common`, chạy N01 | **xác nhận** | n/a |
| K03 xem OpenAPI, 12 golden, mã lỗi, `X-Request-Id`, health version | health | **xác nhận mock → API thật** |
| K04 duyệt bảng v2 | **duyệt/ý kiến** | **duyệt/ý kiến** |

### Mốc giữa (1/12) và G2 (5/12)
| Việc | Ai | Hạn đề xuất [GIẢ ĐỊNH] |
| --- | --- | --- |
| T-06d: chốt K06, K07, K09, K10 (bắt buộc), K08, K11 | TV3 chủ trì, TV1, TV2 | trước 30/11 |
| TV1 gửi `ClaimContext` thật + cách ghi cache `screening_id` | TV1 | 1/12 |
| TV2 gửi payload `/setup`, luồng nút Chuyển khoản, quy tắc xác minh moderator/admin | TV2 | 1/12 |
| TV3 viết adapter thật thay stub K06/K07 (T-26, T-27) và nhận `screening_id` ở web Check (T-29) | TV3 | 3/12 |
| T-28 bàn giao lần 2 (API thật, `fw_common` chạy được) | TV3 → TV1/TV2 | 2/12 |
| T-30 E2E Discord → cảnh báo → Chuyển khoản → Đỏ | cả nhóm | 5/12 |
| T-31 chốt stack, mount `/v1/screen` | TV1, TV3 | 4/12 |

## 4. Thay đổi gần đây cần báo (chưa ai nhận)
1. **D-062/D-063 (live/demo):** 12 golden gửi `mode=demo`; `mode=live` bỏ qua dữ liệu synthetic; `demo_data_used` nghĩa mới. Handoff `2026-11-28-tv1-tv2-live-demo-isolation.md`.
2. **D-070 (QR cùng bank/STK → 422).** Handoff `2026-11-29-tv2-recipient-exclusive-d070.md`.
3. **D-065 (K04 v0.3, sắp làm):** cờ `official_accounts_complete`, reason `org_accounts_unconfirmed`, `valid_from/valid_until`, `RegistryOrg` thêm cờ.
4. **D-066 (dataset thật v1, sắp làm):** registry sẽ có org thật (`is_synthetic=false`), nguồn `source_url`; URL phishing là việc của TV1 (không đưa vào evidence recipient).
5. **Eval (D-067, D-069 đến D-072):** 165 ca freeze theo `st-policy-0.2`; r2 165/165; nhãn do AI hỗ trợ, synthetic, không phải hiệu năng thực tế. TV1 có eval Guardian riêng.
6. **T-23 web Check** (`/web`, BFF): không phải contract `/v1`, không có trong OpenAPI; K12 còn mở.

## 5. Danh sách handoff cần gửi (tất cả, theo thứ tự đọc)
- **TV1:** `2026-11-27-tv1-contracts-and-claim-context.md` (models, K04 v2, K01/K04/K06–K08/K11), `2026-11-27-tv1-recipient-key-and-normalisation.md`, `2026-11-28-tv1-normalize-fixture-n01.md`, `2026-11-28-tv1-health-versions.md`, `2026-11-27-k04-d048-claim-pairing.md`, `2026-11-28-tv1-tv2-live-demo-isolation.md`, `2026-11-28-tv1-tv2-evidence-endpoint-k06.md`.
- **TV2:** `2026-11-27-tv2-transfer-risk-contract.md`, `2026-11-27-tv2-transfer-risk-endpoint-live.md`, `2026-11-27-k04-d048-claim-pairing.md`, `2026-11-28-tv2-health-versions-rate-limit.md`, `2026-11-28-tv2-qr-decode-upload.md`, `2026-11-28-tv2-group-trust-registry-k09.md`, `2026-11-28-tv1-tv2-live-demo-isolation.md`, `2026-11-28-tv1-tv2-evidence-endpoint-k06.md`, `2026-11-29-tv2-recipient-exclusive-d070.md`.
- Lưu ý: handoff `2026-11-27-tv2-transfer-risk-endpoint-live.md` ghi "payload thắng" **đã lỗi thời** từ D-070; gửi kèm handoff D-070 hoặc sửa dòng đó.

## 6. Biên bản T-06d: mẫu điền
| K | Quyết định | Bên xác nhận | Ngày | Còn PENDING vì |
| --- | --- | --- | --- | --- |
| K06 | | TV1, TV2 | | |
| K07 | | TV1 | | |
| K08 | | TV1 | | |
| K09 | | TV2 | | |
| K10 | | TV2 | | |
| K11 | | TV1, TV2 | | |
| K12 | | cả nhóm | | |
| K04 | duyệt bảng v2? câu hỏi mục K04 | TV1, TV2 | | |
| K05 | `forbidden`, idempotency, retract, phone/url | TV1, TV2 | | |
| K02 | định dạng upload, rate limit theo Discord user | TV2 | | |
| K03 | trường UI cần hiển thị | TV2 | | |
| K01 | import `fw_common`, N01 trong CI | TV1 | | |

Sau họp: TV3 cập nhật `CONTRACT_STATUS.md` (chỉ khi họ xác nhận, `.claude/rules/contract-pending.md`), `context/decisions.md`, và chạy `contract-audit` trước G2.
