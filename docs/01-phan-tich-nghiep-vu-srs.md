# 01. Phân tích Nghiệp vụ & Đặc tả Yêu cầu (SRS Rút gọn)

> **Đề tài:** `CNTT2026-065` — Website quản lý tài chính cá nhân  
> **Nhóm thực hiện (CĐ CNTT 24AI — 3 thành viên):** Nguyễn Vân Anh · Dương Đình Duy Tân · Bùi Mạnh Huy  
> **Đơn vị thực tập:** IT Global (bắt đầu họp khởi động: 23/12/2026 · kết thúc: 21/03/2027)  
> **Trạng thái tài liệu** — FIN-13 · Bản hoàn thiện Sprint 1 (28/12/2026 – 03/01/2027) để đọc chéo, thiết kế Figma và đối chiếu hợp đồng API ở Sprint 2 (04–10/01/2027).

---

## 1. Tổng quan & Mục tiêu sản phẩm

### 1.1. Mục đích và người đọc

Đặc tả yêu cầu phần mềm (SRS) này xác định phạm vi, quyền truy cập và kết quả mà người dùng phải quan sát được. Nhóm thiết kế dùng mục 2–4 để vẽ màn hình và các trạng thái lỗi. Lập trình viên và người kiểm thử dùng mục 5–7 để đối chiếu yêu cầu, dữ liệu, API và ca kiểm thử.

### 1.2. Bài toán thực tế và mục tiêu dự án

Sinh viên và người đi làm trẻ thường giữ tiền ở nhiều nơi, ghi thu chi rời rạc và khó biết mình đã chi bao nhiêu từ ngày nhận lương. Website cần giúp họ đối chiếu số dư từng ví, nhận biết khoản chuyển nội bộ và phát hiện sớm nguy cơ vượt ngân sách.

Sản phẩm là **website responsive** (tự điều chỉnh theo màn hình) dùng hằng ngày trên điện thoại và máy tính, với REST API tách riêng. Nhóm thực hiện theo Scrum, quản lý công việc trên Jira và mã nguồn bằng Git, thiết kế Figma, UML và sơ đồ dữ liệu trước khi lập trình, kiểm thử và triển khai.

### 1.3. Thuật ngữ và tài liệu tham chiếu

| Thuật ngữ | Nghĩa trong tài liệu |
|---|---|
| Ví | Sổ ghi chép tiền của người dùng. Website không thực hiện lệnh chuyển tiền tại ngân hàng. |
| MVP | Phiên bản tối thiểu có thể sử dụng. |
| Mã yêu cầu | Dấu nhận diện một lần bấm Lưu, dùng để tránh ghi sổ hai lần khi gửi lại. |
| Log | Bản ghi sự kiện giúp đối chiếu và tránh xử lý lặp. |
| Chu kỳ | Khoảng thời gian từ ngày bắt đầu do người dùng chọn đến ngay trước kỳ kế tiếp. “Tháng” trong báo cáo và ngân sách là tháng bắt đầu kỳ. |
| Webhook | Thông báo biến động tiền do nhà cung cấp gửi đến API. STK là số tài khoản ngân hàng. |
| `pending` / `confirmed` | Chờ duyệt / đã ghi sổ. Chỉ giao dịch đã ghi sổ mới làm thay đổi số dư. |
| ERD / API | Sơ đồ quan hệ dữ liệu / giao diện trao đổi dữ liệu giữa các hệ thống. |

* [02 — Use Case, ERD, luồng và API v1](02-thiet-ke-db-erd-va-api.md) mô tả thiết kế dữ liệu, API và các ví dụ để kiểm thử yêu cầu trong mục 6.
* [03 — Kế hoạch Scrum, Git và công nghệ](03-ke-hoach-scrum-jira-git-va-stack.md) quy định tiến độ, phương án PA1 và quy trình bàn giao.
* Nhóm tham khảo Money Lover, MISA Money Keeper, Firefly III và Actual Budget về cách ghi thu chi, chuyển tiền và lưu lịch sử.

---

## 2. Phạm vi dự án (Scope)

### 2.1. Giai đoạn 1 — Bản Alpha (Core MVP, chốt trước Tết ngày 31/01/2027)

| Mã | Module | Chức năng chính | Sprint |
|---|---|---|---|
| M1 | **Tài khoản, Xác thực & Hồ sơ** | Đăng ký, đăng nhập bằng email và mật khẩu (demo giới hạn khi chưa xác minh), làm mới và thu hồi phiên, đổi mật khẩu, sửa họ tên, avatar, giao diện, ngưỡng cảnh báo và ngày bắt đầu chu kỳ. | 3 |
| M2 | **Quản lý Đa Ví** | Tạo, sửa, lưu trữ và khôi phục ví tiền mặt, ngân hàng, ví điện tử và tiết kiệm. Xem tổng số dư tất cả ví. Bản demo chỉ dùng thông tin ngân hàng giả. | 3 |
| M3 | **Quản lý Danh mục 2 cấp** | Xem cây Thu/Chi mặc định. Tạo, sửa, ẩn và khôi phục danh mục riêng. | 3 |
| M4 | **Giao dịch Thu / Chi / Chuyển khoản** | Ghi, sửa, xóa, chống ghi lặp khi nhấn Lưu. Lọc theo kỳ hoặc khoảng ngày, ví, danh mục, loại, trạng thái, tìm ghi chú và phân trang. | 4 |
| M5 | **Ngân sách tháng & Cảnh báo** | Hạn mức theo danh mục cha hoặc tổng kỳ, tiến độ, ba tín hiệu cảnh báo, chuông và lịch sử thông báo. | 5 |
| M6 | **Dashboard & Báo cáo** | Bốn chỉ số theo kỳ, biểu đồ, giao dịch gần nhất và cảnh báo. Thêm lối vào hàng chờ từ Phase 2. | 5 |
| M7 | **Quản trị hệ thống (Admin)** | Thống kê tổng hợp, khóa/mở tài khoản và quản lý danh mục mặc định. | 5 |

### 2.2. Giai đoạn 2 — Hoàn thiện sau Tết (15/02 – 07/03/2027)

| Mã | Module | Chức năng chính | Sprint |
|---|---|---|---|
| M8 | **Xác thực nâng cao & OAuth** | Ưu tiên xác thực email, gửi lại mã và khôi phục mật khẩu trước đăng nhập Google (OAuth 2.0 / OpenID Connect). Áp dụng theo điều kiện bên dưới. | 6 |
| M9 | **Nhận biến động ngân hàng (Webhook)** | Nghiệm thu bằng sự kiện giả lập qua Postman. Có thể thử một nhà cung cấp (SePay hoặc Casso) trên tài khoản được phép. Không cam kết lấy đủ lịch sử. | 6 |
| M10 | **Hàng chờ “Cần duyệt” & Gợi ý danh mục** | Duyệt hoặc bỏ dòng chờ, gợi ý bằng từ khóa, cảnh báo nghi trùng, ghép cặp chuyển nội bộ có xác nhận. | 6 |
| M11 | **Nhập và xuất dữ liệu** | Dùng một mẫu cột chung cho CSV/XLSX. Kiểm tra trùng, báo lỗi từng dòng và xuất báo cáo thu chi theo kỳ. | 6 |
| M12 | **Triển khai & Vận hành** | Docker Compose, website HTTPS, hướng dẫn sử dụng, sao lưu và phục hồi PostgreSQL. | 8 |

**Mức ưu tiên và tiêu chí nghiệm thu cho nhóm ba người**

| Mức | Kết quả cần đạt |
|---|---|
| P0 — Bắt buộc | M1–M7, ghi sổ đúng, phân quyền, kiểm thử và M12. Giữ các yêu cầu bắt buộc của đề cương thực tập. |
| P1 — Luồng demo Phase 2 | Nhận webhook giả lập và nhập tệp mẫu vào cùng hàng chờ. Kiểm tra trùng, gợi ý từ khóa, duyệt, bỏ hoặc ghép hai dòng webhook đủ điều kiện. Đối chiếu số dư, ngân sách, Dashboard và tệp xuất. |
| P2 — Khi luồng chính đã ổn định | Xác thực và khôi phục qua email trong bản demo, sau đó mới xét Google. Chỉ thử kết nối thật nếu thỏa điều kiện bên dưới. AI không nằm trong tiêu chí nghiệm thu bản demo. |

**Giới hạn triển khai**

* **Demo nội bộ** dùng dữ liệu giả và tài khoản thử nghiệm được phép. M9 phải xử lý được cả sự kiện gửi lặp, lỗi và hai chiều chuyển tiền. Sprint 7 kiểm thử tổng thể. Sprint 8 nghiệm thu HTTPS, triển khai và phục hồi dữ liệu.
* **Nếu mở đăng ký đại trà**, xác thực email của M8 chuyển thành P0. **Nếu thử ngân hàng thật**, xác thực email của chủ ví và xác minh quyền sở hữu kết nối theo BR-06 đều là P0. Thiếu một trong hai thì chỉ dùng giả lập. Đăng nhập Google không thay thế xác minh kết nối ngân hàng.
* Chỉ thử một nhà cung cấp trên tài khoản đã xác minh. Tự liên kết ngân hàng thật cho nhiều người dùng thuộc phạm vi mở rộng. Việc triển khai website qua HTTPS không đồng nghĩa với mở đăng ký đại trà.

### 2.3. Backlog mở rộng (CHỈ làm khi đã vượt tiến độ & test kỹ Phase 1–2)
* Giao dịch định kỳ / nhắc hóa đơn (tiền nhà trọ, điện, nước, gói đăng ký).
* Mục tiêu tiết kiệm (Saving Goals / Heo đất) & Sổ theo dõi Vay – Nợ.
* Xác thực 2 lớp (2FA / TOTP như Google Authenticator).
* Thông báo qua Telegram Bot / Email khi vượt ngân sách hoặc có biến động số dư.
* Phân tích/nhận xét thói quen chi tiêu cuối tháng bằng `pandas` + AI API.
* Cấu hình PWA (cài web ra màn hình điện thoại như app).
* Ngày mốc và nghiệp vụ điều chỉnh số dư riêng, hoàn tiền gắn với giao dịch gốc để giảm chi.
* Chuyển một webhook thành chuyển khoản, ghép sau khi đã duyệt, tự xử lý chiều đối ứng đến trễ.
* Gợi ý danh mục bằng AI, tự liên kết ngân hàng cho nhiều người dùng, nhiều nhà cung cấp, tự nhận diện sao kê mọi ngân hàng và xuất toàn bộ dữ liệu cá nhân.

