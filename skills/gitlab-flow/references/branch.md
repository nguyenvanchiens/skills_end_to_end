# gitlab-flow — tạo và đổi tên nhánh

Đọc trọn file này trước khi chạy `create branch ...` hoặc `rename branch ...`. Mục **Base branch** và *Fetch lỗi & ref remote* nằm ở `../SKILL.md`. `rename branch` có push ⇒ đọc [`commit.md`](commit.md) (mục "Trước MỌI push", Step 6) trước khi push.

### Branch naming
- **Default: mọi branch dùng `feature/`** — bất kể task là feature, bug fix, hay hotfix.
- Format: `feature/<TASK-ID>-<short-desc>`
- Bug-fix branches dưới `feature/`: mô tả **trạng thái bug** bằng direction marker (`Duplicate`, `Stale`, `Missing`, `Broken`, `Wrong`, `Slow`) thay vì verb "Fix" — vd `feature/HNCW-311-Duplicate-survey-log`
- **Override**: user chủ động gõ `bugfix/...` hoặc `hotfix/...` trong prompt (Mode A) → skill respect và tạo đúng prefix đó. Skill **KHÔNG** tự động chọn `bugfix/` hay `hotfix/` dựa trên nội dung task.

**Quy tắc `<short-desc>`** (đủ để hiểu task ở first glance, chi tiết để Jira giữ):

| Rule | Detail |
|---|---|
| Độ dài tổng | ≤ 50 ký tự cả branch (target ≤ 40). Vượt → rút thêm |
| Số từ | 2-4 từ key. Filler bị drop |
| Ngôn ngữ | Tiếng Việt không dấu, kebab-case (`-` ngăn cách) |
| Capitalization | **Sentence case STRICT**: chỉ chữ cái đầu của từ đầu tiên trong description viết hoa. **Mọi từ sau (KỂ CẢ viết tắt như `NVKD`, `VAT`, `API`, `JWT`)** đều lowercase. Vd `Bao-cao-ngay-nvkd` (KHÔNG `Bao-cao-ngay-NVKD`), `Vat-discount` (KHÔNG `VAT-discount`), `Gioi-han-domain-account`. TASK-ID giữ nguyên uppercase per Jira convention |
| Drop **type filler** | "Cai-tien", "Update", "Improve", "Fix", "Sua", "Sua-loi", "Them", "Tao", "Add", "Create", "Bo-sung" — đều bỏ, **kể cả trong candidate do chính skill sinh ra** (self-check ở Step 3). Với bug fix, mô tả **trạng thái bug** (`Duplicate`, `Stale`, `Missing`, `Broken`) thay vì verb "Fix". Ticket ô-dù (nhiều tính năng) → đặt theo MẢNG, không giữ lại `Cai-tien` để lấp (Step 2) |
| **KEEP direction marker** | "Cho-phep"/"Allow", "Khong-cho-phep"/"Disallow", "Validate", "Block", "Restrict", "Enforce" — chúng nói **WHAT** behavior. Không có chúng → ambiguous (allow? disallow? validate?) |
| **KEEP context marker** | "Show"/"Display"/"Hide" (UI layer), "Filter"/"Sort"/"Search"/"Calculate" (logic layer), "Sync"/"Migrate"/"Schedule"/"Export"/"Import" (system layer) — chúng nói **TẦNG/CÁCH THỨC** của feature, mà `feature/` prefix không cover. Vd `Show-order-info` rõ hơn `Order-info` (display? backend? API?) |
| Drop scope marker | Tag dạng `[Supermarket - AU]` ở đầu task title KHÔNG đưa vào branch (giữ cho commit scope) |
| Drop constraint phụ | Implementation detail như "áp dụng cho sp non-weight" — bỏ. Đó thuộc commit body / Jira description |
| Ưu tiên giữ | **Direction/Context + Action/Object + Phạm vi** (vd `Allow-qty-0-checkin-checkout`, `Show-order-info-uber-doordash`). Mục tiêu: đọc 1 phát hiểu ngay, không cần Jira |

> ⚠️ **Quy ước trong bảng này là GIẢ THUYẾT về repo, không phải sự thật về repo.** Tên nhánh sai
> quy ước vẫn tạo, push, mở MR được — nó chỉ lộ ra khi có người đối chiếu lịch sử. Nên trước khi
> đề xuất tên (Step 2 của `create branch`), đo quy ước thật:
> ```bash
> git branch -r | sed 's|^ *origin/||' | grep -oE '^[A-Za-z]+/' | sort | uniq -c | sort -rn   # tổng theo lịch sử
> git log --merges -20 --format=%s origin/<base>                                           # quy ước HIỆN HÀNH
> ```
> Tiền tố đa số khác `feature/` → nêu con số ngay trong câu hỏi chọn tên, **không tự đổi** (nhánh
> cũ có thể là di sản). Tổng số và merge gần nhất mâu thuẫn → merge gần nhất là quy ước hiện hành.

