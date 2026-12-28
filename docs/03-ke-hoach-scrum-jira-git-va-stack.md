# 03. Kế hoạch Dự án, Quy trình 6 bước × Scrum, Git, Jira & So sánh Tech Stack

> **Mốc thực tế:** Nhóm bắt đầu họp khởi động từ **23/12/2026** (muộn hơn lịch chung 07/12) và kết thúc thực tập **21/03/2027** (chấm báo cáo: **22/03 – 28/03/2027**).  
> **Lưu ý lịch lễ:** **Mùng 1 Tết Đinh Mùi 2027 là Thứ Bảy 06/02/2027** (nghỉ dự kiến ~04/02 – 10/02/2027). Kế hoạch đặt mốc **Alpha trước Tết** để đảm bảo an toàn tiến độ.

---

## 1. Tech Stack đã chốt: PA1 (`React/TypeScript + Python FastAPI + PostgreSQL`)

Nhóm đã biểu quyết chốt **PA1** trong buổi họp ngày 27/12/2026:

| Thành phần | Công nghệ đã chốt | Lý do chọn |
|---|---|---|
| **Frontend** | **React + TypeScript (Vite + Tailwind + Recharts)** | Phổ biến, responsive tốt trên điện thoại/máy tính, dễ chia component |
| **Backend** | **Python FastAPI** | Khớp nền tảng nhóm (`Python, pandas, API AI`), **tự sinh API Docs Swagger tại `/docs`** để người mới test & ghép FE–BE cực nhanh |
| **Database** | **PostgreSQL** (SQLAlchemy + Alembic migration) | Chuẩn công nghiệp, hỗ trợ tốt `BIGINT`, `UUID`, `JSONB`, Partial Unique Index chống trùng webhook |
| **Xử lý dữ liệu / Gợi ý AI** | **`pandas` + AI API** (Phase 2) | Import/Export CSV–Excel và gợi ý danh mục giao dịch từ nội dung chuyển khoản |
| **Triển khai** | **Docker + Docker Compose** (Sprint 8) | Đóng gói đồng nhất môi trường Dev và Production |

<details>
<summary>Bảng so sánh 3 phương án đã cân nhắc khi biểu quyết (lưu làm minh chứng)</summary>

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

Đặt toàn bộ trong `Web-QuanLyTaiChinh/` (trên ổ F):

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

> **Nguyên tắc thực chiến:** Kế hoạch báo thầy giữ đúng **mốc an toàn** dưới đây. Nhóm làm online có AI hỗ trợ nên hoàn toàn có thể **đi nhanh hơn thực tế** — thời gian dư ra dùng để **hiểu sâu code, test kỹ, đánh bóng UX và làm thêm Backlog mở rộng**.

| Thời gian         | Bước (6 bước)               | Sprint & Công việc chính                                                                                                                                  | Sản phẩm bàn giao / Minh chứng       |
| ----------------- | --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| **23/12 – 27/12** | **1. Tiếp nhận yêu cầu**    | Họp khởi động, chọn đề tài `CNTT2026-065`, phân tích & thống nhất phạm vi dự thảo                                                                         | Bản phân tích v1.0, biên bản họp     |
| **28/12 – 03/01** | **1–2. Phân tích & tư vấn** | **Sprint 1:** Đã chốt **PA1 (`React/TS + FastAPI + PostgreSQL`)**; hoàn thiện SRS, Use Case, ERD, lập **Jira Scrum**, tạo **GitHub Repo (`main`/`dev`)** | Link Jira, link GitHub, file SRS/ERD |
| **04/01 – 10/01** | **3. Thiết kế UI/UX**       | **Sprint 2:** Chốt API Contract, vẽ Wireframe & UI trên **Figma** (Login, Dashboard, Giao dịch, Ví, Ngân sách, Admin) — **duyệt trước khi code**          | Link Figma đã duyệt, API Docs nháp   |
| **11/01 – 17/01** | **4. Lập trình (4a)**       | **Sprint 3:** Dựng khung FE/BE/DB + **M1 Auth/Hồ sơ (cơ bản)**, **M2 Đa Ví**, **M3 Danh mục 2 cấp**                                                       | PR đã merge vào `dev` + test Postman |
| **18/01 – 24/01** | **4. Lập trình (4b)**       | **Sprint 4:** **M4 Giao dịch Thu/Chi/Chuyển khoản nội bộ (ACID)** + lọc/tìm kiếm + ghép FE↔BE                                                             | *Demo giữa kỳ lần 1*                 |
| **25/01 – 31/01** | **4. Lập trình (4c)**       | **Sprint 5:** **M5 Ngân sách & Cảnh báo (`notifications`)**, **M6 Dashboard biểu đồ**, **M7 Admin cơ bản**                                                | **Chốt bản Alpha trước Tết**         |
| **01/02 – 14/02** | Dự phòng Tết                | **Nghỉ Tết Đinh Mùi 2027** (Mùng 1 = 06/02) — không ép tiến độ; rà nhẹ tài liệu/báo cáo tuần                                                              | —                                    |
| **15/02 – 21/02** | **4. Lập trình (4d)**       | **Sprint 6 (Phase 2):** **M8 Google OAuth + Quên MK/Verify Email**, **M9 Webhook SePay/Casso**, **M10 Hàng chờ `pending` + Gợi ý**, **M11 Import/Export** | Luồng tự động hóa hoàn chỉnh         |
| **22/02 – 28/02** | **5. Kiểm thử & tối ưu**    | **Sprint 7:** Test Plan, Test Case, Postman (cả webhook giả lập + lỗi biên), kiểm tra **SQLi / XSS / IDOR**, Responsive, sửa bug                          | **Bản Beta** + báo cáo kiểm thử      |
| **01/03 – 07/03** | **6. Bàn giao (6a)**        | **Sprint 8:** **M12 Docker Compose**, Deploy HTTPS, **Backup/Restore DB**, viết **README / HDSD**                                                         | Link web live chạy thật              |
| **08/03 – 21/03** | **6. Bàn giao (6b)**        | Viết hoàn chỉnh **Báo cáo TTTN** (`01_2_Template`), xin nhận xét & dấu mộc IT Global, làm slide + video demo, tập dợt vấn đáp                             | Hồ sơ chấm điểm (**22/03 – 28/03**)  |

