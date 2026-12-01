# Handoff TV2 — Shared Discord Identity Helper + fixture IH01 (K01, T-37) · 2026-12-01

> Gửi: TV2 (Vinh). Từ: TV3. Bàn giao này dùng cho **luồng 2** (`/report`, `/confirm`) và **luồng 3** (`/setup`) (D-077). Luồng 1 (Guardian screening) do TV1 và TV2 thống nhất riêng; định danh người gửi trong luồng 1 phải tương thích `member_hash` (D-078).
> Trạng thái: TV3 đã nghiệm thu T-37 (D-085). Hiện chỉ có test phía TV3. **Tương thích chéo với code TV2 [CHƯA KIỂM CHỨNG]**: chỉ coi là đạt khi CI của TV2 chạy IH01 pass. K01 vẫn DRAFT-TV3, chưa FROZEN.
> Không có secret, Discord ID thật hay STK thật trong tài liệu này.

## 1. Nguồn

| Mục | Giá trị |
| --- | --- |
| Repo | `FraudWaveAI-Momo`, nhánh `tv3/identity-helper` |
| Commit nguồn | **`<SHA — TV3 điền sau khi commit>`** |
| Helper | `src/fraudweave/common/identity.py`: một file, chỉ thư viện chuẩn, không import `fraudweave` |
| Fixture | `contracts/fixtures/identity/ih01_identity_vectors.json`: IH01, synthetic, khoá giả công khai |
| Test mẫu | `tests/contract/test_identity_fixtures.py`: tính lại IH01 độc lập bằng `hmac` chuẩn |

Tên **IH01** được chọn để không trùng mã ca nghiệm thu I01–I14 của TV2.

## 2. API

```python
IDENTITY_KEY_ENV = "FW_IDENTITY_HMAC_KEY"
MIN_IDENTITY_KEY_LENGTH = 32

identity_key_from_env(environ=None) -> bytes          # đọc FW_IDENTITY_HMAC_KEY (strip, >= 32 ký tự, UTF-8, không giải hex)
guild_hash(guild_id, key) -> str                       # "g_" + 32 hex
member_hash(guild_id, user_id, key) -> str             # "m_" + 32 hex, THEO GUILD
reporter_hash(user_id, key) -> str                     # "r_" + 32 hex, TOÀN DEPLOYMENT

class InvalidIdentityKeyError(ValueError)              # khoá thiếu/ngắn/rỗng
class InvalidDiscordIdError(ValueError)                # ID không hợp lệ
```

- **Công thức:** `prefix + hex(HMAC_SHA256(key, "fw-id:v1:<domain>:<id>[:<id>]"))[:32]`, với domain là `guild`, `member`, `reporter`.
- **ID hợp lệ:**
  - `int` dương hoặc chuỗi thập phân ASCII, không số 0 đầu, không khoảng trắng, không dấu `+`, ≤ 2^64−1.
  - `bool`, `float`, chuỗi rỗng, chữ số Unicode khác ASCII đều bị từ chối.
  - `123` và `"123"` cho cùng kết quả. Chuỗi không bao giờ bị trim; truyền thẳng `int` từ `discord.py` là an toàn nhất.
- **Thông báo lỗi** là chuỗi cố định, không chứa ID hay khoá. Module không log, không I/O ngoài đọc biến môi trường.

## 3. Thay đổi cần làm ở TV2

Đối chiếu với TV2 `e8dcd86` (`src/fraudweave_tv2/identity.py`, `flows.py`, `bot.py`):

