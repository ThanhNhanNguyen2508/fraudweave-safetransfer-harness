# Handoff TV1 — Đặc tả định danh Discord (K01, T-37) cho luồng Guardian · 2026-12-01

> Gửi: TV1 (Dũng). Từ: TV3. Mục đích: luồng 1 (bot TV2 → Guardian TV1 → SafeTransfer TV3) dùng định danh **tương thích** với định danh mà TV3 lưu cho luồng 2 (evidence) và luồng 3 (`/setup`) (D-077, D-078).
> TV3 **không** nhận tin nhắn hay Discord ID thô, và không xử lý định danh tin nhắn thay Guardian. TV3 chỉ nhận `ClaimContext`/screening context cùng các hash đã tính theo đặc tả này.
> Trạng thái: helper TV3 đã nghiệm thu (D-085). Tương thích phía TV1 **[CHƯA KIỂM CHỨNG]** cho tới khi TV1 chạy IH01 nếu TV1 tự sinh định danh. K01 DRAFT-TV3; K07/K08 vẫn PENDING.

## 1. Công thức chung

```text
msg(domain, ids...) = "fw-id:v1:" + domain + ":" + ":".join(canonical ids)      (ASCII bytes)
digest              = hex(HMAC_SHA256(FW_IDENTITY_HMAC_KEY, msg))[:32]          (128 bit, chữ thường)
canonical id        = chuỗi thập phân ASCII, ^[1-9][0-9]{0,19}$, <= 2^64-1 (snowflake uint64); int và str tương đương
```

| Định danh | Đầu vào | Kết quả | Có code ở TV3 |
| --- | --- | --- | --- |
| `guild_hash` | guild ID | `"g_" + digest("guild", guild_id)` | có (`common/identity.py`) |
| `member_hash` | guild ID + user ID | `"m_" + digest("member", guild_id, user_id)` | có |
| `reporter_hash` | user ID (toàn deployment) | `"r_" + digest("reporter", user_id)` | có, chỉ cho evidence |
| `channel_hash` | guild ID + channel ID | `"c_" + digest("channel", guild_id, channel_id)` | **không**, chỉ đặc tả |
| `sender_hash` | guild ID + user ID | **đúng giá trị digest của `member_hash(guild_id, user_id)`**; tiền tố `s_` hay `m_` do TV1 và TV2 chốt | **không**, chỉ đặc tả |

- **`sender_hash` phải tương thích member identity** (D-078(2)). Không đặt domain riêng như `"sender"` rồi giả định nó bằng `member_hash`. Nếu giữ tiền tố `s_`, phần 32 hex sau tiền tố phải trùng với phần sau `m_`.
- `reporter_hash` không dùng làm định danh người gửi.
- Định danh chỉ là identifier, **không phải credential** xác thực hay phân quyền.

## 2. Khoá

- `FW_IDENTITY_HMAC_KEY`, tách khỏi `FW_HMAC_KEY` (khoá của `recipient_key`).
- Chỉ cấp cho service **sinh** định danh từ Discord ID thô. Hiện đó là bot TV2. TV1 chỉ cần khoá nếu Guardian tự tính hash từ ID thô; nếu TV1 chỉ nhận hash từ TV2 thì không cần.
- TV3 sinh và cấp khoá, không xoay suốt vòng đời dữ liệu demo, không commit, không log.

## 3. Cách dùng lại

- Helper TV3 là một file chỉ dùng thư viện chuẩn: `src/fraudweave/common/identity.py` trong repo `FraudWaveAI-Momo` (nhánh `tv3/identity-helper`, commit **`<SHA — TV3 điền sau khi commit>`**). TV1 có thể import hoặc vendor.
- Fixture `contracts/fixtures/identity/ih01_identity_vectors.json` (IH01, synthetic) và test mẫu `tests/contract/test_identity_fixtures.py`. Nếu TV1 tự sinh định danh, chạy IH01 trong CI. Nếu chỉ chuyển tiếp hash từ TV2, không cần.
- Không cài cả package backend chỉ để dùng helper.

## 4. Những gì TV3 chưa làm (để TV1 không giả định)

- **Anchor resolution hoãn** (D-079(1)): không có `is_anchor` phía backend, policy `st-policy-0.2` không đọc anchor. Đừng dựa vào `is_anchor` do client gửi.
- `channel_hash`, `sender_hash` không có code ở TV3.
- K11 (một hay hai process, mount `/v1/screen`, key/quota riêng cho screening) vẫn **PENDING OWNER** (D-079(4)). TV3 giữ một backend process cho tới khi chốt với TV1.
- K07: vòng đời `screening_id` TV3 đã duyệt (D-081: 30 phút, opaque, dùng lại trong TTL, không gia hạn khi đọc, không dùng chéo demo/live). Schema `ClaimContext`, ai sinh ID và interface ghi cache **chờ TV1**.

## 5. Câu hỏi cho TV1

1. **B2:** schema cuối của `/v1/screen` request/response; `sender_hash` dùng tiền tố `s_` hay `m_`? (Giá trị phải là digest của `member_hash`.)
2. TV1 có tự tính hash từ Discord ID thô không, hay chỉ nhận hash từ TV2? Câu trả lời quyết định TV1 có cần `FW_IDENTITY_HMAC_KEY` không.
3. **B3/B4:** ai sinh `screening_id`, ghi cache qua interface nào, mode demo/live của context lấy từ đâu, `ClaimContext` có thêm trường không.
4. **B1:** một hay hai backend process (K11).

Danh sách đầy đủ: `deliverables/2026-12-01-t06d-open-decisions.md` mục A.