---

## 4. Khung Jira (Scrum) & Quy tắc Git/GitHub

### 4.1. Cài đặt Jira tối giản
* **Project key gợi ý:** `FIN` (mã task: `FIN-1`, `FIN-2`,…).
* **4 cột Board:** `To Do` → `In Progress` → `In Review / Testing` → `Done`.
* **7 Epics:**
  1. `E1`: Khởi tạo, Phân tích & Thiết kế (SRS, ERD, Figma, API Docs)
  2. `E2`: Auth, Bảo mật & Hồ sơ cá nhân
  3. `E3`: Quản lý Đa Ví & Danh mục 2 cấp
  4. `E4`: Giao dịch Thu/Chi/Chuyển khoản nội bộ
  5. `E5`: Ngân sách, Cảnh báo & Dashboard
  6. `E6`: Phase 2 — Google OAuth, Webhook, Hàng chờ `pending`, CSV/Excel & AI gợi ý
  7. `E7`: Kiểm thử, Docker Deploy & Báo cáo TTTN
* **Nhịp họp Scrum online:** 10–15 phút, **2–3 buổi/tuần** (chỉ hỏi 3 câu: *Đã làm gì? Sắp làm gì? Có kẹt ở đâu không?*).

### 4.2. Quy tắc Git / GitHub (chuẩn `main` / `dev` giống môi trường công ty)
* **`main`:** Chỉ chứa bản ổn định để demo/nộp thầy (**cấm push thẳng**).
* **`dev`:** Nhánh tích hợp chung — nơi BE và FE ghép code test cùng nhau.
* **Nhánh tính năng:** Tách từ `dev`, đặt tên kèm mã Jira:
  * `feat/FIN-12-wallet-crud`
  * `fix/FIN-25-transfer-balance-bug`
  * `docs/FIN-02-srs-and-erd`
* **Quy tắc Commit (Conventional Commits):**
  * `feat: them api chuyen khoan noi bo ACID`
  * `fix: sua loi khong tinh dung ngay bat dau chu ky`
  * `docs: cap nhat tai lieu API contract`
  * `chore: them docker-compose va env example`
* **Quy trình Merge:** Push nhánh → mở **Pull Request (PR)** về `dev` → ít nhất **1 thành viên khác review** → **Merge**.

---

## 5. Mô hình phân công & làm việc chung cho 3 người mới

**Nguyên tắc cốt lõi:** *"Cùng hiểu hết — nhưng mỗi đầu việc chỉ 1 người đứng tên chính (Owner)."*  
Vì cả 3 đều là người mới và đều muốn được tham gia đủ (từ đặc tả, FE, BE đến Test), nhóm **không** tách cứng *"người chỉ quản lý — người chỉ code — người chỉ test"*, mà mỗi người đội **3 chiếc mũ ngang nhau**:

