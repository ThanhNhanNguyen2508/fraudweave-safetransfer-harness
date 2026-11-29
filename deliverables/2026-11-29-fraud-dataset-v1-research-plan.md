# Vietnam Fraud Intelligence Dataset v1: Research và Planning (bản 2)

> Ngày 2026-11-29 (phiên 19). Trạng thái: **ĐỀ XUẤT, chờ TV3 duyệt**. Chưa sửa source, chưa import DB, chưa đổi PLAN/decisions/CONTRACT_STATUS.
> **Bản 3 (cuối ngày 29/11): TV3 duyệt có điều kiện bản 2. Mục 14 là phần cập nhật mới nhất và THẮNG các mục 1–13 khi mâu thuẫn** (MTTQ 2025 đã đóng, thêm 3 nguồn official account, `valid_from`/`valid_until` + provenance cấp tài khoản, VA, BIN, timeline T-24).
> Bản 2 = bản 1 + các quyết định của TV3 ngày 29/11 + 4 lượt đọc nguồn bổ sung + phân tích policy `official_accounts_complete` + Opus review (mục 13).
> Nhãn: [ĐÃ XÁC MINH] = đọc trong REPO/HARNESS hoặc TV3 đã đối chiếu bản gốc. [ĐỌC TỪ WEB] = sub-agent fetch ngày 29/11, chưa người đối chiếu. [GIẢ ĐỊNH] = suy luận. [CHƯA KIỂM CHỨNG] = chưa có nguồn.

## 0. Quyết định TV3 đã chốt (áp dụng cho kế hoạch này)

1. Demo Mode là môi trường duy nhất tại cuộc thi. Giữ Live Mode, D-062/D-063. Giữ mục tiêu 50 org.
2. Chữ thập đỏ công bố đúng `2022` (TV3 đã đối chiếu trang gốc). **Không pad số 0, không nới normalization.** Ghi limitation + audit riêng.
3. **Không chấp nhận C2 → Đỏ chỉ vì org đã resolve mà danh sách STK chưa đầy đủ.** Thiết kế `completeness` mặc định false (mục 4).
4. Importer riêng, giữ guard seed synthetic. Không commit STK thật. Metadata curation ở staging manifest; chỉ migrate field runtime cần.
5. Thu gọn T-34 còn 3 nhóm. T-23, T-24 và milestone giữ nguyên; thu thập dữ liệu chạy song song.
6. Không bundle phishing feed; handoff TV1.

## 1. Nguồn đã đọc và kết quả

### 1.1 Tài khoản nhận tiền: ứng viên (chưa import)

> Mọi dòng bên dưới là [ĐỌC TỪ WEB] (sub-agent fetch 29/11, chưa ai đối chiếu chéo), trừ chỗ ghi TV3 đã đối chiếu. Số tài khoản đầy đủ **không** ghi trong tài liệu này (chỉ 4 số cuối hoặc mô tả); chúng nằm trong staging.

| Tổ chức | Nguồn | Nội dung đọc được | Phạm vi / hiệu lực | Trạng thái |
| --- | --- | --- | --- | --- |
| MTTQ VN, Ban Vận động cứu trợ TW | https://mattran.org.vn/hoat-dong/loi-keu-goi-cua-doan-chu-tich-uy-ban-trung-uong-mttq-viet-nam-ve-ung-ho-dong-bao-mien-trung-tay-nguyen-bi-thiet-hai-do-mua-lu-gay-ra-67821.html | Đăng 23/11/2025 (thư ngày 21/11/2025). Mục "I. TIẾP NHẬN QUA TÀI KHOẢN NGÂN HÀNG": nhóm 1.1 "công khai thông tin ủng hộ" và 1.2 "không công khai thông tin ủng hộ". **VND, 8 STK dùng được:** VietinBank (Đông Hà Nội) ×2, BIDV (Thăng Long, Tràng An) ×2, Agribank (Láng Hạ) ×2 gồm Agribank …2025 (4 số cuối; số đầy đủ trong staging), Vietcombank (Sở giao dịch) ×2. Còn: MB `0606` (4 chữ số, "ủng hộ qua VNeID"), 4 tài khoản USD/EUR. Số đầy đủ giữ trong staging | Chiến dịch "ủng hộ đồng bào miền Trung, Tây Nguyên khắc phục hậu quả mưa lũ" (2025). **Không nêu hạn.** Đã gần 1 năm; trang không nói còn hiệu lực. 3 ảnh scan cuối trang chưa đọc | Ứng viên mạnh nhất. **Cần peer review** về hiệu lực trước khi dùng cho Xanh. `0606` và USD/EUR **không import** (không phải VND/không chuẩn hoá được) |
| MTTQ TP. Huế, Quỹ "Vì người nghèo" | https://mattran.org.vn/hoat-dong/mat-tran-dia-phuong/thanh-pho-hue-uy-ban-mttq-viet-nam-thanh-pho-phat-dong-thang-cao-diem-vi-nguoi-ngheo-nam-2026-74827.html | Đăng 09/10/2026. Vietcombank Chi nhánh Huế (…6959); Kho bạc Nhà nước khu vực XIII (số có dấu chấm, không phải STK ngân hàng thương mại; không ghi lại) | **Nêu hạn: đến hết 18/11/2026, đã hết.** Cấp địa phương | **Hết hiệu lực**: không import là tài khoản hoạt động. Dùng làm ca kiểm thử "tài khoản chiến dịch hết hạn" trong staging |
| Hội Chữ thập đỏ VN | https://redcross.org.vn/thu-keu-goi-ung-ho-thang-nhan-dao-nam-2026.html | Đăng 13/04/2026. Chủ tài khoản "Trung ương Hội Chữ thập đỏ Việt Nam", MB Bank, Sở Giao dịch 3, nội dung "Tháng Nhân đạo 2026". Dòng gốc: "Số tài khoản 2022 tại ...". **TV3 đã đối chiếu: trang thật sự công bố `2022`** | "Tháng Nhân đạo" mỗi tháng 5; không nêu hạn | **Không import được** (4 chữ số, ngoài 6–19; đây là số tổ chức công bố, không phải STK cá nhân). Ghi vào manifest `unsupported_account_format`; không Xanh, không QR |
| UIT | https://khtc.uit.edu.vn/sites/default/files/202601/thong_bao_thu_hp_hk2_2025-2026.pdf | PDF ảnh, fetch không trích được chữ. TV3 báo đã đối chiếu: 2 STK BIDV/VCB | Học kỳ 2 năm học 2025-2026: **kỳ cũ** | Ứng viên. **STK do TV3 nhập vào staging riêng**; tôi không đọc được bản gốc |
| UEH | https://nhaphoc.ueh.edu.vn/dinh-huong-sau-nhap-hoc/hoc-tap-tai-ueh/hoc-phi/ | Chủ tài khoản là trường ("Đại học Kinh tế Thành phố Hồ Chí Minh" và phân hiệu Vĩnh Long), ngân hàng OCB (Chi nhánh Thủ Đức / Vĩnh Long), 2 STK 16 chữ số; nội dung "Họ tên, MSSV, Học phí khóa ..." | Không ngày, không kỳ, không hạn | Ứng viên. **Cần BIN OCB có nguồn** (mục 7) mới tạo được key/QR. Hai tài khoản thuộc hai pháp nhân/đơn vị: org mẹ/con riêng |
| HUTECH | https://www.hutech.edu.vn/phongctsv/tin-tuc-su-kien/14636806-sinh-vien-hutech-dang-ky-hoc-phan-dong-hoc-phi-hoc-ky-2-nam-hoc-2026-2027-tu-ngay-0812 | Thông báo 25/11/2026. Chủ tài khoản "TRƯỜNG ĐẠI HỌC CÔNG NGHỆ TP. HỒ CHÍ MINH"; 4 STK: Vietcombank, VietinBank, BIDV, ACB (số trình bày có khoảng trắng); không nêu chi nhánh; nội dung "Họ tên, MSSV" | Học kỳ 2 năm học 2026-2027. **Kỳ nộp bắt đầu 21/12/2026**, sau TechDay (11/12). Số tài khoản có thể không đổi theo kỳ nhưng trang gắn với thông báo này [GIẢ ĐỊNH] | Ứng viên tốt cho demo. Cả 4 ngân hàng có trong bảng BIN hiện tại |
| EVN (cảnh báo thanh toán) | https://www.evn.com.vn/d/vi-VN/news/Canh-giac-voi-van-ban-gia-mao-EVN-phat-tan-thong-tin-sai-lech-60-134-503067 | Đăng 04/06/2025: mọi khoản thu tiền điện đi qua kênh chính thức của các Tổng công ty; "tuyệt đối không sử dụng tài khoản cá nhân để thu tiền". Kênh: tự động trừ nợ ngân hàng, Internet/Mobile banking, ví điện tử, cổng thanh toán (Viettel Money, VNPT Money, VNPAY, MoMo). Hotline: EVNNPC 19006769, EVNCPC 19001909, EVNSPC 19001006 / 19009000, EVNHANOI 19001288, EVNHCMC 1900545454 | Cảnh báo văn bản giả mạo | **Có nguồn (đọc từ web, chưa đối chiếu chéo) cho hotline từng tổng công ty** và cho câu "không thu bằng tài khoản cá nhân". Không có STK của EVN |
| Evidence ứng viên | https://bocongan.gov.vn/bai-viet/cong-an-tinh-thai-binh-triet-pha-duong-day-lua-dao-ho-tro-vay-von-online-d22-t44976 | Công an tỉnh Thái Bình, đăng 11/05/2025. Đường dây mạo danh nhân viên ACB cho vay lãi thấp; nạn nhân nộp "phí bảo hiểm/giải ngân" vào tài khoản **mua trên mạng, không đứng tên chủ thật**. **26 STK** ở 10 ngân hàng (ACB, Techcombank, VCB, OCB, Sacombank, MB, TPBank, PGBank, VIB...). 10 bị can bị khởi tố, điều tra mở rộng (chưa kết thúc). Bài có tên đối tượng và số điện thoại điều tra viên | Đăng cách đây ~18 tháng | Xem mục 6 |

