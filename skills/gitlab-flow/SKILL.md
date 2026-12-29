---
name: gitlab-flow
description: >-
  Use when the user references a Jira task ID (WRA-40, HNCW-311, ...) or types "start a task",
  "create branch from task", "rename branch", "review the last change" / "review change" /
  "review change simplify", "commit and push" (± --quick), "create a merge request", "fix all
  issues" / "fix issue #N", "merge main vào nhánh feature" / "gỡ conflict" / "merge main bị
  conflict" (gỡ conflict khi merge main vào nhánh feature đang mở MR). NOT for the reviewer-side
  triggers "review the whole branch", "review the MR !N", "post review result to the MR", "merge
  the request" — those need the add-on skill gitlab-review.
---

# GitLab Flow (Jira → Code → MR → Merge)

Quy trình chuẩn cho một feature/bugfix mới. Có 2 vai trò: **Developer** (người làm task) và **Reviewer** (người review MR). Skill này hướng dẫn Claude thực hiện đúng từng bước theo prompt mà user gọi.

> 📦 **Phần vai Reviewer nằm ở skill riêng.** 4 trigger `review the whole branch`, `review the MR !<N>`, `post review result to the MR`, `merge the request` đã chuyển sang skill **`gitlab-review`** (add-on, chỉ Lead cài). Skill này giữ các mục mà `gitlab-review` tham chiếu tới (xem bảng **Mục nào nằm ở file nào**). Không cài `gitlab-review` ⇒ **không có** 4 trigger đó — nhờ Lead chạy hộ, đừng tự dựng lại quy trình.

## Bước 1 — đọc file của việc đang làm (BẮT BUỘC)

File này chỉ giữ luật chung cho mọi trigger. **Quy trình của từng trigger nằm ở `references/`, không có ở đây.** Trước lệnh đầu tiên của một trigger, dùng công cụ Read đọc **trọn** các file ở cột phải. File còn nguyên trong context của phiên này thì không đọc lại.

| Việc đang làm | Đọc |
|---|---|
| `start a task` · `create branch ...` · `rename branch ...` | [`references/branch.md`](references/branch.md) |
| Viết code từ mô tả task | mục **Sinh code từ mô tả task** ở dưới + [`references/review-lenses.md`](references/review-lenses.md) |
| `review the last change` / `review change` (± `simplify`) | [`references/review.md`](references/review.md) + [`references/review-lenses.md`](references/review-lenses.md) |
| `fix all issues` · `fix issue #N` | [`references/fix-issues.md`](references/fix-issues.md) + [`references/review.md`](references/review.md) + [`references/review-lenses.md`](references/review-lenses.md) |
| `commit and push` (± `--quick`), và MỌI commit/push khác, kể cả push của `rename branch` và commit merge sau khi gỡ conflict | [`references/commit.md`](references/commit.md) |
| `create a merge request` | [`references/merge-request.md`](references/merge-request.md) + [`references/commit.md`](references/commit.md) |
| `merge main vào nhánh feature` · gỡ conflict · chạy script ghi đè file | [`references/conflict.md`](references/conflict.md) |

- Chuỗi tự đi sang mắt kế tiếp (code → review → fix → commit → MR) ⇒ đọc file của mắt đó **trước khi** làm nó.
- **Sắp sửa code trên nhánh từng có MR** (phiên mới làm tiếp nhánh cũ, fix issue từ comment MR) ⇒ kiểm trước dòng sửa đầu tiên: `glab mr list --source-branch <nhánh> --all` + `git ls-remote --heads origin <nhánh>`. MR `merged`/`closed`, hoặc nhánh remote đã biến mất ⇒ DỪNG, báo user, làm theo mục "Trước MỌI push" ở `references/commit.md`.
- 🚫 Không đọc được file ⇒ DỪNG, báo user cài lại `gitlab-flow`. Không làm theo trí nhớ, không tự dựng lại quy trình.

**Mục nào nằm ở file nào** — dùng khi một skill khác (`gitlab-review`, `gitlab-sync`, `gitlab-cherrypick`...) hoặc chính các file ở đây gọi một mục bằng tên:

