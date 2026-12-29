# 03. Kế hoạch Dự án, Quy trình 6 bước × Scrum, Git, Jira & So sánh Tech Stack

> **Mốc thực tế:** Nhóm bắt đầu họp khởi động từ **23/12/2026** (muộn hơn lịch chung 07/12) và kết thúc thực tập **21/03/2027** (chấm báo cáo: **22/03 – 28/03/2027**).  
> **Lưu ý lịch lễ:** **Mùng 1 Tết Đinh Mùi 2027 là Thứ Bảy 06/02/2027** (nghỉ dự kiến 04/02 – 10/02/2027). Kế hoạch đặt mốc **Alpha trước Tết** để đảm bảo an toàn tiến độ.
>
> [SRS 01](01-phan-tich-nghiep-vu-srs.md) quy định phạm vi và điều kiện nghiệm thu. [Thiết kế 02](02-thiet-ke-db-erd-va-api.md) mô tả dữ liệu, API và ví dụ dùng cho Figma, Postman. Các đầu ra dưới đây là kế hoạch, không xác nhận tính năng đã hoàn thành.

---

## 1. Tech Stack đã chốt: PA1 (`React/TypeScript + Python FastAPI + PostgreSQL`)

Nhóm đã biểu quyết chốt **PA1** trong buổi họp ngày 27/12/2026:

| Thành phần | Công nghệ đã chốt | Lý do chọn |
|---|---|---|
| **Frontend** | **React + TypeScript (Vite + Tailwind + Recharts)** | Phổ biến, responsive tốt trên điện thoại/máy tính, dễ chia component |
| **Backend** | **Python FastAPI** | Tài liệu Swagger tại `/docs` để kiểm tra API và ghép giao diện với máy chủ. |
| **Database** | **PostgreSQL** (SQLAlchemy + Alembic migration) | Chuẩn công nghiệp, hỗ trợ tốt `BIGINT`, `UUID`, `JSONB`, Partial Unique Index chống trùng webhook |
| **Xử lý dữ liệu / Gợi ý** | **Python, pandas** | Nhập và xuất theo mẫu CSV/XLSX. Bản demo gợi ý bằng từ khóa. AI API thuộc phần mở rộng. |
| **Triển khai** | **Docker + Docker Compose** (Sprint 8) | Đóng gói đồng nhất môi trường Dev và Production |

<details>
<summary>Bảng so sánh 3 phương án đã cân nhắc khi biểu quyết (lưu làm minh chứng)</summary>

Bảng dưới lưu các lựa chọn tại thời điểm biểu quyết. Phạm vi thực hiện theo SRS 01 mục 2.2–2.3.

| Tiêu chí                     | PA1: **React/TS + Python FastAPI + PostgreSQL** *(Đã chọn)* | PA2: **React/TS + PHP Laravel + MySQL**                     | PA3: **Next.js/TS + Node.js (NestJS/Express) + PostgreSQL** |
| ---------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| **Khớp kỹ năng nhóm**        | **Rất khớp** (`Python, PostgreSQL, pandas, AI API`)         | Khớp (`PHP, MySQL`)                                         | Trung bình (phải học TS/Node kỹ hơn)                        |
| **API Docs (Swagger)**       | **Tự sinh sẵn tại `/docs`** (cực dễ test & ghép FE–BE)      | Phải cài thêm (Scramble/L5-Swagger)                         | NestJS có sẵn; Express cài thêm                             |
| **Import CSV / Gợi ý AI**    | **Mạnh nhất** (`pandas` + SDK AI gốc Python)                | Làm được nhưng kém tiện hơn                                 | Khá ổn                                                      |
| **Auth / Migration / Admin** | Gọn với SQLAlchemy + Alembic                                | **Rất nhanh** (Sanctum, Migration, Validation tích hợp sẵn) | Mạnh với NestJS                                             |
| **Tốc độ dựng MVP**          | Nhanh & sạch                                                | Nhanh nhất nếu cả 3 quen Laravel                            | Khá                                                         |

</details>

---

## 2. Cấu trúc thư mục dự án (Monorepo — 1 Repo GitHub)

Cấu trúc dự kiến trong `Web-QuanLyTaiChinh/` trên ổ F

