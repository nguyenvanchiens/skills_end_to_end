---
name: gitlab-cherrypick
description: Use khi user nói "cherry-pick to release/<app>/<v>", "cherry-pick main vào release", "backport WRA-40 sang release", "đưa commit vào release", "list releases", "list commit main 5 ngày", "patch release", hoặc khi cần đưa fix/feature đã land `main`/`dev` sang nhánh `release/<app>/<version>` đã cut. Áp dụng cho repo monorepo multi-app có release branch riêng theo app + version.
---

# GitLab Cherry-pick (main → release/<app>/<version>)

Skill này pair với `gitlab-flow` và `gitlab-sync`. Trong khi:
- `gitlab-flow` lo `feature → main`
- `gitlab-sync` lo `main → builds/dev/<app>` (deploy QA)

Skill này lo phần **`main → release/<app>/<version>`** — backport commit cụ thể để cut patch release.

> **Phạm vi**: Chỉ tập trung `main → release/<app>/<version>`. Cut release branch mới (`release/<app>/<v-mới>`), deploy prod, tag release — out of scope, Maintainer làm tay.

## Nguyên tắc cốt lõi

> **Code chỉ chảy 1 chiều từ `main` → `release/<app>/<version>`.**
> **Cherry-pick TRÊN nhánh trung gian `cherry/*`, PR ngược về `release/<app>/<version>` — KHÔNG BAO GIỜ lôi code `release/*` vào `main`.**

### Hierarchy của branch — Monorepo multi-app

```
              ┌──→ release/portal-web-admin/v1.2.0
              ├──→ release/portal-web-admin/v1.3.0
main  ────────┼──→ release/gift-api/v0.5.3                  ──→ deploy prod (Maintainer làm tay)
              ├──→ release/gift-api/v0.6.0
              └──→ release/<app>/<other-version>
```

| Tier | Branch | Vai trò |
|---|---|---|
| **Source of truth** | `main` | Integration. Mọi feature/fix đều land ở đây trước |
| **Release snapshot** | `release/<app>/<version>` | 1 nhánh cho **mỗi app + mỗi version**. Frozen sau khi cut, chỉ nhận cherry-pick patch |
| **Ephemeral** | `cherry/*` | Tạm thời, xoá ngay sau khi MR merged |

> **Key insight**: cherry-pick không phải full sync (như `gitlab-sync`) — chỉ đưa **subset commit** từ main về release. Lý do: release đã frozen, chỉ nhận patch có chủ ý, không nhận hết mọi thay đổi của main.

### Rule không bao giờ vi phạm

1. 🚫 **KHÔNG commit thẳng vào `release/<app>/<version>`** — kể cả "fix nhanh 1 dòng"
2. 🚫 **KHÔNG PR `release/<app>/* → main`** — chiều ngược, làm rác main
3. 🚫 **KHÔNG cherry-pick commit chưa land main** — main là source of truth, cherry phải có gốc rõ ràng
4. 🚫 **KHÔNG dùng `git merge main` để "đồng bộ" release** — sẽ kéo HẾT main về, vỡ frozen state. Phải cherry-pick từng commit có chủ ý
5. ✅ **Mọi cherry-pick → tạo MR `cherry/* → release/<app>/<version>`** để team review trước khi vào release

## Conventions

### Source branch (nhánh tích hợp nguồn)

> **`<source>` = nhánh tích hợp mà team merge feature vào** (source of truth để backport). Mặc định `main`. Một số project dùng `dev`/`develop`.

- Skill **KHÔNG tự đoán** `<source>`. Quy tắc:

  | Tình huống | Hành động |
  |---|---|
  | User nói rõ trong prompt (vd "cherry-pick từ dev", "backport từ develop") | Dùng luôn, **không hỏi** |
  | Mọi trường hợp còn lại | **HỎI user chọn `main` hay `dev`** (chạy `git branch -r` gợi ý tên thật) trước khi list commit |

- Một khi chốt `<source>`, dùng nhất quán cho: list commit (`git log origin/<source> ...`), loại trừ commit đã có trên release (Step 2), và đặt tên cherry branch.
- ⚠️ Đồng bộ với `gitlab-flow`: nếu project tạo feature branch từ `dev` thì `<source>` cherry-pick cũng là `dev`. Đừng cứng nhắc `main`.

### Cherry branch naming

Format: `cherry/<source>-to-release-<app>-<version>[-<desc>]` (vd `cherry/main-to-release-...` hoặc `cherry/dev-to-release-...`)

| Use case | Tên nhánh ví dụ |
|---|---|
| Cherry-pick 1-2 commit vào `release/portal-web-admin/v1.2.0` | `cherry/main-to-release-portal-web-admin-v1.2.0` |
| Cherry-pick nhiều commit cho 1 fix cụ thể | `cherry/main-to-release-gift-api-v0.5.3-WRA-334-vat-fix` |
| Cherry-pick 2 lần trong ngày trên cùng release | thêm `-2026-05-20-2` |

