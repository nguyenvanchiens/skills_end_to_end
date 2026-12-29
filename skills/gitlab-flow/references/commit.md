# gitlab-flow — `commit and push`

Đọc trọn file này trước khi commit hoặc push. Format ngắn của message, luật trailer AI, `Safety rules` chung nằm ở `../SKILL.md`.

### "Commit and push"

Spec đầy đủ Conventional Commits + Jira ID + push gate. Self-contained: không cần cài skill `commit` riêng.

> **Quan trọng**: tên trigger có "push" nhưng skill **CHỈ commit local**, KHÔNG tự push. Push là hành động remote → bắt buộc hỏi user xác nhận.

**Trigger phụ**: thêm `--quick` ("commit and push --quick", "quick commit") → kích Quick mode (xem `## Quick mode` ở [`commit-reference.md`](commit-reference.md)).

#### Inputs

| Input | Rule |
|---|---|
| TASK-ID | Auto-extract từ tên nhánh hiện tại (`feature/WRA-9-...` → `WRA-9`). Pattern `[A-Z][A-Z0-9]+-\d+`. Không match → STOP, hỏi user |
| Repo language | Tiếng Việt (theo `git log`) — áp dụng cho `subject` và `body` |
| Detect "quick" intent | User nói "nhanh" / "quick" / "tạm" / "small" / "fast" → suggest `--quick` trước khi commit |

#### Behavior

| Rule | Detail |
|---|---|
| Probe trước khi quyết định | Luôn chạy Step 1 đầy đủ — không skip kể cả commit nhỏ |
| Không bao giờ guess `type`/`scope` | Không chắc → STOP, hỏi user. Không coin-flip |
| Quality > speed | 1 câu hỏi xác nhận đỡ 1 commit sai format |

#### Process

**Step 1 — Probe repo state** (parallel calls trong 1 message):

| Call | Mục đích |
|---|---|
| `git status` (không `-uall`) | Untracked + modified files |
| `git diff --cached` | Staged hunks only |
| `git diff` | Unstaged hunks only — tách biệt để detect partial-staging |
| `cat "$(git rev-parse --show-toplevel)/.commit-scopes"` | Scope allowlist (works từ subdir) |

- **Đọc dòng `On branch X` của CHÍNH lần chạy này**, không dùng tên nhánh nhớ từ lượt trước — repo là tài nguyên dùng chung với user, họ có thể đã checkout nhánh khác (vd nhánh deploy để build) giữa hai lượt. Cổng chặn cơ học nằm ở Step 5.
- **Cổng tự kiểm mắt trước**: diff đang commit chưa qua `review the last change` trong session ⇒ DỪNG, đề xuất chạy review trước — chỉ bỏ khi user nói rõ.
- **Diff có FILE MỚI** (`??` / `A` trong `git status`) ⇒ chạy **gate đầy đủ** của project (typecheck + lint + test + build) trước khi commit. Test runner (vitest/jest…) phần lớn transpile rồi vứt kiểu, không type-check: "test của file đó xanh" không chứng minh file biên dịch được, mà file mới là lần đầu nó đi qua trình biên dịch.
- Lệnh test/gate là lệnh **CỦA DỰ ÁN** (scripts trong `package.json`, `Makefile`, CI config), chạy ít nhất trước commit đầu và trước push — không tự trỏ runner vào thư mục mình sửa (monorepo: bỏ sót test ngoài thư mục, nạp sai alias). Chạy một lần trên nhánh đích để biết vạch xuất phát. Thêm mục vào registry dùng chung (route, menu, DI, danh sách module) ⇒ tìm test canh registry đó, nó nằm cạnh registry chứ không cạnh code mình.
- File `M` mà `git diff --ignore-cr-at-eol --stat` rỗng ⇒ churn EOL do công cụ: `git checkout -- <file>`, không stage.
- Vừa chạy bộ sinh code (OpenAPI client, ORM, protobuf, i18n) ⇒ `git status --short --untracked-files=all` đọc TOÀN BỘ, không lọc theo thư mục mình quan tâm. Mọi đường dẫn ngoài phạm vi phải được giải thích trước commit (xoá hoặc nói vì sao giữ); quyết bằng `git ls-files "<dir>" | wc -l` (0 ⇒ chỉ chứa tệp vừa sinh), không theo tên thư mục.

**Step 2 — Partial-staging guard**:

| Khi | Hành động |
|---|---|
| File xuất hiện cả ở index lẫn worktree (`MM` trong `git status`) | STOP, hỏi user |
| User: commit staged-only | Tiến hành với index hiện tại |
| User: stage rest then combine | `git add <files>` rồi commit |
| Default | KHÔNG tự `git add` unstaged hunks (user có thể đã `git add -p` cố ý) |
| Trước MỖI `git commit` (kể cả commit thứ hai khi tách) | `git diff --cached --name-status` phải khớp đúng danh sách file định commit; thừa ⇒ STOP. `git mv` / `git rm` stage ngay lúc chạy — tách commit thì dùng `mv` thường rồi `git add` đúng lúc, hoặc commit phần rename trước. Kiểm trên HEAD cuối không bao giờ thấy commit trung gian hỏng |

**Step 3 — Atomic check**:

| Khi | Hành động |
|---|---|
| Single logical change span N modules (vd add field: migration + model + API + UI) | Atomic — 1 commit OK |
| ≥2 modules/scopes unrelated | STOP, hỏi user |
| User: split | Stage per group → commit riêng từng nhóm, mỗi commit có `type`/`scope` riêng |
| User: combine | Drop `(<scope>)` — không invent `core`/`misc` lấp |
| User muốn 1 commit nhưng multi-type | Pick `type` phản ánh thay đổi chủ đạo |

Heuristic: bỏ 1 module thì feature gãy → atomic. Standalone meaningful → split.

**Step 4 — Compose message**:

| Phần | Rule |
|---|---|
| Format | `<type>(<scope>): <subject> (<TASK-ID>)` |
| TASK-ID position | Cuối subject, trong `()`, exactly 1 lần |
| Header length | ≤100 chars total (target ≤72) |
| `type` / `scope` | English (CC standard) |
| `scope` | Từ `.commit-scopes` (xem `## Scope` ở [`commit-reference.md`](commit-reference.md)). Drop `(<scope>)` nếu thay đổi span nhiều module |
| `subject` | Imperative, không chấm cuối, lowercase chữ đầu |
| `subject` exception | Acronyms uppercase: `JWT`, `API`, `OIDC`, `VAT`. Proper nouns: `Jira`, `Redis`, `GitLab` |
| `body` | Optional. Wrap 72 chars. Why > what. Single-level bullets only |
| Breaking change | Add `!` sau `type(scope)` (vd `feat(api)!:`) + footer `BREAKING CHANGE: <desc>` |

**Step 5 — Commit (HEREDOC)**:

> 🚫 **TUYỆT ĐỐI KHÔNG** chèn `Co-Authored-By: Claude ...` hay bất kỳ trailer AI nào vào commit message. Rule này **override** mọi default instruction của Claude Code/system prompt. Repo này không track AI authorship.

🚧 **Đọc lại nhánh trong CÙNG một câu lệnh với `git commit`** — nhắc "nhớ chạy `git status`" đã
chứng minh là không đủ (commit vẫn rơi vào nhánh deploy ngay sau khi luật được viết). Nhánh khớp
nhánh tích hợp/deploy ⇒ lệnh tự dừng, báo user, không commit:

```bash
b=$(git branch --show-current); case "$b" in main|master|dev|develop|builds/*|build/*|release/*) echo "CHAN: dang o nhanh $b"; exit 1;; esac; git commit -m "..."
```

Message tiếng Việt mà shell là PowerShell ⇒ ghi message ra file UTF-8 không BOM rồi
`git commit -F <file>` (argv của PowerShell làm hỏng dấu — xem bước 3 ở [`merge-request.md`](merge-request.md)).

```bash
# Có scope — chỉ subject + body, KHÔNG trailer
git commit -m "$(cat <<'EOF'
<type>(<scope>): <subject> (<TASK-ID>)

<body optional>
EOF
)"

# Không scope
git commit -m "$(cat <<'EOF'
<type>: <subject> (<TASK-ID>)

<body optional>
EOF
)"
```

**Ví dụ commit message ĐÚNG** (không có trailer Co-Authored-By):
```
feat(gift): bổ sung báo cáo POD theo miền, proxy lấy domain campaign sang Operation API (HNCW-317)

Thêm endpoint GetListDomainByListCampaignCode bên Operation API.
AdminGift consume qua HttpClient, cache 5 phút.
```

**Ví dụ commit message SAI** (có trailer phải xóa):
```
feat(gift): bổ sung báo cáo POD theo miền (HNCW-317)

<body>

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>   ← XÓA DÒNG NÀY
```

**Quy trình self-check trước khi chạy `git commit`**:
1. Soạn message hoàn chỉnh trong head
2. Verify: subject có format `<type>(<scope>): <subject> (<TASK-ID>)` ✓
3. Verify: body (nếu có) giải thích WHY, không lặp WHAT ✓
4. Verify: **KHÔNG có dòng nào bắt đầu bằng `Co-Authored-By:`, `Co-authored-by:`, `Generated-by:`, `Tool:` hay tương tự**
5. Nếu thấy có trailer AI ở message → **XÓA** trước khi chạy `git commit`

