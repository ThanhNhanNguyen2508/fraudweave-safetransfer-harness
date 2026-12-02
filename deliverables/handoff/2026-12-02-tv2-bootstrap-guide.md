# TV2 bootstrap guide — Discord bot trên monorepo FraudWaveAI (máy mới)

> Từ TV3 gửi TV2 (Vinh), 02/12/2026. Nguồn: `origin/main` = `922bf3e`. Đi kèm final handoff `2026-12-01-tv2-final-integration.md` (X5, X6, X7, AT-01/03–07/09–11) và runbook của bạn `discord/docs/demo-runbook.md`. Guide này lo phần dựng môi trường và chạy thật. Việc phải sửa code và lý do nằm trong final handoff.
> Không có secret, token, ID Discord, STK thật hay đường dẫn máy TV3 trong file này. `<...>` là giá trị bạn tự điền.

**Nhãn trạng thái**
- **VERIFIED**: TV3 (agent) đã chạy hoặc đọc code trên bản clone sạch, 02/12.
- **REPORTED**: tài liệu hoặc người báo, agent chưa tự chạy.
- **PENDING**: chưa ai chạy, hoặc đang chờ người khác.

**Test mock không phải bằng chứng E2E Discord.** Đến hôm nay **chưa có** lần chạy nào với Discord thật cộng API thật.

> **Còn PENDING:** Discord Gateway thật, model inference thật (Guardian), full E2E Discord → Guardian → SafeTransfer → `/web`.
> **Quyết định TV3 (D-101, 02/12):**
>
> - Phát triển độc lập bằng seed synthetic + demo mode.
> - Secret theo least privilege. Bạn chỉ gọi Unified API nên **không nhận** `DATABASE_URL` hay `FW_HMAC_KEY` của TV3.
> - Local demo là mặc định; không bắt buộc deploy công khai.

## 0. Audit `discord/` hiện tại (`922bf3e`)

### Bot foundation đã implement [VERIFIED đọc code]
- Allowlist guild và channel, bỏ qua tin của bot, chống trùng event, giới hạn theo user và toàn cục.
- API client async có `X-API-Key` và request ID, không tự retry, tôn trọng `Retry-After`, timeout 5 s, fail-closed.
- Slash command `/transfer`, `/report`, `/confirm`, `/setup`, `/check-qr`, đồng bộ theo từng guild trong allowlist (`setup_hook`).
- `WarningView` có nút "Báo cáo", nút "Moderator xác nhận" (kiểm `administrator` hoặc `manage_messages`) và nút link "Mở SafeTransfer Check".
- `/setup` chỉ cho administrator.
- `/check-qr` giữ ảnh trong bộ nhớ, gửi multipart một trường `image`, rồi gọi `transfer-risk` chỉ với QR.

### Adapter còn stub (fail-closed)
| Chỗ | Hiện trạng | Hệ quả trên Discord thật |
| --- | --- | --- |
| `identity.py` `UnconfiguredIdentityProvider` (marker K01) | Mọi hàm ném `ContractPendingError` | **Screening tin nhắn không chạy**: bot chỉ trả lời một lần "Bot chưa được cấu hình đầy đủ…". `/confirm`, nút xác nhận và `/setup` cũng fail |
| `flows.py` `SafeTransferHandoff.build_url(screening_id)` (marker K10) | Có ID là ném `ContractPendingError` | Nút chỉ mở `/web` trơn, không mang ngữ cảnh |
| `bot.py` `_HASH_PATTERNS["s"]` = `^s_…` | Bắt `sender_hash` dạng `s_` | Lệch thống nhất D-095/D-096: `sender_hash` = giá trị `member_hash` (`m_…`). Gửi `m_` sẽ bị chính bot chặn (X5) |
| `_screening_request` gửi `sender.display_name` | Có gửi | Cần bỏ (final handoff) |
| `/check-qr`, `transfer-risk` | `mode` mặc định `live`, không cấu hình được | QR synthetic `999000…` ở live luôn ra Xám (X7) |

### `result.screening_id` → `WarningView` → `#sid=` [VERIFIED đọc code, `bot.py` dòng 139–145 và 416–427]
- `_present_screening(message, result)` tạo `WarningView(self.services)` và **không truyền** `result.screening_id`.
- `WarningView.__init__` gọi `build_url()` không có ID, nên URL luôn là `<SAFE_TRANSFER_WEB_URL>` trơn.
- Vì vậy dù identity đã cấu hình, trang `/web` vẫn không nhận ngữ cảnh Discord. Đây là X6.
- Cần sửa:
  1. `WarningView(services, screening_id=result.screening_id)`.
  2. `build_url(screening_id)` trả về `<base>#sid=<id>`, chỉ khi ID khớp `^scr_[A-Za-z0-9_-]{22}$`. Không đặt ID vào query. ID sai dạng thì trả URL trơn.
  3. Bỏ `ContractPendingError` ở nhánh đó.
