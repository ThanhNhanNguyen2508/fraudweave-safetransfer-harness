# T-24: baseline eval lần đầu và phân tích nguyên nhân EV-131, EV-041

> synthetic, không phải hiệu năng thực tế. Nhãn và phân xử có AI hỗ trợ (D-069).
> Ngày 2026-11-29. Trạng thái: **T-24 `doing`**. Chưa sửa source, chưa sửa nhãn đã freeze hay `FREEZE.json`.

## 1. Baseline (TV3 chạy trên PostgreSQL, lần đầu sau freeze D-069)

Nguyên văn số liệu TV3 báo (agent không chạy eval, chưa có bản đầy đủ của báo cáo):

| Chỉ số | Giá trị |
| --- | --- |
| `tests/golden/test_eval_set.py` + `test_eval_runner.py` | 1 failed, 3 passed |
| Accuracy | 98.8% (163/165) |
| Xanh sai (false green) | 1: EV-131 |
| Đỏ sai (false red) | 1: EV-041 |
| Accuracy ca có nhiễu | 100% (70/70) |
| Drift sau freeze | none |

Test fail do mục tiêu "0 Xanh sai". Accuracy ≥ 95% đạt.

**Lưu bản đầy đủ:** kết quả xác định (đồng hồ cố định, seed cố định), nên chạy lại cho đúng báo cáo này:
`uv run pytest -q -W error -s tests/golden/test_eval_set.py --basetemp $env:TEMP\pt-t24-base | Tee-Object -FilePath out\eval\baseline-2026-11-29.txt`
(`out/` bị git-ignore; nếu muốn lưu vào HARNESS, chép tay vào mục này.)

## 2. EV-131: gửi đồng thời VietQR và bank + STK

- **Request:** `vietqr_payload` là mã hợp lệ của tài khoản official VCB …0101 (org `ev_dien_luc`), kèm `bank=VCB`, `account_no=…5034` (tài khoản khác, chưa có dữ liệu), claim "Dien luc Eval".
- **Nhãn (TV3 phân xử, D-069):** 422 `invalid_recipient`, không chọn thứ tự ưu tiên giữa QR và nhập tay.
- **Thực tế:** 200 Xanh. Service dùng payload, bỏ qua trường nhập tay, nên khớp official → Xanh.

**Nguyên nhân [ĐÃ XÁC MINH, đọc code]:** đây là hành vi **cố ý và đã công bố**, không phải lỗi lập trình ngẫu nhiên:
- `safetransfer/service.py:54-63` `normalize_recipient`: "the QR payload wins if both forms are sent (K01)".
- `common/contracts.py:72` (validator `RecipientInput`): "If both forms are sent the payload is expected to win".
- Test `tests/unit/test_transfer_service.py:439` `test_a_valid_qr_payload_is_resolved_and_wins_over_the_manual_fields` khẳng định payload thắng.
- Handoff TV2 `deliverables/handoff/2026-11-27-tv2-transfer-risk-endpoint-live.md:12`: "Nếu gửi cả `vietqr_payload` lẫn `bank` + `account_no` thì **payload thắng**".
- **Không có** decision nào trong `context/decisions.md` hay dòng nào trong SPEC chốt quy tắc này. Contract §5.1 chỉ ghi "rule: either vietqr_payload, or bank + account_no" (đọc được là loại trừ nhau). Handoff TV2 không nằm trong danh sách tài liệu của labeler.

**Phân loại:** **mơ hồ đặc tả + quyết định ngầm của implementation** (chỉ ghi ở code và handoff, chưa thành decision). Nhãn của TV3 (loại trừ nhau) là cách đọc hợp lý của contract §5.1.

**Rủi ro thật của hành vi hiện tại:** "kiểm A, trả B". Client có lỗi, hoặc kẻ gian dựng request, gửi payload của tài khoản chính thức và STK nhập tay khác: người dùng thấy Xanh trong khi trường nhập tay (thứ có thể được dùng để chuyển) là tài khoản khác. Đây đúng là loại Xanh sai SPEC cấm.

