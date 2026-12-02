# TV1 bootstrap guide — Guardian trên monorepo FraudWaveAI (máy mới)

> Từ TV3 gửi TV1 (Dũng), 02/12/2026. Nguồn: `origin/main` = `922bf3e`. Đi kèm final handoff `2026-12-01-tv1-final-integration.md` (X1, X2, X3, X9, X10, AT-02/08/10/11). Guide này chỉ nói cách dựng môi trường và chạy. Việc cần sửa code và lý do nằm trong final handoff.
> Không có secret, token, STK thật hay đường dẫn máy TV3 trong file này. `<...>` là giá trị bạn tự điền.

> **Còn PENDING, chưa ai chạy:** model inference thật trên Unified API, Discord Gateway thật, full E2E Discord → Guardian → SafeTransfer. Mọi PASS trong guide này là test cục bộ hoặc SANDBOX, không phải E2E.
> **Thay đổi 02/12 (D-109, thay D-101(1) và một phần D-101(2) đối với TV1):** TV1 sẽ nhận **đủ deployment package** để tự tái tạo SafeTransfer trên máy của TV1 (40 org / 67 tài khoản) và tự deploy lên server, không cần TV3 import hay setup hộ. Danh sách ở §7. Gói **chưa** đóng: TV3 đóng gói final ở T-35, sau khi T-41…T-44 xong. Cho tới lúc đó, dev độc lập vẫn theo cách dưới đây.
>
> **Quyết định TV3 (D-101, 02/12):**
>
> - Phát triển độc lập bằng seed synthetic + demo mode; không cần registry thật.
> - Secret theo least privilege: môi trường của bạn tự sinh secret riêng.
> - Local demo là mặc định; không bắt buộc deploy công khai.
> - Benchmark latency T-32 đã hoãn khỏi MVP (D-102).

**Nhãn trạng thái**
- **VERIFIED**: TV3 (agent) đã chạy trên bản clone sạch từ GitHub ở SANDBOX, 02/12.
- **REPORTED**: có người báo, agent chưa tự chạy.
- **PENDING**: chưa ai chạy, hoặc đang chờ người khác.

## 0. Tóm tắt trạng thái

| Hạng mục | Trạng thái | Ghi chú |
| --- | --- | --- |
| Clone `origin/main`, 290 file tracked | VERIFIED | SHA `922bf3e` |
| SafeTransfer: `uv sync`, Postgres Docker, migration, seed, API chạy | VERIFIED | health ok; G1 demo ra Xanh; `screening_id` lạ ra Xám kèm `screening_expired`; `/web` trả 200 |
| SafeTransfer full test trên Postgres sạch | VERIFIED (agent) / REPORTED (TV3) | Agent: 2170 pass / 4 skip, `-W error` (thiếu staging T-34). TV3 báo 2171 pass / 3 skip |
| Guardian `uv sync` + test **nguyên trạng** | VERIFIED, **nhưng sai phiên bản** | 57 pass / 6 skip, vì `uv.lock` ghim `fraudweave` ở commit cũ `69eaa9e`: `put()` chưa có `mode`, chưa có `common/identity.py` |
| Guardian với path dependency (X2) | VERIFIED trong SANDBOX | 3 fail do X1 (`put()` thiếu `mode`) |
| Guardian với X2 + bản vá X1 thử (chỉ SANDBOX) | VERIFIED | 57 pass / 6 skip |
| App gộp, shared cache trên Postgres thật | VERIFIED (bản vá thử) | demo ra Xanh với `claim_used.source=discord_message`; cùng ID ở live ra Xám kèm `screening_expired`. Đúng cả khi giữ hoặc bỏ override `get_service` |
| Checkpoint ViSoBERT `danny2507/visobert-claimframe-v2` @ `9beb46f` | VERIFIED: public, không gated, đủ file | Agent **chưa** tải 388 MB và chưa chạy model thật |
| `/v1/screen` với **model inference thật**, AT-02/08/10/11, Discord Gateway thật, full E2E | **PENDING** | TV1 (+ TV2, TV3 trong T-30) |