**Ví dụ áp dụng**:

| Task title (Jira) | ✓ Good branch | ✗ Quá dài / sai |
|---|---|---|
| `WRA-40 Giới hạn domain account khi login` | `feature/WRA-40-Gioi-han-domain` | `feature/WRA-40-Gioi-han-domain-account-khi-login` |
| `SMT-460 [Supermarket - AU] Cải tiến checkin/checkout cho phép sửa số lượng = 0. Áp dụng cho sp KHÔNG phải hàng đổi trọng lượng` | `feature/SMT-460-Allow-qty-0-checkin-checkout` | `feature/SMT-460-Cai-tien-cho-phep-sua-so-luong-0-checkin-checkout-non-weight` |
| `WRA-334 Bug: tính sai VAT đơn có discount` | `feature/WRA-334-Wrong-vat-discount` | `bugfix/WRA-334-Fix-tinh-sai-VAT-don-co-discount` |
| `WRA-501 Hotfix: timeout khi gọi Jira` | `feature/WRA-501-Jira-timeout` | `hotfix/WRA-501-Fix-timeout-khi-goi-Jira-API` |
| `HNCW-311 Sửa lỗi ghi log survey 2 lần` | `feature/HNCW-311-Duplicate-survey-log` | `bugfix/HNCW-311-Fix-log-survey-2-lan` |
| `SMT-516 [Supermarket - AU] Bổ sung "Mã tham chiếu", "Mã đơn hàng", "Tổng giá trị đơn" trong chi tiết đơn hàng checkout Uber & Doordash` | `feature/SMT-516-Show-order-info-uber-doordash` | `feature/SMT-516-Order-info-uber-doordash` (thiếu context marker — không rõ display hay backend) |

### "create branch <name>" hoặc "create branch from task <TASK-ID>..."

**Step 1 — Detect input mode** (parse phần text sau `create branch ...`):

| Input pattern | Mode | Hành động |
|---|---|---|
| Có prefix branch type + slug, vd `feature/HNCW-313-Bao-cao-ngay-nvkd` | **A — Full branch** | Dùng **nguyên si**, KHÔNG đề xuất, KHÔNG sửa (kể cả nếu input violate convention — chỉ warn) |
| Slug kebab-case không prefix, vd `HNCW-313-Bao-cao-ngay-nvkd` | **B — Pre-formatted slug** | Auto thêm `feature/` (convention nội bộ chỉ dùng `feature/`). **KHÔNG** bóc tách lại |
| Raw Jira title (có dấu / space / `[...]` / `(...)`), vd `HNCW-313 [Vận hành] Tạo báo cáo ngày cho NVKD(IT-10212)` | **C — Raw title** | Bóc tách → đề xuất 1-2 candidate → hỏi user pick |
| Chỉ TASK-ID, vd `HNCW-313` | **D — Bare ID** | Hỏi user description ngắn (2-4 từ) |

**Technical detection** — phần text sau `<TASK-ID>`:
- Match `^-[A-Za-z0-9-]+$` (gạch đầu, alphanumeric + gạch nối, không space/dấu) → **Mode B**
- Match `^/[A-Za-z0-9-/]+$` với prefix `feature|bugfix|hotfix/` → **Mode A**
- Có space / dấu tiếng Việt / `[`, `(`, ... → **Mode C**
- Trống → **Mode D**

> **NGUYÊN TẮC**: Mode A và B = user đã chủ động format → **respect tuyệt đối**, không tự sinh khác. Mode C và D mới được phép bóc tách + đề xuất.

**Step 2 — Bóc tách** (chỉ Mode C):

