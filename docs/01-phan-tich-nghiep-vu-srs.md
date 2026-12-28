# 01. Phân tích Nghiệp vụ & Đặc tả Yêu cầu (SRS Rút gọn)

> **Đề tài:** `CNTT2026-065` — Website quản lý tài chính cá nhân  
> **Nhóm thực hiện (CĐ CNTT 24AI — 3 thành viên):** Nguyễn Vân Anh · Dương Đình Duy Tân · Bùi Mạnh Huy  
> **Đơn vị thực tập:** IT Global (bắt đầu họp khởi động: 23/12/2026 · kết thúc: 21/03/2027)  
> **Trạng thái tài liệu:** Bản dự thảo v1.0 để cả nhóm đọc trước buổi họp chốt ngày 27/12/2026 và báo cáo giảng viên ngày 28/12/2026.

---

## 1. Tổng quan & Mục tiêu sản phẩm

### 1.1. Bài toán thực tế
Sinh viên và người đi làm trẻ thường ghi chép thu/chi rời rạc (hoặc không ghi), có tiền nằm ở nhiều nơi (tiền mặt, tài khoản ngân hàng, ví điện tử) nhưng cuối tháng lại không rõ tiền đi đâu, hay chi vượt ngân sách và khó kiểm soát biến động số dư.

### 1.2. Mục tiêu dự án
Xây dựng **Website Responsive quản lý tài chính cá nhân** có thể **sử dụng thực tế hằng ngày**, đồng thời đáp ứng đầy đủ quy trình kỹ thuật của kỳ thực tập (Scrum/Jira, Git Flow, Figma, UML/ERD, RESTful API, Kiểm thử, Bảo mật, Docker Deploy).

* **Định hướng nền tảng:** Xây **Web Responsive** (hiển thị tốt trên cả máy tính lẫn điện thoại) + **Backend RESTful API tách rời**. *Không* làm Mobile App riêng trong kỳ thực tập để đảm bảo chất lượng và tiến độ; sau này (ĐATN) có thể gắn Mobile App hoặc PWA trực tiếp vào API có sẵn.

### 1.3. Đối chiếu tham khảo các ứng dụng thực tế
Nhóm tham khảo nghiệp vụ cốt lõi từ các sản phẩm thật: **Money Lover**, **MISA Money Keeper (Sổ thu chi MISA)**, **Firefly III** và **Actual Budget** để tránh làm một website CRUD đơn giản sai nghiệp vụ tiền bạc (ví dụ: không phân biệt chuyển khoản nội bộ với chi tiêu, dùng số thực làm tròn sai tiền, xóa cứng mất lịch sử).

---

## 2. Phạm vi dự án (Scope)

### 2.1. Giai đoạn 1 — Bản Alpha (Core MVP, chốt trước Tết: 31/01/2027)
| Mã  | Module                                 | Chức năng chính                                                                                                                                                                                                                                                     |
| --- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| M1  | **Tài khoản, Xác thực & Hồ sơ**        | Đăng ký/Đăng nhập (Email + Mật khẩu, JWT Access + Refresh Token trong `HttpOnly` cookie); Đăng xuất & Đăng xuất tất cả thiết bị; Đổi mật khẩu; Tùy chỉnh hồ sơ (họ tên, avatar, Dark/Light mode, ngưỡng cảnh báo mặc định, **ngày bắt đầu chu kỳ tài chính/lương**) |
| M2  | **Quản lý Đa Ví**                      | 4 loại ví: `cash` (Tiền mặt), `bank` (Ngân hàng), `ewallet` (Ví điện tử), `savings` (Tiết kiệm); đặt `opening_balance` (số dư ban đầu); lưu tùy chọn `bank_code` & `account_number` để sẵn sàng nối webhook; ẩn/lưu trữ ví (`is_archived`)                          |
| M3  | **Quản lý Danh mục 2 cấp**             | Cha – con (vd: *Ăn uống* → *Ăn sáng, Cà phê, Đi chợ*); phân loại `income`/`expense`; có sẵn bộ danh mục mặc định của hệ thống; user tự thêm/sửa/ẩn danh mục riêng                                                                                                   |
| M4  | **Giao dịch Thu / Chi / Chuyển khoản** | Thêm/sửa/xóa giao dịch Thu, Chi và **Chuyển khoản nội bộ (`transfer`)**; lọc theo khoảng ngày/chu kỳ tháng, ví, danh mục, loại, trạng thái; tìm kiếm theo ghi chú; phân trang                                                                                       |
| M5  | **Ngân sách tháng & Cảnh báo**         | Đặt hạn mức cho từng **danh mục cha** hoặc **tổng chi cả tháng**; tính tiến độ theo **chu kỳ tài chính của user**; cảnh báo 3 tín hiệu (đạt ngưỡng 80% vàng, vượt ≥100% đỏ, tốc độ chi nhanh); lưu lịch sử thông báo (`notifications`) và hiển thị chuông thông báo |
| M6  | **Dashboard & Báo cáo**                | 4 thẻ tổng quan (*Tổng thu*, *Tổng chi*, *Số dư*, *% Ngân sách*); biểu đồ cột thu/chi theo tháng; biểu đồ tròn cơ cấu chi theo danh mục; giao dịch gần nhất; cảnh báo nổi bật                                                                                       |
| M7  | **Quản trị hệ thống (Admin)**          | Thống kê tổng quan (số user, số giao dịch — *không* xem nội dung chi tiêu riêng tư); khóa/mở tài khoản user; quản lý danh mục mặc định hệ thống                                                                                                                     |

