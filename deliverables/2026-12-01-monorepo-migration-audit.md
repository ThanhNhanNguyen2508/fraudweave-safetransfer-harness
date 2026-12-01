# Migration Harness sang Product Monorepo `FraudWaveAI` (D-093)

> Phiên 25, 01/12/2026. Chỉ đổi vị trí và ranh giới thực thi, không đổi hành vi sản phẩm, contract hay trạng thái task. **Nghiệm thu PASS (D-094), xem §9**; mục 7 bên dưới là trạng thái trước nghiệm thu. Agent không commit, không xoá, không đụng DB/secret.
>
> **Phân xử của TV3 (01/12):** D-093(4) duyệt, giữ Compose project `fraudwaveai-momo`; R1 → đã sửa lệnh trong `safetransfer/README.md:16` và `safetransfer/AGENTS.md:14` (có `-p`); R2 → **TV1** kiểm tra và xử lý; R3 → ghi nhận cho giai đoạn tích hợp CI/CD; không sửa code TV1/TV2.

## 1. Kết quả audit

| Hạng mục | Kết quả | Mức |
| --- | --- | --- |
| Git root mới | `Implements\FraudWaveAI`, `main` = `8f56db8`, sạch, `origin` = `github.com/ThanhNhanNguyen2508/FraudWaveAI`; remote phụ `tv1`, `tv2`, `tv3` (repo cũ đổi tên `FraudWaveAI_SafeTransfer`) | [ĐÃ XÁC MINH] |
| `safetransfer/` ↔ repo cũ | Tree `0ba62e8…` = tree `tv3/main` `b022fb6` = HEAD repo cũ; working tree cũ sạch (không file tracked chưa commit, 0 stash) → **giống hệt**. Gồm T-26 (`e536e55`) và `docs/demo-script.md` (`d5a535c`) | [ĐÃ XÁC MINH] |
| `discord/` ↔ `Integration_References\TV2` | Tree `452d61b…` = `e8dcd86` (`discord-foundation`, bản đã audit chéo); bản local sạch | [ĐÃ XÁC MINH] |
| `guardian/` | Tree `dd2fb60…` = `tv1/main` `26afd66` | [ĐÃ XÁC MINH] |
| Nhánh local repo cũ | 20 nhánh (`main` + 19 `tv3/*`), mọi SHA có trong lịch sử monorepo | [ĐÃ XÁC MINH] |
| `.gitignore` theo module | `safetransfer/.env`, `.venv/`, `out/` bị `safetransfer/.gitignore` loại; `discord/.env`, `guardian/.env` cũng vậy | [ĐÃ XÁC MINH] `git check-ignore` |
| Line ending | 50 file `safetransfer/contracts/**` đều LF trong index | [ĐÃ XÁC MINH] |
| REPO không trỏ HARNESS/SANDBOX/thư mục cũ | `git grep` rỗng | [ĐÃ XÁC MINH] |

## 2. Rủi ro phát hiện (không tự sửa)