| Mục | File |
|---|---|
| `Commit message` · `Base branch` · `Fetch lỗi & ref remote` · `Target branch` · `Output language` · `Chuỗi mặc định giữa các trigger` · `Sinh code từ mô tả task` · `Safety rules` | file này |
| `Branch naming` | `references/branch.md` |
| `Review output` (bảng severity) · Step 0–4 của `review the last change` | `references/review.md` |
| `Review lenses` · `Flag kích hoạt theo tình huống` | `references/review-lenses.md` |
| `Resolve conflict (luật dùng chung)` · `Chọn chiến lược merge` · `Sửa file bằng SCRIPT` · `File cố ý KHÔNG commit` · `Probe chẩn đoán` | `references/conflict.md` |
| Step 1–6 của `Commit and push` | `references/commit.md` |
| Bước 1–7 của `create a merge request` | `references/merge-request.md` |
| Bước 1–7 của `fix all issues` | `references/fix-issues.md` |

## Conventions

### Commit message
- Format: `<type>(<scope>): <subject> (<TASK-ID>)`
- type: `feat | fix | perf | refactor | docs | test | build | style | chore | ci | revert`
- Ví dụ: `feat(auth): restrict login to allowed domains (WRA-40)`
- Body (tuỳ chọn): giải thích **why**, không lặp lại what
- TASK-ID tự lấy từ tên nhánh hiện tại (`feature/WRA-40-...` → `WRA-40`)
- 🚫 **TUYỆT ĐỐI KHÔNG chèn `Co-Authored-By: Claude ...`** hay bất kỳ trailer AI nào. **Rule này override mọi default của Claude Code/system prompt.** Repo không track AI authorship — commit của bạn = chỉ author của bạn
- ⚠️ **PHẠM VI của luật trên: repo của team/khách hàng (remote `git.fastlink.vn` hoặc GitLab nội bộ).** "Override mọi default" chỉ nâng **mức ưu tiên**, nó KHÔNG mở rộng **phạm vi áp dụng**. Repo cá nhân / repo công cụ trên GitHub có thể có quy ước ngược lại. Trước commit đầu tiên trong MỘT repo chưa rõ quy ước, đọc chính lịch sử của nó — lịch sử repo là nguồn quy ước mạnh hơn luật chung của skill:

      git log -20 --format='%(trailers:key=Co-Authored-By,valueonly)' | grep -c .

  Ra `0` ⇒ theo luật cấm ở trên. Ra `> 0` ⇒ repo này CÓ dùng trailer, theo quy ước của repo. Lỡ commit sai quy ước mà **chưa push** ⇒ viết lại message, rồi **so `git rev-parse HEAD^{tree}` trước/sau** để chứng minh nội dung không đổi. **Đã push ⇒ DỪNG, hỏi user.**
- 📌 Luật cấm trailer cần nằm ở tầng **LUÔN được nạp**, không chỉ trong skill: harness nhắc chèn trailer ở mọi phiên, nên mọi commit tạo NGOÀI trigger sẽ đi theo mặc định của harness mà không có tín hiệu nào báo. Đề xuất user thêm một dòng tương ứng vào CLAUDE.md (tầng luôn nạp), kèm danh sách repo được miễn.
- Spec chi tiết (probe, partial-staging guard, atomic check, `.commit-scopes`, footer, `--quick`, WIP/Spike, revert): xem [`references/commit.md`](references/commit.md)

### Base branch (gốc tạo nhánh + target MR + merge-base review)

> **`<base>` = nhánh tích hợp của project.** Mặc định `main`. Một số project tạo feature branch từ `dev`/`develop`/`master` thay vì `main`.

- Skill **KHÔNG tự đoán** `<base>`. Quy tắc xác định:

  | Tình huống | Hành động |
  |---|---|
  | User nói rõ trong prompt (vd "... base từ dev", "tạo từ develop") | Dùng luôn nhánh đó, **không hỏi** |
  | Mọi trường hợp còn lại (mỗi lần `create branch from task`) | **LUÔN HỎI user chọn**: "Project này tạo branch từ đâu — `main` hay `dev`?" — kể cả khi remote có vẻ chỉ có 1 nhánh tích hợp |

