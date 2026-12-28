# 02. Thiết kế Cơ sở Dữ liệu (ERD), Use Case & Hợp đồng API

> **Ghi chú cho người mới:** Đây là "bản vẽ chung" để **Backend (BE)** và **Frontend (FE)** làm việc **song song trên 2 nhánh khác nhau mà vẫn khớp 100%**.  
> FE dựng giao diện bằng dữ liệu giả (*mock data*) có cấu trúc giống đúng JSON ở mục 4; khi BE làm xong API và đẩy lên nhánh `dev`, FE chỉ cần đổi sang gọi URL thật là dữ liệu tự chạy!

---

## 1. Sơ đồ Use Case Tổng quát

```mermaid
flowchart LR
    Guest(["Khách chưa đăng nhập"])
    User(["Người dùng (User)"])
    Admin(["Quản trị viên (Admin)"])
    Bank(["Bank Webhook (SePay/Casso)"])

    subgraph Sys["Hệ thống Quản lý Tài chính Cá nhân"]
        UC1["Đăng ký / Đăng nhập (Email, Google)"]
        UC2["Xác thực Email / Quên & Đổi mật khẩu"]
        UC3["Quản lý Hồ sơ & Chu kỳ tài chính"]
        UC4["Quản lý Đa Ví (4 loại)"]
        UC5["Quản lý Danh mục 2 cấp"]
        UC6["Quản lý Giao dịch Thu / Chi / Chuyển khoản"]
        UC7["Duyệt giao dịch Pending & Gợi ý danh mục"]
        UC8["Quản lý Ngân sách & Xem cảnh báo"]
        UC9["Xem Dashboard & Báo cáo / Xuất Excel"]
        UC10["Import sao kê CSV / Excel"]
        UC11["Nhận biến động số dư (Webhook)"]
        UC12["Quản lý User & Danh mục mặc định"]
        UC13["Xem thống kê tổng quan hệ thống"]
    end

    Guest --> UC1
    Guest --> UC2
    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC5
    User --> UC6
    User --> UC7
    User --> UC8
    User --> UC9
    User --> UC10
    Bank --> UC11
    Admin --> UC12
    Admin --> UC13
```

---

## 2. Sơ đồ Cơ sở Dữ liệu (ERD — 11 bảng chuẩn)

> **Lưu ý:** Kiểu dữ liệu viết theo chuẩn **PostgreSQL** (nhóm đã chốt **PA1: React/TypeScript + Python FastAPI + PostgreSQL**).

```mermaid
erDiagram
    USERS ||--o{ AUTH_IDENTITIES : "co phuong thuc dang nhap"
    USERS ||--o{ USER_SESSIONS : "co phien dang nhap"
    USERS ||--o{ AUTH_TOKENS : "co token email/reset"
    USERS ||--o{ WALLETS : "so huu"
    USERS ||--o{ CATEGORIES : "tao rieng"
    USERS ||--o{ TRANSACTIONS : "ghi nhan"
    USERS ||--o{ BUDGETS : "dat han muc"
    USERS ||--o{ CATEGORY_RULES : "cau hinh"
    USERS ||--o{ NOTIFICATIONS : "nhan"

    CATEGORIES ||--o{ CATEGORIES : "cha - con"
    CATEGORIES ||--o{ TRANSACTIONS : "phan loai"
    CATEGORIES ||--o{ BUDGETS : "ap dung"
    CATEGORIES ||--o{ CATEGORY_RULES : "goi y"

    WALLETS ||--o{ TRANSACTIONS : "vi nguon"
    WALLETS ||--o{ TRANSACTIONS : "vi dich (transfer)"
    WALLETS ||--o{ WEBHOOK_LOGS : "map qua STK"

    USERS {
        uuid id PK
        string email UK
        string password_hash "nullable neu chi dung Google"
        timestamp email_verified_at "nullable"
        string full_name
        string avatar_url "nullable"
        string role "user | admin"
        int cycle_start_day "1-28, default 1"
        int default_warn_percent "default 80"
        string theme "light | dark"
        boolean is_active
        timestamp created_at
    }
    AUTH_IDENTITIES {
        uuid id PK
        uuid user_id FK
        string provider "google"
        string provider_user_id "sub tu Google"
        string provider_email
        timestamp created_at
    }
    USER_SESSIONS {
        uuid id PK
        uuid user_id FK
        string refresh_token_hash UK
        string device_info "nullable"
        timestamp expires_at
        timestamp revoked_at "nullable"
        timestamp created_at
    }
    AUTH_TOKENS {
        uuid id PK
        uuid user_id FK
        string purpose "verify_email | reset_password"
        string token_hash UK
        timestamp expires_at
        timestamp used_at "nullable"
    }
    WALLETS {
        uuid id PK
        uuid user_id FK
        string name
        string type "cash | bank | ewallet | savings"
        string bank_code "nullable (VCB, MB, ACB...)"
        string account_number "nullable (de map webhook)"
        bigint opening_balance "default 0"
        bigint current_balance "VND nguyen"
        boolean is_archived
        timestamp created_at
    }
    CATEGORIES {
        uuid id PK
        uuid user_id FK "nullable = mac dinh he thong"
        uuid parent_id FK "nullable = danh muc cha"
        string name
        string type "income | expense"
        string icon
        string color
        boolean is_archived
    }
    TRANSACTIONS {
        uuid id PK
        uuid user_id FK
        uuid wallet_id FK
        uuid to_wallet_id FK "chi dung khi type=transfer"
        uuid category_id FK "nullable khi transfer/pending"
        uuid suggested_category_id FK "nullable, goi y tu rule/AI"
        string type "income | expense | transfer"
        bigint amount "> 0 (VND)"
        string status "confirmed | pending"
        string source "manual | webhook | csv"
        string external_ref "nullable, chong trung"
        date occurred_at
        text note
        timestamp created_at
    }
    BUDGETS {
        uuid id PK
        uuid user_id FK
        uuid category_id FK "nullable = tong chi chu ky"
        int month "1-12"
        int year
        bigint limit_amount "> 0"
        int warn_percent "default 80"
    }
    CATEGORY_RULES {
        uuid id PK
        uuid user_id FK
        string keyword "vd: COM TRUA, GRAB, SHOPPE"
        uuid category_id FK
        int priority
        boolean is_active
    }
    NOTIFICATIONS {
        uuid id PK
        uuid user_id FK
        string type "budget_warn | budget_exceeded | budget_pace | webhook_pending"
        string title
        text message
        string dedup_key "nullable, chong spam cung muc"
        boolean is_read
        timestamp created_at
    }
    WEBHOOK_LOGS {
        uuid id PK
        uuid wallet_id FK "nullable neu chua map STK"
        string provider "sepay | casso"
        string external_ref UK "UNIQUE chong trung"
        jsonb raw_payload
        string status "processed | ignored | failed"
        text error_message "nullable"
        timestamp received_at
    }
```

