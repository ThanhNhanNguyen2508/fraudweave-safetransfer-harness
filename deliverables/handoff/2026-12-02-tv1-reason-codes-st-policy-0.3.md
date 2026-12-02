# Handoff TV1: `st-policy-0.3` (T-41), thông tin và việc chuẩn bị deploy

> Từ TV3, 02/12/2026. Chỉ đọc nội dung này trong 3 phút. Commit REPO: `e707c35873e337260c7ebd50b0b25d79bfe8fad4` (T-41 đã nghiệm thu, D-112).

## Tóm tắt
- `policy_version` = `st-policy-0.3`. **OpenAPI không đổi**; Guardian không đọc response transfer-risk [ĐÃ XÁC MINH bằng đọc `guardian/`], nên **không có việc bắt buộc** cho code Guardian.
- Thêm migration `0002` (cột nullable `evidence.verified_history_until`). Khi deploy hoặc dựng môi trường mới: `alembic upgrade head` phải chạy tới `0002`.
- Khung lịch sử 730 ngày cố định cho cảnh báo đã xác minh hết hạn; kết quả: Vàng `historical_fraud_report`.

## Ảnh hưởng tới bạn
| Chủ đề | Nội dung |
| --- | --- |
| Reason code mới | `historical_fraud_report`, `no_known_risk`, `account_lookup_invalid`, `account_lookup_failed` (additive, danh sách ở handoff TV2 cùng ngày) |
| `/v1` | Không tra tên chủ tài khoản; chỉ có thể nhận thêm `historical_fraud_report` |
| `screening_id` | Hợp lệ vẫn thắng claim form; không hợp lệ thêm `screening_expired` cho mọi verdict; sai dạng trên `/v1` trả 200 Xám |
| Migration | Backup DB trước khi chạy `0002`; không chạy downgrade khi lỗi |
| Registry | Không đổi: 40 org / 67 tài khoản (TV3 xác minh sau migration trên DB demo, 0 evidence) |
| Deploy (D-109) | Gói deploy cuối vẫn chuẩn bị ở T-35 sau T-41…T-44; `FW_HMAC_KEY` deploy riêng; Casso thật chỉ ở server deploy |

## Việc bạn cần chốt
| Kxx | Câu hỏi | Hạn |
| --- | --- | --- |
| K08/K11 | Xác nhận Guardian không phụ thuộc reason code của transfer-risk | trước G3 |

## Đang là stub
- K07, K11, K08 giữ nguyên PENDING. T-41 không thêm marker mới.