| Rule | Detail |
|---|---|
| Prefix | Luôn `cherry/` — KHÔNG dùng `feature/`, `fix/`, `sync/` |
| Format cơ bản | `cherry/<source>-to-release-<app>-<version>` — đọc 1 phát biết chiều, app, version |
| Slash → dash | `release/<app>/<v>` (slash) → trong cherry branch dùng dash: `<app>-<v>` |
| Optional suffix | Thêm `-<TASK-ID>-<short>` khi cherry-pick có theme rõ (vd hotfix VAT) |
| Tuổi thọ | **Ephemeral** — xoá ngay sau khi MR merged |
| Length | Target ≤ 70 chars. Quá dài → bỏ suffix `-<desc>` |

### Cherry-pick commit message

Mặc định dùng `git cherry-pick -x <SHA>` — git tự thêm dòng `(cherry picked from commit <SHA>)` vào cuối body. **Giữ nguyên** dòng này để trace về commit gốc.

| Element | Rule |
|---|---|
| Subject | Giữ NGUYÊN từ commit gốc (KHÔNG sửa) |
| Body | Giữ nguyên + dòng `(cherry picked from commit <SHA>)` cuối |
| TASK-ID | Giữ nguyên `(<TASK-ID>)` cuối subject |
| 🚫 KHÔNG thêm | `Co-Authored-By: Claude ...` (kế thừa rule `gitlab-flow`) |

**Ví dụ commit sau cherry-pick**:
```
fix(billing): tính sai VAT cho đơn hàng có discount (WRA-334)

Tách hàm tính VAT khỏi total để tránh double-apply discount.

(cherry picked from commit def5678abc1234)
```

### Target branch của MR

| Cherry branch | MR target | KHÔNG được set target = |
|---|---|---|
| `cherry/main-to-release-<app>-<v>` | `release/<app>/<v>` | ❌ `main`, ❌ `release/<app>/<v-khác>`, ❌ `builds/dev/*` |

> ⚠️ **Self-check trước khi tạo MR**:
> 1. Target **bắt buộc** là `release/<app>/<version>` — KHÔNG được PR vào `main`
> 2. Version trong cherry branch phải khớp version trong target (`cherry/...-v1.2.0` → `release/<app>/v1.2.0`)

## Triggers & Procedures

### "list releases" / "show me các release branch" / "có release nào"

Liệt kê toàn bộ `release/<app>/<version>` hiện có — giúp user pick đúng target khi cherry-pick.

```bash
git fetch --all --prune
git ls-remote --heads origin "refs/heads/release/*" | awk '{print $2}' | sed 's|refs/heads/||' | sort
```

Output ví dụ:
```
release/gift-api/v0.5.3
release/gift-api/v0.6.0
release/portal-web-admin/v1.2.0
release/portal-web-admin/v1.3.0
```

Format report cho user (group theo app):

```
## Release branches

### portal-web-admin
- v1.2.0
- v1.3.0  (latest)

### gift-api
- v0.5.3
- v0.6.0  (latest)
```

Hỏi tiếp: "Bạn muốn cherry-pick vào release nào?" → trigger `cherry-pick to release/<app>/<v>`.

### "list commit main last <N> days" / "liệt kê commit dev 5 ngày" / "show me commit gần đây"

Liệt kê commit trên nhánh tích hợp (`<source>`) trong N ngày qua — để user khảo sát trước khi quyết định pick.

**Step 1 — Detect source + N từ input**:

- **Source**: user gõ tên nhánh trong trigger (`list commit dev 5 ngày`, `commit main ...`) → dùng nhánh đó. Không nói rõ → **hỏi `main` hay `dev`** (như mục **Source branch**).
- **N (ngày)**:

| Input | N (ngày) |
|---|---|
| `list commit dev last 5 days` | 5 |
| `liệt kê commit main 7 ngày` | 7 |
| Không có số | STOP, hỏi: "Lùi bao nhiêu ngày? (default 7)" |

**Step 2 — Fetch + list**:

```bash
git fetch origin <source>
# --reverse BẮT BUỘC: git log mặc định in newest-first, ngược với bảng bên dưới
git log origin/<source> --since="<N> days ago" --reverse --pretty=format:"%h|%an|%ad|%s" --date=short
```

**Step 3 — Format đẹp cho user**:

```
## Commit trên <source> (5 ngày qua, mới nhất ở dưới)

| # | SHA | Author | Date | Subject |
|---|-----|--------|------|---------|
| 1 | abc1234 | nguyenvana | 2026-05-16 | feat(auth): restrict login domain (WRA-40) |
| 2 | def5678 | tranthib   | 2026-05-17 | fix(billing): tính sai VAT (WRA-334) |
| 3 | 9876543 | lehvc      | 2026-05-18 | refactor(order): tách handler (WRA-412) |
| 4 | 1234abc | nguyenvana | 2026-05-20 | feat(gift): báo cáo POD theo miền (HNCW-317) |
```