### Ràng buộc & Index quan trọng cần nhớ khi tạo Migration
* `AUTH_IDENTITIES`: UNIQUE `(provider, provider_user_id)`.
* `TRANSACTIONS`: Index `(user_id, occurred_at DESC)`, Index `(user_id, status)`, Partial UNIQUE `(user_id, source, external_ref)` khi `external_ref IS NOT NULL`.
* `BUDGETS`: UNIQUE `(user_id, category_id, month, year)` *(xử lý cẩn thận trường hợp `category_id IS NULL` cho tổng tháng)*.
* `WEBHOOK_LOGS`: UNIQUE `(provider, external_ref)`.
* `NOTIFICATIONS`: Index `(user_id, is_read, created_at DESC)`, UNIQUE `(user_id, dedup_key)` khi `dedup_key IS NOT NULL`.

---

## 3. Luồng nghiệp vụ quan trọng (Sequence rút gọn)

### 3.1. Luồng Webhook ngân hàng → Hàng chờ duyệt (`pending`)
```mermaid
sequenceDiagram
    participant Bank as SePay / Casso
    participant API as Backend API
    participant DB as Database
    participant Rule as Rule / AI Gợi ý
    participant User as Người dùng (FE)

    Bank->>API: POST /api/v1/webhooks/bank (API Key + JSON)
    API->>API: Kiểm tra API Key hợp lệ
    API->>DB: Ghi webhook_logs (check UNIQUE external_ref)
    alt Trùng external_ref
        API-->>Bank: 200 OK (bỏ qua, không cộng trùng)
    else Giao dịch mới
        API->>DB: Tìm ví theo account_number
        API->>Rule: Gợi ý danh mục từ nội dung chuyển khoản
        API->>DB: Tạo transaction (status=pending, suggested_category_id)
        API->>DB: Tạo notification (webhook_pending)
        API-->>Bank: 200 OK
    end
    User->>API: POST /api/v1/transactions/:id/confirm
    API->>DB: (ACID) Chuyển status=confirmed, cập nhật current_balance, kiểm tra cảnh báo ngân sách
    API-->>User: 200 OK (báo cáo & biểu đồ tự cập nhật)
```

---

## 4. Hợp đồng API nháp (API Contract v1)

* **Base URL:** `/api/v1`
* **Xác thực:** Header `Authorization: Bearer <access_token>` (riêng `refresh` dùng `HttpOnly` cookie, và `/webhooks/bank` dùng Header API Key).
* **Định dạng lỗi thống nhất:**
  ```json
  {
    "error": {
      "code": "VALIDATION_ERROR",
      "message": "Số tiền phải lớn hơn 0",
      "details": { "amount": ["Must be greater than 0"] }
    }
  }
  ```

### Danh sách Endpoint theo module