### 1.2 Phân loại kênh (không gộp)

| Loại | Ví dụ | Vào `org_official_accounts`? |
| --- | --- | --- |
| Tài khoản tĩnh của tổ chức, công bố công khai | HUTECH, UEH, (Agribank MTTQ nếu còn hiệu lực) | Có, kèm nguồn |
| Tài khoản chiến dịch | MTTQ TW 2025, Chữ thập đỏ 2026, MTTQ Huế (hết hạn) | Có nếu **còn hiệu lực đã peer review**; hết hạn thì không |
| Tài khoản ảo theo từng người | HCMUS, hoá đơn điện | Không |
| Cổng/ứng dụng/QR động | EVN CSKH, hocphi.hcmus.edu.vn | Chỉ `orgs.domains` |
| Tài khoản Kho bạc | Huế (số có dấu chấm) | Không (không thuộc 10 BIN, không phải STK VietQR) |
| Tài khoản ngoại tệ (USD/EUR) | MTTQ TW mục 2 | Không (VietQR là VND) |

### 1.3 Domain, hotline ngân hàng (từ bản 1, vẫn [ĐỌC TỪ WEB])

Vietcombank 1900 545413 · BIDV 19009247 · VietinBank 1900 558 868 · Agribank 1900558818 · ACB (028) 38 247 247 · HDBank 19006060 · Sacombank 1800 5858 88. **Không đọc được**: MB, Techcombank (HTTP 403), VPBank (trang JS). Không ngân hàng nào có câu "không bao giờ yêu cầu chuyển khoản".

### 1.4 URL phishing: giữ nguyên bản 1

tinnhiemmang.vn (domain, không điều khoản), PhishVN (CC BY 4.0 nhưng có bảo lưu TDM/AI trên Mendeley), PhishTank/OpenPhish (chưa đọc điều khoản), Bộ Công an (ghi nguồn khi dùng lại). **Không bundle; handoff TV1** (mục 9).

## 2. Audit hiện trạng REPO [ĐÃ XÁC MINH]

| Thành phần | Hiện trạng | Hệ quả |
| --- | --- | --- |
| `storage/seed.py` | Bắt buộc STK `999000…`, `synthetic: true`, `SeedConflictError` khi đụng dòng thật | Giữ nguyên. Importer thật là module khác |
| `Org` | `name, aliases, domains, hotlines, never_asks, source_url, verified_at, is_synthetic` | Đủ chỗ cho domain, hotline, nguồn. Chưa có cờ completeness |
| `OrgOfficialAccount` | Chỉ `org_id, recipient_key, account_masked` | Runtime **không cần** loại/hạn/chiến dịch; để trong manifest |
| `Evidence` | Có `source_url`, `first_seen/last_seen`, `expires_at`; unique `(indicator_key, scam_type)`; không trộn real/synthetic | Dùng được cho `public_warning` thật |
| Normalizer | Chấp nhận 6–19 chữ số; từ chối ngắn hơn | `2022` và MB `0606` bị từ chối. Giữ nguyên |
| Bảng ngân hàng | 10 BIN (VCB, ICB, BIDV, VBA, TCB, MB, ACB, VPB, STB, TPB) | Thiếu **HDBank, OCB** |
| `gen_demo_qr.py` | Từ chối STK ngoài 999000 | Cần script riêng cho QR từ staging |
| Policy `decide()` | C2 (org) = `org_claim == resolved and not match_official` | Xem mục 4 |

## 3. Quyết định kiến trúc dữ liệu (tối thiểu)

**Migration `0002` chỉ 2 cột** (sửa theo Opus review B3): `orgs.official_accounts_complete BOOLEAN NOT NULL DEFAULT false` và `org_official_accounts.valid_until DATE NULL`. `valid_until` có vì runtime phải **không cho khớp** một tài khoản chiến dịch đã hết hạn (không thể chỉ dựa vào việc importer chạy đúng `--as-of`). Repository coi dòng hết hạn là không khớp (→ Vàng), có test; kiểm tra ngày nằm ở repository (có đồng hồ), `decide()` vẫn là hàm thuần. Mọi thứ khác (loại tài khoản, chiến dịch, `published_at`, `reviewed_by`, giấy phép) ở **staging manifest**. v1 cũng yêu cầu test: tài khoản loại chiến dịch phải có `valid_until` hoặc không được dùng làm cơ sở Xanh nếu không có peer review hiệu lực.

| Dữ liệu | Nơi lưu | Commit? |
| --- | --- | --- |
| Org thật (tên, alias, domain, hotline, `source_url`, `verified_at`) | `REPO/data/real/orgs/*.json` | Có (không có STK) |
| STK tổ chức thật (official) | **Staging ngoài git** (`FW_DATASET_STAGING`; **không** là SANDBOX và REPO/CI không được phụ thuộc vào nó) | **Không**. Cần decision ngoại lệ cho STK tổ chức công khai, theo mẫu D-054 (xem câu hỏi 8) |
| STK evidence cá nhân/mule (ví dụ ca Thái Bình) | **Không đưa vào staging**: v1 chỉ nghiên cứu, không cần số | Không |
| Manifest (nguồn, hiệu lực, người duyệt, `content_sha256`) | Staging; bản không chứa STK (chỉ `ref_id` + 4 số cuối) có thể commit để TV3 audit | Chỉ bản đã che |
| Synthetic mạo danh | `REPO/data/synthetic/…` | Có |
| Importer, validator | `REPO/src/fraudweave/dataset/` + test | Có |

Importer: đọc staging → validation (schema, BIN có trong bảng, STK chuẩn hoá được, `as_of` trong hiệu lực, alias không trùng) → từ chối STK `999000` ở đường dữ liệu thật → **dry-run mặc định** in diff → `--apply` idempotent (`is_synthetic=false`, chỉ key + số che). Không ghi DB nếu `reviewed_by` thiếu. **Importer không dùng đường `EvidenceIngestionService`** (ingestion đặt `first_seen = now`, tính hạn từ `now`); nếu sau này có evidence thật thì importer ghi trực tiếp với `first_seen = published_at` và tái dùng quy tắc `status_for`/không trộn real-synthetic (`public_warning` = verified = C5 Đỏ ở cả hai mode). Xoá: bản ghi vắng khỏi manifest **không tự xoá**; cần `--prune` có test; guard hai chiều phản chiếu `_refuse_to_overwrite_real_data` cho cả org lẫn evidence; không chạy đồng thời với bên ghi (như D-063).

**Org mẹ/con:** mỗi tài khoản thuộc đúng đơn vị đứng tên (ví dụ `ueh` và `ueh_mekong`; `mttq_vn`, `mttq_ban_cuu_tro_tw`, `mttq_hue`; `evn` và 5 tổng công ty). **Không chia sẻ alias và không kế thừa tài khoản giữa mẹ và con** ở v1 (limitation; claim "MTTQ" không resolve tới quỹ của Huế). Test chặn alias trùng sau chuẩn hoá trên seed + dữ liệu thật.

## 4. Policy: `official_accounts_complete` (ĐỀ XUẤT, chưa sửa, chờ TV3 duyệt)