**Phương án sửa tối thiểu (khuyến nghị):** loại trừ nhau.
- Trong `normalize_recipient`: nếu có `vietqr_payload` **và** có `bank` hoặc `account_no` → `InvalidRecipientError` → **422 `invalid_recipient`**, thông báo cố định (không lặp lại STK hay payload). Không dùng validator Pydantic, vì lỗi validator sẽ ra mã lỗi khác (không phải `invalid_recipient`).
- Phạm vi tự động: mọi nơi gọi `normalize_recipient` với `RecipientInput`: `POST /v1/transfer-risk`, `/web/api/check` (BFF T-23 dùng cùng model), `POST /v1/evidence` (ingestion gọi cùng `normalize_recipient`, `evidence/ingestion.py:149` [ĐÃ XÁC MINH]). `POST /v1/qr/decode` chỉ dựng `RecipientInput(vietqr_payload=...)` nên không đổi.
- Không đổi policy, không đổi `POLICY_VERSION`; eval freeze vẫn hợp lệ (chỉ code sản phẩm đổi, runner kiểm policy version, không kiểm code).

**Test hồi quy (khi được duyệt):**
- Sửa test cũ `test_a_valid_qr_payload_is_resolved_and_wins_over_the_manual_fields` thành "cả hai → 422 `invalid_recipient`, không có verdict, không lộ STK/payload".
- Thêm: chỉ `bank` kèm payload, chỉ `account_no` kèm payload, payload hỏng kèm trường nhập tay (thứ tự lỗi: 422 `invalid_recipient` trước khi đọc QR), payload kèm chuỗi rỗng hoặc chỉ khoảng trắng (quyết định: chuỗi rỗng coi là không gửi?), cùng ca qua `/web/api/check` và `/v1/evidence`; test privacy (response không chứa STK/payload).
- 12 golden không đổi (không fixture nào gửi cả hai).

**Ảnh hưởng contract:** K03 (request `transfer-risk`, DRAFT-TV3): **đổi hành vi có thể phá client** đang dựa vào "payload thắng" theo handoff TV2 27/11. Cần 4 bước DRAFT-TV3 (CONTRACT_STATUS, decision, fixtures/test, báo TV2). K01 (`fw_common` normalizer TV1 import): hàm chuẩn hoá không đổi, nên không ảnh hưởng. K05 (evidence) nếu ingestion áp cùng quy tắc: báo TV1/TV2.

## 3. EV-041: claim org + ngữ cảnh nhóm

- **Request:** claim org "Dien luc Eval", `claimed_role=treasurer`, `guild_hash=g_eval_lop5b` (nhóm `declared_accounts_only`), tài khoản VCB …0101 = **official** của org được claim, **không** phải quỹ nhóm đã khai báo.
- **Nhãn (TV3 phân xử, D-069):** Xanh; "claim org được ưu tiên; ngữ cảnh nhóm không kích hoạt C2 nhánh nhóm khi claim được xác định là org".
- **Thực tế:** Đỏ. Theo code [ĐÃ XÁC MINH, đọc code; không chạy eval]: `_org_mismatch` = false (khớp official), `_group_mismatch` = true (nhóm nghiêm + vai trò quỹ + không khớp quỹ khai báo) → **C2** (nhánh nhóm); holder `organization` nên không có C3 → Đỏ, contradiction `[C2]`, copy C2 dùng câu "không khớp tài khoản quỹ mà nhóm đã khai báo" (`c2_uses_group_fund_wording`). TV3 cần xác nhận codes thực tế từ báo cáo đầy đủ.

**Nguyên nhân:** implementation **làm đúng một decision đã duyệt**, nhãn mâu thuẫn với decision đó:
- **D-048(2)** (TV3 duyệt 27/11, nằm trong D-001..D-064 mà labeler được đọc): "claim group chỉ được xác nhận bằng `match_declared` ... không dùng `match_official` xác nhận claim group ... nhánh group nghiêm (`declared_accounts_only` + teacher/treasurer/admin) chỉ khớp official → **C2**".
- Unit test `tests/unit/test_policy.py:203-221` `test_c2_checks_each_claim_against_its_own_account_list`: `group_claim_on_official` (org resolve + nhóm nghiêm + teacher + `match_official`) → `("C2",)`; chỉ khi khớp **cả hai** mới Xanh. Đây chính là cấu hình của EV-041.
- Cả hai labeler và phân xử đều đọc khác D-048(2) (hiểu "nhóm chỉ dùng khi không có claim org").

**Phân loại:** **lỗi nhãn / mâu thuẫn giữa phân xử và decision đã duyệt**, không phải lỗi implementation. SPEC §4 C2 ("claim resolve tới org ... **hoặc** group nghiêm ... và tài khoản không khớp đúng loại của claim đó") cũng đọc được là kiểm từng claim riêng.

