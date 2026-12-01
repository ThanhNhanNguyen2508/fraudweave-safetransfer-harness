# Đề xuất freeze contract K01–K12 (chuẩn bị T-06d)

> Ngày 2026-12-01. **Đề xuất của agent, chưa ai duyệt.** Không K nào được chuyển FROZEN trong phiên này; chỉ TV3 đổi trạng thái sau khi đủ bên xác nhận (`.claude/rules/contract-pending.md`).
> Căn cứ: `2026-12-01-tv2-cross-repo-contract-audit.md` (TV2 `e8dcd86`, TV3 `c7c4469`), `2026-12-01-t06d-open-decisions.md`.
> Không đổi `st-policy-0.2`, OpenAPI, golden fixtures, bảng ngân hàng, nhãn T-24.

## 0. Cập nhật sau quyết định TV3 (D-077…D-083, 01/12) — thắng nội dung bên dưới khi mâu thuẫn

| Mục cũ | Trạng thái mới |
| --- | --- |
| §2.1 tên khoá `FW_ID_HMAC_KEY` | **Thay** bằng `FW_IDENTITY_HMAC_KEY` (D-078(3)) |
| §2.1 bỏ `s_`, `sender` mang `member_hash`, `is_anchor` do server tính | **Không áp dụng.** `sender_hash` chỉ cần tương thích member identity, cách làm chờ TV1/TV2 (D-078(2)); anchor resolution **hoãn** (D-079(1)) |
| §2.1 `channel_hash` code trong helper | T-37 chỉ code `guild_hash`, `member_hash`, `reporter_hash`; `channel_hash`/`sender_hash` chỉ đặc tả (D-078(4)) |
| §2.1 chuỗi canonical, tiền tố, độ dài | Vẫn là đề xuất kỹ thuật; chốt trong kế hoạch T-37 TV3 duyệt |
| §2.4 `#sid=`, định dạng `scr_` | Vòng đời TV3 duyệt (D-081(2)); `#sid=`, định dạng, producer vẫn chờ TV1/TV2. Thêm N2: cache lưu mode (T-26) |
| §2.5 key `tv2_guardian`, tách quota | **PENDING OWNER** (D-079(4)); giữ một process, chưa tách key |
| §2.5 grant `mod_confirmed` cho `tv2_bot` | Đúng hướng D-080(2) (chỉ client được phép); cấu hình cụ thể khi làm T-27 |
| §5 T-38 | **Không thêm** (D-079(5)) |
| §5 T-37 | Đã vào PLAN, `todo` (plan chờ TV3 duyệt) |
| K09 | Thêm: từ chối `declared_accounts_only` + quỹ rỗng (D-082(3)), Stage 3 |
| K05 | Thêm N1 trong T-27 (D-080(5)) |
| K10 | Đích `/web`, không simulator (D-077(4)) |
| Mode nghiệm thu | Mọi acceptance chạy demo mode (D-077(5)) |

## 1. Đề xuất theo từng K

