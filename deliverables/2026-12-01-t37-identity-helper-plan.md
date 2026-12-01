# T-37 — Kế hoạch implement Shared Discord Identity Helper + fixture IH01

> Ngày 2026-12-01. Opus soạn theo D-078 và D-083. **Trạng thái: ĐÃ HIỆN THỰC VÀ NGHIỆM THU (D-085); plan duyệt 01/12 kèm D-084 (helper tự đứng, không đọc `FW_HMAC_KEY`, fixture đổi tên IH01).** Khi được duyệt, file này là bản giao việc cho Sonnet; Sonnet không được đổi nội dung mục 2–6.
> Căn cứ: D-077, D-078, D-079(1), D-083; audit `2026-12-01-tv2-cross-repo-contract-audit.md`. K01 vẫn DRAFT-TV3; không có marker PENDING mới (K01 không PENDING, theo quy ước D-053).

## 1. Điều kiện bắt đầu

- TV3 duyệt file này.
- TV3 tự tạo nhánh (D-017, agent không tạo nhánh). Topology đã kiểm [ĐÃ XÁC MINH 01/12]: `main` = `69eaa9e` là tổ tiên trực tiếp của `c7c4469`, hơn kém đúng 1 commit (T-34), chuỗi `tv3/*` tuyến tính; working tree sạch.
  ```powershell
  git -C "C:\Users\Dell\Downloads\MomoTechDay\Implements\Source code-SafeTransfer\FraudWaveAI-Momo" status --short
  git -C "C:\Users\Dell\Downloads\MomoTechDay\Implements\Source code-SafeTransfer\FraudWaveAI-Momo" switch -c tv3/identity-helper c7c4469
  ```

## 2. Phạm vi

**Làm (chỉ trong REPO):**

| File | Loại | Nội dung |
| --- | --- | --- |
| `src/fraudweave/common/identity.py` | mới | Helper định danh, chỉ thư viện chuẩn, **tự đứng một mình**: không import gì từ `fraudweave` để TV2 vendor được đúng một file (D-084) |
| `contracts/fixtures/identity/ih01_identity_vectors.json` | mới | Fixture IH01 synthetic dùng chung TV1/TV2/TV3 |
| `tests/unit/test_identity.py` | mới | Test đơn vị (mục 5) |
| `tests/contract/test_identity_fixtures.py` | mới | Tính lại IH01 độc lập bằng `hmac` chuẩn, không import `identity.py` để tính |
| `.env.example` | sửa | Thêm placeholder `FW_IDENTITY_HMAC_KEY` kèm chú thích |
| `contracts/CONTRACT_STATUS.md` (bản sao) | sửa | Dòng K01: thêm định danh Discord (`common/identity.py`, IH01); đồng thời sửa "planned `normalize.py`, `hashing.py`" đã cũ (việc dọn có sẵn trong PLAN) |

**Không làm (cấm):**
- Không sửa `common/hashing.py`, `normalize.py`, `recipient_key`, chuẩn hoá STK.
- Không sửa `common/contracts.py` (pattern `g_`/`m_`), `evidence/ingestion.py` (`REPORTER_HASH_RE`), `config.py`/`Settings` (backend **không** đọc khoá này), router, service, policy, migration, seed, golden, eval, OpenAPI.
- Không code `channel_hash`, `sender_hash` (chỉ đặc tả ở mục 3.4 và handoff). Không anchor resolution, không `is_anchor`.
- Không đụng TV1/TV2 source. Không log. Không `git add/commit/push`.

## 3. Đặc tả kỹ thuật