### 2.2. Giai đoạn 2 — Hoàn thiện thực tế hóa (sau Tết: 15/02 – 07/03/2027)
| Mã  | Module                                    | Chức năng chính                                                                                                                                                                                                                 |
| --- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| M8  | **Xác thực nâng cao & OAuth**             | Xác thực Email (`email_verified_at`), Quên mật khẩu (gửi link/OTP hết hạn 15–30p); **Đăng nhập bằng Google (OAuth 2.0 / OpenID Connect)**                                                                                       |
| M9  | **Đồng bộ ngân hàng tự động (Webhook)**   | Tích hợp **SePay hoặc Casso** nhận biến động tiền vào/ra qua Webhook HTTPS; ghi `webhook_logs` chống trùng theo `external_ref`                                                                                                  |
| M10 | **Hàng chờ "Cần duyệt" & Gợi ý danh mục** | Giao dịch từ Webhook/CSV vào trạng thái `pending` ("Cần duyệt"); tự gợi ý danh mục bằng **bộ luật từ khóa** (`category_rules`) + fallback **AI API** khi độ tin cậy thấp; user bấm xác nhận 1 chạm hoặc sửa rồi mới vào báo cáo |
| M11 | **Import / Export dữ liệu**               | Import sao kê ngân hàng mẫu (`.csv` / `.xlsx`) kèm kiểm tra trùng & báo dòng lỗi; Export báo cáo thu/chi theo tháng (`.xlsx` / `.csv`) và sao lưu dữ liệu cá nhân                                                               |
| M12 | **Triển khai & Vận hành**                 | Đóng gói Docker Compose, deploy môi trường live HTTPS (bắt buộc để hứng webhook thật), hướng dẫn Backup/Restore DB                                                                                                              |

### 2.3. Backlog mở rộng (CHỈ làm khi đã vượt tiến độ & test kỹ Phase 1–2)
* Giao dịch định kỳ / nhắc hóa đơn (tiền nhà trọ, điện, nước, gói đăng ký).
* Mục tiêu tiết kiệm (Saving Goals / Heo đất) & Sổ theo dõi Vay – Nợ.
* Xác thực 2 lớp (2FA / TOTP như Google Authenticator).
* Thông báo qua Telegram Bot / Email khi vượt ngân sách hoặc có biến động số dư.
* Phân tích/nhận xét thói quen chi tiêu cuối tháng bằng `pandas` + AI API.
* Cấu hình PWA (cài web ra màn hình điện thoại như app).

### 2.4. Ngoài phạm vi kỳ thực tập (Out of Scope)
* Ứng dụng Mobile Native riêng (Flutter / React Native) — gác sang ĐATN (dùng lại RESTful API).
* Lưu mật khẩu Internet Banking của người dùng / tích hợp Open Banking trực tiếp.
* Đa tiền tệ thời gian thực phức tạp, đầu tư chứng khoán / crypto realtime.

---

## 3. Vai trò & Phân quyền (Actors)

| Vai trò | Mô tả quyền hạn |
|---|---|
| **User (Người dùng cá nhân)** | Toàn quyền trên dữ liệu **của riêng mình** (ví, danh mục riêng, giao dịch, ngân sách, quy tắc gợi ý, thông báo, hồ sơ). Không xem/sửa được dữ liệu của user khác. |
| **Admin (Quản trị viên)** | Xem thống kê tổng hợp toàn hệ thống, khóa/mở tài khoản user, quản lý danh mục mặc định dùng chung. **Không** truy cập chi tiết giao dịch cá nhân của user. |
| **Bank Webhook (Hệ thống ngoài)** | Chỉ được phép gọi `POST /api/v1/webhooks/bank` kèm khóa xác thực hợp lệ (API Key/Signature) để đẩy biến động số dư. |

---

## 4. Các quy tắc nghiệp vụ cốt lõi (Business Rules)

