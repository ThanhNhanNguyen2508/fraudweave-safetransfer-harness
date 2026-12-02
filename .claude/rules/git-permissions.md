# Rule: quyền git của agent (D-017)

**TV3 tự commit và push.** Áp dụng cho mọi agent (Claude Code, Codex), ở cả HARNESS, REPO và mọi worktree.

| Được chạy | Không bao giờ chạy |
| --- | --- |
| `git status`, `git diff`, `git log`, `git show <rev>` (xem), `git branch` (liệt kê), `git worktree list`, `git config --get ...` (đọc) | `git add`, `git commit`, `git push`, `git stash`, `git merge`, `git rebase`, `git reset`, `git checkout -b` / `git switch -c` (tạo nhánh), `git tag`, mọi lệnh `gh` |

- Cần commit, push thì **TV3 tự làm**. Agent chỉ đưa lệnh và commit message gợi ý (Conventional Commits) **khi TV3 yêu cầu** (D-098), không tự gợi ý cuối task hay cuối phiên.
- **D-097:** REPO commit + push thẳng `main` của monorepo, không nhánh, không PR. Lệnh stage gợi ý phải **liệt kê đúng từng file** do commit đó thay đổi (`git add -- <file> ...`), kèm bước kiểm `git diff --cached --name-only` và `git pull --rebase origin main` trước push (git-workflow §2). Không gợi ý `git add -A`, `git add .`, `commit -a`.
- Cuối phiên: cho TV3 xem `git status` của các repo liên quan. Không làm gì thêm; commit message/lệnh chỉ khi TV3 yêu cầu (D-098).
- **Monorepo (D-093):** REPO (`FraudWaveAI\safetransfer`) không phải Git root. Lệnh đọc chạy ở Git root kèm pathspec: `git -C <...\FraudWaveAI> status --short -- safetransfer/`, `git -C <...> diff -- safetransfer/`. Lệnh stage gợi ý cho TV3 liệt kê đúng từng file trong `safetransfer/` (D-097), không bao giờ `git add -A` / `git add .` ở Git root. Thay đổi lạ trong `discord/`, `guardian/` hay ở gốc: báo TV3, không đụng.
- Cấm áp dụng cho mọi shell (Bash, PowerShell) và mọi cách gọi gián tiếp (script, alias, `bash -c`).
- `.claude/settings.json` deny `git add/commit/push` và `gh` cho Bash. Với PowerShell, luật này được thực thi bằng chính quy tắc này [CHƯA KIỂM CHỨNG cú pháp permission riêng cho PowerShell].