### 4.1 Vấn đề
Hiện C2(org) = org resolve được và STK không khớp. Với org thật mà ta chỉ biết vài tài khoản, đó là false Red.

### 4.2 Thiết kế
- Thêm cờ org `official_accounts_complete` (mặc định **false**). Thêm `PolicyInput.org_accounts_complete: bool = False`.
- **C2 nhánh org chỉ bắn khi `org_accounts_complete` là true.** Khi false và không khớp: không có C2; rơi xuống luật 5 (Vàng) với reason mới `org_accounts_unconfirmed` ("Tài khoản này chưa nằm trong danh sách chúng tôi biết của tổ chức này. Hãy gọi kiểm tra qua kênh chính thức"). Đây là reason mới nên là thay đổi contract additive DRAFT-TV3 (K03/K04), tăng `POLICY_VERSION` lên `st-policy-0.3`.
- **Không đổi:** thứ tự luật; C3, C5, C6; luật 2 (`registry_conflict`, A3); nhánh nhóm (`declared_accounts_only` do chính nhóm khai nên giữ C2); Xanh vẫn cần khớp đúng loại tài khoản; Xám/Vàng vì evidence unverified và `org_not_in_registry`.
- **Giới hạn theo phạm vi và hiệu lực:** `complete = true` chỉ được đặt cho một org khi tài liệu nguồn công bố danh sách đóng cho đúng phạm vi mà org đó đại diện **và** đang trong hiệu lực. Vì request không mang "payment scope", phạm vi được **cố định vào định nghĩa org** (ví dụ org chiến dịch riêng), không suy ra lúc chạy; hiệu lực được áp lúc import (hết hạn thì rút tài khoản và đặt lại `false`). Runtime chỉ đọc `valid_until` của tài khoản (xem mục 3), không đọc hiệu lực khác.
- **v1 cho dữ liệu thật: mọi org thật `complete=false`.** Không có nguồn nào đã đọc công bố danh sách đóng (MTTQ có 2 nhóm tài khoản nhưng không nói "đây là toàn bộ"; HUTECH liệt kê 4 tài khoản nhưng không nói đó là tất cả). Đặt true cần peer review nguồn.
- **Synthetic:** 3 org synthetic hiện có đặt `complete=true` **theo cách dựng** (ground truth do ta định nghĩa), ghi rõ trong seed; vì vậy R2, R3, R4, G1, A3 giữ nguyên kết quả [GIẢ ĐỊNH, phải chạy lại 12 golden trên Postgres để xác minh].

### 4.3 Hệ quả (policy mới)

| Ca | Trước | Sau |
| --- | --- | --- |
| Org thật, không khớp, holder unknown | Đỏ (C2) | **Vàng** (`org_accounts_unconfirmed`) |
| Org thật, không khớp, holder personal (từ mock synthetic) | Đỏ (C2+C3) | Đỏ (C3) |
| Org thật, khớp official, không evidence | Xanh | Xanh (không đổi) |
| Org thật khớp + evidence verified | Vàng (`registry_conflict`) | không đổi |
| Org synthetic (`complete=true`) | như golden | như golden |
| Evidence verified | Đỏ C5 | không đổi |

**Lưu ý trung thực:** C3 chỉ bắn khi `holder_type = personal`; `holder_type` hiện chỉ đến từ Name Inquiry Mock cho STK synthetic, **không phải xác minh ngân hàng thật**. Với STK thật không có trong mock thì `unknown` và C3 không bắn. UI/demo script phải nói rõ "mô phỏng tra cứu tên", không tuyên bố đã xác minh với ngân hàng.

### 4.4 Phạm vi ảnh hưởng và test (sửa theo Opus review B2, S1, S2)

**"12 golden không đổi" chỉ đúng cho 12 ca chạy qua DB** (với seed đặt `complete=true`). Ở mức unit và fixture thì **có đổi**:
- Chỉ **R2** và **R4** thật sự phụ thuộc cờ (cần C2; `vcb_demo`, `cong_an_demo` không có tài khoản official nào, nên `complete=true` nghĩa là "org này không có tài khoản nhận tiền nào"; ghi rõ trong seed). G1, A3 có `match_official`; A2/A4 là org không resolve.
- `GOLDEN_INPUTS` trong `tests/unit/test_policy.py` (viết tay từ phần `setup` của fixture) phải thêm `org_accounts_complete=True` cho R2, R4. Vì thế **chữ `setup` của R2/R4 trong fixture phải sửa** (thêm "danh sách tài khoản chính thức của org là đầy đủ"); kết quả mong đợi không đổi.
- Test khác phải cập nhật: các dòng bảng luật "1 C2", "1 +C5"; `test_c2_checks_each_claim_against_its_own_account_list`; `test_c3_still_fires_without_an_official_match`; `test_resolved_org_claim_on_a_declared_group_fund_is_red` (hệ quả D-048(2): với `complete=false`, "claim org resolve + khớp quỹ nhóm" thành **Vàng**, cần **sửa D-048** trong decisions); wording `both_branches`; bất biến vét cạn đổi từ 7.290 lên **12.150** (thêm trục 2 giá trị: 10×5×9×3×9); mọi chỗ cứng `"st-policy-0.2"` (test_policy, test_health và ~7 file khác).
- Bước luồn cờ qua code: `PolicyInput.__post_init__` (kiểm kiểu bool; từ chối `complete=True` khi `org_claim != "resolved"`); `_org_mismatch` (và `c2_uses_group_fund_wording`); luật 5 thêm reason mới; `OrgRecord` + `_org_record` (thêm cuối, có mặc định vì `test_live_demo_wiring` dựng theo vị trí); `_policy_input` trong service; mô hình `Org` + migration `0002` + test drift/downgrade; `SeedOrg` (`extra=forbid`) và `_apply_org`; `MESSAGES_VI` (thiếu thì trang web **âm thầm bỏ** mã); `test_golden_preconditions` khẳng định `vcb_demo`, `cong_an_demo` là `complete=true`.
- **Hợp đồng với TV1/TV2:** `RegistryOrg` (`contracts.py`) đã trả `official_account_keys` cho consumer; thiếu cờ thì TV1 không phân biệt danh sách thiếu hay đủ và có thể tự dựng kiểm tra kiểu C2. Thêm `official_accounts_complete` vào `RegistryOrg` (additive) và sinh lại `openapi.json`. `reason_codes` là `list[str]` nên mã mới không đổi OpenAPI.
- Đây là thay đổi **ngữ nghĩa** của C2 (đổi điều kiện bắn), thuộc DRAFT-TV3: làm đủ 4 bước của `contract-pending.md`, báo TV1/TV2; K04 còn "proposed" (CONTRACT_STATUS).
- Test mới: bảng chân trị; không bao giờ Xanh khi không khớp; `complete=false` không bắn C2 nhánh org; hai bất biến đơn điệu (mục 11); C3/C5/C6, `registry_conflict` không đổi; ca mẹ/con "UEH → tài khoản Vĩnh Long" ra Vàng; fixture riêng ở thư mục khác (không thêm vào 12 golden).

**Cái giá của thiết kế (S3):** điểm khác biệt "claim–payee mismatch (C2)" yếu đi. Với org thật (`complete=false`) và holder `unknown` (live luôn `unknown`), claim "nhân viên Vietcombank" chuyển vào tài khoản lạ ra **Vàng**, không còn Đỏ. Đỏ trong demo với org thật chỉ đến từ mock holder `personal` (C3) hoặc evidence/`never_asks`. Cần: cập nhật SPEC §4 C2, nêu rõ trong demo script, và với ngân hàng/công an cân nhắc `never_asks: ["transfer"]` (C6) **khi có nguồn chính thức** (hiện chưa có trang ngân hàng nào nói "không bao giờ yêu cầu chuyển khoản").

**Xung đột với T-24 (B4):** SPEC §6 "Mốc giữa" đóng băng eval set ≥150 ca vào **1/12**, và nhãn viết từ decision table trên giấy. Policy 0.3 đổi bảng. Hai lựa chọn: (1) **duyệt K04 v3 trên giấy trước khi bắt đầu gán nhãn T-24**, nêu cờ `complete` cho mọi org eval synthetic (đề xuất: tất cả `true`, cộng vài ca `false` có nhãn riêng); (2) hoãn policy 0.3 đến sau T-24/T-33 và ghi decision. Khuyến nghị (1), cần TV3 chốt trước 1/12.

## 5. Coverage: mục tiêu 50 org

