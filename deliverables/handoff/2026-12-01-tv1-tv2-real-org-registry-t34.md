# Handoff TV1 + TV2: Org Registry có dữ liệu tổ chức thật (T-34, dataset v1.1)

> TV3 · 01/12/2026 · nhánh `tv3/dataset-registry-import` (từ `main` = `69eaa9e`). Contract và OpenAPI **không đổi**.

## Cập nhật 02/12 (T-39 bank registry v2, D-105, D-107): đọc mục này trước
- **Registry thật: 40 org / 67 tài khoản official** (trước: 62). Thêm 5 tài khoản của org đã có `dien_luc_tay_ninh` mà trước đây BIN chưa hỗ trợ. Không thêm org mới, không đổi hay xoá org/tài khoản cũ. [TV3 báo, Postgres demo: apply 5 mới / 62 unchanged; chạy lại 0 created / 67 unchanged; full 2405 pass]
- Hệ quả: claim `dien_luc_tay_ninh` + một trong 5 tài khoản này giờ ra **Xanh** `matches_official_account`, không còn Đỏ C2 sai.
- **Bảng ngân hàng v2:** 58 ngân hàng được chấp nhận (snapshot VietQR 76 mục; 10 BIN cũ giữ nguyên, `recipient_key` cũ không đổi). 422 `unknown_bank` giờ chỉ cho 18 mục bị từ chối và BIN không có trong snapshot. Cả 9 tài khoản trước đây bị `unknown_bank` (câu K02/K03 bên dưới) giờ đều kiểm được.
- Policy vẫn `st-policy-0.2`, contract và OpenAPI không đổi. Closed-world (Đỏ C2) giữ nguyên.
- Manifest approval dùng cho mọi lần import/re-import từ nay: `T34_v1.1_approval_cumulative_2026-12-02.json` (62 record cũ + 5 record mới). Nằm ngoài Git như dataset (D-073). TV3 giữ tới khi bàn giao cho TV1 trong deployment package (D-109). Không chạy riêng file bổ sung 5 record vì importer sẽ báo CONFLICT có chủ đích.
- **Việc của TV1:**
  - Không cần làm gì để dev: vẫn dùng seed synthetic + `FW_GUARDIAN_MODE=demo` (D-101).
  - **Thay đổi 02/12 (D-109):** TV1 sẽ nhận deployment package đầy đủ để tự tái tạo 40 org / 67 tài khoản và tự deploy: dataset staging T-34 v1.1, manifest gộp ở trên, dataset thật duyệt sau T-43, QR TestKit, secret deployment (HMAC, DB, API key, `FW_IDENTITY_HMAC_KEY`, Casso). Dataset, manifest, secret đi qua kênh bảo mật riêng, không Git/chat. Gói final đóng ở T-35 sau T-41…T-44; danh sách và cách dùng ở bootstrap guide TV1 §7.
  - Khi trỏ Guardian vào DB demo của TV3 với `FW_GUARDIAN_REGISTRY=db`, thấy 40 org / 67 tài khoản. Guardian không được cache số tài khoản cũ.
  - K07 không đổi: claim phải khớp chính xác tên/alias sau chuẩn hoá.
  - Sắp tới (`st-policy-0.3`, T-41, chưa duyệt): có thể thêm reason code mới (`historical_fraud_report`, `no_known_risk`). TV3 sẽ gửi handoff riêng khi chốt. `/v1` không tra tên chủ tài khoản, nên bot/Guardian không nhận Xanh `no_known_risk`.

## Trạng thái (cập nhật cuối 01/12, T-34-C nghiệm thu D-092)
- Registry thật đã nạp vào DB demo của TV3 và **kiểm tay xong** [TV3 báo]: import idempotent (40 org / 62 tài khoản, chạy lại `created=0`), demo D1–D9 PASS, **live D10 PASS 5 bước** (org thật dùng ở cả live; org/nhóm/holder synthetic không tồn tại ở live, G2 synthetic không ra Xanh ở live).
- Chưa kiểm chứng chéo: TV1/TV2 chưa gọi thử registry thật **[CHƯA KIỂM CHỨNG]**. Handoff này TV3 tự gửi.

## Tóm tắt
- Registry giờ có thêm **40 tổ chức thật** với **62 tài khoản official** do TV3 duyệt (D-074). Nguồn là dataset v1.1, nạp bằng importer T-34-A3.
- Các org thật có `is_synthetic=false`, nên dùng được ở **cả `mode=demo` và `mode=live`**. Seed synthetic (EVN-demo, VCB-demo, Công an-demo) giữ nguyên, chỉ dùng ở demo.
- Policy vẫn là `st-policy-0.2` (K04 v2). Đi kèm là giả định **closed-world**: claim một org đã kích hoạt mà tài khoản không có trong registry thì ra **Đỏ C2**.

## Endpoint / API (không đổi)
- `POST /v1/transfer-risk`: header `X-API-Key`; response có `X-Request-Id`.
- `GET /v1/registry/orgs?q=`: model `RegistryOrg` (K05/K09 handoff 28/11). Response chỉ có `official_account_keys` (HMAC), không có STK.
- Lỗi:
  - BIN ngoài 10 ngân hàng hỗ trợ → 422 `unknown_bank`.
  - STK sai định dạng → 422 `invalid_recipient`.
  - Gửi cả QR lẫn bank/STK → 422 `invalid_recipient` (D-070).
  - Mọi lỗi 422 đều **không có verdict**.