> Trigger này độc lập, không yêu cầu release target. Dùng để khảo sát. Nếu user muốn pick → chạy `cherry-pick to release/<app>/<v>`.

### "cherry-pick to release/<app>/<v>" / "cherry-pick main vào release/<app>/<v>" / "backport sang release/<app>/<v>"

Trigger chính. Interactive flow 2 tầng: **chọn nhánh release** → list commit → **chọn commit** → execute.

> **Luồng 2 tầng interactive**: (0) **chọn nhánh release target** → (1-3) **chọn commit**. Luôn chốt nhánh trước khi đụng tới commit.

**Step 0 — Xác định release target (CHỌN NHÁNH trước)**:

Parse phần text sau trigger:

| Input pattern | Hành động |
|---|---|
| Có **đủ** `release/<app>/<version>` (vd `cherry-pick to release/gift-api/v0.5.3`) | Dùng luôn app + version đó, **không hỏi** → sang "verify" |
| Có app nhưng **thiếu version** (vd `cherry-pick to release gift-api`) | List các version của app đó → **user pick theo số** |
| **Không có** app/version (vd `cherry-pick`, `cherry-pick WRA-40`, `backport fix VAT`) | **CHỌN NHÁNH interactive** (bên dưới) — KHÔNG tự đoán release nào |

**Chọn nhánh interactive** (khi target chưa rõ): chạy logic `list releases`, in **danh sách release đánh số** rồi hỏi user pick:

```
## Chọn release branch để cherry-pick vào:

| # | Release branch |
|---|---|
| 1 | release/portal-web-admin/v1.2.0 |
| 2 | release/portal-web-admin/v1.3.0  (latest) |
| 3 | release/gift-api/v0.5.3 |
| 4 | release/gift-api/v0.6.0  (latest) |

Pick số (vd `4`):
```

- User pick số → đó là release target.
- User gõ thẳng `release/<app>/<v>` → cũng chấp nhận.
- Repo **không có** release branch nào → STOP, báo "Chưa có release branch nào trên remote".

**Verify** release target đã chốt tồn tại trên remote:

```bash
git fetch --all --prune
git ls-remote --heads origin "refs/heads/release/<app>/<version>" | head -1
```

- Output rỗng → STOP, báo "Không tìm thấy `release/<app>/<version>`. Chạy `list releases` xem các release có sẵn"
- Có output → tiếp tục Step 1
- Hình dạng `release/<app>/<v>` là GIẢ ĐỊNH của skill, không phải sự thật về repo. `list releases` rỗng ⇒ liệt kê tiền tố nhánh thật (`git branch -r | sed 's|^ *origin/||' | grep -oE '^[A-Za-z]+/' | sort | uniq -c`) và hỏi user, đừng tự dựng tên theo mẫu

**Step 1 — Xác định source branch + số ngày lùi**:

1. **Source branch (`<source>`)** theo mục **Source branch**: trừ khi user nói rõ trong prompt, **HỎI user chọn `main` hay `dev`** (chạy `git branch -r` gợi ý). Đây là nhánh tích hợp để lấy commit backport. **KHÔNG mặc định cứng `main`.**
2. **Số ngày lùi (N)**: Hỏi "Lùi bao nhiêu ngày để list commit `<source>`? (default 7)"

| User trả lời | N |
|---|---|
| `5` / `5 ngày` / `5d` | 5 |
| `all` / `tất cả` | KHÔNG since filter (list từ phân kỳ với release) |
| Enter / `default` | 7 |

> Nếu user gõ trigger kèm `last <N> days` ngay từ đầu → skip hỏi N, dùng luôn. Source vẫn hỏi nếu chưa rõ.

**Step 2 — List commit `<source>`, loại trừ commit có sẵn trên release**:

```bash
# Commit có trên <source> mà NỘI DUNG chưa có trên release target
# --cherry-pick --right-only: so theo nội dung. Bản backport mang SHA mới nên `^origin/release/...`
# không loại được nó. Đúng BA dấu chấm, release đứng bên trái
# --no-merges: merge commit không cherry-pick thẳng được ("is a merge but no -m option")
# --reverse BẮT BUỘC: số thứ tự `#` user pick phải chạy cũ → mới, khớp thứ tự
# cherry-pick ở Step 5. Bỏ flag này = list newest-first = pick ngược chronological
# SINCE: "N ngày" tính theo lúc commit VÀO <source>, không theo ngày viết commit. MR merge hôm qua
# có thể mang commit viết từ hai tuần trước, `--since` sẽ bỏ sót. User trả lời `all` ⇒ bỏ dòng SINCE
SINCE=$(git rev-list -1 --first-parent --before="<N> days ago" origin/<source>)
git log --cherry-pick --right-only --no-merges --reverse \
    --pretty=format:"%h|%an|%ad|%s" --date=short \
    origin/release/<app>/<version>...origin/<source> ${SINCE:+^$SINCE}