- Trước khi hỏi, chạy `git branch -r` để gợi ý option đúng tên thật trên remote (vd thấy `origin/develop` thì hỏi "`main` hay `develop`?"). Nếu user gõ tên khác (vd `staging`) → tôn trọng.
- ⚠️ **Lọc theo VAI, không chỉ theo tên.** Khớp chữ "dev" không có nghĩa là nhánh tích hợp: nhánh khớp tiền tố deploy/release (`build/*`, `builds/*`, `release/*`, `deploy/*`, `prod*`) — đúng loại nhánh mà `gitlab-sync` / `gitlab-cherrypick` đẩy code VÀO — **không được đưa vào danh sách option base**. Muốn nêu thì phải kèm nhãn "nhánh deploy, không phải nhánh tích hợp". Rẽ nhánh feature từ đó là mang commit đặc thù deploy vào MR ngược về `main`. Cùng bộ lọc áp cho mọi chỗ hỏi lại `<base>` (target MR, `gitlab-review`).
- ⚠️ **Câu hỏi CHỈ để chọn TÊN base branch — KHÔNG phải để chọn có pull hay không.** Tuyệt đối **KHÔNG** đưa các option kiểu "dev hiện tại (không fetch/pull)", "main local (no pull)", "checkout local sẵn có". Mỗi option = một tên branch (`main`, `dev`, `develop`...). Dù user chọn nhánh nào, **luôn `git fetch origin <base> && git checkout <base> && git pull`** để lấy code mới nhất trước khi `checkout -b`. Tạo branch từ base chưa pull = sai (branch ra từ commit cũ).
  - `fetch`/`pull` thất bại ⇒ phân loại theo NGUYÊN NHÂN, không theo mã thoát (lệnh cập nhật MỌI ref, mã thoát là AND trên cả tập):

    | Thất bại vì | Hành động |
    |---|---|
    | Network / auth (offline, 403, DNS) | Báo user, hỏi có muốn tạo từ bản local không. Không bao giờ đưa "no pull" thành lựa chọn mặc định |
    | Ref KHÁC `<base>` hỏng (`couldn't set 'refs/remotes/origin/<x>'`, `unable to update local ref`) | Không kết luận gì từ mã thoát: chạy phép đo ở `Fetch lỗi & ref remote (luật dùng chung)`, khớp ⇒ tiếp tục, báo ref hỏng như việc riêng cần dọn |
    | Chính `<base>` không fetch được | Dừng, báo user |

- Một khi user đã chọn `<base>` cho lần tạo branch này, dùng **nhất quán** cho cả vòng đời branch đó: checkout gốc khi tạo, `--target-branch` của MR, `git merge-base <base> HEAD` khi review whole branch (skill `gitlab-review`), và checkout sau khi merge.
- ⚠️ **Bộ nhớ `<base>` chỉ tồn tại trong 1 session.** Nếu trigger sau (vd `create a merge request`, hoặc `review the whole branch` / `merge the request` ở skill `gitlab-review`) chạy ở **session khác** với lúc tạo branch → skill **KHÔNG còn nhớ** `<base>`. Lúc này **phải HỎI lại** user (`main` hay `dev`), tuyệt đối **không mặc định `main`**. Chỉ bỏ qua hỏi nếu `<base>` đã được xác lập trong chính session đang chạy.
- ⚠️ **Tên nhánh đích không phân giải được trong repo ĐANG LÀM VIỆC ⇒ lệnh THIẾU THÔNG TIN, phải HỎI**. Trước bất kỳ lệnh nào cho một thao tác merge/push, giải tên nhánh user vừa nói ngay trong repo hiện tại (`git ls-remote --heads origin`, `git branch -r`). Nhánh đó không tồn tại, hoặc không có gì để đẩy ⇒ hỏi một dòng. **Tuyệt đối KHÔNG đi tìm một repo khác mà ở đó cái tên ấy tình cờ giải được** — mở rộng phạm vi sang repo/thư mục user chưa nhắc tới trong lượt này là một quyết định cần user đồng ý, không phải một bước thu thập ngữ cảnh miễn phí. Dấu hiệu đang làm sai: câu "user đang nói về repo nào?" chưa có câu trả lời chắc chắn mà đã chạy lệnh thứ hai.
- ⚠️ **Giá trị mang tính CONVENTION trong repo monorepo nhiều app (version, tên nhánh, cấu hình build): đối chiếu ít nhất 2 app ANH EM trước khi ghi**. Convention của repo nằm trong các đơn vị anh em, không nằm trong câu lệnh. Lệch với convention ⇒ trình bảng so sánh cho user rồi hỏi, đừng tự chọn bên nào. **Nhận được "làm vào nhánh X" từ user KHÔNG miễn bước này** — bước này tồn tại chính là để bắt trường hợp đó, và một chỉ thị càng dứt khoát thì càng ít ai nghĩ tới việc đi kiểm nó.

