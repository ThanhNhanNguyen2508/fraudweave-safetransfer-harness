# SPEC — SafeTransfer (FraudWeave, TV3)

> Nguồn: brief §1–§4, §7; contract v0.1 §4–§8. Trạng thái tổng: **DRAFT-TV3** cho tới khi họp freeze contract.
> Đổi SPEC thì ghi `context/decisions.md` và cập nhật fixtures liên quan.

## 1. Mục đích

Cảnh báo **trước khi chuyển khoản**. Người dùng nhập STK + ngân hàng hoặc tải ảnh/quét VietQR, có thể khai "người nhận tự xưng là…"; hệ thống trả verdict **Đỏ / Vàng / Xám / Xanh** kèm contradictions, evidence và reason codes.

Giá trị riêng so với blacklist của MoMo/SIMO: phát hiện **claim–payee mismatch** (C2, C3), cộng với evidence đã xác minh (C5) và chính sách "không bao giờ yêu cầu" của tổ chức (C6).

## 2. Phạm vi

### Trong phạm vi (TV3 làm)
- `fw_common`: normaliser STK/bank, bank aliases/BIN, `recipient_key` (HMAC), reason codes + `message_vi`, Pydantic contracts.
- VietQR: decode ảnh → payload, parse TLV + CRC, encode QR demo; `POST /v1/qr/decode`.
- Postgres: Org Registry (seed 10 → 50 tổ chức), Group Trust, Evidence (ingestion, dedup, lifecycle, TTL), audit log. Dev và test chạy **Postgres local qua `docker-compose.yml`**; Supabase chỉ dùng cho môi trường demo (K12) (D-022).
- Name Inquiry **mock**.
- SafeTransfer engine: claim providers, policy (decision table), `POST /v1/transfer-risk`.
- Endpoint phụ: `POST /v1/evidence`, `PUT /v1/groups/{guild_hash}/trust`, `GET /v1/registry/orgs`, `GET /v1/health`.
- FastAPI app shell: config, auth API key, error envelope, rate limit, logging.
- Trang web tối giản **SafeTransfer Check** (HTML tĩnh).
- Golden fixtures, eval set ≥ 150 ca, tích hợp E2E, demo script. (Đo latency T-32: hoãn, ngoài MVP, D-102.)

### Ngoài phạm vi
- Guardian engine (`engine.screen()`, Claim-Check B1–B5, PhoBERT/ONNX) và `POST /v1/screen` → **TV1**.
- Discord bot, tier UI, mod review UI, `/setup` UI, nút "Báo cáo" / "Chuyển khoản" (mở trang SafeTransfer Check `/web`), Discord Activity → **TV2**. Banking Simulator riêng **không thuộc MVP** (D-077).
- Name inquiry thật với ngân hàng, dữ liệu khách hàng thật, mô hình ML quyết định verdict.
- Auth ngoài API key (OAuth, user account).

## 3. Mục tiêu đo được

| Chỉ số | Mục tiêu | Đo bằng |
| --- | --- | --- |
| Verdict đúng | ≥ 95% trên eval set ≥ 150 ca có nhãn | Script eval trong REPO, báo cáo trong `deliverables/` |
| Xanh sai | **0** trên golden + eval set | Như trên |
| `POST /v1/transfer-risk` server p95 | ≤ 150 ms: **DEFERRED, ngoài phạm vi nghiệm thu MVP (D-102)** | Không benchmark trong MVP; T-30/T-36 chỉ kiểm phản hồi cơ bản. Thiết kế cũ (3 workload, D-095(e), T-32) giữ trong PLAN |
| End-to-end (trang Check `/web`) | ≤ 300 ms: **DEFERRED (D-102)** | Không đo trong MVP |
| `POST /v1/evidence` server p95 | ≤ 300 ms: **DEFERRED (D-102)** | Không benchmark trong MVP |
| Độc lập | Chạy E2E không cần TV1/TV2 | Demo: nhập STK / tải ảnh QR → verdict |

Quy tắc cho eval set (D-023):
- **Nhãn viết độc lập với policy:** expected verdict viết từ mô tả kịch bản và decision table trên giấy, **trước** khi chạy `policy.py`. Runner chỉ đọc nhãn, không bao giờ sinh hoặc sửa nhãn. Nhãn nào bị đổi sau freeze phải có lý do trong `context/decisions.md`.
- **Nhiều ca đầu vào nhiễu:** khoảng trắng, dấu chấm/gạch, alias ngân hàng, viết hoa/thường, thiếu dấu tiếng Việt, gõ sai tên tổ chức, sai ngân hàng, STK sai độ dài, QR hỏng CRC. **≥ 30%** số ca có ít nhất một kiểu nhiễu (D-027).
- **Mọi kết quả** (output runner, báo cáo, slide) luôn ghi: **"synthetic, không phải hiệu năng thực tế"**.