```

Commit từng backport mà phải gỡ conflict thì nội dung đã khác bản gốc, lệnh trên vẫn liệt kê lại. Dò
thêm bằng vết `-x`; SHA nào trùng thì ghi "đã backport" ở dòng đó trong bảng:

```bash
git log origin/release/<app>/<version> ^origin/<source> --pretty=%B \
  | sed -n 's/^(cherry picked from commit \([0-9a-f]*\))$/\1/p' \
  | xargs -r -n1 git log -1 --pretty=format:'%h|%s%n'
```

Phép so nội dung không biết có **revert**: commit đã backport rồi bị gỡ vẫn bị coi là "đã có". Luôn dò
thêm ở cả hai nhánh:

```bash
git log --left-right --grep='This reverts commit' --pretty=format:'%m|%h|%ad|%s' --date=short \
    origin/release/<app>/<version>...origin/<source>
```

| Dòng bắt đầu bằng | Nghĩa | Hành động |
|---|---|---|
| `<` | Release đã gỡ một commit từng backport | Lấy SHA gốc từ vết `-x` của commit bị revert (`git show -s --format=%B <SHA>`), đưa vào bảng, ghi "đã backport rồi bị revert" (thay cho "đã backport") |
| `>` | `<source>` có revert; bản gốc và bản làm lại có thể đang bị ẩn | Tìm mọi bản cùng TASK-ID/subject trên `<source>`, đưa bản làm lại vào bảng cạnh dòng revert. Báo user: pick riêng dòng revert là gỡ tính năng đó khỏi release |

| Output | Hành động |
|---|---|
| Rỗng ở cả lệnh list lẫn lệnh dò revert | STOP, báo "Không có commit mới trên `<source>` trong <N> ngày qua mà chưa có trên release. Thử tăng N hoặc check release đã up-to-date" |
| Có list | Format đẹp như Step 3 của trigger `list commit main` (kèm số `#` để user pick) |

**Step 3 — Hỏi user pick commit**:

**Bắt buộc in kèm hướng dẫn cú pháp** ngay dưới bảng commit (đừng chỉ hỏi trống "pick commit?"):

```
Pick commit cần cherry-pick (theo số # ở cột đầu):
  • Nhiều commit rời:   2, 4
  • Khoảng liên tục:    1-3
  • Mix:                2, 4-6, 8
  • Tất cả:             all
  • Theo SHA:           f145c62, d336a84
  • Huỷ:                cancel
```

| Format user trả lời | Diễn giải |
|---|---|
| `2, 4` | Pick commit số 2 và 4 |
| `1-3` | Pick commit số 1, 2, 3 |
| `2, 4-6, 8` | Mix — pick 2, 4, 5, 6, 8 |
| `all` | Pick toàn bộ list, trừ commit ghi "đã backport". Commit ghi "đã backport rồi bị revert" và dòng revert ⇒ hỏi riêng, không tự gộp vào `all` |
| `abc1234, def5678` | Pick bằng SHA (nếu user thích cách này) |
| `cancel` / `huỷ` | Abort, không cherry-pick |

Sau khi user pick, **echo lại danh sách commit sẽ cherry-pick** + hỏi xác nhận:

```
## Sẽ cherry-pick 3 commit sau vào release/gift-api/v0.5.3:

1. def5678 — fix(billing): tính sai VAT (WRA-334)
2. 9876543 — refactor(order): tách handler (WRA-412)
3. 1234abc — feat(gift): báo cáo POD theo miền (HNCW-317)

Xác nhận? (yes / no / edit)
```

| User trả lời | Hành động |
|---|---|
| `yes` / `ok` / `xác nhận` | Sang Step 4 |
| `no` / `huỷ` | Abort |
| `edit` / sửa pick | Quay lại Step 3 |

**Step 4 — Tạo cherry branch từ release target**:

> ⚠️ Cherry branch phải tạo từ `release/<app>/<version>`, **KHÔNG** từ `main`. Vì mục tiêu là apply commit LÊN release state, không phải merge release vào main.

Trước khi tạo, dò nhánh trung gian cùng tên còn sót từ lượt trước — tên suy từ target nên nó va
với xác của lần cherry-pick đã huỷ, và cái xác đó mang **base cũ**:

```bash
git fetch origin release/<app>/<version>
git branch -a --list "*cherry/*-to-release-<app>-<version>*"
git merge-base --is-ancestor origin/release/<app>/<version> <nhanh-tim-thay> && echo "TUOI" || echo "CU - rac"
```

