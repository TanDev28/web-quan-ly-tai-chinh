# 02. Thiết kế Cơ sở Dữ liệu (ERD), Use Case & Hợp đồng API

> **CNTT2026-065 · Thiết kế v1 để đọc chéo và làm mẫu cho Sprint 2.** [SRS 01](01-phan-tich-nghiep-vu-srs.md) quy định nghiệp vụ. [Kế hoạch 03](03-ke-hoach-scrum-jira-git-va-stack.md) quy định mốc thực hiện. Các sơ đồ, API và JSON dưới đây mô tả thiết kế dự kiến cho FastAPI, PostgreSQL và React/TypeScript.

Nhóm giao diện (FE) dùng ví dụ mục 4 làm dữ liệu giả. Nhóm máy chủ (BE) đối chiếu từng tình huống ở mục 3 với tiêu chí chấp nhận của SRS. Khi kiểm thử, so cùng một bộ dữ liệu giữa sổ giao dịch, ví, ngân sách, Dashboard và tệp xuất.

## 1. Sơ đồ Use Case tổng quát

```mermaid
flowchart LR
    Guest(["Khách"])
    User(["Người dùng"])
    Admin(["Quản trị viên"])
    Bank(["Postman hoặc một nhà cung cấp đã xác minh"])

    subgraph Sys["Website quản lý tài chính cá nhân"]
        UC1["M1 · Đăng ký và đăng nhập"]
        UC2["M8 · Xác thực email, gửi lại mã, khôi phục, Google"]
        UC3["M1 · Hồ sơ, chu kỳ, mật khẩu và phiên"]
        UC4["M2 · Ví, lưu trữ, khôi phục và tổng số dư"]
        UC5["M3 · Danh mục hai cấp"]
        UC6["M4 · Thu, Chi, Chuyển và tra cứu lịch sử"]
        UC7["M10 · Từ khóa, duyệt, bỏ và kiểm tra nghi trùng"]
        UC8["M5 · Ngân sách, cảnh báo và thông báo"]
        UC9["M6 / M11 · Dashboard và xuất báo cáo theo kỳ"]
        UC10["M11 · Nhập mẫu CSV hoặc XLSX"]
        UC11["M9 · Xác thực, định tuyến và chống trùng"]
        UC12["M7 · Trạng thái tài khoản và danh mục chung"]
        UC13["M7 · Thống kê tổng hợp"]
        UC14["M10 · Chọn cặp webhook và xác nhận chuyển nội bộ"]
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
    User --> UC14
    Bank --> UC11
    Admin --> UC12
    Admin --> UC13
```

* **Phase 1** gồm M1–M7. Người dùng chỉ đọc và thao tác trên dữ liệu của mình, ngoài danh mục chung được phép dùng. Admin chỉ xem số đếm tổng hợp, quản lý trạng thái tài khoản và danh mục chung.
* **Phase 2** dùng Postman, dữ liệu giả, quy tắc từ khóa và một mẫu CSV/XLSX. M8 ưu tiên email trước Google. Mở đăng ký đại trà cần xác thực email. Thử ngân hàng thật còn cần xác minh kết nối thuộc chủ ví. AI và tự liên kết ngân hàng cho nhiều người dùng thuộc backlog.
* **M12** là tiêu chí vận hành ở SRS mục 6.3. Nghiệm thu bằng Docker Compose, HTTPS, khôi phục trên PostgreSQL riêng và đối chiếu dữ liệu. Không cần API quản trị sao lưu.

## 2. Sơ đồ cơ sở dữ liệu và ràng buộc PostgreSQL

### 2.1. ERD — 13 bảng (11 bảng nghiệp vụ và 2 bảng kỹ thuật)

Giữ 11 bảng của thiết kế ban đầu. Bổ sung `manual_requests` cho lần bấm Lưu và `ingest_keys` cho dấu nhận diện dữ liệu nhập. Hai bảng kỹ thuật không có màn hình hoặc API quản trị riêng.

Trong sơ đồ, `PK` là khóa chính, `FK` là khóa ngoại, `UK` là khóa duy nhất trên một trường. Mỗi đầu quan hệ có vòng tròn là tùy chọn. Khóa ghép và điều kiện áp dụng được mô tả ở mục 2.2. Tên bảng viết hoa trong sơ đồ tương ứng với tên viết thường trong PostgreSQL.

