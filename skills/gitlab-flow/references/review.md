# gitlab-flow — severity và `review the last change`

Đọc trọn file này trước khi review, kèm [`review-lenses.md`](review-lenses.md). Gồm: `Review output` (bảng severity) · `review the last change` Step 0–4.

### Review output (áp dụng cho MỌI trigger review)

Áp dụng cho `review the last change` (skill này) và cho `review the whole branch` / `review the MR !<N>` (skill **`gitlab-review`**, chỉ Lead cài). Đây là **nguồn duy nhất** của bảng severity. ⚠️ **Block 1** (khối "Severity" chép vào prompt 4 agent, mục `Phase 2` của `review the whole branch`) ở `gitlab-review` là **bản sao cố ý** của bảng này — subagent chạy context riêng, không thấy file này nên phải chép nguyên văn vào prompt. Sửa bảng severity ở đây thì phải sửa luôn Block 1 ở `gitlab-review`.

| Severity | Gồm | Hành động |
|---|---|---|
| **Blocker** | Sai logic vs task, lỗ hổng security, mất data, crash | Fix |
| **Major** | Edge case có khả năng xảy ra thật, N+1 / perf hot path, race condition | Fix |
| **Minor** | Naming, code thừa, abstraction chưa gọn, comment thừa | **Chỉ liệt kê, KHÔNG fix** |
| **Nit** | Style, format, ý kiến cá nhân | **Bỏ, không báo** |

- Gán severity cho **mọi** finding. Không gán nổi ⇒ chưa đủ rõ ⇒ bỏ.
- **Đổi behavior của hàm/API dùng chung** (signature giữ nguyên nên compiler không bắt được) mà có ≥1 caller **ngoài diff** bị ảnh hưởng ⇒ **`Blocker`**, kể cả khi chưa chứng minh được người dùng cuối thấy lỗi. Lý do: loại này không có tầng nào chặn — không compiler, không test, không reviewer đọc diff.
- Auto-fix (`fix all issues` ở skill này, Phase 3 của `review the whole branch` ở skill `gitlab-review`) **chỉ đụng Blocker + Major**. User gõ đích danh `fix issue #N` thì fix bất kể severity.
- **Không có Blocker/Major → nói "Không có vấn đề chặn" rồi DỪNG.** 🚫 KHÔNG bịa thêm, KHÔNG nâng Nit lên Major để lấp danh sách. **Danh sách rỗng là kết quả hợp lệ.**
- Mỗi finding phải có `file:line` + chứng minh từ code **đã đọc thật**. Không chắc → bỏ, hoặc ghi rõ "cần xác nhận". Bằng chứng gián tiếp thì giữ ở "cần xác nhận" — nhưng trước khi hạ xuống đó, thử các **đường đo** ở Step 3 của `review the last change` (chạy thật, ca đối chứng, tiền lệ, hằng số sẵn có): đo được thì nó thành finding có bằng chứng.
- **HẠ severity cũng là một khẳng định phải chứng minh** — chiều hạ không phát tín hiệu nào, một Blocker bị hạ thành Minor thì không tầng nào bắt lại:
  - **"Hiện trạng repo vốn thế"** chỉ hạ được khi KHÔNG chỗ nào trong chính MR làm đúng luật đó. Grep luật đó trong diff trước: có anh em trong MR làm đúng ⇒ đây là **bỏ sót**, giữ severity theo hậu quả, trích chỗ làm đúng (`file:line`) làm bằng chứng và làm sẵn bản vá.
  - **"Repo đã có tiền lệ"** chỉ bác được finding khi tiền lệ là một QUYẾT ĐỊNH (chỉ ra được ai chọn, lý do còn đúng hôm nay), không phải một TÍCH TỤ (không ai chọn, hoặc nguồn chính là lần trước của mình). Finding bị nêu lại ở vòng review thứ hai thì không bác bằng lại đúng lý do cũ — đưa bằng chứng mới, hoặc sửa.
  - **Severity gán cho DÒNG CODE, không cho lập luận đang dùng nó.** Vai của finding bị bác (bên khác đã vá, đường đi không reachable) ⇒ trước khi hạ, liệt kê mọi consumer của giá trị đó (hiển thị và lưu trữ là hai consumer khác nhau). Còn hệ quả độc lập ⇒ gán theo hệ quả nặng nhất còn lại và viết lại finding theo hệ quả đó.
  - Hạ bằng phép đo ⇒ đo TỪNG nguồn dữ liệu mà finding phủ, và kiểm tầng chặn phía sau có đang BẬT (luật đầy đủ ở Step 3).