## 4. Decision table (DRAFT-TV3, K04 — first match wins) — bảng MVP v2 (D-035, **proposed, chờ nhóm duyệt**)

> Thay thế thứ tự ở contract §6 **và brief §7** (cả hai đặt `registry_conflict` ở luật 1). Ghi vào handoff T-06c cho TV1/TV2; chưa freeze.

Đầu vào: `match_official`, `match_declared`, `E_verified`, `E_unverified`, hard contradictions C2/C3/C5/C6, `org_not_in_registry`. **Không** dùng soft signals C7–C9 và pressure words trong `transfer_memo` (D-039).

| # | Điều kiện | Verdict | Action | Reason codes / contradictions |
| --- | --- | --- | --- | --- |
| 0 | Không normalise được người nhận | HTTP 422 | Nhập lại | `invalid_recipient`, `unknown_bank`, `invalid_qr` |
| 1 | Có hard contradiction **C2 / C3 / C6** | red | `cancel` | C2/C3/C6 đã bắn (+ C5 nếu `E_verified ≥ 1`) |
| 2 | Claim được xác nhận đúng loại tài khoản (D-048) and `E_verified ≥ 1` | amber | `verify_by_call` | `registry_conflict` (đưa vào review); **không** liệt kê C5 (D-037) |
| 3 | `E_verified ≥ 1` (C5) | red | `cancel` | C5 |
| 4 | Claim được xác nhận đúng loại tài khoản (D-048) | green | `proceed` | `matches_official_account` / `matches_declared_account` (+ `unverified_reports_on_official` nếu `E_unverified ≥ 1`) |
| 5 | `E_unverified ≥ 1`, hoặc org được claim không có trong registry | amber | `verify_by_call` | `unverified_reports`, `org_not_in_registry` |
| 6 | Còn lại | grey | `verify_by_call` | `no_data` |

Ghép cặp claim–tài khoản (D-048): claim org (resolve được hay không) chỉ được xác nhận bằng `match_official` của đúng org đó; claim group (khi không có claim org) chỉ được xác nhận bằng `match_declared`. `match_declared` không bao giờ xác nhận claim org, `match_official` không xác nhận claim group.

Định nghĩa hard contradiction (MVP):
- **C2** `payee_not_official_account`: claim resolve được tới org trong registry (hoặc group có `payment_policy = declared_accounts_only` và role teacher / treasurer / admin), và tài khoản không khớp đúng loại của claim đó (D-048): claim org cần `match_official`, nhánh group cần `match_declared`.
- **C3** `personal_holder_for_org_claim` (D-036): `holder_type = personal` **và** (claim resolve được tới org trong registry, **hoặc** `claimed_role` ∈ org_staff / bank_staff / police). Org **không** resolve được tự nó không bắn C3; `holder_type = unknown` không bao giờ bắn C3. **Miễn C3** khi STK khớp official account của đúng org được claim (D-048); C2/C5/C6 và `registry_conflict` không đổi.
- **C5** `confirmed_indicator`: `E_verified ≥ 1`.
- **C6** `org_never_asks_transfer` (D-038): claim resolve được tới org có `never_asks` chứa token **`transfer`**. MVP chỉ hỗ trợ `transfer`; `personal_transfer` và token khác bị bỏ qua. **Limitation:** registry chưa có trường phạm vi áp dụng (role, kênh, loại giao dịch), nên `transfer` áp cho mọi yêu cầu chuyển khoản nhân danh org đó, kể cả vào tài khoản official. Chỉ đặt `transfer` cho dữ liệu synthetic hoặc chính sách có `source_url`.

Ngữ nghĩa `contradictions[]` (D-037):
- **Detected:** mọi bằng chứng tìm thấy luôn được trả trong `evidence_summary` / `evidence`.
- **Effective:** `contradictions[]` chỉ chứa mâu thuẫn hiệu lực. Verdict **red** → mọi hard code đang đúng (C2/C3/C5/C6). Verdict **amber / grey / green** → không có hard code nào. Vì vậy ở luật 2, verified evidence vẫn hiện trong `evidence_summary.verified` nhưng C5 không nằm trong `contradictions[]`.

