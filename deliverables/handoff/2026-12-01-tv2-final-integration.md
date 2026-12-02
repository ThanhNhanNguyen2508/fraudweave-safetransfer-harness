# Handoff TV2 (Vinh): bot Discord nối với API thật

> TV3 → TV2, 01/12/2026 (cập nhật 02/12). Contract: K01, K03, K05/K06, K08, K09, K10.
> **Hai mốc nguồn (cập nhật 02/12):**
> - **Baseline audit** (nội dung audit, X1–X12, số test ở §1): monorepo `main` = `8f56db8` (`discord/` = `e8dcd86`, `guardian/` = `26afd66`, `safetransfer/` = `b022fb6`).
> - **Commit T-37b** (identity mới, D-096): monorepo `main` = **`be3ad331ac03152015ab038c873e68d974faa188`** (`be3ad33`), chỉ đổi 5 file trong `safetransfer/` (helper định danh, IH01, 2 file test, bản sao `CONTRACT_STATUS.md`); `discord/` và `guardian/` giữ nguyên như baseline audit. [ĐÃ XÁC MINH 02/12: `be3ad33` = `origin/main` trên remote]
> Thiết kế TV3 đã duyệt (D-095). **Chưa freeze**: K06, K09, K10 vẫn PENDING cho tới khi bạn xác nhận và các acceptance dưới đây đạt.
> Không có secret, Discord ID hay STK thật trong tài liệu này. Gộp và thay các handoff TV2 trước (transfer-risk, QR, evidence K06, group trust K09, D-070, T-34, IH01) ở những điểm khác nhau; phần không nhắc lại vẫn giữ nguyên.

## 1. Tóm tắt

- Test của bot: **44 pass** (TV3 chạy lại 01/12, mock). Request `/v1/screen` của bot khớp đúng router Guardian của TV1.
- Ba luồng trên Discord **đều đang dừng** vì `UnconfiguredIdentityProvider` ném `ContractPendingError`. Đây là việc P0.
- Runtime demo: một API process (SafeTransfer + Guardian, cùng `API_BASE_URL`) và process bot của bạn.

## 2. Việc của TV2

