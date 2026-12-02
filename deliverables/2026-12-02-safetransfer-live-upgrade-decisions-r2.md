# SafeTransfer Live Upgrade — bản sửa đổi 2 sau review của TV3

> 02/12/2026. Bổ sung cho `2026-12-02-safetransfer-live-upgrade-audit.md`; bản này thắng khi hai bản mâu thuẫn. **Chưa sửa code sản phẩm, chưa import, chưa deploy.** Không có STK thô của dataset.
> Nhãn: [ĐÃ XÁC MINH] đọc code/chạy · [GIẢ ĐỊNH] cần TV3 duyệt · [CHƯA KIỂM CHỨNG].

## 1. Những gì TV3 đã quyết (ghi ở D-103)

| Mục | Quyết định |
| --- | --- |
| Baseline | Làm xong T-33 trước trên `st-policy-0.2`. Freeze kết quả, không ghi đè baseline khi đổi policy |
| Bank registry | Hỗ trợ **mọi** ngân hàng có BIN đáng tin cậy, không chỉ 7 ngân hàng của dataset. Snapshot có version, provenance và ngày cập nhật. Không gọi API ngoài khi decode. Tách ba cờ: decode được, `transferSupported`, `lookupSupported`. BVBank = 970454/`VCCB`; BaoViet Bank = 970438/`BVB`. Giữ BIN và key hiện có. Không viết lại parser |
| Account lookup | Casso OAuth + Paykit, chỉ quyền lookup/read. Không dùng Public Starter Key cho production. Cache token theo hạn thật. Không lưu tên lâu dài. Được cache ngắn kết quả `not_found`, **không** cache timeout, lỗi provider hay lỗi xác thực. Có timeout, quota cap, rate limit, chống lạm dụng. Credential chỉ ở backend. Có mock cho test, không giả lập kết quả thật. Được hiển thị đầy đủ STK chính người dùng vừa nhập hoặc quét. Hiển thị tên trên website công khai cần xác nhận điều khoản provider + privacy; trước đó chỉ là implementation-ready / restricted-testing-ready |
| Policy | `st-policy-0.3`. Bỏ bất biến "Xanh cần claim" cho trường hợp lookup tài khoản thường. GREEN fallback đứng sau mọi luật và điều kiện bảo mật. Lookup không ghi đè Đỏ hay Vàng. DB lỗi không ra Xanh. Eval và regression riêng cho 0.3, có báo cáo thay đổi chủ ý so với 0.2 |
| Copy | Xanh: "Chưa phát hiện dấu hiệu lừa đảo." Được dùng disclaimer phủ định "Kết quả không đảm bảo giao dịch an toàn tuyệt đối." Không bao giờ dùng "Tài khoản an toàn" hay "Đã xác nhận không lừa đảo" |
| Dataset | Vẫn 79 candidate, không tra thêm. Không reset TTL. Không tự động nâng `public_warning` lên verified. Không dùng `curated_feed` để lách. F09 ở lại staging. Không commit dữ liệu thô. Pipeline: staging + manifest phê duyệt + import idempotent, giữ provenance, ngày công bố, trạng thái review |
| Taxonomy | Không mở rộng K05; dùng loại có sẵn hoặc `other`. Loại chi tiết lưu ở metadata nếu schema cho phép |
| QR → fraud (8.1) | Bắt buộc. 14 test QR_FRAUD_01..14 (mục 6) |
| Live UI | Production mặc định `FW_WEB_MODE=live`; bỏ banner, nút và nhóm demo ở live. Giữ hạ tầng demo cho test, giữ `/web`, claim và Guardian |
| Bảo mật production | Bắt buộc toàn bộ danh sách ở audit mục I. Không tắt middleware bảo mật để deploy cho dễ |
| Thứ tự | T-33 → T-39 → T-40 → T-41 → T-42 → T-43 → T-44 → T-35. Không đóng T-06d, T-30, T-36 |

## 2. `public_warning` theo trust policy **hiện tại** [ĐÃ XÁC MINH đọc code]