| Kết quả | Hành động |
|---|---|
| Không có | Tạo mới như dưới |
| Có, chứa `origin/release/<app>/<version>` hiện tại (`TUOI`) | Báo user: có thể là lượt cherry-pick đang dở — hỏi làm tiếp trên nó hay bỏ |
| Có, KHÔNG chứa release hiện tại | **Rác** — tên và version khai trên đó có thể y hệt thứ định tạo, nhưng merge nó là revert im lặng những gì release đã nhận sau đó. Báo user, xoá (remote: hỏi trước) rồi tạo lại. 🚫 **Không bao giờ merge nó** |

```bash
git checkout -b cherry/<source>-to-release-<app>-<version> origin/release/<app>/<version>
```

Vd cho `release/gift-api/v0.5.3`, source = `main`:
```bash
git checkout -b cherry/main-to-release-gift-api-v0.5.3 origin/release/gift-api/v0.5.3
```
(source = `dev` → nhánh là `cherry/dev-to-release-gift-api-v0.5.3`)

**Step 5 — Cherry-pick từng commit theo thứ tự chronological (cũ → mới)**:

> Quan trọng: cherry-pick theo thứ tự **commit date ASC** (cũ nhất trước). Lý do: commit sau có thể depend on commit trước; pick ngược thứ tự sẽ tăng nguy cơ conflict. Danh sách ở Step 2 đã in sẵn đúng thứ tự này (nhờ `--reverse`) → giữ nguyên thứ tự số `#` user pick, đừng sắp lại.

```bash
b=$(git branch --show-current); case "$b" in cherry/*) ;; *) echo "CHAN: dang o nhanh $b, khong phai cherry/*"; exit 1;; esac
git cherry-pick -x <SHA1> <SHA2> <SHA3>
```

Dòng đầu đọc lại nhánh ngay trong lệnh cherry-pick (mỗi cherry-pick là một commit): user có thể
đã checkout nhánh khác giữa hai lượt, và cherry-pick rơi thẳng vào `release/*` là vi phạm rule số 1.

Flag `-x`: thêm dòng `(cherry picked from commit <SHA>)` vào body — bắt buộc để trace.

| Kết quả | Hành động |
|---|---|
| All cherry-pick thành công | Sang Step 7 |
| `CONFLICT (content): ...` ở commit N | Sang Step 6 (resolve), sau đó `git cherry-pick --continue` |
| `is a merge but no -m option was given` | User đưa SHA của merge commit. Liệt kê commit con (`git log --no-merges --reverse --oneline <SHA>^1..<SHA>`) để user pick lại; không tự thêm `-m 1`. Lượt pick đang dở ⇒ `git cherry-pick --abort` (gỡ cả commit đã pick trong lượt này), rồi chạy lại **cả** danh sách với SHA merge thay bằng commit con |
| User muốn skip 1 commit giữa flow | `git cherry-pick --skip` (commit đó bị bỏ, tiếp commit sau) |
| User muốn abort toàn bộ | `git cherry-pick --abort` → quay về state trước Step 5 |

**Step 6 — Resolve conflict (nếu có)**:

```bash
git status                                # list file conflict
git diff --name-only --diff-filter=U      # chỉ list file đang conflict
```

Quy tắc resolve:

| Tình huống | Bên nên giữ | Lý do |
|---|---|---|
| Code logic của feature đang pick | **phía cherry** (incoming) | Đó chính là thay đổi muốn backport |
| Code đã thay đổi trên release (bug fix release-specific) | **release** (HEAD) | Release có path riêng cho fix đó, không được ghi đè |
| File config version-specific (vd version string, changelog) | **release** (HEAD) | Version branch giữ version riêng |
| Resolution không rõ | **STOP, hỏi user** | Cherry-pick sai = release ship code lỗi |

⚠️ **Không lấy-trọn-một-phía để né conflict** (`-X ours`/`-X theirs` cho cả lượt, `checkout
--theirs` cả loạt): trước đó liệt kê state RIÊNG của release (version string, changelog, config
build) mà lựa chọn đó sẽ đè, và nói rõ với user. Lý do đầy đủ: `../gitlab-flow/references/conflict.md` →
**Resolve conflict (luật dùng chung)**.

**Cách giữ phía cherry (incoming commit)**:
```bash
git checkout --theirs <file>
git add <file>
```

**Cách giữ phía release (HEAD)**:
```bash
git checkout --ours <file>
git add <file>
```

**Cách edit thủ công** (default — nên dùng cho code logic):
- Mở file, xoá marker `<<<<<<<`, `=======`, `>>>>>>>`
- Merge logic của 2 phía nếu cả hai cần thiết
- `git add <file>`

**Cách sửa bằng SCRIPT** (khi nhiều file cùng kiểu conflict — và cho MỌI script đọc rồi ghi đè file, không riêng conflict):

1. Ghi nhận BOM + EOL của **TỪNG file** rồi ghi lại y như vậy — không áp một encoding chung cho cả lô. Python: `open(..., newline='')`, encoding `utf-8` — **KHÔNG** `utf-8-sig` (ăn mất BOM của file có, thêm BOM vào file không có).
2. Đừng chèn `\n` thô vào file toàn CRLF.
3. Verify bằng **ĐẾM BYTE**, không bằng `file` / `grep` / `awk` / `git diff`:

