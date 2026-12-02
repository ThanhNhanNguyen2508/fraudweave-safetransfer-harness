# T-41 bước 1 — SPEC `st-policy-0.3` (bản 2, **FROZEN 02/12, D-110**)

> 02/12/2026. Opus viết (task rủi ro cao, model-routing). **TV3 final approve toàn bộ 6 điểm §8 ngày 02/12 (D-110); SPEC đã freeze, mục 1–6 chép vào §4b `SPEC.md`.** Sửa sau freeze chỉ qua decision mới của TV3. Code policy chỉ bắt đầu sau khi ground truth eval bổ sung được freeze. Theo D-104(E): duyệt SPEC → soạn bộ eval bổ sung → 2 labeler độc lập → TV3 phân xử → freeze → mới code. Baseline `st-policy-0.2` (T-33) giữ nguyên.
> Bản 2 áp dụng review TV3 02/12 (D-108): làm rõ 5b theo Q4, tách `screening_id` absent/valid/invalid và claim absent/extraction failure, khung lịch sử cho mọi evidence verified kể cả `mod_confirmed` + boundary test, `account_lookup_invalid`, kiểm consumer, bổ sung edge case eval. Thay đổi so với bản 1 ở §9.
> Khi TV3 final approve, mục 1–6 thay §4b của `SPEC.md`.
> Nhãn: [ĐÃ XÁC MINH] đọc code · [GIẢ ĐỊNH] cần TV3 duyệt.

## 1. Phạm vi

- Policy vẫn là hàm thuần `decide(PolicyInput) -> PolicyDecision`, first-match-wins, không I/O. Một Risk Engine dùng chung cho `/v1`, `/web`, real scope và synthetic scope.
- `0.3` giữ nguyên mọi luật của `0.2` (§4 SPEC). Thêm:
  - cảnh báo lịch sử (luật 3b);
  - GREEN fallback `no_known_risk` (luật 5b);
  - trạng thái `screening_id` và kết quả lookup được đưa vào input của policy.
- Không đổi: C2, C3, C5, C6, Claim-Check, closed-world của Org Registry (D-073(6)), cách ly synthetic (D-062), TTL đã freeze (verified 180 ngày, unverified 30 ngày, D-104 Q3), retraction, `registry_conflict` (luật 2).
- Không mở rộng kiến trúc: các bảo đảm ở §3.1 lấy từ pipeline hiện có; chỗ nào cần code mới thì ghi rõ và chỉ là tham số/điều kiện, không thêm service hay bảng.

## 2. Đầu vào mới của policy

| Input | Kiểu | Định nghĩa chính xác | Ai tính |
| --- | --- | --- | --- |
| `historical_verified` | int ≥ 0 | Số evidence chỉ báo `recipient` của người nhận có `status = verified` (mọi nguồn: `mod_confirmed`, `public_warning`, `curated_feed`), không `retracted`, và `expires_at ≤ now < expires_at + 730 ngày`; chỉ đếm evidence được phép trong scope (real scope: không synthetic; synthetic scope: cả hai). Evidence `unverified` hết hạn **không** tính | Repository evidence (T-41) |
| `screening_state` | `absent` / `valid` / `invalid` | `absent`: request không có `screening_id` (hoặc chỉ khoảng trắng). `valid`: cache trả context. `invalid`: có ID nhưng lạ, hết hạn, lệch mode, bị evict hoặc sai dạng. Thay cho cờ `screening_expired` hiện tại (`claim_providers.py:198-216`) [ĐÃ XÁC MINH] | Claim provider |
| `claim_absent` | bool | `org_claim = none` **và** `group_claim = none` **và** `claimed_role = None` sau khi resolve, **và** `screening_state = absent`. Xem §3.2 | Claim provider |
| `lookup_status` | enum T-40 hoặc `not_attempted` | Kết quả tra tên. `ok` chỉ được tính khi: kênh `/web`; real scope qua provider thật, hoặc synthetic scope có phiên kiểm thử qua mock; người nhận **không** thuộc dải synthetic `999000…` khi ở real scope (không gọi lookup, coi như `not_attempted`). `/v1` luôn `not_attempted` (D-104(B)) | Service, chỉ trên `/web` |

- `lookup_ok` trong bảng = `lookup_status == ok`. Lookup **không bao giờ** là input của luật 1–5; chỉ luật 5b đọc `lookup_ok`, luật 6 đọc `lookup_status` để chọn reason thông tin.
- Lỗi DB vẫn là 503 trước khi vào policy: không có verdict.

## 3. Bảng quyết định `st-policy-0.3` (first match wins)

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

### 3.1. Luật 5b bảo đảm đủ Q4 / D-104 như thế nào

Q4: XANH fallback chỉ khi không claim + lookup thành công + mọi kiểm tra xong + không cảnh báo active/lịch sử/contradiction + không thuộc trường hợp XÁM bắt buộc.