- **Severity đo mức nghiêm trọng, KHÔNG đo trạng thái công việc.** Issue mà owner đã chủ động chấp nhận rủi ro mang nhãn `🔒 Accepted #N` (định nghĩa ở mode B của `review the MR !<N>`, skill `gitlab-review`): không chặn verdict, không vào auto-fix, nhưng vẫn được liệt kê lại ở mọi lượt review sau.

> Ngoại lệ: Step 0 của `review change simplify` — user gõ `simplify` = chủ động yêu cầu dọn Minor, nên bước đó được auto-fix Minor.

### "review the last change" / "review change" (+ optional "simplify")

Trigger match là lenient: thêm từ `simplify` bất kỳ vị trí trong câu để bật Step 0; không có thì bỏ qua Step 0.

**Step 0 — Simplify pass** (chỉ chạy khi trigger chứa `simplify`):

1. Capture uncommitted + staged diff (`git diff` và `git diff --cached`). Empty → báo skip Step 0 và sang Step 1.

2. Scan diff theo 2 lens **Efficiency** + **Quality & Reuse** — định nghĩa và danh sách flag xem [`review-lenses.md`](review-lenses.md). Bỏ qua 2 lens `Correctness` và `Security`: đây là pass **dọn dẹp**, không phải pass tìm bug. Inline Claude, không spawn agent vì scope hẹp.

3. **Auto-fix trực tiếp** mọi finding rõ ràng — false positive thì skip, không cãi, không hỏi user từng issue. Fix độc lập ở các file khác nhau → batch parallel trong 1 message.

4. Báo tóm tắt số issue đã fix + file đã đụng (hoặc "code đã sạch") rồi sang Step 1. **KHÔNG tự commit** — fix nằm ở working tree, gộp chung với review issues user fix sau.

**Step 1 — Capture diff + NẠP CONTEXT** (đừng review diff trong "ống hút"):