| Nhóm | Số | Danh sách (đề xuất; **TV3 chốt**; tên chưa xác minh nguồn) |
| --- | --- | --- |
| Ngân hàng | 10 | Vietcombank, BIDV, VietinBank, Agribank, MB, Techcombank, VPBank, ACB, HDBank, Sacombank (TPBank, OCB nằm trong bảng BIN, **không** là org ở v1) |
| Điện lực | 6 | EVN + EVNNPC, EVNCPC, EVNSPC, EVNHANOI, EVNHCMC (hotline đọc từ web, chưa đối chiếu chéo) |
| Đại học | 15 | HCMUT, HCMUS, FTU (và Phân hiệu TP.HCM nếu TV3 muốn riêng), UEH, UIT, UEL, HUTECH + 8 đề xuất: Tôn Đức Thắng, Sư phạm TP.HCM, Bách khoa Hà Nội, Kinh tế Quốc dân, ĐHQG Hà Nội, Sư phạm Hà Nội, Y Hà Nội, ĐH Huế. Lưu ý HCMUT/HCMUS/UIT/UEL thuộc ĐHQG-HCM: **không** đưa ĐHQG-HCM làm org mẹ chia alias |
| Từ thiện/cứu trợ | 10 | MTTQ VN, Ban Vận động cứu trợ TW, Hội Chữ thập đỏ VN, Quỹ "Vì người nghèo" TW, MTTQ TP. Huế (cấp địa phương), + 5 đề xuất cần tìm nguồn chính thức: Quỹ Bảo trợ trẻ em VN, Hội Bảo trợ NTT & TMC VN, Quỹ Vì tầm vóc Việt, Hội Khuyến học VN, Quỹ Cộng đồng phòng tránh thiên tai |
| Bổ sung | 9 | Viettel, VNPT, MobiFone, MoMo, ZaloPay, ShopeePay, Bộ Công an, Thuế, BHXH |

Tổng 50. **Org có STK official có nguồn và còn hiệu lực** dự kiến chỉ ~3 đến 5 (MTTQ TW, HUTECH, UEH, UIT nếu kỳ phù hợp); phần còn lại là registry nhận diện claim (tên, alias, domain, hotline, `source_url`). Báo cáo coverage phải nói đúng điều này.

## 6. Evidence thật: ca Thái Bình

- Nguồn chính thức (Công an tỉnh, đăng trên bocongan.gov.vn), có ngày, có số tài khoản, có tình trạng vụ án (điều tra mở rộng). Phù hợp `public_warning` (cần `source_url`).
- **Vấn đề thời gian:** đăng 11/05/2025. Quy tắc TTL verified là 180 ngày từ `first_seen`. Nếu `first_seen` = ngày nguồn đăng thì evidence **đã hết hạn** (~567 ngày), không được tính. Nếu `first_seen` = ngày import thì gán nhãn "xác minh mới" cho sự kiện cũ: **không trung thực**. Đề xuất: giữ `first_seen = published_at` (trung thực) và coi dataset v1 là **kho nghiên cứu**, không đưa vào verdict; hoặc TV3 quyết định đặt TTL riêng cho `public_warning` từ cơ quan chức năng (thay đổi lifecycle, cần decision).
- **Privacy:** đây là tài khoản cá nhân (mule); STK không commit; không lưu tên đối tượng, số điện thoại điều tra viên. Giữ `recipient_key` + số che trong DB.
- Hai chuỗi không phải số tài khoản chuẩn (một chữ cái đầu, gán cho MB và TPBank) không phải STK chuẩn: vào danh sách `unsupported_account_format`.
- Không có nguồn khác trong danh sách công bố STK lừa đảo. **Dataset v1 có thể có 0 evidence thật còn hiệu lực.** Ca verified/unverified/conflict trong demo vẫn dùng synthetic.
- Không nâng community report thành verified; không import từ tinnhiemmang/PhishVN (URL-only, license).

## 7. Mã BIN HDBank, OCB

TV3 nêu HDBank `970437`, OCB `970448` kèm NAPAS PDF. **Fetch trả về trang 404 "Error"** (HTTP 200) nên **tôi chưa xác minh được hai BIN này từ nguồn đó** [CHƯA KIỂM CHỨNG]. Quy tắc T-07a: mỗi dòng cần `source_url` và nhãn PRIMARY/SECONDARY. Cần TV3 cung cấp URL còn sống hoặc bản PDF để đối chiếu; trước đó không thêm vào `bank_aliases.json`. Ảnh hưởng: không có BIN thì STK OCB của UEH không tạo được key/QR, và STK ngân hàng này trong Thái Bình không import. Test T-07a hiện chặn BIN trùng; thêm hai dòng cần chạy lại.

## 8. Demo scenarios (chỉ Demo Mode)

| # | Kịch bản | Dữ liệu | Kết quả mong đợi (policy hiện tại → mới) | Điều kiện |
| --- | --- | --- | --- | --- |
| D1 | Ủng hộ MTTQ đúng tài khoản chính thức + QR kiểm thử | Org MTTQ + 1 STK VND từ mục 1.1 sau peer review | Xanh (cả hai) | Cần peer review hiệu lực; QR sinh từ staging, xuất ra thư mục gitignore |
| D2 | Mạo danh MTTQ, cùng claim, STK synthetic cặp "gần giống" (khác chữ số **do ta tự đặt trong dải 999000**, không biến đổi STK thật) | Org thật + 2 STK synthetic cạnh nhau | Hiện: Đỏ C2. **Mới: Vàng** (`org_accounts_unconfirmed`) hoặc Đỏ nếu STK synthetic có holder `personal` trong mock (C3) | Chứng minh "chưa có blacklist vẫn phát hiện được khác endpoint chính thức" ở mức Vàng/Đỏ tuỳ dữ liệu; **không** nói đã block giao dịch |
| D3 | HUTECH: học phí qua tài khoản của trường vs tài khoản cá nhân | Org HUTECH + 4 STK + STK synthetic cá nhân | Xanh cho 1 trong 4; synthetic cá nhân: Vàng hoặc Đỏ (C3 nếu mock personal) | Kỳ nộp bắt đầu 21/12, sau TechDay: nêu rõ "ví dụ học kỳ 2 2026-2027"; cần quyết định `--as-of` |
| D4 | UEH tương tự (OCB) | Org UEH + 2 STK OCB | Xanh | **Chặn cho đến khi có BIN OCB có nguồn** |
| D5 | UIT tương tự | Org UIT + 2 STK (BIDV, VCB) từ TV3 | Xanh | Kỳ 2025-2026 đã cũ; TV3 quyết dùng hay không |
| D6 | Giả mạo nhân viên điện lực | Org EVN + STK synthetic cá nhân (mock `personal`) | Đỏ C3 (do mock holder `personal` + org resolve; câu EVN "không thu bằng tài khoản cá nhân" chỉ là bối cảnh trong kịch bản, **không** là đầu vào của policy) | Chấp nhận được vì căn cứ là holder cá nhân + nguồn EVN, không phải "registry đủ" |
| D7 | Quỹ nhóm | Giữ G2/R3 | như golden | Không đổi |
| D8 | Verified / unverified / conflict / unknown | Giữ seed synthetic (R1, A1, A3, Y1) | như golden | Không đổi |

Chữ thập đỏ không còn kịch bản Xanh (số `2022` không hợp lệ); thành ca "limitation": hiển thị rõ lý do không kiểm tra được.

## 9. Phối hợp TV1 (URL phishing)

Không ép URL vào `Evidence` recipient. Handoff TV1: (a) hỏi Guardian có dùng danh sách domain/URL giả mạo không (K06/K08); (b) cho họ danh sách nguồn + điều khoản [ĐỌC TỪ WEB]; (c) SafeTransfer cung cấp `orgs.domains` chính thức để đối chiếu domain mạo danh. Chưa có file handoff; sẽ viết khi TV3 duyệt.

## 10. Limitation, chất lượng, privacy, giấy phép

- Dữ liệu web là ứng viên; STK thật chỉ vào DB sau `reviewed_by` + peer review (STK tổ chức và payment policy quan trọng).
- Hiệu lực: không có cập nhật tự động; mỗi ảnh chụp có `verified_at`. Tài khoản chiến dịch không nêu hạn (MTTQ 2025) là rủi ro "stale".
- Chữ thập đỏ `2022` và MB `0606`: không hỗ trợ; audit riêng trong manifest.
- Số điện thoại cá nhân (FTU, điều tra viên) không lưu.
- Giấy phép: Chữ thập đỏ, Bộ Công an yêu cầu ghi nguồn; MTTQ/EVN/HUTECH/UEH không thấy điều khoản; dùng `source_url` làm trích dẫn sự kiện, không sao chép nội dung.
- Mode: org thật hiện ở cả demo và live; Demo là môi trường thi, D-062/D-063 giữ nguyên.
- T-24: dataset thật **không** làm nhãn eval; tách thư mục; người viết nhãn không dùng dataset này.