- Status do server gán từ `source`: `public_warning` → **verified** (`ingestion.py::status_for`, D-057). Điều này mâu thuẫn với yêu cầu "không tự động nâng `public_warning` lên verified", nên cần quyết định Q1 (mục 7).
- Evidence chỉ được tính khi `status ∈ {verified}` (live) hoặc `{verified, simulation}` (demo) **và** `expires_at > now`. Bản ghi `retracted` và bản ghi hết hạn **không bao giờ** được tính. Synthetic không tính ở live (`evidence/repository.py`).
- Kết quả theo `st-policy-0.2` với một bản ghi `public_warning` thật trên STK:

| Trạng thái evidence | Không có claim | Claim khớp tài khoản chính thức | Claim có C2/C3/C6 |
| --- | --- | --- | --- |
| verified, còn hạn | **ĐỎ** (luật 3, C5) | **VÀNG** `registry_conflict` (luật 2) | **ĐỎ** (luật 1, kèm C5) |
| verified, **hết hạn** | XÁM `no_data` | XANH `matches_official_account` | ĐỎ (luật 1, không có C5) |
| retracted | như hết hạn | như hết hạn | như hết hạn |
| unverified (`user_report`) còn hạn | VÀNG `unverified_reports` | XANH + `unverified_reports_on_official` | ĐỎ |

Vì vậy với GREEN fallback mới, ô "hết hạn / không có claim" sẽ thành **XANH** nếu lookup thành công. Đây đúng là hành vi TV3 không muốn.

## 3. Historical warning: Evidence Store có giữ được lịch sử không?

[ĐÃ XÁC MINH đọc code]
- **Có giữ dòng:** không có job nào xoá evidence. Dòng hết hạn vẫn nằm trong bảng `evidence` với `status = verified` và `expires_at <= now`. Truy vấn được bằng điều kiện `status = 'verified' AND expires_at <= now AND NOT is_synthetic` (ở live).
- **Lỗ hổng, cần sửa trước khi dùng lịch sử:**
  - Khi có báo cáo mới (kể cả `user_report` ẩn danh) gửi vào một dòng đã hết hạn, `ingestion.py:317–327` **đặt lại toàn bộ dòng**: status thành status của nguồn mới, `source`/`source_url` bị thay, `first_seen = now`, `distinct_reporters = 0`.
  - Hệ quả: một bằng chứng verified đã hết hạn có thể bị "rửa" thành unverified chỉ bằng một báo cáo; sau 30 ngày tài khoản sạch lịch sử.
  - Đây là thay đổi bắt buộc ở T-21 nếu áp dụng historical warning.
- **Schema thiếu** chỗ lưu authority, ngày công bố, trạng thái review, mã vụ việc, loại lừa đảo chi tiết và mốc "đã từng verified". Cần migration `0002`, mà D-073 quy định phải có TV3 duyệt.

**Hai phương án:**

| | H1: chỉ chặn fallback | H2: cảnh báo lịch sử nhất quán (khuyến nghị) |
| --- | --- | --- |
| Luật | Có lịch sử verified hết hạn (không retracted) → **không** áp GREEN fallback; kết quả giữ như 0.2 (thường là XÁM) | Có lịch sử verified hết hạn, không còn evidence active, không claim khớp → **VÀNG** `historical_fraud_report` (luật 5) |
| Phụ thuộc lookup | Không, nhưng Xám không nói với người dùng rằng tài khoản từng bị cảnh báo | Không: cùng một tài khoản cho cùng verdict dù lookup có chạy hay không, và người dùng thấy cảnh báo lịch sử |
| Eval 0.2 đổi | 0 ca | 2 ca chủ ý: EV-076, EV-088 (Xám → Vàng). EV-017 và EV-157 (khớp tài khoản chính thức, có lịch sử hết hạn) giữ Xanh, trừ khi chọn H2-strict |
| Dataset 79 | 39 TK hết hạn (không tính F09) không ảnh hưởng | 39 TK hết hạn ra **VÀNG** "từng có cảnh báo", không gọi là "đang lừa đảo" |

