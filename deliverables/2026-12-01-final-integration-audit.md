# Final cross-module integration audit (TV1 · TV2 · TV3)

> Phiên 26, 01/12/2026. Monorepo `FraudWaveAI` `main` = `8f56db8`: `guardian/` = TV1 `26afd66`, `discord/` = TV2 `e8dcd86`, `safetransfer/` = TV3 `b022fb6` (+ README/AGENTS chưa commit, D-093). **Chỉ audit và đề xuất**: không sửa `guardian/`, `discord/`, không sửa code `safetransfer/`, không đổi trạng thái T/K, không freeze contract.
> Nhãn: **VERIFIED** (đọc source hoặc chạy) · **REPORTED** (thành viên/TV3 báo) · **ASSUMPTION** · **NOT VERIFIED**.
> Thử nghiệm chạy thật: SANDBOX `Test-for-agent\2026-12-01-guardian-compat\` (log + `guardian-mode-patch.diff`).

## 1. Kiến trúc thực tế của ba module

| Module | Là gì (VERIFIED) | Môi trường | Gọi tới |
| --- | --- | --- | --- |
| `safetransfer/` (TV3) | FastAPI `fraudweave.api.main:create_app`: `/v1/health`, `transfer-risk`, `qr/decode`, `evidence`, `groups/{guild_hash}/trust`, `registry/orgs`, `/web` + `/web/api/*`; Postgres (Alembic `0001`); `InMemoryScreeningCache` (TTL 30 phút, `mode` bắt buộc, T-26); `common/identity.py` (T-37) | venv riêng, Postgres Compose `fraudwaveai-momo` | — |
| `guardian/` (TV1) | **Thư viện + router**, không phải service độc lập: `install_guardian(app)` mount `POST /v1/screen` vào **app của TV3**; `fraudweave_guardian.app:app` = app TV3 + router + override `get_service` để dùng chung cache. Engine B1–B5: model ViSoBERT Claim Frame V2 (torch, HF `danny2507/visobert-claimframe-v2` ghim `9beb46f`), trích kênh qua `fraudweave.common`, registry qua repository TV3 (`db`) hoặc JSON, policy tier 0–3, ghi `ClaimContext` vào cache dưới `scr_` + 22 ký tự | venv riêng; phụ thuộc package `fraudweave` (git URL); extra `model` (torch CPU, transformers < 5) | import trực tiếp TV3 (`deps`, `errors`, `rate_limit`, `claim_providers`, `registry.repository`, `common.*`) |
| `discord/` (TV2) | Bot discord.py + `ApiClient` (httpx, timeout 5 s): `on_message` → `/v1/screen` → tier → im lặng/báo mod/trả lời/xoá; nút "Chuyển khoản" mở `SAFE_TRANSFER_WEB_URL`; `/report`, `/confirm` → `/v1/evidence`; `/setup` → `PUT /v1/groups/.../trust`; `/check-qr` → `/v1/qr/decode` | venv riêng, không cài `fraudweave` (D-084) | HTTP tới `API_BASE_URL` |

Kết luận: kiến trúc thực tế **đã là "một backend process + một bot process"**: Guardian được thiết kế để chạy trong process của SafeTransfer (khớp D-079(4), contract §3). Không có DB, cache hay service mới.

## 2. Implementation audit TV1 (`guardian/`)

| Hạng mục | Thực tế | Nhãn |
| --- | --- | --- |
| Input từ Discord | `ScreenRequest` (`extra=forbid`): `guild_hash` `g_…`, `channel_hash` `c_…`, `message{text ≤ 4000, edited, qr_payloads ≤ 5, has_attachments}`, `sender{sender_hash s_/m_, display_name (không dùng), is_anchor (bỏ qua, D-079(1)), account_age_days, joined_age_days}`. Khớp đúng request bot TV2 đang gửi | VERIFIED |
| Phân tích | B1 model (5 head: NER ORG/ROLE/PERSON/PROGRAM, voice, action, pressure, lure); B2 link/SĐT/STK cạnh tên bank/VietQR qua `fraudweave.common` (K01 dùng lại, không viết lại); B3 org theo D-020 + alias trong span; quỹ nhóm `declared_accounts_only`; B4 C1, C4, C6 (dùng `build_contradiction("C6")` của TV3), C7, C8, C9; B5 tier: công khai (2–3) cần mâu thuẫn registry hoặc model ≥ 0,8 + tín hiệu | VERIFIED (code) |
| Output | `ScreenResponse`: `screening_id`, `tier`, `risk_score`, `contradictions` (model `Contradiction` của TV3), `indicators` (đã che/defang), `claim_context`, `evidence_candidate` (chỉ `rk_…` + `scam_type`, chỉ đề xuất, D-080(3)), `scam_type`, `summary_vi`, `model_version`, `policy_version`, `latency_ms` | VERIFIED |
| `screening_id` / cache | Guardian **sinh** ID `scr_` + `token_urlsafe(16)` (128 bit), chỉ khi tier ≥ 1 hoặc (có claim và đòi tiền); **ghi** `ClaimContext` (6 trường hiện có, không thêm) vào `app.state.screening_cache` = `InMemoryScreeningCache` của TV3; TV3 đọc | VERIFIED |
| **Tương thích với cache sau T-26** | Guardian gọi `put(screening_id, context, now)` **không có `mode`** → `TypeError` → `/v1/screen` trả 500 với `safetransfer` hiện tại. Test Guardian với `safetransfer` hiện tại: **3 fail / 54 pass / 6 skip**; với lock của TV1 (`fraudweave` `69eaa9e`, trước T-26): 57 pass / 6 skip. Bản vá ~6 dòng (truyền `mode=FW_GUARDIAN_MODE`) → 57 pass / 6 skip | VERIFIED (chạy) |
| **R2 dependency** | `fraudweave = { git = ".../FraudWaveAI", branch = "main" }`: build từ `main` **lỗi** ("không phải Python project"); thêm `#subdirectory=safetransfer` thì build được. `uv.lock` ghim `#69eaa9e` vẫn cài được nhưng là bản **cũ** (thiếu T-26, T-27, T-37, T-22b, T-34), nên CI TV1 không phát hiện được lỗi `mode` | VERIFIED (chạy) |
| Model / AI | Không gọi LLM ngoài. Tải checkpoint 388 MB từ HF lần đầu (cần mạng; tắt bằng `FW_GUARDIAN_MODEL_DOWNLOAD=0`); preload ~10 s (`FW_GUARDIAN_PRELOAD=1`); suy luận dưới lock (tuần tự), **không có timeout suy luận**, không retry; model thiếu → 503 `engine_unavailable`, bot im lặng (fail closed). Đo p95 79–153 ms trên tập synthetic | VERIFIED (code) · số đo REPORTED |
| Registry | `FW_GUARDIAN_REGISTRY=db` (mặc định): đọc Postgres TV3 qua repository, chỉ đọc. JSON `data/registry/guardian-demo-orgs.json` có 5 org **khác ID** với seed TV3 (`gd_*` vs `vcb_demo`…), có domain | VERIFIED |
| Dữ liệu registry thật | DB demo: 40 org thật có **0 domain, 0 hotline, 0 `never_asks`** (D-073(9)); 3 org seed cũng 0 domain/hotline. Với `db`: C4 và C1-theo-link/SĐT không bắn được từ registry; **C1-theo-STK vẫn bắn** (62 tài khoản official), C1 quỹ nhóm (`g_demo_lop5a`) và C6 (`cong_an_demo`) bắn được | VERIFIED (SELECT count) |
| Mode | `FW_GUARDIAN_MODE` toàn process (mặc định `live`): quyết định thấy org synthetic hay không; chưa gắn mode vào entry cache (N2) | VERIFIED |
| Auth / rate limit | Cùng `X-API-Key`/`API_KEYS` của TV3; bucket riêng `FW_SCREEN_RATE_PER_MIN` (600/phút/client), không ăn quota `transfer-risk` (trả lời B10) | VERIFIED |
| Privacy | Text/QR/`display_name` `repr=False`, log chỉ `request_id`, tier, mã, latency; response `no-store`; cache không có text/ID thô | VERIFIED (code) |
| Coupling | `app.py` dùng hàm/biến **nội bộ** của TV3 (`deps._engine`, `state.lock`, tự dựng `TransferRiskService`) để override `get_service`; TV1 đề xuất TV3 sửa 2 dòng (`docs/tv3-integration.md`) | VERIFIED |
| Chạy độc lập | CLI `scripts/screen_text.py` + JSON registry; router luôn cần app TV3 | VERIFIED (code) |
| Test | 63 test (57 chạy không model, 6 cần model); test API dùng fake predictor + JSON registry; **chưa có test với model thật trong lần chạy này** (model chưa tải); CI ở `guardian/.github` không còn chạy trong monorepo (R3) | VERIFIED / NOT VERIFIED (model) |
| Khác | Copy tiếng Việt C1/C4/C7–C9 nằm ở `guardian/reasons.py` (định nghĩa do TV1 đề xuất, chờ TV3); `name_inquiry.json` nằm ngoài package TV3 (chỉ là vấn đề khi cài wheel); `SqlDirectory` quét mọi org khi alias không khớp chính xác (N+1 truy vấn, nhỏ với 43 org) | VERIFIED |

## 3. Compatibility matrix

| Kxx | Producer → consumer | TV3 | TV1 | TV2 | Tương thích | Blocker / việc tối thiểu | Chủ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| K01 recipient | TV3 → TV1 | `normalize`, `hashing`, VietQR | import đúng, không viết lại | — | ✅ (khi dùng bản mới) | X2: dependency trỏ đúng `safetransfer` | TV1 |
| K01 identity | TV3 helper → TV2 (sinh), TV1 (kiểm dạng) | `guild/member/reporter_hash`; `channel_hash`, `sender_hash` **chỉ đặc tả** | nhận `g_`, `c_`, `s_`/`m_` | `UnconfiguredIdentityProvider` (mọi luồng Discord ném `ContractPendingError`), `member_hash(user_id)` cũ, `for_message` cần `channel_hash` | ❌ | X5: TV2 cắm helper + đổi chữ ký; cần cách sinh `channel_hash`/`sender_hash` (Q5) | TV2 (+TV3 nếu Q5) |
| K03 transfer-risk | TV3 → TV2, web | xong | — | client có, `mode` mặc định `live` | ⚠️ | X7: TV2 cho cấu hình `mode` (C4) | TV2 |
| K04 policy | TV3 | `st-policy-0.2` | Guardian dùng C6 của TV3; C1/C4/C7–C9 là tier Guardian, không vào verdict SafeTransfer (D-039) | — | ✅ | Q7: duyệt định nghĩa C1/C4/C7–C9 cho Guardian | TV3 |
| K05/K06 evidence | TV2 → TV3 | xong (T-27, A4) | `evidence_candidate` chỉ `rk_…` (moderator phải nhập lại STK) | `/report`, `/confirm`, kiểm quyền mod | ⚠️ (schema khớp, audit 01/12) | X5 identity; AT-06/07 chưa chạy | TV2 |
| K07 ClaimContext + cache | TV1 ghi → TV3 đọc | cache có `mode` (T-26) | ghi **không `mode`** | — | ❌ | **X1** (TV1, ~6 dòng); X3 hook dùng chung cache (TV3, T-31) | TV1, TV3 |
| K08 `/v1/screen` | TV1 → TV2 | — | có, khớp request TV2 | gửi đúng khuôn; response model bỏ qua field lạ; `message_vi ≤ 500` (fixture Guardian ≤ 103 ký tự) | ✅ (schema) | chốt schema (Q4); TV2 bỏ gửi `display_name` (B5, tuỳ chọn) | TV1, TV2 |
| K09 group trust | TV2 → TV3 | xong (T-22b) | Guardian đọc quỹ nhóm qua repository | `/setup` có; chưa có bước xác nhận (C7) | ⚠️ | X5; C7; AT-05 | TV2 |
| K10 nút Chuyển khoản | TV2 → `/web` (TV3) | web chưa đọc ID (T-29) | trả `scr_…` | `build_url(screening_id)` cố ý ném lỗi | ❌ | Q6 chốt fragment `#sid=`; TV2 + T-29 | TV2, TV3 |
| K11 stack/process | chung | một app | đã thiết kế mount vào app TV3 | gọi một `API_BASE_URL` | ✅ (thực tế) | Q1 chốt chính thức; X3 | TV3 + TV1 |
| K12 hosting | chung | local | local | local | — | Q8: G2/TechDay chạy máy demo local (D2) | cả nhóm |

## 4. Mismatch, blocker và quyết định cần chốt

### Blocker (đã kiểm chứng)

| # | Vấn đề | Mức | Xử lý tối thiểu | Chủ | Nghiệm thu |
| --- | --- | --- | --- | --- | --- |
| X1 | Guardian `put()` thiếu `mode` → `/v1/screen` 500 với TV3 hiện tại | P0 | Engine nhận `mode` (từ `FW_GUARDIAN_MODE`), truyền `put(..., mode=)`; sửa test double. Diff tham khảo ở SANDBOX | TV1 | test Guardian pass trên `../safetransfer` |
| X2 | Dependency `fraudweave` trỏ git `main` không `subdirectory`; lock ghim bản cũ | P0 | Trong monorepo dùng path dependency `fraudweave = { path = "../safetransfer", editable = true }` (hoặc `subdirectory = "safetransfer"`), `uv lock` lại | TV1 | `uv sync` + test Guardian pass trên bản `safetransfer` hiện tại |
| X3 | App gộp override `get_service` bằng nội bộ TV3 | P1 | TV3 (T-31): `init_app_state` tạo `app.state.screening_cache`, `get_service` dùng nó (đúng 2 dòng TV1 đề xuất); TV1 bỏ override | TV3 → TV1 | test REPO: ghi qua `app.state.screening_cache.put(..., mode)` → `transfer-risk` thấy `claim_used.source=discord_message` |
| X5 | TV2 chưa có identity thật; helper chưa có `channel_hash`/`sender_hash` | P0 | TV2 vendor `identity.py` + IH01, `member_hash(guild_id, user_id)`; Q5 cho `channel/sender` | TV2 (+TV3) | AT-01; bot gửi được `/v1/screen` |
| X6 | K10: ID không truyền được tới `/web` | P0 cho luồng 1 | Q6 → TV2 `build_url(sid)` + TV3 T-29 | TV2, TV3 | AT-09 |
| X7 | Mode không đồng bộ (bot `live`, Guardian env, web env) | P1 | Máy demo: `FW_GUARDIAN_MODE=demo`, `FW_WEB_MODE=demo`, bot gửi `mode=demo`. Lệch mode → `screening_expired` (an toàn, không Xanh) | TV2, cấu hình | AT-08 có ca lệch mode |
| X4 | Registry thật không có domain/hotline | P2 (không chặn G2) | G2 dùng C1-theo-STK (org thật + STK synthetic). C4 demo: tuỳ chọn thêm domain vào seed synthetic, hoặc bỏ C4 khỏi kịch bản | TV3 quyết | — |

### Quyết định TV3 cần duyệt (agent đề xuất; chưa ghi decisions)

| Q | Câu hỏi | Khuyến nghị | Lý do / trade-off |
| --- | --- | --- | --- |
| Q1 (K11, B1) | Một process? Ai giữ entrypoint? | **Một process, một worker.** Entrypoint gộp `fraudweave_guardian.app:app` (TV1); TV3 chỉ cung cấp hook công khai (X3); `safetransfer` **không** import/không phụ thuộc `guardian` (tránh kéo torch vào venv/test TV3); SafeTransfer vẫn chạy độc lập bằng app của mình | Khớp code thực tế, D-079(4), không thêm hạ tầng. Đánh đổi: suy luận torch chia CPU với `transfer-risk` (đo ở T-32), restart mất cache (→ `screening_expired`, người dùng vẫn kiểm tay) |
| Q2 (K07, B3) | Ai sinh ID, ghi cache, mode? | Guardian sinh `scr_`+22, ghi qua `put(..., mode)`; TTL/đọc do TV3; **không** thêm validate pattern ID ở `transfer-risk` trong MVP (ID lạ → `screening_expired`) | Không đổi contract TV3; thêm pattern = đổi hành vi K03 |
| Q3 (K07, B4) | Trường `ClaimContext` | Giữ 6 trường hiện có | Guardian dùng đúng 6 trường; không phải đổi model `extra=forbid` |
| Q4 (K08, B2/B5) | Schema `/v1/screen` | Chấp nhận bản Guardian (khớp TV2); TV2 ngừng gửi `display_name` | Giảm dữ liệu; Guardian không dùng |
| Q5 (K01) | `sender_hash`, `channel_hash` | `sender_hash` = chính `member_hash` (`m_…`, Guardian đã nhận); thêm `channel_hash(guild_id, channel_id)` vào helper TV3 (additive, K01 DRAFT-TV3, mở rộng IH01, đủ 4 bước contract-pending) | Một implementation duy nhất (D-078); tránh TV2 tự viết HMAC. Phương án khác: TV2 tự làm theo đặc tả (rủi ro lệch) |
| Q6 (K10) | Truyền ID tới `/web` | Fragment `#sid=` (D-081 đề xuất mặc định) | Không vào access log/`Referer`; TV2 + T-29 làm được ngay sau khi chốt |
| Q7 (K04) | C1/C4/C7–C9 của Guardian và copy tiếng Việt | Chấp nhận định nghĩa TV1 cho **tier Guardian**; copy để ở `guardian/reasons.py` trong MVP; không vào verdict SafeTransfer | Không đổi `st-policy-0.2`; chuyển copy về `common/reasons.py` là việc sau MVP |
| Q8 (K12, D2) | Môi trường G2/TechDay | Máy demo local, demo mode, Discord test guild, Postgres `fraudwaveai-momo` | T-35 (deploy) không chặn TechDay |
| Q9 | Test tích hợp chéo nằm ở đâu (AT-08, T-30a) | Phía router: `guardian/tests` chạy trên `../safetransfer` (TV1); phía TV3: test hook trong `safetransfer/tests`; chưa có CI gốc (R3) nên mỗi bên chạy tay trước gate | `safetransfer` không phụ thuộc `guardian` |
| Q10 | Registry cho Guardian khi tích hợp | `FW_GUARDIAN_REGISTRY=db` (một nguồn); JSON chỉ cho test/CLI của TV1 | ID org JSON (`gd_*`) khác seed TV3 |

## 5. Trạng thái ba luồng nghiệp vụ

| Luồng | TV3 | TV1 | TV2 | Trạng thái thật |
| --- | --- | --- | --- | --- |
| 1 Discord → Guardian → SafeTransfer | `transfer-risk` đọc cache (T-26, Postgres PASS D-091); web chưa đọc ID (T-29) | router + engine có; **hỏng với TV3 hiện tại (X1)**; test chỉ với fake predictor + JSON registry | gửi đúng request, xử lý tier; identity chưa cấu hình; nút không truyền ID | **Chưa E2E.** Chỉ unit/mock (VERIFIED). Cần X1, X2, X3, X5, X6 rồi AT-08/09/10 trên Discord |
| 2 Report/confirm → Evidence → Transfer risk | xong, Postgres vòng đời Báo cáo → Vàng → Xác nhận → Đỏ (D-090, REPORTED) | không tham gia (D-086(1)) | `/report`, `/confirm`, kiểm quyền; 44 test pass với mock (VERIFIED) | **Mock/integration phía TV3**; chưa chạy bot với API thật (X5). AT-06/07 chưa chạy |
| 3 Group Trust → Registry → Transfer risk | xong (T-22, T-22b, D-089, REPORTED) | Guardian đọc quỹ nhóm | `/setup` có; thiếu bước xác nhận (C7) | **Mock/integration phía TV3**; AT-05 chưa chạy |

Không luồng nào đạt real E2E. Cần Discord thật để nghiệm thu: AT-04, AT-05, AT-07, AT-09, AT-10.

| AT | Hiện trạng |
| --- | --- |
| AT-01 IH01 TV3 ↔ TV2 | TV3 PASS (D-085); TV2 chưa có adapter |
| AT-02 N01 trong CI TV1 | Chưa (CI TV1 không chạy trong monorepo) |
| AT-03 TV2 gửi 12 golden | Chưa chạy |
| AT-04 `/check-qr` | Chưa chạy |
| AT-05 `/setup` | Chưa (X5, C7) |
| AT-06 `/report` | Phía API PASS qua test TV3; bot chưa (X5) |
| AT-07 `/confirm` | Phía API PASS qua test TV3; bot chưa (X5) |
| AT-08 router ghi cache → transfer-risk | **FAIL** với TV3 hiện tại (X1); PASS với bản vá trong SANDBOX (test Guardian, fake predictor) |
| AT-09 `/web#sid=` | Chưa (K10, T-29) |
| AT-10 G2 toàn hệ thống | Chưa |
| AT-11 privacy log | Code-level ổn ở cả 3 (VERIFIED đọc code); chưa audit log thật |
| AT-12 body limit `/v1/*` | Chưa (blocker trước deploy công khai, D-079(5)) |

## 6. Runtime integration đề xuất (MVP)

```
Postgres 16 (Compose fraudwaveai-momo; TV3 sở hữu schema + Alembic)
      ▲ read/write (TV3 services)       ▲ read-only (Guardian qua repository TV3)
      │                                 │
┌─────┴─────────────────────────────────┴──────────────┐
│ API process (1 worker):  uvicorn fraudweave_guardian.app:app        │
│  = app TV3 (/v1/*, /web) + router /v1/screen (TV1)                   │
│  InMemoryScreeningCache: Guardian put(mode) → TransferRisk get(mode)  │
└──────────────▲───────────────────────────────▲───────┘
   HTTP X-API-Key (bot)               trình duyệt /web (BFF cùng origin)
┌──────────────┴──────────┐
│ Bot process (TV2 venv)   │  FW_IDENTITY_HMAC_KEY chỉ ở đây
└─────────────────────────┘
```

- **Package:** venv chạy API = venv của `guardian/` với `fraudweave` path dependency `../safetransfer` (editable) + extra `model`. `safetransfer/` vẫn có venv riêng cho test/dev và chạy độc lập (`fraudweave.api.main:create_app`). `discord/` venv riêng, không cài `fraudweave`.
- **Secrets:** API process: biến của `safetransfer/.env` (`FW_HMAC_KEY` hiện hành, `DATABASE_URL`, `API_KEYS` gồm client `bot` và `web`, `FW_EVIDENCE_GRANTS=bot:mod_confirmed`, `FW_GROUP_TRUST_WRITERS=bot`, `FW_WEB_MODE=demo`) + `FW_GUARDIAN_*`. Bot: `DISCORD_BOT_TOKEN`, `API_KEY` (key client `bot`), `FW_IDENTITY_HMAC_KEY`, `SAFE_TRANSFER_WEB_URL`. Backend không giữ `FW_IDENTITY_HMAC_KEY` (D-078).
- **Mode:** máy demo đặt cả ba về `demo` (X7).
- **Khởi động:** Postgres healthy → `uv run alembic upgrade head` (trong `safetransfer`) → API (preload model, tải trước bằng `scripts/download_model.py`) → `GET /v1/health` → bot.
- **Lỗi:** model thiếu → 503, bot im lặng; DB lỗi → 503, không Xanh; restart API → cache mất → `screening_expired`, người dùng kiểm tay; bot timeout 5 s.
- **Giới hạn:** bắt buộc `--workers 1` (cache trong bộ nhớ); không public deploy khi chưa có body limit `/v1/*` (AT-12).

Lệnh mẫu (sau khi X1–X3 xong; TV3 tự chạy, biến môi trường nạp từ `.env` của từng process, không in giá trị):

```powershell
cd ...\FraudWaveAI\safetransfer; docker compose -p fraudwaveai-momo up -d db; uv run alembic upgrade head
cd ..\guardian; uv sync --extra model; uv run python scripts/download_model.py
$env:FW_GUARDIAN_MODE="demo"; $env:FW_WEB_MODE="demo"   # + nạp biến của safetransfer\.env vào shell
uv run uvicorn fraudweave_guardian.app:app --workers 1 --no-access-log --no-proxy-headers
cd ..\discord; uv run fraudweave-tv2                     # bot, với .env của TV2
```

## 7. Phân công còn lại

| Ai | Việc |
| --- | --- |
| **TV1** | X1 (mode khi ghi cache); X2 (path dependency, `uv lock`); bỏ override `get_service` sau X3; chạy N01 (AT-02); chạy test với model thật và ghi kết quả; trả lời Q7 nếu khác |
| **TV2** | X5 (vendor `identity.py` + IH01, `member_hash(guild_id, user_id)`, `sender_hash`/`channel_hash` theo Q5); cấu hình `mode` (X7); `build_url(screening_id)` theo Q6; bước xác nhận `/setup` (C7); ngừng gửi `display_name`; chạy AT-03..07, AT-09/10 trên Discord |
| **TV3** | T-31 phần TV3 (X3 hook + test); Q5 `channel_hash` (nếu duyệt); T-29 sau Q6; T-32; T-33; T-28 (gói handoff gồm bảng X/Q này); T-36(a) chạy thử; T-30 điều phối + biên bản |

## 8. Thứ tự các T còn lại

| Đợt | Task | Điều kiện | Ai | Song song? |
| --- | --- | --- | --- | --- |
| 0 | **T-06d**: TV3 duyệt Q1–Q10, gửi TV1/TV2 | — | TV3 | — |
| 1 | **T-32** (đo standalone), **T-33**, **T-36(a)** chạy thử | đủ điều kiện ngay | TV3 | song song với nhau và với đợt 1 của TV1/TV2 |
| 1 | X1, X2 | — | TV1 | song song |
| 1 | X5, X7, C7 | Q5 | TV2 | song song |
| 2 | **T-31** (X3 + AT-08 phía TV3) | Q1, Q2; X1 để chạy chéo | TV3 (+TV1) | sau đợt 0 |
| 2 | **T-29** (đọc `#sid=`) | Q6 | TV3 | song song với T-31 |
| 2 | **T-28** (a) gói TV2, (b) TV1 | Q-list đã duyệt | TV3 | song song |
| 3 | AT-05/06/07 trên Discord (G2 K06/K09) | X5 | TV2 chạy, TV3 ghi | — |
| 3 | **T-30** (a) test tích hợp, (b) E2E Discord | T-31, T-29, X1–X7 | TV3 + TV2 + TV1 | — |
| 4 | **T-32** đo lại với Guardian nạp model; **T-36(b)** | T-30 | TV3 | — |
| — | **T-35** | K12; theo Q8 không chặn TechDay | cả nhóm | hoãn |

Manual acceptance: T-36(a), AT-04/05/07/09/10, T-30(b), T-32 trên máy demo.

## 9. Tiêu chí nghiệm thu E2E (MVP)

1. Test riêng từng module pass: `safetransfer` full Postgres (≥ baseline 2074, 0 fail); `guardian` (gồm test model thật) trên `../safetransfer` hiện tại; `discord` 44+.
2. AT-01, AT-02 PASS.
3. AT-08: `/v1/screen` (demo) → `scr_…` → `transfer-risk` cùng mode → `claim_used.source=discord_message`; lệch mode hoặc hết hạn → `screening_expired`, không Xanh.
4. AT-05, AT-06, AT-07 trên Discord test guild (chủ: TV2), log không có ID/STK thô (AT-11).
5. AT-09, AT-10 (G2): tin nhắn synthetic mạo danh org thật trong registry + STK synthetic → Guardian tier ≥ 2 có C1 → nút Chuyển khoản → `/web#sid=…` → Đỏ C2.
6. T-32: `transfer-risk` p95 ≤ 150 ms khi Guardian đã nạp model trong cùng process.
7. Lỗi: dừng Postgres → 503/"Không kiểm tra được"; model thiếu → bot im lặng; restart API → `screening_expired`.

## 10. Cập nhật Harness trong phiên này

Chỉ ghi nhận sự thật đã kiểm chứng, **không** đổi trạng thái T/K: `CONTRACT_STATUS.md` (cột stub K07/K08 + 1 dòng lịch sử), `PLAN.md` (ghi chú blocker cụ thể ở T-28, T-30, T-31; trạng thái giữ nguyên), `MAP.md` (file này + SANDBOX), `session-log.md`. Q1–Q10 chưa ghi vào `decisions.md` cho tới khi TV3 duyệt.

## 11. Bổ sung sau review của TV3 (D-095)

TV3 duyệt thiết kế Q1–Q10 kèm điều kiện (D-095). Đây là **design approval**, chưa phải xác nhận contract của TV1/TV2, chưa freeze. Rà lại code theo các điều kiện, thêm 5 blocker (danh sách X đầy đủ là X1–X12):

| # | Vấn đề | Bằng chứng | Mức | Chủ | Xử lý / task |
| --- | --- | --- | --- | --- | --- |
| X1 | Guardian `put()` thiếu `mode` | VERIFIED (chạy) | P0 | TV1 | handoff TV1 §2 |
| X2 | Dependency `fraudweave` git `main` không `subdirectory`; lock cũ | VERIFIED (chạy) | P0 | TV1 | path dependency |
| X3 | Override nội bộ `get_service` | VERIFIED | P1 | TV3 → TV1 | T-31, rồi TV1 bỏ override |
| X4 | Org thật không có domain/hotline/`never_asks` | VERIFIED (SELECT count) | P2, không chặn MVP | TV3 (công bố) | giới hạn coverage, không sửa dữ liệu thật (D-095(g)) |
| X5 | TV2 chưa cắm identity; helper thiếu `channel_hash` | VERIFIED | P0 | TV2 + TV3 | T-37b (TV3), TV2 vendor |
| X6 | Nút không truyền ID tới `/web` | VERIFIED | P0 luồng 1 | TV2 + TV3 | TV2 `build_url`, T-29 |
| X7 | Mode không đồng bộ giữa bot, Guardian, web | VERIFIED | P1 | TV2 + cấu hình | handoff TV2 §3 |
| X8 | `InMemoryScreeningCache.put` dựng lại dict rồi gán: hai lần ghi song song có thể làm mất entry (bot nhận ID nhưng cache không có → `screening_expired`, an toàn nhưng hỏng luồng); chỉ dọn entry hết hạn khi ghi, **không có trần số entry** (600 screen/phút/client × 30 phút) | VERIFIED đọc code; chưa chạy thử race | P1 | TV3 | T-31 (D-095(a)) |
| X9 | `fraudweave_guardian.app` với `FW_GUARDIAN_PRELOAD=1` (mặc định trong `.env.example`) gọi `predictor.load()` lúc import: thiếu model → **cả API không khởi động**, kéo SafeTransfer sập theo | VERIFIED đọc code | P0 vận hành | TV1 | bắt lỗi lúc khởi động, log không nhạy cảm, `/v1/screen` → 503, phần còn lại vẫn chạy |
| X10 | `/v1/screen` là endpoint đồng bộ (`def`, chạy trong threadpool chung với `transfer-risk`, `evidence`); suy luận dưới lock, **không timeout, không giới hạn số request chờ** → loạt tin nhắn có thể giữ thread và làm chậm `transfer-risk` | VERIFIED (cơ chế); mức ảnh hưởng ASSUMPTION tới T-32 workload (3) | P1 | TV1 (+TV3 đo) | cổng đồng thời không chặn (ví dụ tối đa N đang chạy + chờ ≤ 1–2 s, quá thì 503 `engine_unavailable`); bot im lặng |
| X11 | Thiếu checkpoint mà `FW_GUARDIAN_MODEL_DOWNLOAD=1`: predictor tải 388 MB **trong lúc xử lý request** đầu tiên (khi không preload) | VERIFIED đọc code | P2 | TV1 + cấu hình máy demo | tải trước bằng `scripts/download_model.py`, máy demo đặt `FW_GUARDIAN_MODEL_DOWNLOAD=0` |
| X12 | `transfer-risk` nhận `mode` từ body client (mặc định `live`); client có key gửi `demo` sẽ thấy dữ liệu synthetic. Evidence: nguồn gốc synthetic do server quyết (D-088), quyền theo grant client, **không** phụ thuộc `mode`. Web, Guardian: mode do server (`FW_WEB_MODE`, `FW_GUARDIAN_MODE`) | VERIFIED đọc code | P1 (D-095(b)) | TV3 | T-31 bước plan: **audit trước** quyền dùng `mode` theo client và theo triển khai (client nào cần `demo`, máy nào là demo/live), rồi mới đề xuất ràng buộc phía server; đổi hành vi K03 thì trình TV3 trước. `mode` không bao giờ thay cho evidence authorization (grant theo API key, D-088) |

Model unavailable / timeout (D-095(d)): không có đường nào ra cảnh báo giả hay trấn an giả: model thiếu hoặc quá tải → 503, bot **im lặng** (không nói "tin an toàn"), SafeTransfer vẫn trả verdict bình thường cho kiểm tra thủ công; log chỉ `request_id`, mã lỗi, độ trễ.