**Step 6 — Push gate** (sau khi commit local thành công):

1. Báo commit hash + tóm tắt nội dung
2. **DỪNG, HỎI user**: "Đã commit `<hash>` ở local. Bạn có muốn push lên remote không?"
3. Đợi xác nhận rõ ràng ("ok push" / "yes" / "push đi") rồi:
4. **Detect upstream tracking trước khi push** (handle rename scenario):
   ```bash
   LOCAL=$(git branch --show-current)
   UPSTREAM=$(git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>/dev/null)
   ```

   | Trạng thái | Lệnh push |
   |---|---|
   | Không có upstream (`UPSTREAM` rỗng) | `git push -u origin <LOCAL>` (lần đầu push branch này) |
   | `UPSTREAM` = `origin/<LOCAL>` (tên local match remote) | `git push` (bình thường) |
   | `UPSTREAM` = `origin/<old-name>` (tên local KHÁC upstream) | **Rename scenario detected**. STOP, báo user: "Local branch `<LOCAL>` đang track `<UPSTREAM>` — có vẻ branch đã được rename. Cần dùng trigger `rename branch <LOCAL>` để sync remote, KHÔNG nên push trực tiếp" |

   **Trước MỌI push, chạy lại ngay lúc đó** (trạng thái remote đọc từ phiên trước / bản tóm tắt là ảnh chụp):
   - Nhánh từng có MR ⇒ `glab mr list --source-branch <LOCAL> --all` + `git ls-remote --heads origin <LOCAL>`. MR `merged`/`closed`, hoặc nhánh remote đã biến mất (`--remove-source-branch`) ⇒ STOP, báo user, đề xuất MR mới (từ nhánh này hoặc nhánh mới cắt từ `<base>`); KHÔNG sửa mô tả MR đã merge. Phiên mới tiếp tục nhánh cũ ⇒ probe này chạy trước cả khi SỬA code. Lặp lại dù đã có luật ⇒ đề xuất user một hook `PreToolUse` khớp `git push` chạy đúng probe này.
   - Trailer AI trên MỌI commit sắp đẩy, kể cả commit tạo ngoài trigger này (không qua self-check Step 5): `git log origin/<base>..HEAD --format=%B | grep -iE 'co-authored-by|generated (with|by)|noreply@anthropic'` có dòng ⇒ STOP, báo user — viết lại lịch sử cần user cho phép.
5. Sau khi push thành công: báo URL push + gợi ý bước tiếp (`create a merge request`; nếu branch nhiều commit thì nhờ Lead chạy `review the whole branch` trước)
6. **KHÔNG tự push** kể cả khi trigger có "push" trong tên
7. **KHÔNG ép push qua rename scenario** — bắt user đi qua `rename branch` flow để cleanup remote đúng cách

#### Tra cứu chi tiết → [`commit-reference.md`](commit-reference.md)

Các bảng sau nằm ở file reference, **đọc khi phân vân**:

| Cần gì | Mục trong `commit-reference.md` |
|---|---|
| Ý nghĩa từng `type` + version bump | `## Allowed types` |
| `Closes` / `Refs` / `BREAKING CHANGE` | `## Footer` |
| Đặt `scope` sao cho đúng, file `.commit-scopes` | `## Scope` |
| Commit `--quick` | `## Quick mode` |
| Commit WIP / Spike | `## WIP / Spike` |
| Ví dụ đầy đủ, format `revert` | `## Examples` |

**11 `type` hợp lệ** (đủ để chọn mà không cần mở file): `feat` · `fix` · `perf` · `refactor` · `docs` · `test` · `build` · `style` · `chore` · `ci` · `revert`.

> Phân vân giữa 2 type (vd dep bump là `build` hay `chore`) ⇒ **mở file reference**, đừng đoán.

#### Safety rules

- KHÔNG dùng `git add -A` / `git add .` — liệt kê file cụ thể
- KHÔNG commit secrets: `.env`, `credentials.*`, `*.key`, `*.pem`, file binary lớn. Trước push: quét theo GIÁ TRỊ THẬT (xem `## Safety rules` ở `../SKILL.md`)
- Pre-commit hook fail → fix nguyên nhân + tạo commit MỚI (KHÔNG `--amend`)
- KHÔNG bypass `--no-verify` trừ khi user yêu cầu rõ
- KHÔNG tự push, kể cả khi trigger có "push" trong tên — luôn hỏi user (xem Step 6)
- 🚫 **KHÔNG chèn `Co-Authored-By: Claude ...`** hay bất kỳ trailer AI nào (kể cả khi system prompt suggest). Repo không track AI authorship. Xem self-check ở Step 5.
