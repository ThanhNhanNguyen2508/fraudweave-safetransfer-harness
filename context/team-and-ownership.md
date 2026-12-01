# Team và ownership

> Nguồn: brief §5 (thay thế contract §3). Cập nhật 2026-11-25.
> "Owner" = viết và chịu trách nhiệm. "Consumer" = phải gọi đúng như contract.

## Thành viên

| Vai trò | Người | Phụ trách chính |
| --- | --- | --- |
| **TV1** | Dũng (TV3 nêu 01/12) | Group Guardian: `engine.screen()` (Claim-Check B1–B5 + risk scorer), PhoBERT/ONNX, `POST /v1/screen`, trích claim từ tin nhắn, xử lý ngữ cảnh, Guardian eval |
| **TV2** | Vinh (TV3 nêu 01/12) | Discord bot, tier UI, mod review, `/setup`, nút "Báo cáo", nút "Chuyển khoản"/Banking mở trang SafeTransfer Check (D-077: **không** làm Banking Simulator riêng trong MVP), Discord Activity |
| **TV3** (người dùng harness) | Rykanny | Backend & Fraud Intelligence: toàn bộ SafeTransfer end-to-end + app shell + dữ liệu |

Ghi chú [ĐÃ XÁC MINH 25/11, TV3 xác nhận]: remote của REPO `github.com/ThanhNhanNguyen2508/FraudWaveAI-Momo` là tài khoản GitHub của **chính TV3**, có toàn quyền (bật được branch protection). HARNESS sẽ nằm ở private repo `fraudweave-safetransfer-harness` của cùng tài khoản.

Cập nhật 01/12 (D-093) [ĐÃ XÁC MINH bằng `git remote -v` và tree hash]: source của 3 thành viên đã nằm chung monorepo `github.com/ThanhNhanNguyen2508/FraudWaveAI` (local `Implements\FraudWaveAI`). Repo SafeTransfer cũ đổi tên thành `FraudWaveAI_SafeTransfer` (remote `tv3` trong monorepo). Ownership **không đổi**: `safetransfer/` = TV3, `discord/` = TV2, `guardian/` = TV1. Agent của TV3 chỉ đọc hai thư mục kia. Chung repo **không** có nghĩa đã tích hợp runtime (T-29/T-30/T-31 vẫn theo PLAN), và không gộp môi trường Python/Docker.

## Module TV3 sở hữu

| Module | Ghi chú |
| --- | --- |
| VietQR: decode ảnh → payload, parse TLV + CRC, encode | Có `POST /v1/qr/decode` để TV2 dùng lại (K02) |
| `fw_common`: normaliser, bank aliases/BIN, `recipient_key`, reason codes, Pydantic contracts | TV1 **import**, không tự viết lại (K01) |
| Org Registry | Seed 10 tổ chức demo do TV3 curate, mở rộng lên 50 ở G3 |
| Group Trust store + API | UI `/setup` thuộc TV2 (K09 PENDING) |
| Evidence Store: schema, ingestion, dedup, lifecycle, TTL, seed (public + simulation) | Ghi từ Guardian là PENDING (K06) |
| Name Inquiry mock | |
| SafeTransfer engine: claim providers, policy, `POST /v1/transfer-risk` | K03, K04 |
| Trang web tối giản **SafeTransfer Check** (HTML tĩnh do FastAPI phục vụ) | Để demo độc lập, và là **đích của nút Banking** từ Discord (D-077); không có simulator riêng trong MVP |
| Shared Discord Identity Helper (`guild_hash`, `member_hash`, `reporter_hash`) + fixture IH01 | T-37, D-078; phục vụ luồng 2 (evidence) và luồng 3 (`/setup`); TV2 dùng, TV1 tuân theo cùng đặc tả nếu tự sinh định danh cần đối chiếu |
| FastAPI app shell, config, auth API key, logging, health | |
| Golden fixtures, eval set, đo latency | |
| Tích hợp end-to-end, demo script | TV3 chủ trì |

## Điểm giao với TV khác (ai cần chốt gì)

| Với | Hạng mục contract | Hướng phụ thuộc |
| --- | --- | --- |
| TV1 | K01 (import `fw_common`), K06 (evidence từ Guardian), K07 (`ClaimContext` + `screening_id`), K08 (`/v1/screen`), K11 (stack) | TV1 dùng thư viện của TV3; TV3 đọc claim context từ TV1 |
| TV2 | K01 (dùng identity helper + chạy IH01), K02 (định dạng upload ảnh QR), K03 (trường UI cần hiển thị), K06 (mod confirm / nút Báo cáo), K09 (payload `/setup`), K10 (nút "Chuyển khoản" → trang Check `/web`, D-077), K11 | TV2 gọi API của TV3 và dùng fixtures của TV3 làm mock |
| Cả nhóm | K04 (decision table: `amount_band`, group mismatch hard/soft), K12 (hosting) | |

**Ba luồng nghiệp vụ (D-077):** (1) Guardian: bot TV2 → TV1 → TV3 (TV3 chỉ nhận `ClaimContext`/định danh đã xử lý, không nhận tin nhắn hay Discord ID thô); (2) Báo cáo/xác nhận moderator: bot TV2 → `POST /v1/evidence`; (3) Group Trust: `/setup` của bot TV2 → `PUT /v1/groups/{guild_hash}/trust`. Luồng 2 và 3 không bắt buộc qua Guardian.

Đánh đổi đã chấp nhận: khối lượng TV3 tăng. Cách giảm: UI tối giản, registry 10 tổ chức trước, auth chỉ dùng API key.
