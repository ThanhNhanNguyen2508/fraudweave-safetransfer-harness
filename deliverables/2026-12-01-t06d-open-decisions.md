# T-06d — Câu hỏi còn mở (sau quyết định TV3 01/12)

> Cập nhật 2026-12-01 sau D-077…D-083. Bản đầu (cùng ngày) có mục A "TV3 tự quyết" A1–A12: **TV3 đã trả lời hết**, xem bảng tra cứu ở cuối. File này chỉ giữ câu **chưa chốt**.
> Ưu tiên theo phụ thuộc Gate G2 (5/12): **P0** chặn E2E G2 · **P1** cần trước E2E thật · **P2** có thể sau G2.
> "Mặc định đề xuất" là đề xuất của agent [GIẢ ĐỊNH], không phải quyết định. Không ký thay TV1/TV2; không K nào FROZEN.
> Bằng chứng: `deliverables/2026-12-01-tv2-cross-repo-contract-audit.md`.

## A. Phụ thuộc TV1 (Guardian, K07/K08/K11)

| # | P | Câu hỏi | Mặc định đề xuất | Phương án khác | Đánh đổi |
| --- | --- | --- | --- | --- | --- |
| B1 | P0 | Một hay hai backend process; router `/v1/screen` mount trong app TV3 hay service riêng (K11, D-079(4)) | Mount trong app TV3 (contract §3) | Service riêng | Một app: cache in-memory dùng được, một origin cho bot; riêng: cần cache dùng chung, key và TLS riêng |
| B2 | P0 | Schema cuối `ScreeningRequest/Response` và giao diện định danh người gửi | Điểm khởi đầu là bản TV2 đang gửi; `sender_hash` phải tương thích member identity theo D-078(2) | Giữ `s_` riêng | Domain khác thì không đối chiếu được với anchor; anchor resolution đang hoãn (D-079(1)) nên chưa chặn G2 |
| B3 | P0 | Ai sinh `screening_id`, ghi cache qua interface nào, mode của context lấy từ đâu (N2) | Router TV1 gọi hàm ghi cache của TV3 trong cùng process, truyền `ClaimContext` + mode, nhận ID | TV1 tự sinh ID | Một chỗ sinh ID tránh lệch định dạng; vòng đời ID đã chốt (D-081(2)) |
| B4 | P0 | Trường `ClaimContext` cuối | Giữ 6 trường hiện có | Thêm trường | Thêm trường = đổi model `extra=forbid` của TV3 |
| B5 | P1 | Có cần `display_name` thô và text đầy đủ; kích thước tối đa | Text cần; `display_name` chỉ nếu engine dùng; ≤ 4000 ký tự | Bỏ `display_name` | Giảm dữ liệu cá nhân qua API |
| B6 | P1 | Tier → hành động | Theo đề xuất TV2 (0 im lặng, 1 báo mod, 2 trả lời, 3 xoá + trả lời) | TV1 trả `action` | — |
| B7 | P1 | QR/ảnh trong tin nhắn | TV2 decode qua `/v1/qr/decode` khi cần | TV1 tự đọc ảnh | Tốn ngân sách QR của key bot |
| B8 | P1 | Định dạng `evidence_candidate` (chỉ là đề xuất, D-080(3)) | Recipient + `scam_type`, moderator xác nhận mới ghi | — | — |
| B9 | P1 | Engine đọc registry/group/evidence | Qua repository TV3 | Cache nạp lúc khởi động | Repository luôn mới |
| B10 | P1 | Key/quota riêng cho screening (D-079(4)) | Key riêng cho screening, cùng process | Một key | Một key: screening làm cạn 60 req/phút của `transfer-risk` |
| B11 | P1 | `model_version`, latency, timeout | Trả `model_version`; TV2 timeout 5 s | — | — |

## B. Phụ thuộc TV2 (bot, K01/K02/K03/K06/K09/K10)