```mermaid
erDiagram
    USERS ||--o{ AUTH_IDENTITIES : "co phuong thuc dang nhap"
    USERS ||--o{ USER_SESSIONS : "co phien dang nhap"
    USERS ||--o{ AUTH_TOKENS : "co token email/reset"
    USERS ||--o{ WALLETS : "so huu"
    USERS |o--o{ CATEGORIES : "tao rieng"
    USERS ||--o{ TRANSACTIONS : "ghi nhan"
    USERS ||--o{ BUDGETS : "dat han muc"
    USERS ||--o{ CATEGORY_RULES : "cau hinh"
    USERS ||--o{ NOTIFICATIONS : "nhan"

    CATEGORIES |o--o{ CATEGORIES : "cha - con"
    CATEGORIES |o--o{ TRANSACTIONS : "phan loai"
    CATEGORIES |o--o{ TRANSACTIONS : "goi y"
    CATEGORIES |o--o{ BUDGETS : "ap dung"
    CATEGORIES ||--o{ CATEGORY_RULES : "goi y"

    WALLETS ||--o{ TRANSACTIONS : "vi nguon"
    WALLETS |o--o{ TRANSACTIONS : "vi dich (transfer)"
    WALLETS |o--o{ WEBHOOK_LOGS : "anh xa ket noi"
    TRANSACTIONS |o--o{ WEBHOOK_LOGS : "ket qua hien tai"
    USERS ||--o{ MANUAL_REQUESTS : "gui yeu cau"
    TRANSACTIONS |o--o| MANUAL_REQUESTS : "ket qua nhap tay"
    WALLETS ||--o{ INGEST_KEYS : "pham vi nhan dien"
    TRANSACTIONS |o--o{ INGEST_KEYS : "da nhan tu nguon"

    USERS {
        uuid id PK
        string email UK
        string password_hash "nullable neu chi dung Google"
        timestamptz email_verified_at "nullable"
        string full_name
        string avatar_url "nullable"
        string role "user | admin"
        int cycle_start_day "1-28, default 1"
        int default_warn_percent "default 80"
        string theme "light | dark"
        boolean is_active
        timestamptz created_at
    }
    AUTH_IDENTITIES {
        uuid id PK
        uuid user_id FK
        string provider "google"
        string provider_user_id "sub tu Google"
        string provider_email
        timestamptz created_at
    }
    USER_SESSIONS {
        uuid id PK
        uuid user_id FK
        string refresh_token_hash UK
        string device_info "nullable"
        timestamptz expires_at
        timestamptz revoked_at "nullable"
        timestamptz created_at
    }
    AUTH_TOKENS {
        uuid id PK
        uuid user_id FK
        string purpose "verify_email | reset_password"
        string token_hash UK
        timestamptz expires_at
        timestamptz used_at "nullable"
        timestamptz revoked_at "nullable"
    }
    WALLETS {
        uuid id PK
        uuid user_id FK
        string name
        string type "cash | bank | ewallet | savings"
        string bank_code "nullable (VCB, MB, ACB...)"
        string account_number "nullable (de map webhook)"
        string connection_ref "nullable, dinh danh ket noi"
        timestamptz bank_verified_at "nullable"
        timestamptz bank_revoked_at "nullable"
        bigint opening_balance "default 0"
        bigint current_balance "VND nguyen"
        boolean is_archived
        timestamptz created_at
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
        uuid suggested_category_id FK "nullable, goi y tu khoa"
        string type "income | expense | transfer"
        bigint amount "> 0 (VND)"
        string status "confirmed | pending"
        string source "manual | webhook | csv"
        string external_ref "nullable, tham chieu nguon"
        date occurred_at
        text note
        timestamptz created_at
    }
    BUDGETS {
        uuid id PK
        uuid user_id FK
        uuid category_id FK "nullable = tong chi chu ky"
        int month "1-12"
        int year
        bigint limit_amount "> 0"
        int warn_percent "1-99, lay tu ho so khi tao"
    }
    CATEGORY_RULES {
        uuid id PK
        uuid user_id FK
        string keyword "vd: COM TRUA, GRAB, SHOPEE"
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
        string dedup_key "ma chong lap thong bao"
        boolean is_read
        timestamptz created_at
    }
    WEBHOOK_LOGS {
        uuid id PK
        uuid wallet_id FK "nullable neu chua map STK"
        uuid transaction_id FK "nullable, giu log khi xoa"
        uuid original_transaction_id "nullable, ID dong ban dau"
        string provider "mock | sepay | casso"
        string event_scope "global hoac dinh danh ket noi"
        string external_ref "ma tung bien dong"
        timestamptz event_at "nullable neu chi co ngay"
        jsonb raw_payload
        string status "processed | ignored | failed"
        text error_message "nullable"
        timestamptz received_at
    }
    MANUAL_REQUESTS {
        uuid id PK
        uuid user_id FK
        uuid request_id "ma mot lan bam Luu"
        string request_fingerprint "duong dan va noi dung chuan hoa"
        uuid transaction_id FK, UK "nullable sau khi xoa"
        jsonb result "ket qua tao ban dau"
        timestamptz created_at
    }
    INGEST_KEYS {
        uuid id PK
        uuid wallet_id FK
        uuid transaction_id FK "nullable sau khi xoa"
        string key_type "bank_event | file_row"
        string key_value "ma co pham vi hoac tep va dong"
        timestamptz created_at
    }
```

### 2.2. Ràng buộc khi tạo migration

**Tài khoản và quyền truy cập (M1, M7, M8)**

* `users.email` duy nhất sau khi bỏ khoảng trắng hai đầu và chuyển về chữ thường. Họ tên không rỗng. `cycle_start_day` từ 1 đến 28, mặc định 1. `default_warn_percent` từ 1 đến 99, mặc định 80. `theme` nhận `light` hoặc `dark`. Tài khoản đăng ký luôn là `user`. Mật khẩu tối thiểu 8 ký tự, không tự cắt, chỉ lưu bản băm theo SRS mục 5.1.
* `auth_identities` có UNIQUE `(provider, provider_user_id)`. Với `auth_tokens`, khi cấp mã mới, thu hồi mã cũ cùng người và mục đích trước khi ghi mã thay thế. Chỉ cho dùng khi chưa hết hạn, `used_at` và `revoked_at` đều trống. Cập nhật kết quả và đánh dấu dùng trong cùng giao dịch DB.
* Mọi thao tác cá nhân dùng chủ từ phiên. Kiểm tra cả khóa ngoại trong giao dịch, quy tắc, ngân sách, tệp và thông báo. Cả hai ví phải thuộc cùng chủ. Danh mục và gợi ý chỉ thuộc chủ hoặc hệ thống. Không lấy `user_id` từ nội dung gửi lên để cấp quyền.

**Ví và danh mục (M2, M3, M7)**

* Ví có loại `cash`, `bank`, `ewallet` hoặc `savings`. Cho phép nhiều ví cùng loại. Tên ví đang hoạt động duy nhất theo chủ sau khi bỏ khoảng trắng thừa và chuyển về chữ thường. Kiểm tra cả khi khôi phục. Chặn đổi loại ví đã có giao dịch và chặn lưu trữ ví còn dòng chờ. Kiểm tra lại trạng thái ví trong lúc ghi để tránh vừa ẩn vừa nhận khoản mới.
* Trên `wallets`, dùng UNIQUE `(bank_code, account_number) WHERE bank_code IS NOT NULL AND account_number IS NOT NULL`. Nhập đủ hai trường hoặc để trống cả hai. Chuẩn hóa theo BR-06, giữ STK là chuỗi có số 0 đầu. Khóa áp dụng cả ví ẩn. Không gắn cặp thật chưa xác minh vào ví. `connection_ref` chỉ là định danh, không chứa khóa bí mật.
* Với kết nối thử, chỉ thay liên kết sau khi xác minh cả tài khoản và chủ kết nối, ghi `bank_verified_at` và kiểm tra trùng trong cùng lần lưu. Khi thu hồi ghi `bank_revoked_at`. Khi khôi phục ví kiểm tra lại trước khi nhận dữ liệu. Bản demo dùng định danh giả riêng, không dùng chung dữ liệu liên kết với môi trường thật.
* `categories.user_id IS NULL` là mục chung. `parent_id IS NULL` là mục gốc. Cha phải là gốc cùng loại và được phép dùng. Mục chung chỉ có cha chung. Không tạo vòng, cấp ba hoặc thay đổi loại/cha gây sai lịch sử, ngân sách, quy tắc hay nhánh con. Không xóa cứng ví hoặc danh mục.
* So tên danh mục đã chuẩn hóa trong cùng loại và cùng cha, kể cả cấp gốc. Kiểm tra phạm vi nhìn thấy của chủ khi tạo, đổi tên, chuyển cha hoặc khôi phục. Khi Admin tạo hoặc khôi phục mục chung chỉ so với mục chung. Nếu trùng tên riêng đã tồn tại, giữ cả hai và gắn nhãn. Trạng thái ẩn của cha chặn chọn cả nhánh nhưng không ghi đè `is_archived` của từng con.

