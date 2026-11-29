# Handoff cho TV2: người nhận phải là QR **hoặc** bank + STK, không được cả hai (D-070, 29/11)

## Thay đổi
- **Trước (handoff 27/11 `2026-11-27-tv2-transfer-risk-endpoint-live.md`):** gửi cả `vietqr_payload` lẫn `bank` + `account_no` thì **payload thắng**.
- **Từ D-070:** request có `vietqr_payload` **cùng** `bank` hoặc `account_no` (kể cả chuỗi rỗng) → **HTTP 422**, `error.code = invalid_recipient`, không có verdict. JSON `null` được coi là không gửi.
- Áp dụng cho `POST /v1/transfer-risk`, `POST /v1/evidence` (indicator recipient) và trang `/web/api/check`. `POST /v1/qr/decode` không đổi.

## Vì sao
Payload thắng cho phép kiểm tài khoản trong QR trong khi trường nhập tay (thứ client có thể dùng để chuyển) là tài khoản khác: Xanh cho tài khoản A, tiền đi tới B. Eval T-24 bắt được đúng trường hợp này (ca EV-131).

## TV2 cần làm
- Simulator/bot: sau khi đọc QR, chỉ gửi `{"recipient": {"vietqr_payload": "..."}}`; nhập tay thì chỉ gửi `bank` + `account_no`. Không gửi trường rỗng của dạng còn lại.
- Hiển thị 422 `invalid_recipient` như lỗi nhập liệu ("Không kiểm tra được"), không bao giờ là Xanh.

## Không đổi
- `policy_version` vẫn `st-policy-0.2`; schema OpenAPI không đổi (kiểm tra nằm ở server); 12 golden fixture không đổi.

## Câu hỏi cho TV2 (K03)
- Có luồng nào hiện đang gửi cả hai dạng không? Nếu có, báo trước khi TV3 merge.