Bất biến phải có test (T-17):
- **Xanh cần claim hợp lệ.** Không có claim org/group resolve được thì không bao giờ Xanh; vẫn có thể Đỏ (C5) hoặc Vàng.
- **Không bao giờ dùng chữ "an toàn"** cho Xanh. Copy Xám: "Chưa có dữ liệu về tài khoản này — điều này không có nghĩa là an toàn."
- **Báo cáo chưa xác minh không bao giờ đưa lên Đỏ**, và không gỡ được Xanh của tài khoản official/declared.
- **Khớp official không thắng C6 hợp lệ**; **registry_conflict không che hard contradiction độc lập** (luật 1 đứng trước luật 2).
- Simulation evidence chỉ tính khi `mode=demo` (response có `demo_data_used: true`).
- `amount_band` chỉ đổi lời khuyên, không đổi verdict (câu hỏi mở K04).
- Lỗi 5xx/timeout **không bao giờ** thành Xanh.
- `screening_id` thắng `claim_context` nếu gửi cả hai; `screening_id` hết hạn/không tồn tại → bỏ qua + `screening_expired`.
- Mọi response có `policy_version`. Bảng v2: T-17 dùng `st-policy-0.2` (D-041).
- **C7–C9 không ảnh hưởng verdict trong MVP** (D-039). Mã C7–C9 và `ClaimContext.soft_signals` vẫn giữ trong contract ở dạng reserved. **Chờ TV1/TV2 xong rồi mới chốt có implement thêm C7–C9 không**; TV3 sẽ tự nhắc lại khi cần.

### 4.1 Resolve claim tổ chức (D-020)

- Có `claimed_org_id` và id đó tồn tại trong registry → dùng luôn.
- Có `claimed_org_raw` → chuẩn hoá: chữ thường, bỏ dấu tiếng Việt (kể cả `đ` → `d`), cắt khoảng trắng đầu/cuối và gộp khoảng trắng liên tiếp (D-027). Sau đó **khớp chính xác** với `name` hoặc `aliases` (đã chuẩn hoá cùng cách) của registry.
- **Không khớp mờ** (không fuzzy, không prefix, không khoảng cách Levenshtein). Không khớp → claim có tổ chức nhưng không resolve được → reason `org_not_in_registry` (luật 5 bảng v2, Vàng).
- Bất biến dữ liệu: sau chuẩn hoá, không có alias nào trùng giữa hai tổ chức (có test trên seed).

## 5. Golden cases (contract §8, toàn bộ dữ liệu synthetic)

Mỗi case = 1 file JSON trong `REPO/contracts/fixtures/transfer/` (request + expected verdict + expected reason codes). CI phải pass đủ 11 ca của contract **+ A4** (D-040, proposed); TV2 dùng chính các file này làm mock.

So khớp (D-040): verdict / action / HTTP status khớp **chính xác**; C-codes và reason codes là **tập con phải chứa**; thêm **forbidden** để chặn response tự mâu thuẫn (ca không đỏ cấm mọi hard code C2/C3/C5/C6). Dải STK synthetic `999000…`.

| ID | Seed data | Request | Expected |
| --- | --- | --- | --- |
| G1 | Org "EVN-demo" có official account A | A, claim EVN-demo | green, `matches_official_account` |
| G2 | Group "Lop 5A" khai fund account B, policy `declared_accounts_only` | B, claim role treasurer + guild | green, `matches_declared_account` |
| R1 | Account C có 1 evidence verified | C, không claim | red, C5 |
| R2 | Org "VCB-demo" trong registry (không có `never_asks`); account D là cá nhân | D, claim bank_staff của VCB-demo | red, C2 + C3 |
| R3 | Group "Lop 5A" như G2 | account E (khác B), claim teacher + guild | red, C2 |
| R4 | Org "Cong an-demo", `never_asks = ["transfer"]` (D-038) | account I không official, claim police | red, C6 (C2 cũng bắn) |
| A1 | Account F có 1 report unverified | F, không claim | amber, `unverified_reports` |
| A2 | Không dữ liệu; name inquiry G → `unknown` | account G, claim "Quy ABC" (không có trong registry) | amber, `org_not_in_registry`; cấm C3 |
| A4 | Như A2 nhưng name inquiry J → `personal` (D-036, **thêm ngoài contract §8, proposed**) | account J, claim "Quy ABC" | amber, `org_not_in_registry`; cấm C3 |
| A3 | EVN-demo như G1; official account **A′** (không phải A, để G1 vẫn đúng trên cùng seed) có 1 evidence verified | A′, claim EVN-demo | amber, `registry_conflict`; cấm C5; `evidence_summary.verified ≥ 1` (D-037) |
| Y1 | Không dữ liệu | account H, không claim | grey, `no_data` |
| E1 | — | account "12AB" | 422, `invalid_recipient` |

Fixture bổ sung: `contracts/fixtures/normalize/` (cùng 1 người nhận viết 6 cách → 1 `recipient_key`, TV1 chạy trong CI của họ) và `contracts/fixtures/qr/` (payload VietQR hợp lệ / sai CRC).

## 6. Định nghĩa "Done" theo gate