### Fetch lỗi & ref remote (luật dùng chung)

Nguồn duy nhất cho cả họ: base trước khi tạo nhánh, `merge-base` khi review, "commit X đã lên
nhánh Y chưa" ở `gitlab-sync` / `gitlab-cherrypick` / audit build.

- **Đọc stderr của `git fetch`/`pull`**, không chỉ mã thoát. Có `error:` / `couldn't set` ⇒ ref
  `origin/*` có thể còn đầu nhánh CŨ trông y như mới — không dùng nó để kết luận.
- Kết luận về remote ⇒ hỏi chính remote: lấy SHA bằng `git ls-remote origin refs/heads/<Y>`, rồi
  `git fetch origin <sha>` và đo trên SHA đó.
- Xác nhận base đã mới: so `git rev-parse <base> origin/<base> FETCH_HEAD` với
  `git ls-remote origin refs/heads/<base>`. **Bắt buộc có vế `ls-remote`** — ba ref local khớp
  nhau cả khi cùng cũ.
- Cần tạo file thử trong `.git/` để chẩn đoán ⇒ đọc mục `Probe chẩn đoán` ở
  `references/conflict.md` TRƯỚC (đặt sai tên file là làm chết mọi lệnh git).

### Target branch
- MR luôn merge vào `<base>` (mặc định `main`) trừ khi user chỉ định khác

### Output language (mọi trigger)

**Mặc định tiếng Việt** cho mọi output của MỌI trigger trong họ `gitlab-*` (create/rename branch, gỡ conflict, commit, MR, review/report, sync, cherry-pick) — kể cả khi user gõ trigger bằng tiếng Anh ("create branch from task", "review the last change"...). User KHÔNG cần phải nhắc lại bằng tiếng Việt mới nhận được output tiếng Việt. Ngoại lệ chỉ là danh sách giữ tiếng Anh bên dưới.

| Ví dụ | Phần phải tiếng Việt |
|---|---|
| `review the last change` / `review change` (± simplify) | Tóm tắt Step 0 simplify pass + danh sách issue `#1`, `#2`... (vấn đề + đề xuất fix) |
| Tóm tắt sau `fix all issues` | Danh sách issue đã fix + đề xuất commit message |

> Mục này cũng là nguồn `Output language` cho skill **`gitlab-review`** — 4 trigger vai Reviewer ở đó (`review the whole branch`, `review the MR !<N>`, `post review result to the MR`, `merge the request`) áp **cùng** quy tắc trên. Chúng không có dòng riêng trong bảng này: `gitlab-review` gói cả 4 vào **một câu duy nhất** ở đầu skill đó thay vì liệt kê từng trigger.

**Ngoại lệ giữ tiếng Anh** (không Việt hóa):
- `type`/`scope` trong commit message (chuẩn CC: `feat`, `fix`, `auth`, `billing`...)
- Tên technical/identifier: tên file, function, biến, branch, MR title prefix
- Status keyword cố định: `APPROVE` / `REQUEST_CHANGES` / `COMMENT`, `✓ Resolved` / `❌ Still open` / `⚠️ Partially` / `🔒 Accepted`
- Tên agent / role / tool: `Reuse`, `Quality`, `Efficiency`, `glab`, `git`

**Switch language**: user trả lời / tiếp tục bằng ngôn ngữ khác (English chẳng hạn) → từ message đó trở đi mới đổi sang ngôn ngữ user dùng. Không tự đoán "trigger English ⇒ output English".

## Triggers & Procedures

### Chuỗi mặc định giữa các trigger

Các trigger của họ này là MỘT quy trình, không phải các lệnh rời. Xong một mắt thì mặc định là
**đi tiếp**, trừ khi mắt kế tiếp là một cổng hỏi:

```
create branch → code → review the last change → fix all issues → [commit] → [push] → [create MR]
   → review the MR !N (gitlab-review) → [post review] → fix all issues → [commit] → [push] → [merge]
```