| # | Việc | File (`discord/src/fraudweave_tv2/`) | Chi tiết | Nghiệm thu |
| --- | --- | --- | --- | --- |
| X5 | Cắm identity thật | `identity.py`, `services.py`, `flows.py`, `bot.py` | Vendor **đúng một file** `safetransfer/src/fraudweave/common/identity.py` + fixture `contracts/fixtures/identity/ih01_identity_vectors.json`, ghi commit nguồn; **không** tự viết HMAC, không cài package `fraudweave` (D-084). Lấy bản **T-37b** (thêm `channel_hash`) **trực tiếp từ monorepo tại commit `be3ad331ac03152015ab038c873e68d974faa188`**, không lấy từ bản chép tay hay từ `main` mới hơn: `git show be3ad33:safetransfer/src/fraudweave/common/identity.py` và `git show be3ad33:safetransfer/contracts/fixtures/identity/ih01_identity_vectors.json`, ghi SHA này vào header file vendor. Đối chiếu blob: `identity.py` = `f4e209a1fcc13eab55d53bd67da4a7480b25e29e`, IH01 = `024495e4e82dbd97120492294b8575888a6cfbe9` (`git ls-tree be3ad33 <path>`; IH01 phải giữ LF). IH01 mở rộng chỉ được coi là hoàn thành phía TV2 khi bạn chạy AT-01 pass trên bản vendor. Ánh xạ: `guild_hash(guild_id, key)`; `member_hash(guild_id, user_id, key)` (**đổi** từ `member_hash(user_id)`, dùng cho anchor và `set_by_hash`); `reporter_hash(user_id, key)` (cả `user_report` và `mod_confirmed`); `for_message(...)` → `channel_hash = channel_hash(guild_id, channel_id, key)`, `sender_hash = member_hash(guild_id, user_id, key)` (tiền tố `m_`, D-095 Q5) | AT-01: IH01 (gồm vector `channel_hash` mới) pass trong test của bạn |
| X7 | Mode cấu hình được | `config.py`, `contracts.py` (`TransferRiskRequest.mode` đang cố định mặc định `live`) | Thêm biến env (gợi ý `SAFE_TRANSFER_MODE`, `live`/`demo`), dùng cho mọi `transfer-risk` của bot. Máy demo: `demo`, đồng bộ với `FW_GUARDIAN_MODE=demo` và `FW_WEB_MODE=demo` của API. Lệch mode → `screening_expired` (an toàn, không Xanh). `mode` chỉ chọn tập dữ liệu khi tính verdict; **không** cấp quyền gì: quyền ghi evidence do grant theo API key quyết, nguồn gốc synthetic do server quyết (D-088). TV3 đang audit việc giới hạn `mode` theo client/triển khai (X12, T-31); nếu K03 đổi, TV3 sẽ báo trước | AT-03 chạy ở `demo` |
| X6 | Nút "Chuyển khoản" mang ID | `flows.py` `SafeTransferHandoff.build_url` (đang ném `ContractPendingError` khi có ID), `bot.py` | Có `screening_id` → nút mở `SAFE_TRANSFER_WEB_URL` + `#sid=` + ID (fragment, không query; D-095 Q6). Không có ID → nút mở `SAFE_TRANSFER_WEB_URL` (trang `/web` trống) để người dùng kiểm tra độc lập. Không đưa STK, text, Discord ID, key vào URL. ID không phải xác thực, không chứng minh người nhận an toàn | AT-09 (cùng T-29 của TV3): có ID → URL có `#sid=`; không ID → URL `/web` không tham số |
| B5 | Bỏ `display_name` khỏi `/v1/screen` | `bot.py` `_screening_request` | Guardian không dùng (D-095 Q4); field vẫn optional nên bỏ không làm hỏng request | Request không còn `display_name` |
| C7 | Xác nhận trước khi ghi `/setup` | `bot.py`, `flows.py` | Hiện rõ "cấu hình sẽ bị thay toàn bộ", người dùng xác nhận rồi mới `PUT` (D-082(4)); bot vẫn kiểm quyền Administrator | AT-05 |
| C8 | Bỏ `max_length=500` ở `Contradiction.message_vi` | `contracts.py` | Tránh Đỏ bị biến thành lỗi schema; copy hiện ≤ 103 ký tự nhưng không có trần chính thức | Test parse câu dài |
| — | Không tự retry ghi `/v1/evidence` | — | Như D-079(2), không có `confirmation_id` | — |

## 3. API TV3 (không đổi so với handoff trước)

| Endpoint | Điểm cần nhớ |
| --- | --- |
| `POST /v1/screen` (router của TV1, cùng app) | `X-API-Key` của bot; bucket rate limit riêng (600/phút); 503 `engine_unavailable` → **im lặng**, không báo "tin an toàn" |
| `POST /v1/transfer-risk` | 60/phút/client; `screening_id` ưu tiên hơn `claim_context`; ID lạ/hết hạn/lệch mode → reason `screening_expired` |
| `POST /v1/evidence` | `user_report` cho mọi client; `mod_confirmed` cần grant; thiếu grant → **403** (`code = bad_request`, chưa có mã `forbidden`, D-079(6)); nguồn gốc synthetic do server quyết (D-088), `mode` không ảnh hưởng quyền ghi |
| `PUT /v1/groups/{guild_hash}/trust` | Client phải nằm trong `FW_GROUP_TRUST_WRITERS`, không thì 403 (`bad_request`); `declared_accounts_only` + quỹ rỗng → 400 (D-082) |
| `POST /v1/qr/decode` | multipart một trường `image`; 1 decode đang chạy mỗi client; bạn tự giới hạn theo người dùng Discord |

Phía API, TV3 cấu hình cho máy demo: `API_KEYS` có client `bot`; `FW_EVIDENCE_GRANTS=bot:mod_confirmed` (không `simulation`); `FW_GROUP_TRUST_WRITERS=bot`.