| Module | Method & Path | Mô tả ngắn | Phase |
|---|---|---|---|
| **Auth** | `POST /auth/register` | Đăng ký bằng email + mật khẩu | 1 |
| | `POST /auth/login` | Đăng nhập → trả `access_token` + set `HttpOnly` cookie `refresh_token` | 1 |
| | `POST /auth/refresh` | Đổi cookie `refresh_token` lấy `access_token` mới | 1 |
| | `POST /auth/logout` | Thu hồi phiên hiện tại | 1 |
| | `POST /auth/logout-all` | Thu hồi tất cả phiên của user | 1 |
| | `POST /auth/google` | Nhận `id_token` Google → verify trực tiếp với Google → đăng nhập/gộp tài khoản | 2 |
| | `POST /auth/verify-email` | Xác nhận email qua token | 2 |
| | `POST /auth/forgot-password` | Gửi email đặt lại mật khẩu | 2 |
| | `POST /auth/reset-password` | Đặt lại mật khẩu bằng token 1 lần | 2 |
| **Me / Profile** | `GET /me` · `PATCH /me` | Lấy/cập nhật hồ sơ, `cycle_start_day`, `default_warn_percent`, `theme` | 1 |
| | `POST /me/change-password` | Đổi MK (hoặc đặt MK nếu tài khoản Google chưa có) | 1 |
| | `GET /me/sessions` · `DELETE /me/sessions/:id` | Xem & đăng xuất từng thiết bị | 1 |
| **Wallets** | `GET /wallets` · `POST /wallets` | Danh sách & tạo ví mới (4 loại + `opening_balance`) | 1 |
| | `PATCH /wallets/:id` · `DELETE /wallets/:id` | Sửa / ẩn ví (`is_archived = true`) | 1 |
| **Categories** | `GET /categories?type=expense` | Trả về cây danh mục cha – con (mặc định + riêng) | 1 |
| | `POST /categories` · `PATCH /categories/:id` · `DELETE /categories/:id` | Tạo / sửa / ẩn danh mục riêng | 1 |
| **Transactions** | `GET /transactions?month=&year=&wallet_id=&category_id=&type=&status=&q=&page=` | Danh sách có lọc, tìm kiếm, phân trang | 1 |
| | `POST /transactions` | Tạo giao dịch Thu hoặc Chi (`confirmed`) | 1 |
| | `POST /transactions/transfer` | Tạo chuyển khoản nội bộ (ACID, trừ ví nguồn + cộng ví đích) | 1 |
| | `PATCH /transactions/:id` · `DELETE /transactions/:id` | Sửa / xóa (cập nhật lại số dư + kiểm tra lại ngân sách) | 1 |
| | `POST /transactions/:id/confirm` | Duyệt giao dịch `pending` → `confirmed` (cho phép chọn lại danh mục) | 2 |
| | `POST /transactions/import-csv` | Upload sao kê CSV/Excel → đưa vào `pending` + gợi ý danh mục | 2 |
| **Budgets** | `GET /budgets?month=&year=` | Danh sách ngân sách kèm `spent_amount`, `percent`, `status`, `pace_warning` | 1 |
| | `POST /budgets` · `PATCH /budgets/:id` · `DELETE /budgets/:id` | Thiết lập / sửa / xóa ngân sách | 1 |
| **Dashboard & Reports** | `GET /dashboard/summary?month=&year=` | 4 thẻ KPI: `total_income`, `total_expense`, `net_balance`, `budget_used_percent` | 1 |
| | `GET /dashboard/cashflow?year=` | Số liệu biểu đồ cột thu/chi 12 tháng | 1 |
| | `GET /dashboard/by-category?month=&year=&type=expense` | Số liệu biểu đồ tròn theo danh mục | 1 |
| | `GET /reports/export?month=&year=&format=xlsx` | Tải file Excel/CSV báo cáo chu kỳ tháng | 2 |
| **Notifications** | `GET /notifications?unread_only=` | Danh sách thông báo + số chưa đọc | 1 |
| | `PATCH /notifications/:id/read` · `PATCH /notifications/read-all` | Đánh dấu đã đọc | 1 |
| **Webhook & Rules** | `POST /webhooks/bank` | Nhận payload JSON từ SePay/Casso | 2 |
| | `GET /category-rules` · `POST /category-rules` · `DELETE /category-rules/:id` | Quản lý từ khóa tự gợi ý danh mục | 2 |
| **Admin** | `GET /admin/stats` | Thống kê tổng (user, giao dịch, ví) | 1 |
| | `GET /admin/users` · `PATCH /admin/users/:id/status` | Danh sách & khóa/mở tài khoản | 1 |
| | `POST /admin/categories` · `PATCH /admin/categories/:id` | Quản lý danh mục mặc định hệ thống | 1 |

### Ví dụ JSON thật cho 1 API (`GET /api/v1/transactions?month=12&year=2026&page=1`)
```json
{
  "summary": {
    "cycle_start": "2026-12-01",
    "cycle_end": "2026-12-31",
    "total_income": 6500000,
    "total_expense": 2350000,
    "pending_count": 2
  },
  "items": [
    {
      "id": "b1a7c2e0-...",
      "type": "expense",
      "amount": 45000,
      "status": "confirmed",
      "source": "manual",
      "wallet": { "id": "w1...", "name": "MoMo", "type": "ewallet" },
      "category": { "id": "c1...", "name": "Ăn trưa", "parent_name": "Ăn uống", "color": "#f97316" },
      "occurred_at": "2026-12-26",
      "note": "Cơm sườn gần trường"
    }
  ],
  "pagination": { "page": 1, "limit": 20, "total": 18 }
}
```
