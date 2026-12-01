# Handoff TV2 (+ TV1 đọc registry) — `PUT /v1/groups/{guild_hash}/trust` và `GET /v1/registry/orgs` (K09) · 2026-11-28

> **Cập nhật 2026-12-01 (D-078, D-079, D-082):** TV3 giữ thay toàn bộ và giới hạn 20 anchor / 10 tài khoản; **từ chối `payment_policy=declared_accounts_only` khi `declared_fund_accounts` rỗng → 400 `bad_request`** (T-22b đã nghiệm thu D-089, nhánh `tv3/group-trust-hardening`; bot nên kiểm trước khi gửi; AT-05 phía TV2 chưa chạy); `none` + rỗng vẫn nhận. `guild_hash`, `member_hash`, `set_by_hash` sẽ sinh bằng helper định danh T-37 (khoá `FW_IDENTITY_HMAC_KEY`, `member_hash` theo guild). Anchor resolution hoãn. TV2 cần: kiểm quyền Administrator, hiện rõ cấu hình sẽ bị thay toàn bộ và xác nhận trước khi ghi. K09 vẫn PENDING.

## Tóm tắt
- TV3 đã làm xong hai endpoint. **Chưa commit** (nhánh `tv3/group-trust-registry-api`) và **T-22 đã nghiệm thu PASS** (TV3, 28/11): PostgreSQL full regression 1392 pass, test tranh chấp khoá mới 1 pass [ĐÃ XÁC MINH].
- **K09 vẫn PENDING**: payload `/setup` dùng bản nháp contract §5.4 làm mặc định tạm; TV3 chưa chốt thay TV2. Bạn xác nhận hoặc đề xuất khác thì TV3 đổi theo.
- Hình dạng request theo §5.4. Phần **TV3 tự thêm** (cần TV2 xem): tiền tố hash `g_` / `m_`, giới hạn kích thước, body trả về của PUT, bọc danh sách `{"orgs": [...]}` của GET.

## `PUT /v1/groups/{guild_hash}/trust`

| Mục | Giá trị |
| --- | --- |
| Header | `X-API-Key` (bắt buộc), `X-Request-Id` (tuỳ chọn, server trả lại) |
| Path | `guild_hash` phải dạng `g_...` (chữ, số, `_`, `-`; tối đa 64 ký tự). **Discord ID thô (toàn chữ số) bị từ chối**: bot phải băm có salt trước khi gửi |
| Body | `anchors[]` (≤ 20): `role`, `member_hash` (`m_...`), `display_name` (≤ 100 ký tự, tuỳ chọn, không ký tự điều khiển); `declared_fund_accounts[]` (≤ 10): `bank`, `account_no`; `payment_policy` = `declared_accounts_only` hoặc `none`; `set_by_hash` (`m_...`) |
| Ngữ nghĩa | **Thay toàn bộ**: mỗi PUT ghi đè anchors và fund accounts của nhóm trong một transaction; gửi lại cùng nội dung cho cùng kết quả (idempotent). Gửi danh sách rỗng để xoá |
| Lưu | Chỉ `recipient_key` + `account_masked` cho tài khoản (số thô không bao giờ nằm trong DB hay response). Cùng một tài khoản viết hai cách chỉ lưu một lần |
| Response 200 | `guild_hash`, `payment_policy`, `anchors[]`, `declared_fund_accounts[]` (`account_masked`, `recipient_key`), `updated_at` |

Lỗi: `401` thiếu/sai key · `403` client **không có quyền ghi group trust** (`error.code = bad_request`, chưa có mã `forbidden`) · `400` body sai, hash sai dạng, trùng anchor, quá giới hạn, **nhóm demo/synthetic không được sửa qua API** · `422` số tài khoản hoặc ngân hàng không dùng được (giống `transfer-risk`) · `429` rate limit (chung bucket 60/phút) · `503` lỗi lưu trữ. Thứ tự: đọc body → key (401) → rate limit (429) → quyền ghi (403) → kiểm tra còn lại.