### 3.1 Khoá
- Biến môi trường `FW_IDENTITY_HMAC_KEY`. Đọc bằng `identity_key_from_env(environ: Mapping[str, str] | None = None) -> bytes`.
- Quy tắc giống `FW_HMAC_KEY` (D-044, D-045): bỏ khoảng trắng hai đầu, tối thiểu 32 ký tự (hằng riêng `MIN_IDENTITY_KEY_LENGTH = 32` trong module, không import `hashing.py`; test kiểm bằng `MIN_HMAC_KEY_LENGTH`), trả UTF-8 bytes, **không** giải hex.
- Helper **chỉ** đọc `FW_IDENTITY_HMAC_KEY`, không đọc `FW_HMAC_KEY`; bot TV2 không cần giữ `FW_HMAC_KEY`. Việc bảo đảm hai khoá khác nhau làm ở bước cấp khoá (TV3, `.claude/rules/privacy-security.md`), không trong helper (D-084).
- Lỗi: `InvalidIdentityKeyError(ValueError)`, thông báo cố định, không chứa giá trị khoá.

### 3.2 Canonical Discord ID
- Nhận `int` (không nhận `bool`) hoặc `str`.
- Canonical = chuỗi thập phân ASCII khớp `^[1-9][0-9]{0,19}$` và giá trị ≤ 2^64 − 1 (snowflake là uint64).
- `str` không được trim, không có khoảng trắng, dấu `+`, số 0 đầu, chữ số Unicode khác ASCII (fullwidth, Ả Rập…). `int` phải > 0. `0`, số âm, `float`, `None`, chuỗi rỗng, > 20 chữ số, ≥ 2^64 đều lỗi.
- `123` và `"123"` cho cùng kết quả.
- Lỗi: `InvalidDiscordIdError(ValueError)`, thông báo cố định, **không** chứa giá trị đầu vào.

### 3.3 Công thức (luồng 2 và 3, có code)
```text
msg(domain, ids...) = "fw-id:v1:" + domain + ":" + ":".join(canonical ids)    (ASCII bytes)
digest              = hex(HMAC_SHA256(key, msg))[:32]                         (128 bit, chữ thường)

guild_hash(guild_id, key)             = "g_" + digest("guild",    guild_id)
member_hash(guild_id, user_id, key)   = "m_" + digest("member",   guild_id, user_id)
reporter_hash(user_id, key)           = "r_" + digest("reporter", user_id)
```
- `member_hash` dùng cho anchor **và** `set_by_hash`.
- Thứ tự tham số giống `recipient_key(bank_bin, account_no, key)`: định danh trước, khoá cuối, khoá kiểu `bytes`, rỗng → `InvalidIdentityKeyError`.
- Output dài 34 ký tự, khớp `GUILD_HASH_PATTERN`, `MEMBER_HASH_PATTERN` (`common/contracts.py:244-245`), `REPORTER_HASH_RE` (`evidence/ingestion.py:53`), cột `String(64)`.
- Hàm thuần: không I/O, không log, không cache toàn cục.
- Module docstring ghi công thức, scope, quy tắc khoá (không xoay), và rằng hash không phải credential.

### 3.4 Chỉ đặc tả (không code), ghi trong docstring và handoff
```text
channel_hash(guild_id, channel_id) = "c_" + digest("channel", guild_id, channel_id)
sender_hash: phải tương thích member identity (D-078(2)). Cách đề xuất cho TV1/TV2:
             dùng đúng giá trị member_hash(guild_id, user_id); tiền tố `s_` hay `m_` do TV1/TV2 chốt.
             Không dùng domain riêng rồi giả định bằng member_hash.
```

## 4. Fixture IH01 (`contracts/fixtures/identity/ih01_identity_vectors.json`)

