# T-34-C: import registry thật và checklist demo/nghiệm thu

> Ngày 01/12/2026, phiên 22. Áp dụng D-073, D-074. TV3 tự chạy toàn bộ. Agent không chạy được vì cần `FW_HMAC_KEY` thật, DB demo và trình duyệt.
> Tài liệu này không chứa STK thật. Các ca dùng `record_id` và ảnh QR trong `Data_staging\FraudWeave_T34_Dataset_v1.1_Handoff\qr_fixtures\`. Ảnh này do nhóm tự sinh để kiểm thử, **không phải QR gốc của tổ chức**, không dùng để chuyển tiền.
> Ghi kết quả thật vào cột "Kết quả". Ca nào chưa chạy thì giữ [CHƯA KIỂM CHỨNG].
> **Kết quả 01/12 (TV3):** D1–D9 đúng ở demo mode. Bước import ở mục 1 đã chạy (suy ra từ D1/D1b/D1c/D3 ra Xanh), nhưng output của từng lệnh chưa ghi lại. D10 (live) chưa xác nhận.

## 0. Trạng thái trước bước này

- T-34-A1 và T-34-A3: TV3 báo ngày 01/12 rằng test dataset (gồm test PostgreSQL) và full regression trên Postgres đều pass. Số liệu chi tiết chưa ghi lại [TV3 báo, agent chưa thấy output].
- Approval: `Data_staging\approvals\T34_v1.1_approval_2026-12-01.json`, gồm 62 record và 32 ngoại lệ nguồn.
- Plan offline: 40 org, 62 tài khoản, 0 cảnh báo closed-world.

## 1. Import vào DB demo

Chạy trên DB demo/dev, **không phải** DB `_test`. Nạp `.env` vào shell như README hướng dẫn (agent không đọc `.env`). `FW_HMAC_KEY` phải trùng key mà API dùng.

```powershell
$env:FW_DATASET_STAGING = "C:\Users\Dell\Downloads\MomoTechDay\Implements\Data_staging\FraudWeave_T34_Dataset_v1.1_Handoff"
$approval = "C:\Users\Dell\Downloads\MomoTechDay\Implements\Data_staging\approvals\T34_v1.1_approval_2026-12-01.json"
uv run alembic upgrade head
uv run python scripts/seed_db.py
uv run python scripts/dataset_validate.py --approval $approval --check-db   # mong đợi: eligible 62, 0 ISSUE, database: 0 collision
uv run python scripts/dataset_import.py --approval $approval                # dry run: orgs created=40, accounts created=62
uv run python scripts/dataset_import.py --approval $approval --apply        # APPLIED: 40 / 62
uv run python scripts/dataset_import.py --approval $approval --apply        # chạy lại: created=0, unchanged=40 / 62
```

| Bước | Mong đợi | Kết quả |
| --- | --- | --- |
| `dataset_validate --check-db` | eligible 62; 0 ISSUE; 0 collision; số dòng evidence (chỉ ghi lại) | [CHƯA KIỂM CHỨNG] |
| Dry run | DRY RUN: orgs created=40, accounts created=62; DB không đổi | [CHƯA KIỂM CHỨNG] |
| `--apply` | APPLIED 40 org / 62 tài khoản | [CHƯA KIỂM CHỨNG] |
| `--apply` lần 2 | created 0; unchanged 40 org / 62 tài khoản | [CHƯA KIỂM CHỨNG] |

Nếu gặp `CONFLICT` thì DB không bị ghi gì. Dừng lại, ghi nguyên văn thông báo, báo agent.

## 2. Chạy trang Check

```powershell
$env:FW_WEB_MODE = "demo"
uv run uvicorn fraudweave.api.main:app --no-access-log --no-proxy-headers   # mở http://localhost:8000/web
```

Lưu ý:
- Claim phải khớp **chính xác** tên hoặc alias sau khi chuẩn hoá (bỏ dấu, chữ thường), không khớp mờ.
- Ô "Tổ chức" có gợi ý tự động: với 3 org seed + 40 org thật, gợi ý giới hạn 50 kết quả.

## 3. Các ca demo/nghiệm thu (policy `st-policy-0.2`)

| # | Kịch bản | Đầu vào | Claim (ô Tổ chức) | Mong đợi | Kết quả |
| --- | --- | --- | --- | --- | --- |
| D1 | Ủng hộ Quỹ Hy vọng, tài khoản đã duyệt | Upload `T34-065.png` | Quỹ Hy vọng | **Xanh**, `matches_official_account` | PASS (TV3, 01/12, demo mode) |
| D1b | Quỹ Tấm lòng Việt, tài khoản chung | Upload `T34-070.png` | Quỹ Tấm lòng Việt | **Xanh** | PASS (TV3, 01/12, demo mode) |
| D1c | Hội Chữ thập đỏ TP.HCM | Upload `T34-073.png` | Hội Chữ thập đỏ TP.HCM | **Xanh** | PASS (TV3, 01/12, demo mode) |
| D1d | Tài khoản chiến dịch được duyệt (restricted) | Upload `T34-069.png` | Quỹ Hy vọng | **Xanh**. Limitation: MVP chỉ xác minh danh tính, không xác minh mục đích (D-073(5)) | PASS (TV3, 01/12, demo mode) |
| D2 | Mạo danh quỹ bằng tài khoản cá nhân (synthetic) | Nhập tay MB `9990000000002` | Quỹ Hy vọng | **Đỏ**, có C2 (closed-world) và C3 (mock `personal`, chỉ là demo) | PASS (TV3, 01/12, demo mode) |
| D2b | Mạo danh trường bằng tài khoản lạ (synthetic) | Nhập tay VCB `9990000000099` | RMIT Việt Nam | **Đỏ**, C2 | PASS (TV3, 01/12, demo mode) |
| D3 | Học phí RMIT, tài khoản đã duyệt | Upload `T34-054.png` | RMIT Việt Nam | **Xanh** | PASS (TV3, 01/12, demo mode) |
| D4 | Tài khoản đã duyệt nhưng không có claim | Upload `T34-065.png` | (để trống) | **Xám**, `no_data` (Xanh cần có claim) | PASS (TV3, 01/12, demo mode) |
| D5 | Org chưa vào registry (Hội Chữ thập đỏ Việt Nam: STK 4 số, không import) | Nhập tay VCB `9990000000099` | Hội Chữ thập đỏ Việt Nam | **Vàng**, `org_not_in_registry` | PASS (TV3, 01/12, demo mode) |
| D6 | Chiến dịch đã đóng (T34-053, excluded) | Upload `T34-053.png` | Quỹ Vì người nghèo xã Đông Tiên Hưng | **Vàng**, `org_not_in_registry` (org không được import) | PASS (TV3, 01/12, demo mode) |
| D7 | BIN chưa hỗ trợ (HDBank) | Upload `T34-040.png` | Điện lực Tây Ninh | Lỗi `unknown_bank`, **không có verdict**; trang báo không kiểm tra được ngân hàng này | PASS (TV3, 01/12, demo mode) |
| D8 | STK sai định dạng (4 số) | Upload `T34-072.png` | (tuỳ) | Lỗi `invalid_recipient`, không có verdict | PASS (TV3, 01/12, demo mode) |
| D9 | Golden synthetic không đổi | Ca mẫu G2 / R3 trên trang | như T-23 | G2 **Xanh**, R3 **Đỏ** | PASS (TV3, 01/12, demo mode) |
| D10 | Live mode | Khởi động lại với `FW_WEB_MODE=live`, chạy lại D1 rồi D2b | như D1 / D2b | D1 **Xanh**, D2b **Đỏ C2**: org thật dùng ở cả live (D-073(7)). Claim "EVN demo" không resolve được | [CHƯA KIỂM CHỨNG]: TV3 báo "D1–D10 đúng với demo mode"; chưa rõ đã chạy với `FW_WEB_MODE=live` chưa |

## 4. Limitation phải nói khi demo

1. **Closed-world (D-073(6), (7)).** Org thật đã kích hoạt thì mọi tài khoản không có trong registry ra Đỏ C2, kể cả tài khoản hợp lệ mà dataset chưa có. Điều này áp cho cả demo và live nếu dùng chung DB; code không tự giới hạn vào demo. Không phản ánh độ chính xác production.
2. **Chỉ xác minh danh tính người nhận**, không xác minh mục đích hay phạm vi chiến dịch. Tài khoản restricted được duyệt (chiến dịch, địa phương, đấu giá, dự phòng) cũng ra Xanh.
3. **Nguồn mirror.** 31 tài khoản BHXH lấy từ bản sao trên thuvienphapluat, T34-069 từ partner. TV3 chấp nhận ngoại lệ nguồn, nhưng chưa đối chiếu lại nguồn gốc. Không có tra cứu ngân hàng thật; QR do nhóm tự sinh.
4. **BIN chưa hỗ trợ.** 9 tài khoản (8 BIN) bị từ chối 422, không có verdict. Chưa mở rộng bảng BIN (D-042).
5. **Độ phủ.** 40 org được kích hoạt từ 46 profile, không đạt mục tiêu 50 org ban đầu. 26 profile là đơn vị BHXH cấp cơ sở, không phải 26 pháp nhân độc lập.
6. **Name Inquiry Mock là mô phỏng.** C3 trong D2 chỉ có ở demo.

## 5. Sau khi chạy xong

- Điền cột "Kết quả", báo agent để ghi nghiệm thu T-34-C.
- Còn lại của T-34-C: handoff TV1/TV2 về registry thật và closed-world (claim từ tin nhắn phải khớp alias; copy UI cho Đỏ C2 khi org thật). Sau đó đến T-36 (demo script).
