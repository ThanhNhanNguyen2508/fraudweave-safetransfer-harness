# Handoff TV1 (Dũng): tích hợp Guardian vào runtime chung

> TV3 → TV1, 01/12/2026 (cập nhật 02/12). Contract: K01, K04, K07, K08, K11, K12.
> **Hai mốc nguồn (cập nhật 02/12):**
> - **Baseline audit** (nội dung audit, X1–X12, số test ở §1): monorepo `main` = `8f56db8` (`discord/` = `e8dcd86`, `guardian/` = `26afd66`, `safetransfer/` = `b022fb6`).
> - **Commit T-37b** (identity mới, D-096): monorepo `main` = **`be3ad331ac03152015ab038c873e68d974faa188`** (`be3ad33`), chỉ đổi 5 file trong `safetransfer/` (helper định danh, IH01, 2 file test, bản sao `CONTRACT_STATUS.md`); `discord/` và `guardian/` giữ nguyên như baseline audit. [ĐÃ XÁC MINH 02/12: `be3ad33` = `origin/main` trên remote]
> Thiết kế TV3 đã duyệt (D-095). **Đây chưa phải contract đã freeze**: K07, K08, K11 vẫn PENDING cho tới khi bạn xác nhận và các mục P0 dưới đây đạt.
> **02/12 (D-109):** TV1 sẽ nhận deployment package đầy đủ (dataset T-34, manifest gộp D-107, secret deployment qua kênh bảo mật) để tự tái tạo và tự deploy SafeTransfer; xem bootstrap guide TV1 §7. Đóng gói final ở T-35.
> Không có secret, Discord ID hay STK thật trong tài liệu này.

## 1. Tóm tắt

- Thiết kế của bạn trong `docs/tv3-integration.md` được giữ: **một API process, một worker**, entrypoint gộp `fraudweave_guardian.app:app` thuộc TV1, Guardian ghi `ClaimContext` vào cache của TV3, TV3 đọc. SafeTransfer không phụ thuộc Guardian/torch.
- Với `safetransfer` hiện tại, `/v1/screen` **trả 500**: cache có `mode` bắt buộc từ T-26 (N2) nhưng Guardian chưa truyền. Test Guardian: lock của bạn 57 pass / 6 skip; trên `../safetransfer` hiện tại 3 fail; với bản vá ~6 dòng 57 pass / 6 skip (TV3 chạy thử ngoài repo, không sửa `guardian/`).
- Hook công khai cho cache **đã có** (T-31 done 02/12, D-099; commit `16f99d2` trên `main`). Bạn bỏ override `get_service` (X3).

## 2. Việc của TV1 (P0 trước, theo thứ tự)

