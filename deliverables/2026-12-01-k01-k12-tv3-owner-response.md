# Phản hồi của TV3 cho phiếu xác nhận contract của TV2

> Trả lời `docs/contract-confirmation-request.md` của TV2 (commit `e8dcd86`, nhánh `discord-foundation`). Ngày 2026-12-01. **Bản nháp do agent soạn, TV3 chưa ký.**
> Đối chiếu với TV3 REPO `c7c4469` (`tv3/dataset-registry-import`). Phiếu này **không** đổi trạng thái K nào và **không** thay thế `CONTRACT_STATUS.md`/OpenAPI.
> Mỗi ý có một trong hai nhãn:
> - **[ĐÃ XÁC MINH]**: mô tả đúng hành vi code TV3 hiện tại (đọc source/test). TV3 chỉ cần xác nhận là muốn giữ.
> - **[CẦN TV3 DUYỆT]**: đề xuất mới, chưa có trong code hoặc chưa được TV3 quyết. Không gửi cho TV2 như quyết định trước khi TV3 duyệt.
> Không chứa secret, Discord ID, STK thật. Ví dụ dùng dải synthetic `999000…`.

## Cập nhật sau quyết định TV3 (D-077…D-083, 01/12)

Phần TV3 đã chốt thay cho các ý [CẦN TV3 DUYỆT] bên dưới; chỗ nào mâu thuẫn thì mục này thắng. Phiếu vẫn là **bản nháp chưa ký** gửi TV2.
- **K01:** TV3 duyệt helper định danh (D-078): HMAC-SHA256, khoá **`FW_IDENTITY_HMAC_KEY`** (không phải `FW_ID_HMAC_KEY`), không xoay; `member_hash` theo guild, `reporter_hash` toàn deployment; `sender_hash` phải tương thích member identity, cách làm chờ TV1/TV2 (không còn đề xuất "bỏ `s_`"). TV3 viết helper + IH01 ở T-37; TV2 cần đổi chữ ký `member_hash` thành `(guild_id, user_id)` và chạy IH01.
- **K02/K03:** giữ như dưới. Mọi acceptance chạy demo mode (D-077(5)).
- **K05/K06:** D-080 (TV3 duyệt): `mod_confirmed` chỉ cho client được phép; kết quả AI không tự thành verified; A4 (D-088, sẽ làm ở T-27): server tự quyết dữ liệu synthetic theo dải `999000`; báo cáo/xác nhận trên STK synthetic được nhận, chỉ tác dụng ở demo; không đổi schema/`simulation`. Retract API và `confirmation_id` **hoãn** (D-079).
- **K07/K10:** D-081: vòng đời `screening_id` TV3 duyệt; `#sid=` vẫn là đề xuất; đích là `/web`, **không có Banking Simulator riêng** (D-077).
- **K09:** D-082: thay toàn bộ, 20/10, **từ chối `declared_accounts_only` + quỹ rỗng**. TV2 cần thêm bước xác nhận trước khi ghi.
- **K11/K12:** PENDING OWNER (D-079(4)); đề xuất 2 key/2 process bên dưới **chưa** được duyệt.
- Anchor resolution hoãn (D-079(1)).

## K01 — Hash/identity adapter

- **Helper dùng chung:** hiện **chưa có** helper sinh `guild_hash`, `channel_hash`, `sender_hash`, `member_hash`, `reporter_hash` trong `fw_common` [ĐÃ XÁC MINH]. Server chỉ kiểm định dạng: `g_…`, `m_…` (`^x_[A-Za-z0-9_-]{1,62}$`), `r_…` cho reporter [ĐÃ XÁC MINH]. Regex của TV2 trùng với TV3 [ĐÃ XÁC MINH].
- **Đề xuất helper** [CẦN TV3 DUYỆT]: module `fraudweave.common.identity` chỉ dùng thư viện chuẩn:
  - `guild_hash(guild_id)` → `g_` + 32 hex
  - `channel_hash(guild_id, channel_id)` → `c_` + 32 hex
  - `member_hash(guild_id, user_id)` → `m_` + 32 hex (**có `guild_id`**: cùng người ở hai server cho hai hash khác nhau)
  - `reporter_hash(user_id)` → `r_` + 32 hex (toàn cục, để đếm người báo cáo khác nhau giữa các server)
  - `sender_hash`: **dùng chính `member_hash`** (cùng giá trị `m_`) để server resolve được anchor; bỏ `s_` (cần TV1 đồng ý vì nằm trong schema K08).
  - Công thức: `HMAC_SHA256(FW_IDENTITY_HMAC_KEY, "fw-id:v1:<domain>:<id…>")`, ID là chuỗi số thập phân của snowflake, không số 0 đầu, > 0.