### 2.4. Ngoài phạm vi kỳ thực tập (Out of Scope)
* Ứng dụng Mobile Native riêng (Flutter / React Native) — gác sang ĐATN (dùng lại RESTful API).
* Lưu mật khẩu Internet Banking của người dùng / tích hợp Open Banking trực tiếp.
* Đa tiền tệ thời gian thực phức tạp, đầu tư chứng khoán / crypto realtime.

---

## 3. Vai trò & Phân quyền (Actors)

| Vai trò | Mô tả quyền hạn |
|---|---|
| **Người dùng** | Quản lý ví, danh mục riêng, giao dịch, ngân sách, quy tắc gợi ý, thông báo và hồ sơ của mình theo mục 4. Được dùng danh mục chung. |
| **Quản trị viên (Admin)** | Xem thống kê tổng hợp, quản lý trạng thái tài khoản và danh mục chung. Không xem giao dịch chi tiết, số dư, STK, mã xác thực hoặc nội dung webhook của người khác. |
| **Nhà cung cấp webhook** | Chỉ gọi `POST /api/v1/webhooks/bank` khi đã xác thực nguồn gửi theo BR-06. |

Khách chưa đăng nhập chỉ dùng các luồng công khai như đăng ký, đăng nhập, xác thực email và khôi phục mật khẩu. Không nhận quyền quản trị từ form đăng ký. Tạo Admin đầu tiên bằng lệnh quản trị hoặc bước khởi tạo an toàn, không dùng mật khẩu mặc định công khai.

### 3.1. Giao diện ngoài và ràng buộc triển khai

* **Giao diện người dùng** dùng React + TypeScript, Vite, Tailwind và Recharts. Các màn hình danh sách cần có trạng thái đang tải, chưa có dữ liệu và lỗi. Cảnh báo có cả màu lẫn nội dung chữ.
* **Dịch vụ** dùng Python FastAPI, tài liệu Swagger tại `/docs`, PostgreSQL qua SQLAlchemy và Alembic. Trao đổi JSON dưới `/api/v1`, ngoại lệ là tải tệp lên và tải báo cáo xuống.
* **Tích hợp** dùng Postman để giả lập webhook. Email, Google và kết nối thử với một nhà cung cấp thực hiện theo mục 2.2. Bản demo gợi ý bằng từ khóa và luôn cho chọn danh mục thủ công.

### 3.2. Quy ước truy cập và xử lý lỗi

Mã truy cập (`access_token`) dùng cho phiên đã đăng nhập. Mã làm mới (`refresh_token`) dùng để xin mã truy cập mới. API cá nhân và quản trị dùng `Authorization: Bearer <access_token>`. Làm mới phiên dùng cookie `refresh_token`. Webhook dùng API Key riêng theo tài liệu 02. Khi thử kết nối thật, kiểm tra nguồn gửi theo phương thức xác thực của nhà cung cấp. Các luồng công khai kiểm tra thông tin đăng nhập hoặc mã xác thực tương ứng.

Dùng cấu trúc lỗi `error.code`, `error.message`, `error.details` của tài liệu 02, ví dụ `VALIDATION_ERROR` cho số tiền sai. Các tiêu chí chấp nhận dùng chung bảng dưới đây, kể cả khi giao diện đã ẩn nút thao tác. Lỗi trùng và lỗi phân quyền không tiết lộ thông tin riêng của người khác.

| HTTP | Khi nào trả về |
|---|---|
| `400` | Sai định dạng, giá trị hoặc quan hệ giữa các trường. |
| `401` | Thiếu hoặc sai thông tin xác thực, phiên hết hạn hoặc bị thu hồi. |
| `403` | Tài khoản bị khóa hoặc thiếu quyền thực hiện chức năng. |
| `404` | Bản ghi không tồn tại hoặc nằm ngoài phạm vi dữ liệu được phép truy cập. |
| `409` | Trùng dữ liệu bắt buộc duy nhất hoặc xung đột trạng thái. |
| `429` | Vượt giới hạn tần suất đã cấu hình. |

---

## 4. Các quy tắc nghiệp vụ cốt lõi (Business Rules)

### BR-01 — Tiền tệ và giá trị hợp lệ

Tiền tính bằng VNĐ nguyên, lưu bằng `BIGINT`, cấm dùng `FLOAT/DOUBLE`. Số tiền giao dịch `amount > 0` và hạn mức `limit_amount > 0`. Chiều tiền do `type` quyết định. Số dư có thể bằng 0 hoặc âm. Kiểm tra cả giá trị nhập lẫn kết quả cập nhật, từ chối số lẻ hoặc tràn miền lưu trữ, không làm tròn âm thầm. Cách truyền số lớn được nêu trong tài liệu 02 mục 4.1.

Chỉ ghi tiền đã phát sinh. Từ chối ngày tương lai theo giờ Việt Nam khi nhập tay, sửa ngày hoặc nhập tệp. Webhook có thời gian bất thường phải được kiểm tra trước khi ghi sổ, giữ nguyên thời điểm gốc. Khoản được hoàn có thể ghi là Thu với danh mục Hoàn tiền. Báo cáo vẫn thể hiện cả khoản chi ban đầu và khoản thu này.

### BR-02 — Chuyển khoản nội bộ và ghép cặp webhook

Một `transfer` có hai ví thuộc cùng người dùng, `wallet_id != to_wallet_id`, cả hai bắt buộc và `category_id IS NULL`. Ghi đúng một giao dịch, trừ ví nguồn và cộng ví đích cùng số tiền trong một giao dịch cơ sở dữ liệu (ACID, cùng thành công hoặc cùng hoàn tác). Loại khỏi tổng thu, tổng chi, cơ cấu chi và ngân sách. Với `income` hoặc `expense`, `to_wallet_id` phải để trống.

Ghi chuyển khoản theo số tiền vào ví đích. Phí ngân hàng là khoản Chi riêng. Chuyển 1.000.000 ₫, phí 5.000 ₫ thì nguồn giảm 1.005.000 ₫, đích tăng 1.000.000 ₫ và tổng chi chỉ tăng 5.000 ₫.

**Phase 2 — Ghép cặp webhook (M9–M10)**

1. Tìm trong toàn bộ hàng chờ của một người dùng hai dòng `source=webhook`, cùng `pending`, khác ví, cùng `amount`, ngược chiều (`out` → `expense`, `in` → `income`). Thời điểm phát sinh tại ngân hàng của dòng đến nằm trong khoảng **±15 phút** so với dòng đi (tính cả hai biên), kể cả qua nửa đêm. Dùng thời điểm có múi giờ, không dùng thời điểm nhận webhook. Thiếu giờ thì không gợi ý.
2. Hiển thị hai ví, số tiền, thời điểm và các cặp có thể khớp. Người dùng chọn đúng một cặp và xác nhận. Không tự gộp. Nếu bỏ qua gợi ý, hai dòng vẫn có thể được duyệt riêng.
3. Máy chủ kiểm tra lại quyền trên cả hai dòng, ví, trạng thái và điều kiện ghép. Kết quả là một `transfer` đã ghi sổ theo ngày dòng đi, không còn hai dòng chờ. Cả hai bản ghi `webhook_logs` trỏ đến kết quả và giữ khóa chống trùng. Duyệt, gộp đồng thời hoặc gửi lại sự kiện chỉ được ghi sổ một lần. Nếu lỗi thì hoàn tác toàn bộ.
4. Nếu thiếu một chiều, một chiều đã được duyệt hoặc hai số tiền khác nhau, không ghép. Dòng nhập từ CSV/XLSX cũng không thuộc luồng ghép webhook.

**Đối chiếu thủ công.** Kiểm tra sổ trước. Sau khi xác định đây là chuyển tiền nội bộ, bỏ các dòng chờ tương ứng và xóa khoản Thu/Chi đã ghi nhầm nếu có theo BR-05. Chỉ nhập tay phần còn thiếu. Với ví dụ trên, nếu dòng đi đã gộp cả phí, ghi một chuyển khoản 1.000.000 ₫ và một khoản Chi 5.000 ₫ sau khi xác nhận phí. Nếu chuyển khoản đã có, không ghi lại. Giữ log và dấu chống trùng. Đối chiếu lại nếu chiều còn lại đến muộn.

### BR-03 — Số dư ví và cảnh báo âm

`opening_balance` là số tiền **trước** các giao dịch sẽ ghi, không tính vào thu nhập. Khi nhập sao kê từ đầu tháng, dùng số dư ngay trước giao dịch đầu tiên trong sao kê. Nếu dùng số dư hôm nay đã gồm các khoản đó, chúng sẽ bị tính hai lần.

Tính trên toàn bộ lịch sử đã xác nhận, kể cả giao dịch ngoài kỳ đang xem. Số dư sổ có thể khác ngân hàng khi chưa nhập đủ lịch sử hoặc còn dòng chờ.

`current_balance = opening_balance + Σ(income confirmed) - Σ(expense confirmed) - Σ(transfer đi confirmed) + Σ(transfer đến confirmed)`

* Khi tạo ví, `current_balance = opening_balance` (mặc định 0). Máy chủ tính số dư. Nếu sửa số dư ban đầu, chỉ cộng phần chênh lệch.
* Thêm, sửa, xóa, duyệt và gộp phải cập nhật nhất quán các ví liên quan và số liệu tổng hợp trong cùng giao dịch cơ sở dữ liệu. Khi sửa, đảo tác động bản cũ trước khi áp dụng bản mới. Khi xóa, chỉ đảo tác động bản cũ. Hai thao tác đồng thời không được làm mất cập nhật hay ghi sổ hai lần.
* **Cho phép số dư âm** khi chi hoặc chuyển vượt số dư, kể cả khi sửa giao dịch. Vẫn lưu và hiển thị **cảnh báo màu vàng** kèm số dư âm trên form tạo/sửa và thẻ ví. Ví dụ ví có 50.000 ₫, chi 70.000 ₫ thì lưu thành công và hiển thị −20.000 ₫.