- **H2-strict** thêm: claim khớp tài khoản chính thức nhưng có lịch sử → VÀNG `registry_conflict` (như luật 2). Đổi thêm EV-017 và EV-157. Khuyến nghị **không** dùng, vì tài khoản chính thức đã được TV3 duyệt từng record.
- **Khung thời gian lịch sử:** đề xuất chỉ tính lịch sử trong 24 tháng sau ngày hết hạn, sau đó bỏ qua [GIẢ ĐỊNH, TV3 chọn].
- **Chung cho cả hai phương án:** không tự gia hạn TTL, không kích hoạt lại, không khôi phục `retracted` (retracted không bao giờ tạo cảnh báo lịch sử), không dùng chữ "lừa đảo" khẳng định. Copy gợi ý: "Tài khoản này từng xuất hiện trong cảnh báo của cơ quan chức năng (đã quá thời hạn theo dõi)".

## 4. Decision table đề xuất `st-policy-0.3` (chưa freeze)

Đầu vào mới:
- `lookup_ok`: lookup thành công.
- `historical_verified`: số evidence verified hết hạn, không retracted, trong khung thời gian; theo cùng quy tắc mode như evidence active.
- `claim_absent`: không org, không group, không role.

First-match-wins:

| # | Điều kiện | Verdict | Ghi chú |
| --- | --- | --- | --- |
| 1 | C2/C3/C6 | ĐỎ | Không đổi |
| 2 | Claim xác nhận + evidence verified active | VÀNG `registry_conflict` | Không đổi |
| 3 | Evidence verified active | ĐỎ (C5) | Không đổi; lookup lỗi/timeout/not_found không ảnh hưởng |
| 4 | Claim xác nhận (official/declared) | XANH | Không đổi (H2 thường) |
| 5 | `unverified_reports`, `org_not_in_registry`, **`historical_fraud_report`** (H2) | VÀNG | Thêm reason mới |
| 5b | **Mới:** `lookup_ok` **và** `claim_absent` **và** không `screening_expired` | XANH `no_known_risk` | Fallback; chỉ ở live (provider chỉ bật ở live) |
| 6 | Còn lại | XÁM `no_data` (+ `account_lookup_failed` nếu lookup lỗi) | |

- Lỗi DB vẫn là 503 trước khi vào policy, nên không có verdict, UI hiện "Không kiểm tra được".
- QR hỏng hoặc BIN không hỗ trợ vẫn 422, không có verdict.
- **Đề xuất bảo thủ (Q4, Q5):**
  - Fallback chỉ khi **không có claim nào**. Claim không xác minh được (ví dụ "tôi là công an" mà không có org) giữ XÁM hoặc VÀNG như 0.2, vì lookup không trả `holder_type` nên C3 không bắn được.
  - Fallback bị chặn khi có `screening_expired`, vì ngữ cảnh Discord bị mất có thể đã chứa claim.
- Bất biến mới (test vét cạn mở rộng):
  - XANH ⇔ (luật 4) hoặc (luật 5b).
  - Không bao giờ XANH khi còn evidence verified active hoặc `historical_verified` (H2).
  - `lookup_ok` không đổi verdict của luật 1–5.

## 5. Thay đổi SPEC và contract cần freeze