| # | Việc | File | Chi tiết | Nghiệm thu |
| --- | --- | --- | --- | --- |
| X2 | Dependency trong monorepo | `guardian/pyproject.toml`, `guardian/uv.lock` | `[tool.uv.sources] fraudweave = { path = "../safetransfer", editable = true }` rồi `uv lock`. Bản git `…/FraudWaveAI` nhánh `main` không build được nữa (không có `pyproject.toml` ở gốc); lock hiện ghim `69eaa9e` là bản cũ, thiếu T-26/T-27/T-37/T-22b/T-34 | `uv sync` dùng `safetransfer` local; `python -c "import fraudweave; print(fraudweave.__file__)"` trỏ vào `…/safetransfer/src` |
| X1 | Ghi cache kèm `mode` | `src/fraudweave_guardian/engine.py`, `cache.py`, `api.py`, `tests/conftest.py`, `tests/test_api.py` | Chữ ký TV3: `put(screening_id, context, now, *, mode)`, `get(screening_id, now, *, mode)`, `mode ∈ {"live","demo"}`. `GuardianEngine` nhận `mode` (lấy từ `_guardian_mode()`, tức `FW_GUARDIAN_MODE`), gọi `put(..., mode=self._mode)`; `ScreeningWriter` thêm `*, mode`; test double và `cache.get(..., mode=...)` theo | `uv run pytest -q` pass trên `../safetransfer` hiện tại; test mới: ghi ở `demo` thì đọc ở `live` → `None` |
| X9 | Thiếu model không được làm sập cả API | `src/fraudweave_guardian/app.py` | Hiện `FW_GUARDIAN_PRELOAD=1` gọi `predictor.load()` lúc import: lỗi → uvicorn không khởi động, SafeTransfer sập theo. Bắt `ModelUnavailableError` lúc khởi động, log một dòng không nhạy cảm, để `/v1/screen` trả 503 `engine_unavailable` | Test: model thiếu + preload → app vẫn lên, `/v1/health` 200, `/v1/transfer-risk` hoạt động, `/v1/screen` 503 |
| X10 | Giới hạn đồng thời và thời gian chờ suy luận | `src/fraudweave_guardian/api.py` (hoặc engine) | Hiện `/v1/screen` là `def` (chạy trong threadpool **dùng chung** với `transfer-risk`, `evidence`), suy luận dưới lock, không giới hạn, không timeout. Phân biệt ba thứ: **(1) queue timeout**: thời gian chờ được nhận vào suy luận; vượt trần đang chạy/đang chờ hoặc chờ quá hạn → 503 `engine_unavailable` ngay. Việc chờ **không được** giữ thread của threadpool chung (ví dụ kiểm cổng không chặn trước khi vào phần đồng bộ, hoặc chờ bất đồng bộ), để loạt tin nhắn không làm cạn thread của `transfer-risk`. **(2) inference timeout**: hạn cho một lần suy luận đang chạy; hết hạn thì request trả 503, nhưng **503 không có nghĩa tác vụ Torch đã dừng**: thread vẫn chạy tới khi xong và vẫn chiếm slot, nên slot chỉ được trả khi suy luận thật sự kết thúc. **(3) cancellation**: client ngắt (bot timeout 5 s) không huỷ được Torch đang chạy; kết quả muộn phải bị bỏ, **không** ghi cache, không sinh `screening_id`. Không retry phía server. Log chỉ `request_id`, loại lỗi, độ trễ | Test: vượt cổng → 503 nhanh và số thread bận không tăng; suy luận quá hạn → 503, slot vẫn bị giữ tới khi xong; kết quả muộn không vào cache. TV3 đo ảnh hưởng ở T-32 workload (3) |
| Model | **Real Checkpoint Integration Tests** với checkpoint ViSoBERT **hiện có** | `scripts/download_model.py` | Dùng checkpoint đã công bố `danny2507/visobert-claimframe-v2`, revision code đang ghim (`9beb46f`, theo README Guardian). **Không train lại, không đổi checkpoint** cho mục này. Tải trước; máy demo đặt `FW_GUARDIAN_MODEL_DOWNLOAD=0` (X11: tránh tải 388 MB trong request) | Kết quả `pytest` gồm 6 test model thật (không skip) trên `../safetransfer` tại `be3ad33` (hoặc mới hơn), kèm repo + revision checkpoint và `model_version`; **fake predictor không dùng để nghiệm thu AI thật** (D-095(c)). Đo p95 suy luận trên CPU máy demo để chốt ngân sách §9.1 |
| X3 | Bỏ override nội bộ | `src/fraudweave_guardian/app.py` | **T-31 đã xong (02/12)**; TV3 đã kiểm trong SANDBOX: `install_guardian(create_app())` giữ đúng cache TV3 tạo (`app.state.screening_cache` do `init_app_state` tạo, `get_service` dùng nó): bỏ `_service_with_shared_cache` và `dependency_overrides`; `install_guardian` dùng cache có sẵn | Test: `id(app.state.screening_cache)` = cache mà service đọc; AT-08 pass |
| AT-02 | N01 trong CI/test của bạn | — | Fixture `safetransfer/contracts/fixtures/normalize/n01_same_recipient_six_ways.json` | 6 cách nhập → 1 `recipient_key` |

## 3. Interface TV3 cung cấp (đã có hoặc sắp có)

| Thứ | Ở đâu | Ghi chú |
| --- | --- | --- |
| Cache | `fraudweave.safetransfer.claim_providers.InMemoryScreeningCache` | TTL 30 phút từ `put`, đọc không gia hạn, khác mode = không tồn tại, copy sâu vào/ra. T-31 (done 02/12): an toàn đồng thời, trần `MAX_SCREENING_ENTRIES` = 20.000 dùng chung mọi client và mode, đầy thì bỏ entry cũ nhất (ID đó đọc như lạ → `screening_expired`); `create_app(screening_cache=...)` để inject khi test |
| Hook cache | `app.state.screening_cache` (T-31 done 02/12) | Một instance cho cả app, do `init_app_state` tạo; `get_service` đọc nó lúc dựng service lần đầu |
| `ClaimContext` | `fraudweave.common.contracts` | 6 trường giữ nguyên (D-095 Q3) |
| Auth, lỗi, rate limit | `require_api_key`, `ApiError`/`ErrorCode.ENGINE_UNAVAILABLE`, `RateLimiter` | bucket screen riêng của bạn được giữ |
| Registry | `fraudweave.registry.repository` | Runtime tích hợp: `FW_GUARDIAN_REGISTRY=db` (D-095 Q10); JSON chỉ cho test/CLI |
| Định danh | `channel_hash` = `"c_"` + 32 hex (T-37b done 02/12, commit `be3ad33`); `sender_hash` = giá trị `member_hash` = `"m_"` + 32 hex (D-095 Q5) | Pattern hiện tại của bạn (`^c_…`, `^[sm]_…`) đã nhận được; Guardian không cần `FW_IDENTITY_HMAC_KEY` |