| # | Rủi ro | Ảnh hưởng | Đề xuất / chủ |
| --- | --- | --- | --- |
| R1 (**đã xử lý tài liệu**, xem 7b) | **Docker Compose project theo tên thư mục.** DB demo T-34-C nằm ở project `fraudwaveai-momo`, volume `fraudwaveai-momo_fraudweave-pgdata` (tạo 27/11). `docker compose up` trong `safetransfer\` không `-p` → project `safetransfer`, volume rỗng mới, tranh cổng 5432 | Mất "DB demo" (không mất dữ liệu, chỉ trỏ sai) | Luôn `-p fraudwaveai-momo` hoặc `COMPOSE_PROJECT_NAME` trong `safetransfer\.env` (TV3). `safetransfer/README.md:16` và `AGENTS.md:14` vẫn ghi lệnh không `-p` (đúng cho clone mới, sai cho máy TV3): TV3 quyết có sửa REPO doc không |
| R2 (**giao TV1**, xem 7b-d) | **Guardian phụ thuộc `fraudweave` qua git URL** `github.com/ThanhNhanNguyen2508/FraudWaveAI`, branch `main` (`guardian/pyproject.toml`), lock ghim `#69eaa9e`. Tên này giờ là monorepo: commit `69eaa9e` vẫn có trong lịch sử nên lock cũ còn chạy được [GIẢ ĐỊNH, chưa chạy `uv sync` ở guardian], nhưng `uv lock`/upgrade lấy `main` mới sẽ không thấy `pyproject.toml` ở gốc (cần `subdirectory = "safetransfer"` hoặc path dependency) | TV1 mất bản `fraudweave` mới (T-26, T-27, T-37…) | **TV1 sửa** (file của TV1); ghi vào câu hỏi K01/K11. Agent không sửa |
| R3 (**ghi nhận cho tích hợp CI/CD**) | **CI:** GitHub chỉ chạy `.github/workflows/` ở gốc. `discord/.github`, `guardian/.github` không còn chạy; SafeTransfer chưa có CI | Mất kiểm tra tự động của TV1/TV2 | Việc chung cả nhóm, chưa có task; không tạo task mới [CHƯA KIỂM CHỨNG trên GitHub] |
| R4 | `tv2/main` = `47ed4d6` (Initial commit), bản Discord nằm ở `tv2/discord-foundation` | Không ảnh hưởng (đã import đúng `e8dcd86`) | Chỉ ghi nhận |
| R5 | Monorepo chưa đặt `user.email` mức `--local` (D-016); global đã là noreply | Commit vẫn dùng noreply | TV3 tuỳ chọn `git -C ...\FraudWaveAI config --local user.email <noreply>` |
| R6 | Handoff chưa gửi `handoff/2026-12-01-tv2-identity-helper-ih01.md` và `…-tv1-identity-spec.md` ghi repo `FraudWaveAI-Momo` + SHA placeholder | Đồng đội tìm sai repo | Khi điền SHA: commit T-37 là `1551605` (có trong monorepo), file ở `safetransfer/src/fraudweave/common/identity.py`. TV3 sửa trước khi gửi |

## 3. File HARNESS đã sửa (đường dẫn active)

| File | Thay đổi |
| --- | --- |
| `.claude/settings.json` | `additionalDirectories`: repo cũ → `Implements\FraudWaveAI`; deny `Edit` cho `FraudWaveAI/{discord,guardian}/**` và `worktrees/*/{discord,guardian}/**` (đã thử: Edit vào `discord/` bị chặn) |
| `AGENTS.md` §2, §7 | REPO = `FraudWaveAI\safetransfer`; Git root khác REPO; TV1/TV2 chỉ đọc; không gộp môi trường; nhánh/PR ở monorepo, pathspec `-- safetransfer/`; worktree của monorepo |
| `README.md` | Đường dẫn REPO mới |
| `MAP.md` | Header, §2 (Git root, 3 module, nguồn import), §4 worktree, §1 thêm file này |
| `PLAN.md` | Dòng chú thích: REPO = `FraudWaveAI\safetransfer` (không đổi task/trạng thái) |
| `context/git-workflow.md` | §0 Git root vs module root, §0b Docker Compose, §2, §4 (bước 9 + ghi chú `git grep` trong thư mục con), §5 worktree + ghi chú phác thảo script cho T-04b, §6 clone máy mới |
| `context/team-and-ownership.md` | Ghi chú monorepo, ownership không đổi |
| `context/decisions.md` | D-093 |
| `.claude/rules/git-permissions.md` | Lệnh đọc ở Git root kèm pathspec; không `git add -A`/`.` |
| `.claude/skills/implement-task/SKILL.md` | REPO, GIT_ROOT, cwd của `uv`, git có pathspec, bước 7 |
| `.claude/skills/close-session/SKILL.md` | Bước 7: status monorepo tách `safetransfer/`, stage có pathspec |
| `.claude/skills/contract-audit/SKILL.md` | Bước 1: chỉ quét `safetransfer/` |
| `.claude/agents/code-reviewer.md`, `contract-auditor.md` | REPO mới, Git root, phạm vi chỉ đọc |