| Nơi | Thay đổi | Loại |
| --- | --- | --- |
| SPEC §4 | Bảng 0.3 ở trên; nghĩa mới của "0 Xanh sai" (theo version policy, nói rõ fallback chỉ dựa trên dữ liệu đã có) | DRAFT-TV3 (K04) |
| SPEC §3, G3 | Eval 0.3 riêng; báo cáo thay đổi chủ ý; baseline 0.2 giữ nguyên | |
| K03 response (additive, báo TV2) | `name_inquiry.source` thêm `"provider"`; thêm `holder_name` (chỉ khi được phép hiển thị), `lookup_status`; reason `no_known_risk`, `account_lookup_failed`, `historical_fraud_report`; `evidence[]` thêm `authority`, `published_at`, `historical: bool` | DRAFT-TV3 |
| K02 / web | `/web/api/qr` trả thêm `account_no` cho chính người tải ảnh (mở rộng ngoại lệ D-054, đã được TV3 cho phép hiển thị); `/v1/qr/decode` không đổi | DRAFT-TV3 |
| K05 | Không đổi API. Import dataset chạy offline, không qua `POST /v1/evidence` | — |
| DB | Migration `0002`: cột provenance (`authority`, `published_at`, `review_status`, `case_ref`, `scam_detail`, `dataset_id`) + `verified_until_history` để giữ mốc verified khi dòng bị đặt lại | Cần TV3 duyệt (D-073) |
| T-21 | Báo cáo mới vào dòng hết hạn: không xoá mốc verified cũ; báo cáo thấp hơn không hạ lịch sử | Đổi hành vi, có test |
| Bảng ngân hàng | Snapshot `bank_aliases.json` v2: 76 mục từ `api.vietqr.io/v2/banks` (ngày tải, SHA), các cờ `vietqr_decode`, `transfer_supported`, `lookup_supported` | DRAFT-TV3 (K01, K02) |
| `privacy-security.md` | Ngoại lệ chữ "an toàn" trong disclaimer phủ định; tên chủ tài khoản: chỉ hiển thị, không lưu/log/cache dài hạn | Rule HARNESS |

## 6. Task cập nhật (đã ghi vào PLAN ở trạng thái `todo`, chờ các quyết định ở mục 7)

| Task | Phạm vi (sửa đổi) | Tiêu chí nghiệm thu chính |
| --- | --- | --- |
| T-33 | Báo cáo eval cuối `st-policy-0.2` + freeze kết quả | Báo cáo r1 và r2 tách riêng; CP 95%; Postgres TV3 |
| T-39 | Snapshot bảng ngân hàng v2 (76 mục, provenance, 3 cờ), alias không va chạm | BIN duy nhất; BVB ≠ VCCB; key cũ không đổi; N01 parity; QR synthetic của mọi BIN `970…` mới parse được; ví (MoMo, ZaloPay…) theo Q7 |
| T-40 | Provider lookup (Casso/Disabled/Mock), token cache, negative cache ngắn, quota, circuit breaker; K03 additive | Test mock cho mọi status; không log tên/STK; không cache lỗi thành `not_found`; test API thật tách riêng, không báo PASS nếu chưa chạy |
| T-41 | `st-policy-0.3` (mục 4) + historical (Q2, Q3) + T-21 sửa revive + migration `0002` (nếu duyệt) + eval 0.3 (baseline 0.2 snapshot vào `eval_history`) | Bất biến mới; golden mới; báo cáo thay đổi chủ ý so với 0.2 |
| T-42 | Live UI + copy + hiển thị evidence (authority, ngày, URL) | Live không có chữ demo; disclaimer; tên chỉ hiện khi cờ cho phép |
| T-43 | Import F01–F11 (trừ F09) qua staging + approval, `first_seen` = ngày công bố, provenance | Dry-run đủ số; idempotent; không gia hạn; không đè `retracted`; báo số "approved verified" tách khỏi "candidate" |
| **T-44** | **QR-to-Fraud Detection** (8.1 đầy đủ): QR_FRAUD_01..14 trên test DB cô lập, recipient synthetic dải `999100`, provider mock | Đủ 14 test, gồm **QR_FRAUD_12 E2E** (ảnh → decoder → parser → HMAC → Evidence → policy → UI/API). Không PASS nếu chỉ test nhập tay hoặc chỉ engine. Thay cho T-44 "QF01–QF04" của bản audit 1: QF01–04 thành ca con trong QR_FRAUD_02/10 |
| T-35 | Self-hosted readiness (Dockerfile, `compose.prod.yml`, proxy, docs, backup, smoke test) | Không DONE khi teammate chưa deploy |

## 7. Quyết định **chưa** được trả lời (TV3 chưa duyệt, agent không coi là đã duyệt)