**Chống gửi lặp khi nhập tay.** Một lần tạo Thu, Chi hoặc Chuyển khoản có một mã yêu cầu riêng của người dùng. Trong lúc lưu, giao diện khóa nút Lưu. Nếu mất phản hồi, gửi lại cùng nội dung và cùng mã chỉ nhận kết quả của lần đã lưu, kể cả khi hai yêu cầu đến đồng thời. Cùng mã nhưng khác nội dung trả `409`. Nếu lần trước đã hoàn tác thì được thử lại. Hai lần tạo độc lập dùng hai mã khác nhau, dù cùng số tiền và ngày vẫn là hai giao dịch.

### BR-04 — Ẩn ví, danh mục và bảo toàn lịch sử

Ẩn (lưu trữ) giữ nguyên dữ liệu và liên kết lịch sử. Giao dịch mới không được dùng ví ẩn làm nguồn hay đích. Không chọn danh mục ẩn hoặc con của cha đã ẩn cho giao dịch hay ngân sách mới. Khi sửa lịch sử được giữ liên kết cũ, không được đổi sang đối tượng đã ẩn khác.

**Ví.** Cho lưu trữ ví còn tiền, chặn khi còn dòng chờ (`409`). Mặc định chỉ liệt kê ví hoạt động. Có thể xem và khôi phục ví trong mục lưu trữ. Lưu trữ hay khôi phục không chuyển, cộng hoặc trừ tiền. **Tổng số dư các ví** cộng số dư hiện tại của tất cả ví cùng chủ, kể cả ví lưu trữ, độc lập với kỳ xem.

* Cho đổi tên ví, giữ nguyên các giao dịch. Khi ví đã có giao dịch, không cho đổi loại ví (`409`). Thay đổi thông tin ngân hàng hoặc khôi phục ví phải kiểm tra lại liên kết theo BR-06 trước khi nhận webhook.
* Khi tạo, đổi tên hoặc khôi phục, tên ví không được trùng với ví hoạt động khác của cùng chủ. So sánh tên sau khi bỏ khoảng trắng thừa và bỏ qua hoa thường. Nếu trùng, trả `409` và cho đổi tên trước khi khôi phục.

**Danh mục.** Chọn được cả cha và con. Cây tối đa hai cấp, cùng loại Thu hoặc Chi, không tạo vòng. Danh mục riêng chỉ dùng cha chung hoặc cha của chính chủ. Chỉ Admin quản lý danh mục chung.

* Cho đổi tên, màu, biểu tượng. Lịch sử dùng tên hiện tại, giữ nguyên số tiền và loại giao dịch. Từ chối đổi loại hoặc chuyển cha (`409`) nếu ảnh hưởng giao dịch, ngân sách, quy tắc gợi ý hoặc nhánh con. Có thể tạo danh mục mới.
* Khi tạo, đổi tên, chuyển nhánh hoặc khôi phục, so sánh tên như với ví, trong cùng loại và cùng cha (kể cả cấp gốc). Với danh mục riêng, kiểm tra các mục đang hiển thị cho chính chủ. Nếu trùng, trả `409` và cho đổi tên. Admin chỉ so với danh mục chung. Khi mục chung xuất hiện trùng tên riêng có sẵn, giữ cả hai và hiển thị nhãn “Chung” hoặc “Riêng”.
* Trước khi Admin ẩn cha chung, cảnh báo rằng các danh mục con, kể cả con riêng của người dùng, sẽ mất khỏi danh sách chọn. Không hiển thị dữ liệu cá nhân. Chỉ ẩn khi Admin xác nhận. Giữ lịch sử và ngân sách cũ.
* Ẩn cha làm cả nhánh không chọn được, giữ trạng thái từng con. Khôi phục cha không tự hiện con đã ẩn riêng. Chỉ dùng con khi cả hai đang hoạt động.

### BR-05 — Trạng thái ghi sổ

| Nguồn `source` | Khi tạo | Điều kiện ghi sổ |
|---|---|---|
| `manual` | `confirmed` | Ghi ngay khi hợp lệ. |
| `webhook` | `pending` | Khi chủ ví duyệt hoặc xác nhận ghép hai dòng webhook theo BR-02. |
| `csv` (gồm Excel) | `pending` | Khi chủ ví duyệt từng dòng. Chuyển khoản nội bộ xử lý thủ công theo BR-02. |

Khoản chờ có thể thiếu danh mục. Khi nhập tay hoặc duyệt Thu/Chi phải chọn danh mục hợp lệ, đúng loại. `suggested_category_id` chỉ là gợi ý. Khoản `pending` không tác động đến số dư, báo cáo, biểu đồ, ngân sách hay tệp xuất. Máy chủ quản lý `source`, `status` và `external_ref`.

**Giới hạn sửa và xóa**

| Trường hợp | Thao tác được phép |
|---|---|
| Nhập tay | Sửa số tiền, ví, loại, ngày, danh mục và ghi chú nếu bản mới hợp lệ theo BR-01–BR-04. |
| Thu/Chi từ webhook hoặc tệp CSV/XLSX, chờ duyệt hoặc đã ghi sổ | Chỉ sửa ghi chú và danh mục phù hợp. Giữ số tiền, chiều, ví, ngày và thời điểm gốc nếu có. |
| Chuyển khoản ghép từ webhook | Chỉ sửa ghi chú. Không đổi trực tiếp hai ví, số tiền hoặc nguồn gốc. |
| Dữ liệu sai | Bỏ dòng chờ hoặc xóa giao dịch đã ghi theo BR-03 rồi ghi lại thủ công nếu cần. Giữ log và khóa chống trùng sau khi bỏ, xóa hoặc gộp. |

**Bỏ dòng chờ và xóa giao dịch đã ghi là hai thao tác khác nhau.** Khi bỏ, máy chủ kiểm tra quyền và chỉ loại dòng còn `pending` ngay tại thời điểm xử lý. Số dư không đổi. Nếu thiết bị khác đã duyệt, trả `409`, yêu cầu tải lại và giữ nguyên khoản đã ghi. Muốn xóa khoản đã ghi, người dùng phải chủ động chọn Xóa trong lịch sử. Khi bỏ, duyệt hoặc ghép cùng một dòng đồng thời, chỉ thao tác hợp lệ đầu tiên thành công.

**Chống trùng khi nhận webhook và nhập tệp**

| Mức đối chiếu | Cách xử lý |
|---|---|
| Trùng chắc chắn | Cùng mã sự kiện đáng tin cậy, đúng phạm vi và cùng ví, hoặc nhập lại đúng tệp và dòng vào cùng ví. Chỉ nhận một lần, kể cả khi hai nguồn gửi đồng thời hoặc người dùng đã bỏ dòng cũ. Chỉ so mã khác nguồn khi có mã chung đáng tin cậy. |
| Nghi trùng | Chưa chắc chắn trùng nhưng giống ví, chiều, số tiền và ngày. So với cả dòng đang chờ lẫn giao dịch đã ghi từ mọi nguồn, bỏ qua chính dòng đang xét. Hiện khoản đối chiếu, giờ và ghi chú nếu có. Giữ dòng chờ để người dùng quyết định. |

Kiểm tra khi tiếp nhận **và ngay trước khi duyệt hoặc ghép**. Nếu có dấu hiệu nghi trùng mới hoặc khoản đối chiếu đã đổi trạng thái, dừng thao tác để người dùng xem lại. Nếu đúng là hai khoản riêng, người dùng có thể giữ cả hai. Nếu có dòng thừa, người dùng chọn bỏ. Không tự loại chỉ vì trùng ngày và tiền. Hai chiều của một chuyển khoản là hai biến động riêng. Với một khoản chuyển đã ghi, đối chiếu chiều đi ở ví nguồn và chiều đến ở ví đích.

### BR-06 — Định tuyến ngân hàng và chống trùng webhook

**Định danh ví (M2, M9).** Nhập đủ cặp ngân hàng–STK hoặc để trống cả hai. Bỏ khoảng trắng đầu/cuối, viết hoa `bank_code`, giữ `account_number` dạng chuỗi có cả số 0 đầu, bỏ khoảng trắng phân nhóm và từ chối ký tự ngoài định dạng ngân hàng. Chuỗi rỗng thành `NULL`. Áp dụng cùng cách chuẩn hóa khi tạo, sửa và tra cứu.

* **Bản demo** chỉ dùng STK giả. Không cho hai ví trong bản demo dùng chung một cặp ngân hàng–STK, kể cả ví lưu trữ. Dữ liệu giả không được giữ chỗ hay nhận sự kiện của tài khoản thật.
* **Kết nối thật** chỉ lưu cặp vào ví sau khi xác minh quyền sở hữu. STK nhập tay hoặc yêu cầu chưa xác minh không giữ chỗ, không chặn chủ thật và không cấp quyền nhận dữ liệu. Nếu xác minh thất bại, giữ ví và liên kết cũ, không nhận sự kiện từ cặp mới.
* Khi hoàn tất liên kết, cặp chuẩn hóa phải duy nhất trên toàn hệ thống, kể cả ví lưu trữ. Nếu đã có ví liên kết thì trả `409 Conflict`, không tiết lộ chủ ví hay tự chuyển quyền. Cùng STK ở hai ngân hàng khác nhau hợp lệ.

**Nhận sự kiện (M9).** Xác thực nguồn gửi. Chỉ tạo dòng chờ cho ví hoạt động khớp ngân hàng, STK và kết nối hợp lệ. Dùng kết nối giả lập trong demo. Kết nối thật yêu cầu HTTPS và xác minh theo mục 2.2. Phân biệt giờ phát sinh tại ngân hàng (`event_at`), giờ nhận (`received_at`) và ngày báo cáo (`occurred_at`, BR-09). Không lấy giờ nhận để ghép cặp.