## 1. Cần cài

- Git, [uv](https://docs.astral.sh/uv/) (uv tự cài Python 3.11), Docker Desktop.
- Khoảng 2 GB đĩa cho torch CPU và checkpoint (388 MB).
- **Không train lại model.** Dùng checkpoint đã publish.

## 2. Clone

```powershell
cd <thư-mục-làm-việc>
git clone https://github.com/ThanhNhanNguyen2508/FraudWaveAI.git
cd FraudWaveAI
git log --oneline -1          # >= 922bf3e
```

Ba module độc lập, mỗi module có `pyproject.toml`, `.env.example` và `.venv` riêng: `safetransfer/` (TV3), `guardian/` (bạn), `discord/` (TV2). Gốc repo không có `pyproject.toml`.

## 3. SafeTransfer: Postgres, migration, seed

```powershell
cd safetransfer
uv sync
Copy-Item .env.example .env
# Sinh secret độc lập rồi dán vào .env. Không commit, không gửi qua chat.
python -c "import secrets; print(secrets.token_hex(32))"   # -> FW_HMAC_KEY
python -c "import secrets; print(secrets.token_hex(16))"   # -> mật khẩu Postgres, mỗi key API_KEYS
```

Sửa `safetransfer\.env` (chỉ trên máy bạn):

| Biến | Giá trị |
| --- | --- |
| `POSTGRES_PASSWORD` | mật khẩu vừa sinh |
| `DATABASE_URL` | `postgresql://fraudweave:<mật-khẩu>@localhost:5432/fraudweave` |
| `FW_TEST_DATABASE_URL` | `postgresql://fraudweave:<mật-khẩu>@localhost:5432/fraudweave_test` (tên DB phải kết thúc bằng `_test`) |
| `FW_HMAC_KEY` | chuỗi ≥ 32 ký tự **tự sinh** cho DB riêng của bạn (mặc định khi dev). Chỉ khi TV3 tổ chức integration chung trên DB của TV3, process chạy SafeTransfer mới nhận key của môi trường đó (D-101) |
| `API_KEYS` | ví dụ `guardian:<key1>,bot:<key2>,web:<key3>` |
| `FW_EVIDENCE_GRANTS` | `bot:mod_confirmed` (chỉ khi cần thử luồng báo cáo) |
| `FW_GROUP_TRUST_WRITERS` | `bot` (chỉ khi cần thử `/setup`) |
| `APP_MODE` | code không đọc biến này, để nguyên hoặc bỏ đi |

```powershell
# Cổng 5432 đã bận: thêm FW_DB_PORT=55432 vào .env rồi sửa cổng trong hai URL ở trên
docker compose --env-file .env up -d db
docker compose exec db psql -U fraudweave -d fraudweave -c "CREATE DATABASE fraudweave_test;"
uv run --env-file .env alembic upgrade head
uv run --env-file .env python scripts/seed_db.py      # in ra: seeded orgs=3, groups=1, evidence=3
uv run --env-file .env pytest -q                       # cần Postgres; khoảng 8 phút
uv run --env-file .env uvicorn fraudweave.api.main:app --no-access-log --no-proxy-headers
# Terminal khác:
Invoke-RestMethod http://127.0.0.1:8000/v1/health        # status ok, policy_version st-policy-0.2
```

App **không** tự đọc `.env`. Luôn dùng `uv run --env-file .env ...` (cách TV3 đang dùng), hoặc nạp biến vào shell như README của `safetransfer/`.

### Registry
- Có trên Git: seed **synthetic** gồm 3 org, 1 group và 3 evidence, STK thuộc dải `999000…`, gắn `is_synthetic`. Chế độ `live` bỏ qua các dòng này.
- Hệ quả cho Guardian: với `FW_GUARDIAN_REGISTRY=db`, `FW_GUARDIAN_MODE=live` và chỉ có seed, registry của bạn **rỗng**. Khi dev, đặt `FW_GUARDIAN_MODE=demo`, hoặc dùng `FW_GUARDIAN_REGISTRY=data/registry/guardian-demo-orgs.json`.
- **Không có trên Git (D-073); từ D-109 sẽ bàn giao qua kênh bảo mật trong deployment package (§7):** registry thật T-34 (40 org, 67 tài khoản sau T-39 ngày 02/12) nằm ngoài Git theo D-073. Khi dev độc lập, dùng seed synthetic + `FW_GUARDIAN_MODE=demo`. Các ca dùng tổ chức thật được nghiệm thu trên DB demo của TV3 hoặc môi trường chung khi tích hợp.

## 4. Guardian: dùng SafeTransfer hiện tại (X2 + X1)

**Vì sao bắt buộc** [VERIFIED]:
- `guardian/pyproject.toml` lấy `fraudweave` từ git URL của monorepo, và `uv.lock` ghim commit `69eaa9e` (trước T-26).
- Nên `uv sync` nguyên trạng cài bản SafeTransfer cũ: cache không có `mode`, không có hook T-31, không có `identity.py`. App gộp chạy trên code đó không phải code TV3 đang nghiệm thu.

X2: sửa `guardian/pyproject.toml`, phần `[tool.uv.sources]`:

```toml
fraudweave = { path = "../safetransfer", editable = true }
```

```powershell
cd ..\guardian
uv lock
uv sync --extra model
uv run python -c "import fraudweave, inspect; from fraudweave.safetransfer.claim_providers import InMemoryScreeningCache as C; print(fraudweave.__file__); print(inspect.signature(C.put))"
# Đúng: đường dẫn trỏ vào ...\safetransfer\src\fraudweave\__init__.py và chữ ký put có "*, mode"
uv run pytest -q
```

- Chỉ có X2 mà chưa sửa X1: 3 test fail ở `tests/test_api.py` vì `engine.py` gọi `put(id, context, now)` thiếu `mode` [VERIFIED].
- Sửa X1 theo final handoff: truyền `mode` của request vào `put(..., mode=...)` và giữ `mode` trong cache wrapper. Sau đó suite về 57 pass / 6 skip (đã thử bằng bản vá nháp trong SANDBOX, không phải code của bạn).
- Commit cả `pyproject.toml` lẫn `uv.lock` mới (D-097: stage đúng file, không stage `safetransfer/`).

## 5. Checkpoint ViSoBERT (không train lại)

```powershell
uv run python scripts/download_model.py     # -> models\visobert-v2 (gitignored), ghim revision 9beb46f
uv run pytest -q                            # 6 test model thật hết skip khi có checkpoint
```

- Đã có checkpoint ở chỗ khác thì đặt `FW_GUARDIAN_MODEL_DIR=<thư-mục>`, cần đủ `claim-frame.safetensors`, `labels.json`, `encoder/` và `tokenizer/`. Tắt tự tải bằng `FW_GUARDIAN_MODEL_DOWNLOAD=0`.
- Giữ `transformers<5`, vì checkpoint lưu bằng 4.57.

## 6. Unified API (SafeTransfer + `/v1/screen`, một process)

Tạo `guardian\.env` từ `guardian\.env.example`. Khi dev với seed synthetic, đặt `FW_GUARDIAN_MODE=demo`.

```powershell
cd guardian
# File .env sau ghi đè file trước: biến SafeTransfer lấy từ safetransfer\.env, biến Guardian từ guardian\.env
uv run --env-file ..\safetransfer\.env --env-file .env uvicorn fraudweave_guardian.app:app --no-access-log --no-proxy-headers
```

Kiểm shared cache qua HTTP (terminal khác, key `guardian` trong `API_KEYS`):

```powershell
$key = Read-Host "API key (guardian)" -AsSecureString | ForEach-Object { [Net.NetworkCredential]::new('', $_).Password }
$h = @{ "X-API-Key" = $key }
$req = (Get-Content contracts\fixtures\screen\s04_teacher_fund_account_mismatch.json -Raw -Encoding utf8 | ConvertFrom-Json).request | ConvertTo-Json -Depth 10
$screen = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/v1/screen -Headers $h -ContentType "application/json; charset=utf-8" -Body ([Text.Encoding]::UTF8.GetBytes($req))
$screen.screening_id                       # scr_ + 22 ký tự
$body = @{ recipient = @{ bank = "VCB"; account_no = "9990000000001" }; amount_band = "1m_10m"; screening_id = $screen.screening_id; mode = "demo" } | ConvertTo-Json -Depth 5
$tr = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/v1/transfer-risk -Headers $h -ContentType "application/json" -Body $body
$tr.claim_used.source                      # discord_message: SafeTransfer đọc đúng cache Guardian ghi
$tr.reason_codes                           # không có screening_expired
```

- Gửi lại cùng ID với `mode = "live"` phải ra `screening_expired` và không bao giờ Xanh (mode isolation, sau X1). Verdict cụ thể của s04 phụ thuộc claim mà model trích ra, nên kiểm tính chất, đừng so một màu cố định.
- Mở `/web` qua app gộp thì bật thêm `FW_WEB_MODE=demo` trong `safetransfer\.env`, rồi vào `http://localhost:8000/web#sid=<screening_id>`.

**X3** [VERIFIED trong SANDBOX]: hook `app.state.screening_cache` của T-31 đã có trên `main`, và `install_guardian(create_app())` giữ đúng cache. Sau khi xong X1 + X2, bỏ `_service_with_shared_cache` và `dependency_overrides` trong `guardian/src/fraudweave_guardian/app.py`. Kết quả không đổi (agent đã thử cả hai cách).

## 7. Phân loại phụ thuộc

### Đã có trên Git (`main` `922bf3e`)
- SafeTransfer: `docker-compose.yml`, `alembic.ini`, migration `0001`, `scripts/seed_db.py`, seed synthetic, `.env.example`, `uv.lock`.
- Golden fixtures `contracts/fixtures/{transfer,normalize,qr,identity}`, OpenAPI.
- Hook cache T-31 (`app.state.screening_cache`, `create_app(screening_cache=)`), trang `/web` đọc `#sid=` (T-29).
- Guardian: code, `uv.lock` (cũ, xem §4), fixtures `screen/`, registry JSON demo, script tải model.

### TV3 cần bàn giao thêm (ngoài Git, qua kênh riêng)
- **Dev độc lập (mặc định):** TV3 không gửi secret nào; bạn tự sinh hết (§3).
- **Chỉ khi integration chung** (least privilege, D-101):
  - API key riêng cho client `guardian`.
  - Nếu Unified API của bạn là process chạy SafeTransfer trên DB chung: thêm `DATABASE_URL` + `FW_HMAC_KEY` của môi trường đó.
  - Không gửi qua Git hay chat công khai.
- **Deployment package (D-109, đóng gói final ở T-35 sau T-41…T-44; chưa gửi):** để bạn tự tái tạo và tự deploy, không cần TV3 làm hộ.
  - Qua Git (`main`): source, `uv.lock`, schema/migration, seed synthetic, script import (`dataset_validate.py`, `dataset_import.py`), fixtures synthetic, Docker config, `.env.example`, `docs/deploy.md` (T-35).
  - Qua **kênh bảo mật riêng, không bao giờ Git/chat**:
    - Dataset staging T-34 v1.1 đầy đủ (thư mục `FraudWeave_T34_Dataset_v1.1_Handoff`, đọc qua `FW_DATASET_STAGING`).
    - Manifest gộp `T34_v1.1_approval_cumulative_2026-12-02.json` (D-107). Không dùng approval 01/12 hay file bổ sung riêng.
    - Dataset thật bổ sung đã duyệt sau T-43 kèm manifest của chúng.
    - QR TestKit `FraudWeave_QR_TestKit.zip` (T-44).
    - Secret **deployment**: `FW_HMAC_KEY` **sinh riêng cho deploy** (không phải key dev của TV3; mọi `recipient_key` được tính lại khi import, D-110), `DATABASE_URL`/`POSTGRES_PASSWORD` deploy, `API_KEYS` theo client, `FW_IDENTITY_HMAC_KEY` (dùng chung với bot TV2 trên cùng môi trường), credential Casso (Private App Key, **chỉ dùng trên server deploy**; dev để `disabled`/mock).
  - **Development ≠ deployment:** khi dev bạn vẫn tự sinh secret riêng (§3), Casso để `disabled`/mock (D-106: không gọi API thật khi dev/test). Secret deployment chỉ nằm trong `.env` trên server, không hardcode, không commit, không in ra log.
  - Tiêu chí: từ fresh clone + gói này, bạn chạy validate → import dry-run → `--apply` → chạy lại được `created=0`, ra **40 org / 67 tài khoản** (cộng phần T-43 khi có), test pass, web chạy, deploy được.
- Hosting (K12): local demo là mặc định cho MVP (D-101(5)); deploy self-hosted là T-35 và do bạn thực hiện bằng gói trên (D-109).

### TV1 tự cấu hình
- `safetransfer\.env` (§3), `guardian\.env` (§6), Docker Postgres, checkpoint (§5).
- Sửa code X2 (path dependency), X1 (`mode`), X3 (bỏ override), X9/X10 theo final handoff.

### Chờ thành viên khác
- TV2: bot gửi đúng `/v1/screen` (bỏ `display_name`, `sender_hash` dùng giá trị `m_`, X5) và nút mang `#sid=` (X6). Đến lúc đó AT-10 chưa chạy được qua Discord.
- TV3: chốt K12, xác nhận cuối K07/K08/K11 sau khi bạn trả lời.

## 8. Acceptance bạn cần chạy

| Mã | Nội dung | Cần |
| --- | --- | --- |
| Suite Guardian | `uv run pytest -q` sau X1 + X2: 57 pass, và test model thật pass khi có checkpoint | §4, §5 |
| AT-02 | `/v1/screen` trên app gộp, model thật, response theo K08 | §6 |
| AT-08 | screen → `screening_id` → `transfer-risk` dùng claim Discord; lệch mode hoặc hết hạn → `screening_expired`, không Xanh | §6, X1 |
| AT-10 | Nút Discord → `/web#sid=` (cùng TV2, T-30) | X6 của TV2 |
| AT-11 | Thiếu model / timeout không làm sập API, không ra Xanh (X9, X10) | §5 |
| Real Checkpoint Integration Tests | Theo final handoff §9, dùng checkpoint hiện có | §5 |

Ghi lại: số pass/fail/skip, SHA, thời gian, `request_id` đã che. Không ghi nội dung tin nhắn, ID Discord hay STK.

## 9. Bằng chứng TV3 (SANDBOX, 02/12)

Thư mục SANDBOX của TV3 là `2026-12-02-fresh-clone/` (không nằm trên Git). Clone từ GitHub ra `922bf3e`, Postgres riêng (project `fwfresh`, cổng 55432), secret sinh ngẫu nhiên chỉ dùng trong sandbox.
- SafeTransfer full suite trên DB sạch, `-W error`: **2170 pass / 4 skip / 0 fail** (10 phút). Có 3 skip cố ý; skip thứ tư là test dữ liệu thật T-34 cần `FW_DATASET_STAGING`, vốn không có trên máy mới. TV3 báo 2171 pass vì máy TV3 có staging.
- Guardian: nguyên trạng 57 pass / 6 skip trên bản cũ; X2 → 3 fail; X2 + X1 thử → 57 pass / 6 skip.
- App gộp trên Postgres: shared cache ra Xanh ở demo, `screening_expired` ở live, giữ hay bỏ override đều đúng.
- Không chạy: tải model, `/v1/screen` với model thật, Discord.