```text
Web-QuanLyTaiChinh/
├── .agents/skills/      # Bộ skill/quy tắc AI dùng chung cho cả 3 thành viên
├── docs/                # Tài liệu SRS, ERD/API, Kế hoạch, Test Plan/Case
├── frontend/            # Giao diện Web Responsive
├── backend/             # RESTful API + Migrations + Tests
├── docker-compose.yml   # (Hoàn thiện ở Sprint 8)
├── .env.example         # Mẫu biến môi trường (KHÔNG commit file .env thật)
├── .gitignore
└── README.md            # Hướng dẫn chạy dự án
```

*(Thư mục `BaoCaoMoiTuan/` giữ bên ngoài repo GitHub — chỉ chứa giấy tờ trường và báo cáo thực tập.)*

---

## 3. Lộ trình 6 bước × Scrum Sprint (23/12/2026 → 21/03/2027)

### 3.1. Mức ưu tiên theo SRS 01

| Mức | Phạm vi và điều kiện |
|---|---|
| P0 · Bắt buộc | M1–M7, ghi sổ đúng, phân quyền, kiểm thử và M12. Giữ các yêu cầu bắt buộc trong đề cương thực tập. |
| P1 · Nghiệm thu Phase 2 | M9 giả lập bằng Postman, M10 hàng chờ và gợi ý từ khóa, M11 nhập/xuất theo mẫu. Dùng chung kiểm tra trùng cho tệp và webhook. Chỉ ghép cặp webhook khi người dùng xác nhận. |
| P2 · Khi luồng chính ổn định | M8 xác thực và khôi phục qua email trước Google. Có thể thử **một** nhà cung cấp (SePay hoặc Casso) với tài khoản được phép. |

Nếu thiếu thời gian, hoãn Google và thử nghiệm ngân hàng thật trước. Giữ luồng demo P1 bằng dữ liệu giả. Xác thực email chuyển thành **P0** trước khi mở đăng ký đại trà. Thử ngân hàng thật yêu cầu cả email đã xác thực và kết nối thuộc chủ ví đã được xác minh. Thiếu điều kiện thì chỉ dùng giả lập, kể cả khi đã có HTTPS. AI, nhiều nhà cung cấp và tự liên kết ngân hàng cho nhiều người dùng thuộc backlog.

### 3.2. Lịch và đầu ra từng Sprint