| K | Hiện tại | Đề xuất sau T-06d | Điều kiện |
| --- | --- | --- | --- |
| K01 `recipient_key` | DRAFT-TV3 | **FROZEN** phần `recipient_key` + normalise | TV1 xác nhận chạy N01 trong CI |
| K01 identity | (chưa tồn tại) | **DRAFT-TV3** khi có helper + vector IH01; FROZEN sau khi TV2 chạy IH01 xanh | A1–A4 (open decisions) |
| K02 | DRAFT-TV3 | Freeze **giao diện upload** (§2.2); quy tắc tag VietQR giữ DRAFT-TV3 | TV2 xác nhận; spec NAPAS vẫn thiếu |
| K03 | DRAFT-TV3 | **FROZEN** schema request/response hiện tại (`contract_version 0.1`) | TV2 xác nhận trường hiển thị; ghi rõ response additive được phép |
| K04 | DRAFT-TV3 | Giữ DRAFT-TV3 (`st-policy-0.2`), freeze **cam kết "client không tính verdict"** | TV1/TV2 duyệt bảng v2 thì mới FROZEN |
| K05 | DRAFT-TV3 | **FROZEN** schema; hành vi status/TTL/merge giữ như D-057 | Thêm `forbidden` là additive, không bump |
| K06 | PENDING | **DRAFT-TV3** sau khi chốt grant + `reporter_hash` | A5, A6, B8, C7 |
| K07 | PENDING | **DRAFT** khi TV1 xác nhận B2–B4 | TV1 |
| K08 | PENDING | Giữ PENDING (owner TV1) | TV1 giao schema + code |
| K09 | PENDING | **DRAFT-TV3** (schema đã khớp hai bên) | A7, TV2 đồng ý `display_name` không gửi |
| K10 | PENDING | **DRAFT-TV3** với cơ chế fragment | C1, C2 |
| K11 | PENDING | Chốt "1 app + bot riêng, 1 worker" | B1, D1 |
| K12 | PENDING | Chốt môi trường G2 = máy demo cục bộ; public deploy để G3 | D2, D3, A9 |

## 2. Schema, interface và hằng số cần chốt

### 2.1 K01 identity (đề xuất, chưa có code)
```text
FW_ID_HMAC_KEY: >= 32 ký tự, UTF-8 bytes dùng nguyên văn (như FW_HMAC_KEY), khác FW_HMAC_KEY,
                chỉ process thấy Discord ID thô giữ khoá này; không xoay tới hết TechDay.
digest(domain, *ids) = hex(HMAC_SHA256(key, "fw-id:v1:" + domain + ":" + ":".join(ids)))[:32]
id: chuỗi số thập phân ASCII của snowflake, > 0, không số 0 đầu (nhận int hoặc str chỉ gồm chữ số)
guild_hash(g)       = "g_" + digest("guild", g)
channel_hash(g, c)  = "c_" + digest("channel", g, c)
member_hash(g, u)   = "m_" + digest("member", g, u)     # dùng cho anchor, set_by_hash và sender
reporter_hash(u)    = "r_" + digest("reporter", u)
Pattern server:     ^[gcmr]_[0-9a-f]{32}$  (siết từ [A-Za-z0-9_-]{1,62}: đổi DRAFT-TV3, cần báo TV2)
```
- Bỏ `s_`: `sender` trong `/v1/screen` mang `member_hash` để server so với `group_anchors.member_hash`. `is_anchor` do **server** (engine TV1 trong app TV3) tính, không do client gửi.
- Fixture `contracts/fixtures/identity/ih01_identity_vectors.json`: khoá giả công khai, ≥ 3 vector mỗi domain, ca biên (ID 1 chữ số, ID 20 chữ số), ca `must_differ` (`g_` vs `m_` cùng số; cùng user hai guild).
- Siết pattern là thay đổi tuỳ chọn và **sẽ phá seed synthetic** (`g_demo_lop5a` của golden G2/R3 không phải hex). Khuyến nghị: giữ pattern rộng hiện tại, helper chỉ sinh dạng hex.

### 2.2 K02 upload (đã có, freeze nguyên văn)
`POST /v1/qr/decode` · multipart một file `image`, `filename` khác rỗng · PNG/JPEG theo chữ ký · `MAX_UPLOAD_BYTES = 5 MiB` · `MAX_IMAGE_PIXELS = 16_000_000` · `Content-Length` bắt buộc · upload ≤ 15 s · decode 3 s · 2 worker, chờ 4 trong 2 s · 1 decode/client đồng thời → 429 `Retry-After: 3` · 60/phút/client bucket riêng · lỗi 422 `invalid_qr`/`unknown_bank`, 503 `engine_unavailable` · `Cache-Control: no-store`.