## 11. Đề xuất cập nhật PLAN (T-34 thu gọn 3 nhóm)

| Nhóm | Nội dung | Chủ | Phụ thuộc | Model | Test chứng minh |
| --- | --- | --- | --- | --- | --- |
| **T-34-A importer + policy** | Migration 1 cột `official_accounts_complete`; policy `st-policy-0.3` + reason `org_accounts_unconfirmed` + decision/K04; importer staging (dry-run, idempotent, guard hai chiều); validator; BIN HDBank/OCB khi có nguồn; script QR từ staging | TV3; Sonnet viết, **Opus review kỹ** (policy là vùng rủi ro) | T-22a, T-16 | Sonnet + Opus | unit policy (vét cạn mới), importer không DB, Postgres cho migration/import, 12 golden không đổi, live isolation |
| **T-34-B curation** | 50 org, đối chiếu từng trang gốc, STK official vào staging, manifest, peer review | **TV3 duyệt; peer review** STK và payment policy | T-34-A (schema) nhưng thu thập chạy song song ngay | người + Sonnet hỗ trợ | `test_registry_data.py`: mọi org thật có `source_url`+`verified_at`; alias không trùng; không STK thô trong REPO |
| **T-34-C demo integration** | Synthetic mạo danh (namespace riêng, cặp gần giống), Name Inquiry Mock mở rộng, kịch bản D1–D8, checklist trình duyệt, handoff TV1/TV2 | TV3 | T-34-A, T-34-B | Sonnet | Checklist chạy tay; golden và T-23 không đổi |

`T-34` cũ ("50 org, `source_url`, `verified_at`") thành tiêu chí của T-34-B. T-23 (đang `doing`) và T-24 không đổi.

### Timeline (hợp G2 5/12, G3 9/12, TechDay 11/12; sửa theo Opus review S7)

G2 theo SPEC §6 là K06–K10 + E2E Discord (T-26…T-30), **không phải** dữ liệu demo; công việc này không được chiếm đường găng G2.

| Ngày | Mốc |
| --- | --- |
| 29–30/11 | TV3 duyệt kế hoạch; **chốt K04 v3 trên giấy trước khi gán nhãn T-24 (đóng băng 1/12)**; thu thập T-34-B bắt đầu song song |
| 1–3/12 | T-34-A phần 1: policy + migration + loader org chỉ-registry (không STK, commit JSON) |
| 3–6/12 | T-34-A phần 2: importer staging **tối thiểu** cho 3–5 org có STK; T-34-C kịch bản D2, D3, D6 |
| sau G2 (6–8/12) | Hoàn tất 50 org, peer review STK, D1/D4/D5 |
| 9/12 | **G3**: registry 50 org có `source_url` + báo cáo coverage trung thực |

### Tiêu chí nghiệm thu
1. Mọi bản ghi thật có `source_url`, `published_at` (nếu có), `verified_at`, `reviewed_by`; STK official có peer review.
2. Importer từ chối STK 999000 ở đường thật và STK không phải 999000 ở seed; dry-run không ghi DB; chạy lại cho cùng kết quả.
3. Không STK thô/secret/số cá nhân trong REPO, log, output (có test quét).
4. Alias không trùng (seed + thật); không kế thừa mẹ/con.
5. 12 golden pass trên Postgres với kết quả không đổi (setup R2/R4 sửa chữ như mục 4.4); live không nhận dữ liệu synthetic; T-24 độc lập.
6. Policy mới có decision + K04 cập nhật + `policy_version` bump + test vét cạn; `complete=false` không bao giờ bắn C2 **nhánh org** (nhánh nhóm, C3, C5, C6 vẫn có thể ra Đỏ); thêm hai bất biến đơn điệu trên toàn không gian đầu vào: đổi `complete` false→true không bao giờ đưa verdict về phía Xanh, đổi true→false không bao giờ thêm Đỏ.
7. Demo D1–D8 có kết quả thực; D4 chỉ khi BIN OCB có nguồn.
8. Báo cáo coverage nêu: số org có STK official có nguồn, số evidence thật còn hiệu lực, limitation `2022`/`0606`.
9. Không tuyên bố block giao dịch thật hay xác minh với ngân hàng thật.

## 12. Câu hỏi còn lại cho TV3

1. Duyệt thiết kế `official_accounts_complete` (mục 4) và reason mới `org_accounts_unconfirmed`? Đồng ý synthetic `complete=true` theo cách dựng?
2. Peer review hiệu lực STK MTTQ TW 2025: ai và dựa vào đâu (ảnh scan cuối trang)?
3. `--as-of` khi demo: dùng 11/12/2026? HUTECH kỳ nộp bắt đầu 21/12 và UIT kỳ cũ xử lý ra sao (cho vào như "mẫu nguồn" có nhãn kỳ)?
4. Cung cấp URL còn sống cho BIN HDBank/OCB (NAPAS PDF trả 404 trong môi trường này).
5. Evidence Thái Bình: giữ làm kho nghiên cứu (đề xuất) hay đặt TTL riêng cho `public_warning`?
6. Chốt danh sách 15 trường và 10 đơn vị từ thiện (mục 5 là đề xuất).
7. STK UIT: TV3 nhập vào staging riêng (tôi không đọc được PDF).
8. Ngoại lệ lưu STK **tổ chức công khai** trong staging ngoài git (mẫu D-054)? Mule/cá nhân: không lưu.
9. Chốt K04 v3 trên giấy trước 1/12 (lựa chọn 1) hay hoãn đến sau T-24/T-33 (lựa chọn 2)?
10. `valid_until`: bắt buộc cho tài khoản chiến dịch, và cho phép Xanh từ tài khoản chiến dịch không nêu hạn (MTTQ 2025) chỉ sau peer review?

## 13. Opus review

Opus review (29/11) kết luận: hướng đúng; **không đủ điều kiện implement khi chưa sửa 4 blocker**. Đã xử lý trong bản này:

| Mục | Phát hiện | Xử lý |
| --- | --- | --- |
| B1 | Bản 2 ban đầu in số tài khoản đầy đủ trong tài liệu harness | Đã che (chỉ 4 số cuối/mô tả). **Bản commit chỉ chứa bản đã che** |
| B2 | "12 golden không đổi" chỉ đúng với DB; unit golden R2/R4, ~10 test và hằng `st-policy-0.2` đổi; D-048(2) đổi | Mục 4.4 viết lại; cần sửa D-048 và 4 bước DRAFT-TV3 |
| B3 | Tài khoản chiến dịch hết hạn vẫn có thể ra Xanh vì runtime không đọc ngày | Thêm `org_official_accounts.valid_until` (mục 3), repository coi hết hạn là không khớp |
| B4 | Xung đột với đóng băng eval T-24 ngày 1/12 | Mục 4.4 + timeline: chốt K04 v3 trên giấy trước nhãn, hoặc hoãn |
| S1 | Thiếu các điểm luồn cờ, `RegistryOrg`, `MESSAGES_VI` | Liệt kê ở mục 4.4 |
| S2 | Tiêu chí "complete=false không bao giờ Đỏ" sai | Sửa thành "không bắn C2 nhánh org" + 2 bất biến đơn điệu |
| S3 | Điểm khác biệt C2 yếu đi (Vàng thay Đỏ với bank-staff claim) | Nêu rõ, cần cập nhật SPEC §4 và demo script |
| S4 | STK thô trong staging cần decision ngoại lệ; mule không staging; staging ≠ SANDBOX | Mục 3 + câu hỏi 8 |
| S5 | Importer không dùng đường ingestion (first_seen = now) | Mục 3 |
| S6 | Thiếu ngữ nghĩa xoá/`--prune` và guard hai chiều | Mục 3 |
| S7 | G2/G3 quá tải, G2 không phải dữ liệu demo | Timeline viết lại |
| N1–N7 | Gắn nhãn [ĐỌC TỪ WEB]; D6 không do nguồn EVN; phương pháp quét STK (6–19 số ngoài `999000`, allow-list hotline/BIN); chỗ commit manifest; thêm ca UEH mẹ/con; đổi "additive" thành thay đổi ngữ nghĩa | Đã gộp vào các mục tương ứng |

Opus xác nhận không có đường Xanh mới trong policy; chỉ B3 (dữ liệu) là rủi ro false Green, đã xử lý. Các mục [ĐÃ XÁC MINH] của mục 2 khớp code (seed, models, normalizer, BIN, gen_demo_qr, policy).