| Thời gian | Bước | Công việc chính | Đầu ra và minh chứng |
|---|---|---|---|
| **23/12 – 27/12** | 1. Tiếp nhận yêu cầu | Họp khởi động, chọn đề tài `CNTT2026-065`, phân tích phạm vi. | Bản phân tích v1.0, biên bản họp. |
| **28/12 – 03/01** | 1–2. Phân tích và tư vấn | **Sprint 1** · Hoàn thiện SRS, đối chiếu M1–M12, BR-01–BR-09 và 30 User Story với Use Case, ERD, API. Khởi tạo Jira và GitHub (`main`/`dev`). | SRS đã đọc chéo, ERD và API nháp, liên kết Jira và GitHub. |
| **04/01 – 10/01** | 3. Thiết kế UI/UX | **Sprint 2** · Duyệt Figma và hợp đồng API trước khi lập trình. Dùng ví dụ JSON của tài liệu 02 mục 4 để kiểm tra màn hình theo mục 3.3. | Wireframe, giao diện được duyệt, API v1 và dữ liệu mẫu thống nhất. |
| **11/01 – 17/01** | 4a. Lập trình | **Sprint 3** · Dựng React, FastAPI, PostgreSQL, cấu hình và chạy migration. Hoàn thiện M1 tài khoản và phiên, M2 ví, M3 danh mục. | Thử một luồng từ giao diện đến DB. Kiểm tra thu hồi phiên, quyền sở hữu, tên trùng, lưu trữ và khôi phục. PR vào `dev`, kết quả Postman. |
| **18/01 – 24/01** | 4b. Lập trình | **Sprint 4** · M4 Thu/Chi/Chuyển khoản, sửa, xóa, lọc và tìm kiếm. Ghép FE–BE. | Demo giữa kỳ lần 1. Thử gửi lại cùng mã yêu cầu, lỗi giữa chừng, số dư âm, lọc cả hai ví và tổng trước phân trang. |
| **25/01 – 31/01** | 4c. Lập trình | **Sprint 5** · M5 ngân sách và thông báo, M6 Dashboard, M7 Admin. Chuẩn bị mẫu tệp và webhook giả cho Sprint 6. | **Alpha trước Tết**. Đối chiếu số dư và báo cáo khi đổi kỳ, sửa chi cũ, ẩn ví. Thử ba cảnh báo, khóa tài khoản và giới hạn dữ liệu Admin. |
| **01/02 – 14/02** | Dự phòng Tết | Nghỉ Tết Đinh Mùi (Mùng 1 ngày 06/02). Không ép tiến độ, có thể rà nhẹ báo cáo. | Không đặt mốc bàn giao. |
| **15/02 – 21/02** | 4d. Lập trình | **Sprint 6** · M9–M11 theo luồng P1 ở mục 3.3. M8 và kết nối thử theo điều kiện ở mục 3.1. | Demo từ tiếp nhận đến duyệt, ghép và xuất báo cáo. Kiểm tra song song hai thiết bị và đối chiếu webhook với tệp. Ghi rõ phần có điều kiện đã thực hiện. |
| **22/02 – 28/02** | 5. Kiểm thử và tối ưu | **Sprint 7** · Kiểm thử tổng thể và hồi quy. Chạy lại ca lỗi, SQLi, XSS, CSRF, IDOR, responsive, đo hiệu suất theo SRS mục 5.2. | **Beta** và báo cáo kiểm thử có cấu hình, kết quả đo, lỗi Jira và kết quả thử lại. |
| **01/03 – 07/03** | 6a. Bàn giao | **Sprint 8** · M12 Docker Compose, HTTPS, README, hướng dẫn sử dụng và phục hồi PostgreSQL. | Thành viên khác chạy lại được, khởi động lại vẫn có dữ liệu. Thử webhook giả qua HTTPS. Khôi phục vào DB riêng, đối chiếu số bản ghi, số dư và dấu chống trùng theo SRS mục 6.3. |
| **08/03 – 21/03** | 6b. Bàn giao | Hoàn chỉnh báo cáo TTTN (`01_2_Template`), xin nhận xét và dấu mộc IT Global, làm slide, video demo và tập vấn đáp. | Hồ sơ chấm điểm **22/03 – 28/03**. |

### 3.3. Các luồng phải đối chiếu trước khi bàn giao

* **Sprint 2 · Figma và API.** Vẽ đăng nhập, hồ sơ, ví, danh mục, giao dịch, ngân sách, Dashboard và Admin. Bốn thẻ Dashboard theo kỳ gồm Tổng thu, Tổng chi, Chênh lệch thu chi và % Ngân sách. Tổng số dư ở màn Ví gồm cả ví ẩn. Kiểm tra trạng thái rỗng, đang lưu, lỗi, cảnh báo âm, khôi phục trùng tên và tác động khi ẩn cha chung.
* **Trước Sprint 6.** Dùng dữ liệu giả để chuẩn bị giao diện hàng chờ, cảnh báo nghi trùng, chọn cặp và xử lý dòng đã đổi trạng thái. Thống nhất mẫu CSV/XLSX và các ví dụ Postman theo tài liệu 02. Không dùng dữ liệu tài chính thật làm minh chứng.
* **Sprint 6 · Thứ tự tích hợp.** Dựng hàng chờ và kiểm tra trùng chung trước. Sau đó nối webhook giả và nhập tệp, kiểm tra từ khóa, duyệt, bỏ và ghép hai dòng webhook. Cuối cùng so tổng báo cáo với Dashboard và danh sách cùng kỳ. M8 có thể thực hiện song song theo mức ưu tiên.
* **Ca nghiệm thu chung.** Gửi lại webhook không sinh thêm dòng. Khoản tiền điện 500.000 ₫ xuất hiện ở hai nguồn phải xử lý theo BR-05. Thử ghép qua nửa đêm ở đúng 15 phút và từ chối khi lệch 15 phút 1 giây. Thử bấm Bỏ trên màn hình cũ sau khi thiết bị khác đã duyệt, kỳ vọng `409` và số dư không đổi.

---

## 4. Khung Jira (Scrum) & Quy tắc Git/GitHub