**Chống trùng.** Mỗi biến động cần mã sự kiện ổn định (`external_ref`). Bản giả lập dùng cặp nhà cung cấp và mã sự kiện. Nếu nhà cung cấp thật chỉ bảo đảm mã duy nhất trong từng kết nối hoặc tài khoản thì thêm định danh tương ứng. Hai chiều chung mã chuyển tiền vẫn cần mã sự kiện riêng. Kiểm tra dữ liệu mẫu trước khi thử kết nối thật.

| Tình huống | Kết quả dự kiến |
|---|---|
| Sự kiện mới, hợp lệ và không thuộc diện trùng chắc chắn theo BR-05 | Cùng lưu log `processed`, một giao dịch chờ và một thông báo `webhook_pending`. Trả `200 OK`. Khi duyệt, ghép hoặc bỏ dòng, đánh dấu thông báo đã đọc và ngừng mời duyệt. |
| Không khớp ví, chưa xác minh liên kết hoặc đã nhận cùng biến động qua tệp với mã đáng tin cậy | Lưu `ignored`, trả `200 OK`, không thêm dòng chờ. Không tự nhập lại sự kiện cũ khi liên kết ví sau đó. |
| Gửi lại sự kiện `processed` hoặc `ignored`, kể cả đồng thời | Trả `200 OK`, không nhân giao dịch hoặc thông báo. Giữ dấu nhận diện kể cả khi giao dịch đã xóa hoặc ghép. |
| Lỗi tạm thời | Hoàn tác, ghi `failed` nếu có thể và trả `5xx`. Cho thử lại cùng sự kiện, chỉ xử lý thành công một lần. Không ghi đè log đã thành công. |

**Khi tài khoản bị khóa.** Kết nối vẫn hợp lệ thì chỉ nhận vào hàng chờ, không cho đăng nhập, duyệt hoặc ghi sổ. Nếu nghi bị chiếm quyền hoặc kết nối bị thu hồi, dừng nhận cho kết nối đó. Giữ dữ liệu cũ.

### BR-07 — Ngân sách và ba tín hiệu cảnh báo

Mỗi người dùng có tối đa một ngân sách cho mỗi danh mục cha loại Chi và một ngân sách tổng (`category_id IS NULL`) trong từng kỳ. Kiểm tra trùng cả khi tạo đồng thời. Cho lập trước ngân sách kỳ tương lai. Trước khi kỳ bắt đầu, số chi bằng 0 và không phát cảnh báo. `warn_percent` nhận số nguyên 1–99. Khi tạo, nếu bỏ trống thì lấy `default_warn_percent` của hồ sơ (mặc định 80). Thay mặc định không ghi đè ngân sách cũ.

* Các hạn mức độc lập. Tổng hạn mức nhóm có thể lớn hơn ngân sách tổng. Đạt hoặc vượt hạn mức vẫn cho ghi chi.
* `spent_amount` chỉ cộng `expense` đã `confirmed` theo ngày phát sinh. Ngân sách cha gồm chi trực tiếp vào cha và chi ở các con. Tổng kỳ tính mỗi giao dịch đúng một lần, kể cả khi chưa đặt ngân sách cho cha. Ví dụ chi Cà phê 40.000 ₫ và chi trực tiếp Ăn uống 60.000 ₫ làm cả ngân sách Ăn uống lẫn tổng kỳ tăng 100.000 ₫ mỗi nơi.
* `percent = 100 × spent_amount / limit_amount`. So sánh trước khi làm tròn, cho phép hiển thị trên 100%. Màu thể hiện mức chi hiện tại, `pace_warning` là tín hiệu độc lập.

| Tín hiệu | Điều kiện | Kết quả |
|---|---|---|
| `budget_warn` | `warn_percent ≤ percent < 100` | Vàng từ 80% theo mặc định. |
| `budget_exceeded` | `percent ≥ 100` | Đỏ, không phát thêm cảnh báo vàng nếu nhảy thẳng qua 100%. |
| `budget_pace` | Đã qua ít nhất 3 ngày trọn vẹn và `percent - % ngày đã qua > 20` điểm phần trăm | Cảnh báo chi nhanh. Đúng 20 điểm chưa cảnh báo. |

**Tỷ lệ ngày đã qua.** Tính tỷ lệ ngày bằng 100 × số ngày trọn vẹn đã qua / tổng số ngày thực của kỳ theo BR-09. Chỉ xét tốc độ trong kỳ hiện tại. Ví dụ đã qua 3/30 ngày, chi 30% thì không cảnh báo tốc độ, chi 31% thì có. Dưới ngưỡng vàng và chưa vượt hạn mức thì trạng thái mức chi bình thường.

**Tính lại và chống trùng.** Khi thêm, duyệt, sửa hoặc xóa giao dịch, kể cả giao dịch quá khứ, tính lại số chi, tỷ lệ và trạng thái cho **cả kỳ cũ lẫn kỳ mới**, cha cũ, cha mới và tổng của từng kỳ bị ảnh hưởng, kể cả đổi ngày, danh mục, ví, loại hay số tiền. Tính lại cả khi tạo ngân sách sau khi đã có khoản chi, thay hạn mức hoặc ngưỡng. Nếu thay đổi chu kỳ, áp dụng BR-09.

**Cảnh báo trên màn hình và thông báo trong chuông**

* Khi xem ngân sách hoặc Dashboard, tính trạng thái theo ngày hiện tại. Chỉ hiển thị cảnh báo còn đúng. Đọc dữ liệu không tạo thông báo. MVP không cần tác vụ chạy định kỳ.
* Khi thay đổi khoản chi hoặc cấu hình ngân sách, nếu đủ điều kiện thì tạo thông báo cho kỳ hiện tại. Mỗi loại chỉ phát một lần theo người dùng, phạm vi (tổng hoặc ID cha) và nhãn tháng/năm. Xóa rồi tạo lại ngân sách cùng phạm vi trong kỳ không phát lại loại đã gửi. Giữ lịch sử thông báo. Xóa ngân sách không xóa giao dịch.
* Ví dụ chi 50% hạn mức vào ngày đầu của kỳ 30 ngày rồi không phát sinh thao tác nào. Đầu ngày thứ tư, Dashboard hiện cảnh báo chi nhanh vì đã qua 3 ngày. Chỉ mở trang thì chuông chưa có thông báo tốc độ mới.

### BR-08 — Liên kết Google an toàn

Máy chủ xác minh `id_token` với Google và nhận diện bằng `sub` (mã người dùng ổn định của Google). Không tin riêng email do giao diện gửi. Không chuyển danh tính đã gắn với tài khoản khác.

Chỉ liên kết với tài khoản hiện có khi Google xác nhận `email_verified = true` và người dùng chứng minh quyền sở hữu tài khoản cục bộ. Email trùng, đặc biệt email chưa xác thực, không đủ để tự gộp. Tài khoản Google mới phải xác thực lại với Google trước khi hoàn tất tạo tài khoản. Nếu chưa có mật khẩu, hiển thị **“Đặt mật khẩu”** thay cho **“Đổi mật khẩu”** và yêu cầu xác thực lại khi đặt lần đầu.

### BR-09 — Chu kỳ tài chính linh hoạt

`cycle_start_day` là số nguyên từ 1 đến 28, mặc định 1. Kỳ bắt đầu lúc 00 giờ ngày đã chọn trong tháng và kết thúc ngay trước 00 giờ cùng ngày tháng kế tiếp. API trả `cycle_start` và `cycle_end` là ngày đầu và ngày cuối **đều được tính**. Ví dụ ngày bắt đầu 25 thì kỳ 12/2026 gồm 25/12/2026–24/01/2027. Ngày 25/01 thuộc kỳ 01/2027.

Dùng giờ Việt Nam (`Asia/Ho_Chi_Minh`) và ngày `occurred_at` cho mọi màn hình, tệp xuất và ngân sách. Khi đổi ngày bắt đầu, báo trước rằng toàn bộ lịch sử sẽ được phân kỳ lại. Sau xác nhận, giữ hạn mức theo nhãn tháng/năm, tính lại báo cáo và cảnh báo các kỳ liên quan, không đổi ngày giao dịch hay số dư ví.

**Ví dụ.** Khoản chi ngày 10/01/2027 thuộc kỳ 01/2027 khi ngày bắt đầu là 1. Đổi sang ngày 25 thì khoản này thuộc kỳ 12/2026. Số chi kỳ tháng 1 giảm, kỳ tháng 12 tăng cùng số tiền. Ví không bị trừ lần nữa.

---

## 5. Yêu cầu Phi chức năng (Non-Functional Requirements)

### 5.1. Bảo mật và quyền riêng tư