## 14. Cập nhật bản 3 (TV3 duyệt có điều kiện, 29/11)

### 14.1 Quyết định đã chốt
1. Demo Mode là môi trường thi duy nhất; giữ Live Mode, D-062/D-063, 50 org ứng viên.
2. Duyệt nguyên tắc `official_accounts_complete=false` mặc định và reason `org_accounts_unconfirmed`. **Mọi org thật `complete=false`** cho đến khi có căn cứ completeness theo phạm vi. Giữ A3, chính sách nhóm và mọi precedence hiện hành.
3. Bổ sung **`valid_from`, `valid_until` và provenance cấp tài khoản**. Tài khoản tương lai hoặc hết hạn **không** là match hợp lệ.
4. Raw STK ở ngoài Git, HARNESS **và** SANDBOX. TV3 và một teammate đối chiếu nguồn, phạm vi, hiệu lực trước import.
5. Evidence Thái Bình: historical only, **không reset TTL**. `--as-of` chỉ cho snapshot/test demo, **không override live**. Importer giữ invariant T-21/T-22a; prune chỉ trong dataset do importer quản lý.
6. Đóng T-23 trước. Chốt K04 v0.3 trên giấy trước khi gán nhãn T-24 **nếu kịp**; nếu không, freeze T-24 theo v0.2 và tạo đánh giá riêng cho v0.3. Data enrichment không được làm trễ G2/K06–K10.
7. PostgreSQL T-23 (TV3 xác nhận): **1738 passed, 3 skipped (3 skip cũ có chủ đích)**, tổng 1741, khớp kỳ vọng.

### 14.2 Nguồn mới đã kiểm tra (cập nhật bảng mục 1.1)
Nhãn: [TV3] = TV3 đã đối chiếu bản gốc; [WEB] = sub-agent fetch 29/11, chưa ai đối chiếu chéo. Chỉ ghi 4 số cuối.

| Tổ chức / mục | Kết quả | Hệ quả |
| --- | --- | --- |
| MTTQ TW (Ban Vận động cứu trợ TW) | [TV3+WEB] Thông báo đăng 18/01/2026: "sau 24h00 ngày 31/1/2026 ... dừng tiếp nhận ủng hộ" (chiến dịch bão, mưa lũ 2025). Bài **không nêu số tài khoản**, chỉ nêu chiến dịch | `valid_until = 2026-01-31`. **Historical only**, không tạo Xanh tại TechDay. Dùng làm ca "tài khoản chiến dịch hết hạn" (kết quả Vàng) |
| MTTQ Huế | Hết hạn 18/11/2026 | Như trên |
| BIN HDBank `970437`, OCB `970448` | [TV3] đối chiếu PDF NHNN https://sbv.gov.vn/documents/d/sbv_portal/566440, trang 3, STT 30/39. **Tôi chưa đọc PDF này** | Thêm vào `bank_aliases.json` với nguồn NHNN nhãn PRIMARY theo T-07a (nhớ test BIN không trùng). Mở khoá UEH (OCB) |
| UIT | [WEB] https://khtc.uit.edu.vn/node/476: thông báo 14/08/2026 (HK1 2026-2027, K2026); trang chỉ trỏ sang PDF đính kèm, PDF là ảnh nên fetch không trích được. [TV3] đọc: dùng **Virtual Account theo MSSV, hiện tên sinh viên** | **Không import thành static account.** Audit C3 ở mục 14.4 |
| **Hội Chữ thập đỏ, BIDV …6656** | [WEB] https://redcross.org.vn/hoi-chu-thap-do-viet-nam-khong-to-chuc-don-tiep-khach-khong-nhan-hoa-chuc-mung-nhan-dip-ky-niem-80-nam-ngay-thanh-lap.html, đăng 12/11/2026. Chủ tài khoản "Trung ương Hội Chữ thập đỏ Việt Nam", BIDV (không nêu chi nhánh), **9 chữ số** (chuẩn hoá được), nội dung "Ủng hộ Phong trào Tết Nhân ái 2027". **Không nêu thời hạn**; trang không bảo tài khoản chỉ dùng riêng cho chiến dịch | Ứng viên Xanh thật số 1. `valid_from = 2026-11-12`; **`valid_until` bắt buộc do người duyệt đặt** sau chiến dịch Tết Nhân ái 2027 (ngày cụ thể: TV3 quyết). Cùng org với tài khoản MB `2022` (Tháng Nhân đạo 2026, không import được) |
| **Quỹ Tấm lòng Việt, VietinBank …8888** | [WEB] https://vtv.vn/quy-tam-long-viet-danh-sach-ung-ho-tuan-1-thang-10-100261005145322301.htm, đăng 05/10/2026. **Nguồn là bài báo của VTV.vn** (cơ quan chủ quản Đài Truyền hình VN, cũng là đơn vị chủ quản quỹ), không phải trang của quỹ. Chủ tài khoản "Quỹ Tấm lòng Việt", VietinBank Chi nhánh Đống Đa, 12 chữ số. Bài ghi là tài khoản "chuyển khoản ủng hộ chương trình và nhân vật", **không nói rõ "tài khoản chính thức"**; không QR; không nêu thời hạn | Ứng viên **nguồn thứ cấp**. Cần một nguồn chính của quỹ/VTV (trang của quỹ) để peer review trước khi dùng cho Xanh |
| **Quỹ Hy vọng, VCB …0602** | [WEB] https://quyhyvong.com/ung-ho (trang riêng của quỹ, bản quyền Quỹ Hy vọng, vận hành bởi VnExpress/FPT Online, theo QĐ 883/QĐ-BNV). Chủ tài khoản "Quỹ Hy Vọng", Vietcombank Sở giao dịch, 13 chữ số. Nội dung chuyển khoản cố định "Tên của bạn - Ánh sáng học đường". **Có QR dạng ảnh** (`qrcode-banking/Vietcombank.jpg`), tôi chưa đọc được nội dung ảnh. Không ngày đăng, không thời hạn | Ứng viên Xanh thật số 2, nguồn chính. Đề xuất giải mã ảnh QR **trong staging** và đối chiếu với số trên trang (kiểm tra chéo nội bộ). Không commit ảnh của họ; QR kiểm thử của ta sinh từ số trong staging |
| HUTECH, UEH | Như bản 2 | HUTECH: `valid_from = 2026-12-21` (kỳ nộp học kỳ 2 2026-2027 bắt đầu sau TechDay), `valid_until` = hết đợt nộp (K2026: 15/01/2027): **chưa hợp lệ lúc TechDay** nên không match, chỉ dùng cho ca "tài khoản chưa đến kỳ". UEH: không nêu ngày; coi là static nhưng cần peer review; cần BIN OCB (đã có nguồn [TV3]) |
| Evidence Thái Bình | Historical only | Không import vào verdict, không reset TTL; xem 14.5 |

**Ghi chú:** các ứng viên Xanh còn dùng được tại TechDay (11/12/2026): Hội Chữ thập đỏ (BIDV), Quỹ Hy vọng (VCB), UEH (OCB, sau peer review), Quỹ Tấm lòng Việt (sau khi có nguồn chính). MTTQ không còn.

### 14.3 Policy và schema (cập nhật mục 3 và 4)

**Migration `0002`:**
- `orgs.official_accounts_complete BOOLEAN NOT NULL DEFAULT false`
- `org_official_accounts.valid_from DATE NULL`
- `org_official_accounts.valid_until DATE NULL`
- `org_official_accounts.source_url TEXT NULL`
- `org_official_accounts.verified_at DATE NULL`
- CHECK `valid_from <= valid_until` khi cả hai có giá trị. Không đặt CHECK bắt buộc `source_url` cho dòng thật ở DB (bảng con không có `is_synthetic`): **importer và test** chịu trách nhiệm (mọi dòng thật có `source_url`, `verified_at`, người duyệt trong manifest).
- Loại tài khoản (static/campaign), mục đích, `published_at`, `reviewed_by`, nội dung chuyển khoản ở **staging manifest**.

**Quy tắc khớp (repository, đồng hồ được tiêm để test):** một tài khoản official chỉ tính là match khi `(valid_from IS NULL OR valid_from <= hôm_nay) AND (valid_until IS NULL OR hôm_nay <= valid_until)`. Tài khoản tương lai/hết hạn = không match.
- Org `complete=false` + không match → Vàng `org_accounts_unconfirmed` (không C2).
- Org `complete=true` (synthetic) + tài khoản chỉ có hạn hết → coi như không có tài khoản khớp → C2 như hiện nay.
- `decide()` vẫn là hàm thuần; ngày chỉ ảnh hưởng `match_official` trước khi vào `decide()`.
- Importer bắt buộc `valid_until` cho tài khoản loại chiến dịch (không để mở vô hạn).