- **Salt/domain separation, nơi giữ khoá** [CẦN TV3 DUYỆT]: khoá riêng `FW_IDENTITY_HMAC_KEY` (≥ 32 ký tự; tên chốt ở D-078), **khác** `FW_HMAC_KEY`. Chỉ process thấy Discord ID thô (bot TV2) cần khoá này; backend TV3 **không cần** (chỉ kiểm tiền tố). Khoá **không xoay trong thời gian thi** (lệch contract §8 "rotated per deploy", vì hash được lưu trong group trust và reporter).
- **`reporter_hash`:** server chấp nhận thiếu (khi đó không đếm người báo cáo, không gia hạn TTL unverified) [ĐÃ XÁC MINH]. Đề xuất: TV2 gửi `reporter_hash` cho **cả** `user_report` và `mod_confirmed` sau khi có helper [CẦN TV3 DUYỆT].
- **Import:** đề xuất TV3 phát hành module + fixture vector `contracts/fixtures/identity/ih01_identity_vectors.json` (khoá giả công khai); TV2 có thể vendor bản copy nhỏ hoặc import, nhưng **phải chạy vector trong CI** [CẦN TV3 DUYỆT]. Commit: chưa có.
- **`recipient_key`:** TV2 không cần tính, server tính [ĐÃ XÁC MINH]. Không đổi công thức.
- **Trạng thái:** `Còn mở` (TV3 quyết thuật toán ở T-06d; P0).
- **Người xác nhận / ngày:** —

## K02 — Discord QR upload

- **Multipart:** đúng một trường file `image`, `filename` phải khác rỗng; TV2 gửi `qr-upload.png/.jpg` là hợp lệ [ĐÃ XÁC MINH].
- **Định dạng/giới hạn:** PNG/JPEG theo chữ ký file; ≤ 5 MiB; ≤ 16 MP (server kiểm); `Content-Length` bắt buộc, `Transfer-Encoding` bị từ chối; upload phải xong trong 15 s; decode 3 s [ĐÃ XÁC MINH].
- **Lỗi:** ảnh/QR không hợp lệ → 422 `invalid_qr`; BIN chưa hỗ trợ → 422 `unknown_bank`; một decode đang chạy cho cùng client → 429 `rate_limited` + `Retry-After: 3`; quá tải/timeout/worker lỗi → 503 `engine_unavailable` (+ `Retry-After` khi quá tải) [ĐÃ XÁC MINH].
- **Rate limit:** server: 60 decode/phút **mỗi client (API key)**, bucket riêng với các endpoint khác, tối đa 1 decode đồng thời mỗi client [ĐÃ XÁC MINH]. Server **không biết Discord user**, nên giới hạn theo user là trách nhiệm của bot; giới hạn hiện tại của TV2 (3 QR/phút/user, 1 đồng thời + 4 chờ) phù hợp [ĐÃ XÁC MINH đọc code TV2].
- **Response:** `{vietqr_payload, recipient}`, `Cache-Control: no-store`; `vietqr_payload` chứa STK, chỉ được gửi lại nguyên văn ở `transfer-risk`, không log/lưu [ĐÃ XÁC MINH, D-054].
- **Giữ `/check-qr`:** quyết định của TV2. Gợi ý: giữ cho demo Discord, Web Check có QR riêng [CẦN TV3 DUYỆT gợi ý].
- **Trạng thái:** `Đã xác nhận` cho giao diện upload (phía TV3). K02 tổng thể vẫn DRAFT-TV3 vì quy tắc tag VietQR chưa có spec NAPAS chính thức.
- **Người xác nhận / ngày:** —

## K03 — SafeTransfer response UI