| Gate | Ngày | Done khi |
| --- | --- | --- |
| **G1** | 29/11 | `fw_common` có test: normalise + **VietQR parse + CRC**; DB schema + migrations + seed synthetic chạy được; `POST /v1/transfer-risk` pass **golden G1, R1, Y1, E1 trên DB thật = Postgres local (docker-compose)**; `ruff` sạch; `/v1/health` trả `policy_version` |
| Mốc giữa | 1/12 | **VietQR encode + decode ảnh + `POST /v1/qr/decode`**; đủ **11 golden + A4** pass (D-040); evidence ingestion; name inquiry mock; trang SafeTransfer Check chạy được (có ô chọn demo group); **eval set ≥ 150 ca freeze 1/12** |
| **G2** | 5/12 | K06–K10 đã chốt hoặc có adapter thật thay stub; TV2 gọi API thật; luồng Discord message → cảnh báo → "Chuyển khoản" → verdict Đỏ chạy end-to-end. Đích của nút "Chuyển khoản" là trang SafeTransfer Check `/web` của TV3, không có Banking Simulator riêng (D-077); chạy trên **Unified Live Web** (D-104(A), thay "demo mode" của D-066(1), D-077(5)): luồng Discord dùng kịch bản synthetic trong phiên kiểm thử được cấp quyền, kết quả có ghi chú "Dữ liệu tình huống mô phỏng."; luồng 2 (báo cáo/xác nhận) và luồng 3 (`/setup`) dùng identity helper T-37 (D-078). **Gate G2 khác golden fixture G2** (ca Xanh `matches_declared_account` ở §5): không sửa expected của fixture nào để khớp tên kịch bản (D-095(f)). Runtime tích hợp theo D-095 (một API process, một worker, bot riêng); AI thật nghiệm thu bằng checkpoint ViSoBERT thật, không bằng fake predictor (D-095(c)); giới hạn coverage registry (org thật chưa có domain/hotline → Guardian không bắn C4 từ registry) phải công bố, không sửa dữ liệu thật để tạo demo (D-095(g)) |
| **G3** | 9/12 | (Benchmark p95 bỏ khỏi G3, D-102; chỉ kiểm phản hồi cơ bản ở T-30/T-36.) Báo cáo eval ≥ 95% đúng và 0 Xanh sai; registry gồm các org thật **được TV3 duyệt từng record** từ dataset v1.1 (46 candidate profile, không còn mục tiêu 50 org, D-073), mọi org có `source_url`; demo script hoàn chỉnh |

## 7. Chưa kiểm chứng

- Chi tiết VietQR/EMVCo (tag 38 GUID, service code, tag 62, CRC) và danh sách BIN phải đối chiếu spec NAPAS chính thức, có `source_url`, chỉ dùng mẫu QR công khai, trước khi K02 lên FROZEN (task T-07a, D-021). **Kết quả T-07a (27/11):** BIN có nguồn NHNN [ĐÃ XÁC MINH]; quy tắc tag chỉ có nguồn thứ cấp [CHƯA KIỂM CHỨNG nguồn chính], xem `REPO/docs/vietqr-spec-notes.md`.
- Dữ liệu registry trong contract (EVN, hotline 19009000...) là placeholder.
- **Registry thật T-34 (D-073, sửa 01/12):** chỉ xác minh danh tính người nhận (tài khoản thuộc đúng org), **không** xác minh mục đích thanh toán hay phạm vi chiến dịch; record standard và restricted đều có thể được TV3 duyệt. Giả định **closed-world** của `st-policy-0.2`: org thật được kích hoạt thì mọi tài khoản không được kích hoạt (kể cả tài khoản hợp lệ chưa có trong registry) ra Đỏ C2. Áp cho cả demo và live nếu dùng chung database; trong cuộc thi chỉ chạy demo, nhưng không phải cơ chế demo-only do code enforce. Không phản ánh độ chính xác production.

## 4b. `st-policy-0.3` — SPEC FROZEN (02/12, D-110)

> `st-policy-0.2` (§4) vẫn là policy đang chạy và baseline đã freeze (T-33) cho tới khi T-41 code + eval 0.3 xong và TV3 nghiệm thu. Nội dung dưới đây là bản chép §1–6 của `deliverables/2026-12-02-t41-spec-st-policy-0.3-draft.md` bản 2 (TV3 final approve 02/12, D-110; SHA-256 file lúc freeze `640c4b78bd637fcc1ccde5d6c0aa08d75c0ab6b8203f3bc65b629dcda3dc0e82`). Mọi thay đổi sau freeze cần decision mới của TV3. Thiết kế eval bổ sung ở §7 của file đó.

### 4b.1. Phạm vi

