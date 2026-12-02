# SafeTransfer Live Upgrade — audit và kế hoạch (chờ TV3 duyệt)

> 02/12/2026, phiên 27. REPO `main` = `922bf3e`. **Chỉ audit, chưa sửa code, chưa import dữ liệu, chưa deploy.**
> File này **không chứa STK thô** của dataset F01–F11. Chỉ có số đếm theo nhóm và ngân hàng; STK thô đi theo pipeline staging ngoài Git (D-066, D-073).
> Nhãn: [ĐÃ XÁC MINH] đã đọc code/chạy · [GIẢ ĐỊNH] suy luận, cần TV3 duyệt · [CHƯA KIỂM CHỨNG] chưa có nguồn hoặc chưa chạy.
> Yêu cầu gốc bị cắt ở mục 8.1 ("…Không sử dụng QR imag"). Phần 8.1 dưới đây chỉ dựa trên đoạn còn đọc được; TV3 gửi lại phần bị cắt.

## A. Trạng thái hiện tại

| Task | Trạng thái | Ảnh hưởng tới live upgrade |
| --- | --- | --- |
| T-33 eval | **doing**: audit xong, chờ TV3 duyệt phương án. Eval r2 165/165, 0 Xanh sai trên `st-policy-0.2` [ĐÃ XÁC MINH] | Phải xong **trước** khi đổi policy. Runner từ chối chạy khi `POLICY_VERSION` khác bản freeze |
| T-34 dataset tổ chức | A1/A3/C done (40 org / 62 tài khoản, DB demo của TV3); A2 deferred; B doing | Registry thật dùng được ở live (D-074). Không ghi evidence |
| T-35 deploy | blocked-pending, không bắt buộc cho MVP (D-101(5)) | Đổi sang self-hosted (mục I) |
| T-06d | manual, chờ TV1/TV2 xác nhận | Không đổi |
| T-30 E2E Discord | blocked-pending (X1, X5, X6) | Không đổi; trang live vẫn nhận `#sid=` |
| T-36 demo script | doing (a) | Cần thêm kịch bản live |
| T-32 | deferred (D-102) | Giữ nguyên |

Quyết định đang có hiệu lực mà yêu cầu này **đụng tới**:
- D-066(1): "Demo Mode là môi trường duy nhất tại cuộc thi". Live upgrade cần decision mới thay thế.
- SPEC §4 và test bất biến "Xanh cần claim" (`tests/contract/test_fixtures_schema.py::test_green_always_needs_a_claim`, `tests/unit/test_policy.py` dòng 282, 432). GREEN mới phá bất biến này.
- `privacy-security.md`:
  - Không dùng chữ "an toàn" trong copy Xanh; disclaimer mới chứa "an toàn" ở dạng phủ định.
  - Response không bao giờ chứa STK thô (`NormalizedRecipient` chỉ có `account_masked`).
  - `NameInquiry` chỉ có `holder_name_masked`, `source: "mock"`.
- D-042: bảng ngân hàng chỉ 10 BIN, khớp chính xác.
- D-067, D-071: eval freeze trên `st-policy-0.2`.

## B. QR compatibility — nguyên nhân

Pipeline [ĐÃ XÁC MINH đọc code]:

`/web/api/qr` → `decode_qr_image` (OpenCV) → `parse_vietqr` → `bank_by_bin` → `normalize` → `recipient_key = HMAC("acct:{bin}:{account_no}")` → evidence + registry + name inquiry mock → `decide()`.

1. **Nguyên nhân chính: BIN ngoài bảng 10 ngân hàng.** `parse.py:85` gọi `bank_by_bin` và ném `UnknownBankError`, nên QR của MSB, VIB, HDBank, LPBank, Eximbank, BVBank, Vikki… trả `422 unknown_bank`. Người dùng thấy lỗi, không thấy verdict. [ĐÃ XÁC MINH]
2. **Thiết kế cũ:** STK không có trong DB thì ra Xám `no_data` (luật 6), và trang ghi "không gọi ngân hàng". Với QR cá nhân bình thường, kết quả luôn là Xám. Trông như "không hoạt động" dù pipeline chạy đúng. [ĐÃ XÁC MINH]
3. `FW_WEB_MODE` mặc định `off`, nên `/web` trả 404 nếu quên cấu hình. Live bỏ qua dữ liệu synthetic. [ĐÃ XÁC MINH]
4. Có thể còn nguyên nhân thứ hai: ảnh chụp màn hình hoặc chụp camera khó đọc, hoặc QR dùng service code thẻ (`QRIBFTTC`). Fixture Q13 cố ý từ chối loại này. [CHƯA KIỂM CHỨNG: cần TV3 cho biết mã lỗi trang hiển thị với QR hỏng, không cần gửi ảnh]