```python
b = open(path, 'rb').read()
print('CRLF:', b.count(b'\r\n'), 'LF tong:', b.count(b'\n'), 'BOM:', b[:3] == b'\xef\xbb\xbf')
```

> ⚠ `git diff` với `core.autocrlf=true` **không** hiện lệch EOL — không dùng nó để verify.
> Lý do đầy đủ + bảng so công cụ: `../gitlab-flow/references/conflict.md` → **Resolve conflict (luật
> dùng chung)**.

**File cố ý không commit** (config máy dev) phải làm sạch trước khi cherry-pick: lưu **diff của
mình** (`git diff -- <file> > <scratch>/my.patch`), không lưu cả file; xong `git apply` lại rồi
kiểm `git diff --stat -- <file>` đúng bằng phần của mình. Chép đè bản backup = đè im lặng thay đổi
vừa vào chính file đó.

**Nếu cần probe chẩn đoán trong `.git/`** (ví dụ `fatal: couldn't set refs/heads/...`):

1. Tên hậu tố lạ như `.probe-tmp` — **không bao giờ** `.lock` (file `<ref>.lock` nằm lại làm
   mọi lệnh git sau đó chết, kể cả GUI user đang mở ở terminal khác).
2. Xoá trong **cùng một lệnh** với lệnh tạo:

```bash
cp "$ref" "$ref.probe-tmp" && { mv "$ref.probe-tmp" "$ref" || true; rm -f "$ref.probe-tmp"; }
```

> Lý do đầy đủ: `../gitlab-flow/references/conflict.md` → **Resolve conflict (luật dùng chung)**.

Sau khi resolve hết:
```bash
git status                       # phải sạch, không còn file `U`
git cherry-pick --continue       # tiếp tục cherry-pick các commit còn lại
```

> Editor sẽ mở để confirm commit message — **giữ nguyên** message gốc + dòng `(cherry picked from commit <SHA>)`. Đừng tự sửa.

**Step 7 — Verify + push gate**:

```bash
git log origin/release/<app>/<version>..HEAD --oneline    # list commit vừa cherry-pick
```

1. Báo user: list các commit mới + tóm tắt
2. **DỪNG, hỏi user**: "Đã cherry-pick `<N>` commit vào nhánh `cherry/...`. Push lên remote và tạo MR không?"
3. Đợi xác nhận:

```bash
git push -u origin cherry/<source>-to-release-<app>-<version>
```

**Step 8 — Tạo MR `cherry/* → release/<app>/<version>`** (KHÔNG về main):

> ⚠️ Mẫu dưới cho thấy các trường và nội dung. **Description có tiếng Việt, hoặc shell là
> PowerShell ⇒ không truyền qua argv** (argv/pipe PowerShell làm hỏng dấu; cùng lệnh chạy ở Git
> Bash thì đúng, nên thử ở một máy không chứng minh được gì). Ghi title + body ra file UTF-8 không
> BOM → dựng JSON bằng python với path TƯƠNG ĐỐI → `glab api --method POST -H "Content-Type:
> application/json" "projects/:id/merge_requests" --input mr.json` (thiếu `-H` = HTTP 415, không
> tạo gì) → đọc lại MR trước khi thử lại. Lệnh đầy đủ: bước 3 ở
> `../gitlab-flow/references/merge-request.md`.

```bash
glab mr create \
  --source-branch cherry/<source>-to-release-<app>-<version> \
  --target-branch release/<app>/<version> \
  --title "chore(cherry): backport <N> commit từ <source> → release/<app>/<version>" \
  --description "$(cat <<'EOF'
## Summary
- Cherry-pick <N> commit từ <source> vào release/<app>/<version>
- Mục đích: <patch release / hotfix / backport feature>

## Commits backported

| Original SHA | Subject |
|---|---|
| def5678 | fix(billing): tính sai VAT (WRA-334) |
| 9876543 | refactor(order): tách handler (WRA-412) |
| 1234abc | feat(gift): báo cáo POD theo miền (HNCW-317) |

## Conflict resolution (nếu có)
- File X: giữ phía cherry (incoming)
- File Y: edit thủ công, merge logic 2 bên

## Test plan
- [ ] CI build pass trên cherry branch
- [ ] Smoke test golden path của app <app> trên release version <v>
- [ ] Regression test các module liên quan tới commit cherry-pick
EOF
)" \
  --remove-source-branch
```

**Self-check trước khi chạy lệnh trên**:
- [ ] `--source-branch` bắt đầu bằng `cherry/`
- [ ] `--target-branch` là `release/<app>/<version>` (KHÔNG phải `main`, KHÔNG phải `builds/dev/*`)
- [ ] App + version trong source khớp target (`cherry/...-gift-api-v0.5.3` → `release/gift-api/v0.5.3`)
- [ ] Title có prefix `chore(cherry):`
- [ ] `--remove-source-branch` có mặt (cherry branch là ephemeral)
- [ ] Description **KHÔNG** chứa `Claude`, `🤖`, `Generated with`, `claude.com`, `Co-Authored-By:`