### 4.1. Cài đặt Jira tối giản
* **Project key** `FIN` (ví dụ `FIN-13` cho SRS).
* **4 cột Board:** `To Do` → `In Progress` → `In Review / Testing` → `Done`.
* **7 Epics:**
  1. `E1`: Khởi tạo, Phân tích & Thiết kế (SRS, ERD, Figma, API Docs)
  2. `E2`: Auth, Bảo mật & Hồ sơ cá nhân
  3. `E3`: Quản lý Đa Ví & Danh mục 2 cấp
  4. `E4`: Giao dịch Thu/Chi/Chuyển khoản nội bộ
  5. `E5`: Ngân sách, cảnh báo, Dashboard và quản trị cơ bản (M5–M7)
  6. `E6`: Phase 2 — M8 theo điều kiện, M9 webhook giả lập, M10 hàng chờ, gợi ý từ khóa và ghép cặp, M11 CSV/XLSX
  7. `E7`: Kiểm thử, Docker Deploy & Báo cáo TTTN
* **Nhịp họp Scrum online:** 10–15 phút, **2–3 buổi/tuần** (chỉ hỏi 3 câu: *Đã làm gì? Sắp làm gì? Có kẹt ở đâu không?*).

### 4.2. Quy tắc Git / GitHub (chuẩn `main` / `dev` giống môi trường công ty)
* **`main`:** Chỉ chứa bản ổn định để demo/nộp thầy (**cấm push thẳng**).
* **`dev`:** Nhánh tích hợp chung — nơi BE và FE ghép code test cùng nhau.
* **Nhánh tính năng:** Tách từ `dev`, đặt tên kèm mã Jira:
  * `feat/FIN-12-wallet-crud`
  * `fix/FIN-25-transfer-balance-bug`
  * `docs/FIN-13-hoan-thien-srs`
* **Quy tắc Commit (Conventional Commits):**
  * `feat: them api chuyen khoan noi bo ACID`
  * `fix: sua loi khong tinh dung ngay bat dau chu ky`
  * `docs: cap nhat tai lieu API contract`
  * `chore: them docker-compose va env example`
* **Quy trình Merge:** Push nhánh → mở **Pull Request (PR)** về `dev` → ít nhất **1 thành viên khác review** → **Merge**.

---

## 5. Mô hình phân công & làm việc chung cho 3 người mới

Mỗi thẻ Jira có một người chịu trách nhiệm chính và một nhánh riêng. Cả ba cùng tham gia thiết kế, lập trình giao diện (FE), máy chủ (BE), kiểm thử và viết báo cáo.

1. **Điều phối (khoảng 15–20%)**. Duy trì Jira, lịch họp, Figma, ERD và API theo trách nhiệm bên dưới.
2. **Lập trình (khoảng 60–70%)**. Cùng dựng khung và ghép một màn hình với FastAPI và PostgreSQL trước khi chia việc. Có thể luân phiên FE và BE giữa các Sprint.
3. **Kiểm thử chéo (khoảng 15–20%)**. Tự kiểm thử trước khi mở PR. Một thành viên khác chạy lại trường hợp đúng, sai, biên và quyền truy cập trước khi gộp. Kiểm tra lỗi `400/401/403/404/409/429` theo ngữ cảnh. Gắn mã US hoặc BR và minh chứng vào thẻ Jira ngay trong Sprint. Sprint 7 chạy lại toàn bộ luồng liên quan.

### Bảng chia trách nhiệm tham khảo

| Vai trò | Trách nhiệm chung | Phase 1 và bàn giao | Sprint 6 | Kiểm thử chéo |
|---|---|---|---|---|
| **TV1 · Scrum Master / Git** | SRS, nhịp họp và Jira, điều phối PR và gộp `dev` vào `main` khi bàn giao. | M1 tài khoản và phiên, M7 Admin, M12 triển khai và sao lưu. | M8 theo điều kiện, ưu tiên email trước Google. Kiểm tra số liệu giữa các màn hình của P1 nếu chưa làm P2. | Phần TV2. |
| **TV2 · UI / Figma** | Figma, UML và trạng thái giao diện. | M2 ví, M3 danh mục, M4 giao dịch. | M10 hàng chờ, từ khóa, duyệt, bỏ, ghép cặp và giao diện M11. | Phần TV3. |
| **TV3 · DB / API** | ERD, migration, API và Postman. | M5 ngân sách, M6 Dashboard. | M9 tiếp nhận webhook, xử lý tệp M11 và phần đối chiếu nguồn dùng chung với M10. | Phần TV1. |