* Bỏ khoảng trắng hai đầu email, kiểm tra đúng định dạng và dùng cùng quy tắc chữ thường khi đăng ký, đăng nhập, đối chiếu và khôi phục. Họ tên sau khi bỏ khoảng trắng thừa phải có nội dung. Không dùng email chưa xác thực làm bằng chứng sở hữu tài khoản hay dữ liệu ngân hàng.
* Mật khẩu tối thiểu 8 ký tự, tối đa theo giới hạn thư viện băm được chọn. Không tự cắt, đổi ký tự hoặc áp đặt nhóm ký tự. Chỉ lưu bản băm bằng `bcrypt` hoặc `argon2`, không lưu mật khẩu gốc.
* Giới hạn tần suất đăng nhập, gửi và gửi lại mã xác thực email, yêu cầu đặt lại mật khẩu và nhận webhook theo từng luồng. Không ghi mật khẩu, mã xác thực hoặc khóa bí mật vào nhật ký.
* Mã truy cập (JWT) có hạn 15 phút. Mã làm mới có hạn 7 ngày, lưu trong cookie `HttpOnly; Secure; SameSite=Lax`. Máy chủ chỉ lưu bản băm `refresh_token_hash`. Kiểm tra nguồn yêu cầu dùng cookie để chống giả mạo yêu cầu (CSRF).
* Gắn access token với phiên. Kiểm tra `is_active`, `expires_at` và `revoked_at` ở mỗi yêu cầu cần đăng nhập. Khi đặt, đổi, đặt lại mật khẩu hoặc khóa tài khoản, thu hồi mọi phiên cũ. Vô hiệu hóa cả mã đặt lại mật khẩu còn hiệu lực sau khi mật khẩu thay đổi. Mở khóa không khôi phục phiên đã thu hồi.
* Kiểm tra **mọi đầu vào** tại máy chủ, gồm tham số URL, nội dung JSON, tệp và webhook. Chỉ nhận các trường cho phép. Dùng truy vấn có tham số qua ORM để chống chèn lệnh SQL. Mã hóa nội dung khi hiển thị, kiểm tra URL và áp dụng chính sách bảo mật nội dung (CSP) để tránh chạy mã lạ (XSS).
* Chống truy cập trái phép bằng cách thay ID (IDOR). Ràng buộc `user_id = current_user.id` cho dữ liệu riêng, kể cả từng ID tham chiếu, bộ lọc, kết quả tổng hợp và tệp xuất. Chỉ cho đọc thêm danh mục mặc định. Kiểm tra vai trò tại API quản trị. Admin không được xem chi tiết giao dịch riêng tư của người khác.
* Tách dữ liệu demo khỏi dữ liệu cá nhân thật. Không đưa `.env`, khóa bí mật, token, bản sao lưu hay nội dung webhook gốc (`raw_payload`) lên Git. Hạn chế quyền đọc dữ liệu gốc và bản sao lưu. Không ghi nguyên STK, token hoặc nội dung chuyển khoản vào nhật ký ứng dụng. Nếu mở rộng sang AI, chỉ gửi phần mô tả đã loại thông tin nhận dạng đến AI, bỏ qua AI nếu không thể lọc an toàn.

### 5.2. Hiệu suất và trải nghiệm

* Tên ví và danh mục phải có nội dung, tối đa 100 ký tự. Ghi chú tối đa 1.000 ký tự. Mỗi tệp nhập tối đa 5 MB và 5.000 dòng dữ liệu.
* Danh sách giao dịch mặc định 20 dòng mỗi trang, cho chọn từ 1 đến 100. Tính tổng trên toàn bộ kết quả sau lọc trước khi phân trang, chỉ cộng Thu/Chi đã ghi sổ.
* **Mục tiêu kiểm thử đề xuất** với 10.000 giao dịch của một người dùng, API danh sách dưới 1 giây và tổng hợp Dashboard dưới 2 giây. Đo nhiều lần, ghi cấu hình môi trường và kết quả từng lần. Đây là mục tiêu tham khảo, chưa có kết quả đo.
* Kiểm thử ở chiều rộng khoảng 375 px, 768 px và từ 1280 px. Người dùng phải đọc được số tiền, cảnh báo và thao tác được với form, bộ lọc, nút duyệt ở cả ba kích thước.

### 5.3. Khả năng bảo trì, toàn vẹn và sao lưu

* Tách lớp Router → Service → Repository/Model để dùng chung quy tắc ghi sổ và tính kỳ. Kiểm thử tình huống hai yêu cầu đồng thời và lỗi giữa chừng, đối chiếu số dư sau thử nghiệm với BR-03.
* Trước Sprint 8, thử chạy PostgreSQL, kiểm tra cấu hình, cập nhật cấu trúc dữ liệu (migration) và thử một yêu cầu từ giao diện đến máy chủ. Mốc nghiệm thu vẫn ở mục 6.3.
* Dùng `pg_dump -Fc` để sao lưu PostgreSQL và `pg_restore` để khôi phục vào cơ sở dữ liệu thử riêng. Ghi lại cách chạy và kết quả đối chiếu theo M12.

---

## 6. User Story & Tiêu chí chấp nhận (Acceptance Criteria — AC)

Mỗi câu chuyện mô tả một nhu cầu. Dòng ✅ nêu kết quả phải đạt. Dòng ❌ nêu lỗi hoặc tình huống biên cần thử. Áp dụng mục 3.2 và 5.1 cho mọi API. Thao tác bị từ chối phải giữ nguyên dữ liệu nghiệp vụ. Các tiêu chí có điều kiện ở Phase 2 áp dụng theo mục 2.2.

### 6.1. Phase 1 — M1 đến M7

#### M1 — Tài khoản, xác thực và hồ sơ

**US-M1-01 — Đăng ký, đăng nhập và làm mới phiên**

*Là **khách**, tôi muốn **tạo tài khoản và duy trì phiên đăng nhập**, để **truy cập sổ cá nhân trên thiết bị của mình**.*

- ✅ Trường hợp đúng (Happy Path) — Họ tên, email và mật khẩu hợp lệ theo mục 5.1 tạo tài khoản `user`. Phase 1 cho phép demo giới hạn khi email chưa xác minh. Đăng nhập trả `access_token` và đặt cookie `refresh_token`. Khi access token hết hạn, cookie của phiên còn hiệu lực lấy được access token mới.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Email sai định dạng, tên trống, mật khẩu 7 ký tự hoặc tự gán `role` trả `400`. Email trùng sau chuẩn hóa trả `409`. Sai mật khẩu hoặc cookie hết hạn, bị thu hồi trả `401`. Tài khoản khóa áp dụng US-M7-02.

**US-M1-02 — Quản lý thiết bị**

*Là **người dùng**, tôi muốn **xem phiên và đăng xuất một hoặc tất cả thiết bị**, để **ngăn thiết bị không còn sử dụng truy cập dữ liệu**.*

- ✅ Trường hợp đúng (Happy Path) — Danh sách hiển thị thiết bị của tôi. Đăng xuất hiện tại xóa cookie và thu hồi phiên đó. Thu hồi từ xa chỉ kết thúc phiên được chọn. Đăng xuất tất cả kết thúc cả phiên hiện tại.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — ID phiên của người khác trả `404`. Mã truy cập hết 15 phút hoặc mã làm mới hết 7 ngày trả `401` khi sử dụng. Thu hồi từ xa khiến cả hai mã của phiên đó mất hiệu lực ngay.

**US-M1-03 — Đổi hoặc đặt mật khẩu**

*Là **người dùng**, tôi muốn **thiết lập mật khẩu cho tài khoản của mình**, để **kiểm soát cách đăng nhập**.*

- ✅ Trường hợp đúng (Happy Path) — Có mật khẩu thì nhập đúng mật khẩu hiện tại để đổi. Nếu hỗ trợ đăng nhập Google, tài khoản thuần Google xác thực lại với Google để “Đặt mật khẩu” lần đầu theo BR-08. Thành công thu hồi tất cả phiên cũ và yêu cầu đăng nhập lại.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Sai mật khẩu hiện tại hoặc không xác thực lại được trả `401`. Khi đổi mật khẩu đã có, bắt buộc nhập mật khẩu cũ. Mật khẩu mới sai quy định mục 5.1 trả `400`.

**US-M1-04 — Cập nhật hồ sơ**

*Là **người dùng**, tôi muốn **sửa hồ sơ và tùy chọn tài chính**, để **xem báo cáo theo lịch nhận lương của mình**.*

- ✅ Trường hợp đúng (Happy Path) — Lưu và đọc lại được `full_name`, `avatar_url`, `theme` (`light` hoặc `dark`), `default_warn_percent` và `cycle_start_day`. Chấp nhận ngày 1 và 28. Khi đổi ngày bắt đầu từ 1 sang 25, khoản chi 10/01 chuyển kỳ theo BR-09 mà số dư ví không đổi.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Tên chỉ có khoảng trắng, ngày 0 hoặc 29, ngưỡng ngoài miền BR-07, giao diện lạ, URL không an toàn hay yêu cầu sửa `role`, `is_active` trả `400`.

#### M2 — Quản lý đa ví

**US-M2-01 — Tạo ví**

*Là **người dùng**, tôi muốn **khai báo ví và số dư ban đầu**, để **bắt đầu ghi chép từ số tiền thực có**.*

- ✅ Trường hợp đúng (Happy Path) — Cho tạo nhiều ví cùng loại trong bốn loại `cash`, `bank`, `ewallet`, `savings`. Form giải thích số dư ban đầu theo BR-03, mặc định 0. Có thể bỏ trống cặp ngân hàng–STK hoặc dùng cùng STK ở hai ngân hàng khác nhau.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Tên trống hoặc quá dài, loại ví lạ, số dư lẻ hoặc thiếu một trường ngân hàng trả `400`. Trong demo, cặp `vcb` và `001 234` trùng `VCB` và `001234` trả `409`, kể cả khác chủ. Tên “Tiền mặt” trùng “ tiền MẶT ” trong cùng danh sách ví hoạt động trả `409`.

**US-M2-02 — Sửa, lưu trữ và khôi phục ví**

*Là **chủ ví**, tôi muốn **sửa, lưu trữ hoặc khôi phục ví**, để **giữ lịch sử và tránh chọn nhầm**.*

- ✅ Trường hợp đúng (Happy Path) — Đổi tên không đổi số dư. Tăng số dư ban đầu 50.000 ₫ thì số dư hiện tại tăng đúng 50.000 ₫. Lưu trữ ví còn 3 triệu, mở danh sách lưu trữ rồi khôi phục vẫn còn 3 triệu nếu không có thay đổi khác. Kiểm tra lại liên kết theo BR-04.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Ví ngoài quyền trả `404`, tự đặt `current_balance` trả `400`. Trả `409` nếu đổi loại ví đã có giao dịch, dùng cặp đã liên kết, ẩn ví còn dòng chờ hoặc khôi phục ví trùng tên. Đổi sang tên chưa dùng rồi khôi phục được.

**US-M2-03 — Đối chiếu số dư**

*Là **người dùng**, tôi muốn **xem các ví và nhận biết ví âm**, để **phát hiện khoản thu có thể đã quên nhập**.*