| Chỗ trong TV2 | Hiện tại | Cần đổi |
| --- | --- | --- |
| `IdentityProvider.guild_hash(guild_id)` | stub raise | `identity.guild_hash(guild_id, key)` |
| `IdentityProvider.member_hash(user_id)` | stub, **không có guild** | Đổi chữ ký thành `member_hash(guild_id, user_id)` → `identity.member_hash(guild_id, user_id, key)` |
| `flows.build_group_trust_request` | `identity.member_hash(actor_id)`, `identity.member_hash(member_id)` | Truyền thêm `guild_id` cho cả `set_by_hash` và từng anchor |
| `IdentityProvider.reporter_hash(user_id)` | stub raise | `identity.reporter_hash(user_id, key)`, chữ ký giữ nguyên |
| `/report`, nút "Báo cáo" (`flows.build_user_report`) | không gửi `reporter_hash` | Gửi `reporter_hash` cho cả `user_report` (D-080) |
| `IdentityProvider.for_message(...)` (luồng 1) | stub raise | **Không thuộc bàn giao này.** Giữ fail-closed tới khi TV1 và TV2 chốt K07/K08. Nếu dùng `sender_hash`, phải bằng đúng giá trị `member_hash(guild_id, user_id)` (xem spec TV1) |
| `is_anchor` | client tự tính | **Hoãn** (D-079(1)). Không tự đánh dấu, không coi là bằng chứng tin cậy |

Regex tiền tố hiện có của TV2 (`^g_…`, `^m_…`, `^r_…` với `[A-Za-z0-9_-]{1,62}`) nhận được output 34 ký tự, không cần sửa.

## 4. Cách tích hợp (khuyến nghị: vendor một file)

1. Chép `identity.py` vào TV2, ví dụ `src/fraudweave_tv2/vendor/fw_identity.py`. Ghi đầu file: commit nguồn của TV3 và câu "không sửa tay; cập nhật bằng cách chép lại".
2. Chép `ih01_identity_vectors.json` vào `tests/fixtures/`.
3. Chép `tests/contract/test_identity_fixtures.py` và **sửa dòng import** `from fraudweave.common import identity` thành module vendor của TV2, cùng đường dẫn fixture. Phần tính lại độc lập bằng `hmac` giữ nguyên.
4. Chạy test đó trong CI (Python 3.11 và 3.14 như CI hiện tại). Đây là bằng chứng tương thích chéo.
5. **Không** cài package `fraudweave` (kéo theo FastAPI, SQLAlchemy, Alembic, psycopg, OpenCV, Pillow).

Import trực tiếp từ repo TV3 cũng được nếu TV2 muốn, nhưng vẫn phải chạy IH01.

## 5. Khoá và cấu hình

- Bot chỉ cần **`FW_IDENTITY_HMAC_KEY`**. **Không** cần `FW_HMAC_KEY`; bot không tính `recipient_key`, server tính.
- TV3 sinh khoá (ngẫu nhiên, ≥ 32 ký tự, độc lập với `FW_HMAC_KEY`) và gửi qua kênh riêng. Đặt trong `.env` local của bot, không commit, không in, không log.
- **Không xoay khoá** suốt vòng đời dữ liệu demo. Xoay khoá làm mọi `guild_hash`/`member_hash`/`reporter_hash` đã lưu (group trust, evidence reporters) mất hiệu lực.
- Backend TV3 **không** đọc khoá này; server chỉ kiểm định dạng tiền tố.
- Đọc khoá một lần lúc khởi động bằng `identity_key_from_env()`. Lỗi `InvalidIdentityKeyError` thì giữ fail-closed như stub hiện tại, không gửi request ghi.

## 6. An toàn và quyền

- Hash định danh **không phải credential** xác thực hay phân quyền.
  - Bot vẫn phải kiểm `administrator` trước `/setup`, và kiểm moderator lại **lúc submit** `/confirm` (TV2 đã làm).
  - `reporter_hash` không chứng minh ai là moderator.
- Phía API, quyền là theo client (API key):
  - `/setup` cần client nằm trong `FW_GROUP_TRUST_WRITERS`.
  - `mod_confirmed` cần grant trong `FW_EVIDENCE_GRANTS`, chỉ cấp cho client được phép (D-080).
  - Thiếu quyền → 403 với `code: bad_request` (mã `forbidden` vẫn là câu hỏi mở).
  - TV3 cấp key `tv2_bot` cùng grant khi dựng môi trường demo chung.