- **Trường TV2 được hiển thị:** mọi trường trong response đều an toàn để hiển thị; tối thiểu nên dùng `verdict`, `recommended_action`, `contradictions[].message_vi`, `recipient.bank_short` + `account_masked`, `demo_data_used`. Có thêm: `official_alternative{org_name, hotline, source_url}` (gợi ý kênh chính thức khi org được claim có trong registry), `evidence_summary`, `claim_used`, `policy_version` [ĐÃ XÁC MINH schema]. `recipient_key` không nên hiển thị cho người dùng [CẦN TV3 DUYỆT].
- **Copy:** toàn bộ câu tiếng Việt do server sinh (`message_vi`); Xanh **không** dùng chữ "an toàn"; nhãn TV2 hiện tại đạt yêu cầu này [ĐÃ XÁC MINH].
- **`reason_codes`:** là chuỗi, sẽ thành enum; client phải bỏ qua mã lạ [ĐÃ XÁC MINH D-032]. Đề xuất TV2 không hiển thị mã thô cho người dùng cuối [CẦN TV3 DUYỆT].
- **Response mở rộng:** server có thể thêm field (`extra=ignore`); TV2 đang `extra=ignore` là đúng [ĐÃ XÁC MINH].
- **Yêu cầu sửa nhỏ** [CẦN TV3 DUYỆT]: bỏ `max_length=500` trên `Contradiction.message_vi` ở TV2 (cắt ở tầng render), để một câu dài không biến verdict Đỏ thành lỗi schema.
- **`mode`:** client gửi; `live` bỏ qua org/nhóm/holder/evidence synthetic; `demo_data_used=true` chỉ khi dữ liệu synthetic thực sự được dùng [ĐÃ XÁC MINH D-062/D-063]. Đề xuất TV2 đọc mode từ cấu hình môi trường thay vì cố định `live` [CẦN TV3 DUYỆT].
- **Visibility (public/ephemeral) và copy Guardian:** thuộc TV2/TV1, TV3 không có ý kiến ràng buộc.
- **Trạng thái:** `Đã xác nhận` phần response (TV3). Copy/visibility: `Còn mở` (TV2/TV1).
- **Người xác nhận / ngày:** —

## K04 — Policy và mapping verdict

- **Nguồn sự thật:** `policy_version = st-policy-0.2` (trả trong `/v1/health` và mỗi response) [ĐÃ XÁC MINH]. Bảng v2 vẫn là "proposed", chờ TV1/TV2 duyệt; **không mở lại v0.3** (D-073) [ĐÃ XÁC MINH].
- **TV2 không tự tính verdict:** xác nhận, code TV2 chỉ render [ĐÃ XÁC MINH].
- **Thiếu field / mã lạ:** response sai schema → TV2 hiển thị "không kiểm tra được", không suy verdict (đúng hiện trạng TV2); mã lý do lạ → bỏ qua hoặc hiển thị chung [CẦN TV3 DUYỆT cách diễn đạt].
- **Registry thật:** 40 org / 62 tài khoản đã import (D-074, D-076); closed-world: claim một org đã có trong registry + tài khoản ngoài danh sách → Đỏ C2, ở cả demo và live nếu dùng chung DB [ĐÃ XÁC MINH theo HARNESS].
- **Trạng thái:** `Còn mở` (chờ TV1/TV2 duyệt bảng v2 và 4 câu hỏi K04).
- **Người xác nhận / ngày:** —

## K05/K06 — Evidence API, nguồn và quyền