1. Capture diff: `git diff` (hoặc `git diff HEAD` nếu đã staged). Trong simplify mode, đây là diff sau-fix.
2. **Đọc FULL các file đã đổi** (không chỉ diff hunk) — để thấy code xung quanh, import, hàm gọi tới. Review chỉ-diff là nguyên nhân #1 gây finding sai (đoán những thứ không nhìn thấy).
3. **Grounding convention**: đọc `CLAUDE.md` (nếu có) + 1-2 file lân cận cùng thư mục/module để học convention THẬT của repo — đừng áp convention generic.
4. **Grounding task**: nếu mô tả task (Jira) đã có trong hội thoại → dùng làm chuẩn "logic đúng/đủ chưa". Nếu CHƯA có và định đánh giá logic/edge-case → hỏi user 1 câu ngắn về mục tiêu task, hoặc nói rõ "review này chỉ xét quality/efficiency, không phán logic vì thiếu spec".
5. **Grounding NGOÀI diff** — diff chỉ cho thấy phần đã đổi; các lỗi dưới đây nằm ở chỗ diff không chạm:
   - a. Hàm/API/schema đổi signature hoặc behavior ⇒ grep **mọi caller**, kể cả file ngoài diff. Field/cột bị gỡ khỏi mọi đường GHI mà vẫn còn trong model/DB (diff chỉ có dòng `-` cho field đó) ⇒ grep **tên field trần** toàn repo để liệt kê bên ĐỌC — bên đọc không phải caller của hàm nào nên grep chữ ký không thấy. Chiều ngược: giá trị từ request/client mà diff lưu hoặc truyền đi ⇒ lần tới SINK cuối (filesystem, SQL thô, shell, URL, xoá dữ liệu) kể cả helper có sẵn ngoài diff; sink không tự validate thì MR mở đường mới tới lỗ cũ ⇒ tính cho MR.
   - b. Kết luận **PHỦ ĐỊNH** ("không caller nào", "không có luật", "chưa ai dùng") ⇒ xác nhận bằng phép quét thứ hai rộng hơn hẳn (bỏ mọi bộ lọc đường dẫn), và ghi phạm vi đã quét vào chính kết luận. Kết quả MỘT PHẦN (lệnh vẫn ra vài dòng) nguy hiểm hơn kết quả rỗng: nó tắt mọi nghi ngờ.
   - c. Caller ở **REPO KHÁC** ⇒ phân giải nhánh/MR đồng hành trước khi kết luận "phía kia chưa sửa": `glab mr list` ở repo đó tìm cùng TASK-ID/tên nhánh → không có thì `git ls-remote --heads origin | grep <TASK-ID>` → có thì fetch vào ref riêng và đọc ở đó, **không** đọc working tree của repo đó (nó đang đứng ở nhánh ngẫu nhiên). Đã có bản sửa ở MR đồng hành ⇒ `Blocker` → `Major` với bản chất khác: **ràng buộc thứ tự deploy**.
   - d. MR dựng từ **MỘT MẪU**:
     - file tự khai "mirror/port/copy từ X" ⇒ với từng cặp hàm tương ứng, diff **GUARD** (early-return, `await` trước khi build payload, cờ đang-xử-lý, `?.`/`??`, điều kiện trước `setState`), không diff toàn file; đọc chú thích quanh guard ở X — nó thường ghi cơ chế lỗi đã gặp, dùng làm bằng chứng severity. Độ trùng thấp giữa hai file KHÔNG loại trừ guard bị rơi.
     - bám **KHUÔN** từ repo/file khác ⇒ review cả khuôn: chỗ khuôn có mà bản này thiếu, chỗ bản thân khuôn sai ("đang chạy production" không phải "đã kiểm"), và chi phí của cùng một dòng có đổi bậc ở repo đích không. Diff với khuôn chỉ thấy cái ĐÃ đổi ⇒ grep trong bản mới mọi định danh đặc thù của bản gốc (tên app, cổng, host, đường dẫn, ClientId): mỗi chỗ còn lại phải chứng minh đúng với cấu hình THẬT của bản mới, phần "giống khuôn" không mặc nhiên là convention.
     - thêm **thành viên thứ N+1** vào một họ cùng khuôn (app/module/service ngang hàng) ⇒ lấy **HIỆU tập file** với từng anh em: file có ở ≥2 anh em mà thiếu ở thành viên mới là finding cho tới khi chứng minh không cần. Trong config chép sang, field **định danh** (port, base URL nội bộ, AppId, audience, tên DB/queue) TRÙNG anh em là lỗi, không phải "đúng khuôn". Báo cáo ghi rõ đã chạy phép lấy hiệu — "không thiếu gì" và "chưa kiểm" trông y hệt nhau.
   - e. Chú thích biện minh / viện dẫn là **LỜI KHAI**, không phải kết luận:
     - viện dẫn một artefact làm nguồn ("theo đúng X.cs", "cùng logic với Y") ⇒ phân giải bằng `git ls-tree -r --name-only` / `git grep` tại đúng revision: có → so từng điều kiện; không có trong repo → đối chiếu với truy vấn/hàm tương đương GẦN NHẤT đang chạy; có mà không chứa điều được viện dẫn → finding. "Gần nhất" đo bằng HÀNH VI, không bằng tên: tên đã đổi/không còn ⇒ trích tiêu chí từ chính câu viện dẫn (nó gần như luôn nói đích LÀM GÌ) rồi grep theo tiêu chí đó — cái tên nghe giống nhất thường là cái bẫy. Nguồn NGOÀI repo còn đang sửa (bản gốc đang port, service khác) ⇒ mở nguồn ở trạng thái HÔM NAY: trích dẫn có số dòng/markup là ảnh chụp, hết hạn im lặng.
     - biện minh liệt kê N mục đích ⇒ tick lý do với TỪNG mục (lý do phủ k/N ⇒ finding ở phần còn lại); lý do không nêu phạm vi (chế độ, nhánh) mà code path dùng chung ⇒ kiểm từng chế độ; chú thích "ở đây không cần … như <module khác>" ⇒ đi đọc module đó.