- Policy vẫn là hàm thuần `decide(PolicyInput) -> PolicyDecision`, first-match-wins, không I/O. Một Risk Engine dùng chung cho `/v1`, `/web`, real scope và synthetic scope.
- `0.3` giữ nguyên mọi luật của `0.2` (§4 SPEC). Thêm:
  - cảnh báo lịch sử (luật 3b);
  - GREEN fallback `no_known_risk` (luật 5b);
  - trạng thái `screening_id` và kết quả lookup được đưa vào input của policy.
- Không đổi: C2, C3, C5, C6, Claim-Check, closed-world của Org Registry (D-073(6)), cách ly synthetic (D-062), TTL đã freeze (verified 180 ngày, unverified 30 ngày, D-104 Q3), retraction, `registry_conflict` (luật 2).
- Không mở rộng kiến trúc: các bảo đảm ở §3.1 lấy từ pipeline hiện có; chỗ nào cần code mới thì ghi rõ và chỉ là tham số/điều kiện, không thêm service hay bảng.

### 4b.2. Đầu vào mới của policy

| Input | Kiểu | Định nghĩa chính xác | Ai tính |
| --- | --- | --- | --- |
| `historical_verified` | int ≥ 0 | Số evidence chỉ báo `recipient` của người nhận có `status = verified` (mọi nguồn: `mod_confirmed`, `public_warning`, `curated_feed`), không `retracted`, và `expires_at ≤ now < expires_at + 730 ngày`; chỉ đếm evidence được phép trong scope (real scope: không synthetic; synthetic scope: cả hai). Evidence `unverified` hết hạn **không** tính | Repository evidence (T-41) |
| `screening_state` | `absent` / `valid` / `invalid` | `absent`: request không có `screening_id` (hoặc chỉ khoảng trắng). `valid`: cache trả context. `invalid`: có ID nhưng lạ, hết hạn, lệch mode, bị evict hoặc sai dạng. Thay cho cờ `screening_expired` hiện tại (`claim_providers.py:198-216`) [ĐÃ XÁC MINH] | Claim provider |
| `claim_absent` | bool | `org_claim = none` **và** `group_claim = none` **và** `claimed_role = None` sau khi resolve, **và** `screening_state = absent`. Xem §3.2 | Claim provider |
| `lookup_status` | enum T-40 hoặc `not_attempted` | Kết quả tra tên. `ok` chỉ được tính khi: kênh `/web`; real scope qua provider thật, hoặc synthetic scope có phiên kiểm thử qua mock; người nhận **không** thuộc dải synthetic `999000…` khi ở real scope (không gọi lookup, coi như `not_attempted`). `/v1` luôn `not_attempted` (D-104(B)) | Service, chỉ trên `/web` |

- `lookup_ok` trong bảng = `lookup_status == ok`. Lookup **không bao giờ** là input của luật 1–5; chỉ luật 5b đọc `lookup_ok`, luật 6 đọc `lookup_status` để chọn reason thông tin.
- Lỗi DB vẫn là 503 trước khi vào policy: không có verdict.

### 4b.3. Bảng quyết định `st-policy-0.3` (first match wins)

| # | Điều kiện | Verdict | Action | Reason / contradiction |
| --- | --- | --- | --- | --- |
| 1 | Có C2, C3 hoặc C6 | ĐỎ | `cancel` | contradictions (kèm C5 nếu có evidence active) |
| 2 | Claim xác nhận (khớp official hoặc declared) + evidence verified **active** | VÀNG | `verify_by_call` | `registry_conflict` |
| 3 | Evidence verified active | ĐỎ | `cancel` | C5 |
| **3b** | `historical_verified ≥ 1` | **VÀNG** | `verify_by_call` | **`historical_fraud_report`** (+ `matches_official_account` / `matches_declared_account` nếu claim khớp, chỉ để thông tin) |
| 4 | Claim xác nhận | XANH | `proceed` | `matches_official_account` / `matches_declared_account` (+ `unverified_reports_on_official`) |
| 5 | Có `unverified_reports` hoặc `org_not_in_registry` | VÀNG | `verify_by_call` | như 0.2 |
| **5b** | `claim_absent` **và** `lookup_ok` | **XANH** | `proceed` | **`no_known_risk`** |
| 6 | Còn lại | XÁM | `verify_by_call` | `no_data`; thêm `account_lookup_invalid` khi `lookup_status = account_invalid`; thêm `account_lookup_failed` khi `timeout` / `quota_exhausted` / `unavailable` / `auth_error` |