## 4. Env

API process gộp đọc biến của `safetransfer/.env` (TV3 cấp; không commit): `DATABASE_URL`, `FW_HMAC_KEY`, `API_KEYS`, `FW_EVIDENCE_GRANTS`, `FW_GROUP_TRUST_WRITERS`, `FW_WEB_MODE`. Biến Guardian: `FW_GUARDIAN_MODE` (máy demo: `demo`), `FW_GUARDIAN_REGISTRY=db`, `FW_GUARDIAN_PRELOAD=1`, `FW_GUARDIAN_MODEL_DIR`, `FW_GUARDIAN_MODEL_DOWNLOAD=0` (máy demo), `FW_SCREEN_RATE_PER_MIN`, `FW_GUARDIAN_TORCH_THREADS`. Chạy: `uv run uvicorn fraudweave_guardian.app:app --host 127.0.0.1 --port 8000 --workers 1 --no-access-log --no-proxy-headers` (bắt buộc 1 worker: cache trong bộ nhớ). Demo local: `FW_WEB_TRUSTED_ORIGINS` để trống, nên guard của `/web` chỉ nhận Host và Origin là `localhost`, `127.0.0.1` hoặc `[::1]`; URL thống nhất cho nhóm là `http://localhost:8000/web`. Giới hạn: link chỉ mở được bằng trình duyệt **trên chính máy demo**; máy hoặc điện thoại khác hiểu `localhost` là chính nó. Mở cho máy khác cần `FW_WEB_TRUSTED_ORIGINS`, TLS và AT-12 (K12), ngoài phạm vi demo local.

## 5. Câu hỏi bạn đã gửi (`docs/tv3-integration.md`) — trả lời

1. **C1, C4, C7–C9:** TV3 duyệt hướng (D-095 Q7): định nghĩa và copy của bạn dùng cho **tier Guardian**, để ở `guardian/`; không vào verdict SafeTransfer (`st-policy-0.2` giữ nguyên). Trước khi freeze K04, gửi TV3 bảng predicate thực tế (điều kiện bắn, `severity`, `reason_code`) cho C1/C4/C7/C8/C9.
2. **Dùng lại C6:** giữ.
3. **`sender_hash`:** dùng giá trị `member_hash(guild_id, user_id)`, tiền tố `m_` (D-095 Q5).
4. **`name_inquiry.json` ngoài package:** với path dependency editable không còn vấn đề; chưa chuyển file.
5. **Registry thật thiếu domain/hotline:** đúng (40 org thật có 0 domain, 0 hotline, 0 `never_asks`). Không bổ sung dữ liệu thật để làm demo (D-095(g)); C1 theo STK official vẫn bắn được; giới hạn C4 sẽ công bố.

## 6. Nghiệm thu chung (TV1 + TV3)

- AT-08: `/v1/screen` (demo, model thật) → `scr_…` → `POST /v1/transfer-risk` cùng mode với ID → `claim_used.source = discord_message`. ID hết hạn, lạ hoặc lệch mode → có reason `screening_expired`, context của ID **không** được dùng, và không bao giờ ra Xanh dựa trên context không hợp lệ. Phần kiểm tra độc lập còn lại (STK, `claim_context` nếu client gửi kèm) vẫn chạy theo `st-policy-0.2` như hiện tại; nghiệm thu không đổi policy.
- AT-10 (Gate G2, **khác** golden G2): tin nhắn synthetic nhân danh một org có trong registry, kèm STK synthetic → tier ≥ 2 có C1 → `/web#sid=…` → Đỏ C2.
- AT-11: log không có text tin nhắn, `display_name`, STK, Discord ID.

## 7. Việc bạn cần xác nhận