> 🔗 Bước 2-3 và 5 ở trên overlap với **Block 2 (Grounding)** trong prompt 4-agent ở `gitlab-review` — **không phải bản sao y hệt**: bước 5 (a–e) ở đây và bước 3–7 của Block 2 là CÙNG một danh sách, khối "Phủ phần CÒN LẠI" ở Step 3 dưới đây ↔ bước 8 của Block 2 (Block 2 chép dạng rút gọn vì subagent không đọc được file này); Block 2 có thêm bước 9 đọc **mặc định của framework** (chỉ review sâu mới cần); Step 1 có thêm **Grounding task** (bước 4) mà Block 2 không có. Sửa phần chung thì sửa cả hai bên — đừng gộp thành 1 quy tắc.

**Step 2 — Review** theo các tiêu chí (chỉ flag khi đã đọc đủ context ở Step 1):
- Logic đúng với mô tả task không *(chỉ phán khi có task context — xem Step 1.4)*
- Có edge case nào chưa cover không
- Có vi phạm convention/coding standard không *(theo convention thật đã đọc, không generic)*
- Có code thừa, dead code, hoặc abstraction không cần thiết
- Có lỗ hổng bảo mật (input validation, auth bypass, injection) không
- Có ảnh hưởng performance đáng kể không
- Diff khớp tình huống nào ở **Flag kích hoạt theo tình huống** (dưới bảng `Review lenses`, [`review-lenses.md`](review-lenses.md)) ⇒ chạy đúng flag đó

**Step 3 — Verify findings (lọc false positive TRƯỚC khi báo)**: với mỗi finding, tự kiểm:
- Gắn được **`file:line` cụ thể** không? Không → bỏ.
- **Chứng minh được bằng code đã đọc** (không phải suy diễn từ diff) không? Không chắc → bỏ hoặc hạ thành "cần xác nhận", đừng list như lỗi chắc chắn. Bằng chứng chỉ gián tiếp thì "cần xác nhận" là đúng chỗ — nhưng thử **đường đo** dưới đây trước khi hạ.
- Bằng chứng **gián tiếp** (tên nghe giống, hàng xóm cùng class, số đo của một phương án khác, giống khuôn) là giả thuyết: phân giải theo HÀNH VI, theo đúng instance/datasource, theo đúng phương án đã đo — rồi mới dùng cho hay chống finding.
- Đề xuất fix có **thật sự áp dụng được VÀ đúng** với codebase này không? Helper/util gợi ý có tồn tại không, và có cùng ngữ nghĩa với code bị thay không (flag Efficiency/Quality ở `Review lenses`). Finding và fix là hai tuyên bố độc lập: đọc phần mã BẢN FIX sẽ chạm tới, không chỉ chỗ finding chỉ vào — sau fix đường đi mới chạy qua những gì? Fix tạo hình dạng dữ liệu chưa từng có (thêm phần tử, đổi thứ tự, gỡ điều kiện) ⇒ kiểm mọi hàm tiêu thụ phía sau, kèm test đỏ với bản fix SAI (không treo, không ném). → verify rồi mới đề xuất.

**Đường đo — biến nghi ngờ thành bằng chứng** (chọn theo loại finding):