Parity QR ↔ nhập tay đã có fixture N01 và test T-11/T-13. Thêm BIN mới **không đổi** key cũ, vì key chỉ phụ thuộc `bin:account_no`. **Không cần viết lại parser.**

## C. Thiết kế Banking API (Account Lookup)

Nguồn: vietqr.io/tra-cuu-stk, open.casso.vn/api-tra-cuu-stk, đọc 02/12 [ĐÃ XÁC MINH trang web, CHƯA KIỂM CHỨNG bằng gọi thật].
- **Token:** `POST https://openapi.casso.vn/oauth/token` với `{app_id, app_secret}` trả `access_token` (JWT khoảng 15 phút, cần cache). Endpoint token giới hạn 30 req/phút/IP.
- **Lookup:** `POST https://openapi.casso.vn/paykit/v1/lookup`.
  - Header `Authorization: Bearer <JWT>`; JWT cần scope `paykit:lookup:read`.
  - Body `{bin, accountNumber}`.
  - Thành công: HTTP 200 với `code == "00"`, tên nằm ở `data.accountName` (chữ IN HOA, không dấu).
  - Không tìm thấy: HTTP 200 với `code` khác "00", ví dụ "42".
  - Lỗi khác: 400 `bad_request`, 401, 403 `insufficient_scope`/`plan_required`, 429 `quota_exceeded`, 502/503 `upstream_unavailable`.
- **Quota miễn phí:** 500 lượt (cá nhân/HKD) hoặc 2.000 lượt (doanh nghiệp), **không hồi theo tháng**. Giá trả phí, rate limit của lookup, điều khoản hiển thị tên và chống tra hàng loạt: **trang không nêu**.
- Có "Public Starter Key" dùng chung công khai. **Không dùng cho production** (quota chung, không phải secret của mình).
- Danh sách ngân hàng `api.vietqr.io/v2/banks` (76 ngân hàng) có cờ `lookupSupported`.

Thiết kế (tận dụng `NameInquiryProvider` sẵn có ở `service.py`):

- `safetransfer/account_lookup.py`:
  - `LookupResult(status: ok | not_found | unsupported_bank | timeout | quota_exhausted | unavailable | disabled, holder_name: str | None)`.
  - Implementation:
    - `CassoAccountLookup`: dùng stdlib `urllib` nên không thêm dependency. Timeout 2,5 s; cache token trong bộ nhớ; không retry.
    - `DisabledLookup`: mặc định khi không có credential.
    - `MockAccountLookup`: cho test.
- **Khi nào gọi:**
  - Chỉ khi `mode=live`, provider đã bật và ngân hàng có `lookupSupported`.
  - Gọi **sau** khi đã có kết quả fraud checks. Lỗi lookup chỉ đổi `lookup_status`; lỗi DB vẫn là 503 như hiện nay, nên không bao giờ ra Xanh khi DB lỗi.
  - STK thô chỉ nằm trong bộ nhớ của request. Gửi provider đúng `bin` + `accountNumber`; không gửi claim, Guardian context hay evidence.
- **Chống dò tên hàng loạt (enumeration):**
  - Không có endpoint chỉ-lookup; lookup chỉ xảy ra bên trong một lần check.
  - Quota riêng cho lookup:
    - `/web`: theo khách, ví dụ 5/phút và 30/ngày; toàn trang có trần mỗi ngày dưới quota provider.
    - `/v1`: theo client.
  - Có circuit breaker: gặp 429/403 thì tạm tắt lookup N phút.
- **Không lưu, không log tên** (log chỉ có `lookup_status`).
  - Có cache tên trong bộ nhớ hay không là quyết định J5. Khuyến nghị **không cache tên**, chỉ cache "not_found" ngắn để tiết kiệm quota.