- ✅ Trường hợp đúng (Happy Path) — Nếu có 2 triệu trong ví hoạt động và 3 triệu trong ví lưu trữ, danh sách mặc định chỉ hiện ví hoạt động, tổng vẫn là 5 triệu và ghi rõ phần lưu trữ. Ví âm có cảnh báo vàng theo BR-03, hết âm thì bỏ cảnh báo.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Không hiển thị ví người khác, không làm tròn số âm về 0 và không cộng khoản đang chờ. Chưa đăng nhập trả `401`.

#### M3 — Danh mục hai cấp

**US-M3-01 — Xem cây danh mục**

*Là **người dùng**, tôi muốn **lọc cây theo Thu hoặc Chi**, để **chọn nhanh danh mục phù hợp**.*

- ✅ Trường hợp đúng (Happy Path) — Lọc `type=expense` thấy cha Ăn uống và con Cà phê, gồm danh mục chung và riêng của tôi. Có thể chọn trực tiếp cha.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Loại không hợp lệ trả `400`. Không lẫn danh mục Thu, nhánh đã ẩn hoặc danh mục riêng của người khác.

**US-M3-02 — Tạo và sửa danh mục riêng**

*Là **người dùng**, tôi muốn **thêm và chỉnh danh mục của mình**, để **phân loại theo thói quen chi tiêu**.*

- ✅ Trường hợp đúng (Happy Path) — Lưu được tên, biểu tượng, màu và cha hợp lệ. Sau đổi tên, lịch sử hiện tên mới, số tiền và loại giữ nguyên. Hai nhánh khác nhau được dùng cùng tên.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Tên sai giới hạn, cấp ba, vòng lặp hoặc ghép khác loại trả `400`. Cha riêng của người khác trả `404`. Trùng tên sau chuẩn hóa hoặc đổi nhánh làm sai liên kết theo BR-04 trả `409`.

**US-M3-03 — Ẩn và khôi phục danh mục**

*Là **người dùng**, tôi muốn **ẩn hoặc khôi phục danh mục riêng**, để **rút gọn danh sách mà vẫn tra cứu được giao dịch cũ**.*

- ✅ Trường hợp đúng (Happy Path) — Ẩn cha thì cả nhánh biến mất khỏi danh sách chọn. Khi khôi phục cha, con đã ẩn riêng vẫn ẩn. Chi cũ và ngân sách cũ giữ nguyên. Nếu tên đã được dùng trong cùng nhánh, đổi tên mục riêng bị ẩn rồi khôi phục được.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Sửa hoặc ẩn danh mục hệ thống qua API cá nhân trả `403`. Ghi mới vào con có cha ẩn trả `400`. Khôi phục mục riêng bị trùng tên theo BR-04 trả `409` và giữ trạng thái ẩn.

#### M4 — Giao dịch Thu, Chi và Chuyển khoản

**US-M4-01 — Ghi Thu hoặc Chi**

*Là **người dùng**, tôi muốn **nhập số tiền, ví, danh mục, ngày và ghi chú**, để **cập nhật số dư ngay khi phát sinh**.*

- ✅ Trường hợp đúng (Happy Path) — Giao dịch `manual` được `confirmed` ngay. Thu cộng, Chi trừ và cập nhật ngân sách đúng kỳ. Chi vượt số dư vẫn lưu và cảnh báo vàng. Khi Lưu đang xử lý, nút bị khóa. Gửi lại cùng yêu cầu chi 100.000 ₫ chỉ trừ một lần. Hai lần tạo riêng vẫn trừ đủ 200.000 ₫.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Dùng lại mã yêu cầu với số tiền khác trả `409`. Số tiền không dương hoặc lẻ, ngày tương lai, ghi chú quá dài, danh mục ẩn hoặc sai loại, ví ẩn hoặc có ví đích trả `400`. Tham chiếu dữ liệu riêng của người khác trả `404`.

**US-M4-02 — Chuyển giữa hai ví**

*Là **người dùng**, tôi muốn **ghi một lần chuyển tiền nội bộ**, để **đối chiếu cả hai ví mà không làm tăng thu chi**.*

- ✅ Trường hợp đúng (Happy Path) — Chuyển 1.000.000 ₫ từ A có 980.000 ₫ sang B có 0 ₫. Dù gửi lại cùng yêu cầu, A còn −20.000 ₫ kèm cảnh báo vàng, B có 1.000.000 ₫. Chỉ có một `transfer`, tổng thu chi và ngân sách không đổi. Ghi phí riêng theo BR-02.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Thiếu ví đích, trùng ví hoặc có danh mục trả `400`, ví khác chủ trả `404`. Giả lập lỗi sau khi trừ ví A phải hoàn tác cả hai ví và bản ghi.

**US-M4-03 — Sửa hoặc xóa giao dịch**

*Là **chủ giao dịch**, tôi muốn **sửa sai hoặc loại bỏ một lần ghi nhầm**, để **đối chiếu lại số dư và ngân sách lịch sử**.*

- ✅ Trường hợp đúng (Happy Path) — Đổi khoản chi nhập tay 50.000 ₫ kỳ trước ở A thành 70.000 ₫ kỳ này ở B thì hoàn A 50.000 ₫, trừ B 70.000 ₫ và tính lại hai kỳ. Xóa khoản vừa sửa hoàn B 70.000 ₫. Sửa số tiền chuyển thủ công hoặc xóa chuyển khoản phải đảo đủ hai chiều cũ. Đổi danh mục khoản chi đã duyệt từ tệp chỉ cập nhật phân loại và ngân sách liên quan.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — ID ngoài quyền trả `404`. Xóa lặp không đảo tiền lần hai. Tự sửa trạng thái, đổi số tiền, ví, ngày hoặc chiều của webhook hay tệp dù đã duyệt hay chưa, hoặc sửa ví của chuyển khoản đã ghép, đều trả `400` theo BR-05.

**US-M4-04 — Tìm và lọc lịch sử**

*Là **người dùng**, tôi muốn **kết hợp bộ lọc, tìm ghi chú và phân trang**, để **tìm lại giao dịch và đối chiếu tổng tiền**.*

- ✅ Trường hợp đúng (Happy Path) — Lọc theo kỳ hoặc khoảng ngày, ví, danh mục, loại, trạng thái và ghi chú (`q`). Lọc ví lấy cả hai chiều, mỗi chuyển khoản một lần. Chọn danh mục cha thì lấy cả giao dịch gán trực tiếp vào cha và giao dịch thuộc các con. Lọc con chỉ lấy con đó. Sắp ngày mới trước, dùng ID khi trùng ngày. Với 21 khoản chi 10.000 ₫, hai trang đều hiện tổng 210.000 ₫. `pending_count` đếm dòng chờ khớp bộ lọc trên mọi trang.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Trang nhỏ hơn 1, `limit` ngoài 1–100, ngày đầu sau ngày cuối hoặc trộn khoảng ngày với bộ chọn kỳ trả `400`. Không có kết quả trả danh sách rỗng. Đổi trang không làm đổi tổng.

#### M5 — Ngân sách và cảnh báo

**US-M5-01 — Thiết lập hạn mức**

*Là **người dùng**, tôi muốn **tạo, sửa và xóa ngân sách theo kỳ**, để **giới hạn chi toàn kỳ hoặc một nhóm chi**.*

- ✅ Trường hợp đúng (Happy Path) — Tạo được ngân sách tổng và ngân sách cha cùng kỳ, kể cả khi tổng hạn mức nhóm lớn hơn hạn mức toàn kỳ. Lập trước ngân sách kỳ sau thì số chi bằng 0 và chưa có cảnh báo. Sửa hạn mức tính lại tiến độ. Xóa hạn mức giữ giao dịch và lịch sử thông báo.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Tạo ngân sách với hạn mức không dương, tháng 13, danh mục con, Thu hoặc đã ẩn trả `400`. Tạo trùng ngân sách cha hoặc tổng trả `409`, sửa ngân sách người khác trả `404`.

**US-M5-02 — Theo dõi tiến độ và tốc độ**

*Là **người dùng**, tôi muốn **xem chi cộng dồn và ba tín hiệu**, để **điều chỉnh chi trước khi hết tiền**.*

- ✅ Trường hợp đúng (Happy Path) — Trả `spent_amount`, `percent`, `status`, `pace_warning` theo BR-07. Với hạn mức 1.000.000 ₫ và ngưỡng mặc định, chi con 800.000 ₫ làm cha đạt vàng, thêm 200.000 ₫ trực tiếp vào cha vẫn lưu thành công và chuyển đỏ. Tổng kỳ chỉ tăng 1.000.000 ₫.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Chưa đủ 3 ngày hoặc chênh đúng 20 điểm thì chưa cảnh báo tốc độ. Qua 3/30 ngày với mức chi 31% thì có cảnh báo. Xóa khoản 200.000 ₫ trả về vàng, không gửi trùng. Không tính `pending` hoặc `transfer`.

**US-M5-03 — Đọc thông báo**

*Là **người dùng**, tôi muốn **xem chuông và đánh dấu đã đọc**, để **theo dõi những cảnh báo còn bỏ sót**.*

- ✅ Trường hợp đúng (Happy Path) — Lọc `unread_only`, đọc từng mục hoặc tất cả cập nhật `is_read` và số chưa đọc. Đọc lại một mục không làm giảm bộ đếm lần nữa.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Thông báo người khác trả `404`. Đọc tất cả chỉ tác động đến tài khoản hiện tại. Mở Dashboard vào ngày thứ tư theo ví dụ BR-07 có thể thấy cảnh báo tốc độ mà chuông chưa có thông báo mới. Xóa và tạo lại ngân sách cùng phạm vi, cùng kỳ không gửi lại loại cảnh báo đã phát.

#### M6 — Dashboard và báo cáo

**US-M6-01 — Xem bốn chỉ số tổng quan**

*Là **người dùng**, tôi muốn **xem Tổng thu, Tổng chi, Chênh lệch thu chi và % Ngân sách**, để **biết kết quả thu chi trong kỳ**.*