**Giữ nguyên có chủ ý (provenance):** D-016 và các decision cũ; handoff 27–28/11; audit chéo TV2 (`Integration_References/TV2`, `c7c4469`); plan T-37 (lệnh `git -C` cũ, task đã done); session-log; `FREEZE.json` (`product_revision`, các SHA vẫn có trong monorepo); `sources/` (chỉ đọc). Không đổi: `CONTRACT_STATUS.md`, `SPEC.md`, `CLAUDE.md` (chỉ trỏ qua MAP/AGENTS), `sandbox-experiment`, `add-golden-case`, `handoff-note` (dùng đường dẫn tương đối REPO), rules khác.

## 4. Verification (agent chạy, không DB)

| Kiểm tra | Kết quả |
| --- | --- |
| `uv sync --frozen` trong `FraudWaveAI\safetransfer` (tạo `.venv` mới, gitignored) | OK |
| `uv run pytest -q --basetemp <scratchpad>` (unset biến DB/key) | **1747 passed, 330 skipped**, 272 s |
| `ruff check .` / `ruff format --check .` | sạch / 141 file đã format |
| `scripts/export_openapi.py --check` | up to date |
| contract-audit | 8 marker (K06×2, K07×3, K09×2, K12×1; ở `contracts.py`, `ingestion.py`, `registry/service.py`, `claim_providers.py`, `web_guard.py`) đúng định dạng, đều PENDING; bản sao REPO khớp nhãn K01–K12; 12 fixture golden; **0 lệch** |
| Monorepo `git status` sau khi chạy | sạch |
| Không còn active reference tới 2 thư mục cũ trong HARNESS | còn lại chỉ là provenance/giải thích (mục 3) |
| Docker | volume `fraudwaveai-momo_fraudweave-pgdata` còn; container `fraudwaveai-momo-db-1` **đang dừng** (Exited 0, không do agent) nên chưa đếm được 40/62 |

## 5. Tài nguyên local cần chuyển hoặc bảo toàn