| Điều kiện Q4 | Bảo đảm bởi | Cần code mới? |
| --- | --- | --- |
| Mọi risk check đã hoàn thành | Claim, registry, group, evidence (active + lịch sử), holder (demo) chạy trong **một** DB session; mọi `SQLAlchemyError` → 503, không verdict (`service.py:178-191`) [ĐÃ XÁC MINH]. Không có đường nào ra verdict khi một check bị bỏ dở | Không; query lịch sử chạy trong cùng session |
| Lookup thành công | `lookup_ok` chỉ `True` với `ok`; mọi lỗi lookup là `False` (§2). Lỗi lookup **không** làm request lỗi, chỉ chặn 5b | Có (T-41/T-42): gọi lookup ngoài DB session, map trạng thái |
| Không claim | `claim_absent` (§3.2) | Có: tham số mới, không thêm service |
| Không XÁM bắt buộc | Tập XÁM bắt buộc: `screening_state ≠ absent`; `lookup_status ≠ ok`; kênh `/v1`; người nhận dải synthetic ở real scope. Mỗi mục làm `claim_absent` hoặc `lookup_ok` = `False` | Không (chỉ là định nghĩa input) |
| Không cảnh báo active / lịch sử / contradiction | First-match: luật 1 (C2/C3/C6), 2–3 (active), 3b (lịch sử), 5 (`unverified_reports`, `org_not_in_registry`) đều đứng trước 5b. Bất biến §5 kiểm vét cạn | Không |

### 3.2. Claim absent khác claim extraction failure; `screening_id` absent khác invalid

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

## 4. Hai loại XANH và copy (TV3 duyệt 02/12, D-108(3))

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

## 5. Bất biến (test vét cạn mở rộng từ 0.2)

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

## 6. Thay đổi chủ ý so với 0.2

- Trên 165 ca eval 0.2:
  - EV-017, EV-157: claim khớp official + verified hết hạn 20 ngày → XANH thành **VÀNG `historical_fraud_report`**.
  - EV-076, EV-088: XÁM thành **VÀNG**.
  - Runner 0.2 không có lookup nên không ca nào thành 5b.
- Do T-39 (không phải do policy): EV-113, EV-114, EV-121 không còn 422.
- `/v1` không lookup: tài khoản thường XÁM ở bot, có thể XANH trên `/web` (D-104(B)).

### 6.1. Contract và consumer (D-108(5))

- `policy_version` → `st-policy-0.3`. Reason code mới: `historical_fraud_report`, `no_known_risk`, `account_lookup_invalid`, `account_lookup_failed`. Additive cho K03/K04 (DRAFT-TV3): `reason_codes` vẫn `list[str]`, OpenAPI không đổi schema. **Không** thêm field mới vào response `/v1`; evidence lịch sử không đưa vào `evidence`/`evidence_summary` (tránh consumer hiểu nhầm là active).
- Kiểm consumer [ĐÃ XÁC MINH đọc code 02/12]:
  - TV2 `discord/src/fraudweave_tv2/contracts.py`: `reason_codes: list[str]`, `ResponseModel` `extra="ignore"`, `verdict` 4 giá trị không đổi → parse được reason mới. `rendering.py:39-42` in thẳng mã reason → người dùng thấy chuỗi `historical_fraud_report` thô. **Tương thích, nhưng TV2 nên map nhãn tiếng Việt** (handoff khi code 0.3).
  - `/v1` chỉ có thể nhận `historical_fraud_report` (không có lookup), nên bot chỉ cần map 1 mã mới.
  - TV1 Guardian không đọc response `transfer-risk` (chỉ dùng chung screening cache) → không ảnh hưởng.
  - Trang `/web` (TV3): thêm copy ở T-42.
- Khi code 0.3: làm đủ 4 bước `contract-pending.md` (CONTRACT_STATUS, decisions, fixtures + test, session-log) và gửi handoff TV1/TV2.

## 7. Bộ eval bổ sung `st-policy-0.3` (thiết kế)

**Định vị:**
- Bộ **bổ sung synthetic, nhãn AI-assisted, không phải held-out benchmark hay đo thực tế**.
- Nhãn viết từ SPEC này trước khi code 0.3. Cases và labels freeze trước khi implement, không tune theo kết quả.
- Baseline 0.2 và 165 ca cũ không bị sửa.

**Mô tả ca** (khai báo, labeler không cần đọc code). Mỗi ca gồm:
- request: STK hoặc QR, mode/scope, claim, `screening_id` (absent/valid kèm context/invalid kèm lý do);
- trạng thái thế giới: evidence (status, nguồn, mốc thời gian tương đối với `expires_at`, retracted?), org/nhóm và tài khoản chính thức/khai báo, holder type từ mock;
- kết quả lookup giả lập: trạng thái T-40 hoặc không thử;
- phiên kiểm thử, kênh `/web` hay `/v1`.

**Ma trận phủ** (≥ 100 ca, mỗi nhóm ≥ 4 ca, ≥ 30% có nhiễu đầu vào như D-027):