- **Schema:** request `{indicator_input:{recipient}, scam_type, source, source_url?, reporter_hash?, screening_id?}`; response `{evidence_id, status, merged, distinct_reporters}`; 201 tạo mới, 200 gộp [ĐÃ XÁC MINH]. Chỉ indicator `recipient` (phone/url → 400) [ĐÃ XÁC MINH].
- **`user_report`:** mọi client có key gửi được; status `unverified`, TTL 30 ngày, reporter mới gia hạn; `reporter_hash` tuỳ chọn (dạng `r_…`) [ĐÃ XÁC MINH].
- **`mod_confirmed`:** status `verified`, TTL 180 ngày; client phải được cấp trong `FW_EVIDENCE_GRANTS`, không thì **403** với `code: bad_request` [ĐÃ XÁC MINH]. Server không biết ai là moderator: **bot phải kiểm quyền** (TV2 đang kiểm `administrator` hoặc `manage_messages` cả lúc mở modal lẫn lúc submit) [ĐÃ XÁC MINH].
- **Đề xuất grant** [CẦN TV3 DUYỆT]: client `tv2_bot` được `user_report` + `mod_confirmed`; `mod_confirmed` chỉ hợp lệ từ guild trong allowlist demo; `reporter_hash` bắt buộc với `mod_confirmed` (đã có ở TV2).
- **`scam_type`:** 8 giá trị `impersonation_org, impersonation_role, fake_fundraising, investment, job_task, phishing_link, loan, other` (TV2 khớp) [ĐÃ XÁC MINH].
- **Dedup/merge/retract:** khoá `(recipient_key, scam_type)`; gộp chỉ nâng status; `retracted` không bị gộp thay đổi; real và synthetic không gộp (400) [ĐÃ XÁC MINH]. **Không có API retract**; retract hiện chỉ bằng thao tác DB của TV3 [ĐÃ XÁC MINH]. Không có `confirmation_id`: gửi lại cùng reporter chỉ cập nhật `last_seen` [ĐÃ XÁC MINH]. Bot không retry ghi là đúng.
- **`screening_id` trong evidence:** được nhận nhưng **không lưu** [ĐÃ XÁC MINH]. Không dùng để liên kết.
- **Simulation:** nguồn `simulation` chỉ cho STK dải `999000…` và cần grant; bot không gửi [ĐÃ XÁC MINH].
- **Guardian:** `evidence_candidate` không bao giờ tự động thành evidence; chỉ moderator xác nhận mới tạo `mod_confirmed` [CẦN TV3 DUYỆT làm nguyên tắc; TV2 đã làm đúng].
- **Trạng thái:** `Cần chỉnh sửa` (grant, retract, `reporter_hash` sau K01).
- **Người xác nhận / ngày:** —

## K07 — Screening ID và ClaimContext

- **Hiện trạng TV3:** cache trong bộ nhớ, TTL 30 phút, chưa có writer ngoài test; `screening_id` thắng `claim_context`; ID lạ/hết hạn → không lỗi, thêm `screening_expired`, dùng `claim_context` nếu có [ĐÃ XÁC MINH]. Contract v0.1: TV3 sở hữu cache, TV1 ghi [ĐÃ XÁC MINH].
- **`ClaimContext` hiện tại:** `claimed_org_id?, claimed_org_raw?, claimed_role?, guild_hash?, source (discord_message|user_declared|transfer_memo), soft_signals[C7..C9]` (`extra=forbid`) [ĐÃ XÁC MINH]. Schema cuối do TV1 xác nhận.
- **Đề xuất định dạng** [CẦN TV3 DUYỆT]: `scr_` + 22 ký tự base64url (128 bit ngẫu nhiên), không mang thông tin; entry chỉ chứa `ClaimContext`; không gắn với người click (cảnh báo là công khai trong kênh).
- **TV2 chuyển tiếp:** chỉ `screening_id` opaque. Không gửi message, Discord ID, STK, số tiền, API key [CẦN TV3 DUYỆT cách truyền, xem K10].
- **Trạng thái:** `Còn mở` (TV1).
- **Người xác nhận / ngày:** —

## K08 — Guardian API

- TV1 là owner; TV3 không trả lời thay. Ghi nhận phía TV3 [ĐÃ XÁC MINH]: contract §3 đặt router `/v1/screen` **trong app TV3**, khớp với việc bot TV2 gọi `/v1/screen` cùng `API_BASE_URL`. Lưu ý cho TV1: `display_name` thô và text tin nhắn đi qua API, không được log/lưu; cần giới hạn kích thước body.
- **Trạng thái:** `Còn mở` (TV1).

## K09 — Group Trust `/setup`