- Đầu file: `id: "IH01"`, `synthetic: true`, `description` (dặn TV1/TV2 chạy trong CI), `hmac_key` giả công khai ≥ 32 ký tự (ví dụ `fixture-identity-key-public-not-a-secret-01`), `formula` (nguyên văn 3.3).
- ID synthetic dễ nhận biết, không phải ID thật: `"1"`, `"111111111111111111"`, `"222222222222222222"`, `"333333333333333333"`, `"18446744073709551615"` (biên uint64).
- `vectors`: mỗi hàm ≥ 3 vector (gồm ca biên `"1"` và giá trị lớn nhất), `expected` là chuỗi đầy đủ có tiền tố.
- `must_equal`: (a) cùng user, cùng guild, gọi lại → cùng `m_`; (b) cùng user báo cáo từ hai guild → cùng `r_` (hàm không nhận guild).
- `must_differ`: (a) cùng user, hai guild → khác `m_`; (b) `guild_hash(N)` và `reporter_hash(N)` cùng số N → phần digest khác (tách domain); (c) `member_hash(A, B)` ≠ `member_hash(B, A)`; (d) cùng đầu vào, khoá khác → khác.
- `invalid_ids`: `"0"`, `"-1"`, `"012"`, `" 12"`, `"12 "`, `"+12"`, `"１２"`, `""`, `"18446744073709551616"`, `"123456789012345678901"`.
- Giá trị `expected` sinh **một lần** bằng script tạm (không đưa vào REPO), sau đó đóng băng; test hợp đồng tính lại độc lập.

## 5. Test bắt buộc

`tests/unit/test_identity.py`:
1. Tất định: gọi hai lần cùng kết quả.
2. Ổn định qua restart: hai lần `identity_key_from_env` từ cùng `environ` cho cùng output.
3. Cô lập guild của `member_hash`.
4. `reporter_hash` dùng chung giữa các guild (không có tham số guild; vector IH01 khớp).
5. Tách domain (như `must_differ` b, c).
6. Canonical: `int` và `str` cho cùng kết quả; danh sách `invalid_ids` đều lỗi; `True`, `1.0`, `None`, `0`, `-5` lỗi.
7. Khoá: thiếu, ngắn, chỉ khoảng trắng → `InvalidIdentityKeyError`; môi trường không có `FW_HMAC_KEY` vẫn chạy bình thường; thông báo không chứa giá trị khoá; khoá rỗng truyền thẳng vào hàm → lỗi.
8. Privacy: `caplog` rỗng sau mọi lời gọi (thành công và lỗi); `str(exc)` và `repr(exc)` không chứa ID đầu vào.
9. Định dạng: `^[gmr]_[0-9a-f]{32}$`, dài 34.
10. Tương thích validator: `GroupTrustRequest.model_validate` nhận `member_hash`/`set_by_hash` sinh ra; `re.fullmatch(GUILD_HASH_PATTERN, guild_hash(...))`; `REPORTER_HASH_RE.fullmatch(reporter_hash(...))`; `EvidenceCreateRequest` nhận `reporter_hash`.
11. Tương thích endpoint (không DB): `PUT /v1/groups/{guild_hash}/trust` qua `TestClient` với service giả (theo mẫu `tests/contract/test_groups_endpoint.py`) nhận path `guild_hash` sinh ra (không 422 do pattern).
12. Không hồi quy recipient HMAC: `recipient_key` của vector N01 không đổi (đọc từ fixture N01); `identity.py` không làm thay đổi `hashing` (import xong vẫn cùng kết quả).
13. Tự đứng một mình (D-084): phân tích AST của `identity.py`, mọi import thuộc thư viện chuẩn và không có `fraudweave`; chép riêng file vào thư mục tạm (`tmp_path`), nạp bằng `importlib.util.spec_from_file_location`, chạy lại vector IH01 → khớp.

`tests/contract/test_identity_fixtures.py`:
- Đọc IH01, tính lại mọi `expected` bằng `hmac.new(key, msg.encode("ascii"), hashlib.sha256)` theo `formula` (không gọi `identity.py`), so khớp; sau đó gọi `identity.py` so khớp; kiểm `must_equal`, `must_differ`, `invalid_ids`.

## 6. Tiêu chí nghiệm thu và lệnh