### Quyền ghi (chống trust poisoning)
Group trust quyết định tài khoản nào được coi là của nhóm; khớp có thể làm verdict **Xanh**. Nên:
- **Mặc định không client nào được ghi.** TV3 cấp quyền cho từng API key qua `FW_GROUP_TRUST_WRITERS` (ví dụ `bot`). Danh tính client lấy từ API key, **không** từ body.
- **TV2 phải kiểm tra người dùng có quyền quản trị server Discord (hoặc vai trò được phép) trước khi bot gọi PUT.** Server chỉ biết "key của bot được ghi", không biết ai bấm `/setup`. Nếu bot không kiểm, bất kỳ thành viên nào cũng đổi được tài khoản quỹ của nhóm.
- **Giới hạn hiện tại:** server không kiểm `set_by_hash` có phải admin của nhóm, và bất kỳ writer nào cũng ghi đè được nhóm đã có (không cần anchor hiện tại duyệt). Đây là câu hỏi mở bên dưới.

## `GET /v1/registry/orgs?q=`
- `q` tuỳ chọn (≤ 100 ký tự): khớp **chứa** trong `org_id`, tên hoặc alias sau chuẩn hoá (không phân biệt hoa thường/dấu). Không có `q` thì trả hết (registry 10 đến 50 tổ chức, tối đa 50). Sắp theo tên.
- **Chỉ dùng cho gợi ý/autocomplete.** Khớp "chứa" lỏng hơn khớp claim của verdict (claim vẫn khớp **chính xác**, D-020): đừng dùng kết quả này để tự suy ra tổ chức của claim.
- Response `{"orgs": [ ... ]}`, mỗi bản ghi theo §5.5: `org_id`, `name`, `aliases`, `domains`, `hotlines`, `official_account_keys` (`rk_...`), `never_asks`, `source_url`, `verified_at`, **thêm `is_synthetic`** (cờ dữ liệu demo). Mọi client có key hợp lệ đều đọc được.
- Hiện registry chỉ có 3 tổ chức **synthetic** (`evn_demo`, `vcb_demo`, `cong_an_demo`); 50 tổ chức thật có `source_url` là việc của G3.

## Câu hỏi cần chốt (họp T-06d, trước 30/11)
1. **K09 (TV2):** payload `/setup` có khớp §5.4 không? Có chấp nhận tiền tố `g_`/`m_` và các giới hạn (20 anchor, 10 tài khoản, `display_name` ≤ 100)?
2. **K09 (TV2):** bot xác minh quyền admin Discord thế nào trước khi PUT? Key riêng cho bot ghi group trust?
3. **K09:** server có nên yêu cầu `set_by_hash` là anchor `admin`/`teacher`/`treasurer` hiện có khi **sửa** một nhóm đã tồn tại (tránh thay quỹ bằng writer bất kỳ)? Đây là đổi nghiệp vụ nên TV3 chưa làm.
4. **K09:** `display_name` của anchor là tên thật của người dùng; có cần lưu không, hay chỉ `member_hash` + vai trò?
5. **K09:** nhóm `declared_accounts_only` mà không khai tài khoản nào thì mọi chuyển khoản đều Đỏ (C2): chấp nhận, hay bắt buộc ≥ 1 tài khoản?
6. **K09/K05:** thêm mã lỗi `forbidden` (403) vào envelope §7?
7. **Demo/live (TV2):** nhóm tạo qua API luôn là dữ liệu thật (`is_synthetic = false`); nhóm demo chỉ nạp từ seed và API từ chối sửa. TV2 cần nhóm demo riêng thì báo TV3 thêm vào seed.

## Chưa kiểm chứng
- Hành vi cần PostgreSQL (upsert, thay toàn bộ, nhóm synthetic bị khoá, tìm kiếm) đã chạy PASS trên PostgreSQL thật [ĐÃ XÁC MINH 28/11, TV3]. Test ép tranh chấp khoá cũng đã pass.
- **`transfer-risk` mode=live vẫn dùng org/nhóm synthetic** làm căn cứ verdict (có từ trước T-22). TV3 quyết tách **T-22a** (trước T-23/T-24): live sẽ bỏ qua org/nhóm synthetic, 12 golden chuyển sang `mode=demo`; **fixture golden sẽ đổi, TV1/TV2 sẽ được báo khi làm**. Blocker cho live deployment tới khi xong. Nhóm tạo qua PUT luôn là dữ liệu thật; chưa có cách tạo nhóm demo qua API.