1. **BR-01 — Kiểu dữ liệu tiền tệ:** Chỉ dùng đơn vị **VNĐ** và lưu kiểu số nguyên **`BIGINT`** (`amount > 0`). Tuyệt đối **không** dùng `FLOAT/DOUBLE` để tránh sai số làm tròn.
2. **BR-02 — Chuyển khoản nội bộ (`transfer`):** Tiền chuyển giữa 2 ví của cùng user **không được tính vào Tổng Thu hay Tổng Chi** trên báo cáo/biểu đồ. Phải chạy trong **Database Transaction (ACID)** để trừ ví nguồn và cộng ví đích cùng lúc (hoặc cùng hủy nếu lỗi).
3. **BR-03 — Cách tính số dư ví:** `current_balance = opening_balance + Σ(income confirmed) - Σ(expense confirmed) - Σ(transfer đi confirmed) + Σ(transfer đến confirmed)`. Mọi thao tác thêm/sửa/xóa/duyệt giao dịch đều phải cập nhật số dư trong cùng DB transaction.
4. **BR-04 — Xóa mềm dữ liệu lịch sử (Soft Delete):** Không xóa cứng (`DELETE`) ví hoặc danh mục đã có giao dịch; chỉ đánh dấu `is_archived = true` (ẩn khỏi form tạo mới nhưng vẫn hiển thị đúng trong lịch sử cũ).
5. **BR-05 — Hàng chờ duyệt (`pending` vs `confirmed`):** Giao dịch nhập tay mặc định là `confirmed`. Giao dịch từ Webhook/CSV mặc định là **`pending`** — **chưa cộng vào số dư, báo cáo hay ngân sách** cho đến khi user bấm xác nhận chuyển sang `confirmed`.
6. **BR-06 — Chống trùng Webhook (Idempotency):** Mọi gói tin từ SePay/Casso đều ghi vào `webhook_logs` với khóa `external_ref` là **UNIQUE**. Nếu nhà cung cấp gửi lặp lại cùng một giao dịch, hệ thống trả `200 OK` và bỏ qua, tuyệt đối không ghi nhân đôi tiền.
7. **BR-07 — Cảnh báo ngân sách 3 tín hiệu:**
   * Đạt ngưỡng cảnh báo (mặc định `80%`, có thể tùy chỉnh theo user/ngân sách) → tạo thông báo `budget_warn` (màu vàng).
   * Đạt/vượt `100%` → tạo thông báo `budget_exceeded` (màu đỏ).
   * **Tốc độ chi nhanh (`budget_pace`):** Nếu `(% đã chi) - (% số ngày đã qua trong chu kỳ) > 20%` (và tối thiểu đã qua 3 ngày đầu chu kỳ) → cảnh báo chi quá nhanh.
   * Không gửi trùng lặp cùng 1 loại cảnh báo cho cùng 1 ngân sách trong cùng 1 chu kỳ.
8. **BR-08 — Liên kết tài khoản Google an toàn:** Khi user đăng nhập Google bằng email đã tồn tại tài khoản local, hệ thống **chỉ tự liên kết** khi Google xác nhận `email_verified = true`. Tài khoản chỉ có Google (chưa có `password_hash`) sẽ thấy nút **"Đặt mật khẩu"** thay vì "Đổi mật khẩu".
9. **BR-09 — Chu kỳ tài chính linh hoạt:** Mỗi user có cấu hình `cycle_start_day` (`1–28`, mặc định `1`). Ví dụ đặt `25` thì kỳ tháng 12 tính từ `25/12` đến `24/01`.

---

## 5. Yêu cầu Phi chức năng (Non-Functional Requirements)

* **Bảo mật:**
  * Mật khẩu băm bằng `bcrypt` hoặc `argon2`.
  * Access Token ngắn hạn (15–30 phút) + Refresh Token lưu `HttpOnly; Secure; SameSite=Lax` cookie, hash trước khi lưu DB.
  * Chống **SQL Injection** (dùng ORM / Prepared Statement).
  * Chống **XSS** (React tự escape, validate/sanitize đầu vào, CSP cơ bản).
  * Chống **IDOR** (mọi query tài nguyên cá nhân luôn ràng buộc `user_id = current_user.id`).
  * Xác thực Webhook bằng API Key/Signature + HTTPS.
  * Không commit file `.env` hay API key lên GitHub.
* **Hiệu suất & Trải nghiệm:**
  * Đánh index các cột lọc thường xuyên: `(user_id, occurred_at)`, `(user_id, status)`, `(wallet_id)`, `(category_id)`.
  * Phân trang mọi danh sách giao dịch (`limit` mặc định 20).
  * Giao diện Responsive kiểm thử ở kích thước Mobile (~375px), Tablet (~768px) và Desktop (≥1280px).
* **Khả năng bảo trì & Sao lưu:**
  * Code tách lớp rõ ràng (Controller/Router → Service → Repository/Model), tuân thủ Clean Code & SOLID.
  * Có script `pg_dump` / `mysqldump` sao lưu & hướng dẫn khôi phục (Backup/Restore).
