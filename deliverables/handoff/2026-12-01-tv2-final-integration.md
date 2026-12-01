# Handoff TV2 (Vinh): bot Discord nối với API thật

> TV3 → TV2, 01/12/2026. Nguồn: monorepo `FraudWaveAI` `main` = `8f56db8` (`discord/` = `e8dcd86`, `safetransfer/` = `b022fb6`). Contract: K01, K03, K05/K06, K08, K09, K10.
> Thiết kế TV3 đã duyệt (D-095). **Chưa freeze**: K06, K09, K10 vẫn PENDING cho tới khi bạn xác nhận và các acceptance dưới đây đạt.
> Không có secret, Discord ID hay STK thật trong tài liệu này. Gộp và thay các handoff TV2 trước (transfer-risk, QR, evidence K06, group trust K09, D-070, T-34, IH01) ở những điểm khác nhau; phần không nhắc lại vẫn giữ nguyên.

## 1. Tóm tắt

- Test của bot: **44 pass** (TV3 chạy lại 01/12, mock). Request `/v1/screen` của bot khớp đúng router Guardian của TV1.
- Ba luồng trên Discord **đều đang dừng** vì `UnconfiguredIdentityProvider` ném `ContractPendingError`. Đây là việc P0.
- Runtime demo: một API process (SafeTransfer + Guardian, cùng `API_BASE_URL`) và process bot của bạn.

## 2. Việc của TV2

| # | Việc | File (`discord/src/fraudweave_tv2/`) | Chi tiết | Nghiệm thu |
| --- | --- | --- | --- | --- |
| X5 | Cắm identity thật | `identity.py`, `services.py`, `flows.py`, `bot.py` | Vendor **đúng một file** `safetransfer/src/fraudweave/common/identity.py` + fixture `contracts/fixtures/identity/ih01_identity_vectors.json`, ghi commit nguồn; **không** tự viết HMAC, không cài package `fraudweave` (D-084). Lấy bản **sau T-37b** (thêm `channel_hash`). Commit nguồn: **`<SHA — TV3 điền sau khi T-37b được nghiệm thu và commit>`**. IH01 mở rộng chỉ được coi là hoàn thành phía TV2 khi bạn chạy AT-01 pass trên bản vendor. Ánh xạ: `guild_hash(guild_id, key)`; `member_hash(guild_id, user_id, key)` (**đổi** từ `member_hash(user_id)`, dùng cho anchor và `set_by_hash`); `reporter_hash(user_id, key)` (cả `user_report` và `mod_confirmed`); `for_message(...)` → `channel_hash = channel_hash(guild_id, channel_id, key)`, `sender_hash = member_hash(guild_id, user_id, key)` (tiền tố `m_`, D-095 Q5) | AT-01: IH01 (gồm vector `channel_hash` mới) pass trong test của bạn |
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

- `safetransfer/contracts/fixtures/transfer/*.json` (12 golden; gửi với `mode=demo`).
- `safetransfer/contracts/fixtures/identity/ih01_identity_vectors.json` (sau T-37b có thêm vector `channel_hash`; dùng đúng bản ở commit SHA ghi tại X5).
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

## 8. Còn là stub

Phía bạn: marker K01 (`identity.py`), K07/K08/K06/K09 (`contracts.py`), K10 (`flows.py`). Phía TV3: Web Check chưa đọc `#sid=` (T-29), hook cache chung chưa có (T-31), `channel_hash` chưa có (T-37b). CI ở `discord/.github` không chạy trong monorepo; tạm chạy tay trước gate.