- **Payload:** `PUT /v1/groups/{guild_hash}/trust`, body `{anchors[≤20]{role, member_hash m_, display_name? ≤100}, declared_fund_accounts[≤10]{bank, account_no}, payment_policy: declared_accounts_only|none, set_by_hash m_}`; thay toàn bộ trong một transaction; response trả số che + `recipient_key` [ĐÃ XÁC MINH]. Payload TV2 khớp từng field [ĐÃ XÁC MINH].
- **Role enum:** `org_staff, bank_staff, police, teacher, admin, treasurer, org_support, other` [ĐÃ XÁC MINH].
- **Rỗng:** anchors rỗng và tài khoản rỗng hiện **đều được nhận**; với `declared_accounts_only` + 0 tài khoản, mọi claim gắn guild đó sẽ ra Đỏ C2 [ĐÃ XÁC MINH theo policy]. Đề xuất: từ chối `declared_accounts_only` khi không có tài khoản (422) [CẦN TV3 DUYỆT].
- **`display_name`:** server nhận và lưu nếu gửi; TV2 không gửi. Đề xuất giữ "không gửi" (dữ liệu cá nhân, policy không dùng) [CẦN TV3 DUYỆT].
- **Quyền:** server chỉ biết client: key phải nằm trong `FW_GROUP_TRUST_WRITERS` (mặc định rỗng, 403) [ĐÃ XÁC MINH]. Bot kiểm Discord `administrator` (TV2 đã làm) [ĐÃ XÁC MINH]. Có bắt `set_by_hash` là anchor hiện có không: đề xuất **không** cho MVP [CẦN TV3 DUYỆT].
- **Nhóm synthetic** (`g_demo_…`) không sửa được qua API (400) [ĐÃ XÁC MINH].
- **Nhóm thu hộ cho tổ chức:** theo D-048(2), claim org chỉ khớp tài khoản official của org; quỹ nhóm không làm Xanh cho claim org [ĐÃ XÁC MINH].
- **Anchor dùng để làm gì:** `st-policy-0.2` không đọc anchor [ĐÃ XÁC MINH]; anchor chỉ có ý nghĩa cho Guardian (TV1) nếu TV1 dùng.
- **Trạng thái:** `Cần chỉnh sửa` (rỗng tài khoản, grant `tv2_bot`), phần còn lại `Đã xác nhận` phía TV3.
- **Người xác nhận / ngày:** —

## K10 — Transfer handoff

- **Đích:** Web Check TV3 tại `/web` (bật bằng `FW_WEB_MODE=demo|live`) [ĐÃ XÁC MINH]. Banking Simulator (TV2 theo brief §5) chưa có trong source TV2 [ĐÃ XÁC MINH].
- **Đề xuất cơ chế** [CẦN TV3 DUYỆT]: `https://<origin>/web#sid=scr_…` (fragment, không query): fragment không gửi lên server, không vào access log hay `Referer`; trang đọc rồi xoá fragment khỏi thanh địa chỉ, gửi `screening_id` trong body `POST /web/api/check`. TTL 30 phút; hết hạn → `screening_expired`, người dùng vẫn nhập claim tay được; không bao giờ Xanh chỉ vì ID.
- **Cấm trong URL:** STK, message, số tiền, API key, Discord ID [ĐÃ XÁC MINH mục tiêu; TV2 đã chặn query/fragment trong URL cấu hình].
- **Trạng thái:** `Còn mở` (TV2 đồng ý cơ chế; TV3 làm T-29).

## K11/K12 — Runtime và deployment

- **TV3 hiện tại:** một FastAPI app, **1 worker** (rate limit, QR gate, screening cache trong bộ nhớ); uvicorn `--no-access-log --no-proxy-headers`; `/web` tắt mặc định [ĐÃ XÁC MINH].
- **Đề xuất** [CẦN TV3 DUYỆT]: 2 process: (1) app TV3 có mount router `/v1/screen` của TV1 (một worker), (2) bot TV2. Một Postgres. TLS qua reverse proxy hoặc chạy cùng máy demo. Mỗi client một key (`tv2_bot`, `web` nội bộ…); TV3 cấp và thu hồi key qua kênh riêng.
- **Blocker trước khi public:** giới hạn body JSON cho `/v1/*` (TV3) [ĐÃ XÁC MINH là chưa có].
- **Trạng thái:** `Còn mở` (cả nhóm).