- Phía TV3 đã sẵn sàng (T-29 done, `16f99d2`): trang xoá fragment ngay khi mở và chỉ gửi ID trong body. ID lạ, hết hạn hoặc lệch mode thì ra `screening_expired`, không bao giờ Xanh.

### Chỉ test bằng mock [VERIFIED: 44 pass trên bản clone sạch, Python 3.11]
- `tests/` dùng HTTP giả (transport giả) và object Discord giả. Không có test nào kết nối Discord gateway, Guardian hay SafeTransfer thật.
- Theo runbook, I03–I14 mới phủ bằng mock hoặc unit test.

### Đã nghiệm thu với API hoặc Discord thật
- **Chưa có.** Runbook cũng ghi "does not claim a live integration pass".

### Khác
- `discord/` **không có `uv.lock`**. Dependency trôi theo ngày cài (hôm nay `discord.py` 2.7.1). Khuyến nghị thêm `uv.lock` để `main` tái lập được.
- README nói `.venv` cũ tạo bằng Python 3.14. Nên dùng 3.11.
- CI `discord/.github/workflows` không chạy trong monorepo (GitHub chỉ đọc `.github/` ở gốc repo), nên tạm chạy tay trước gate.

## 1. Cần cài

- Git, [uv](https://docs.astral.sh/uv/), Docker Desktop (để chạy API SafeTransfer local).
- Một tài khoản Discord và một **private test guild** do bạn tạo. Không dùng server thật có người ngoài.

## 2. Clone và chạy test của bot

```powershell
cd <thư-mục-làm-việc>
git clone https://github.com/ThanhNhanNguyen2508/FraudWaveAI.git
cd FraudWaveAI\discord
uv venv --python 3.11
uv pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m pytest -q          # 44 pass (mock)
.\.venv\Scripts\python.exe -m ruff check . ; .\.venv\Scripts\python.exe -m ruff format --check .
```

## 3. Dựng API thật để bot gọi

Có hai lựa chọn:
- **(A) Chỉ SafeTransfer**, đủ cho `/transfer`, `/report`, `/check-qr` và `/setup`. Không có `/v1/screen`.
- **(B) Unified API** (SafeTransfer + Guardian), cần cho screening tin nhắn và AT-09/10. Dùng (B) khi TV1 đã xong X1 + X2, nếu không app gộp chạy bản SafeTransfer cũ, xem guide TV1 §4.

(A), trong terminal riêng:

```powershell
cd ..\safetransfer
uv sync
Copy-Item .env.example .env
python -c "import secrets; print(secrets.token_hex(32))"   # FW_HMAC_KEY
python -c "import secrets; print(secrets.token_hex(16))"   # mật khẩu Postgres, key cho client bot
```

Trong `safetransfer\.env` (chỉ trên máy bạn):
- `POSTGRES_PASSWORD` và `DATABASE_URL=postgresql://fraudweave:<mk>@localhost:5432/fraudweave`.
- `FW_HMAC_KEY=<64 hex>`.
- `API_KEYS=bot:<key-bot>,web:<key-web>`.
- `FW_EVIDENCE_GRANTS=bot:mod_confirmed`.
- `FW_GROUP_TRUST_WRITERS=bot`.
- `FW_WEB_MODE=demo`.

```powershell
docker compose --env-file .env up -d db
uv run --env-file .env alembic upgrade head
uv run --env-file .env python scripts/seed_db.py
uv run --env-file .env uvicorn fraudweave.api.main:app --no-access-log --no-proxy-headers
# Kiểm tra: http://127.0.0.1:8000/v1/health và http://localhost:8000/web
```

[VERIFIED trên bản clone sạch] health ok; G1 demo ra Xanh; `screening_id` lạ ra Xám kèm `screening_expired` (cả `/v1` lẫn `/web/api/check`); `/web` trả 200.

- QR demo synthetic: `uv run python scripts/gen_demo_qr.py` ghi 3 PNG vào `safetransfer\out\demo_qr\` (gitignored).
- Registry thật T-34 (40 org) **không có trên Git và bạn không cần** (D-073, D-101). Dev bằng seed synthetic ở demo mode.
- `DATABASE_URL`, `POSTGRES_PASSWORD`, `FW_HMAC_KEY` ở trên là secret **tự sinh** cho instance local của chính bạn. Khi gọi API chung của TV3/TV1, bot chỉ cần `API_BASE_URL`, `API_KEY` và `FW_IDENTITY_HMAC_KEY`.

## 4. Discord Developer Portal [các bước UI: CHƯA KIỂM CHỨNG bởi agent, đối chiếu tài liệu Discord nếu giao diện đổi]

1. Vào https://discord.com/developers/applications → **New Application**. Đặt tên test, ví dụ `FraudWeave-Test-<tên>`.
2. Tab **Bot**:
   - **Reset Token** rồi dán token vào `DISCORD_BOT_TOKEN` trong `discord\.env`. Không đưa token vào chat, ảnh chụp hay commit.
   - Tắt **Public Bot** để chỉ bạn mời được.
3. Tab **Bot → Privileged Gateway Intents**: bật **Message Content Intent**, vì bot đặt `intents.message_content = True`. Không cần Presence. Server Members cũng không cần, vì `joined_at` đi kèm tin nhắn trong guild [GIẢ ĐỊNH].
4. Tab **OAuth2 → URL Generator**:
   - Scopes: `bot`, `applications.commands`.
   - Bot permissions: View Channels, Send Messages, Embed Links, Read Message History, Use Application Commands.
   - Chỉ khi thử `DELETE_TIER3_MESSAGES=true` mới thêm Manage Messages.
   - Mở URL vừa sinh, chọn private test guild, rồi Authorize.
5. Trong Discord client:
   - **User Settings → Advanced → Developer Mode** bật.
   - Chuột phải server → *Copy Server ID* → `DISCORD_GUILD_IDS`.
   - Chuột phải kênh test → *Copy Channel ID* → `DISCORD_CHANNEL_IDS`.
   - Kênh moderator (tuỳ chọn) → `DISCORD_MOD_CHANNEL_ID`.
6. Kênh test chỉ chứa nội dung synthetic: STK dải `999000…`, tổ chức `EVN-demo`. Tạo một tài khoản phụ không có quyền admin để thử phân quyền.

## 5. Cấu hình bot (`discord\.env`, không commit)

| Biến | Giá trị |
| --- | --- |
| `DISCORD_BOT_TOKEN` | token ở §4 |
| `API_BASE_URL` | `http://127.0.0.1:8000`: chỉ origin, không có path. Ngoài localhost phải là HTTPS |
| `API_KEY` | key của client `bot` trong `API_KEYS`. Dùng API của TV3/TV1 thì xin key riêng qua kênh riêng |
| `DISCORD_GUILD_IDS`, `DISCORD_CHANNEL_IDS` | ID dạng số, cách nhau bằng dấu phẩy |
| `DISCORD_MOD_CHANNEL_ID` | một ID, tuỳ chọn |
| `SAFE_TRANSFER_WEB_URL` | `http://localhost:8000/web`: không query, không fragment |
| `DELETE_TIER3_MESSAGES` | `false` |
| `FW_IDENTITY_HMAC_KEY` | **sau X5**: khoá định danh. Dev riêng thì tự sinh, ≥ 32 ký tự. Demo chung thì dùng khoá TV3 cấp. Phải khác `FW_HMAC_KEY` |

Bot tự nạp `discord\.env` (`python-dotenv`, không ghi đè biến đã có trong shell).

## 6. Khởi động và kiểm tra

```powershell
cd discord
.\.venv\Scripts\python.exe -m fraudweave_tv2.main
```

- Log phải có dòng ready, không có `SettingsError`.
- Trong guild test, gõ `/` phải thấy `transfer`, `report`, `confirm`, `setup`, `check-qr`. Lệnh đồng bộ theo guild nên hiện gần như ngay.

Ma trận chạy thật (ghi pass/fail, `request_id` đã che; không ghi nội dung, ID hay STK):

| Bước | Trước X5/X6 (code hiện tại) | Sau X5 + X6 + Unified API |
| --- | --- | --- |
| `/transfer` | Mở `/web` trơn: chạy được | Như cũ |
| `/check-qr` với ảnh từ `gen_demo_qr.py` | Chạy được với API (A). Ở `live` luôn ra Xám, vì dữ liệu synthetic bị bỏ qua (X7) | Có `mode=demo` (X7): ảnh R1 ra Đỏ (evidence synthetic đã xác minh). Ảnh G1 không ra Xanh, vì QR không mang claim và Xanh luôn cần claim |
| `/report` (`user_report`) | Chạy được với API (A): API trả 201 lần đầu, 200 khi gộp | Kèm `reporter_hash` (`r_…`) |
| `/confirm`, nút xác nhận | Fail-closed (K01) | Cần `FW_EVIDENCE_GRANTS=bot:mod_confirmed`; tài khoản không phải moderator bị từ chối |
| `/setup` | Fail-closed (K01) | Admin ghi được; member bị từ chối trước khi gọi API |
| Gửi tin nhắn synthetic trong kênh allowlist | Bot báo "chưa được cấu hình đầy đủ" một lần | Gọi `/v1/screen`; tier ≥ 1 thì hiện cảnh báo Guardian và các nút |
| Nút "Mở SafeTransfer Check" | URL trơn | `/web#sid=scr_…`: thanh địa chỉ mất `#sid`, ô tự xưng bị khoá, kết quả có mục "Ngữ cảnh từ tin nhắn Discord" |
| Mở lại link sau 30 phút, hoặc đổi mode | — | Trang báo hết hạn, người dùng tự kiểm; không Xanh |

## 7. Việc của bạn trước Discord E2E (chi tiết trong final handoff)

1. **X5:**
   - Vendor `safetransfer/src/fraudweave/common/identity.py` và `contracts/fixtures/identity/ih01_identity_vectors.json` từ `main` (giống bản T-37b `be3ad33`). Chạy IH01 trong test của bạn (AT-01).
   - Viết `IdentityProvider` thật:
     - `guild_hash(guild_id)`
     - `channel_hash(guild_id, channel_id)`
     - `member_hash(guild_id, user_id)`; `sender_hash` dùng đúng giá trị này
     - `reporter_hash(user_id)`
   - Sửa pattern `s_` thành `m_`. Bỏ `display_name`.
2. **X6:** truyền `screening_id` như §0.
3. **X7:** cấu hình `mode` (demo/live) cho `transfer-risk`, mặc định `live`.
4. Thêm `uv.lock`.

## 8. Phân loại phụ thuộc

### Đã có trên Git
- API SafeTransfer đầy đủ: docker compose, migration, seed synthetic, `.env.example`, `uv.lock`.
- `/web` đọc `#sid=` (T-29). Hook cache T-31.
- `identity.py` có `channel_hash` (T-37b) cùng IH01. Golden fixtures `contracts/fixtures/transfer`, OpenAPI.
- Code bot hiện tại, test mock, runbook.

### TV3 cần bàn giao thêm (kênh riêng, không qua Git/chat công khai)
- **Dev độc lập (mặc định):** TV3 không gửi secret; bạn tự sinh mọi giá trị (§3, §5).
- **Chỉ khi integration chung** (least privilege, D-101): `API_BASE_URL`, cùng một API key riêng cho client `bot` có grant `mod_confirmed` và quyền ghi group trust. Không bao giờ gửi `DATABASE_URL` hay `FW_HMAC_KEY`.
- `FW_IDENTITY_HMAC_KEY` của môi trường integration chung, để hash khớp dữ liệu demo chung. Dev riêng thì tự sinh.
- Registry thật T-34: không bàn giao. TV3 nghiệm thu các ca tổ chức thật trên DB demo của TV3 hoặc môi trường chung (D-101). Hosting: local demo là mặc định (K12 không bắt buộc cho MVP).

### TV2 tự cấu hình
- Discord Application/Bot, intent, invite, allowlist, `discord\.env` (§4–5).
- API SafeTransfer local (§3).

### Chờ thành viên khác
- TV1: X1 + X2 (app gộp dùng đúng SafeTransfer hiện tại), X3, model thật trên Unified API. Cần cho screening và AT-09/10.
- TV3: K12 (URL công khai, hosting). TV3 xác nhận K06/K09/K10 sau khi bạn trả lời final handoff.

## 9. Acceptance cần chạy

| Mã | Nội dung | Điều kiện |
| --- | --- | --- |
| Suite bot | `pytest` (mock) + ruff sạch | Ngay |
| AT-01 | IH01 trong test của bạn khớp `identity.py` | X5 |
| AT-03..07 | Báo cáo, xác nhận moderator, `/setup` admin/member, `/check-qr` đi qua API thật (theo final handoff) | X5, X7, API (A) |
| AT-09 | Tin nhắn → cảnh báo → nút `#sid=` → `/web` dùng claim Discord; ID hết hạn/lệch mode không Xanh. Trình duyệt thật, cùng TV3 trong T-30 | X5, X6, Unified API (TV1) |
| AT-10/11 | Gate G2 qua nút; lỗi/timeout API → "Không kiểm tra được", không verdict | Như trên |

Không đánh pass cho ca bị chặn. Không coi test mock là pass E2E.