- **Contract K03 (DRAFT-TV3, additive):**
  - `NameInquiry.source` thêm `"provider"` (cạnh `"mock"`).
  - Thêm `holder_name` (tên đầy đủ, xem J4) và `lookup_status`.
  - Thêm reason `no_known_risk` và `account_lookup_failed`.
  - Phải sinh lại OpenAPI và báo TV2.
- **`holder_type`:** Casso chỉ trả tên. Giữ `unknown` (C3 không bắn từ lookup), trừ khi TV3 duyệt heuristic theo tiền tố tên ("CONG TY", "QUY"…). Khuyến nghị **không** dùng heuristic trong MVP.

## D. Dataset F01–F11: mapping và chất lượng

Đếm từ dữ liệu TV3 gửi [ĐÃ XÁC MINH đếm tay; importer sẽ đếm lại]: **79 cặp, 15 ngân hàng, 11 nhóm.**

| Ngân hàng | Số TK | Trong bảng hiện tại? | BIN (api.vietqr.io/v2/banks) |
| --- | --- | --- | --- |
| MB | 40 | có | 970422 |
| VPBank | 9 | có | 970432 |
| VIB | 6 | **không** | 970441 |
| Vietcombank | 4 | có | 970436 |
| MSB | 4 | **không** | 970426 |
| VietinBank | 4 | có | 970415 |
| Techcombank | 2 | có | 970407 |
| HDBank | 2 | **không** | 970437 |
| BIDV | 2 | có | 970418 |
| Agribank, ACB | 1 mỗi ngân hàng | có | 970405, 970416 |
| LPBank, Eximbank | 1 mỗi ngân hàng | **không** | 970449, 970431 |
| BVBank (Bản Việt) | 1 | **không** | 970454 (`VCCB`/`VietCapitalBank`) |
| Vikki Bank | 1 | **không** | 970406 |

- **16 tài khoản ở 7 ngân hàng chưa hỗ trợ**, nên bị chặn cho tới khi mở rộng bảng (T-39).
- **Cảnh báo alias:** "BVBank" là Bản Việt (`VCCB`, 970454), **không phải** BaoViet Bank (`BVB`, 970438) [GIẢ ĐỊNH theo tên thương hiệu hiện hành; TV3 xác nhận]. Không được thêm alias `BVB` → Bản Việt.
- **Độ dài STK:** 6–14 chữ số, đều nằm trong khoảng normalizer chấp nhận (6–19). Có nhiều STK bắt đầu bằng số 0, nên phải xử lý dưới dạng chuỗi. Không STK nào thuộc dải synthetic `999000`. Một STK ở F08 bắt đầu bằng `9990…` nhưng không phải `999000`, nên test không được dùng dải gần đó.
- **Trùng lặp:** TV3 báo đã bỏ trùng (F10 31 → 30 dòng). Trùng với T-34 (tài khoản tổ chức) hoặc evidence sẵn có: kiểm ở bước dry-run trên DB, vì agent không đọc DB của TV3 [CHƯA KIỂM CHỨNG]. Hiện evidence thật có lẽ bằng 0, vì seed chỉ có 3 evidence synthetic và T-34 không ghi evidence [GIẢ ĐỊNH; dry-run sẽ đếm].

**Phân loại độ tin cậy (đề xuất):**
- `public_warning` (server gán `verified`, cần `source_url`): F01, F03–F08, F10, F11 (cơ quan công an xác định tài khoản dùng trong vụ án hoặc thông báo tìm bị hại).
- F02: vụ án đã khởi tố, tài khoản dùng để nhận tiền. Xếp `public_warning` kèm ghi chú "đang điều tra, không kết luận người đứng tên".
- **F09: không gán verified.** Khuyến nghị **không import** (pending review). Lý do: `status_for` suy status từ `source`, nên muốn có `unverified` thì phải gán `user_report`, sai bản chất; hơn nữa với TTL 30 ngày thì F09 đã hết hạn.
- **Không dùng `curated_feed`.**

**Scam type** (enum hiện có: `impersonation_org`, `impersonation_role`, `fake_fundraising`, `investment`, `job_task`, `phishing_link`, `loan`, `other`):
- charity_impersonation (F01, F02) → `fake_fundraising`.
- investment_fraud (F10) → `investment`.
- purchase_deposit / online_shopping / service_payment / online_prize (F03–F08, F11) → `other`.
- Muốn hiển thị "lừa đảo mua bán online" thì thêm enum `online_shopping` (đổi K05 DRAFT-TV3, báo TV1/TV2). Khuyến nghị: MVP dùng `other` kèm mô tả nhóm trong metadata.

