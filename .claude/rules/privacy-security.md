# Rule: privacy và bảo mật

## Không bao giờ lưu, log hay gửi ra ngoài
- Nội dung tin nhắn (`message.text`), `transfer_memo`.
- STK thô (chỉ dùng trong bộ nhớ để tính key), Discord user/guild ID.
- Số tiền chính xác (chỉ `amount_band`; `qr_amount` chỉ trả về trong response, không lưu).

## Chỉ được lưu
- `recipient_key` (HMAC-SHA256 với `FW_HMAC_KEY`), `account_masked` (4 số cuối), `amount_band`.
- Hash định danh Discord (HMAC-SHA256 với `FW_IDENTITY_HMAC_KEY`, D-078): `guild_hash`, `channel_hash`, `member_hash` (cũng dùng cho `set_by_hash`), `sender_hash` (tương thích member identity), `reporter_hash`. Không phải credential xác thực; `reporter_hash` chỉ dùng cho evidence, không công khai.
- Audit log: `request_id`, `recipient_key`, verdict, reason codes, `policy_version`, latency. Không có định danh thô.

## Secrets
- `FW_HMAC_KEY`, `DATABASE_URL`, `API_KEYS` chỉ nằm trong `REPO/.env` (không commit). `.env.example` chỉ chứa placeholder.
- `FW_IDENTITY_HMAC_KEY` (D-078): khoá riêng, **khác** `FW_HMAC_KEY`; chỉ cấp cho service cần sinh định danh Discord (bot TV2; TV1 nếu tự sinh định danh cần đối chiếu), không cấp cho service chỉ đọc hash (backend TV3 không cần). Không commit, ngẫu nhiên đủ mạnh, ổn định suốt vòng đời dữ liệu demo; xoay chỉ khi có migration hoặc reset dữ liệu có kiểm soát (thay wording "salt rotated per deploy" của contract §8). Test chỉ dùng khoá giả synthetic. Việc bảo đảm hai khoá khác nhau làm **lúc TV3 sinh và cấp khoá** (sinh độc lập, ví dụ `secrets.token_hex(32)` hai lần), không bắt service sinh định danh giữ `FW_HMAC_KEY` để so (D-084).
- Agent **không đọc, không in** `.env` hay giá trị secret ra log, chat, test output hay file khác. Test dùng key giả trong fixture/conftest.
- `.env.example` (và `.sample` / `.template` / `.dist`) là template **không chứa secret**: agent được tạo, sửa, đọc. Hook toàn cục `gsd-secret-read-guard` chặn mọi lệnh đọc `.env` / `.env.<suffix>` khác. Không tìm cách lách hook (D-015).
- Commit dùng email noreply của GitHub (D-016), không dùng email cá nhân.
- Không hard-code secret trong code; không rotate `FW_HMAC_KEY` trong thời gian thi (sẽ phải tính lại mọi key).
- Supabase: bật RLS, chỉ backend service role được đọc/ghi.

## Dữ liệu
- Dữ liệu demo **luôn synthetic và có cờ** (`source = simulation` hoặc cờ synthetic trong seed). Không dùng STK/tên người thật.
- Dữ liệu tổ chức thật phải có `source_url` lấy từ website chính thức của tổ chức.
- Simulation evidence chỉ được tính khi `mode=demo`.
- Evidence trên STK dải synthetic `999000…` luôn được **server** đánh dấu `is_synthetic` (D-088), client không khai được và `mode` không vượt được grant; chỉ tính ở demo. Vòng đời báo cáo/xác nhận khi demo chỉ chạy trên STK synthetic ngoài seed, không trên STK thật. Test cần người nhận non-synthetic dùng dải `999100…`, chỉ trong test DB.

## An toàn verdict
- Lỗi 5xx/timeout **không bao giờ** trả Xanh; client hiển thị "Không kiểm tra được".
- Không dùng chữ "an toàn" trong copy của Xanh.

## Ngoại lệ có ghi rõ (D-054)
- `POST /v1/qr/decode` được trả `vietqr_payload` thô (chứa STK) cho chính người gọi đã xác thực, vì client cần gửi lại ở `transfer-risk`. Ngoại lệ **chỉ áp cho endpoint này**.
- Điều kiện đi kèm: không lưu, không log, không cache payload; không đưa vào exception, telemetry hay error response; response có `Cache-Control: no-store`; không ghi audit cho decode; tên file upload không được đọc hay log.
- D-064: ngoại lệ mở rộng cho `POST /web/api/qr` của trang SafeTransfer Check (cùng điều kiện: `no-store`, không lưu, không log, chỉ trả cho người tải ảnh; chạy uvicorn với `--no-access-log` để không ghi IP khách).
- Ngoài hai endpoint này, quy tắc "chỉ `qr_amount` được trả về trong response" vẫn giữ nguyên.