| Nhóm | Nội dung |
| --- | --- |
| A | GREEN fallback: lookup ok, không claim, không evidence, real scope |
| B | Lookup lỗi từng trạng thái (`account_invalid` → `account_lookup_invalid`; `timeout`/`quota_exhausted`/`unavailable`/`auth_error` → `account_lookup_failed`; `unsupported_bank`/`disabled` → không reason) → XÁM |
| C | Evidence verified active (QR và nhập tay) với mọi trạng thái lookup → ĐỎ, không reason lookup |
| D | **Biên lịch sử**: `expires_at − 1 s`, `= expires_at`, `+730 ngày − 1 s`, `= +730 ngày`; `mod_confirmed` và `public_warning`; unverified hết hạn |
| E | Tài khoản chính thức + lịch sử → VÀNG; chính thức + active → `registry_conflict`; chính thức + lịch sử + unverified |
| F | `screening_id` lạ, hết hạn, lệch mode, sai dạng + lookup ok + không claim → không XANH |
| G | **Live/synthetic**: synthetic có phiên → synthetic + mock; không phiên → real (bỏ synthetic); synthetic evidence trên STK thật không tính; STK dải synthetic ở real scope + lookup ok → không XANH; screening lệch mode |
| H | QR/nhập tay cùng người nhận; QR tĩnh/động, khác amount/memo; cùng STK khác BIN |
| I | `/v1` và `/web` cùng bằng chứng → cùng cảnh báo; khác nhau chỉ ở 5b và reason lookup |
| J | Claim có nhưng không xác minh được + lookup ok → không XANH |
| K | **Precedence từng cặp luật kề nhau**: 1↔2 (C2 + active), 2↔3, 3↔3b (active + lịch sử), 3b↔4 (official + lịch sử), 4↔5 (official + unverified), 5↔5b (unverified/org unresolved + lookup ok), 5b↔6 |
| L | **Retraction**: retracted active, retracted lịch sử, một evidence retracted + một verified, retracted rồi báo cáo kém tin cậy mới (không hồi sinh) |
| M | **Lookup ok nhưng risk check có tín hiệu**: lookup ok + active / lịch sử / unverified / org unresolved / C3 (demo, có role) / screening invalid → không XANH 5b |
| N | **Claim extraction failure** (§3.2): `screening_id` hợp lệ với context rỗng (chỉ `guild_hash` chưa `/setup`), context chỉ có `soft_signals`, org text không khớp, `claimed_org_id` lạ không text, chỉ role, trường toàn khoảng trắng |

Ngoài schema eval (chỉ chấm 200/422), phủ bằng regression/integration test theo D-104(E): DB lỗi giữa chừng (503, không verdict, kể cả khi lookup đã `ok`), lookup ném ngoại lệ, revive evidence.

**Quy trình nhãn** (D-106(4)): 2 labeler AI độc lập, context mới, không đọc code, không thấy nhãn của nhau, **tuần tự**: Opus trước, Sonnet sau. Đầu vào chỉ gồm SPEC này + mô tả ca. Đầu ra: verdict, action, reasons, luật, độ tin cậy, `spec_gap`. Agent tổng hợp bất đồng và `spec_gap` cho TV3 phân xử, rồi freeze (FREEZE mới, revision riêng).

**Phần mở rộng runner** (lookup, lịch sử, scope, screening state) là code T-41 bước sau, làm **sau** khi nhãn đã freeze.

## 8. Điểm TV3 final approve (đã duyệt toàn bộ 02/12, D-110)

1. Bảng §3 bản 2 (5b rút gọn thành `claim_absent ∧ lookup_ok`, vì `claim_absent` đã gồm `screening_state = absent`).
2. §3.2: `screening_id` hợp lệ cũng chặn 5b (vì Guardian chỉ cấp ID cho tin rủi ro hoặc claim đòi tiền).
3. §3.2 dòng cuối: Guardian lỗi + vào `/web` không `#sid=` được xử lý như vào thẳng.
4. Khung lịch sử tính bằng **730 ngày cố định** (tất định, tránh mơ hồ cuối tháng) thay cho "24 tháng lịch" (TV3 duyệt).
5. Reason lookup chỉ gắn ở XÁM (luật 6).
6. Ma trận eval ≥ 100 ca (14 nhóm A–N).

## 9. Thay đổi so với bản 1

- §2: `screening_invalid` (bool) → `screening_state` (absent/valid/invalid); `lookup_ok` → `lookup_status` (+ chặn dải synthetic ở real scope); `historical_verified` ghi rõ mọi nguồn verified, khung 730 ngày.
- §3: 5b viết lại; luật 6 thêm `account_lookup_invalid`; thêm §3.1 (đối chiếu Q4) và §3.2 (absent vs extraction failure).
- §4: `account_lookup_invalid` thay `account_not_found_by_bank`; copy XANH + disclaimer đã duyệt.
- §5: thêm bất biến 7–8 và bảng boundary test.
- §6.1 mới: contract + kiểm consumer.
- §7: thêm nhóm K–N, mở rộng D, G; nâng ≥ 100 ca.