- `reporter_hash` chỉ dùng cho evidence: không hiển thị, không dùng làm member identity.
- Không bao giờ gửi Discord ID thô tới API TV3. Không ghi ID thô vào log hay báo cáo.
- Bắt `InvalidDiscordIdError` → báo "Dữ liệu không hợp lệ", không gửi request.

## 7. Sắp đổi phía TV3 (chưa code, sẽ báo lại)

- **K09 (D-082):** `payment_policy=declared_accounts_only` với `declared_fund_accounts` rỗng sẽ bị từ chối. `none` cộng danh sách rỗng vẫn được nhận. TV2 nên hiện rõ "cấu hình sẽ bị thay toàn bộ" và xác nhận trước khi ghi.
- **K05/K06 (D-088, A4, chưa code):** server tự quyết dữ liệu synthetic theo dải STK `999000…`. `user_report`/`mod_confirmed` trên STK synthetic **vẫn được nhận**, được đánh dấu synthetic, chỉ có tác dụng ở demo mode, live bỏ qua. Bot **không** cần cấu hình riêng cho demo và **không** gửi `simulation`. `curated_feed`/`public_warning` trên STK synthetic → 400 (bot không dùng hai nguồn này).
- **Hoãn (D-079):** API retract, `confirmation_id`. Bot không tự retry request ghi.

## 8. Nghiệm thu phía TV2 (TV2 chạy, TV3 chưa xác nhận)

| ID | Kiểm gì | Kết quả |
| --- | --- | --- |
| IH01-CI | Test IH01 pass trong CI TV2 với bản vendor | ☐ |
| AT-05 | `/setup` admin → 200; member → không có request HTTP; key không phải writer → 403 | ☐ |
| AT-06 | `/report` → 201 `unverified`, có `r_`; lặp cùng người → 200, `distinct_reporters` không tăng | ☐ |
| AT-07 | `/confirm` moderator → 201 `verified` (khi đã có grant); mất quyền giữa chừng → không có request | ☐ |

Mọi lần chạy nghiệm thu dùng **demo mode** và dữ liệu synthetic (D-077(5)).

> **Cập nhật 01/12 (D-086, D-088):** AT-05/06/07/08 là điều kiện bắt buộc trước khi hoàn tất MVP. Demo dùng **STK synthetic `999000…` chưa có trong seed** (TV3 cung cấp số); bot gửi `user_report`/`mod_confirmed` như bình thường. **Không** demo báo cáo/xác nhận trên STK thật; STK thật trong demo chỉ để tra cứu. TV3 chạy lại seed trước buổi demo. Giới hạn: DB đã từng nhận báo cáo trên STK `999000…` **trước** D-088 có dòng non-synthetic chặn báo cáo mới cùng STK và `scam_type` (400); TV3 dọn evidence của DB demo trước khi chạy AT-08. STK `9990000000900` chỉ dùng trong test của TV3, demo dùng số khác do TV3 cấp.
>
> | ID | Kiểm gì | Kết quả |
> | --- | --- | --- |
> | AT-08 | Vòng đời trên **cùng** STK synthetic ngoài seed, **cùng** `scam_type`: chưa có evidence → `/report` → Check (demo) ra **Vàng** → `/confirm` moderator → Check (demo) ra **Đỏ**; cùng STK ở live không bị ảnh hưởng | ☐ |

## 9. Câu hỏi cho TV2

1. Vendor một file hay import từ repo TV3 (open decision C1)?
2. Xác nhận đổi chữ ký `member_hash` sang có `guild_id`, và gửi `reporter_hash` cho cả `user_report`.
3. Khi nào chạy được IH01 trong CI để TV3 ghi tương thích chéo là đã xác minh?