**Giao dịch, ngân sách và thông báo (M4–M6, M10)**

| Đối tượng | Ràng buộc |
|---|---|
| `transactions` | `amount > 0`, số nguyên VNĐ. `manual` tạo `confirmed`. `webhook` và `csv` tạo `pending`. Chỉ máy chủ đặt `source`, `status`, `external_ref`. Số dư ví có thể âm. |
| `income`, `expense` | Không có `to_wallet_id`. Khi ghi sổ phải có `category_id` đúng loại. Dòng chờ có thể thiếu danh mục. `suggested_category_id` không tự trở thành quyết định của người dùng. |
| `transfer` | Đã ghi sổ, `wallet_id != to_wallet_id`, bắt buộc có ví đích, cả hai trường danh mục để trống. Nguồn là `manual` hoặc `webhook` sau ghép. |
| `budgets` | `limit_amount > 0`, tháng 1–12. Chỉ nhận cha loại Chi hoặc để trống cho ngân sách tổng. Hạn mức nhóm độc lập với tổng. Khi tạo, sao chép ngưỡng hồ sơ nếu người dùng không chỉ định. |
| Ngân sách duy nhất | Hai chỉ mục UNIQUE có điều kiện. Dùng `(user_id, month, year) WHERE category_id IS NULL` cho tổng và `(user_id, category_id, month, year) WHERE category_id IS NOT NULL` cho nhóm. |
| `notifications` | UNIQUE `(user_id, dedup_key)`. Khóa ngân sách ghép loại, ID cha hoặc `total` và nhãn kỳ, ví dụ `budget_warn:total:2026-12`. Không dùng ID ngân sách dễ thay đổi khi tạo lại. Khóa thông báo dòng chờ dùng `webhook_pending` và ID log. |
| Chỉ mục tra cứu | Giao dịch theo `(user_id, occurred_at DESC)`, `(user_id, status)`, `wallet_id`, `to_wallet_id`, `category_id`. Thông báo theo `(user_id, is_read, created_at DESC)`. |

### 2.3. Phân biệt các khóa chống trùng

| Bảng | Khóa và vòng đời |
|---|---|
| `manual_requests` | UNIQUE `(user_id, request_id)`. Mỗi lần tạo độc lập có một mã mới, kể cả khi nội dung giống nhau. Lưu dấu của đường dẫn và dữ liệu, kết quả tạo cùng liên kết duy nhất đến giao dịch. Nếu hoàn tác, không giữ mã đã tiêu thụ. Khi xóa giao dịch, giữ kết quả tạo để yêu cầu lặp không tạo lại. |
| `webhook_logs` | Trong demo, UNIQUE `(provider, external_ref)` với `event_scope` cố định là `global`. Nếu nhà cung cấp chỉ bảo đảm duy nhất theo kết nối, **thay** bằng UNIQUE `(provider, event_scope, external_ref)` trước khi tích hợp. Dùng ID từng biến động, không dùng mã chuyển tiền chung cho hai chiều. |
| `ingest_keys` | UNIQUE `(wallet_id, key_type, key_value)`. `bank_event` dùng phạm vi và mã ngân hàng mà cả hai nguồn thực sự đối chiếu được. `file_row` dùng dấu nhận diện nội dung tệp và vị trí dòng. Một giao dịch có thể có nhiều khóa. Lưu dấu dòng tệp kể cả khi nhận ra đã có cùng mã ngân hàng. |

* Ghi khóa và kết quả trong cùng giao dịch DB. Khi có hai yêu cầu đồng thời, chỉ một lần ghi được phép thành công. `transactions.external_ref` để tra cứu nguồn, không dùng khóa `(user_id, source, external_ref)` làm căn cứ loại trùng giữa tệp và webhook. Chỉ đối chiếu tự động qua mã chung khi cùng phạm vi và nguồn đã xác thực được mã. Mã do người dùng tự nhập chưa đủ để bỏ một khoản ngân hàng.
* Khi ghép, giữ ID dòng đi cho kết quả, chuyển **cả hai** log và mọi dấu nhận diện của hai chiều về cùng ID trước khi loại dòng đến. Giữ `wallet_id` gốc trên từng log và dấu nhận diện. `original_transaction_id` lưu ID ban đầu, không phải khóa ngoại, để phân biệt yêu cầu gộp lặp với ID không thuộc quyền.
* Khi bỏ hoặc xóa, các liên kết `transaction_id` trong ba bảng dùng `ON DELETE SET NULL`. Giữ nguyên khóa, `original_transaction_id` và trạng thái log. Chỉ đối chiếu các ID gốc trong phạm vi chủ ví. Không đưa bản ghi kỹ thuật vào thống kê giao dịch. Không đưa dữ liệu thô hay bản sao kết quả vào API Admin.

## 3. Luồng nghiệp vụ quan trọng

### 3.1. Nhận webhook và đưa vào hàng chờ (BR-05, BR-06)

```mermaid
sequenceDiagram
    participant Bank as Postman hoặc nhà cung cấp
    participant API as FastAPI
    participant DB as PostgreSQL
    Bank->>API: POST /api/v1/webhooks/bank
    API->>API: Kiểm tra nguồn, giới hạn tần suất và dữ liệu
    alt Không hợp lệ
        API-->>Bank: 401 sai khóa, 400 sai dữ liệu hoặc 429 quá giới hạn
    else Sự kiện hợp lệ
        API->>DB: Kiểm tra khóa sự kiện và trạng thái log
        alt Đã processed hoặc ignored
            API-->>Bank: 200, không xử lý lại
        else Sự kiện mới hoặc thử lại failed
            API->>DB: Đối chiếu kết nối, ngân hàng, STK và ví hoạt động
            alt Không khớp hoặc bị thu hồi
                API->>DB: Ghi ignored, không tạo dòng chờ
                API-->>Bank: 200
            else Đúng ví và kết nối
                API->>DB: Đối chiếu mã tin cậy với dữ liệu đã nhận
                alt Trùng chắc chắn với nguồn khác
                    API->>DB: Ghi ignored, giữ dấu sự kiện
                else Chưa có bằng chứng trùng chắc chắn
                    API->>DB: Cùng lưu processed, pending, dấu nhận diện và thông báo
                end
                API-->>Bank: 200 sau khi lưu thành công
            end
        end
    end
```