Ghi chú precedence:
- Luật 3b đứng **trước** luật 4: tài khoản chính thức có cảnh báo lịch sử chưa giải quyết ra VÀNG (Decision 4, D-104(D)).
- Luật 2 đứng trước luật 3b: vừa có evidence active vừa có lịch sử trên tài khoản chính thức vẫn là `registry_conflict`.
- `screening_expired` vẫn được gắn như 0.2 khi `screening_state = invalid`; context lỗi không bị đổi thành "không có claim" (Q5).
- Reason lookup chỉ gắn ở luật 6 (XÁM). Khi luật 1–5 khớp, kết quả lookup không đổi verdict, không thêm reason, không làm nhẹ cảnh báo.
- `unsupported_bank`, `not_applicable`, `disabled`, `not_attempted`: không gắn reason lookup.

#### 4b.3.1. Luật 5b bảo đảm đủ Q4 / D-104 như thế nào

Q4: XANH fallback chỉ khi không claim + lookup thành công + mọi kiểm tra xong + không cảnh báo active/lịch sử/contradiction + không thuộc trường hợp XÁM bắt buộc.

| Điều kiện Q4 | Bảo đảm bởi | Cần code mới? |
| --- | --- | --- |
| Mọi risk check đã hoàn thành | Claim, registry, group, evidence (active + lịch sử), holder (demo) chạy trong **một** DB session; mọi `SQLAlchemyError` → 503, không verdict (`service.py:178-191`) [ĐÃ XÁC MINH]. Không có đường nào ra verdict khi một check bị bỏ dở | Không; query lịch sử chạy trong cùng session |
| Lookup thành công | `lookup_ok` chỉ `True` với `ok`; mọi lỗi lookup là `False` (§2). Lỗi lookup **không** làm request lỗi, chỉ chặn 5b | Có (T-41/T-42): gọi lookup ngoài DB session, map trạng thái |
| Không claim | `claim_absent` (§3.2) | Có: tham số mới, không thêm service |
| Không XÁM bắt buộc | Tập XÁM bắt buộc: `screening_state ≠ absent`; `lookup_status ≠ ok`; kênh `/v1`; người nhận dải synthetic ở real scope. Mỗi mục làm `claim_absent` hoặc `lookup_ok` = `False` | Không (chỉ là định nghĩa input) |
| Không cảnh báo active / lịch sử / contradiction | First-match: luật 1 (C2/C3/C6), 2–3 (active), 3b (lịch sử), 5 (`unverified_reports`, `org_not_in_registry`) đều đứng trước 5b. Bất biến §5 kiểm vét cạn | Không |

#### 4b.3.2. Claim absent khác claim extraction failure; `screening_id` absent khác invalid

Trích claim từ tin nhắn là việc của Guardian (TV1). Ở SafeTransfer, mọi kiểu "trích lỗi" đến dưới một trong các dạng sau, và **không dạng nào** được coi là `claim_absent`:

| Tình huống | Đến SafeTransfer dưới dạng | Kết quả 0.3 |
| --- | --- | --- |
| Không có claim nào (vào thẳng `/web`, để trống phần tự xưng) | `screening_state = absent`, context rỗng hoặc không có → `NO_CLAIM` (`claim_providers.py:172-173`) [ĐÃ XÁC MINH] | Được xét 5b |
| `screening_id` lạ, hết hạn, lệch mode, bị evict, sai dạng | `screening_state = invalid` | Chặn 5b; XÁM + `screening_expired` (hoặc theo claim khai kèm) |
| `screening_id` hợp lệ | `screening_state = valid` | **Chặn 5b** dù context không có org/role. Lý do: Guardian chỉ cấp ID khi `tier > 0` hoặc có claim đòi tiền (`guardian/.../engine.py:70-73`) [ĐÃ XÁC MINH]; context không mang `tier`, nên SafeTransfer không chứng minh được "không có rủi ro". Kết quả như 0.2 |
| Có chữ tên tổ chức nhưng không khớp registry | `org_claim = unresolved` | VÀNG `org_not_in_registry` (luật 5) |
| `claimed_org_id` lạ, không có chữ đi kèm | `org_claim = unresolved` (`claim_providers.py:157-158`) [ĐÃ XÁC MINH] | VÀNG (luật 5) |
| Chỉ có vai trò (ví dụ công an), không có org | `claimed_role` khác `None` | Không vào 5b; như 0.2 (XÁM) |
| Lỗi trích claim / lỗi Guardian mà hệ thống **nhận biết được** (ví dụ `screening_id` lỗi, context đánh dấu lỗi nếu K07 sau này có trường này) | `screening_state = invalid` hoặc tín hiệu lỗi tương đương | **Không bao giờ** là `claim_absent`; chặn 5b (D-110) |
| Không có `#sid=` và không có lỗi nào được nhận biết (Guardian lỗi/không chạy mà không để lại dấu vết, người dùng vào `/web` trực tiếp) | `screening_state = absent` | Xử lý như truy cập web trực tiếp (D-110). **MVP limitation:** SafeTransfer không phân biệt được trường hợp này với người dùng vào thẳng; kết quả chỉ dựa trên dữ liệu người nhận |

