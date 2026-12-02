# Handoff TV2: reason code mới và `policy_version` `st-policy-0.3` (T-41)

> Từ TV3, 02/12/2026. Nguồn: REPO `safetransfer/`, commit `e707c35873e337260c7ebd50b0b25d79bfe8fad4` (T-41 đã nghiệm thu, D-112). Chỉ đọc nội dung này trong 3 phút.

## Tóm tắt
- `policy_version` đổi từ `st-policy-0.2` sang `st-policy-0.3`. **OpenAPI và schema response không đổi** (`reason_codes` vẫn là `list[str]`, không thêm field).
- Có 4 reason code mới, thêm vào cuối (additive). Bot hiện in mã thô ở `discord/.../rendering.py:39-42` [ĐÃ XÁC MINH khi audit 02/12], nên **cần map mã sang nhãn tiếng Việt**, không in mã thô.
- `/v1/transfer-risk` **không gọi tra tên chủ tài khoản**, nên chỉ có thể nhận thêm `historical_fraud_report` (Vàng). `no_known_risk`, `account_lookup_*` chỉ xuất hiện ở trang `/web` sau T-42.

## Reason code mới
| Mã | Verdict | Khi nào | Copy tiếng Việt (từ `common/reasons.py`) |
| --- | --- | --- | --- |
| `historical_fraud_report` | Vàng | Tài khoản từng có cảnh báo **đã xác minh**, hết hạn dưới 730 ngày trước. Có thể kèm `matches_official_account` / `matches_declared_account` | "Tài khoản này từng xuất hiện trong cảnh báo đã được xác minh của cơ quan chức năng hoặc moderator (đã quá thời hạn theo dõi). Hãy xác minh trực tiếp trước khi chuyển." |
| `no_known_risk` | Xanh | Chỉ `/web`: không có claim, tra tên thành công, không có cảnh báo | "Chưa phát hiện dấu hiệu lừa đảo. Không tìm thấy cảnh báo trong các nguồn dữ liệu đã kiểm tra." Nhãn: "Xanh: chưa phát hiện dấu hiệu lừa đảo" |
| `account_lookup_invalid` | Xám | Chỉ `/web`: ngân hàng không xác nhận được tài khoản | "Không xác nhận được thông tin tài khoản. Vui lòng kiểm tra lại số tài khoản và ngân hàng." |
| `account_lookup_failed` | Xám | Chỉ `/web`: tra tên lỗi (timeout, hết quota, không khả dụng, lỗi xác thực) | "Không tra được tên chủ tài khoản lúc này." |

## Thay đổi hành vi bạn có thể thấy
- `screening_expired` giờ được thêm vào **mọi** verdict khi `screening_id` không dùng được, kể cả Đỏ (trước đây Đỏ không có). Copy: "Phiên kiểm tra tin nhắn đã hết hạn nên không được dùng cho lần kiểm tra này."
- Verdict Đỏ vẫn không có reason code trong bảng; lý do nằm ở `contradictions[]`.
- Mọi Xanh phải hiển thị disclaimer: "Kết quả không đảm bảo giao dịch an toàn tuyệt đối. Vui lòng kiểm tra người nhận trước khi chuyển tiền." Không dùng chữ "an toàn" cho nhãn Xanh.
- Một tài khoản có cảnh báo đã hết hạn nay ra **Vàng** thay vì Xanh/Xám; `screening_id` không hợp lệ gửi qua `/v1` trả 200 Xám, không còn 422.

## Việc bạn cần làm
| Kxx | Việc | Hạn |
| --- | --- | --- |
| K03 | Map 4 mã mới + `screening_expired` sang nhãn Việt; hiển thị disclaimer khi Xanh; không in mã thô | trước G3 (9/12) |
| K03 | Xác nhận UI không phụ thuộc `policy_version` cụ thể | trước G3 |

## Đang là stub / lưu ý
- K03 vẫn `DRAFT-TV3`; thay đổi này additive. Không có marker PENDING mới.
- Lookup tên (Casso) chưa nối vào web (T-42), nên bot chưa thấy `no_known_risk` hay `account_lookup_*`.