| # | P | Câu hỏi | Mặc định đề xuất | Phương án khác | Đánh đổi |
| --- | --- | --- | --- | --- | --- |
| C1 | P0 | Dùng helper định danh T-37: import hay vendor; đổi `member_hash(user_id)` → `(guild_id, user_id)`; chạy IH01 trong CI | TV3 khuyến nghị vendor đúng một file `identity.py` + IH01, ghi commit SHA (D-084); không cài package `fraudweave`; bắt buộc pass IH01 | — | Không pass IH01 thì không tích hợp được luồng 2/3 |
| C2 | P0 | Cơ chế nút Banking truyền `screening_id` (D-081(4)) | Fragment `#sid=` | Query, `postMessage` | Fragment không vào log/Referer |
| C3 | P1 | `/report`, `/confirm`, `/setup` chạy với API thật; acceptance quyền admin/moderator | Theo AT-05, AT-06, AT-07 trong freeze proposal | — | Chỉ TV2 chạy được phần Discord |
| C4 | P1 | Cấu hình mode cho `transfer-risk` (mọi hoạt động chốt ở demo, D-077(5)) | Biến môi trường, máy demo đặt `demo` | Cố định `live` như hiện tại | Cố định `live` làm kịch bản synthetic ra Xám/Vàng |
| C5 | P1 | Giữ `/check-qr` trong Discord | Giữ | Bỏ | — |
| C6 | P1 | Quyền moderator = `administrator or manage_messages` | Giữ | Role riêng | — |
| C7 | P1 | UI hiện rõ "cấu hình sẽ bị thay toàn bộ" và xác nhận trước khi ghi (D-082(4)) | Thêm bước xác nhận | — | Hiện TV2 ghi ngay sau lệnh |
| C8 | P2 | Bỏ `max_length=500` ở `message_vi`, không hiện `reason_codes` thô | Đồng ý | — | Tránh Đỏ bị biến thành lỗi schema |
| C9 | P2 | `scam_type` trong modal là ô tự do | Đổi thành select | — | UX |

## C. Quyết định chung

| # | P | Câu hỏi | Mặc định đề xuất | Phương án khác | Đánh đổi |
| --- | --- | --- | --- | --- | --- |
| D1 | P0 | Chi tiết còn lại của K10: phạm vi truy cập khi chưa có Discord Login, cách Web Check hiển thị context nhập vào, fallback chi tiết | Hiển thị org/role được claim, cho sửa tay; ID hết hạn → báo và kiểm thủ công | — | Không được tuyên bố ID ràng buộc người bấm (D-081(3)) |
| D2 | P0 | Môi trường E2E G2 (K12) | Máy demo cục bộ, demo mode, Discord test guild riêng, Postgres docker | Cloud có TLS | Không deploy public trong giai đoạn này |
| D3 | P0 | Ai giữ secret (`FW_HMAC_KEY`, `FW_IDENTITY_HMAC_KEY`, API key, Discord token) | TV3 cấp key; mỗi người giữ `.env` của process mình; khoá định danh chỉ cho bot TV2 (và TV1 nếu cần) | — | — |
| D4 | P1 | Bảng K04 v2 + 4 câu cũ (amount_band, group mismatch hard/soft, phạm vi never_asks, C7–C9) | Duyệt v2 như đang chạy | — | Không chặn G2 |
| D5 | P1 | Kịch bản G2: org nào | Org thật trong registry T-34 + tài khoản synthetic → Đỏ C2, demo mode | Org synthetic EVN-demo | Phải nói limitation closed-world (D-073(6)) |
| D6 | P1 | Duyệt freeze từng K (bảng phê duyệt trong freeze proposal) | Freeze từng K khi đủ owner | — | — |
| D7 | P2 | Mã lỗi `forbidden` (403) | Additive | Giữ `bad_request` | D-079(6): vẫn mở |
| D8 | P2 | Hardening public (body limit `/v1/*`, TLS, proxy) | Trước deploy công khai | — | Không thêm T-38 (D-079(5)) |

## D. Câu đã trả lời (tra cứu)

| Câu cũ | Trả lời | Decision |
| --- | --- | --- |
| A1 thuật toán định danh | HMAC-SHA256, tách domain, `FW_IDENTITY_HMAC_KEY` | D-078 |
| A2 xoay khoá | Không xoay; ổn định suốt vòng đời dữ liệu demo | D-078(3) |
| A3 scope `member_hash` | Theo guild | D-078(2) |
| A4 scope `reporter_hash` | Toàn deployment | D-078(2) |
| A5 grant `mod_confirmed` | Chỉ client được phép | D-080(2) |
| A6 retract | Hoãn API, chỉ thủ tục nội bộ | D-079(3) |
| A7 quỹ rỗng | Từ chối với `declared_accounts_only` | D-082(3) |
| A8 cơ chế K10 | Vòng đời chốt; `#sid=` vẫn là đề xuất | D-081 |
| A9 body limit | Không mở T-38, giữ ghi chú blocker | D-079(5) |
| A10 `forbidden` | Vẫn mở (D7) | D-079(6) |
| A11 `confirmation_id` | Hoãn | D-079(2) |
| A12 `screening_id` trong evidence | Giữ như hiện tại (nhận, không lưu) | — |
| C1 cũ simulator | Không làm, đích là `/web` | D-077(4) |
| D1 cũ kiến trúc | Chuyển thành B1 (PENDING OWNER) | D-079(4) |
| Anchor resolution | Hoãn | D-079(1) |
| D9 cách demo moderation sau N1 | A4: server quyết synthetic theo dải STK, vòng đời trên STK synthetic ngoài seed | D-088 (thay D-087) |
