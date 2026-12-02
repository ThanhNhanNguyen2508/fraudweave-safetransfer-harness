# T-34-C: import registry thật và checklist demo/nghiệm thu

> Ngày 01/12/2026, phiên 22. Áp dụng D-073, D-074. TV3 tự chạy toàn bộ. Agent không chạy được vì cần `FW_HMAC_KEY` thật, DB demo và trình duyệt.
> Tài liệu này không chứa STK thật. Các ca dùng `record_id` và ảnh QR trong `Data_staging\FraudWeave_T34_Dataset_v1.1_Handoff\qr_fixtures\`. Ảnh này do nhóm tự sinh để kiểm thử, **không phải QR gốc của tổ chức**, không dùng để chuyển tiền.
> **Cập nhật 02/12 (T-39, D-107):** mọi lần import/re-import từ nay dùng `Data_staging\approvals\T34_v1.1_approval_cumulative_2026-12-02.json` (62 record của approval 01/12 + 5 record `dien_luc_tay_ninh`, `approved_at` 2026-12-01). Không chạy riêng file bổ sung: importer báo CONFLICT vì `verified_at` của org khác. Kỳ vọng hiện tại: 40 org / 67 tài khoản unchanged, `created=0`. Lệnh ở mục 1 giữ nguyên, chỉ đổi đường dẫn `$approval`.
> Ghi kết quả thật vào cột "Kết quả". Ca nào chưa chạy thì giữ [CHƯA KIỂM CHỨNG].
> **Kết quả cuối 01/12 (TV3 báo, nghiệm thu D-092):** A0 9 pass; A1–A3 import đã áp dụng và idempotent (40 org / 62 tài khoản, `created=0`); D1–D9 PASS (demo); D10 PASS 5 bước (live). Chi tiết ở mục 7.
> Kết quả trước đó (01/12 sớm): D1–D9 đúng ở demo mode. Bước import ở mục 1 đã chạy (suy ra từ D1/D1b/D1c/D3 ra Xanh), nhưng output của từng lệnh chưa ghi lại. D10 (live) chưa xác nhận.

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
| D10 | Live mode | Khởi động lại với `FW_WEB_MODE=live`, chạy lại D1 rồi D2b | như D1 / D2b | D1 **Xanh**, D2b **Đỏ C2**: org thật dùng ở cả live (D-073(7)). Claim "EVN demo" không resolve được | PASS 5 bước (TV3 báo 01/12, live), gồm cách ly G2 synthetic |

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

## 6. Phần còn thiếu của T-34-C và cách chạy D10 live (phiên 24)

Còn hai tiêu chí chưa có bằng chứng; **agent không chạy được** (cần `FW_HMAC_KEY` thật, DB demo, trình duyệt). Không có code nào cần viết thêm: Postgres test của importer đã phủ Xanh / Đỏ C2 ở cả demo và live (`tests/unit/test_dataset_importer.py`, tham số `mode`), D10 là kiểm tay trên trang thật.

**A0. Test dữ liệu thật bị skip (ghi nhận 01/12).** `tests/unit/test_dataset_validate_script.py:140` skip khi chưa có `FW_DATASET_STAGING`; đây là 1 trong 4 skip của full regression T-26 (2073 pass). Đặt biến như mục 1 rồi chạy `uv run pytest tests/unit/test_dataset_validate_script.py -q`; mong đợi test đó chạy và pass (số đếm, không in dữ liệu). Ghi kết quả vào mục A.

**A. Output import (mục 1).** Chạy lại đúng 6 lệnh, riêng bước `--apply` lần 2 là an toàn (idempotent). Dán nguyên văn output (chỉ có số đếm và `record_id`, không STK) vào cột "Kết quả" mục 1. Nếu DB đã import rồi: chỉ cần `dataset_validate --check-db`, dry run và `--apply` lần 2 (mong đợi `created=0, unchanged=40 / 62`).

**B. D10 live.** Dùng cùng DB và cùng `FW_HMAC_KEY` với bước import.

```powershell
# dừng uvicorn demo (Ctrl+C), rồi:
$env:FW_WEB_MODE = "live"
uv run uvicorn fraudweave.api.main:app --no-access-log --no-proxy-headers   # http://localhost:8000/web
```

| Bước | Đầu vào | Claim | Mong đợi ở live |
| --- | --- | --- | --- |
| 1 | Kiểm trang hiển thị chế độ live (không còn nhãn demo) | | ghi lại nhãn nhìn thấy |
| 2 | Upload `T34-065.png` (D1) | Quỹ Hy vọng | **Xanh**, `matches_official_account`; không có `demo_data_used` |
| 3 | Nhập tay VCB `9990000000099` (D2b) | RMIT Việt Nam | **Đỏ**, C2 (org thật dùng ở live, D-073(7)); không có C3 (mock chỉ ở demo) |
| 4 | Ca mẫu G2 trên trang (D9) | claim synthetic | **không Xanh** (org/nhóm synthetic không tồn tại ở live, T-22a) |
| 5 | Upload `T34-065.png` | `EVN-demo` | **Vàng**, `org_not_in_registry` (claim synthetic không resolve ở live) |

Ghi vào cột "Kết quả" của dòng D10 (mục 3): PASS/FAIL từng bước, nhãn trang ở bước 1, ngày giờ. Bước 3 không có C3 và bước 4 không Xanh là điểm khác với demo; nếu khác mong đợi, dừng và báo nguyên văn (có thể là lỗi cách ly live, ưu tiên cao).

Sau khi TV3 báo A và B: agent ghi D-092 (nghiệm thu T-34-C), chuyển T-34-C sang `done`, mở T-36(a).

## 7. Kết quả nghiệm thu T-34-C (TV3 báo 01/12, agent ghi lại)

| Mục | Kết quả [TV3 báo] |
| --- | --- |
| A0 `test_dataset_validate_script.py` với `FW_DATASET_STAGING` | 9 passed, 0 failed, 0 skipped, 10,91 s |
| A1 `dataset_validate --approval --check-db` | dataset 1.1-handoff; eligible 62; approved 62; QR image mismatch 0; source exceptions 32; **DB check: 102 collision (40 org + 62 tài khoản), 0 evidence row** |
| A2 `dataset_import` dry run | DRY RUN (rolled back): orgs created=0 unchanged=40; accounts created=0 unchanged=62; evidence rows on imported accounts=0 |
| A3 `dataset_import --apply` | APPLIED: orgs created=0 unchanged=40; accounts created=0 unchanged=62; evidence=0 (**idempotency đã chứng minh trên DB demo**) |
| D1–D9 (demo) | PASS toàn bộ |
| D10 (live) | PASS cả 5 bước, gồm cách ly G2 synthetic |

**Audit "102 collision" [ĐÃ XÁC MINH bằng đọc code `validate.py:386-410` + test `test_dataset_validate_script.py:84`]:** đây là hành vi **thiết kế**, không phải defect. `--check-db` là cổng **trước import** (T-34-A1): mọi org_id đã có trong DB ngoài handoff, và mọi `recipient_key` của dataset đã nằm trong `org_official_accounts`/`group_fund_accounts`, đều bị báo là collision để import không ghi đè lặng lẽ. Sau import, đúng 40 org (org_id đã tồn tại) + 62 tài khoản (key đã tồn tại) = **102** va chạm, khớp chính xác số importer báo `unchanged`; 0 evidence row cũng khớp. Hệ quả: chạy `--check-db` **sau** import luôn exit 1; con số 102 là bằng chứng nhất quán (DB chứa đúng dataset), không phải lỗi. Mong đợi "0 collision" ở mục 1 chỉ đúng **trước** import lần đầu; sau import dùng dry run/`--apply` (báo `unchanged`) để kiểm. Không sửa code. Cải tiến tuỳ chọn, **không làm** (ngoài scope): cờ `--post-import` coi "đã tồn tại và giống hệt" là OK.

Còn lại sau T-34-C: gửi handoff registry cho TV1/TV2 (đã cập nhật), T-36.
