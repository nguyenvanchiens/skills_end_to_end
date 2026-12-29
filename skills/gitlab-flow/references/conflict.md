# gitlab-flow — gỡ conflict, sửa file bằng script

Đọc trọn file này trước khi gỡ conflict, và trước khi chạy script đọc-rồi-ghi-đè file. User đồng ý commit merge ⇒ đọc [`commit.md`](commit.md) trước khi commit.

### Resolve conflict (luật dùng chung)

⚠️ Đây là **nguồn duy nhất** của các luật dưới đây. `gitlab-sync` và `gitlab-cherrypick`
giữ bản tóm tắt ngắn tại chỗ (vì là luật an toàn, phải thấy ngay trong lúc làm) và trỏ về
đây cho phần lý do — sửa ở đây là sửa cho cả ba.

#### Chọn chiến lược merge — KHÔNG lấy-trọn-một-cây để né conflict

`-s ours` / `-s theirs` / `-X ours|theirs` / `checkout --ours|--theirs` cả loạt chỉ dùng khi
**CỐ Ý vứt bỏ toàn bộ nội dung một phía**. Mặc định là merge 3 chiều thường, kể cả khi biết
trước có conflict.

1. **Trước khi chọn cách lấy-trọn-cây, liệt kê state RIÊNG của nhánh đích** (version trong
   `csproj`/`package.json`, changelog, config build/env) và nói rõ với user là chúng sẽ bị xoá.
   Merge 3 chiều thường tự giữ chúng (phía đích đổi, phía kia không đổi ⇒ git lấy phía đích).
2. **"0 conflict" không phải bằng chứng làm đúng** — với `-s ours` nó là bằng chứng không câu
   hỏi nào được trả lời, kể cả file chưa ai nhìn.
3. Quy trình/công cụ có tài liệu mà mình nghi hỏng ⇒ mô phỏng đúng quy trình đó
   (`git merge-tree`) TRƯỚC khi kết luận: cách dùng sai của mình trông y hệt một bug.

#### Sửa file bằng SCRIPT — ba ràng buộc

Áp cho **MỌI thao tác script đọc rồi ghi đè file** — resolve conflict chỉ là một trường hợp
(patch hàng loạt, đổi tên, chèn khai báo cũng cùng cơ chế hỏng). Sửa tay thì bỏ qua mục này.
Verify chung cho sửa bằng script/codemod (anchor chứa định danh đích, assert số lần thay, giới
hạn trong hàm, in từng chỗ đã thay) ⇒ nạp skill `mechanical-change-verification`; mục này chỉ
giữ phần tầng byte (EOL/BOM).

1. **Ghi lại đúng trạng thái byte của TỪNG file.** Đọc binary, ghi nhận BOM + kiểu EOL của
   từng file rồi ghi lại y như vậy; **không áp một encoding chung cho cả lô**. Python:
   `open(..., newline='')`, encoding `utf-8` — **KHÔNG** dùng `utf-8-sig` cho cả lô: nó ăn mất
   BOM của file có và (khi ghi) thêm BOM vào file vốn không có — thay đổi không ai yêu cầu.
2. **Đừng chèn `\n` thô vào file toàn CRLF** — sinh ra một dòng lone-LF lẫn vào giữa. Và phạm vi
   GHI phải bằng phạm vi KHỚP: `sed -i` trên glob ghi lại MỌI file trong glob (Git Bash đổi
   CRLF→LF cả file không khớp) ⇒ `grep -l PATTERN <glob> | xargs sed -i ...`.
3. **Verify bằng ĐẾM BYTE:**

```python
b = open(path, 'rb').read()
print('CRLF:', b.count(b'\r\n'), 'LF tong:', b.count(b'\n'), 'BOM:', b[:3] == b'\xef\xbb\xbf')
# CRLF == LF tong  -> thuan CRLF.   Lech nhau -> co dong lone-LF.
```

| Công cụ | Vì sao KHÔNG dùng để kết luận |
|---|---|
| `file <path>` | báo "CRLF, LF line terminators" — mơ hồ, không cho biết bao nhiêu |
| `grep -c $'\r'` / `awk '/\r$/'` | trong Git Bash trên Windows hai lệnh cho kết quả **mâu thuẫn nhau** (một nói mọi dòng có CR, một nói không dòng nào có) |
| `git diff` | ⚠ với `core.autocrlf=true` git **normalize EOL lúc so sánh** nên lệch EOL KHÔNG hiện ra — lọt thẳng vào commit |

> **Nguyên tắc**: một bước verify chỉ có giá trị khi công cụ verify đo đúng thứ có thể hỏng.
> Với thuộc tính ở tầng byte (EOL, BOM, encoding) mọi công cụ line-oriented đều là suy đoán,
> và bất kỳ lớp normalize nằm giữa cũng làm bước verify mù đúng chỗ nó cần sáng nhất.

#### File cố ý KHÔNG commit (config máy dev) khi phải làm sạch cây để merge

Thứ cần giữ là **thay đổi của mình**, không phải **trạng thái của mình** — phục hồi nguyên file
backup sẽ đè im lặng thay đổi mà nhánh kia vừa đưa vào chính file đó, và vì file không bao giờ
được commit nên không có diff nào để ai phát hiện.