- ✅ Trường hợp đúng (Happy Path) — Giữ bốn thẻ theo kỳ. Chênh lệch thu chi (`net_balance`) = tổng thu trừ tổng chi. Có sẵn 10 triệu, thu 5 triệu, chi 2 triệu và hạn mức tổng 4 triệu thì chênh lệch là 3 triệu, đã dùng 50%. Tổng số dư hiện tại ở mục Ví là 13 triệu nếu không có biến động khác.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Đổi kỳ không đổi tổng số dư các ví. Không tính `transfer`, `pending` và số dư ban đầu vào thu chi. Kỳ trống có thu, chi và chênh lệch bằng 0. Thiếu ngân sách tổng thì `budget_used_percent = null`, hiện “Chưa đặt ngân sách tổng” thay vì 0%.

**US-M6-02 — Xem biểu đồ**

*Là **người dùng**, tôi muốn **so sánh thu chi 12 tháng và cơ cấu chi theo danh mục**, để **nhận ra nhóm chi lớn**.*

- ✅ Trường hợp đúng (Happy Path) — Biểu đồ cột gồm 12 kỳ bắt đầu trong năm chọn. Biểu đồ tròn gom theo cha, tính con một lần. Tổng lát cắt bằng tổng chi đã xác nhận của kỳ, kể cả danh mục đã ẩn.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Kỳ trống có cột bằng 0 và thông báo chưa có khoản chi thay cho biểu đồ tròn. Không lẫn dữ liệu người khác, giao dịch chuyển hoặc chờ duyệt.

**US-M6-03 — Xem hoạt động gần nhất**

*Là **người dùng**, tôi muốn **xem các giao dịch mới và cảnh báo nổi bật**, để **kiểm tra thay đổi vừa ghi nhận**.*

- ✅ Trường hợp đúng (Happy Path) — Hiện giao dịch đã ghi của kỳ, có nhãn riêng cho chuyển khoản. Danh sách, thẻ và cảnh báo cập nhật sau khi sửa. Từ Phase 2, “Cần duyệt (tất cả các kỳ)” đếm toàn bộ dòng chờ của tôi, mở hàng chờ và ghi rõ chưa tính vào số dư hoặc báo cáo.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Không dùng thông báo lịch sử đã hết điều kiện làm cảnh báo hiện tại. Hết phiên trả `401` và không tiếp tục hiển thị dữ liệu của phiên cũ.

#### M7 — Quản trị hệ thống

**US-M7-01 — Xem thống kê chung**

*Là **quản trị viên**, tôi muốn **xem số người dùng, ví và giao dịch**, để **theo dõi quy mô sử dụng**.*

- ✅ Trường hợp đúng (Happy Path) — Trả số người dùng, số ví và số giao dịch toàn hệ thống. Tách số đã ghi sổ và số chờ duyệt. Một chuyển khoản đã ghép tính là một giao dịch đã ghi sổ. Danh sách tài khoản chỉ hiện thông tin cần cho quản trị trạng thái.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Người dùng thường gọi API quản trị nhận `403`. Kết quả không chứa ghi chú, số dư, STK, token, nội dung webhook hay giao dịch chi tiết. Admin dùng API cá nhân với ID của người khác nhận `404`.

**US-M7-02 — Khóa và mở tài khoản**

*Là **quản trị viên**, tôi muốn **đổi trạng thái người dùng**, để **ngăn truy cập khi tài khoản có vấn đề**.*

- ✅ Trường hợp đúng (Happy Path) — Khóa đặt `is_active=false` và thu hồi mọi phiên. Mở lại cho phép đăng nhập mới. Dữ liệu tài chính giữ nguyên. Sự kiện đến trong thời gian khóa xử lý theo BR-06.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Chặn tự khóa và khóa Admin hoạt động cuối cùng (`409`). Tài khoản bị khóa không thể đăng nhập kể cả bằng Google hoặc tự mở khóa (`403`). Mã truy cập và làm mới đã thu hồi trả `401`, kể cả sau khi mở khóa.

**US-M7-03 — Quản lý danh mục chung**

*Là **quản trị viên**, tôi muốn **thêm, sửa, ẩn hoặc khôi phục danh mục mặc định**, để **duy trì cây phân loại dùng chung**.*

- ✅ Trường hợp đúng (Happy Path) — Tạo, sửa, ẩn và khôi phục theo BR-04. Nếu trùng tên riêng, giữ hai mục với nhãn riêng biệt. Trước khi ẩn cha chung, Admin thấy cảnh báo về tác động lên mục con riêng. Bấm Hủy giữ nguyên cả nhánh.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Không cho sửa danh mục riêng qua API quản trị (`404`). Cây sai cấp trả `400`, thay đổi làm sai lịch sử hoặc ngân sách trả `409`.

### 6.2. Phase 2 — M8 đến M11

#### M8 — Xác thực nâng cao (theo điều kiện triển khai ở mục 2.2)

**US-M8-01 — Xác thực email và khôi phục mật khẩu**

*Là **chủ tài khoản**, tôi muốn **dùng liên kết hoặc mã một lần**, để **xác minh email hoặc lấy lại quyền truy cập**.*

- ✅ Trường hợp đúng (Happy Path) — Gửi mã khi đăng ký và cho tài khoản cũ lẫn mới yêu cầu gửi lại. Mã xác thực email (`verify_email`) và mã đặt lại mật khẩu (`reset_password`) chỉ lưu bản băm, dùng một lần trong 15 phút. Mỗi tài khoản chỉ có mã mới nhất còn hiệu lực cho từng mục đích. Đánh dấu đã dùng cùng lúc xác minh email hoặc đặt lại mật khẩu. Đặt lại thành công thu hồi phiên cũ.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Mã đã được thay thế, hết hạn, sai mục đích hoặc đã dùng trả `400`. Hai lần dùng đồng thời chỉ một lần thành công. Gửi quá giới hạn trả `429`. Quên mật khẩu trả phản hồi giống nhau dù email có tồn tại hay không.

**US-M8-02 — Đăng nhập Google**

*Là **người dùng**, tôi muốn **dùng Google để đăng nhập**, để **truy cập đúng hồ sơ hiện có**.*

- ✅ Trường hợp đúng (Happy Path) — Đăng nhập đúng danh tính theo BR-08. Tạo tài khoản Google mới sau khi xác thực lại hoặc liên kết đúng tài khoản cũ đã chứng minh quyền sở hữu.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Token sai trả `401`. Không liên kết khi thiếu xác minh của Google hoặc chỉ trùng email với tài khoản cũ. Xung đột danh tính trả `409`, không ghi đè liên kết.

#### M9 — Webhook ngân hàng (nghiệm thu bằng Postman)

**US-M9-01 — Nhận biến động có xác thực**

*Là **nhà cung cấp webhook**, tôi muốn **gửi biến động tiền vào hoặc ra**, để **đưa đúng khoản vào hàng chờ của chủ ví**.*

- ✅ Trường hợp đúng (Happy Path) — Dùng Postman gửi biến động giả lập theo BR-06. Tạo một dòng chờ và một thông báo. Gửi lặp đồng thời trả `200 OK` và không ghi thêm. Khi tài khoản bị khóa thông thường chỉ nhận vào hàng chờ. Thử lại sau lỗi tạm thời chỉ có một kết quả thành công. Hai chiều có cùng mã chuyển tiền nhưng khác mã sự kiện vẫn tạo đủ hai dòng chờ.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Sai khóa trả `401`, thiếu mã tham chiếu trả `400`. Ví ẩn hoặc kết nối chưa xác minh thì bỏ qua, gửi lại sau liên kết vẫn không tạo dòng. Khi thử kết nối thật, A nhập STK của B nhưng chưa xác minh thì A không giữ chỗ, B vẫn liên kết được sau xác minh. Thu hồi kết nối thì ngừng nhận dữ liệu.

#### M10 — Hàng chờ và gợi ý

**US-M10-01 — Quản lý từ khóa và duyệt giao dịch**

*Là **chủ ví**, tôi muốn **đặt quy tắc từ khóa và kiểm tra các dòng chờ**, để **ghi sổ đúng danh mục và tránh ghi trùng**.*

- ✅ Trường hợp đúng (Happy Path) — Xem, thêm và xóa quy tắc từ khóa của mình. Dùng luật khớp có ưu tiên cao nhất trong các luật đang bật. Chỉ gợi ý danh mục chung hoặc riêng còn hoạt động, đúng loại. Ví dụ “TIEN DIEN” gợi ý Điện nước. Luật đồng hạng khác danh mục thì cho chọn tay. Không có gợi ý vẫn duyệt thủ công. Duyệt một lần cập nhật số dư, ngân sách và báo cáo. Bỏ dòng chờ không đổi số dư.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Duyệt thiếu danh mục, sai loại hoặc đã ẩn trả `400`, ID ngoài quyền trả `404`. Xóa quy tắc của người khác trả `404`, quy tắc đã xóa không còn được áp dụng cho dòng mới. Duyệt lặp trả `409`. Nếu máy tính đã duyệt, điện thoại bấm Bỏ trên màn hình cũ phải nhận `409` và tải lại. Khoản đã ghi và số dư không bị đảo.

**Ca đối chiếu giữa hai nguồn (US-M10-01 và US-M11-01).** Webhook và tệp cùng báo chi tiền điện 500.000 ₫ ở một ví trong cùng ngày. Nếu có chung mã sự kiện đáng tin cậy thì chỉ nhận một lần. Nếu chưa đủ bằng chứng, hiển thị hai dòng chờ kèm cảnh báo. Sau khi duyệt một dòng, thử duyệt dòng kia từ trang chưa tải lại. Hệ thống phải đối chiếu lại với khoản vừa ghi, cho người dùng bỏ dòng thừa hoặc xác nhận đây là khoản riêng. Bỏ dòng thừa thì ví chỉ giảm 500.000 ₫.

**US-M10-02 — Ghép hai biến động thành một chuyển khoản**

*Là **chủ hai ví**, tôi muốn **kiểm tra và xác nhận cặp tiền đi và đến**, để **tránh ghi sai thành một khoản chi và một khoản thu**.*