## Hành vi với org thật (TV3 đã kiểm trên trang Check, demo mode, 01/12)
| Tình huống | Verdict | Mã |
| --- | --- | --- |
| Claim khớp tên/alias org thật + tài khoản official đã duyệt | Xanh | `matches_official_account` |
| Claim org thật + tài khoản khác (kể cả tài khoản hợp lệ dataset chưa có) | **Đỏ** | C2 `payee_not_official_account` |
| Tài khoản official nhưng không có claim | Xám | `no_data` |
| Claim tổ chức không có trong registry | Vàng | `org_not_in_registry` |
| BIN chưa hỗ trợ / STK sai | 422 | `unknown_bank` / `invalid_recipient` |

Lưu ý:
- Copy Xanh có dạng "Khớp tài khoản chính thức của {org} (nguồn: …)". Nguồn hiển thị là `source_url` đại diện của org. Với 31 tài khoản BHXH, đó là bản mirror trên thuvienphapluat.
- Copy C2 có dạng "Tài khoản này không nằm trong danh sách tài khoản chính thức của {org}."

## Ví dụ request (từ fixture synthetic thật)
Org thật dùng **cùng dạng request**, chỉ khác `claimed_org_raw` và tài khoản. Tài liệu này không chép STK thật.
```json
// contracts/fixtures/transfer/g1_official_account_match.json  → green, matches_official_account
{"recipient": {"bank": "VCB", "account_no": "9990000000001"}, "amount_band": "1m_10m",
 "claim_context": {"claimed_org_raw": "EVN-demo", "source": "user_declared"}, "mode": "demo"}
// contracts/fixtures/transfer/a2_claimed_org_not_in_registry.json → amber, org_not_in_registry
{"recipient": {"bank": "VCB", "account_no": "9990000000007"}, "amount_band": "1m_10m",
 "claim_context": {"claimed_org_raw": "Quy ABC", "source": "user_declared"}, "mode": "demo"}
```

## Fixtures dùng làm mock
- `contracts/fixtures/transfer/*.json`: 12 golden, không đổi.
- Không có fixture nào cho org thật, và cố ý không đưa STK thật vào Git. Khi cần thử với org thật, dùng `GET /v1/registry/orgs?q=` để lấy tên và alias, rồi gọi API trên DB demo của TV3.

## Chạy local
```powershell
uv run alembic upgrade head; uv run python scripts/seed_db.py
# import org thật: chỉ TV3 (cần staging + approval + FW_HMAC_KEY thật), xem deliverables/2026-12-01-t34c-import-and-demo-checklist.md
uv run uvicorn fraudweave.api.main:app --no-access-log --no-proxy-headers
```

## Việc bạn cần chốt
| Kxx | Ai | Câu hỏi | Hạn |
| --- | --- | --- | --- |
| K04 | TV1 + TV2 | Chấp nhận closed-world của v0.2 cho org thật ở demo (claim org thật + tài khoản lạ → Đỏ C2)? v0.3 (`org_accounts_unconfirmed` → Vàng) đã **hoãn** (D-073) | T-06d, trước G3 9/12 |
| K07 | TV1 | Claim trích từ tin nhắn phải khớp **chính xác** tên/alias sau chuẩn hoá (không khớp mờ). Guardian có map về `org_id`/alias của registry, hoặc gửi `claimed_org_raw` đúng chữ gốc? | T-06d |
| K03 | TV2 | UI có cần câu riêng cho Đỏ C2 với org thật (ví dụ "không nằm trong danh sách tài khoản đã xác minh của tổ chức") và có nêu limitation "chỉ xác minh danh tính người nhận, không xác minh mục đích" không? | trước T-36 |
| K02/K03 | TV2 | Bot/simulator hiển thị 422 `unknown_bank` (9 tài khoản BIN chưa hỗ trợ) là "Không kiểm tra được", không phải Xanh/Đỏ? | trước T-36 |
| K12 | TV2 | DB demo dùng chung cho bot và trang Check? Closed-world áp cho mọi client dùng DB đó, cả `mode=live` | K12 |

## Đang là stub (không đổi trong T-34)
- K06: `common/contracts.py:226`, `evidence/ingestion.py:141`
- K07: `common/contracts.py:109`, `:153`, `safetransfer/claim_providers.py:67` (số dòng sau T-26, N2 đã vào cache nội bộ; phía ghi vẫn T-31)
- K09: `common/contracts.py:270`, `registry/service.py:104`
- K12: `api/web_guard.py:198`

## Limitation (giữ khi demo)
- Org thật được kích hoạt thì tài khoản hợp lệ chưa có trong registry vẫn ra Đỏ C2. Không phản ánh độ chính xác production.
- Không tra cứu ngân hàng thật, không xác minh mục đích hay phạm vi chiến dịch.
- Độ phủ: 40 org (26 là đơn vị BHXH cấp cơ sở), chưa đạt mục tiêu 50 org.