1. **Mũ vận hành nhóm (~15–20% thời gian, chỉ ~1–2 giờ/tuần):** Chia đều việc quản lý ra, không dồn hết cho Lead.
2. **Mũ Lập trình (~60–70% thời gian — cả FE + BE):**
   * **Buổi khởi tạo khung (làm chung 100%):** Cả 3 share screen cùng dựng bộ khung `frontend/` + `backend/` + nối PostgreSQL + làm **1 API mẫu & 1 màn hình mẫu** để ai cũng thấy rõ dữ liệu chảy từ DB → API → React.
   * **Các Sprint tiếp theo — bốc task theo Jira:** *1 thẻ Jira = 1 người đứng tên chính (Assignee) = 1 nhánh Git riêng (`feat/FIN-xx-...`).* Có thể xoay vòng nhận cả FE lẫn BE giữa các Sprint để ai cũng học đều và có minh chứng rõ ràng trong Chương 2 báo cáo TTTN!
3. **Mũ Tester xoay vòng (~15–20% thời gian — Test chéo):** Tự test xong mới mở PR → 1 bạn khác kéo về test chéo (Happy case, nhập bậy `400`, chặn quyền `401/403`, SQLi/XSS, Responsive ~375px) trước khi cho Merge vào `dev`. Đến Sprint 7, cả 3 cùng chạy bộ Test Case tổng thể và log `Bug` trên Jira.

### Bảng chia trách nhiệm tham khảo

| Thành viên | Mũ vận hành (nhẹ) | Cụm tính năng khởi đầu (FE + BE) | Test chéo (QA) | Tài liệu & Báo cáo |
|---|---|---|---|---|
| **TV1 (Lead nhẹ — Scrum Master / Git Keeper)** | Chủ trì họp 15p (2–3 buổi/tuần), nhắc kéo thẻ Jira, giữ quyền merge `dev → main` trước buổi demo thầy | **Cụm 1:** M1 Auth/Hồ sơ (JWT, Refresh, Đổi MK, Google OAuth) + M7 Admin cơ bản + M12 Docker Deploy | Test **Cụm 2** (của TV2) | Tự viết đặc tả, API Docs, Test Case & chụp minh chứng cho phần mình làm |
| **TV2 (UI / Figma Keeper)** | Giữ file **Figma** chung, thống nhất màu sắc/font/nút bấm toàn web | **Cụm 2:** M2 Đa Ví + M3 Danh mục 2 cấp + M4 Giao dịch Thu/Chi/Chuyển khoản nội bộ (ACID) | Test **Cụm 3** (của TV3) | Như trên |
| **TV3 (DB / API Keeper)** | Giữ **sơ đồ ERD & migration DB** thống nhất (tránh sửa đè), quản lý bộ **Postman Collection** chung | **Cụm 3:** M5 Ngân sách & Cảnh báo (`notifications`) + M6 Dashboard biểu đồ + M9/M10/M11 Webhook, Hàng chờ `pending`, Import/Export CSV | Test **Cụm 1** (của TV1) | Như trên |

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
- [ ] Gán tên thật (**Nguyễn Vân Anh / Dương Đình Duy Tân / Bùi Mạnh Huy**) vào 3 cột **TV1 / TV2 / TV3** ở mục 5.
- [ ] Chốt lịch họp online cố định trong tuần (vd: 21h thứ 2–4–6, 15 phút).
- [ ] Thống nhất ai tạo **Jira**, ai tạo **GitHub Repo**, ai tạo **Figma**, ai đăng ký thử **SePay/Casso** (cho Phase 2).

### Báo cáo giảng viên (Thứ 2 28/12/2026)
- [ ] Xác nhận đề tài chính thức là **`CNTT2026-065` — Website quản lý tài chính cá nhân** (mẫu Phòng khám Chúc Từ chỉ để tham khảo cấu trúc).
- [ ] Trình bày **kế hoạch 6 bước × Scrum** từ 23/12/2026 → 21/03/2027 (chốt Alpha trước Tết 31/01, Phase 2 Webhook/CSV/OAuth sau Tết).
- [ ] Hỏi thầy xác nhận **mốc nộp báo cáo các đợt** có điều chỉnh theo ngày bắt đầu họp thực tập 23/12 hay không.
- [ ] Hỏi thầy về việc dùng **Webhook SePay/Casso (kèm Postman test payload)** có đạt yêu cầu demo thực tế không.

---

## 7. Nhắc nhỏ: Chụp minh chứng ngay từ đầu cho Báo cáo TTTN
Tạo 1 thư mục ảnh riêng theo từng tuần (ngoài GitHub, trong `BaoCaoMoiTuan/`) để lưu:
* Ảnh bảng **Jira** (Sprint, Backlog, Board kéo thả).
* Ảnh **GitHub** (danh sách nhánh, Pull Request có review, biểu đồ commit từng người).
* Ảnh **Figma** (wireframe & UI hoàn chỉnh).
* Ảnh **Swagger / Postman** (test API thành công & test lỗi `400`/`401`/SQLi/XSS/Webhook).
* Ảnh **Docker / Deploy live** & màn hình web trên điện thoại/máy tính.