| Loại finding | Phép đo |
|---|---|
| Ngữ nghĩa lúc chạy của thư viện bên thứ ba (ném hay nuốt, trả template hay giá trị) | Đọc mã thư viện chỉ ra GIẢ THUYẾT. Import và **chạy** chính hàm đó với dữ liệu thật tại đúng revision. Đã chứng minh một ca ⇒ quét cả tập cùng loại bằng vòng lặp ("1/26 chỗ", không "có một chỗ"); bản vá đề xuất cũng chạy qua giàn đó |
| Thư viện ĐÓNG (DLL, không có source) | Tìm **tiền lệ cùng hình dạng** đã chạy production trong chính cặp class/hàm đó, có từ trước MR (cùng lời gọi, cùng cấu hình, **cùng datasource/instance**). Có ⇒ bác, ghi tiền lệ làm bằng chứng. Không có ⇒ mới chạy thật hoặc "cần xác nhận" |
| Phụ thuộc **ENGINE DB** (giới hạn tham số, cú pháp, kiểu, lock/collation) | Truy instance đang gọi hàm: field/factory → datasource → engine. Không suy từ hàm hàng xóm cùng class — một class repository có thể được dựng bởi nhiều factory trỏ engine khác nhau |
| "Thay đổi khiến luồng Y bắt đầu thấy/nhận X" | Query đếm read-only TRƯỚC khi gán severity: X đã có trong dữ liệu lịch sử chưa, Y đã từng xử lý nó chưa — có ⇒ nghiệp vụ đang chạy, bỏ finding. Finding chỉ-FE cần chạy app ⇒ mock mạng bằng payload thật lấy read-only (route khớp theo pathname `/api/`, không substring); ghi DB dùng chung chỉ khi user đồng ý rõ |
| Giá trị từ nguồn A đưa vào phép so ở đích B (cột/bảng/API khác, dù cùng tên) | "Cùng miền giá trị" là giả thuyết. Không chạm được dữ liệu ⇒ tìm **hằng số/enum/mapping đã có trong repo cho B**; một giá trị lệch là đủ báo `Major` kèm trích dẫn |
| "Thiếu test / thiếu ca kiểm" | **Viết** đúng test đó vào file tạm, chạy, xoá trong cùng một lệnh. Pass ⇒ `Minor` (lỗ test, kèm test chạy được vào đề xuất); fail ⇒ `Blocker`/`Major` + đã có repro; thiếu fixture ⇒ nói rõ chỗ thiếu thay vì đề xuất chung chung |
| Tiền đề "X luôn thoả P" (của finding, hoặc của lý do bác nó) | P được **code** cưỡng chế (validator, constraint DB, không tồn tại đường ghi, kiểu) hay chỉ **tài liệu/quy ước** ghi? Chỉ code mới cho nói "không thể xảy ra" — trỏ `file:line` chỗ chặn; trích được câu văn trong tài liệu không phải là đã kiểm |
| Fix "làm lỗi lộ sớm/ồn ào" (validate, assert, throw), hoặc dòng tự nhận là chốt chặn | Dựng **đúng điều kiện hỏng** rồi ghi: (a) tiến trình còn sống không, (b) request trả gì, (c) tầng giám sát nào bắt và sau bao lâu. `throw` là chuyện ngôn ngữ, "chết" là chuyện runtime; chốt chặn phải được cho ăn đúng ca nó nói là chặn |
| Đúng/sai phụ thuộc **thứ tự khởi tạo/đăng ký** của framework (DI, middleware, handler chain, hook) | Đọc code và tài liệu đều không đủ. Dựng mẫu thử tối thiểu với đúng phiên bản thư viện, đo một đại lượng quan sát được (số request tới nơi, số lần handler chạy). Tài liệu có "earlier/before/first" ⇒ hỏi *trước cái gì* — lúc đăng ký hay lúc dựng |

Mọi giàn thử dựng tay phải có ≥1 **ca ĐỐI CHỨNG**: ca bắt buộc chạy được (hoặc, khi dùng để BÁC
finding, ca bắt buộc phải đỏ nếu code sai). Ca nghi ngờ và ca đối chứng cùng hỏng = giàn thử sai
— sửa giàn, không báo finding.