## 4. Env của bot

Hiện có: `DISCORD_BOT_TOKEN`, `API_BASE_URL` (demo local: `http://127.0.0.1:8000`), `API_KEY` (key của client `bot`, TV3 cấp qua kênh riêng), `DISCORD_GUILD_IDS`, `DISCORD_CHANNEL_IDS`, `DISCORD_MOD_CHANNEL_ID`, `SAFE_TRANSFER_WEB_URL` (demo local: **`http://localhost:8000/web`**, thống nhất với API chạy `--host 127.0.0.1 --port 8000`; guard Host/Origin của `/web` chỉ nhận `localhost`/`127.0.0.1`/`[::1]` khi `FW_WEB_TRUSTED_ORIGINS` trống, và config của bot cũng chỉ cho `http` với localhost), `DELETE_TIER3_MESSAGES`. **Giới hạn demo local:** link chỉ mở được trong trình duyệt **trên chính máy demo** (Discord client chạy trên máy đó); điện thoại/máy khác sẽ mở `localhost` của chính nó. Mở cho máy khác cần `FW_WEB_TRUSTED_ORIGINS` + HTTPS + AT-12 (K12), ngoài phạm vi demo local. Thêm: `FW_IDENTITY_HMAC_KEY` (TV3 cấp; chỉ bot giữ, ≥ 32 ký tự, không đổi trong suốt dữ liệu demo; khác `FW_HMAC_KEY`, bot không cần `FW_HMAC_KEY`) và biến mode ở X7.

## 5. Fixture dùng làm mock

- `safetransfer/contracts/fixtures/transfer/*.json` (12 golden; gửi với `mode=demo`; cách dùng ở §9.5).
- `safetransfer/contracts/fixtures/identity/ih01_identity_vectors.json` tại `be3ad33` (13 vector: 10 cũ không đổi + 3 `channel_hash`; must_equal a–c, must_differ a–h).
- `guardian/contracts/fixtures/screen/s01…s05` (request/response `/v1/screen` của TV1).
- `safetransfer/contracts/fixtures/qr/` (payload VietQR).

## 6. Acceptance (bạn chạy trên Discord test guild, TV3 ghi biên bản)

| AT | Kịch bản | Mong đợi |
| --- | --- | --- |
| AT-01 | IH01 | Output helper vendor = vector |
| AT-03 | Gửi 12 golden (`mode=demo`) qua `ApiClient` | verdict/action khớp fixture |
| AT-04 | `/check-qr` ảnh QR demo; ảnh không QR; API 503 | 200; 422; "Không kiểm tra được" |
| AT-05 | `/setup` bởi admin (có xác nhận); bởi member; key không phải writer | 200; 0 request; 403 |
| AT-06 | `/report` hai lần cùng người báo | 201 `unverified` có `r_…`; lần 2 200, `distinct_reporters` không tăng |
| AT-07 | `/confirm` bởi moderator; mất quyền giữa chừng; key thiếu grant | 201/200 `verified`; 0 request; 403 |
| AT-09 | Tin bị cảnh báo → nút → trang `/web#sid=…` (trên máy demo); tin không có ID → nút → `/web` | ID không xuất hiện trong log/`Referer`; context được dùng; ID hết hạn/lệch mode → `screening_expired`, không Xanh dựa trên context đó; `/web` không ID vẫn kiểm tra độc lập được |
| AT-10 | Gate G2 (**khác** golden G2): tin synthetic nhân danh org có trong registry + STK synthetic | Guardian tier ≥ 2 → nút → Đỏ C2 |
| AT-11 | Log bot trong các AT trên | Không có STK thô, Discord ID, text tin nhắn |

Các AT trên dùng STK synthetic dải `999000…` ngoài seed (D-088), không dùng STK thật.

## 7. Việc bạn cần xác nhận