**TTL — phát hiện quan trọng:**
- Code hiện tại: verified sống 180 ngày tính từ `first_seen`. Ingestion qua API đặt `first_seen = now`, tức **reset TTL** (TV3 cấm).
- Importer mới phải đặt `first_seen` = ngày công bố. Tính tới 02/12/2026, ngưỡng là 05/06/2026:

| Nhóm | Ngày công bố | Số TK | Còn hiệu lực (180 ngày)? |
| --- | --- | --- | --- |
| F10 | 2026-11-30 | 30 | **còn** (tới 2027-05-29) |
| F02 | 2026-10-01 | 2 | **còn** (tới 2027-03-30) |
| F04 | 2026-07-26 | 1 | **còn** (tới 2027-01-22) |
| F09 | 2026-05-29 | 7 | hết (và không verified) |
| F01 | 2026-05-17 | 1 | hết (2026-11-13) |
| F03 | 2026-05-13 | 3 | hết |
| F05 | 2026-04-03 | 1 | hết |
| F08 | 2025-12-17 | 28 | hết (2026-06-15) |
| F07, F11, F06 | 2025-11 | 2 + 3 + 1 | hết |

**Kết luận:**
- Theo luật TTL hiện tại, chỉ **33/79** còn hiệu lực.
- Trừ 7 tài khoản thuộc ngân hàng chưa hỗ trợ (Vikki, LPBank, Eximbank, MSB×2, HDBank×2), chỉ còn **26 hiệu lực và tra được ngay**.
- Muốn tính nhiều hơn thì phải đổi chính sách TTL cho thông báo của công an (J8). Agent **không tự đổi**.

**Pipeline đề xuất:**
- Dùng lại pattern T-34: handoff ở staging ngoài Git (`FW_DATASET_STAGING`) + SHA-256 + approval JSON do TV3 ký.
- `dataset_validate`: dry-run.
- `evidence_import`: một transaction, idempotent theo `(recipient_key, scam_type)`. Không ghi đè `retracted`. Chỉ nâng status, không hạ. Không gia hạn bản ghi đã có.
- Báo cáo số: new, duplicate, merged, skipped_unsupported_bank, skipped_pending (F09), inserted_expired.
- Không gọi Account Lookup. Không lưu tên, SĐT, địa chỉ. `simulation = false`.

## E. Live UI

`web/safetransfer-check/`. Giữ demo mode cho dev/test, chỉ ẩn khi `environment == "live"`; logic này phần lớn đã có.
- Bỏ banner demo (`#env-banner`), presets (`#presets`) và group selector (`#group-field`) khi live. Hiện các phần này chỉ hiện khi demo [ĐÃ XÁC MINH `app.js:496–507`]; cần kiểm lại không còn chữ "demo" nào ở live.
- Mục "Tên chủ tài khoản":
  - Có lookup: hiển thị tên, ngân hàng, STK.
  - Lookup lỗi: "Không tra được tên chủ tài khoản". Không bao giờ để trống giống như thành công.
- Thay câu footer "SafeTransfer không gọi ngân hàng nên không xác minh được tên chủ tài khoản" (`index.html:80`).
- Xanh mới:
  - Tiêu đề "Chưa phát hiện dấu hiệu lừa đảo".
  - Dòng phụ "Không tìm thấy cảnh báo trong các nguồn dữ liệu đã kiểm tra."
  - Disclaimer (J3).
- **STK hiển thị:**
  - Nhập tay: hiển thị chính chuỗi người dùng gõ, phía client; server vẫn chỉ trả `account_masked`.
  - QR: `/web/api/qr` đã trả payload cho người tải ảnh (ngoại lệ D-054). Thêm `account_no` vào response của riêng `/web/api/qr` là mở rộng ngoại lệ đó (J4b).
- Giữ form STK, upload QR, amount, claim tuỳ chọn và `#sid=`.

## F. Ảnh hưởng tới policy