- ✅ Trường hợp đúng (Happy Path) — Cặp đủ điều kiện BR-02 lúc 23 giờ 55 và 00 giờ 10 hôm sau vẫn được gợi ý. Nếu có nhiều cặp, chỉ gộp cặp được chọn. Còn một chuyển khoản đã ghi sổ, mỗi ví thay đổi một lần. Hai log trỏ cùng kết quả. Phát lại mỗi webhook đều trả `200 OK` và không tạo dòng mới.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Thiếu một chiều thì không gợi ý. Lệch 15 phút 1 giây, thiếu giờ, cùng chiều, cùng ví, khác tiền hoặc sai nguồn trả `400`. Nếu nguồn bị trừ 1.005.000 ₫ và đích nhận 1.000.000 ₫, xử lý phí theo BR-02. ID ngoài quyền trả `404`. Gộp lặp hoặc gộp dòng đã duyệt trả `409`. Duyệt và gộp đồng thời chỉ một thao tác thành công.

#### M11 — Nhập và xuất dữ liệu

**US-M11-01 — Nhập sao kê**

*Là **chủ ví**, tôi muốn **nhập tệp CSV hoặc Excel vào ví đã chọn**, để **giảm nhập tay và kiểm tra từng khoản**.*

- ✅ Trường hợp đúng (Happy Path) — Chọn ví hoạt động và dùng mẫu CSV/XLSX của website. Mỗi dòng gồm ngày, loại Thu/Chi, số tiền nguyên dương, ghi chú và mã giao dịch nếu có. Dòng hợp lệ, kể cả dòng nghi trùng, vào hàng chờ (`source=csv`, `status=pending`). Bỏ qua dòng trùng chắc chắn. Báo số dòng nhận, bỏ qua, lỗi cùng vị trí và lý do. Chỉ cho sửa ghi chú và danh mục theo BR-05. Chuyển khoản nội bộ trong sao kê được đối chiếu thủ công theo BR-02.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Sai cấu trúc hoặc vượt giới hạn mục 5.2 thì từ chối cả tệp (`400`), ví ngoài quyền trả `404`. Một dòng sai số tiền hoặc ngày tương lai không ngăn nhận dòng khác. Nhập lại đúng tệp không tạo lại dòng đã bỏ. Với khoản nghi trùng, áp dụng ca đối chiếu ở US-M10-01. Nếu dữ liệu gốc sai, bỏ hoặc xóa theo BR-05 rồi nhập tay khoản đúng.

**US-M11-02 — Xuất báo cáo**

*Là **người dùng**, tôi muốn **tải báo cáo theo chu kỳ dưới dạng Excel hoặc CSV**, để **lưu bản đối chiếu cá nhân**.*

- ✅ Trường hợp đúng (Happy Path) — Với `format=xlsx` hoặc `format=csv`, tệp chỉ chứa thu chi đã xác nhận của tôi trong kỳ BR-09. Tổng tiền khớp Dashboard và danh sách giao dịch cùng kỳ khi không lọc thêm. Đây là báo cáo theo kỳ, không thay thế sao lưu M12.
- ❌ Trường hợp sai / phải chặn (Validation / Edge / Security) — Định dạng lạ trả `400`, hết phiên trả `401`. Không xuất `pending`, `transfer` hoặc dữ liệu người khác. Ghi chú bắt đầu bằng ký tự công thức phải được xuất dưới dạng văn bản.

### 6.3. M12 — Tiêu chí hoàn thành (Definition of Done)

| Hạng mục | Điều kiện nghiệm thu ở Sprint 8 |
|---|---|
| Vận hành | Một thành viên khác làm theo README, chạy Docker Compose với cấu hình mẫu, áp dụng migration, đăng nhập và ghi thử giao dịch thành công. Khởi động lại vẫn còn dữ liệu. |
| HTTPS | Web và API hoạt động qua HTTPS. Gửi webhook giả lập có khóa hợp lệ, nhận đúng một lần. Gửi lại không nhân đôi, sai khóa bị từ chối. Không yêu cầu mở kết nối ngân hàng thật. |
| Sao lưu và phục hồi | Có hướng dẫn và lệnh `pg_dump` / `pg_restore` đã chạy thử trên DB riêng. Đối chiếu số bản ghi, số dư theo BR-03 và khóa chống trùng trước và sau khôi phục. Không đưa bản sao dữ liệu thật lên Git. |

---

## 7. Bảng đối chiếu nhanh SRS ↔ ERD ↔ API

### 7.1. Checklist rà soát cuối Sprint 1

Dùng bảng này để đối chiếu từng module với thiết kế trong [tài liệu 02](02-thiet-ke-db-erd-va-api.md). Các đường dẫn bỏ tiền tố `/api/v1`. Phạm vi nghiệm thu theo mục 2.2.

| Mã | Bảng dữ liệu liên quan | Endpoint chính | Ghi chú kiểm tra |
|---|---|---|---|
| M1 | `users`, `user_sessions` | `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`, `POST /auth/logout-all`, `GET /me`, `PATCH /me`, `POST /me/change-password`, `GET /me/sessions`, `DELETE /me/sessions/:id` | Thu hồi phiên, BR-08, BR-09. Giới hạn mục 5.1. |
| M2 | `wallets`, `transactions` | `GET /wallets`, `POST /wallets`, `PATCH /wallets/:id`, `DELETE /wallets/:id` | BR-03, BR-04, BR-06. Kiểm tra tên và loại, khôi phục, tổng mọi ví. |
| M3 | `categories`, `transactions`, `budgets`, `category_rules` | `GET /categories?type=expense`, `POST /categories`, `PATCH /categories/:id`, `DELETE /categories/:id` | BR-04. Kiểm tra tên, xem và khôi phục mục ẩn. |
| M4 | `transactions`, `wallets`, `categories`, `budgets`, `notifications`, `manual_requests` | `GET /transactions`, `POST /transactions`, `POST /transactions/transfer`, `PATCH /transactions/:id`, `DELETE /transactions/:id` | BR-01–BR-05, BR-07, BR-09. Mã yêu cầu, lọc cha/con và hai chiều, quyền sửa theo nguồn. |
| M5 | `budgets`, `transactions`, `categories`, `notifications`, `users` | `GET /budgets?month=&year=`, `POST /budgets`, `PATCH /budgets/:id`, `DELETE /budgets/:id`, `GET /notifications?unread_only=`, `PATCH /notifications/:id/read`, `PATCH /notifications/read-all` | BR-07, BR-09. Lập trước hạn mức, không lặp cảnh báo khi tạo lại. |
| M6 | `transactions`, `categories`, `budgets`, `users`, `notifications` | `GET /dashboard/summary?month=&year=`, `GET /dashboard/cashflow?year=`, `GET /dashboard/by-category?month=&year=&type=expense`, `GET /transactions`, `GET /budgets` | BR-02, BR-05, BR-07, BR-09. Nhãn thẻ và số chờ toàn bộ. |
| M7 | `users`, `user_sessions`, `wallets`, `transactions`, `categories` | `GET /admin/stats`, `GET /admin/users`, `PATCH /admin/users/:id/status`, `POST /admin/categories`, `PATCH /admin/categories/:id` | Mục 3. Tách số chờ và đã ghi, bảo vệ Admin cuối, ẩn/khôi phục cha chung. |
| M8 | `users`, `auth_tokens`, `auth_identities`, `user_sessions` | `POST /auth/verify-email`, `POST /auth/forgot-password`, `POST /auth/reset-password`, `POST /auth/google` | BR-08. Chỉ dùng mã mới nhất, xác thực lại. |
| M9 | `webhook_logs`, `ingest_keys`, `wallets`, `transactions`, `notifications` | `POST /webhooks/bank` | BR-05, BR-06. Giả lập, giờ gốc, xác minh trước khi lưu STK thật. |
| M10 | `transactions`, `ingest_keys`, `wallets`, `categories`, `category_rules`, `webhook_logs`, `budgets`, `notifications` | `GET /transactions?status=pending`, `POST /transactions/:id/confirm`, `GET /category-rules`, `POST /category-rules`, `DELETE /category-rules/:id`, `POST /transactions/merge-transfer` | BR-02, BR-03, BR-05–BR-07. Kiểm tra trùng khi duyệt, bỏ có điều kiện, tìm cặp trước phân trang. |
| M11 | `transactions`, `ingest_keys`, `wallets`, `categories`, `category_rules`, `users` | `POST /transactions/import-csv`, `GET /reports/export?month=&year=&format=xlsx` | BR-01, BR-05, BR-09. Mẫu nhập, lỗi từng dòng, lưu dấu trùng. |
| M12 | Toàn bộ 13 bảng PostgreSQL | Không có API vận hành riêng. Thử `POST /webhooks/bank` qua HTTPS. | Xem bảng nghiệm thu mục 6.3. |

### 7.2. Đối chiếu thiết kế và ca kiểm thử

| Cần kiểm tra | Nghiệp vụ trong SRS | Vị trí trong [thiết kế 02](02-thiet-ke-db-erd-va-api.md) |
|---|---|---|
| Phiên, quyền, lưu trữ và khôi phục | M1–M3, M7–M8, BR-04, BR-08 | Mục 2.2 và 4.3 |
| Gửi lại yêu cầu, hoàn tác và đối chiếu số dư | US-M4-01 đến US-M4-04, BR-01–BR-03 | Mục 2.3, 3.2 và 4.4 |
| Cảnh báo, biểu đồ và kỳ báo cáo | M5–M6, BR-07, BR-09 | Mục 4.4 và bộ số liệu mẫu 4.6 |
| Webhook, tệp, xử lý đồng thời và ghép cặp | M9–M11, BR-02, BR-05, BR-06 | Mục 2.3, 3.1, 3.3 và 4.5 |

### 7.3. Đối chiếu kế hoạch và nghiệm thu

[Xem kế hoạch 03](03-ke-hoach-scrum-jira-git-va-stack.md) mục 3 về đầu ra theo Sprint, mục 4 về Jira và Git, mục 5 về phân công và kiểm thử chéo. Khi đọc chéo, Vân Anh đối chiếu trạng thái Figma với mục 6, Mạnh Huy đối chiếu các bảng và API với mục 7.1. M12 nghiệm thu theo mục 6.3.