**`--as-of`:** chỉ ở importer (dry-run snapshot) và test (đồng hồ tiêm). Runtime luôn dùng đồng hồ thật; **không có biến môi trường override**, đặc biệt không ở live. Hệ quả: demo thấy đúng ngày hiện tại (HUTECH chưa hợp lệ).

**Giữ nguyên:** A3 `registry_conflict`, chính sách nhóm (`declared_accounts_only`, C2 nhánh nhóm), thứ tự luật, C3/C5/C6, Xanh cần khớp đúng loại. Phạm vi ảnh hưởng test, `RegistryOrg`, `MESSAGES_VI`, D-048, test vét cạn: như mục 4.4 (thêm `valid_*` vào `RegistryOrg` hoặc chỉ cờ: để T-34-A quyết; tối thiểu cờ `official_accounts_complete`).

### 14.4 Audit C3 với Virtual Account (UIT)

**Cơ chế C3:** `holder_type = personal` **và** (org resolve được hoặc vai trò thuộc `org_staff/bank_staff/police`) **và** không phải match official của chính org đó (`policy.py` `_hard_codes`).

**Vấn đề:** một VA theo MSSV hiển thị **tên sinh viên**. Khi có tra cứu tên thật (hiện chưa có), holder sẽ là `personal`; claim "UIT" + VA của sinh viên không nằm trong danh sách official (không thể liệt kê từng VA) ⇒ C3 ⇒ **Đỏ cho một khoản nộp học phí hợp lệ**. Đây là false Red do mô hình holder, không phải do registry.

| Tình huống | Hiện nay | Rủi ro |
| --- | --- | --- |
| Demo (Name Inquiry Mock) | Mock chỉ có tài khoản synthetic; VA thật không có trong mock ⇒ `unknown` ⇒ không C3 | Không ảnh hưởng, **với điều kiện không đưa VA vào mock như `personal`** |
| Live | `holder_type` luôn `unknown` (D-062) ⇒ không C3; org `complete=false` ⇒ Vàng | Không ảnh hưởng |
| Tương lai có tra cứu tên ngân hàng thật | VA ⇒ `personal` ⇒ C3 Đỏ sai | **Hạn chế đã biết**; cần quyết định riêng (nhận diện VA theo tiền tố/loại tài khoản, hoặc miễn C3 cho org có chương trình VA công bố) = thay đổi policy, **không làm ở v1** |

**Quyết định cho v1:** không import VA; không thêm VA vào mock; ghi limitation vào báo cáo coverage, demo script và `decisions.md` (D-066). Kịch bản UIT chỉ là ca định tính "UIT dùng VA theo MSSV, nên một tài khoản tĩnh cá nhân tự xưng UIT ra Vàng/Đỏ" (Đỏ chỉ khi mock cho STK synthetic đó là `personal`).

### 14.5 Dữ liệu và importer

- **Thái Bình:** historical only. Không đưa vào verdict, không reset TTL (`first_seen = published_at`, đã quá 180 ngày nên không được tính). **v1 importer không ghi evidence** ⇒ không đụng invariant `EvidenceIngestionService`, không có STK mule trong staging.
- **Invariant T-21/T-22a giữ nguyên:** không trộn real/synthetic (400), `is_synthetic` đúng, idempotent theo khoá tự nhiên, không chạy đồng thời với bên ghi (D-063), guard hai chiều (seed không ghi đè dòng thật; importer không ghi đè dòng synthetic).
- **Prune:** chỉ xoá org và `org_official_accounts` có `is_synthetic=false`, tức hàng do importer sở hữu (seed chỉ tạo synthetic, ingestion không tạo org). Mặc định **dry-run**, `--prune` mới xoá, có test. Không bao giờ prune evidence ở v1.
- **Nơi giữ raw STK:** staging ngoài REPO/HARNESS/SANDBOX, đường dẫn qua `FW_DATASET_STAGING`; CI không phụ thuộc staging. Cần decision ngoại lệ cho STK tổ chức công khai (mẫu D-054).
- **Đối chiếu:** TV3 + 1 teammate cho mọi STK official và `valid_until`; ưu tiên các tài khoản Xanh/QR; ghi `reviewed_by` (hai người) trong manifest.

### 14.6 Demo scenarios cập nhật (Demo Mode)

| # | Kịch bản | Dữ liệu | Kết quả | Điều kiện |
| --- | --- | --- | --- | --- |
| D1 | Ủng hộ Hội Chữ thập đỏ (BIDV …6656) + QR kiểm thử | Org `redcross_vn` + tài khoản BIDV, `valid_from=2026-11-12`, `valid_until` do TV3 đặt | **Xanh** | peer review + `valid_until` |
| D1b | Ủng hộ Quỹ Hy vọng (VCB …0602) + QR | Org `quy_hy_vong`; đối chiếu QR ảnh gốc trong staging | **Xanh** | peer review; QR từ staging |
| D1c | Quỹ Tấm lòng Việt (VietinBank …8888) | Nguồn thứ cấp | Xanh sau khi có nguồn chính | chờ nguồn chính |
| D2 | Mạo danh Chữ thập đỏ: cùng claim, STK synthetic cặp gần giống (do ta tự đặt trong `999000`, không biến đổi STK thật), chưa có blacklist | Org thật + 2 STK synthetic | Vàng (`org_accounts_unconfirmed`); **Đỏ** nếu mock `personal` (C3) | Nói rõ "mô phỏng tra cứu tên", không phải xác minh ngân hàng thật |
| D3 | UEH: tài khoản đúng của trường vs tài khoản cá nhân synthetic | Org UEH + 2 STK OCB | Xanh / Vàng-hoặc-Đỏ | BIN OCB đã có nguồn; peer review |
| D3b | HUTECH: tài khoản chưa đến kỳ (từ 21/12) | Org HUTECH + `valid_from=2026-12-21` | **Vàng** (chưa hợp lệ), minh hoạ quy tắc tương lai | |
| D3c | MTTQ 2025: tài khoản đã đóng 31/01/2026 | Org MTTQ + `valid_until=2026-01-31` | **Vàng** (hết hạn, không Xanh) | Historical |
| D4 | UIT dùng VA (định tính) | không có VA trong dữ liệu | mô tả limitation | Không import VA |
| D5 | Giả mạo nhân viên điện lực / ngân hàng | Org EVN / ngân hàng + STK synthetic | Vàng; Đỏ nếu mock `personal` (C3) | Đỏ không phải do "registry đủ" |
| D6 | Quỹ nhóm | G2/R3 như golden | như golden | |
| D7 | Verified / unverified / conflict / unknown | Seed synthetic (R1, A1, A3, Y1) | như golden | |

Không tuyên bố đã block giao dịch thật hay xác minh với ngân hàng thật.

### 14.7 Timeline và quan hệ với T-24

- **Trước:** đóng T-23 (còn checklist trình duyệt 17 ca; xem 14.9).
- **Chốt K04 v0.3 trên giấy trước khi gán nhãn T-24 nếu kịp** (đóng băng 1/12). Nếu không kịp: **freeze T-24 theo v0.2**. Lập luận: với mọi org synthetic `complete=true`, policy 0.3 hành xử đúng như 0.2 (Opus đã xác nhận bảng cũ trả lại nguyên vẹn), nên nhãn v0.2 vẫn đúng; phần v0.3 (`complete=false`, `valid_*`) đánh giá bằng **slice eval riêng**, ghi rõ nhãn viết trên giấy trước khi chạy.
- **G2/K06–K10 không bị trễ:** T-34-A/B/C chỉ chạy khi không chiếm đường găng G2; thu thập dữ liệu chạy song song, không cần code.

### 14.8 Đề xuất cập nhật PLAN, decision, acceptance (chưa ghi vào file nào)

**PLAN (T-34 thu gọn 3 nhóm; `T-34` cũ bị thay):**

| ID | Việc | Phụ thuộc | Trạng thái |
| --- | --- | --- | --- |
| T-34-A | Policy `st-policy-0.3` + migration `0002` (cờ + `valid_from/valid_until/source_url/verified_at`) + importer staging (dry-run, idempotent, `--prune` giới hạn, guard hai chiều) + BIN HDBank/OCB + script QR từ staging. Sonnet viết, **Opus review kỹ** | K04 v0.3 trên giấy được TV3 duyệt; T-22a, T-16 | todo (chờ duyệt) |
| T-34-B | Curation 50 org (danh sách mục 5), manifest có nguồn/hiệu lực/`reviewed_by` hai người; STK official trong staging; thu thập chạy song song, không chờ T-34-A | — | todo (song song) |
| T-34-C | Demo integration: synthetic mạo danh (cặp gần giống), mock mở rộng (**không có VA**), D1–D7, checklist trình duyệt, handoff TV1 (URL phishing) / TV2 (`RegistryOrg`) | T-34-A, T-34-B | todo |
| T-23 | Giữ `doing` đến khi TV3 xác nhận checklist trình duyệt; Postgres **1738 pass + 3 skip** đã xác nhận | — | doing |
| T-24 | Không đổi; nhãn viết độc lập; xem 14.7 | K04 v0.3 (nếu kịp) | todo |