**Nguy cơ bypass Group Trust nếu ưu tiên org:**
- Ý nghĩa của `declared_accounts_only`: admin nhóm khai rằng *mọi* khoản thu nhân danh vai trò quỹ của nhóm phải vào tài khoản đã khai. Bỏ kiểm nhóm khi có claim org cho phép một người tự xưng thủ quỹ của nhóm thu tiền vào tài khoản khác chỉ bằng cách thêm một tên tổ chức.
- **Biến thể nguy hiểm:** nếu quy tắc là "có claim org thì bỏ nhánh nhóm" (kể cả org **không** resolve), thì claim "thủ quỹ lớp 5B thu cho Quỹ ABC" + tài khoản cá nhân → org không resolve, vai trò treasurer không thuộc nhánh C3 → **Vàng thay vì Đỏ**. Đây là đường lách thật.
- Biến thể hẹp (chỉ bỏ nhánh nhóm khi tài khoản **khớp official của org được claim**): tiền đi vào tài khoản chính thức của tổ chức có thật, rủi ro mất tiền thấp; nhưng vẫn vi phạm chính sách nhóm (nhóm có thể không thu cho tổ chức đó), và làm D-048(2) phức tạp hơn.

**Phương án (cần TV3 chọn):**
- **(A) Khuyến nghị: giữ D-048(2) và implementation; coi nhãn EV-041 là sai.** Ghi decision (đề xuất D-070) nêu nhãn mâu thuẫn với D-048(2) đã duyệt trước khi gán nhãn, và nhãn được sửa **vì lý do đặc tả có trước**, không phải để khớp kết quả; sửa `labels.json` EV-041 thành Đỏ `[C2]`, rồi freeze lại có chủ đích (`FREEZE.json` mới, giữ bản cũ trong decision/session-log). Không đổi policy, golden, K04.
- **(B) Theo phân xử: đổi policy** theo biến thể hẹp (chỉ khi org resolve **và** khớp official thì nhánh nhóm không bắn C2). Phải sửa D-048(2), K04 (vẫn "proposed, chờ TV1/TV2"), sửa test `test_policy.py:211-220`, cập nhật vét cạn; vì đổi bảng v0.2 nên theo D-067 cần **bump policy** (`st-policy-0.2.1` hoặc 0.3) **và** freeze lại eval cho version mới (runner từ chối khi version khác). Không khuyến nghị: làm yếu Group Trust và chạm K04 ngay trước G2.
- Không chọn biến thể rộng của (B) (bỏ nhánh nhóm cho mọi claim org): mở đường lách ở trên.

## 4. Tổng hợp

| Ca | Phân loại | Sửa tối thiểu | Policy version | Golden | Contract |
| --- | --- | --- | --- | --- | --- |
| EV-131 | Mơ hồ đặc tả + quy tắc ngầm "payload thắng" (code + handoff TV2, không có decision) | Sản phẩm: loại trừ nhau → 422 `invalid_recipient` | Không đổi | Không đổi | K03 đổi hành vi (DRAFT-TV3, báo TV2); K01 không đổi |
| EV-041 | Nhãn mâu thuẫn D-048(2) đã duyệt; implementation đúng | (A) sửa nhãn + freeze lại có decision | Không đổi (A) | Không đổi | Không đổi (A) |

Kỳ vọng sau (EV-131 sửa code, EV-041 theo A): 165/165, 0 Xanh sai, 0 Đỏ sai [GIẢ ĐỊNH: chỉ hai ca này lệch theo báo cáo TV3].

**Lưu ý về độ tin của eval:** cả hai lệch đều nằm ở chỗ đặc tả mà labeler đánh dấu low-confidence/spec gap và được phân xử; không có lệch nào ở ca nhiễu. Sửa nhãn sau khi thấy kết quả phải ghi rõ lý do có trước (D-048 ngày 27/11) và giữ baseline 163/165 trong báo cáo T-33.

## 5. Decision cần TV3 duyệt
1. **D-070 (đề xuất):** request có cả `vietqr_payload` và `bank`/`account_no` → 422 `invalid_recipient` ở mọi endpoint dùng `RecipientInput`; thay quy tắc "payload thắng" (handoff TV2 27/11); K03 DRAFT-TV3, báo TV2.
2. **D-071 (đề xuất):** EV-041 chọn (A) hoặc (B). Nếu (A): sửa nhãn EV-041 → Đỏ `[C2]` vì D-048(2), freeze lại (`FREEZE.json` mới, decision mới), báo cáo giữ baseline 98,8%.
3. Có cần rà lại các nhãn khác có cùng loại mâu thuẫn với decision đã duyệt không (chỉ đọc đặc tả, không chạy eval) trước khi freeze lại?