Đề xuất `st-policy-0.3`:
- Thêm input `lookup_ok: bool` (mặc định False).
- Chèn **luật 5b trước luật 6**: nếu `lookup_ok` và **không có gì khác bắn** → Xanh, reason `no_known_risk`, action `proceed`. "Không có gì khác bắn" nghĩa là: không contradiction, không evidence, không `unverified_reports`, không `org_not_in_registry`, không `screening_expired`, không claim chưa xác nhận.
- First-match-wins giữ nguyên. Luật 1–5 (Đỏ, Vàng) đứng trước nên lookup **không bao giờ** ghi đè Đỏ, Vàng hay Xám bắt buộc.
- Lookup lỗi thì `lookup_ok=False`, kết quả như hôm nay (Xám `no_data`, kèm `account_lookup_failed`).
- DB lỗi vẫn là 503, không Xanh.
- Verified evidence vẫn Đỏ (luật 3) bất kể lookup.

Mức ảnh hưởng:
- **Golden 12 ca:** không đổi, vì test không có lookup nên `lookup_ok=False`. Thêm golden mới cho lookup ok, timeout, ok + evidence, ok + C2.
- **Bất biến "Xanh cần claim"** phải đổi thành "Xanh cần claim **hoặc** lookup thành công và không có tín hiệu rủi ro". Test vét cạn 7.290 tổ hợp trong `test_policy.py` phải mở rộng thêm chiều `lookup_ok`.
- **Eval:**
  - `POLICY_VERSION` đổi thì runner từ chối chạy (D-067). Cần freeze lại thành revision 3 trên `st-policy-0.3`.
  - Nhãn giữ nguyên, vì runner eval không cấu hình lookup nên cả 165 ca có `lookup_ok=False` [GIẢ ĐỊNH theo thiết kế; kiểm bằng lần chạy eval sau T-41].
  - Ghi decision. **T-33 hoàn tất trên 0.2 trước.**
- **Rủi ro sản phẩm (cần TV3 nhìn rõ):**
  - Tài khoản "nóng" mới mở của kẻ lừa đảo, chưa ai báo, sẽ ra **Xanh**.
  - Chỉ số "0 Xanh sai" của SPEC đổi nghĩa: chỉ đúng với nguồn dữ liệu đã có.
  - Copy phải nói rõ giới hạn đó (mục E). [GIẢ ĐỊNH: đây là đánh đổi TV3 đã chấp nhận ở yêu cầu §5]
- Tên phiên bản: D-073 đã hoãn một "v0.3" khác (D-065: `official_accounts_complete`). Đề xuất đặt `st-policy-0.3` cho thay đổi này và ghi rõ D-065 vẫn hoãn (hoặc đặt `st-policy-0.2.1`; TV3 chọn).

## G. Task đề xuất (chưa thêm vào PLAN)

T-38 đã từng được đề xuất cho body limit `/v1` rồi bị bỏ (D-079(5)), nên các task mới bắt đầu từ T-39.

| Task | Nội dung | Phụ thuộc | Tiêu chí nghiệm thu |
| --- | --- | --- | --- |
| **T-33** (đang có) | Báo cáo eval cuối trên `st-policy-0.2`, theo phương án đã đề xuất | — | Như đã báo; làm **trước** T-41 |
| **T-39** | Mở rộng bảng ngân hàng: thêm BIN có nguồn (`api.vietqr.io/v2/banks` SECONDARY + đối chiếu danh sách SBV PRIMARY khi có), alias không trùng, cờ `lookup_supported` | Duyệt J6 | Test: mọi BIN 6 số duy nhất, alias không va chạm (gồm BVB/VCCB), N01 parity, key cũ không đổi, QR synthetic của 7 ngân hàng mới parse được |
| **T-40** | Account Lookup Provider (Casso + Disabled + Mock), quota/circuit breaker, K03 additive, OpenAPI | T-39; J4, J5, J7 | Test mock đủ mọi status; không log tên/STK; timeout không chặn verdict; test gọi API thật tách riêng, chỉ chạy khi có credential (**không báo PASS live nếu chưa chạy**) |
| **T-41** | `st-policy-0.3`: luật 5b `no_known_risk`, golden mới, bất biến, eval revision 3. **Opus viết hoặc review kỹ** (giống T-17) | T-33, T-40; J1, J2 | Bảng nghiệm thu §9 của yêu cầu (lookup ok → Xanh; timeout + evidence → Đỏ; timeout → Xám; DB lỗi → không Xanh; synthetic ở live không tính) |
| **T-42** | Live UI (mục E) + copy | T-40, T-41; J3, J4b | Test tĩnh: live không có chữ demo, preset hay group; có disclaimer; không `innerHTML`. Kiểm tay trình duyệt |
| **T-43** | Import dataset F01–F11 qua staging + approval, `first_seen` = ngày công bố | T-39; J8, J9, J10 | Dry-run báo đủ số liệu mục D; Postgres: idempotent, không gia hạn, không đè `retracted`, F09 không verified; Đỏ ở live với STK có evidence còn hạn (test dùng dải `999100`) |
| **T-44** | Kịch bản QR lừa đảo synthetic QF01–QF04 + 8.1 | T-39, T-41, T-43 | QR sinh bằng encoder (không dùng STK thật): cá nhân bình thường → Xanh nếu lookup mock ok; synthetic có evidence → Đỏ (demo) / không tính (live); mạo danh quỹ → C2 Đỏ; tổ chức chính thức → Xanh; sai CRC → 422 `invalid_qr`; BIN lạ → 422 `unknown_bank`; URL thay vì VietQR → 422 `invalid_qr` |
| **T-35** (đổi phạm vi) | Self-hosted readiness: Dockerfile, compose production, cấu hình proxy, tài liệu env, backup, smoke test, handoff | T-42, T-43; J11 | Smoke test trên máy sạch; **không DONE** khi teammate chưa deploy |