- Tách `TASK-ID` (pattern `[A-Z][A-Z0-9]+-\d+`)
- **Branch type: luôn `feature/`** — bất kể task là feature, bug fix, hay hotfix. Convention nội bộ chỉ dùng 1 prefix. Chỉ tạo `bugfix/` hoặc `hotfix/` khi user **chủ động gõ rõ** prefix đó trong Mode A (vd `create branch from task bugfix/HNCW-311-Duplicate-survey-log`).
- Bỏ scope marker đầu title (`[Supermarket - AU]`, `[Mobile]`...)
- Bỏ reference ticket khác (`(IT-12468)`, `(linked WRA-9)`)
- Drop type filler (xem rule mục Branch naming)
- **KEEP direction marker** (`Cho-phep`, `Allow`, `Validate`, `Block`, `Disallow`, `Restrict`, `Enforce`)
- **Phân loại ticket TRƯỚC khi rút từ key**:
  - Chủ đề đơn → lấy 2-4 từ key: **direction + action + phạm vi**
  - **Ô-dù** (title kiểu "cải tiến/rà soát nhiều tính năng", hoặc user xác nhận nhiều sub-item) → đặt tên theo **MẢNG bao trùm** (`Giao-dien`, `Tai-san`, `Bao-cao`), không cố nêu một tính năng, và không giữ lại `Cai-tien` để lấp chỗ. Lấy mảng từ tiền lệ thật: nhánh của 2-3 ticket cùng loại (`git branch -r`) + scope commit của chúng
  - Sau khi drop còn **0-1 từ key** (hoặc chỉ còn tên dự án/repo, danh từ chung "tính năng", "hệ thống") và không có mảng chung → **STOP, không đề xuất** (xem Edge case)
- Đo quy ước tiền tố thật của repo (khối ⚠️ dưới bảng `Branch naming`) trước khi dựng tên

**Step 3 — Đề xuất** (Mode C, D):

- Đưa 1-2 candidate kèm length character count. Hai candidate phải khác nhau về **TRỤC** (cách đặt tên — kể tên đối tượng vs gọi theo mảng), không phải về độ dài của cùng một khung: một khung in hai lần vẫn là một lựa chọn
- **Self-check trước khi in candidate** (candidate do skill sinh ra phải qua cùng bộ luật skill dùng để phê phán input — nhất là ở lượt sinh lại thứ hai, khi chú ý dồn sang trục mới):
  1. Đối chiếu từng từ với danh sách **type filler** ở bảng `Branch naming` — có ⇒ xoá, sinh lại
  2. Sentence case strict (mọi từ sau từ đầu lowercase, kể cả viết tắt)
  3. 2-4 từ key, tổng ≤ 50 ký tự
  4. Chỉ khi 3 bước trên sạch mới in
- **DỪNG, hỏi user pick option nào** (hoặc override description bằng tên user tự gõ)
- User trả lời bằng một **DỮ KIỆN về task** ("task này cải tiến nhiều tính năng") thay vì chọn ⇒ KHÔNG hỏi lại cùng bộ option: dữ kiện đó là tên của trục bị thiếu — dựng lại option theo trục đó rồi mới hỏi lần hai
- **KHÔNG được tự tạo branch** trước khi user xác nhận. Tránh tình huống user phải rename sau

**Step 4 — Tạo branch** (mọi mode):

1. Đảm bảo working tree sạch (`git status`); có thay đổi chưa commit → hỏi user trước khi tiếp tục
2. Xác định `<base>` theo mục **Base branch**: trừ khi user đã nói rõ trong prompt, **HỎI user chọn TÊN base branch (`main` hay `dev`)** (chạy `git branch -r` trước để gợi ý đúng tên nhánh thật, đã lọc nhánh deploy). Câu hỏi chỉ chọn tên nhánh — **KHÔNG** đưa option "không pull"/"local sẵn có". Sau khi chọn, **LUÔN** lấy code mới nhất rồi mới tạo branch: `git fetch origin <base> && git checkout <base> && git pull` (áp dụng cho mọi base, kể cả `dev`)
   - **Dò TASK-ID đã dùng chưa** — ở nơi định danh thực sự sống (remote + history), không chỉ working tree. Gộp chung message với `git status`:
     ```bash
     git branch -a --list "*<TASK-ID>*"
     git log --oneline --all --grep="<TASK-ID>" | head -5
     ```
     Có hit ⇒ báo MỘT dòng (nhánh/commit trùng) rồi **hỏi trước khi tạo**: (a) ID gõ nhầm → xin ID đúng; (b) task cũ cùng ID → làm tiếp nhánh cũ hay tạo nhánh song song. Trùng có thể hợp lệ (Jira tái dùng số) — quyết định là của user, nhưng không được tạo im lặng: ID sai sẽ nhân bản vào mọi commit, MR title, footer
3. Tạo branch (luôn nhánh `<base>` đang checkout):
   - Mode A/B: `git checkout -b <input-nguyên-si>` (Mode B: thêm prefix `feature/` mặc định)
   - Mode C/D: `git checkout -b <branch-user-pick>` (chỉ sau khi user đã chọn ở Step 3)
4. Báo lại tên branch + length character count

**Edge case**:

| Tình huống | Xử lý |
|---|---|
| Mode A/B branch >50 chars | Warn user nhưng **KHÔNG ép sửa** — user đã chủ động chọn |
| Mode C sau khi trim vẫn >50 chars | Đề xuất viết tắt (`qty` thay `so-luong`, `co` thay `checkout`) hoặc bỏ phạm vi |
| Task nêu tên hệ/phiên bản (v3/v5, tên app) mà có >1 repo ứng viên, hoặc định chuyển branch sang repo khác | Kiểm danh tính repo TRƯỚC khi tạo/chuyển: tên solution/csproj, namespace, remote URL so với định danh trong task. Repo user đưa "để đọc" không phải repo sẽ sửa |
| Mode C sau khi drop filler còn **0-1 từ key**, hoặc chỉ còn tên dự án/repo/danh từ chung | **STOP, KHÔNG đề xuất candidate.** Hỏi user 1 câu task thật sự làm gì. 🚫 Cấm giữ lại filler vừa drop để lấp, cấm suy nội dung từ tên dự án. "Không đủ từ key" là kết quả hợp lệ. Title rỗng nghĩa hay đi cùng ID gõ nhầm/tái dùng ⇒ chạy luôn phép dò TASK-ID ở Step 4 |
| TASK-ID đã xuất hiện ở nhánh remote/local hoặc `git log --all` | Báo nhánh/commit trùng, **hỏi user trước khi tạo** (Step 4.2) |
| TASK-ID không match pattern `[A-Z][A-Z0-9]+-\d+` | STOP, hỏi user |
| Cần branch type khác `feature/` | User phải **gõ rõ prefix** trong input, vd `create branch from task bugfix/HNCW-311-Duplicate-survey-log` (Mode A — skill dùng nguyên si). Skill **KHÔNG** tự suy đoán `bugfix/`/`hotfix/` từ nội dung task |
| User muốn đổi tên branch sau khi skill đã tạo | Dùng trigger riêng `rename branch <new-name>` (xem mục bên dưới). Không tự rename bằng `git branch -m` mà không update upstream → sẽ phá `commit and push` |

### "rename branch <new-name>" hoặc "rename branch sang <new-name>"

User không thích tên branch skill vừa tạo và muốn đổi. Skill phải đảm bảo cả local và remote (nếu đã push) đều được rename đồng bộ — tránh tình trạng local 1 tên, remote 1 tên khác → push/MR fail.

**Step 1 — Detect trạng thái**:

```bash
git branch --show-current                              # tên local hiện tại
git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>/dev/null  # upstream (nếu có)
```

| Trạng thái | Hành động |
|---|---|
| Branch chưa push (chưa có upstream) | Rename local thuần: `git branch -m <new-name>`. Xong, không cần đụng remote |
| Branch đã push (có upstream) | Cần rename cả 2 phía (Step 2-3) |

**Step 2 — Rename local + push tên mới**:

Chạy đủ phép dò "Trước MỌI push" (Step 6 ở [`commit.md`](commit.md)) với **tên cũ**, TRƯỚC `git branch -m`:

| Kết quả dò | Hành động |
|---|---|
| `glab mr list --source-branch <old-name> --all` có MR, bất kể trạng thái | STOP, báo user hệ quả với MR đó (mục **Lưu ý** bên dưới), đợi trả lời |
| Có trailer AI trên `origin/<base>..HEAD`, **kể cả commit đã nằm trên remote dưới tên cũ** | STOP, báo user: push nguyên hay viết lại lịch sử trước, đợi trả lời |
| Không có cả hai | Đổi tên và push như dưới |

```bash
git branch -m <new-name>
git push -u origin <new-name>
```

**Step 3 — Xóa branch cũ trên remote**:

Hỏi user: "Branch cũ `<old-name>` còn tồn tại trên remote. Xóa không?"
- Yes → `git push origin --delete <old-name>`
- No → giữ lại (nhưng warn: 2 remote branch trỏ cùng commit, có thể confuse reviewer)

**Step 4 — Verify**:
```bash
git branch -vv                  # xem local + upstream mới
git ls-remote --heads origin    # check remote không còn old-name (nếu đã xóa)
```

**Lưu ý**:
- KHÔNG dùng `git branch -m` thuần khi branch đã push — sẽ break upstream tracking
- Nếu đã có MR mở trên branch cũ: rename remote sẽ làm MR đứng (URL không đổi nhưng source branch không tồn tại). Phải đóng MR cũ + tạo MR mới với branch mới, hoặc dùng `glab mr update <N> --source-branch <new-name>` nếu glab support