```bash
git diff -- <file> > <scratch>/my-local.patch   # 1. luu DIFF cua minh, khong luu ca file
git checkout -- <file>                          #    roi moi lam sach cay va merge
git apply <scratch>/my-local.patch              # 2. ghep lai len ban moi cua nhanh kia
git diff --stat -- <file>                       # 3. so dong +/- phai DUNG BANG phan cua minh
```

Patch không áp được ⇒ sửa có chủ đích, đừng chép đè. Buộc phải backup cả file ⇒ trước khi phục
hồi, `diff` HAI chiều với bản mới và giải trình từng dòng chỉ-có-ở-bản-mới.

#### Probe chẩn đoán trong thư mục state của công cụ khác

Khi chẩn đoán lỗi git (`fatal: couldn't set refs/heads/...`) mà phải tạo file bên trong
`.git/` — hoặc bất kỳ thư mục lock/cache của công cụ khác:

1. **Tên KHÔNG trùng quy ước của công cụ đó.** Hậu tố lạ như `.probe-tmp`; **không bao giờ**
   dùng `.lock`. Một `<ref>.lock` nằm lại làm MỌI lệnh git sau đó chết với "Another git
   process seems to be running in this repository" — kể cả GUI user đang mở ở terminal khác,
   nên user sẽ báo lỗi mà không biết nó từ đâu ra.
2. **Xoá trong CÙNG một lệnh shell với lệnh tạo** (`&&` / `;` / `trap`):

```bash
cp "$ref" "$ref.probe-tmp" && { mv "$ref.probe-tmp" "$ref" || true; rm -f "$ref.probe-tmp"; }
```

> **Nguyên tắc**: một phép thử chẩn đoán phải khôi phục trạng thái ngay cả khi — nhất là khi
> — nó thất bại, vì thất bại chính là kết quả ta đang mong đợi. Và tên artefact tạm phải nằm
> NGOÀI không gian tên mà công cụ chủ quản diễn giải, nếu không rác chẩn đoán sẽ được đọc
> thành tín hiệu điều khiển.

### "merge main vào nhánh feature" / "gỡ conflict" / "merge main vào bị conflict"

Ca thường gặp nhất trong ngày, và là ca **duy nhất** trong họ skill này có đích merge là
nhánh feature đang mở MR — không phải nhánh deploy.

> Phân biệt với hai skill kia: `gitlab-sync` lo `main → builds/dev/<app>`,
> `gitlab-cherrypick` lo `main → release/<app>/<v>`. Cả hai resolve trên nhánh TRUNG GIAN
> rồi PR ngược. Ca này resolve **thẳng trên nhánh feature**, vì nhánh feature vốn đã là của
> mình.

**Step 1 — Xác định repo và CHIỀU merge** (đừng đoán):

```bash
git rev-parse --show-toplevel     # dang o repo nao
git status                        # co dang giua merge khong
cat "$(git rev-parse --git-dir)/MERGE_MSG" 2>/dev/null   # cho biet merge tu dau vao dau
```

`MERGE_MSG` là chỗ duy nhất nói rõ chiều merge khi đã ở giữa conflict. Không đọc nó thì rất
dễ resolve ngược (giữ phía feature khi đáng giữ phía main).

Nhánh feature đứng lâu ⇒ trước khi merge, đếm file theo thư mục gốc cấp 1 ở cả hai bên
(`git ls-tree -r --name-only <ref> | cut -d/ -f1 | sort | uniq -c`). Tập thư mục gốc lệch (vd
`src/` ↔ `apps/*/src/`) ⇒ DỪNG, báo user: đó là port chứ không phải merge — hai cây đường dẫn
không chạm nhau nên merge sạch 0 conflict và đẻ ra code chết.

**Step 2 — Phân loại từng file conflict**:

```bash
git diff --name-only --diff-filter=U
```

| Tình huống | Bên nên giữ | Lý do |
|---|---|---|
| File main sửa, feature KHÔNG chạm | **main** | Lấy nguyên thay đổi mới của main |
| File feature đang làm, main chỉ format/rename | **feature**, áp lại đổi tên của main | Giữ công việc đang làm |
| Cả hai bên đều thêm code mới vào cùng chỗ | **GỘP cả hai** | Kiểu "both added" — bỏ bên nào cũng là mất tính năng |
| Không rõ | **STOP, hỏi user** | Resolve sai trên nhánh feature = lỗi lọt vào MR |

Sửa bằng script, định lấy-trọn-một-phía, hoặc có file config cố ý không commit phải làm sạch
trước khi merge thì đọc mục `Resolve conflict (luật dùng chung)` ở trên — **bắt
buộc**, không phải khuyến nghị.

**Step 3 — Verify bằng BUILD + TEST, không chỉ bằng `git status`**:

Chạy build và test của project **liên quan tới file vừa sửa** (không cần cả solution).
`git status` sạch chỉ nói marker đã xoá, không nói code còn biên dịch được.

**Step 4 — DỪNG ở `git add`, KHÔNG tự commit merge**:

```bash
git add <file>...
git status        # bao lai cho user
```

> 🚫 Không tự chạy `git commit`. Commit merge là quyết định của user — họ có thể muốn xem
> lại resolution, hoặc abort (`git merge --abort`) sau khi thấy diff. Báo cáo: file nào giữ
> bên nào, build/test đã chạy gì, rồi chờ.
