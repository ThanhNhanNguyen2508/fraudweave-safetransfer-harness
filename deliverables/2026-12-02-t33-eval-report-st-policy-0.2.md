# T-33 — Báo cáo eval cuối, `st-policy-0.2`

> **synthetic, không phải hiệu năng thực tế** (synthetic evaluation, AI-assisted labels, not real-world performance)

- Ngày: 02/12/2026.
- Policy: `st-policy-0.2`.
- Eval set: revision 2, freeze theo D-071. Agent đã kiểm SHA của mọi file trong `FREEZE.json`: nguyên vẹn, không drift.
- Đây là **baseline của policy 0.2**. Khi chuyển sang `st-policy-0.3` (T-41), eval 0.3 chạy riêng. File này và snapshot r1 giữ nguyên, không bị ghi đè (D-103(1)).
- Nhãn trạng thái: [ĐÃ XÁC MINH] agent đã chạy · [TV3 BÁO] số liệu TV3 cung cấp · [CHỜ] chưa chạy.

## 1. Hai kết quả, báo tách riêng

| Lần chạy | Nhãn | Code | Accuracy | Xanh sai | Đỏ sai | Kết luận | Nguồn |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **r1 baseline** (29/11) | revision 1 | trước D-070 | 98,8% (163/165) | 1 (EV-131) | 1 (EV-041) | **FAIL** | [TV3 BÁO], snapshot `contracts/fixtures/eval_history/r1-d069/` |
| **r2 sau sửa** (02/12) | revision 2 | `922bf3e` + tooling T-33 | 100% (165/165) | 0 | 0 | PASS | [ĐÃ XÁC MINH] agent chạy trên Postgres sandbox; [CHỜ] TV3 chạy trên Postgres của TV3 |

**r2 không phải phép đo held-out.** Sau khi thấy r1:
- Code được sửa vì EV-131 (D-070: QR và nhập tay loại trừ nhau, thay luật "payload thắng").
- Nhãn EV-041 được sửa để khớp D-048(2) đã duyệt (D-071).

Vì vậy con số 100% đo **mức code tuân thủ spec sau khi sửa**, không phải khả năng tổng quát. Con số trung thực cho lần đo đầu là r1.

## 2. Chỉ số r2 [ĐÃ XÁC MINH, agent chạy `scripts/run_eval.py`]

| Chỉ số | Giá trị |
| --- | --- |
| Accuracy | 100,0% (165/165); CI 95% (Clopper–Pearson) **97,8%–100%** |
| Xanh sai | 0; tỉ lệ 0/128 nhãn không-Xanh (gồm 18 nhãn 422), cận trên CI 95% **2,84%** (chỉ tính ca chấm được; r2 không có ca nào không chấm được) |
| Đỏ sai | 0 |
| Input hợp lệ (200) / không hợp lệ (422) | 147/147 / 18/18 |
| Sạch / có nhiễu | 95/95 / 70/70 (nhiễu 42,4%, ≥ 30% theo D-027) |
| Action khớp, codes khớp (ca 200 đúng) | 147/147, 147/147 |
| Xanh đúng màu nhưng thiếu lý do đã gán nhãn | 0 (cùng tiêu chí với "codes khớp") |
| Theo mode | demo 149/149, live 16/16 |
| Labeler | đồng thuận 99,4% (164/165), Cohen's kappa 0,992 |

Bảng theo topic và theo loại nhiễu: mọi nhóm 100% (đầy đủ trong report do runner sinh ra).

Cách hiểu CI: 165 ca chưa đủ để khẳng định accuracy thật trên 97,8%, hay tỉ lệ Xanh sai thật dưới 2,84%, kể cả trên chính phân phối synthetic này.

## 3. Ground truth

- Nhãn do 2 AI labeler cùng họ model viết từ spec bằng chữ (SPEC §4, decisions, contract), không đọc code, không thấy nhãn của nhau. TV3 phân xử 1 bất đồng và duyệt 31 ca bị đánh dấu cộng 25 ca lấy mẫu phân tầng, với AI hỗ trợ.
- 32 ca có `spec_gap` (labeler ghi nhận spec mơ hồ), trong đó 18 ca có vote độ tin cậy thấp. Nhãn các ca này theo cách hiểu spec đã được phân xử.
- Hệ quả: eval đo **độ nhất quán giữa code và spec**. Không đo được lỗi khi chính spec sai.

## 4. Độ phủ và giới hạn