| K | Nội dung | Hạn |
| --- | --- | --- |
| K07 | `scr_`+22, ghi kèm `mode`, 6 trường `ClaimContext` | trước Gate G2 (05/12) |
| K08 | Schema `/v1/screen` hiện tại; bot sẽ không gửi `display_name` (field optional vẫn nhận) | trước 05/12 |
| K11 | Một process, một worker, entrypoint của bạn; key bot dùng chung, bucket screen riêng | trước 05/12 |
| K04 | Bảng predicate C1/C4/C7–C9 | trước freeze K04 |

## 8. Còn là stub

Phía TV3: marker K07 ở `common/contracts.py` (`ClaimContext`, `screening_id`) và `claim_providers.py` (cache). Phía bạn: marker K08 trong `contracts.py`. CI ở `guardian/.github` không chạy trong monorepo (R3), nên tạm chạy tay trước gate.

## 9. Hoàn thiện sau final review (02/12)

Các điểm dưới đây làm rõ handoff; không đổi contract, không freeze K nào.

### 9.1 Timeout budget `/v1/screen` (bổ sung X10)
- Bot TV2 gọi `/v1/screen` với timeout **5 s** [ĐÃ XÁC MINH `discord/.../services.py:37`]; hết hạn thì bot im lặng.
- Đề xuất [GIẢ ĐỊNH, bạn chốt sau khi đo checkpoint thật]: chờ hàng đợi ≤ 1 s, suy luận ≤ 3 s, tổng phía server ≤ 4 s, để 503 `engine_unavailable` về **trước** khi bot hết hạn. Đặt qua env, không hard-code ở nhiều chỗ.
- Ràng buộc giữ nguyên: chờ không chiếm thread của threadpool chung; slot chỉ trả khi Torch thật sự xong; kết quả muộn không vào cache. Benchmark p95 (T-32) đã hoãn khỏi MVP (D-102, 02/12); khi nghiệm thu T-30 chỉ kiểm `transfer-risk` vẫn phản hồi trong timeout lúc có suy luận đồng thời.

### 9.2 Nạp env của API process gộp
- `safetransfer` và `guardian` **không** có bộ nạp file env; chỉ đọc biến môi trường của process [ĐÃ XÁC MINH: không có `dotenv`]. Câu "Cần `.env` của TV3" trong `guardian/README.md` nghĩa là phải nạp biến vào shell trước khi chạy uvicorn (cách nạp: `safetransfer/README.md`, mục chạy trang `/web`).
- Chạy từ `guardian/` (môi trường `uv` của Guardian) sau khi nạp biến của `safetransfer/.env` + biến Guardian (§4). Không chép secret sang `guardian/`, không commit file env.

### 9.3 Cách ly mode
- `FW_GUARDIAN_MODE` quyết hai việc: Guardian thấy org synthetic (`include_synthetic`, `api.py:61`) và (sau X1) `mode` ghi kèm entry cache.
- Máy demo: `FW_GUARDIAN_MODE=demo`, `FW_WEB_MODE=demo`, bot `SAFE_TRANSFER_MODE=demo`. Lệch → ID coi như không tồn tại, `screening_expired`, không Xanh dựa trên context đó (đã có trong cache TV3 từ T-26).
- Test X1 phải có: ghi `demo`, đọc `live` → `None`; và ngược lại.

### 9.4 Phụ thuộc T-29
AT-08 (bạn + TV3) **không** cần T-29: kiểm qua `POST /v1/transfer-risk` với `screening_id`. AT-10 (Gate G2 qua nút → `/web#sid=…`) cần T-29 (TV3, done 02/12, D-100) + X6 (TV2). Thứ tự: X2 → X1 → T-31 (TV3) → X3 → AT-08 → T-29 + X6 → AT-10.

### 9.5 Golden fixtures
- 12 golden `safetransfer/contracts/fixtures/transfer/` là của `transfer-risk`, không phải của `/v1/screen`; bạn không cần chạy chúng. Fixture `/v1/screen` của bạn là `guardian/contracts/fixtures/screen/s01…s05` (bạn sở hữu).
- Golden G2 **khác** Gate G2 (AT-10). Không sửa expected theo tên kịch bản.

### 9.6 K08 phía TV2
TV2 sẽ xác nhận phía consumer của `/v1/screen` (request không `display_name`, field response bot đọc, xử lý 503/429/timeout). K08 chỉ đổi nhãn khi có xác nhận schema của bạn **và** xác nhận consumer của TV2.