### 2.3 K03/K05/K09 (đã có, freeze schema trong `common/contracts.py` tại `c7c4469`)
- `TransferRiskRequest/Response`, `EvidenceCreateRequest/Response`, `GroupTrustRequest/Response`, `ErrorResponse` như OpenAPI hiện tại. Request `extra=forbid`, response `extra=ignore`, `RecipientInput` loại trừ nhau (D-070).
- Hằng số: `RATE_LIMIT_PER_MINUTE = 60` mỗi client; `MAX_ANCHORS = 20`; `MAX_FUND_ACCOUNTS = 10`; `display_name ≤ 100`; TTL evidence 180/30 ngày; error codes 8 mã hiện có (+ `forbidden` nếu A10 được duyệt).

### 2.4 K07/K10 (đề xuất)
```text
screening_id  = "scr_" + secrets.token_urlsafe(16)      # 22 ký tự base64url, không mang dữ liệu
cache entry   = ClaimContext (không text, không ID thô), TTL 30 phút, trong bộ nhớ app TV3
writer        = ScreeningCache.put(context: ClaimContext, now) -> screening_id   (TV1 gọi in-process)
reader        = resolve_claim(...) như hiện tại (ID thắng claim_context; lạ/hết hạn → screening_expired)
handoff URL   = <WEB_CHECK_URL>#sid=<screening_id>          # fragment, không query
Web Check     = đọc fragment → history.replaceState xoá → POST /web/api/check {..., screening_id}
```
Không gắn ID với người click; không bao giờ Xanh chỉ vì ID; restart app = mọi ID hết hạn (chấp nhận cho MVP).

### 2.5 K11/K12 (đề xuất cho G2)
Process A: `uvicorn fraudweave.api.main:app --workers 1 --no-access-log --no-proxy-headers` (mount router TV1). Process B: bot TV2. Postgres docker. Client keys: `tv2_bot` (transfer-risk, qr, evidence, groups), `tv2_guardian` (screen, nếu C5 được duyệt). `FW_EVIDENCE_GRANTS=tv2_bot:mod_confirmed` (nếu A5). `FW_GROUP_TRUST_WRITERS=tv2_bot`. `FW_WEB_MODE=demo`.

## 3. Bảng phê duyệt

| K | TV1 | TV2 | TV3 | Ghi chú |
| --- | --- | --- | --- | --- |
| K01 recipient_key | ☐ xác nhận import + N01 | — | ☐ | |
| K01 identity | ☐ dùng `member_hash` ở `/v1/screen` | ☐ adapter + IH01 | ☐ A1–A4 | |
| K02 upload | — | ☐ | ☐ | |
| K03 | ☐ đọc | ☐ trường hiển thị | ☐ | |
| K04 | ☐ bảng v2 | ☐ bảng v2 | ☐ | DRAFT-TV3 nếu chưa đủ |
| K05 | ☐ đọc | ☐ | ☐ | |
| K06 | ☐ B8 | ☐ C7, grant | ☐ A5, A6 | |
| K07 | ☐ B2–B4 | ☐ đọc | ☐ | |
| K08 | ☐ owner | ☐ consumer | — | |
| K09 | — | ☐ | ☐ A7 | |
| K10 | — | ☐ C1, C2 | ☐ A8 | |
| K11 | ☐ B1 | ☐ | ☐ D1 | |
| K12 | ☐ | ☐ | ☐ D2, D3 | |

## 4. Acceptance test (chạy sau khi chốt)