| Tài nguyên | Ở đâu | Làm gì |
| --- | --- | --- |
| `.env` (FW_HMAC_KEY hiện hành, DATABASE_URL, POSTGRES_PASSWORD, API_KEYS, grants, FW_TEST_DATABASE_URL…) | repo cũ, chưa có ở `safetransfer\` | **TV3 chép nguyên file**, không tạo key mới (đổi key = mọi `recipient_key` trong DB demo vô hiệu) |
| `FW_IDENTITY_HMAC_KEY` | nếu có thì trong `.env` cũ hoặc nơi TV3 cấp cho TV2 | giữ nguyên, không xoay |
| DB demo (40 org/62 tài khoản, seed, `fraudweave_test`) | volume Docker, không nằm trong thư mục | dùng `-p fraudwaveai-momo`; không `down -v` |
| `out/demo_qr/*.png` (3 ảnh) | repo cũ | sinh lại được (`scripts/gen_demo_qr.py`); chép để tiện |
| `out/eval/post-fix-r2.txt` | repo cũ | **chép** (báo cáo eval r2, bằng chứng T-24; sinh lại phải chạy eval) |
| `.venv` | repo cũ | không chép; đã tạo mới bằng `uv sync --frozen` |
| `Data_staging\` (handoff v1.1, approvals) | ngoài mọi repo | không đổi; `FW_DATASET_STAGING` vẫn trỏ đúng |
| SANDBOX, HARNESS | không đổi | — |

Lệnh gợi ý (PowerShell, **TV3 tự chạy**; không in nội dung `.env`):

```powershell
$old = "C:\Users\Dell\Downloads\MomoTechDay\Implements\Source code-SafeTransfer\FraudWaveAI-Momo"
$new = "C:\Users\Dell\Downloads\MomoTechDay\Implements\FraudWaveAI\safetransfer"
if (-not (Test-Path "$new\.env")) { Copy-Item "$old\.env" "$new\.env" }
Add-Content "$new\.env" "`nCOMPOSE_PROJECT_NAME=fraudwaveai-momo"      # hoặc luôn dùng -p
if (-not (Test-Path "$new\out")) { Copy-Item "$old\out" "$new\out" -Recurse }
cd $new
uv sync --frozen
docker compose -p fraudwaveai-momo config --volumes                     # mong đợi: fraudweave-pgdata
docker compose -p fraudwaveai-momo up -d --no-recreate db
docker compose -p fraudwaveai-momo ps                                    # fraudwaveai-momo-db-1 healthy
docker exec fraudwaveai-momo-db-1 psql -U fraudweave -d fraudweave -At -c "SELECT count(*) FROM orgs WHERE NOT is_synthetic; SELECT count(*) FROM org_official_accounts a JOIN orgs o USING (org_id) WHERE NOT o.is_synthetic;"   # mong đợi 40 và 62
git -C ..\ status --short                                                # phải sạch (.env, out, .venv bị ignore)
```

## 6. Regression TV3 cần chạy trên monorepo (sau mục 5)

1. Full Postgres: `cd ...\FraudWaveAI\safetransfer; uv run pytest --basetemp <thư mục tạm>` với `FW_TEST_DATABASE_URL` từ `.env` → mong đợi như D-091: ~2073 pass, 3 skip cố ý (+1 nếu thiếu `FW_DATASET_STAGING`), 0 fail.
2. A0: đặt `FW_DATASET_STAGING` rồi `uv run pytest tests/unit/test_dataset_validate_script.py` → 9 pass.
3. Idempotency trên DB demo: `uv run python scripts/dataset_import.py --approval <approval>` (dry run) → created=0, unchanged 40/62 (chứng minh DB + `FW_HMAC_KEY` cũ vẫn khớp).
4. Smoke `/web` demo (G2 Xanh, R3 Đỏ) theo checklist T-34-C mục 1.
5. Không chạy test của `discord/`/`guardian/` trong môi trường SafeTransfer; muốn chạy thì dùng `uv`/venv riêng của module đó (TV1/TV2).

## 7. Checklist xoá thư mục cũ

| Thư mục | Trạng thái | Điều kiện để chuyển SAFE TO DELETE |
| --- | --- | --- |
| `Source code-SafeTransfer\FraudWaveAI-Momo` | **NOT SAFE TO DELETE** | (a) `.env` đã chép và TV3 xác nhận DB đếm 40/62 qua `safetransfer\`; (b) `out/eval/post-fix-r2.txt` đã chép; (c) regression mục 6 pass; (d) không còn chạy `docker compose` từ thư mục cũ (xoá thư mục không xoá volume). Code và 20 nhánh đã có trong monorepo [ĐÃ XÁC MINH] |
| `Integration_References\TV2` | **SAFE TO DELETE** (về nội dung) | Tree = `discord/` [ĐÃ XÁC MINH], working tree sạch, không file ignored; nhánh `discord-foundation` còn trên remote `tv2`. Nên xoá sau khi TV3 nghiệm thu migration |
| `Source code-SafeTransfer\` (thư mục cha) | NOT SAFE cho tới khi xoá xong thư mục con | — |

## 7b. Hướng dẫn migration bổ sung

**a. Thay đổi REPO đang nằm trên `main` của monorepo** (`safetransfer/README.md`, `safetransfer/AGENTS.md`, chưa commit). Không commit thẳng lên `main` (AGENTS §7); TV3 tạo nhánh rồi mới commit:

```powershell
cd "C:\Users\Dell\Downloads\MomoTechDay\Implements\FraudWaveAI"
git switch -c tv3/docs-compose-project-name
git add -- safetransfer/README.md safetransfer/AGENTS.md
git commit -m "docs(safetransfer): pin Docker Compose project name to keep the local DB volume (D-093)"
```

**b. Còn 2 chỗ nhắc `docker compose up -d db` không có `-p`** (TV3 chỉ duyệt README/AGENTS nên agent không sửa): comment `safetransfer/docker-compose.yml:2` và docstring `safetransfer/tests/unit/test_migrations.py:6`. Cách bền hơn, nếu TV3 muốn sau này: thêm khoá top-level `name: fraudwaveai-momo` vào `docker-compose.yml` để lệnh nào cũng dùng đúng project [GIẢ ĐỊNH theo đặc tả Compose, chưa thử trên máy này].

**c. Cấu hình agent ngoài HARNESS cần TV3 tự sửa.** `~/.claude/settings.json` (cấp người dùng, auto mode) có dòng "Trusted repo" vẫn ghi `Source code-SafeTransfer/FraudWaveAI-Momo` là REPO. Agent không tự sửa (thay đổi mức tin cậy toàn cục). Đề xuất thay đoạn trong ngoặc bằng: `(`FraudWaveAI` monorepo at github.com/ThanhNhanNguyen2508/FraudWaveAI with `FraudWaveAI/safetransfer` as REPO, `discord/` and `guardian/` owned by teammates and read-only for the agent, `Test-for-agent` as SANDBOX, `worktrees/` for parallel sessions)`. Không thấy đường dẫn cũ trong `CLAUDE.local.md`, `.vscode/`, memory.

**d. R2 — nội dung gửi TV1** (TV3 tự chuyển):
> Monorepo `ThanhNhanNguyen2508/FraudWaveAI` giờ chứa `safetransfer/` (package `fraudweave`), không còn `pyproject.toml` ở gốc. `guardian/pyproject.toml` đang trỏ `fraudweave = { git = ".../FraudWaveAI", branch = "main" }` và `uv.lock` ghim `#69eaa9e` (commit cũ, vẫn có trong lịch sử nên lock hiện tại có thể còn chạy). Lần `uv lock` tới sẽ lỗi hoặc không lấy được bản mới (T-26 cache theo mode, T-27, T-37 identity). Nhờ bạn chọn và kiểm: thêm `subdirectory = "safetransfer"` vào source git, hoặc path dependency `{ path = "../safetransfer", editable = true }` khi chạy trong monorepo; rồi `uv lock` + chạy test Guardian. Môi trường Guardian vẫn riêng, không gộp với SafeTransfer.

**e. R3 — CI/CD:** ghi nhận cho giai đoạn tích hợp. Cho tới khi đó, chất lượng `safetransfer/` dựa vào lệnh chạy tay của TV3 (checklist git-workflow §4) và các lần nghiệm thu Postgres.

**f. Thứ tự sau khi TV3 nghiệm thu:**
1. Chạy xong mục 5 và 6; báo số liệu để agent ghi nghiệm thu D-093.
2. Commit HARNESS và nhánh REPO ở (a).
3. Xoá `Integration_References\TV2`, rồi `Source code-SafeTransfer\FraudWaveAI-Momo` (sau khi điều kiện mục 7 đạt). Không chạy `docker compose down` từ thư mục cũ.
4. Phiên kế tiếp: agent cập nhật MAP (bỏ dòng repo cũ ở §2), session-log; khởi động lại Claude Code để `additionalDirectories` mới có hiệu lực.

## 9. Nghiệm thu (D-094, 01/12) — PASS

| Tiêu chí | Kết quả | Nguồn |
| --- | --- | --- |
| Compose project `fraudwaveai-momo`, Postgres healthy | PASS; container `fraudwaveai-momo-db-1` healthy, chỉ mount volume `fraudwaveai-momo_fraudweave-pgdata` | TV3 + [ĐÃ XÁC MINH] `docker inspect` |
| DB count | 40 org thật, 62 tài khoản của org thật, 3 org synthetic (seed), alembic `0001` | [ĐÃ XÁC MINH] `psql` chỉ SELECT count |
| Registry dry run | created=0, unchanged 40 / 62; 0 evidence trên tài khoản import (chứng minh `FW_HMAC_KEY` cũ còn khớp) | TV3 báo |
| Full regression Postgres trên `safetransfer` | 2074 pass, 3 skip cố ý, 0 fail, 407,46 s; không còn skip `FW_DATASET_STAGING` (so D-091: 2073 + 4 skip) | TV3 báo |
| `.env` | có ở `safetransfer\` [ĐÃ XÁC MINH tên file, không đọc nội dung]; hash khớp bản cũ | TV3 báo |
| `out/` (3 ảnh QR + `eval/post-fix-r2.txt`) | 4/4 giống byte với bản cũ | [ĐÃ XÁC MINH] `cmp` |
| Smoke `/web` G2, R3, Quỹ Hy vọng | PASS | TV3 báo |
| Active path HARNESS + monorepo | không còn tham chiếu active tới thư mục cũ (chỉ còn câu giải thích/provenance) | [ĐÃ XÁC MINH] grep |
| Trusted repo `~/.claude/settings.json` | **CHƯA SỬA**, vẫn ghi `Source code-SafeTransfer/FraudWaveAI-Momo` (mục 7b-c). Không chặn nghiệm thu, TV3 tự sửa | [ĐÃ XÁC MINH] grep |
| Thay đổi REPO README/AGENTS (`-p`) | chưa commit, đang trên `main` monorepo; cần nhánh (7b-a) | [ĐÃ XÁC MINH] `git status` |

Ghi chú: label `working_dir` của container vẫn là thư mục cũ vì `up --no-recreate` giữ container. Docker không cần thư mục đó để chạy; lệnh `docker compose -p fraudwaveai-momo ...` từ `safetransfer\` tìm container theo tên project. Nếu sau này container bị tạo lại thì vẫn dùng cùng volume [GIẢ ĐỊNH theo cách Compose đặt tên volume `<project>_<volume>`].

### Kết luận xoá

| Thư mục | Kết luận |
| --- | --- |
| `Integration_References\TV2` | **SAFE TO DELETE**: tree = `discord/` (`e8dcd86`), sạch, không file ignored, nhánh còn trên remote `tv2` |
| `Source code-SafeTransfer\FraudWaveAI-Momo` | **SAFE TO DELETE**: code + 20 nhánh có trong monorepo; `.env` (hash khớp) và `out/` đã chuyển; DB nằm trong volume Docker, không bind mount; regression + smoke PASS từ thư mục mới |

### Checklist xoá an toàn (TV3 tự làm, theo thứ tự)

1. Commit/push HARNESS và nhánh REPO (7b-a) trước, để mọi thay đổi có bản trên remote.
2. Không chạy `docker compose down` / `down -v` trong thư mục cũ. Container giữ nguyên.
3. Đóng VS Code, terminal, phiên Claude Code/Codex đang mở ở hai thư mục cũ (Windows khoá file đang mở). Thoát phiên Claude Code hiện tại vì nó vẫn giữ thư mục cũ trong danh sách thư mục bổ sung.
4. (Tuỳ chọn, phòng xa) nén lưu tạm ngoài Git, **không** gồm `.env`, `.venv`:
   `Compress-Archive -Path "...\FraudWaveAI-Momo\out", "...\FraudWaveAI-Momo\.git" -DestinationPath "...\Implements\_archive\FraudWaveAI-Momo-2026-12-01.zip"`
5. Kiểm lần cuối: `git -C "<thư mục cũ>" status --short` rỗng; `Test-Path "...\FraudWaveAI\safetransfer\.env"` = True.
6. Xoá (PowerShell): `Remove-Item -LiteralPath "C:\Users\Dell\Downloads\MomoTechDay\Implements\Integration_References" -Recurse -Force`, sau đó `Remove-Item -LiteralPath "C:\Users\Dell\Downloads\MomoTechDay\Implements\Source code-SafeTransfer" -Recurse -Force`.
7. Sau xoá: `docker compose -p fraudwaveai-momo ps` (trong `safetransfer\`) vẫn healthy; `uv run python scripts/dataset_import.py --approval <approval>` vẫn unchanged 40/62.
8. Sửa dòng Trusted repo (7b-c). Mở phiên Claude Code mới từ HARNESS. Phiên sau agent cập nhật MAP (bỏ đoạn repo cũ ở §2) và session-log.

## 8. Khởi động Claude Code các phiên sau

```powershell
cd "C:\Users\Dell\Downloads\MomoTechDay\Implements\Agent Workspace"
claude          # settings.json đã thêm ...\FraudWaveAI và SANDBOX
# Phiên song song (sau khi TV3 tạo worktree monorepo):
claude --add-dir "C:\Users\Dell\Downloads\MomoTechDay\Implements\worktrees\<tv3-nhánh>"
```

Câu đầu phiên nên nêu: "REPO = `...\FraudWaveAI\safetransfer`, Git root = `...\FraudWaveAI`, nhánh `<...>`". Thư mục cũ đã ra khỏi `additionalDirectories`; phiên đang mở có thể vẫn giữ nó cho tới khi khởi động lại.