* Lấy nhà cung cấp từ kết nối đã xác thực. Dữ liệu giả lập và dữ liệu thật dùng môi trường tách biệt. Không nhận sự kiện thật chỉ vì STK nhập tay trùng với payload. Xác minh lại khi đổi thông tin hoặc khôi phục ví. Giữ liên kết cũ nếu đổi thất bại.
* Nếu tài khoản bị khóa thông thường và kết nối còn hiệu lực, chỉ tạo dòng chờ. Nếu nghi bị chiếm quyền hoặc đã thu hồi kết nối, dừng nhận. Sự kiện `ignored` trước khi liên kết không tự tạo giao dịch khi gửi lại.
* Lỗi tạm thời trong nhánh ghi phải hoàn tác toàn bộ, ghi `failed` nếu có thể và trả `5xx`. Khi thử lại, chỉ một yêu cầu được phép chuyển sự kiện sang trạng thái cuối. Không ghi đè log đã thành công. Một lần gửi lại không nhân đôi thông báo.
* Sự kiện có ngày tương lai hoặc thời gian không nhất quán phải được kiểm tra trước khi ghi sổ. Giữ nguyên thời điểm gốc. Nếu chỉ có ngày hợp lệ, cho đối chiếu thủ công, không ghép theo giờ nhận.

### 3.2. Tạo giao dịch thủ công và xử lý gửi lặp (BR-01–BR-03)

```mermaid
sequenceDiagram
    actor U as Người dùng
    participant FE as React
    participant API as FastAPI
    participant DB as PostgreSQL
    U->>FE: Bấm Lưu
    FE->>API: POST Thu, Chi hoặc Chuyển kèm mã yêu cầu
    API->>DB: Kiểm tra người dùng và mã trong cùng giao dịch DB
    alt Đã lưu cùng yêu cầu
        API-->>FE: Trả lại kết quả trước, không ghi thêm
    else Mã đã dùng cho nội dung khác
        API-->>FE: 409
    else Lần đầu
        API->>DB: Kiểm tra ví, danh mục, số tiền và ngày
        API->>DB: Ghi sổ, cập nhật ví, ngân sách và kết quả yêu cầu
        alt Cùng thành công
            DB-->>API: Commit
            API-->>FE: 201, trả giao dịch đã ghi
        else Lỗi giữa chừng
            DB-->>API: Rollback toàn bộ
            API-->>FE: Trả lỗi, cho thử lại sau khi hoàn tác
        end
    end
```

Khi sửa, đảo tác động cũ trước khi áp dụng dữ liệu mới. Khi xóa chỉ đảo tác động đang có. Khóa các ví liên quan theo thứ tự ID ổn định. Cập nhật đủ ví nguồn và đích, nhóm và kỳ cũ/mới theo BR-03, BR-07. Chuyển khoản luôn là một dòng. Nếu âm vẫn lưu, giao diện cảnh báo vàng. Số dư ban đầu không tính là Thu. Điều chỉnh số dư ban đầu chỉ cộng phần chênh lệch theo BR-03. Phí là khoản Chi riêng, hoàn tiền là khoản Thu riêng.

### 3.3. Duyệt, bỏ hoặc ghép từ hàng chờ (BR-02, BR-05)

```mermaid
sequenceDiagram
    actor U as Chủ ví
    participant API as FastAPI
    participant DB as PostgreSQL
    U->>API: Xem hàng chờ
    API->>DB: Tìm khoản nghi trùng và cặp phù hợp trước phân trang
    API-->>U: Dòng chờ, gợi ý danh mục và các lựa chọn
    U->>API: Chọn duyệt, bỏ hoặc ghép một cặp
    API->>DB: Khóa các dòng liên quan, kiểm tra chủ và trạng thái
    alt Ngoài quyền hoặc trạng thái đã đổi
        API-->>U: 404 hoặc 409, giữ nguyên sổ
    else Bỏ dòng còn chờ
        API->>DB: Bỏ dòng, giữ dấu trùng, không đảo tiền
        API-->>U: 204
    else Duyệt hoặc ghép
        API->>DB: Kiểm tra lại các điều kiện và khoản đối chiếu
        alt Dữ liệu sai hoặc cần người dùng xem lại
            API-->>U: 400 hoặc 409, chưa ghi sổ
        else Hợp lệ
            API->>DB: Ghi một giao dịch, cập nhật ví và thông báo cùng lúc
            API-->>U: 200 và giao dịch đã ghi
        end
    end
```

* **Duyệt** chỉ dùng danh mục đang hoạt động, đúng loại, thuộc chủ hoặc là mục chung. Kiểm tra lại cả cha. Chạy lại phép tính ngân sách khi có khoản Chi.
* **Ghép** chỉ xét hai dòng `webhook` còn `pending` của cùng chủ, hai ví khác nhau, ngược chiều, cùng tiền và lệch giờ ngân hàng tối đa 15 phút, kể cả qua nửa đêm. Không tự ghép. Nếu có nhiều lựa chọn, chỉ xử lý cặp người dùng xác nhận. Sau khi ghép còn một `transfer` đã ghi theo ngày dòng đi, không có danh mục. Hai log vẫn trỏ về kết quả. Không cộng Thu/Chi hay ngân sách.
* **Ngoại lệ** gồm thiếu một chiều, số tiền lệch do phí gộp, đã duyệt riêng hoặc nguồn tệp. Dùng quy trình thủ công trong BR-02. Không dùng gợi ý để sửa số tiền gốc.
* Khi duyệt, bỏ hoặc ghép, đánh dấu các thông báo `webhook_pending` liên quan đã đọc, không mời duyệt lại. Nếu lỗi giữa chừng, giữ trạng thái trước thao tác.

## 4. Hợp đồng API v1 — bản thiết kế

### 4.1. Quy ước chung

* Đường dẫn bắt đầu bằng `/api/v1`. `:id` là UUID của tài nguyên. Mặc định dùng JSON. Ngoại lệ là tải tệp lên và nhận tệp báo cáo. Máy chủ chỉ chấp nhận các trường được phép.
* **Tiền** lưu số nguyên VNĐ trong PostgreSQL. Để FE đọc chính xác cả miền `BIGINT`, mọi trường tiền trong JSON, kể cả số tổng, dùng **chuỗi chữ số thập phân** không dấu phân cách, có dấu trừ khi được phép âm. Ví dụ `"45000"`, `"-20000"`. Kiểm tra đầu vào và kết quả cập nhật, không làm tròn. Số đếm và phần trăm dùng số JSON.
* **Thời gian** dùng ngày `YYYY-MM-DD` và thời điểm ISO 8601 kèm múi giờ. Quy đổi về `Asia/Ho_Chi_Minh` theo BR-09. Chọn kỳ bằng `month` (1–12) và `year` của ngày bắt đầu. Hai đầu `cycle_start` và `cycle_end` đều được tính. Ví dụ ngày bắt đầu 25 thì kỳ 12/2026 gồm 25/12/2026 đến 24/01/2027.
* **Thành công** trả `200` khi đọc, cập nhật, duyệt, ghép hoặc nhận webhook. Tạo tài nguyên trả `201`. Xóa hoặc đăng xuất thành công không có nội dung trả `204`. Các `GET` chỉ đọc, không tạo thông báo.
* **Xác thực** dùng `Authorization: Bearer <access_token>` cho API cá nhân và Admin. Đăng ký, đăng nhập, xác minh, khôi phục và đăng nhập Google dùng thông tin xác thực của từng luồng. Làm mới dùng cookie. Webhook giả lập dùng `X-API-Key`. Kiểm tra quyền trên từng ID, cả trong bộ lọc, tệp xuất và yêu cầu ghép.
* Tên ví và danh mục có nội dung sau chuẩn hóa, tối đa 100 ký tự. Ghi chú tối đa 1.000 ký tự. Không ghi bí mật, nội dung chuyển khoản hay STK đầy đủ vào nhật ký ứng dụng. Giới hạn tần suất theo SRS mục 5.1.