| ID | Kiểm gì | Ở đâu | Loại |
| --- | --- | --- | --- |
| AT-01 | IH01 vector: helper TV3 và adapter TV2 cho cùng output | CI TV3 + CI TV2 | contract |
| AT-02 | N01 trong CI TV1 | CI TV1 | contract |
| AT-03 | TV2 `ApiClient` gửi 12 golden (`mode=demo`) tới API thật → verdict/action khớp | máy demo, Postgres seed | integration |
| AT-04 | `/check-qr` ảnh G1 → 200; ảnh không QR → 422; 503 giả lập → "không kiểm tra được" | Discord test guild | E2E |
| AT-05 | `/setup` admin → 200 + G2-style live Xanh; member → 0 request; key không là writer → 403 | Discord + API | E2E |
| AT-06 | `/report` → 201 unverified (có `r_`); lặp cùng reporter → 200, `distinct_reporters` không tăng | API | integration |
| AT-07 | `/confirm` moderator → 201 verified; mất quyền giữa chừng → 0 request; key thiếu grant → 403 | Discord + API | E2E |
| AT-08 | Router TV1 ghi cache → `scr_…`; transfer-risk với ID → `claim_used.source=discord_message`; ID hết hạn → `screening_expired`, không Xanh | app TV3 | integration |
| AT-09 | Nút "Chuyển khoản" mở `/web#sid=…`; access log/`Referer` không chứa ID; check ra Đỏ C2 | trình duyệt | E2E |
| AT-10 | **G2:** tin nhắn synthetic mạo danh org trong registry → cảnh báo → Chuyển khoản → nhập tài khoản synthetic → Đỏ C2 | toàn hệ thống | E2E (gate) |
| AT-11 | Privacy: log app TV3, bot TV2 trong AT-03..AT-10 không có STK thô, Discord ID, text tin nhắn | log máy demo | audit |
| AT-12 | Body quá trần ở `/v1/*` → 413 trước khi đọc hết (sau A9) | test REPO | contract |

Mock test của TV2 (`httpx.MockTransport`) **không** tính là integration. Chỉ AT-03 trở đi mới được ghi VERIFIED E2E.

## 5. Ma trận phụ thuộc T-26 → T-31

| Task | Nội dung | Phụ thuộc contract | Phụ thuộc task/người | Có làm trước được không |
| --- | --- | --- | --- | --- |
| T-26 | Screening cache thật + writer API | K07 (B2–B4), K11 (B1) | — | Có: thêm `put → scr_…` theo §2.4, giữ marker K07 |
| T-27 | Adapter evidence Guardian/mod/Báo cáo | K06 (A5, B8), K01 (`r_`) | T-21 | Một phần: grant + test; adapter Guardian chờ B8 |
| T-28 | Bàn giao lần 2 | Kết quả T-06d | T-06d | Sau T-06d |
| T-29 | Web Check nhận `screening_id` | K10 (A8, C2) | T-26 | Có, theo fragment |
| T-30 | E2E G2 | K01, K06–K10 | T-26–T-29, TV1 router, TV2 adapter, D2 | Không |
| T-31 | Mount router TV1 | K08, K11 | Code TV1 | Không; chỉ chuẩn bị điểm mount |
| (đề xuất) T-37 | `fraudweave.common.identity` + vector IH01 | K01 (A1–A4) | — | Có ngay sau khi TV3 duyệt A1–A4 |
| (đề xuất) T-38 | Body limit `/v1/*` | K12 (A9) | — | Có; không chặn G2 cục bộ |

T-37/T-38 chỉ là đề xuất, **chưa thêm vào PLAN**.

## 6. Đường găng tới G2 (5/12) [GIẢ ĐỊNH lịch]

```text
2/12  T-06d họp: chốt A1-A4, A5, A8, B1-B4, C1-C3, D1-D3
2/12  TV3: T-37 identity + IH01 ──┐
3/12  TV3: T-26 writer, T-29 fragment, grants/keys ──┐
3/12  TV2: IdentityProvider theo IH01, URL #sid, mode config ──┤
3/12  TV1: package engine + router /v1/screen (K08) ──────────┤  ← rủi ro lớn nhất
4/12  T-31 mount router; AT-03..AT-09 trên máy demo ───────────┤
5/12  AT-10 (G2) + AT-11 privacy → biên bản G2
```
- Khâu dài nhất và ngoài tầm TV3: **code TV1 (K08)**. Nếu 3/12 chưa có, G2 không đạt theo SPEC §6; phương án dự phòng (ví dụ router screen giả ghi cache để demo luồng) phải được cả nhóm đồng ý và ghi rõ là **không phải Guardian thật**.
- Phần TV3 làm được độc lập ngay sau T-06d: T-37, T-26, T-29, cấu hình grant/key, AT-03/AT-06/AT-08 phía API.