| K | Nội dung | Hạn |
| --- | --- | --- |
| K01 | Vendor helper + IH01 mở rộng; `sender_hash` = `member_hash` | trước 05/12 |
| K06 | Payload evidence hiện tại, quyền theo grant | trước 05/12 |
| K09 | Thay toàn bộ, giới hạn 20/10, bước xác nhận | trước 05/12 |
| K10 | Fragment `#sid=` | trước 05/12 |
| K08 | Phía consumer của `/v1/screen` (owner schema là TV1): request bot gửi sau khi bỏ `display_name`, các field response bot đọc, cách xử lý 503/429/timeout (§9.6) | trước 05/12 |

## 8. Còn là stub

Phía bạn: marker K01 (`identity.py`), K07/K08/K06/K09 (`contracts.py`), K10 (`flows.py`). Phía TV3: Web Check đã đọc `#sid=` (T-29 done 02/12, D-100), hook cache chung đã có (T-31 done 02/12; TV1 còn X1 + bỏ override X3), `channel_hash` đã có (T-37b done, D-096, commit `be3ad33`). CI ở `discord/.github` không chạy trong monorepo; tạm chạy tay trước gate.

## 9. Hoàn thiện sau final review (02/12)

Các điểm dưới đây làm rõ handoff; không đổi contract, không freeze K nào.

### 9.1 Timeout budget
| Lời gọi | Bot (hiện tại) [ĐÃ XÁC MINH] | Server | Hành vi khi hết hạn |
| --- | --- | --- | --- |
| `/v1/screen` | 5 s (`services.py:37`) | Chưa có timeout (X10 của TV1). Đề xuất [GIẢ ĐỊNH, TV1 chốt sau khi đo checkpoint thật]: chờ hàng đợi ≤ 1 s + suy luận ≤ 3 s, để server trả 503 **trước** khi bot hết 5 s | Timeout/503 → **im lặng**, không báo "tin an toàn", không retry |
| `/v1/transfer-risk`, `/v1/evidence`, `PUT …/trust` | 5 s | Benchmark p95 hoãn khỏi MVP (D-102); timeout 5 s giữ nguyên | "Không kiểm tra được", không bao giờ hiện Xanh; không tự retry `/v1/evidence` |
| `/v1/qr/decode` | 35 s (`api.py:230`) | chờ ≤ 2,0 s + decode ≤ 3,0 s; khởi động worker ≤ 30 s (lần đầu) | 503/timeout → "Không kiểm tra được" |
Không cần đổi timeout của bot. Nếu TV1 chốt ngân sách `/v1/screen` khác thì giữ quy tắc: tổng phía server < timeout của bot.

### 9.2 Nạp env
- Bot tự nạp `discord/.env` (`main.py`: `load_dotenv(..., override=False)`, biến đã có trong shell thắng) [ĐÃ XÁC MINH].
- API process (SafeTransfer + Guardian) **không** có bộ nạp file env: `safetransfer` và `guardian` chỉ đọc biến môi trường của process [ĐÃ XÁC MINH: không có `dotenv`]. TV3 nạp biến vào shell rồi mới chạy uvicorn.
- `FW_IDENTITY_HMAC_KEY` và `API_KEY` chỉ nằm trong `discord/.env` (không commit), TV3 cấp qua kênh riêng. Bot không cần `FW_HMAC_KEY`, `DATABASE_URL`.

### 9.3 Cách ly mode
| Nơi | Biến | Máy demo | Tác dụng |
| --- | --- | --- | --- |
| Bot | `SAFE_TRANSFER_MODE` (X7; `contracts.py:57` hiện mặc định `live`) | `demo` | `mode` trong body `transfer-risk` |
| API, Guardian | `FW_GUARDIAN_MODE` | `demo` | Ghi cache kèm mode (sau X1), Guardian thấy org synthetic |
| API, trang `/web` | `FW_WEB_MODE` | `demo` | Mode của trang Check (server quyết, client không chọn) |
Ba biến phải cùng giá trị. Lệch → ID coi như không tồn tại, reason `screening_expired`, không Xanh dựa trên context. `mode` chỉ chọn tập dữ liệu, không cấp quyền (§2 X7). DB live không được nạp seed synthetic.