- Mắt **không ghi gì ra ngoài máy local** (code, review — kể cả `review the MR` chỉ đọc remote
  —, fix trong working tree, đo/build/test) ⇒ CHẠY LUÔN, không báo-rồi-chờ.
- Mắt trong `[...]` là **cổng hỏi bắt buộc** — giữ nguyên, không vì chuỗi mà bỏ: commit mà chuỗi
  tự đi tới (kể cả commit sau fix — user tự gõ `commit and push` thì chính đó là xác nhận), push,
  mọi thứ ghi ra remote (tạo MR, post comment), merge. Hai cổng liền nhau được gộp chung một câu
  hỏi ("push và tạo MR?").
- Mắt sau tự kiểm mắt trước, không tin là nó đã chạy: cổng ra (`commit and push`, `create a merge
  request`) kiểm `review the last change` đã chạy trên ĐÚNG diff này chưa (Step 1 của `Commit and push`, `references/commit.md`).
- Bước bắt buộc do user đặt (memory, CLAUDE.md — vd Playwright sau mỗi lượt sửa) chỉ user miễn
  được. Tin là nó không áp cho thay đổi này ⇒ hỏi một câu, hoặc thay bằng phép kiểm tương đương
  (E2E qua API thật khi không có UI); không tự lập luận để bỏ rồi trình như quyết định kỹ thuật.
- 🔎 **Tìm definition-of-done của REPO đang sửa — bằng LỆNH, không bằng trí nhớ** (tái diễn 6 lần). DoD của team hay được lưu theo THƯ MỤC PHIÊN, nên vắng mặt đúng ở phiên điều phối, phiên mở ở thư mục cha, phiên sửa repo anh em — tức những phiên dễ bỏ bước nhất. Chạy TRƯỚC mắt `commit` đầu tiên của phiên, và chạy LẠI mỗi khi vai của phiên đổi (điều phối → tự code):

      root=$(git rev-parse --show-toplevel); base=$(basename "$root"); parent=$(basename "$(dirname "$root")")
      ls "$root/CLAUDE.md" "$root/AGENTS.md" 2>&1
      grep -rl -i "definition of done\|quy trình làm task\|quy trình khi làm xong" ~/.claude/projects/*"$base"*/memory/ ~/.claude/projects/*"$parent"*/memory/ 2>&1

  Tìm thấy ⇒ đọc **toàn bộ** file và **mọi file nó trỏ tới** — một danh sách file memory trỏ tới là yêu cầu đọc đủ, không phải đọc file đầu rồi dừng — rồi in các bước ra thành checklist ngay trong báo cáo. Không tìm thấy ⇒ nói rõ "repo này chưa có DoD ghi lại", đừng im lặng coi như không có. Ranh giới của DoD là **REPO đang sửa**, không phải thư mục phiên được mở.
- 🚫 **Chữ "xong" bị khoá sau checklist đó.** Mắt "báo xong" phải đối chiếu từng bước; bước chưa chạy phải được gọi tên là "chưa làm", không dùng chữ "xong" rồi mời user test. User bảo "commit / push / tạo MR đi" **KHÔNG** miễn các bước kiểm chứng trước cổng — lệnh đó mở CỔNG, nó không bỏ BƯỚC.
- User có quy trình khác ⇒ họ ghi đè mục này một lần, không phải nhắc lại từng bước mỗi ticket.

### Sinh code từ mô tả task
- Khi user paste mô tả task Jira làm prompt, đọc kỹ và xác nhận lại scope trước khi code nếu có chỗ mơ hồ
  - Loại trừ phạm vi bằng thuật ngữ nghiệp vụ ("bỏ qua CCDC") ⇒ quy về màn/đường dẫn cụ thể theo menu UI (không theo tên loại trong code) và hỏi xác nhận một câu. Reviewer báo "chỗ X sót" mà lý do bác là lời dặn loại trừ ⇒ kiểm X có thật thuộc phần bị loại không
  - Câu hỏi làm rõ chứa bảng/cột/enum do mình TỰ suy từ code ⇒ đặt nguồn vào phần LỰA CHỌN ("lấy từ X hay Y?"), không vào đề bài — đề bài được mặc nhận không kiểm rồi mang nhãn "đã chốt" qua mọi tầng review. Giao review cho subagent ⇒ ghi rõ phần user chốt vs phần mình suy luận
