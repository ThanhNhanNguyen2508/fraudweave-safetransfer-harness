# Handoff TV1 + TV2: Org Registry có dữ liệu tổ chức thật (T-34, dataset v1.1)

> TV3 · 01/12/2026 · nhánh `tv3/dataset-registry-import` (từ `main` = `69eaa9e`). Contract và OpenAPI **không đổi**.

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
- K07: `common/contracts.py:109`, `:153`, `safetransfer/claim_providers.py:56`
- K09: `common/contracts.py:270`, `registry/service.py:104`
- K12: `api/web_guard.py:198`

## Limitation (giữ khi demo)
- Org thật được kích hoạt thì tài khoản hợp lệ chưa có trong registry vẫn ra Đỏ C2. Không phản ánh độ chính xác production.
- Không tra cứu ngân hàng thật, không xác minh mục đích hay phạm vi chiến dịch.
- Độ phủ: 40 org (26 là đơn vị BHXH cấp cơ sở), chưa đạt mục tiêu 50 org.