### 9.4 Phụ thuộc T-29 (AT-09)
- **Cập nhật 02/12:** trang `/web` đã đọc `#sid=` (T-29 done 02/12, D-100; commit `16f99d2`, `ec182d3`, `922bf3e`): ID phải đúng dạng `scr_` + 22 ký tự base64url, chỉ đặt trong fragment (`<SAFE_TRANSFER_WEB_URL>#sid=<id>`), không query. Trang xoá fragment ngay, giữ ID trong bộ nhớ; ID hợp lệ thì claim lấy từ Discord và các ô tự xưng bị khoá; ID sai dạng/lạ/hết hạn/lệch mode → người dùng tự kiểm, không bao giờ Xanh từ ID đó.
- Bạn làm X6 ngay được; AT-09 chỉ chạy được khi đủ: T-29 (TV3, done 02/12), X3 (TV1 bỏ override; hook T-31 đã có), X1 (TV1 ghi kèm mode), X5 (identity).

### 9.5 Golden fixtures (AT-03)
- Lấy từ `safetransfer/contracts/fixtures/transfer/` tại `be3ad33` (12 file, không đổi từ baseline audit). Mọi request có `mode=demo`.
- `expected` là điều kiện **phải chứa / không được chứa** (`*_include`, `*_forbidden`), không so bằng toàn bộ response. E1 mong đợi HTTP 422 `invalid_recipient`, không có verdict.
- Chỉ chạy trên API dùng DB demo đã nạp seed synthetic (`scripts/seed_db.py`, TV3 làm) với `mode=demo`. Name Inquiry Mock chỉ có tác dụng ở demo. Không chạy trên DB live.
- Golden **G2** (quỹ nhóm khai báo → Xanh) **khác** Gate G2 (AT-10). Không sửa `expected` theo tên kịch bản.

### 9.6 Xác nhận K08 phía TV2
TV1 sở hữu schema `/v1/screen`; bạn là consumer. Cần xác nhận bằng văn bản (dòng K08 ở §7):
1. Request bot gửi sau B5 (không `display_name`) khớp schema TV1 tại baseline (fixture `guardian/contracts/fixtures/screen/s01…s05`).
2. Danh sách field response bot đọc (tier, `screening_id`, nội dung cảnh báo), và việc bỏ qua field lạ (`extra="ignore"`, `contracts.py:32`).
3. 503 `engine_unavailable`, 429, timeout → im lặng, không hiện cảnh báo giả hay trấn an giả.
Chưa có xác nhận này thì K08 vẫn PENDING.

## 10. Cập nhật 02/12 — SafeTransfer Live (D-104), chưa implement

- `/web` thành **Unified Live Web** (dữ liệu thật + kịch bản synthetic trong phiên kiểm thử được cấp quyền). Nút "Chuyển khoản" vẫn trỏ `<SAFE_TRANSFER_WEB_URL>#sid=<id>`, không đổi.
- Policy sắp lên `st-policy-0.3` (T-41):
  - Reason mới `historical_fraud_report` (Vàng), `no_known_risk` (Xanh, chỉ `/web`), `account_lookup_failed`.
  - Bot cần hiển thị được reason lạ mà không crash; `reason_codes` vẫn là danh sách chuỗi.
- **Bot không tra tên chủ tài khoản.** `/v1/transfer-risk` giữ `name_inquiry.holder_name_masked` như hiện tại. Vì không có lookup, cùng một tài khoản bình thường có thể ra **Xám ở bot** nhưng **Xanh trên `/web`**. Mọi cảnh báo, contradiction và evidence phải giống nhau khi bằng chứng như nhau (một Risk Engine).
- Bảng ngân hàng sắp mở rộng (T-39). BIN trước đây trả `unknown_bank` (ví dụ HDBank) sẽ thành hợp lệ.