- User nêu phương án khác phương án đang có trong code ("thử X xem", "dùng X đi") ⇒ mặc định là chỉ thị ĐỔI: làm, kiểm, báo hệ quả; chỉ hỏi lại khi không đảo ngược được. Còn câu hỏi treo về đúng thứ sắp push ⇒ chưa push/review thứ đó
- Code theo convention của project (tham khảo CLAUDE.md nếu có, hoặc đọc file gần khu vực sửa để bắt chước style)
  - Tìm tiền lệ cho VẤN ĐỀ, không cho giải pháp mình đã chọn: bẫy của framework ⇒ grep theo DẤU HIỆU của bẫy, đề xuất theo pattern đa số kèm số chỗ. "Làm cho app B có X giống app A" ⇒ diff mọi file cấu hình per-app của A (`git ls-files <A-dir>`) với B — file user đưa là ví dụ, không phải danh sách; so theo cấu trúc, không theo từ khoá
- Thay đổi định làm khớp tình huống nào ở **Flag kích hoạt theo tình huống** (`references/review-lenses.md`) ⇒ áp flag đó ngay khi viết, đừng đợi review bắt. Chú thích TẠI SAO cũng vậy: câu về tầng dưới (SQL sinh ra, index, hiệu năng) ⇒ đo rồi ghi số đo, hoặc đừng viết
- Không thêm tính năng/refactor ngoài scope task
- Xong code ⇒ tóm tắt ngắn các file đã thay đổi rồi đi tiếp mắt kế theo `Chuỗi mặc định giữa các trigger` — tóm tắt không phải điểm dừng

## Safety rules

