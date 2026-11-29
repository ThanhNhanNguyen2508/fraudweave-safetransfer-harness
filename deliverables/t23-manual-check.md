# T-23 — Kiểm tay trang SafeTransfer Check (TV3 chạy và ghi lại)

> Trạng thái (29/11): TV3 xác nhận đã kiểm tra trang trên trình duyệt và các chức năng chính hoạt động đúng; T-23 nghiệm thu (D-068). **Kết quả từng ca bên dưới không được agent ghi** vì chưa có chi tiết; cột "Kết quả" để trống đúng nghĩa [CHƯA KIỂM CHỨNG] cho từng ca cụ thể cho đến khi TV3 điền.

## Chuẩn bị (PowerShell, trong REPO)
1. PostgreSQL local đang chạy, đã `alembic upgrade head`, và nạp seed demo: `uv run python scripts/seed_db.py` (cần `DATABASE_URL`, `FW_HMAC_KEY`).
2. Đặt biến môi trường (không ghi vào file): `FW_WEB_MODE=demo`, `API_KEYS=web:<khoá bất kỳ>`, `DATABASE_URL`, `FW_HMAC_KEY`.
3. Chạy: `uv run uvicorn fraudweave.api.main:app --no-access-log --no-proxy-headers`, mở **`http://localhost:8000/web`** (hoặc `127.0.0.1`; tên máy hay IP LAN bị từ chối vì kiểm `Host`). Lệnh đầy đủ nạp `.env` vào shell: xem README, mục "SafeTransfer Check web page (local demo)".
4. Với trang `live`: tắt server, đổi `FW_WEB_MODE=live`, **dùng cơ sở dữ liệu không nạp seed** (D-049) hoặc chấp nhận rằng ca demo ra Vàng/Xám.

## Ca bắt buộc (PLAN T-23)
| # | Bước | Kỳ vọng | Kết quả |
| --- | --- | --- | --- |
| 1 | Demo: bấm ca mẫu **G2** rồi "Kiểm tra" | Thẻ **Xanh** "Khớp thông tin đã biết"; có khối "dùng dữ liệu mô phỏng"; không có chữ "an toàn" | |
| 2 | Demo: bấm ca mẫu **R3** rồi "Kiểm tra" | Thẻ **Đỏ** "không nên chuyển", lý do "không khớp tài khoản quỹ" | |
| 3 | Demo: ngân hàng VCB, STK `9990000000001`, tổ chức `EVN-demo` | Xanh; tên tổ chức có nhãn "Tổ chức demo"; dòng "Chưa xác minh tên chủ tài khoản qua ngân hàng" | |
| 4 | Live (DB không seed): cùng ca 3 | **Không Xanh**; không có nhãn tổ chức; không có khối "dữ liệu mô phỏng" | |

## Ca bổ sung
| # | Bước | Kỳ vọng | Kết quả |
| --- | --- | --- | --- |
| 5 | Có kết quả, sửa một ô (số tiền, STK...) | Kết quả cũ biến mất ngay; không hiện lại | |
| 6 | Bấm "Kiểm tra" rồi sửa STK ngay trước khi có kết quả (tạm dừng server nếu cần) | Không hiện kết quả của STK cũ | |
| 7 | Dừng server rồi bấm "Kiểm tra" | Thẻ viền **đứt nét** "Không kiểm tra được", **không** có màu Xanh/Xám; không có số liệu verdict | |
| 8 | Một tài khoản chưa có dữ liệu (ví dụ `9990000000008`) | Thẻ **Xám** viền liền "chưa đủ dữ liệu", khác hẳn ca 7 | |
| 9 | Tab "Tải ảnh mã VietQR": ảnh tạo bằng `uv run python scripts/gen_demo_qr.py` | Hiện "Đã đọc: <ngân hàng> <số đã che>", kiểm tra ra kết quả; ô chọn file được xoá | |
| 10 | Tải ảnh không phải QR / file > 5 MB / file không phải PNG, JPEG | Thông báo rõ, không crash | |
| 11 | Bấm "Kiểm tra" > 20 lần trong 1 phút | Thẻ "Không kiểm tra được", "Bạn thao tác hơi nhanh", có số giây chờ | |
| 12 | Gõ vào ô tổ chức "evn" | Gợi ý "EVN-demo (demo)" ở demo; ở live **không có** gợi ý demo | |
| 13 | Điện thoại hoặc cửa sổ hẹp (≤ 400 px) | Một cột, nút đủ lớn, không cuộn ngang | |
| 14 | Mở DevTools > Network | Không có request tới origin khác; không có header `X-API-Key`; không có cookie | |
| 15 | `FW_WEB_MODE` bỏ trống rồi mở `/web` | 404 | |
| 16 | Với `demo`: mở bằng địa chỉ IP LAN hoặc tên máy (không phải localhost) | Bị từ chối (403), không thấy trang | |
| 17 | Gửi body JSON > 16 KiB tới `/web/api/check` (PowerShell: `Invoke-WebRequest` với 20 KB) | 413, không bao giờ có verdict | |

Ghi lại: ngày, máy, trình duyệt, người chạy, ảnh chụp màn hình G2 và R3.