Người phụ trách mỗi phần cập nhật tài liệu, ca kiểm thử và minh chứng cho báo cáo của mình. Bảng phân vai mang tính tham khảo, không gán lại thành viên trên Jira.

### 3 quy tắc tránh đụng nhau khi "cùng làm chung"
1. **Không sửa chung 1 file lớn cùng lúc:** Trước khi sửa cấu trúc DB/migration hoặc file cấu hình chung, nhắn nhóm 1 câu và `git pull` bản mới nhất từ `dev`.
2. **Làm gì cũng gắn thẻ Jira:** Kéo thẻ sang `In Progress` + gắn tên mình để nhìn bảng là biết ngay ai đang làm gì.
3. **Code xong tự chụp minh chứng:** Mỗi thành viên tự lưu ảnh PR/Postman/Test Case của task mình vào thư mục báo cáo cá nhân ngay trong tuần đó.

*(Gợi ý cho giai đoạn viết đặc tả: cả 3 họp bàn thống nhất ý tưởng → chia bút viết nháp từng phần → đọc chéo góp ý lại để ai cũng nắm trọn tài liệu.)*

---

## 6. Checklist chuẩn bị hoàn tất họp nhóm & Báo cáo thầy (Thứ 2, 28/12)

### Chốt nốt với nhóm
- [x] Chốt **Tech Stack: PA1 (`React/TS + Python FastAPI + PostgreSQL`)**.
- [ ] Cả 3 đọc qua bộ tài liệu trong `docs/` và góp ý nếu cần chỉnh phạm vi.
- [ ] Đối chiếu phân vai TV1/TV2/TV3 ở mục 5 với công việc thực tế của Dương Đình Duy Tân, Nguyễn Vân Anh và Bùi Mạnh Huy.
- [ ] Chốt lịch họp online cố định trong tuần (vd: 21h thứ 2–4–6, 15 phút).
- [ ] Xác nhận người quản lý Jira, GitHub, Figma và dữ liệu Postman. Chỉ đăng ký nhà cung cấp thử nghiệm khi đáp ứng điều kiện ở mục 3.1.

### Báo cáo giảng viên (Thứ 2 28/12/2026)
- [ ] Xác nhận đề tài chính thức là **`CNTT2026-065` — Website quản lý tài chính cá nhân** (mẫu Phòng khám Chúc Từ chỉ để tham khảo cấu trúc).
- [ ] Trình bày kế hoạch 6 bước từ 23/12/2026 đến 21/03/2027, Alpha trước Tết 31/01 và demo Phase 2 theo mục 3.1.
- [ ] Hỏi thầy xác nhận **mốc nộp báo cáo các đợt** có điều chỉnh theo ngày bắt đầu họp thực tập 23/12 hay không.
- [ ] Đối chiếu yêu cầu của giảng viên về webhook với kịch bản Postman. Nếu cần kết nối thật, vẫn áp dụng điều kiện xác minh của SRS 01.

---

## 7. Nhắc nhỏ: Chụp minh chứng ngay từ đầu cho Báo cáo TTTN
Tạo 1 thư mục ảnh riêng theo từng tuần (ngoài GitHub, trong `BaoCaoMoiTuan/`) để lưu:
* Ảnh bảng **Jira** (Sprint, Backlog, Board kéo thả).
* Ảnh **GitHub** (danh sách nhánh, Pull Request có review, biểu đồ commit từng người).
* Ảnh **Figma** (wireframe & UI hoàn chỉnh).
* Ảnh **Swagger / Postman** (test API thành công & test lỗi `400`/`401`/SQLi/XSS/Webhook).
* Ảnh **Docker / Deploy live**, màn hình điện thoại, kết quả thử khôi phục và đối chiếu số dư.

Khi thử khôi phục, kiểm tra cả 13 bảng, gồm `manual_requests` và `ingest_keys`. Dùng lại mã đã lưu và nhập lại dòng tệp mẫu phải giữ nguyên số giao dịch và số dư.

Che thông tin tài khoản, mã truy cập và khóa bí mật trong ảnh. Không đưa `.env`, dữ liệu gốc webhook, dữ liệu thật hay bản sao lưu lên Git.