- Nhãn: Đỏ 58, Xanh 37, Xám 29, Vàng 23, lỗi 422 có 18. Đủ hard code C2/C3/C5/C6 và luật 0–6. **Luật 2 chỉ có 3 ca.**
- **Live chỉ có 16 ca và không có nhãn Xanh nào**, vì dữ liệu synthetic bị bỏ qua ở live. Chỉ số "0 Xanh sai" thực chất đo trên demo.
- **Không có ca claim `discord_message` hợp lệ.** Cả 6 ca có `screening_id` đều là ID lạ (cache rỗng). Luồng T-29/T-31 được chứng minh bằng test riêng (`tests/golden/test_screening_cache_hook.py`, `tests/golden/test_web_check.py`, 18 test pass trên Postgres theo TV3 báo), **không** tính vào accuracy.
- Registry thật T-34 và dataset evidence thật không có trong eval. Mọi STK đều thuộc dải synthetic.
- `amount_band` không phải input của policy (D-039), nên 164/165 ca dùng cùng một band là không sao.
- Leakage: không ca nào trùng request, STK hay org với 12 golden; seed eval tách khỏi seed golden; mô tả ca không chứa từ chỉ verdict. Nhãn đổi khá dày theo thứ tự ca (76 lần chuyển nhãn giữa 164 cặp ca liền kề), nhưng labeler có thể đã suy được ý đồ từ thứ tự và mô tả; giới hạn này đã được ghi trong `labels.json`.

## 5. Cách tính Xanh sai [ĐÃ XÁC MINH đọc `scoring.py`]

- Xanh sai: kết quả trả về Xanh trong khi nhãn khác Xanh, **kể cả nhãn 422**.
- Response không phải 200/422, hoặc sai `policy_version`, không được chấm: bị tính sai, không bao giờ tính là Xanh.
- Ca thiếu kết quả bị tính sai.
- Mới thêm ở T-33, chỉ để báo cáo, không đổi định nghĩa: CI, mẫu số 128, danh sách Xanh-khác-lý-do.

## 6. Thay đổi tooling trong T-33

Không đụng eval đã freeze, policy hay contract.
- `scripts/run_eval.py`: ghi stdout/stderr bằng UTF-8. Trước đây crash `UnicodeEncodeError` khi pipe trên Windows cp1252. Script cũng truyền mode của từng ca vào bước chấm.
- `src/fraudweave/eval/scoring.py`: thêm `clopper_pearson` (tính trong log-space, không tràn số với n lớn), mẫu số Xanh sai, "Xanh thiếu lý do đã gán nhãn", bảng theo mode, topic và loại nhiễu (có ghi chú một ca có thể ở nhiều dòng). Mọi dòng cũ giữ nguyên.
- Test: `tests/unit/test_eval_scoring.py` (8 test mới, gồm n=2000), `tests/unit/test_run_eval_script.py` (mới: hồi quy lỗi encoding cp1252 và stream không có `reconfigure`).
- Review độc lập (`code-reviewer`): PASS, 0 blocker. Should-fix tràn số khi n > ~1.030 và 4 nit đã sửa; Opus verify lại.
- Agent chạy không DB: full `-W error` 1841 pass / 343 skip, ruff sạch, không file nào trong `contracts/` đổi. Lần chạy eval trên Postgres sandbox ở mục 2 dùng bản trước khi sửa should-fix; phần sửa chỉ đổi cách tính CI cho n lớn và nhãn dòng report, không đổi số liệu ở n=165.

## 7. Tái lập

Chạy trong `safetransfer/`, với `FW_TEST_DATABASE_URL` trỏ tới DB `*_test` rỗng đã migrate:

```powershell
# Script cần DB _test RỖNG đã migrate (ví dụ alembic upgrade head với DATABASE_URL trỏ tạm vào DB _test).
# Script và test đều seed dữ liệu vào DB: chạy script trước, hoặc dọn bảng trước khi chạy script.
uv run --env-file .env python scripts/run_eval.py         # report: out\eval\report.md
uv run --env-file .env pytest tests/golden/test_eval_set.py tests/golden/test_eval_runner.py -W error -q
```

Runner từ chối chạy nếu eval chưa freeze, file bị đổi, `POLICY_VERSION` khác `st-policy-0.2`, hoặc DB không rỗng hay không có đuôi `_test`.

## 8. Nghiệm thu (02/12) — T-33 DONE

**Postgres local của TV3** [TV3 BÁO], dùng `--basetemp` riêng (lỗi WinError 5 là do môi trường, không sửa code):
- Targeted (`tests/golden/test_eval_set.py`, `tests/golden/test_eval_runner.py`, `tests/unit/test_eval_scoring.py`, `tests/unit/test_run_eval_script.py`, `-W error -v`): **21 pass, 0 fail, 0 error, 0 skip**, 19,69 s.
- Full regression: **2181 pass, 3 skip, 0 fail, 0 error**, 494,43 s.
- 3 skip đều ở `tests/golden/test_live_isolation.py:55` ("green needs a claim; covered by test_transfer_golden"): skip có chủ đích từ T-22a, vì ca Xanh ở live không tồn tại với dữ liệu synthetic. Không phải skip do thiếu Postgres, không nằm trong tiêu chí của T-33. Giống hệt 3 skip ở các lần full regression trước (T-29, T-31).

**Agent** [ĐÃ XÁC MINH]:
- `ruff check .`: sạch.
- `ruff format --check .`: 145 file đã format.
- Chạy lại `scripts/run_eval.py` bằng **code cuối cùng** (sau khi sửa should-fix) trên DB `_test` rỗng, cô lập (Postgres sandbox riêng, cổng 55432, không đụng DB T-34 của TV3): 165/165, 0 Xanh sai, không drift. Output đầy đủ ở phụ lục.
- Chạy qua pipe, không cần `PYTHONIOENCODING`.