Agent (Sonnet chạy, Opus verify độc lập bằng chạy lại):
```powershell
cd "C:\Users\Dell\Downloads\MomoTechDay\Implements\Source code-SafeTransfer\FraudWaveAI-Momo"
uv run pytest tests/unit/test_identity.py tests/contract/test_identity_fixtures.py -q -p no:cacheprovider --basetemp="$env:TEMP\fw-t37-targeted-$(Get-Date -Format yyyyMMddHHmmss)"
uv run pytest -q -p no:cacheprovider --basetemp="$env:TEMP\fw-t37-full-$(Get-Date -Format yyyyMMddHHmmss)"
uv run ruff check .
uv run ruff format --check .
uv run python scripts/export_openapi.py --check
```
- Test mới pass; full suite không DB không fail mới (lưu ý test thời gian T-12 đã biết là flaky khi máy bận); ruff sạch; OpenAPI không drift.
- TV3 (tuỳ chọn, T-37 không có phần DB): full regression Postgres theo quy trình cũ với `FW_TEST_DATABASE_URL`, thêm `--basetemp` riêng.
- Grep: không có ID Discord thật, không có khoá thật; `FW_IDENTITY_HMAC_KEY` chỉ xuất hiện ở `identity.py`, test, `.env.example` và ghi chú K01 trong bản sao `contracts/CONTRACT_STATUS.md` (mục 2 yêu cầu).
- Review: Opus đọc từng dòng + agent `code-reviewer` (Opus). 0 blocker trước khi báo TV3.
- Phần **chỉ TV3 kiểm**: tất cả ở trên. Phần **cần TV1/TV2 chạy IH01** để xác nhận tương thích chéo: adapter TV2 (luồng 2/3), và TV1 nếu tự sinh định danh. Chưa có thì ghi [CHƯA KIỂM CHỨNG] tương thích chéo.

## 7. Sau khi code xong (Opus làm, sau review)

- Handoff `deliverables/handoff/2026-12-0x-tv2-identity-helper-ih01.md`: thay `UnconfiguredIdentityProvider` cho luồng 2/3, đổi `member_hash(user_id)` → `(guild_id, user_id)`; khuyến nghị **vendor đúng một file `identity.py` + fixture IH01, ghi commit SHA nguồn**, không cài package `fraudweave` (kéo theo FastAPI, SQLAlchemy, Alembic, psycopg, OpenCV, Pillow); chạy IH01 trong CI; bot chỉ giữ `FW_IDENTITY_HMAC_KEY` (không cần `FW_HMAC_KEY`); không log ID thô; hash định danh **không phải credential** xác thực/phân quyền, bot vẫn phải kiểm quyền Discord.
- Handoff `…-tv1-identity-spec.md`: công thức, scope, `channel_hash`/`sender_hash` theo 3.4, khoá dùng chung nếu TV1 tự sinh, câu hỏi B2.
- Cập nhật PLAN (T-37 `doing` → chờ nghiệm thu), MAP, session-log. **Không** đánh `done` khi TV3 chưa nghiệm thu.

## 8. Điều phối model (D-083)

1. Opus giao file này cho subagent `model: sonnet` (Agent tool, `general-purpose`), kèm: đường dẫn REPO, nhánh phải là `tv3/identity-helper`, danh sách cấm ở mục 2, lệnh ở mục 6, yêu cầu báo lại diff + output test nguyên văn.
2. Opus review độc lập: đọc diff, tự chạy lại lệnh mục 6, gọi `code-reviewer`.
3. Lỗi → gửi tiếp cho cùng subagent Sonnet (SendMessage) để sửa; Opus verify lại.
4. Dừng ở cổng nghiệm thu TV3. Báo rõ phần nào Sonnet viết, phần nào Opus sửa (nếu có).
5. Nếu Agent tool không chạy được với `model: sonnet`: dừng, nhờ TV3 `/model sonnet` trong một phiên riêng với file này làm brief; không tuyên bố đã dùng Sonnet.