**Step 9 — Sau khi MR merged**:

```bash
git checkout <source>                                        # main hoặc dev — nhánh tích hợp
git fetch --prune
b=cherry/<source>-to-release-<app>-<version>
# `-d` luôn từ chối vì commit cherry không nằm trong <source>. Kiểm nó đã nằm trong nhánh ĐÍCH rồi mới -D
if git merge-base --is-ancestor "$b" origin/release/<app>/<version>; then git branch -D "$b"
else echo "CHUA XOA: $b con commit chua nam trong release/<app>/<version>"; fi
# Remote tự xoá bởi --remove-source-branch
```

In `CHUA XOA` ⇒ MR chưa merge, merge kiểu squash/rebase (SHA đổi), hoặc nhánh local còn commit chưa
push. Xem `glab mr view <iid> -F json`: chưa merged ⇒ giữ nhánh; đã merged ⇒ so `sha` của MR với
`git rev-parse "$b"`: trùng thì báo user rồi mới `git branch -D`, khác thì giữ nhánh và báo user.

Báo user: release `<app>/<v>` giờ có thể được Maintainer tag + deploy prod.

## Quick decision: user nói gì → trigger gì

| User nói | Trigger |
|---|---|
| "có release nào", "list release branches" | `list releases` |
| "list commit main 5 ngày" | `list commit main last 5 days` |
| "cherry-pick fix VAT vào release gift-api v0.5.3" | `cherry-pick to release/gift-api/v0.5.3` (sau đó pick commit theo số) |
| "backport WRA-40 sang release portal-web-admin v1.2.0" | `cherry-pick to release/portal-web-admin/v1.2.0` |
| "patch release portal-web-admin v1.2.0" | `cherry-pick to release/portal-web-admin/v1.2.0` |

## Edge cases

### Commit phụ thuộc lẫn nhau

Nếu commit B build trên commit A (vd A thêm helper, B dùng helper) — phải pick **cả A và B**, theo thứ tự A→B. Skill pick theo chronological ASC nên tự nhiên đúng thứ tự, nhưng nếu user pick chỉ B mà bỏ A → cherry-pick sẽ conflict hoặc fail compile.

**Khuyến nghị**: trước khi confirm pick (Step 3), nếu skill detect các commit pick KHÔNG liên tục trên main → warn user: "Đang skip commit `<SHA-giữa>` — có chắc commit pick không depend on nó không?"

### Commit đã cherry-pick rồi (duplicate)

Nếu user vô tình pick lại commit đã có trên release (vd quên check `list releases`):

```bash
git cherry-pick -x <SHA>
# error: The previous cherry-pick is now empty
```

→ Báo user: "Commit `<SHA>` đã có sẵn trên release. Skip bằng `git cherry-pick --skip` hoặc abort."

Để **phòng** trường hợp này, Step 2 loại commit trùng nội dung và đánh dấu commit có vết `-x`. Còn lọt: MR backport bị squash (nhiều commit gộp thành một, mất dòng `cherry picked from`) ⇒ commit đã backport hiện lại mà không có nhãn.

### Revert commit trên main → có cần cherry-pick revert?

Nếu main đã revert commit X (vd commit Y = revert of X), nhưng X chưa từng land release → **không cần pick cả 2**, vì release chưa có X. Skill detect: nếu pick có cả X và Y (revert X) → warn user.

### Release đã tag rồi, commit không vào kịp

Nếu `release/<app>/<v>` đã được tag và deploy prod, **không nên** cherry-pick thêm — phải cut release mới (`v.<X.Y.Z+1>`). Skill check trước khi pick:

```bash
git tag --points-at origin/release/<app>/<version>
```

Nếu có tag pointing tới HEAD của release → warn user: "Release đã tag `<tag>`. Cherry-pick thêm sẽ làm release version khớp với tag không nhất quán. Khuyến nghị cut release mới."

## Out of scope (Maintainer làm tay)

| Flow | Lý do skip |
|---|---|
| Cut release branch mới (`main → release/<app>/<v-mới>`) | Lần đầu cut từ main = FF được, Maintainer làm tay |
| Tag release (`git tag v1.2.0`) + deploy prod | Cần Maintainer judgement + permission |
| Cherry-pick `builds/dev/* → main` | Vi phạm rule 1-chiều — dùng `gitlab-sync audit` thay thế |
| Cherry-pick `release/<app>/* → main` | Vi phạm rule 1-chiều — fix gốc trên main, cherry ngược |
| Merge `main → release/<app>/<v>` (full sync) | Vỡ frozen state của release — chỉ accept cherry-pick có chủ ý |

## Safety rules