Hệ quả: người đến `/web` từ nút Banking của Discord kèm `#sid=` hợp lệ không bao giờ nhận XANH `no_known_risk`; họ vẫn nhận XANH luật 4 nếu claim khớp tài khoản chính thức.

### 4b.4. Hai loại XANH và copy (TV3 duyệt 02/12, D-108(3))

| Loại | Luật | Reason | Nhãn verdict (UI) | Câu chính |
| --- | --- | --- | --- | --- |
| Khớp tài khoản chính thức / đã khai báo | 4 | `matches_official_account` / `matches_declared_account` | "Xanh: khớp thông tin đã biết" (giữ nguyên 0.2) | như 0.2 |
| Không phát hiện rủi ro | 5b | `no_known_risk` | **"Xanh: chưa phát hiện dấu hiệu lừa đảo"** | "Chưa phát hiện dấu hiệu lừa đảo. Không tìm thấy cảnh báo trong các nguồn dữ liệu đã kiểm tra." |

- Disclaimer cho **mọi** XANH (D-104): "Kết quả không đảm bảo giao dịch an toàn tuyệt đối. Vui lòng kiểm tra người nhận trước khi chuyển tiền."
- Cấm "Tài khoản an toàn" và "Đã xác nhận không lừa đảo". Tên chủ tài khoản từ lookup chỉ là thông tin định danh, không bao giờ được coi là xác minh an toàn.
- Copy cho reason mới (thêm vào `common/reasons.py`):
  - `historical_fraud_report`: "Tài khoản này từng xuất hiện trong cảnh báo đã được xác minh của cơ quan chức năng hoặc moderator (đã quá thời hạn theo dõi). Hãy xác minh trực tiếp trước khi chuyển." Không khẳng định tài khoản đang lừa đảo.
  - `account_lookup_invalid` (D-108(4), thay `account_not_found_by_bank` của bản 1): "Không xác nhận được thông tin tài khoản. Vui lòng kiểm tra lại số tài khoản và ngân hàng." Giữ semantics T-40 của mã 21/42 (STK không hợp lệ, không phải bằng chứng lừa đảo, không khẳng định tài khoản không tồn tại).
  - `account_lookup_failed`: "Không tra được tên chủ tài khoản lúc này."

### 4b.5. Bất biến (test vét cạn mở rộng từ 0.2)

1. XANH ⇔ (luật 4) hoặc (luật 5b).
2. Không bao giờ XANH khi có evidence verified active, `historical_verified ≥ 1`, hoặc C2/C3/C6.
3. Đổi `lookup_status` không bao giờ đổi verdict hay reason khi luật 1–5 đã khớp.
4. `lookup_ok = False` → verdict giống hệt 0.2 **trừ** luật 3b; reason chỉ khác ở `account_lookup_*` trong XÁM.
5. `claim_absent = False` (kể cả `screening_state ∈ {valid, invalid}`) → luật 5b không bao giờ khớp.
6. Retracted và lịch sử ngoài khung `[expires_at, expires_at + 730 ngày)` không ảnh hưởng verdict.
7. Synthetic evidence không ảnh hưởng real scope; người nhận dải synthetic ở real scope không bao giờ XANH 5b (test tích hợp, không phải hàm policy).
8. `/v1` không bao giờ ra `no_known_risk` hay reason `account_lookup_*`.

**Boundary test bắt buộc** (unit, đồng hồ cố định; áp cho cả `mod_confirmed` và `public_warning`):

| `now` so với `expires_at` | Kỳ vọng |
| --- | --- |
| `expires_at − 1 s` | active → luật 3 (ĐỎ) hoặc 2 |
| `= expires_at` | lịch sử → 3b |
| `expires_at + 730 ngày − 1 s` | lịch sử → 3b |
| `= expires_at + 730 ngày` | ngoài khung → bỏ qua |
| retracted ở bất kỳ mốc nào | bỏ qua |
| unverified, `= expires_at` | bỏ qua (không có lịch sử cho unverified) |
| verified TTL đúng 180 ngày từ ngày công bố; báo cáo kém tin cậy không gia hạn/hồi sinh (D-104 Q3, sửa revive `ingestion.py`) | regression test |

### 4b.6. Thay đổi chủ ý so với 0.2

- Trên 165 ca eval 0.2:
  - EV-017, EV-157: claim khớp official + verified hết hạn 20 ngày → XANH thành **VÀNG `historical_fraud_report`**.
  - EV-076, EV-088: XÁM thành **VÀNG**.
  - Runner 0.2 không có lookup nên không ca nào thành 5b.