**Freeze baseline `st-policy-0.2`** (D-104):
- Code: `922bf3e` + commit T-33 (TV3 commit).
- Git blob: `contracts/fixtures/eval/FREEZE.json` `936d54becdb2`, `labels.json` `e08ec6a65acb`, `cases.json` `a741b7d08742`.
- SHA-256 report runner (16 ký tự đầu): `529c0850274f9560`.
- Khi T-41 freeze eval cho 0.3, bản r2 phải được chụp nguyên vào `contracts/fixtures/eval_history/` (như r1). Báo cáo này không bị sửa.

**Hệ quả với T-39** [ĐÃ XÁC MINH đọc dữ liệu]:
- EV-113, EV-114 và EV-121 có nhãn `422 unknown_bank` với HDBank (970437).
- Sau khi T-39 thêm HDBank, chạy lại eval 0.2 sẽ báo drift (`bank_aliases.json`) và 3 ca này sai.
- Đó là thay đổi chủ ý của sản phẩm, không làm baseline này mất giá trị. Kết quả hợp lệ của 0.2 là kết quả ở trên, chụp trước T-39.

## Phụ lục — output `scripts/run_eval.py` (code cuối, DB cô lập)

```text
> synthetic, không phải hiệu năng thực tế (synthetic evaluation, AI-assisted labels, not real-world performance)

# SafeTransfer eval (T-24)

- Policy: `st-policy-0.2`; evaluation instant (fixed): `2026-12-01T00:00:00+07:00`
- Labels: AI-assisted. Two AI labelers (same model family, fresh context, no code) wrote them from the written decision table; TV3 adjudicated with AI support: 1 initial labeler disagreement(s) decided, 1 post-freeze label correction(s) (labels revision 2). Not human-only labeling; the labelers may have inferred intent from case order
- Labeler agreement before adjudication: 99.4% (164/165), Cohen's kappa 0.992
- Cases with input noise: 42.4% (70/165)
- Product files changed since the freeze (drift): none

| Metric | Value | Target |
| --- | --- | --- |
| Accuracy | 100.0% (165/165) | >= 95% |
| Accuracy 95% CI (Clopper-Pearson) | 97.8% to 100.0% | |
| False green | 0 | 0 |
| False green rate (scored cases only) | 0/128 non-green labels, 95% CI upper bound 2.84% | |
| False red | 0 | (reported) |
| Valid-input accuracy (label 200) | 100.0% (147/147) | |
| Invalid-input accuracy (label 422) | 100.0% (18/18) | |
| Clean-input accuracy | 100.0% (95/95) | |
| Noisy-input accuracy | 100.0% (70/70) | |
| Action match (correct 200 cases) | 100.0% (147/147) | |
| Codes match (correct 200 cases) | 100.0% (147/147) | |

Result: PASS (false green: none; wrong: none; false red: none)

Green missing a labelled reason (not counted wrong): none

## Accuracy by mode

| Mode | Accuracy |
| --- | --- |
| demo | 100.0% (149/149) |
| live | 100.0% (16/16) |

## Accuracy by topic

| Topic | Accuracy |
| --- | --- |
| amount | 100.0% (1/1) |
| binding | 100.0% (21/21) |
| empty_claim | 100.0% (1/1) |
| evidence | 100.0% (38/38) |
| group | 100.0% (28/28) |
| holder | 100.0% (28/28) |
| invalid | 100.0% (17/17) |
| lifecycle | 100.0% (14/14) |
| live | 100.0% (16/16) |
| memo | 100.0% (1/1) |
| near_match | 100.0% (8/8) |
| never_asks | 100.0% (9/9) |
| org_claim | 100.0% (30/30) |
| org_id | 100.0% (2/2) |
| precedence | 100.0% (12/12) |
| qr | 100.0% (16/16) |
| role | 100.0% (26/26) |
| screening | 100.0% (6/6) |
| simulation | 100.0% (6/6) |
| typo_org | 100.0% (3/3) |
| unresolved_org | 100.0% (9/9) |
| unseen | 100.0% (21/21) |

A case can appear in several rows.

## Accuracy by noise kind

| Noise kind | Accuracy |
| --- | --- |
| bad_length | 100.0% (2/2) |
| bank_alias | 100.0% (22/22) |
| case | 100.0% (19/19) |
| no_diacritics | 100.0% (3/3) |
| qr_bad_crc | 100.0% (3/3) |
| separators | 100.0% (13/13) |
| typo_org | 100.0% (3/3) |
| whitespace | 100.0% (9/9) |
| wrong_bank | 100.0% (8/8) |

A case can appear in several rows.

## Confusion (label -> observed)

| Label | Observed | Cases |
| --- | --- | --- |
| 200:amber | 200:amber | 23 |
| 200:green | 200:green | 37 |
| 200:grey | 200:grey | 29 |
| 200:red | 200:red | 58 |
| 422:invalid_qr | 422:invalid_qr | 4 |
| 422:invalid_recipient | 422:invalid_recipient | 9 |
| 422:unknown_bank | 422:unknown_bank | 5 |
```