## H. Chiến lược test

- **Unit/contract (không DB):** provider mock, quota, circuit breaker, policy vét cạn có `lookup_ok`, bảng ngân hàng, UI tĩnh, privacy (tên và STK không vào log, error hay audit).
- **Postgres:** golden cũ + golden mới, importer (idempotent, TTL, retracted, F09), live isolation, QF01–QF04.
- **API thật (tách riêng, marker `live_lookup`, mặc định skip):** 1–3 lượt với STK của chính TV3 hoặc teammate (có đồng ý), không dùng STK trong dataset. Báo riêng, không trộn vào regression.
- Mọi lần chạy: `-W error`, ruff, `export_openapi --check`.
- Ghi rõ VERIFIED, REPORTED hay PENDING.

## I. Kế hoạch deploy self-hosted (T-35)

Blocker đã thấy trong code/config [ĐÃ XÁC MINH]:
1. **Host guard chỉ cho localhost** khi `FW_WEB_TRUSTED_ORIGINS` rỗng. Production phải đặt origin HTTPS của domain.
2. **Reverse proxy và IP khách:** README bắt `--no-proxy-headers`. Sau proxy, mọi khách sẽ trùng một IP, nên limit theo khách trở thành limit chung, kể cả quota lookup. Phải dùng `--proxy-headers --forwarded-allow-ips=<IP proxy>`, proxy ghi đè `X-Forwarded-For`, và không lộ cổng app ra ngoài.
3. **`docker-compose.yml` publish Postgres ra mọi interface** (`"${FW_DB_PORT:-5432}:5432"`). Production phải bỏ `ports` hoặc bind `127.0.0.1`.
4. **Chưa có Dockerfile cho app.** Cần Dockerfile (`uv sync --frozen`, chạy non-root, một worker theo D-095) và `compose.prod.yml` (app + db, volume bền).
5. **Body limit:** chỉ `/web/api/check` có limit 16 KiB; `/v1/*` không có (T-38 cũ bị bỏ). Đặt `client_max_body_size` ở proxy và cân nhắc limit cho `/v1` (AT-12).
6. `/docs` và `/openapi.json` đang công khai (FastAPI mặc định). Đề xuất tắt ở production qua cấu hình.
7. Secret: `.env` quyền 600, không commit. Mỗi môi trường sinh secret riêng (D-101). `FW_HMAC_KEY` không được xoay.
8. Migration: `alembic upgrade head` trước khi khởi động. Backup: `pg_dump` định kỳ + thử restore. Volume Postgres bền.
9. Rate limit đang lưu trong bộ nhớ: một process, một worker. Restart thì reset; chấp nhận cho MVP.
10. Privacy policy và trang thông tin: chưa có. Hiển thị tên chủ tài khoản là xử lý dữ liệu cá nhân; cần TV3 duyệt nội dung (J4).

Phân vai: TV3 chuẩn bị Docker, tài liệu, smoke test và handoff; teammate deploy thật.

## J. Quyết định cần TV3 duyệt