| HTTP | Mã lỗi tiêu biểu | FE xử lý |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Hiện lỗi đúng trường. Chuẩn hóa lỗi kiểm tra đầu vào của FastAPI về cùng cấu trúc. |
| 401 | `UNAUTHORIZED` | Thông tin đăng nhập, mã truy cập, cookie hoặc khóa webhook không hợp lệ. Chỉ thử làm mới nếu phiên còn hiệu lực. |
| 403 | `FORBIDDEN` | Thiếu vai trò, tài khoản bị khóa hoặc sửa danh mục chung qua API cá nhân. |
| 404 | `NOT_FOUND` | Không tồn tại hoặc ngoài phạm vi sở hữu. Không trả thông tin của chủ khác. |
| 409 | `DUPLICATE`, `REQUEST_CONFLICT`, `STATE_CONFLICT`, `REVIEW_REQUIRED` | Trùng, dùng lại mã với dữ liệu khác, trạng thái thay đổi hoặc cần xem lại khoản nghi trùng. Không tự gửi lại thao tác ghi. |
| 429 | `RATE_LIMITED` | Dừng gửi liên tục và thử lại sau. |
| 5xx | `SERVER_ERROR` | Lỗi tạm thời. Áp dụng quy tắc gửi lại ở mục 3, không hiển thị chi tiết nội bộ. |

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Số tiền phải lớn hơn 0",
    "details": { "amount": ["Nhập số nguyên VNĐ lớn hơn 0."] }
  }
}
```

### 4.2. Danh sách endpoint theo module

Phase biểu thị giai đoạn dự kiến. Phạm vi bắt buộc và có điều kiện theo SRS mục 2.2.

| Module | Method & Path | Mô tả ngắn | Phase |
|---|---|---|---|
| **Auth** | `POST /auth/register` | Nhận `full_name`, `email`, `password`. Máy chủ gán vai trò `user`. | 1 |
| | `POST /auth/login` | Email và mật khẩu → `access_token` và cookie `refresh_token`. | 1 |
| | `POST /auth/refresh` | Kiểm tra cookie và phiên còn hiệu lực, trả mã truy cập mới. | 1 |
| | `POST /auth/logout` | Thu hồi phiên hiện tại, xóa cookie. | 1 |
| | `POST /auth/logout-all` | Thu hồi tất cả phiên kể cả hiện tại. | 1 |
| | `POST /auth/google` | Xác minh `id_token` với Google và đối chiếu danh tính theo BR-08. | 2 |
| | `POST /auth/verify-email` | Gửi lại mã hoặc xác minh bằng mã mới nhất cho tài khoản cũ và mới. | 2 |
| | `POST /auth/forgot-password` | Nhận email, trả phản hồi chung dù tài khoản có tồn tại hay không. | 2 |
| | `POST /auth/reset-password` | Nhận `token`, `new_password`. Dùng mã một lần và thu hồi phiên cũ. | 2 |
| **Me / Profile** | `GET /me` · `PATCH /me` | Đọc/sửa `full_name`, `avatar_url`, `theme`, `cycle_start_day`, `default_warn_percent`. | 1 |
| | `POST /me/change-password` | Đổi mật khẩu bằng mật khẩu cũ. Đặt lần đầu với Google khi có M8. | 1 |
| | `GET /me/sessions` · `DELETE /me/sessions/:id` | Liệt kê thiết bị và thu hồi riêng một phiên của chủ tài khoản. | 1 |
| **Wallets** | `GET /wallets` · `POST /wallets` | Danh sách, tổng mọi ví và phần lưu trữ. Tạo ví với `opening_balance`. | 1 |
| | `PATCH /wallets/:id` · `DELETE /wallets/:id` | Sửa, khôi phục qua `PATCH` hoặc lưu trữ qua `DELETE`. | 1 |
| **Categories** | `GET /categories?type=expense` | Cây chung và riêng, lọc loại, hỗ trợ xem mục lưu trữ. | 1 |
| | `POST /categories` · `PATCH /categories/:id` · `DELETE /categories/:id` | Tạo, sửa, khôi phục hoặc ẩn mục riêng theo BR-04. | 1 |
| **Transactions** | `GET /transactions` | Lọc, tìm ghi chú, phân trang, trả tổng theo mục 4.4. | 1 |
| | `POST /transactions` | Tạo Thu/Chi nhập tay, yêu cầu `Idempotency-Key`. | 1 |
| | `POST /transactions/transfer` | Tạo một chuyển khoản, cùng quy tắc mã yêu cầu và hoàn tác. | 1 |
| | `PATCH /transactions/:id` · `DELETE /transactions/:id` | Sửa theo nguồn, xóa khoản đã ghi hoặc bỏ dòng chờ từ Phase 2. Cần `expected_status` khi xóa. | 1 |
| | `POST /transactions/:id/confirm` | Duyệt một dòng của mình, cho chọn hoặc đổi `category_id` trước khi ghi. | 2 |
| | `POST /transactions/merge-transfer` | Ghép hai dòng webhook theo BR-02, trả một chuyển khoản. | 2 |
| | `POST /transactions/import-csv` | Nhập CSV/XLSX vào ví chọn theo mẫu mục 4.5. | 2 |
| **Budgets** | `GET /budgets?month=&year=` | Theo kỳ, trả `spent_amount`, `percent`, `status` và `pace_warning`. | 1 |
| | `POST /budgets` · `PATCH /budgets/:id` · `DELETE /budgets/:id` | Đặt, sửa hoặc xóa hạn mức theo BR-07. Không xóa giao dịch. | 1 |
| **Dashboard & Reports** | `GET /dashboard/summary?month=&year=` | Bốn chỉ số theo kỳ. Từ Phase 2 kèm số chờ toàn bộ, tách khỏi bốn thẻ. | 1 |
| | `GET /dashboard/cashflow?year=` | Đủ 12 kỳ bắt đầu trong năm chọn. Kỳ trống trả số 0. | 1 |
| | `GET /dashboard/by-category?month=&year=&type=expense` | Gom chi trực tiếp và chi ở con theo cha, không đếm lặp. | 1 |
| | `GET /reports/export?month=&year=&format=xlsx` | Tệp `xlsx` hoặc `csv` chỉ gồm Thu/Chi đã ghi trong kỳ. | 2 |
| **Notifications** | `GET /notifications?unread_only=` | Thông báo của chủ tài khoản, gồm `unread_count` và `items`. | 1 |
| | `PATCH /notifications/:id/read` · `PATCH /notifications/read-all` | Đọc một hoặc tất cả. Đọc lại không giảm bộ đếm lần hai. | 1 |
| **Webhook & Rules** | `POST /webhooks/bank` | Nhận biến động giả lập có xác thực theo mục 3.1 và 4.5. | 2 |
| | `GET /category-rules` · `POST /category-rules` · `DELETE /category-rules/:id` | Xem, tạo, xóa quy tắc cá nhân. Dữ liệu gồm `keyword`, `category_id`, `priority` và `is_active`. | 2 |
| **Admin** | `GET /admin/stats` | Số người dùng, số ví, số dòng đã ghi và đang chờ riêng biệt. | 1 |
| | `GET /admin/users` · `PATCH /admin/users/:id/status` | Danh sách tối thiểu và khóa/mở theo `is_active`. | 1 |
| | `POST /admin/categories` · `PATCH /admin/categories/:id` | Tạo, sửa, ẩn hoặc khôi phục mục chung qua quyền Admin. | 1 |

### 4.3. Phiên, tài khoản, ví và danh mục

**M1, M7, M8.** Chuẩn hóa email, tên, mật khẩu và giới hạn theo SRS mục 5.1. Không nhận `role`, `is_active` từ đăng ký hoặc hồ sơ. Đổi ngày đầu kỳ cần cảnh báo trên giao diện rồi xác nhận trước khi gửi `PATCH /me`. Giữ ngày giao dịch và hạn mức theo nhãn, phân kỳ lại theo BR-09.

* JWT truy cập 15 phút gắn ID phiên. Mã làm mới 7 ngày nằm trong cookie `HttpOnly; Secure; SameSite=Lax`, chỉ lưu bản băm. Kiểm tra phiên, hạn, trạng thái tài khoản và nguồn yêu cầu dùng cookie. Khóa tài khoản thu hồi mọi phiên. Mở khóa yêu cầu đăng nhập mới.
* `POST /auth/verify-email` nhận `action=resend` và `email` để gửi lại, hoặc `action=verify` và `token` để xác nhận. Khi bật M8, gửi mã xác thực sau đăng ký. Mã email và đặt lại mật khẩu có hạn 15 phút, mỗi mục đích chỉ chấp nhận mã mới nhất, dùng một lần kể cả khi gửi đồng thời. Mã sai, cũ hoặc hết hạn trả `400`.
* Khi có Google, tra theo `sub` từ mã đã xác minh. Email trùng chỉ liên kết khi `email_verified=true` và đã xác minh quyền sở hữu tài khoản hiện tại. Yêu cầu xác thực lại khi tạo tài khoản Google mới hoặc đặt mật khẩu lần đầu. Không gán lại danh tính đã thuộc tài khoản khác (`409`).
* `POST /me/change-password` nhận `current_password` và `new_password`. Nếu `password_hash` trống, hiện “Đặt mật khẩu” và dùng bằng chứng Google mới của đúng danh tính thay cho mật khẩu cũ. Sau đặt, đổi hoặc đặt lại, thu hồi các phiên và mã đặt lại còn hiệu lực.
* Tạo Admin đầu tiên bằng bước khởi tạo an toàn. Không dùng mật khẩu mặc định công khai. Chặn tự khóa và khóa Admin hoạt động cuối cùng (`409`). Kiểm tra cả khi hai yêu cầu đến đồng thời. Danh sách quản trị chỉ cần `id`, `full_name`, `email`, `role`, `is_active`. `GET /admin/stats` trả `user_count`, `wallet_count`, `confirmed_count`, `pending_count`. Một chuyển khoản tính một lần. Không trả số dư, STK, token, nội dung giao dịch hay webhook cá nhân.

**M2, M3.** `GET /wallets` và `GET /categories` nhận `is_archived=false` mặc định hoặc `true` để xem mục lưu trữ. Màn hình Ví nhận `items`, `total_balance` (tất cả ví của chủ) và `archived_balance` (phần lưu trữ), luôn độc lập với bộ lọc và kỳ. Tạo ví nhận `name`, `type`, `opening_balance` và cặp ngân hàng tùy chọn theo BR-06. Không nhận `current_balance`. Ví âm có cảnh báo vàng.

Tạo danh mục nhận `name`, `type`, `parent_id`, `icon`, `color`. Khi ẩn cha, giữ trạng thái riêng của mỗi con. Cảnh báo Admin trước khi ẩn cha chung. `DELETE` ví hoặc danh mục riêng chỉ lưu trữ. Khôi phục dùng `PATCH` với `is_archived=false`. Admin dùng `PATCH /admin/categories/:id` để ẩn hoặc khôi phục mục chung. Nếu trùng tên khi khôi phục, trả `409` và giữ trạng thái ẩn để người dùng đổi tên.

### 4.4. Giao dịch, ngân sách và Dashboard

**Ghi sổ thủ công.** Cả hai API tạo giao dịch nhập tay yêu cầu header `Idempotency-Key` là UUID do FE tạo cho một lần bấm Lưu. FE khóa nút Lưu khi đang gửi. Nếu mất phản hồi, gửi lại đúng mã, đường dẫn và nội dung. Dùng lại mã với nội dung khác trả `409 REQUEST_CONFLICT`. Thiếu mã trả `400`. Hai lần nhập độc lập dùng hai mã khác nhau. Từ chối ngày tương lai khi ghi thủ công, sửa ngày hoặc nhập tệp.

| Tác vụ | Dữ liệu và kết quả |
|---|---|
| Tạo Thu/Chi | `type` là `income` hoặc `expense`, `wallet_id`, `category_id`, `amount`, `occurred_at`, `note` tùy chọn. Không có ví đích. |
| Chuyển nội bộ | `wallet_id`, `to_wallet_id`, `amount`, `occurred_at`, `note` tùy chọn. Máy chủ đặt `type=transfer`. Không gắn danh mục. |
| Sửa | Nhập tay cho phép sửa các trường nghiệp vụ nếu kết quả hợp lệ. Thu/Chi từ webhook hoặc tệp chỉ sửa `note`, `category_id`. Chuyển đã ghép chỉ sửa `note`. Sai trường trả `400`. Có thể giữ liên kết lịch sử, không chọn mới đối tượng ẩn. |
| Bỏ hoặc xóa | `DELETE /transactions/:id?expected_status=pending` để bỏ, `expected_status=confirmed` để xóa khỏi lịch sử và đảo số dư đúng một lần. Thiếu trạng thái trả `400`. Kiểm tra quyền rồi mới kiểm tra trạng thái ngay lúc ghi. Đã đổi trạng thái trả `409`, yêu cầu tải lại. |
| Ghi thành công | Trả giao dịch gồm `id`, loại, nguồn, trạng thái, thông tin ví, danh mục, tiền, ngày và ghi chú như mục 4.6. FE đọc lại các ví, hạn mức và báo cáo bị ảnh hưởng. |

**Danh sách.** `GET /transactions` nhận cặp `month`, `year` hoặc cặp `date_from`, `date_to` (tính cả hai đầu). Thiếu một đầu, đảo khoảng ngày hoặc trộn hai cách chọn trả `400`. Không giới hạn thời gian khi bỏ cả hai cặp. Với khoảng ngày, `cycle_start` và `cycle_end` trong kết quả là hai đầu khoảng lọc, để `null` khi không giới hạn.

* Kết hợp `wallet_id` (nguồn hoặc đích, không lặp), `category_id` (cha gồm các con, con chỉ chính nó), `type`, `status` và `q` tìm trong ghi chú. Sắp theo `occurred_at DESC, id DESC`. `page` từ 1, `limit` mặc định 20 và tối đa 100.
* `pagination.total` đếm tất cả kết quả khớp. `summary` tính trên toàn bộ tập sau lọc, trước phân trang. Tổng thu chi chỉ lấy `confirmed` đúng loại. `pending_count` đếm dòng chờ khớp bộ lọc. Không có kết quả trả `items: []` và các tổng bằng 0.
* `GET /transactions?status=pending` không truyền kỳ mở hàng chờ mọi kỳ. Tìm cặp cho mỗi dòng trên **toàn bộ** hàng chờ của chủ trước khi chia trang, kể cả dòng đối ứng nằm ở kỳ khác.

**Ngân sách và báo cáo.** Tạo ngân sách với `month`, `year`, `category_id` (cha Chi hoặc `null`), `limit_amount` và `warn_percent` tùy chọn. Áp dụng BR-07 kể cả khi xóa rồi tạo lại. Tính `spent_amount` theo ngày phát sinh, gồm chi trực tiếp và chi của con. Hạn mức tổng tính từng khoản một lần, kể cả khoản chưa có hạn mức nhóm.

* `percent` là tỷ lệ đã chi, không chặn ở 100%. `status` nhận `normal`, `budget_warn` (đạt ngưỡng đến dưới 100%) hoặc `budget_exceeded` (từ 100%). `pace_warning` độc lập, chỉ bật trong kỳ hiện tại khi đã qua ít nhất 3 ngày trọn vẹn và tỷ lệ chi cao hơn tỷ lệ ngày đã qua **trên** 20 điểm phần trăm. So trước khi làm tròn.
* Tính lại cả kỳ và nhóm cũ/mới khi thay đổi giao dịch, hạn mức hoặc chu kỳ. Đọc báo cáo không tạo thông báo. Chỉ phát thông báo trong kỳ hiện tại khi thao tác ghi phát hiện đủ điều kiện. Giữ lịch sử đã gửi.
* Dashboard trả `total_income`, `total_expense`, `net_balance` (chênh lệch thu chi, không gồm tiền đầu ví) và `budget_used_percent` của ngân sách tổng. Thiếu ngân sách tổng trả `null`. `pending_count_all` từ Phase 2 đếm hàng chờ toàn bộ, độc lập với kỳ. Tổng số dư hiện tại thuộc `GET /wallets`.
* Biểu đồ và tệp xuất dùng cùng cách phân kỳ. Tổng các lát chi bằng `total_expense`. Danh mục ẩn vẫn tham gia lịch sử. Danh sách gần nhất lấy `status=confirmed` của kỳ, có nhãn cho chuyển khoản.

### 4.5. Webhook, đối chiếu, duyệt và tệp dữ liệu

**Dữ liệu giả lập.** Gửi `POST /webhooks/bank` kèm khóa giả lập qua header. Ví dụ dưới đây dùng STK giả. Đây là dữ liệu nội bộ để thử bằng Postman, không phải định dạng cam kết của SePay hay Casso.

```json
{
  "external_ref": "demo-out-001",
  "bank_code": "VCB",
  "account_number": "001234",
  "direction": "out",
  "amount": "1000000",
  "event_at": "2026-12-25T23:55:00+07:00",
  "note": "Chuyen giua hai vi"
}
```

`out` thành `expense`, `in` thành `income`. Dùng ngày tại Việt Nam của `event_at` làm `occurred_at`. Nếu nguồn chỉ có ngày thì yêu cầu `occurred_at` và để `event_at` trống. Không lấy ngày nhận thay ngày phát sinh. Gửi tiếp `demo-in-001`, hướng `in`, ví khác cùng chủ, cùng tiền lúc `2026-12-26T00:10:00+07:00` để thử biên 15 phút. Lệch thêm một giây thì không ghép.

**Hàng chờ.** Từ khóa ưu tiên cao nhất trong các quy tắc còn hiệu lực của chủ ví được xét trước. Nếu đồng hạng khác danh mục, để người dùng chọn. Không có kết quả thì chọn tay. Chỉ gợi ý mục chung hoặc riêng hợp lệ và không tự duyệt.

| Trường trên dòng chờ | Cách sử dụng |
|---|---|
| `suggested_category_id` | Có thể trống. Khi duyệt, gửi `category_id` hợp lệ hoặc dùng mục đã chọn trước đó. |
| `transfer_candidates` | Danh sách đối ứng đủ điều kiện BR-02, mỗi phần tử gồm `id`, `wallet_id`, `amount`, `event_at`. CSV/XLSX luôn trả mảng rỗng. |
| `possible_duplicates` | Danh sách giao dịch cùng chủ giống ví, chiều, tiền và ngày, gồm ID, trạng thái và thông tin để đối chiếu. Xét cả hai chiều của chuyển khoản đã ghi, bỏ qua chính dòng đang xét. |
| `review_token` | Dấu nhận diện tập đối chiếu hiện tại của một dòng, gắn với chủ, ID và trạng thái những khoản liên quan. Khi có nghi trùng và người dùng chọn giữ, gửi lại dấu này trong yêu cầu duyệt. Với ghép, gửi `review_tokens` theo ID của từng dòng cần đối chiếu. |

Máy chủ kiểm tra trùng chắc chắn theo mục 2.3 trước khi tạo dòng. Nếu chỉ nghi trùng thì giữ dòng chờ. Trước khi duyệt hoặc ghép phải kiểm tra lại trong cùng thao tác ghi. Thiếu xác nhận cho khoản nghi trùng, xuất hiện khoản mới hoặc trạng thái đối chiếu thay đổi thì trả `409 REVIEW_REQUIRED` kèm thông tin mới trong `error.details`. FE hiển thị lại để người dùng **giữ hoặc bỏ**, không tự xác nhận. `review_token` không thay thế kiểm tra quyền và trạng thái.

**Ghép.** Ví dụ `POST /transactions/merge-transfer` khi không có khoản nghi trùng khác.

```json
{
  "out_transaction_id": "10000000-0000-4000-8000-000000000001",
  "in_transaction_id": "10000000-0000-4000-8000-000000000002"
}
```

Kết quả `200` bên dưới dùng cùng hai ví thử. Ngày báo cáo lấy theo dòng đi.

```json
{
  "id": "10000000-0000-4000-8000-000000000001",
  "type": "transfer",
  "source": "webhook",
  "status": "confirmed",
  "wallet": { "id": "20000000-0000-4000-8000-000000000001", "name": "Ví A", "type": "bank" },
  "to_wallet": { "id": "20000000-0000-4000-8000-000000000002", "name": "Ví B", "type": "bank" },
  "category": null,
  "amount": "1000000",
  "occurred_at": "2026-12-25",
  "note": "Chuyen giua hai vi"
}
```

Sai nguồn, cùng chiều, cùng ví, khác tiền, thiếu giờ hoặc ngoài khoảng ghép trả `400`. ID không tồn tại hoặc ngoài quyền trả `404`. Nếu là cặp đã ghép của chính chủ, nhận diện qua log gốc và trả `409`. Dòng đã duyệt riêng cũng trả `409`. Gửi lại **webhook** vẫn trả `200` theo mục 3.1.

**Nhập tệp.** `POST /transactions/import-csv` nhận `multipart/form-data` gồm `wallet_id` của ví hoạt động và `file`. Giới hạn 5 MB, 5.000 dòng dữ liệu. Dùng cùng hàng tiêu đề cho CSV UTF-8, dấu phẩy, và XLSX. Ví dụ hai dòng của mẫu chuẩn dùng dữ liệu giả.

```csv
occurred_at,type,amount,note,external_ref
2026-12-26,expense,500000,TIEN DIEN,DEMO-101
2026-12-27,income,200000,Hoan tien,
```

* Ngày `YYYY-MM-DD` không ở tương lai. `type` chỉ nhận `income` hoặc `expense`. Số tiền nguyên dương, không phân tách hàng nghìn. Có cột ghi chú. Mã giao dịch ổn định tùy chọn, giữ dạng chuỗi. Ghi chú CSV có dấu phẩy phải đặt trong dấu ngoặc kép.
* Từ chối cả tệp khi sai cấu trúc hoặc quá giới hạn (`400`), ví ngoài quyền (`404`). Dòng sai báo vị trí và lý do, không ngăn dòng hợp lệ. Dòng nghi trùng nằm trong số đã nhận, dòng trùng chắc chắn nằm trong số bỏ qua. Số dòng tính từ 1 gồm tiêu đề. Ví dụ sau minh họa **tệp khác** có bốn dòng dữ liệu.

```json
{
  "accepted": 2,
  "skipped": 1,
  "invalid": 1,
  "issues": [
    { "row": 4, "reason": "Dòng đã nhận trong lần nhập trước", "result": "skipped" },
    { "row": 5, "reason": "Số tiền phải lớn hơn 0", "result": "invalid" }
  ]
}
```

**Xuất tệp.** `GET /reports/export` nhận kỳ và `format=xlsx` hoặc `format=csv`. Từ chối định dạng khác (`400`). Chỉ xuất thu chi đã ghi sổ của chính chủ, cùng tổng với Dashboard. Xuất ghi chú dưới dạng văn bản, kể cả khi bắt đầu bằng ký tự công thức. Đây là báo cáo theo kỳ, tách biệt với sao lưu PostgreSQL.

### 4.6. Bộ JSON đối chiếu trên cùng kỳ

Ví dụ độc lập với ca ghép ở mục 4.5. Chủ ví đặt ngày bắt đầu là 1. `GET /api/v1/transactions?month=12&year=2026&page=1` có một khoản Chi đã ghi và một khoản Thu chờ duyệt.

```json
{
  "summary": {
    "cycle_start": "2026-12-01",
    "cycle_end": "2026-12-31",
    "total_income": "0",
    "total_expense": "45000",
    "pending_count": 1
  },
  "items": [
    {
      "id": "30000000-0000-4000-8000-000000000002",
      "type": "income",
      "amount": "200000",
      "status": "pending",
      "source": "csv",
      "wallet": { "id": "40000000-0000-4000-8000-000000000001", "name": "MoMo", "type": "ewallet" },
      "to_wallet": null,
      "category": null,
      "suggested_category_id": null,
      "transfer_candidates": [],
      "possible_duplicates": [],
      "review_token": null,
      "occurred_at": "2026-12-27",
      "note": "Hoàn tiền"
    },
    {
      "id": "30000000-0000-4000-8000-000000000001",
      "type": "expense",
      "amount": "45000",
      "status": "confirmed",
      "source": "manual",
      "wallet": { "id": "40000000-0000-4000-8000-000000000001", "name": "MoMo", "type": "ewallet" },
      "to_wallet": null,
      "category": { "id": "50000000-0000-4000-8000-000000000001", "name": "Ăn trưa", "parent_name": "Ăn uống", "color": "#f97316" },
      "occurred_at": "2026-12-26",
      "note": "Cơm trưa"
    }
  ],
  "pagination": { "page": 1, "limit": 20, "total": 2 }
}
```

Với ngân sách tổng 100.000 ₫ và thêm một dòng chờ ở kỳ khác, `GET /dashboard/summary?month=12&year=2026` trả kết quả sau.

```json
{
  "total_income": "0",
  "total_expense": "45000",
  "net_balance": "-45000",
  "budget_used_percent": 45,
  "pending_count_all": 2
}
```

Nếu ví MoMo có 100.000 ₫ trước kỳ và ví lưu trữ còn 30.000 ₫, không có biến động nào khác, `GET /wallets` mặc định chỉ hiện MoMo còn 55.000 ₫. `archived_balance` là `"30000"`, `total_balance` là `"85000"`. Tệp xuất chỉ có khoản Chi 45.000 ₫. Chuyển kỳ không làm đổi tổng số dư hiện tại.