**Dựng ca tái hiện** cho giá trị ghép/so/dẫn xuất từ ≥2 nguồn:
- Mọi nguồn mang giá trị **khác nhau và khác mặc định** — hai đầu vào cùng derive từ một `now`/fixture/record thì ca đó chỉ chứng minh "x ghép với x ra x".
- Bảng ca = **tích Descartes** các mốc biên của TỪNG nguồn (không ô nào rỗng), quét cả hai chiều lệch. Bảng ca do chính giả thuyết sinh ra thì không bác được giả thuyết.
- Tự dự đoán kết quả TRƯỚC khi chạy; đề xuất bản vá thì chạy lại đúng bảng đó trên bản vá.

**Phủ phần CÒN LẠI, đo đúng tầng**:
- MR **dọn dẹp / sửa hàng loạt** (xoá code chết, đổi tên, sửa chú thích) ⇒ đối chiếu từng khẳng định của tác giả là phép kiểm YẾU — nó không thấy thứ nằm ngoài danh sách tác giả đưa ra. Dùng phép kiểm tự **sinh danh sách** từ repo tại đúng revision (mọi tham chiếu file, mọi khoá, mọi import) rồi phân giải từng cái; soi kỹ dòng KỀ dòng đã sửa.
- Ngược lại, finding "sửa chỗ này còn sót chỗ kia" ⇒ đo ở **tầng bản sửa thực sự nằm**: theo luồng gọi từng ứng viên xuống điểm thực hiện hành vi; ứng viên hội tụ vào leaf đã vá ⇒ loại. Grep theo hình dạng đếm ĐIỂM GỌI, còn bản sửa ở leaf tác động lên ĐƯỜNG ĐI.
- "Đã chặn giá trị xấu" ⇒ liệt kê mọi **đường RA** của giá trị (render, xuất file, clipboard, tham số URL, log, payload gửi lên server). Đường không gọi hàm chặn là đường thứ hai, không phải đường an toàn — mỗi đường một phép kiểm.

**Hạ hoặc bác một finding cũng phải qua verify**:
- Hạ bằng phép đo ⇒ liệt kê TRƯỚC các nguồn dữ liệu finding phủ (câu finding có số nhiều / chữ "và" = nhiều nguồn), đo TỪNG nguồn; chưa đủ ⇒ giữ severity, ghi "đã đo A, chưa đo B".
- Finding "nới lỏng chốt X, còn chốt Y phía sau" ⇒ đo Y có **đang BẬT**: grep cờ vô hiệu hoá (`DryRun`, `Enabled`, `Disabled`, `Bypass`, `AllowAll`) trong cấu hình của đúng app, kể cả file ngoài diff. Không đo được ⇒ ghi "chưa xác nhận tầng sau có bật", không mặc định là bật; tầng sau tắt ⇒ severity lên mức "không còn lớp nào chặn".
- Chạy lại phép đo của finding ra số khác ⇒ chứng cứ sai mới chỉ hạ CHỨNG CỨ, chưa chạm KẾT LUẬN. Tự dựng phép đo cho mệnh đề và phán theo kết quả của mình; bác vì "đếm sai" là bác người đưa tin, không phải bác tin.
- Lý lẽ "hiện trạng repo", "đã có tiền lệ", "vai của finding đã bị bác" ⇒ luật ở `Review output`.