| # | Câu hỏi | Khuyến nghị |
| --- | --- | --- |
| Q1 | `public_warning` hiện được server gán **verified** tự động. Cơ chế "không tự nâng" là: (a) chỉ record có **approval từng dòng** của TV3 trong manifest mới được import dưới `public_warning` (manifest chính là bước xác minh), hay (b) đổi `status_for` để `public_warning` thành unverified (khi đó dataset chỉ ra Vàng, không có Đỏ, trái QR_FRAUD_02) | (a) |
| Q2 | Historical warning: H1 hay H2, có H2-strict không | H2, không strict |
| Q3 | Khung thời gian lịch sử (24 tháng sau hết hạn?), TTL cho thông báo công an (giữ 180 ngày từ ngày công bố?) | 24 tháng; giữ 180 ngày |
| Q4 | GREEN fallback chỉ khi **không có claim nào**? | Có |
| Q5 | `screening_expired` chặn fallback? | Có |
| Q6 | **D-066(1)** "Demo Mode là môi trường duy nhất tại cuộc thi" và G2 "chạy ở demo mode": thay bằng "live cho sản phẩm và TechDay, demo chỉ cho dev/test", hay TechDay vẫn demo trên dữ liệu synthetic còn live là bản deploy riêng? | Cần TV3 chọn; ảnh hưởng kịch bản T-36 và G2 |
| Q7 | Snapshot 76 mục có cả **ví và tổ chức không phải ngân hàng** (MoMo 971025, ZaloPay, ViettelMoney, VNPTMoney, CAKE, Ubank, Timo…) và ngân hàng nước ngoài. Đưa tất cả vào bảng decode, hay chỉ ngân hàng `970…` + danh sách chọn lọc? | Tất cả mục có BIN 6 số vào snapshot với cờ; chỉ bật decode cho mục `transferSupported=1` hoặc BIN `970…`; MoMo bật |
| Q8 | Ai đọc điều khoản Casso và ai xác nhận privacy (Nghị định 13/2023 về dữ liệu cá nhân [GIẢ ĐỊNH về luật áp dụng]) để mở hiển thị tên trên web công khai? Trước đó: cờ `FW_LOOKUP_SHOW_NAME=off` ở deploy công khai | TV3 |
| Q9 | Ai tạo Private App Key Casso, gói trả phí nào (miễn phí 500 lượt không hồi)? | TV3 |
| Q10 | Số quota cụ thể: theo khách (đề xuất 5/phút, 30/ngày), toàn trang mỗi ngày, theo client `/v1`. Bot TV2 có được lookup không? | Bot không lookup trong MVP (chỉ `/web`) |
| Q11 | Duyệt migration `0002` (cột provenance + mốc lịch sử)? Không có migration thì không giữ được authority/ngày công bố cho UI, và H2 có lỗ hổng "rửa" lịch sử | Duyệt |
| Q12 | F02 (đã khởi tố, đang điều tra): xếp chung `public_warning` cần approval từng dòng, kèm ghi chú "không kết luận người đứng tên"? | Có |
| Q13 | Import dataset vào môi trường nào và lúc nào: DB demo của TV3 trước (dry-run → apply), production sau khi deploy + duyệt quyền dùng dữ liệu? | Có |
| Q14 | Eval 0.3: ca mới cho lookup/historical cần nhãn độc lập. Dùng lại quy trình 2 labeler AI + TV3 phân xử như T-24? | Có, bộ bổ sung tách riêng, không sửa 165 ca cũ |
| Q15 | Response API của `/v1` (bot TV2) có trả `holder_name` không, hay chỉ trang `/web`? | Chỉ `/web` trong MVP; `/v1` giữ `holder_name_masked` |

## 8. Blocker còn lại

1. Credential Casso + điều khoản + privacy (Q8, Q9): chặn **live lookup thật** và **public deployment**; không chặn implementation với mock.
2. Q1, Q2, Q11: chặn T-41 và T-43.
3. Q6: chặn kịch bản demo/G2 (T-36), không chặn code.
4. Server, domain, teammate: chặn deploy thật (T-35), không chặn chuẩn bị.
5. T-33 phải xong (Postgres của TV3) trước T-41.
6. Từ TV1/TV2 (không đổi): X1, X2, X5, X6, X7 cho E2E Discord (T-30).