- 🚫 **KHÔNG tạo MR `release/<app>/* → main`** dưới bất kỳ hình thức nào. Nếu user yêu cầu, từ chối + giải thích rule 1-chiều
- 🚫 **KHÔNG `git merge main` vào release branch** — sẽ kéo HẾT main về, vỡ frozen state
- 🚫 **KHÔNG `git push --force`** vào `main`, `release/*`, `builds/*` — kể cả `--force-with-lease`
- 🚫 **KHÔNG cherry-pick commit chưa land main** (vd commit từ branch feature chưa merge)
- 🚫 **KHÔNG bỏ flag `-x`** — mất trace SHA gốc, sau audit không biết commit đến từ đâu
- 🚫 **KHÔNG lấy-trọn-một-phía** (`-X ours`/`-X theirs` cả lượt) để né conflict — xoá im lặng state riêng của release (Step 6)
- 🚫 **KHÔNG merge / tái dùng nhánh `cherry/*` còn sót** mà không kiểm base của nó chứa release hiện tại (Step 4)
- ✅ **Chỉ tin `origin/*` khi fetch sạch**: đọc stderr của `git fetch` — có `error:`/`couldn't set` thì ref đó có thể còn đầu CŨ, và lọc commit (Step 2) / `merge-base --is-ancestor` (Step 4) trên nó cho kết luận sai. Lấy đầu thật bằng `git ls-remote origin refs/heads/<nhánh>`, `git fetch origin <sha>`, so trên SHA đó (luật fetch dùng chung ở `gitlab-flow` → mục *Fetch lỗi & ref remote (luật dùng chung)*)
- ✅ **Đọc lại nhánh trong cùng lệnh với `git cherry-pick`** — chỉ chạy khi đang ở `cherry/*` (Step 5)
- ✅ **Trước push / tạo MR**: quét bí mật theo giá trị thật (mục `Safety rules` ở `gitlab-flow`)
- 🔐 **Phê duyệt có PHẠM VI** (luật đầy đủ ở `Safety rules` của `gitlab-flow`): ràng buộc đứng kiểu "hỏi trước khi push" / "không tự merge" chỉ bị gỡ bởi một câu nêu **ĐÍCH DANH** việc gỡ. Câu đồng ý cho MỘT tập thay đổi chỉ có hiệu lực với tập đó; lượt sau quay về trạng thái phải hỏi. Từ mơ hồ ở ranh giới local/remote ("lên", "đẩy lên", "cho lên") ⇒ làm phần đảo được rồi **DỪNG ở ranh giới ra ngoài và hỏi một dòng**.
- ⚠️ **Nhánh đích không phân giải được trong repo ĐANG làm việc ⇒ HỎI, không đi tìm repo khác** (luật đầy đủ ở `Base branch` của `gitlab-flow`). Chạy `git ls-remote --heads origin` trước; nhánh không tồn tại hoặc không có gì để đẩy ⇒ lệnh THIẾU THÔNG TIN, không phải lệnh chỉ về repo khác.
- ✅ **Mọi cherry branch là ephemeral** — đảm bảo `--remove-source-branch` khi tạo MR
- ✅ **Cherry-pick theo thứ tự chronological** (cũ → mới) để giảm conflict
- ✅ **Hỏi user trước khi resolve conflict** nếu không chắc bên nào đúng — đặc biệt với file config, migration, route
- ✅ **Verify target branch của MR** trước khi `glab mr create` — đọc lại `--target-branch` 2 lần
- ✅ **Echo lại danh sách commit sẽ pick + chờ xác nhận** trước khi execute (Step 3)
- 🚫 **KHÔNG chèn AI attribution** (Co-Authored-By Claude, 🤖, claude.com) vào: cherry-pick commit message (giữ nguyên message gốc), MR title/description, comment MR

## Tools required

- `git` (luôn có)
- `glab` (GitLab CLI) — cần để tạo MR cherry-pick. Tham khảo install: https://gitlab.com/gitlab-org/cli

## Interaction với gitlab-flow / gitlab-sync

| Tình huống | Dùng skill |
|---|---|
| Feature mới từ Jira task → main | `gitlab-flow` |
| Review/merge MR feature → main | `gitlab-review` |
| Sau feature merged, deploy QA (sync main → builds/dev) | `gitlab-sync` |
| Audit builds/dev có sạch không | `gitlab-sync` (build hygiene) |
| Backport fix/feature từ main → release để cut patch | `gitlab-cherrypick` (skill này) |
| Cut release branch mới từ main | Out of scope — Maintainer làm tay |
| Tag + deploy prod | Out of scope — Maintainer làm tay |

3 skill độc lập nhưng bổ sung nhau:
- `gitlab-flow` lo "code đi vào main"
- `gitlab-sync` lo "main → builds/dev/<app>" (QA deploy)
- `gitlab-cherrypick` lo "main → release/<app>/<v>" (patch release)