- Do T-39 (không phải do policy): EV-113, EV-114, EV-121 không còn 422.
- `/v1` không lookup: tài khoản thường XÁM ở bot, có thể XANH trên `/web` (D-104(B)).

#### 4b.6.1. Contract và consumer (D-108(5))

- `policy_version` → `st-policy-0.3`. Reason code mới: `historical_fraud_report`, `no_known_risk`, `account_lookup_invalid`, `account_lookup_failed`. Additive cho K03/K04 (DRAFT-TV3): `reason_codes` vẫn `list[str]`, OpenAPI không đổi schema. **Không** thêm field mới vào response `/v1`; evidence lịch sử không đưa vào `evidence`/`evidence_summary` (tránh consumer hiểu nhầm là active).
- Kiểm consumer [ĐÃ XÁC MINH đọc code 02/12]:
  - TV2 `discord/src/fraudweave_tv2/contracts.py`: `reason_codes: list[str]`, `ResponseModel` `extra="ignore"`, `verdict` 4 giá trị không đổi → parse được reason mới. `rendering.py:39-42` in thẳng mã reason → người dùng thấy chuỗi `historical_fraud_report` thô. **Tương thích, nhưng TV2 nên map nhãn tiếng Việt** (handoff khi code 0.3).
  - `/v1` chỉ có thể nhận `historical_fraud_report` (không có lookup), nên bot chỉ cần map 1 mã mới.
  - TV1 Guardian không đọc response `transfer-risk` (chỉ dùng chung screening cache) → không ảnh hưởng.
  - Trang `/web` (TV3): thêm copy ở T-42.
- Khi code 0.3: làm đủ 4 bước `contract-pending.md` (CONTRACT_STATUS, decisions, fixtures + test, session-log) và gửi handoff TV1/TV2.

### 4b.7. Làm rõ sau phân xử eval bổ sung (TV3 02/12, D-111)

Không đổi luật hay thứ tự luật; chỉ làm rõ câu chữ. Áp dụng cho code 0.3 và ground truth bộ bổ sung.

- **P1** Verdict ĐỎ: `reason_codes` không lặp C2/C3/C5/C6; các mã này chỉ nằm trong `contradictions[]` (D-037). Mã độc lập với luật như `screening_expired` vẫn được gắn.
- **P2** Luật 3b chỉ gắn `historical_fraud_report` (+ `matches_*` thông tin khi claim khớp); **không** gắn reason của luật thấp hơn (`unverified_reports`, `unverified_reports_on_official`, `org_not_in_registry`). Phần `evidence` / `evidence_summary` của response giữ đúng contract hiện tại (evidence active như 0.2; evidence lịch sử không đưa vào, §4b.6.1).
- **P3** `/v1` không kiểm dạng `screening_id`; ID sai dạng = `screening_state = invalid` → 200, không chặn request, gắn `screening_expired`. `/web` vẫn kiểm dạng ở form (422 nếu gửi sai) và trang không gửi ID sai dạng.
- **P4** Luật 2 chỉ gắn `registry_conflict`, không gắn `matches_*`.
- **P5** `screening_id` hợp lệ thắng claim của form/`claim_context`, kể cả khi claim form khớp tài khoản chính thức; context đó được resolve như mọi claim.
- **P6** `screening_id` không hợp lệ: bỏ context lỗi, gắn `screening_expired`, rồi dùng claim của chính request. XANH luật 4 **chỉ khi** claim đó được xác minh độc lập (khớp tài khoản chính thức/đã khai báo theo D-048), **không** dựa vào context của screening lỗi, và không có luật ưu tiên cao hơn (1, 2, 3, 3b) khớp. Vì có `screening_id`, request này không bao giờ vào luật 5b.
- **P7** Claim nhóm không có role quỹ, hoặc nhóm `payment_policy = none`: là claim (không `claim_absent`), không bắn C2; ra XÁM **chỉ khi** không luật ưu tiên cao hơn nào khớp (evidence active/lịch sử/unverified, C3/C6 từ claim khác...).
- **P8** `claimed_role = other` là role có mặt → không `claim_absent`.
- **P9** Có role mà `guild_hash` không trỏ tới nhóm nhìn thấy trong scope: role vẫn là claim; XÁM **chỉ khi** không luật ưu tiên cao hơn nào khớp.
- **A09 (TV3 xác nhận 02/12, D-112):** `guild_hash` trỏ tới nhóm không nhìn thấy chỉ là metadata, không tự tạo claim (giữ nhãn A09 và `claim_absent` theo §4b.2); claim thật (org hoặc role) không bị mất khi tra nhóm thất bại, nên vẫn không vào luật 5b (P9).
