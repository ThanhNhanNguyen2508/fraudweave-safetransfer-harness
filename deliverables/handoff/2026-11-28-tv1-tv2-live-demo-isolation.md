# Handoff TV1 + TV2: cách ly dữ liệu live/demo ở `transfer-risk` (T-22a) · 2026-11-28

## Tóm tắt
- **Trạng thái:** T-22a **đã nghiệm thu PASS** (TV3, 28/11, D-062/D-063): PostgreSQL thực tế 1494 passed, 3 skipped (có chủ ý), mutation 24/24 killed [ĐÃ XÁC MINH]. Chưa commit lúc viết. K03/K05 vẫn DRAFT-TV3, không freeze.
- **Đổi hành vi:** `mode=live` (mặc định của request) bỏ qua mọi dữ liệu **synthetic**: org, nhóm, holder của name inquiry mock và evidence (`is_synthetic`, gồm `simulation`). `mode=demo` dùng đủ như cũ. Dữ liệu thật dùng được ở cả hai mode.
- **Fixture đổi:** 12 golden fixture trong `contracts/fixtures/transfer/` đổi `mode` từ `live` sang `demo` (chỉ trường này). Kỳ vọng, policy, OpenAPI không đổi.
- **Nghĩa mới của `demo_data_used`:** `true` khi synthetic **thực sự được dùng** trong lần đánh giá: evidence synthetic hoặc simulation được đếm, org/nhóm synthetic được resolve, hoặc holder của mock khác `unknown`. **Không** bật chỉ vì `mode=demo`; ở `live` luôn `false`. Contract §6 trước chỉ nêu evidence simulation; đây là mở rộng do TV3 duyệt, cần TV2 hiển thị cờ theo nghĩa này.

## Ảnh hưởng cho bạn
| Tình huống | Trước | Sau |
| --- | --- | --- |
| Request `mode` mặc định + claim `EVN-demo` + tài khoản chính thức synthetic | Xanh | Vàng, `org_not_in_registry`, `claim_used.claimed_org_id = null`, không có `official_alternative` |
| Nhóm demo `g_demo_lop5a` + tài khoản quỹ, `mode=live` | Xanh | không có claim nhóm nên không Xanh |
| Tài khoản có evidence seed (R1, A1), `mode=live` | Đỏ / Xám có evidence | không thấy evidence synthetic, ra Xám |
| `name_inquiry` ở live | `personal`/`organization` cho tài khoản mock | luôn `unknown` (vẫn ghi `source = mock`) |
| Nhóm tạo bằng `PUT /groups/{guild}/trust` | dùng được | dùng được ở cả hai mode (dữ liệu thật) |
| `demo_data_used` ở demo khi dùng org/nhóm/holder/evidence synthetic | `false` nếu không có evidence simulation | `true` |

- **TV2:** dùng seed/demo thì gửi `mode: "demo"`; lấy bản fixture golden mới làm mock. Hiển thị nhãn demo theo `demo_data_used`.
- **TV1:** nếu test của bạn gửi request `transfer-risk` dựa trên org/nhóm/evidence seed, thêm `mode: "demo"`.

## `POST /v1/evidence`: không trộn evidence thật với synthetic
- Report thật tới tài khoản đã có dòng synthetic (seed hoặc `simulation`) và ngược lại đều trả **400 `bad_request`** ("Synthetic and real evidence cannot be merged"), bất kể status (cả `retracted`, hết hạn), không đổi dòng hiện có. Trước đó chỉ chặn `simulation` với real.
- Report `simulation` vào dòng seed (synthetic nhưng không phải simulation) cũng trả 400. Mọi report thật, kể cả nút "Báo cáo", gửi tới tài khoản seed `999000…` sẽ nhận 400: TV2 cần xử lý khi demo (dùng tài khoản synthetic khác).
- Chỉ ảnh hưởng dải tài khoản synthetic `999000…`; client thật không gặp. Cấu trúc request/response không đổi.

## Còn mở (TV3 quyết hoặc backlog)
- `GET /v1/registry/orgs` vẫn trả org synthetic kèm `is_synthetic`; client không nên dùng chúng để gửi claim ở live (sẽ ra `unresolved`).
- `audit_log` chưa lưu `mode`.
- T-23: UI phải phân biệt org synthetic và trạng thái chưa xác minh qua ngân hàng.