1. **Live là chế độ sản phẩm** (thay D-066(1)); demo giữ cho dev/test.
2. **GREEN mới** `no_known_risk` theo mục F, gồm đánh đổi "tài khoản nóng chưa có dữ liệu sẽ ra Xanh". Chọn tên phiên bản `st-policy-0.3` hay `0.2.1`.
3. **Ngoại lệ chữ "an toàn"** cho disclaimer phủ định ("Kết quả không đảm bảo giao dịch an toàn tuyệt đối…"). Quy tắc hiện cấm chữ này trong copy Xanh.
4. **Tên chủ tài khoản:** hiển thị đầy đủ như app ngân hàng, hay che một phần? Không lưu, không log. Quota chống dò. (4b) Thêm `account_no` vào response `/web/api/qr` (mở rộng D-054)?
5. **Cache:** không cache tên; chỉ cache `not_found` ngắn hạn. Đồng ý?
6. **Nguồn BIN:** chấp nhận `api.vietqr.io/v2/banks` làm nguồn (SECONDARY), thêm những ngân hàng nào (chỉ 7 ngân hàng của dataset hay toàn bộ 76), cách xử lý BVBank/BaoViet.
7. **Casso:** TV3 tạo Private App Key (scope `paykit:lookup:read`) và đọc điều khoản trên casso.vn (agent chưa đọc). Quota miễn phí 500 lượt không hồi, nên bản công khai cần gói trả phí. Không dùng Public Starter Key ở production.
8. **TTL** cho thông báo công an: giữ 180 ngày tính từ ngày công bố (33/79 còn hạn), hay đặt TTL riêng cho `public_warning`.
9. **F09:** không import (pending review), theo khuyến nghị.
10. **Scam type:** dùng `other`, hay thêm `online_shopping` (đổi K05)?
11. **T-35 self-hosted** thay K12 "local demo mặc định" (D-101(5)); teammate nào deploy, domain nào.
12. Gửi lại mục **8.1** bị cắt.

## K. File dự kiến đổi hoặc tạo

| Task | File |
| --- | --- |
| T-39 | `src/fraudweave/common/data/bank_aliases.json`, `src/fraudweave/common/banks.py`, `docs/vietqr-spec-notes.md`, `tests/unit/test_banks.py`, `tests/unit/test_vietqr_roundtrip.py` |
| T-40 | `src/fraudweave/safetransfer/account_lookup.py` (mới), `src/fraudweave/safetransfer/service.py`, `src/fraudweave/config.py`, `src/fraudweave/api/deps.py`, `src/fraudweave/common/contracts.py`, `src/fraudweave/common/reasons.py`, `contracts/openapi.json`, `.env.example`, `tests/unit/test_account_lookup.py` (mới), `tests/unit/test_transfer_service.py`, `tests/contract/test_transfer_endpoint.py` |
| T-41 | `src/fraudweave/safetransfer/policy.py`, `src/fraudweave/common/reasons.py`, `tests/unit/test_policy.py`, `tests/contract/test_fixtures_schema.py`, `contracts/fixtures/transfer/*.json` (thêm ca mới), `contracts/fixtures/eval/FREEZE.json` (revision 3) + `contracts/fixtures/eval_history/`, `tests/golden/test_transfer_golden.py` |
| T-42 | `web/safetransfer-check/{index.html,app.js,style.css}`, `src/fraudweave/api/routers/web.py`, `src/fraudweave/api/web_models.py`, `tests/unit/test_web_static.py`, `tests/contract/test_web_api.py` |
| T-43 | `src/fraudweave/dataset/evidence_import.py` (mới), `scripts/evidence_import.py` (mới), `tests/unit/test_evidence_import.py` (mới); dữ liệu thật chỉ ở staging ngoài Git |
| T-44 | `tests/golden/test_qr_fraud_scenarios.py` (mới) |
| T-35 | `Dockerfile` (mới), `compose.prod.yml` (mới), `docs/deploy.md` (mới), `README.md`, `.env.example` |
| HARNESS | `PLAN.md`, `SPEC.md` (§3, §4, G3), `CONTRACT_STATUS.md` (K03, K05, K12), `context/decisions.md`, `MAP.md`, `.claude/rules/privacy-security.md` (nếu duyệt J3, J4), handoff TV2 (K03 mới) |