- **KHÔNG force push** vào nhánh đã có MR mở (sẽ làm mất review history). Nếu phải sửa lịch sử, hỏi user trước
- **KHÔNG merge thẳng vào `<base>`** (main/dev) từ local — luôn qua MR
- **KHÔNG commit thẳng vào nhánh tích hợp/deploy** (`main`, `master`, `dev`, `builds/*`, `release/*`) — đọc lại nhánh trong cùng lệnh với `git commit` (Step 5 của `Commit and push`)
- **KHÔNG xoá nhánh** khác ngoài branch của MR vừa merge
- **KHÔNG bypass hooks** (`--no-verify`) trừ khi user yêu cầu rõ
- **KHÔNG commit secrets**: `.env`, key, token, password
- **Trước khi đẩy nội dung ra BẤT KỲ đích ngoài nào** (push, tạo MR, post comment, publish): quét bí mật theo **GIÁ TRỊ THẬT**, không chỉ theo mẫu. Nguồn giá trị là chính các file bị loại khỏi lần đẩy (`.env*`, `*.local`, config bị ignore): lấy giá trị các biến tên chứa `SECRET`/`TOKEN`/`KEY`/`PASSWORD`, tìm đúng chuỗi đó trong **toàn bộ tập sắp đẩy** (không chỉ diff). Regex theo mẫu chỉ bắt bí mật *trông giống* bí mật. Bắt được ⇒ DỪNG, trình file + dòng + vai của câu đó, để chủ repo quyết (che hay chấp nhận); che thì thay giá trị bằng placeholder kèm chỗ chứa giá trị thật, giữ nguyên nghĩa câu. 🚫 Không in giá trị bí mật ra output — chỉ tên biến, file, số dòng
- Nếu pre-commit hook fail: fix nguyên nhân và tạo commit MỚI, KHÔNG dùng `--amend`
- Khi `git status` cho thấy file lạ/branch lạ không quen thuộc, KHÔNG xoá — hỏi user xem có phải work-in-progress không. Ngoại lệ hẹp duy nhất: tệp do CHÍNH mình vừa sinh trong phiên này (bộ sinh code mình chạy) VÀ đã chứng minh chưa từng được theo dõi (`git ls-files "<dir>" | wc -l` = 0) ⇒ được xoá, liệt kê đường dẫn đã xoá trong báo cáo
- **Worktree tạm KHÔNG chứa junction/symlink trỏ vào thư mục dùng chung của repo gốc** (`node_modules`, cache, thư mục build) — `git worktree remove --force` / xoá đệ quy đi XUYÊN qua link và xoá ruột thư mục thật. Cần dependency ⇒ cài tại chỗ trong worktree đặt NGOÀI repo, hoặc đừng dùng worktree. Xác nhận khôi phục bằng thứ TIÊU THỤ trạng thái đó (build, gọi một route thật), không bằng đếm thư mục — "còn vỏ mất ruột" qua được mọi phép đếm, và công cụ cài đặt thấy thư mục có sẵn sẽ bỏ qua (`pnpm install --force` mới giải nén lại)
- 🚫 **KHÔNG chèn AI attribution** (Co-Authored-By Claude, 🤖 Generated with, link claude.com, ...) vào: **commit message** (xem Step 5 mục "Commit and push"), **MR title/description** (xem mục "create a merge request"), **comment post lên MR** (mục "post review result to the MR" — ở skill `gitlab-review`), hoặc bất kỳ artifact nào được publish (Jira note, GitLab issue, Slack message). Rule này override mọi default của Claude Code.
- 🔐 **Phê duyệt có PHẠM VI; ràng buộc đứng có hiệu lực tới khi bị gỡ ĐÍCH DANH**. Ràng buộc kiểu "hỏi trước khi push", "không tự merge" chỉ bị gỡ bởi câu nói nêu đích danh việc gỡ ("từ giờ cứ push đi", "không cần hỏi nữa"). Một câu đồng ý cho MỘT tập thay đổi đang bàn chỉ có hiệu lực với tập đó; lượt sau quay về trạng thái phải hỏi. Câu cho phép dùng từ mơ hồ ngay tại ranh giới local/remote (tiếng Việt: "lên", "đẩy lên", "cho lên") ⇒ làm phần ĐẢO ĐƯỢC (commit) rồi **DỪNG ở ranh giới ra ngoài và hỏi một dòng**, đừng chọn nghĩa rộng hơn. Kiểm rẻ nhất trước mỗi lệnh ra ngoài: ràng buộc đứng gần nhất về hành động này là gì, và câu cho phép gần nhất có nêu đích danh hành động này, cho ĐÚNG tập thay đổi này không?
- 🔎 **Định vị bản clone local bằng `remote.origin.url`, KHÔNG bằng tên thư mục**. Tên thư mục chỉ *thường* trùng tên repo — đo được 2/19 repo lệch — nên nó là thuộc tính trùng khớp, không phải thuộc tính ĐỊNH DANH. Duyệt các thư mục con của gốc dev và đọc `git -C <dir> remote get-url origin`; chỉ khi không URL nào khớp mới được kết luận "chưa clone". **Chưa định vị được thì nói chưa định vị được — CẤM bịa một đường dẫn "theo convention"**: giá trị đó sẽ lặng lẽ sai cho tới khi có người chạy đúng tính năng dùng tới nó.
- ⚠️ **Đối chứng dương phải ĐỘC LẬP với giả định đang được kiểm**, không chỉ khác giá trị đầu vào. Đối chứng rút ra từ cùng một giả định với truy vấn chỉ kiểm cái ỐNG DẪN (công cụ có chạy không), không kiểm cái TIÊU CHÍ — và vì nó xanh, nó biến một kết luận sai thành một kết luận sai **đã được xác minh**, tệ hơn hẳn không có đối chứng nào. Cách chọn: hỏi **"nếu tiêu chí nhận dạng của tôi sai, đối chứng này có đỏ không?"** — trả lời "không" ⇒ nó chỉ đang kiểm cơ chế công cụ, phải tìm đối chứng khác.
- **Mọi command có khả năng write ra ngoài project** (`cp` sang `C:\Users\...`, `mkdir` ngoài project dir, v.v.) — hỏi user trước, kể cả khi mục đích là fix/diagnose skill.

> Skill `gitlab-review` áp dụng **toàn bộ** mục này cộng thêm 2 rule đặc thù vai Reviewer. Đây là bản gốc — sửa ở đây là sửa cho cả hai skill.

## Tools required

- `git` (luôn có)
- `glab` (GitLab CLI) — cần cho mục `create a merge request`. Nếu chưa cài, hướng dẫn user: https://gitlab.com/gitlab-org/cli
  - Các lệnh `glab` của cả họ đã kiểm trên **glab 1.93.0**. Output có `deprecated` / `will be removed` / `use X instead` ⇒ coi là tín hiệu bảo trì skill (ghi lại ngay, kể cả khi lệnh thành công); kiểm `--help` của lệnh được chỉ tới trước khi đổi — nó có thể đang là experimental.
