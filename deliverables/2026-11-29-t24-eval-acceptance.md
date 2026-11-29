# T-24: biên bản nghiệm thu eval set (29/11/2026)

> **synthetic, không phải hiệu năng thực tế.** Nhãn và phân xử có AI hỗ trợ (D-069, D-071), không phải human-only labeling. Mọi số liệu dưới đây do TV3 chạy trên PostgreSQL local; agent không chạy eval.

## Hai kết quả khác nhau (không gộp)

| | **Baseline r1** (D-069) | **Post-fix r2** (D-070, D-071) |
| --- | --- | --- |
| Nhãn | revision 1, freeze sha256 `51d20449…` | revision 2, freeze sha256 `dd032301…` (`supersedes` r1) |
| Code sản phẩm | trước D-070 ("payload thắng") | sau D-070 (input người nhận loại trừ nhau) |
| Accuracy | 98,8% (163/165) | **100% (165/165)** |
| Xanh sai | 1 (EV-131) | **0** |
| Đỏ sai | 1 (EV-041) | **0** |
| Ca có nhiễu | 100% (70/70) | 100% (70/70) |
| Action / codes khớp (ca 200 đúng) | (không báo) | 147/147 |
| Drift sau freeze | none | none |
| Acceptance (`test_eval_set.py` + `test_eval_runner.py`) | 1 failed, 3 passed → **FAIL** | **4 passed** (43,24 s) → **PASS** |
| Bản lưu | `REPO/contracts/fixtures/eval_history/r1-d069/` | file này |

Baseline r1 vẫn là kết quả lần chạy đầu và phải giữ trong báo cáo T-33. Kết quả r2 là benchmark sau khi sửa một lỗi sản phẩm (EV-131) và một nhãn mâu thuẫn decision có trước (EV-041), không phải "độ chính xác ban đầu".

## Full regression (r2)
TV3: **1805 passed, 3 skipped (3 skip cũ có chủ đích), 0 failed**, 503,25 s. Trước đó một lần chạy có 1 fail do rò rỉ môi trường (`API_KEYS` trong terminal), đã sửa trong test (không đổi product).

## Nguồn gốc nhãn
- 165 ca synthetic, 42,4% có nhiễu đầu vào; policy `st-policy-0.2` (D-067); `evaluation_instant` cố định 2026-12-01T00:00:00+07:00.
- Hai labeler AI context mới cùng họ model, không đọc code, không xem nhãn nhau: đồng thuận 164/165 (kappa 0,992).
- **1 bất đồng ban đầu** (EV-118) do TV3 phân xử trước freeze r1.
- **1 hiệu chỉnh nhãn sau freeze** (EV-041, D-071): nhãn r1 mâu thuẫn D-048(2) đã duyệt ngày 27/11; được sửa vì quy tắc có trước, ghi trong `labels.json` (`changes`) và freeze r2.
- Rà độc lập 163 nhãn còn lại (auditor AI context mới, chỉ đặc tả): 0 nhãn sai, 14 dựa trên chỗ mơ hồ đã ghi.

## Giới hạn
- Synthetic; cùng họ model cho cả labeler; labeler có thể suy ý đồ từ thứ tự ca.
- Chỉ 1 ca có `amount_band` khác `1m_10m`; không có ca sát mốc TTL; không chứa được ca lỗi schema 400.
- T-34 thêm HDBank sẽ đổi EV-113/114/121 (drift `bank_aliases.json`), không sửa nhãn v0.2 (D-069). Policy v0.3 đánh giá bằng slice riêng (D-067).
- Sau khi TV3 chạy acceptance, agent đổi **câu chữ** trong report generator ("1 bất đồng ban đầu" và "1 hiệu chỉnh sau freeze" thay cho "2 disagreements"). Cách chấm điểm và file đã freeze không đổi; test không DB pass lại (1506 + 302 skip). TV3 có thể chạy lại acceptance để thấy câu chữ mới.