**Build/test fail khi đang review KHÔNG tự động là finding.** Phân loại theo MÃ lỗi, không theo
dòng tổng kết (`Build FAILED`, `N Error(s)` gộp mọi nguyên nhân về một hình dạng): lỗi code
(`CS*`, `TS*`, assertion) → finding; lỗi môi trường (file bị khoá `MSB3021`/`MSB3027`/`EBUSY`,
port bận, thiếu secret, output path dùng chung) → gỡ nhiễu rồi đo lại, báo theo lần đo sạch và
nói đã gỡ gì. Cách gỡ nhiễu sinh ra lỗi MỚI là lỗi của CÁCH ĐO, không phải của code. Test đỏ kiểu
timing (timeout, ngưỡng ms) ⇒ chạy lại CÔ LẬP ≥2 lần, không song song với typecheck/lint, và
`git diff --quiet origin/<base> <sha> -- <file>`: xanh khi cô lập + file ngoài diff ⇒ flaky ngoài
diff, không quy cho thay đổi. Không phân loại được → "cần xác nhận".

> 🔗 Bước này overlap với tiêu chí verify Blocker/Major ở **Phase 2.5** của `gitlab-review` (`file:line` cụ thể + chứng minh bằng code đã đọc, không suy diễn từ diff + fix phải áp dụng được) — **không phải bản sao y hệt**: Phase 2.5 giữ bản TÓM TẮT của đường đo / ca tái hiện / hạ-bác-phải-verify ở trên và trỏ về đây; nó có thêm kiểm **reachability**, phân loại **trong/ngoài diff**, và xử lý **hai lens chữa ngược nhau** mà Step 3 không có, vì input của nó là 4 agent song song. Sửa phần chung thì sửa cả hai bên.

> Thà báo 3 issue **chắc** còn hơn 10 issue nửa đoán. Finding không qua được Step 3 thì **không đưa vào danh sách**.

**Step 4 — Báo cáo** dưới dạng danh sách có đánh số, **severity đứng ngay sau số** để user lọc nhanh:

```
#1 [Blocker] path/file.cs:42 — <vấn đề>. Đề xuất: <fix>
#2 [Major]   path/file.cs:88 — <vấn đề>. Đề xuất: <fix>

### Minor (không fix — user tự quyết)
#3 [Minor]   path/file.cs:15 — <vấn đề>
```

Không có Blocker/Major → báo "Không có vấn đề chặn" rồi dừng.

**Tự soát chính báo cáo trước khi đưa ra** (dùng chung cho mọi báo cáo review của họ này):
- Finding kèm số liệu ⇒ câu điều kiện mình viết **dự đoán** con số nào? So với số đã đo; lệch ⇒ một trong hai sai, thường là câu chữ. Viết "độc lập với X" thì phải có phép quét theo X.
- Con số `×N` của công cụ quét tĩnh là số **khớp mẫu** (cận trên), không phải số lỗi — mở từng chỗ rồi báo "N khớp mẫu, M xác nhận".
- Trạng thái build/test/typecheck chỉ là bằng chứng khi **đầu vào không rỗng**: đếm file/test thực chạy và so với file của diff (vd `tsc --listFilesOnly | wc -l`; tsconfig dạng solution `files: []` + `references` cần `tsc -b`). Exit 0 trên tập rỗng xanh y như xanh thật — kể cả khi đó là lời khai "đã typecheck" của tác giả MR.
- Sắp viết "chưa làm / không làm được X" ⇒ kiểm công cụ có thật sự thiếu không, gồm cả tool **nạp trễ** (tên có trong danh sách nhưng schema chưa nạp — phải `ToolSearch` trước khi gọi). Chỉ viết kèm lý do cụ thể: không có tool, bị từ chối quyền, môi trường thiếu.

**Lưu ý — chọn đúng độ sâu (đừng kỳ vọng sai vào công cụ nhẹ)**:
- Trigger này cố tình **lightweight** (inline, không spawn agent) → hợp để **liếc nhanh** đoạn vừa sửa. Dù đã nạp context + verify, nó vẫn nông hơn review chuyên sâu.
- Muốn **chính xác/sâu hơn**: dùng skill built-in **`/code-review`**, hoặc trigger **`review the whole branch`** (skill **`gitlab-review`** — chỉ Lead cài; 4 agent chuyên biệt đọc full file + tầng verify).
- Diff lớn (>500 dòng) hoặc nhiều commit → nhờ Lead chạy `review the whole branch`, đừng cố review inline.