**Decision đề xuất (trạng thái "đề xuất", chưa ghi):**
- **D-065**: K04 v0.3: `official_accounts_complete` mặc định false; C2 nhánh org chỉ bắn khi true; reason `org_accounts_unconfirmed`; `valid_from/valid_until`; sửa D-048(2); `policy_version=st-policy-0.3`; synthetic `complete=true` theo cách dựng.
- **D-066**: Dataset v1: kiến trúc (importer riêng, staging ngoài Git/HARNESS/SANDBOX, migration tối thiểu), ngoại lệ lưu STK tổ chức công khai (mẫu D-054), không VA, không import evidence ở v1, Thái Bình historical only, không bundle phishing feed.
- **D-067**: T-24 và policy 0.3: freeze theo v0.2 + slice eval riêng nếu không kịp.

**Tiêu chí nghiệm thu cuối:**
1. Mọi bản ghi thật: `source_url`, `verified_at`, `reviewed_by` (2 người cho STK official), `valid_until` bắt buộc cho tài khoản chiến dịch; test fail nếu thiếu.
2. Tài khoản tương lai/hết hạn không bao giờ là match (test với đồng hồ tiêm, cả `complete=true` và `false`).
3. `complete=false` không bắn C2 nhánh org; hai bất biến đơn điệu trên toàn không gian; mọi org thật `complete=false`; test vét cạn cập nhật (12.150 tổ hợp).
4. 12 golden pass trên Postgres, kết quả không đổi (R2/R4 chỉ đổi chữ `setup`); `mode=live` vẫn không nhận synthetic; T-24 độc lập.
5. Importer: dry-run mặc định không ghi DB, chạy hai lần cho cùng kết quả, từ chối `999000` ở đường thật và ngược lại, không trộn real/synthetic, prune chỉ `is_synthetic=false` và có test, không đụng evidence.
6. Không STK thô/secret/số cá nhân trong REPO, HARNESS, SANDBOX, log (quét: chuỗi 6–19 chữ số ngoài `999000`, allow-list hotline/BIN); staging không là điều kiện của CI.
7. Không VA trong dữ liệu hay mock; limitation VA/C3 và `2022`/`0606` có trong báo cáo coverage.
8. Báo cáo coverage nêu: 50 org, số org có STK official hợp lệ tại ngày đo (không tính MTTQ 2025 đã đóng, HUTECH chưa đến kỳ), 0 evidence thật còn hiệu lực, giới hạn.
9. Demo D1–D7 có kết quả thực trên trình duyệt; không tuyên bố block giao dịch thật hay xác minh ngân hàng thật.

### 14.9 Câu hỏi còn lại
1. **Teammate peer review** là ai, và hạn chót? Ưu tiên: BIDV …6656, VCB …0602, OCB (UEH).
2. **`valid_until` cho Hội Chữ thập đỏ (Tết Nhân ái 2027)**: ngày nào? Gợi ý sau Tết 2027, TV3 chốt.
3. **Quỹ Tấm lòng Việt**: nguồn chính của quỹ (trang của quỹ/VTV) để thay bài báo?
4. **UIT:** PDF ảnh nên tôi không đọc được. TV3 đã đọc: ghi giúp thông tin để audit (cấu trúc VA, ngân hàng, hạn) vào manifest riêng, không vào chat.
5. **UEH undated:** coi static và peer review, hay đợi trang có ngày?
6. **T-23:** Postgres 1738 + 3 skip đã ghi nhận. Bạn muốn đóng T-23 ngay (kể cả chưa nộp kết quả checklist 17 ca) hay đợi checklist?
7. Chốt danh sách 15 trường và 10 đơn vị từ thiện (mục 5 là đề xuất; nay có thêm Quỹ Tấm lòng Việt, Quỹ Hy vọng, nên có thể thay hai mục tương ứng).

## 15. Bản 4: TV3 duyệt v3 với các điều chỉnh cuối (29/11)

Mục này **thắng** mục 14 khi mâu thuẫn. Không cần vòng research mới. Đã ghi D-065, D-066, D-067, D-068 vào `context/decisions.md`, T-34-A/B/C vào `PLAN.md`.

1. **Peer review:** TV3 + TV2, mục tiêu **trước 03/12 nếu TV2 xác nhận**; ưu tiên Quỹ Hy vọng, Hội Chữ thập đỏ, Quỹ Tấm lòng Việt, UEH.
2. **Hiệu lực:** agent không tự đặt `valid_until`. Tách **campaign validity** (nguồn công bố) khỏi **internal review expiry** (hạn kiểm tra lại của ta, ở manifest). Record chưa đủ căn cứ phạm vi/hiệu lực không tạo Xanh; không suy rộng tài khoản chiến dịch thành hợp lệ cho mọi mục đích. Hệ quả cho mục 14.2: câu "`valid_until` do TV3 đặt" nay đúng hơn là "chỉ điền khi nguồn nêu; nếu nguồn không nêu thì record **không đủ điều kiện Xanh** và chờ nguồn/peer review". Hội Chữ thập đỏ (BIDV …6656) và Quỹ Hy vọng (VCB …0602) vì vậy **chưa Xanh được** cho tới khi peer review xác định phạm vi và hiệu lực dựa trên nguồn.
3. **Quỹ Tấm lòng Việt:** chấp nhận làm ứng viên qua bài VTV (https://vtv.vn/quy-tam-long-viet-danh-sach-ung-ho-tuan-1-thang-9-100260908101507283.htm), chờ peer review. Agent chưa tự đọc trang này; bài VTV 05/10/2026 đã đọc trước đó vẫn là nguồn cùng loại.
4. **UEH:** chấp nhận trang chính thức không có ngày nếu xác minh được phạm vi và hiệu lực. **UIT:** chỉ lưu metadata VA, không import STK sinh viên.
5. **Danh sách 50 org đã duyệt.** Quỹ Hy vọng và Quỹ Tấm lòng Việt không đếm trùng (mỗi quỹ một org trong nhóm từ thiện/cứu trợ, không lặp ở nhóm 9 org bổ sung). Tên chính xác của 10 đơn vị từ thiện: theo danh sách TV3 đã thống nhất; mục 5 của tài liệu này chỉ là đề xuất trước đó.
6. **Prune:** chỉ tác động record thuộc dataset do importer quản lý, xác định bằng `orgs.dataset_id` (cột mới trong migration `0002`), **không chỉ** dựa vào `is_synthetic=false`. Hai bất biến: không bao giờ chạm dòng không có `dataset_id` của importer; mặc định dry-run.
7. **Policy và decision:** D-065 (nguyên tắc K04 v0.3 sau các chỉnh sửa), D-066 (kiến trúc dataset), **D-067: freeze T-24 theo `st-policy-0.2`, sau đó thêm evaluation slice riêng cho v0.3, không sửa nhãn cũ.**
8. **T-23:** nghiệm thu `done` (D-068) theo lệnh mới nhất của TV3 dựa trên browser verification thực tế, PostgreSQL 1738 PASS + 3 intentional SKIP, mutation 45/45, Opus review. Không ghi kết quả từng ca chưa có chi tiết.
9. **Phạm vi:** T-34-B chuẩn bị song song, không chiếm đường găng G2. Chưa sửa product source, migration hay import DB; không commit/push.

### Tiêu chí nghiệm thu cuối cùng (thay mục 14.8 mục 1 và 2)
1. Mọi bản ghi thật: `source_url`, `verified_at`, `reviewed_by` (TV3 + TV2 cho STK official), `dataset_id`; tài khoản chiến dịch cần campaign validity **do nguồn nêu**; thiếu thì không đủ điều kiện Xanh (test).
2. Tài khoản tương lai/hết hạn không bao giờ match (đồng hồ tiêm; cả `complete=true` và `false`).
3. Các mục 3 đến 9 của mục 14.8 giữ nguyên; thêm: prune có test không chạm dòng ngoài `dataset_id`; `internal review expiry` chỉ ở manifest và không ảnh hưởng verdict.
