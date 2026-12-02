# SpotkiHotel — Hệ thống Quản lý Khách sạn Đa chi nhánh (PMS & Đặt phòng)

[![Spotki Hotel CI](https://github.com/vmhuong/Spotki-Hotel-API/actions/workflows/ci.yml/badge.svg)](https://github.com/vmhuong/Spotki-Hotel-API/actions/workflows/ci.yml)

Ứng dụng full-stack quản lý vận hành khách sạn (PMS) và đặt phòng đa chi nhánh, xây dựng với **Java 21 / Spring Boot 3**, **React / TypeScript**, **PostgreSQL** và **Redis**. Tập trung giải quyết các bài toán thực tế: đồng bộ lịch phòng trống chống đặt trùng, thanh toán tại quầy (POS) tích hợp webhook VietQR (SePay), bảo mật nhiều lớp và phân quyền theo chi nhánh.

## Tổng quan quy mô (Số liệu từ codebase)

| Hạng mục | Thông tin thực tế |
| --- | --- |
| **Backend (`backend/`)** | 66 REST endpoints · 11 Controllers · 11 Services · 11 JPA Entities · 6 Flyway migrations (`V1`–`V6`) |
| **Frontend (`web/`)** | 9 trang · 15 component React/TypeScript (Cổng đặt phòng khách hàng & Giao diện PMS nội bộ) |
| **Bảo mật & Phân quyền** | 6 vai trò RBAC (`Admin`, `Manager`, `Reception`, `Accounting`, `Housekeeping`, `Customer`) · Cô lập dữ liệu theo chi nhánh (`hotelId`) |
| **Dữ liệu & Cache** | PostgreSQL 16 (`PESSIMISTIC_WRITE`) · Redis 7 (JWT Blacklist, Refresh Rotation, Rate Limit, Cache danh mục) |
| **Kiểm thử & CI** | 6 bộ test JUnit 5 (Mockito, MockMvc RBAC/Rate-Limit, PostgreSQL Testcontainers) · GitHub Actions CI |
| **Triển khai** | Đóng gói 4 container Docker Compose (`api`, `web`, `postgres`, `redis`) |

## Điểm nhấn kỹ thuật

### 1. Chống đặt trùng phòng đồng thời & Đồng bộ lịch trống
- Sử dụng khóa dòng bi quan ở tầng cơ sở dữ liệu (`PESSIMISTIC_WRITE` qua `findByIdForUpdate`) khi tạo và cập nhật booking để xử lý tranh chấp đồng thời (race condition).
- Đồng bộ lịch đặt theo cả **thuê đêm** và **thuê giờ**, kiểm tra mốc bàn giao dọn phòng `12:00` trước các đơn check-in kế tiếp để tránh chồng lấn giờ trả/nhận phòng.

### 2. Thanh toán POS & Tích hợp Webhook VietQR (SePay)
- Quy trình thu tiền và xuất hóa đơn trực tiếp tại quầy: hỗ trợ thêm/xóa dịch vụ phát sinh trước khi kết phòng và tự động tính thuế GTGT 8%.
- Sinh mã **VietQR** động theo số tiền (`POST /api/v1/payments/gateway/initiate`), tự động polling trạng thái và nhận callback qua `POST /api/v1/payments/gateway/vietqr-webhook`:
  - Xác thực `VIETQR_WEBHOOK_API_KEY` (`Authorization: Apikey` / `X-Webhook-Secret`) bằng so khớp constant-time (`MessageDigest.isEqual`) và hỗ trợ chữ ký HMAC-SHA256.
  - Lọc bỏ giao dịch tiền ra (`transferType: "out"`), chống cộng trùng khi webhook gửi lại (idempotency theo `gatewayTransId`/`referenceCode`), và khớp nội dung chuyển khoản kể cả khi ngân hàng bỏ dấu `-`.
  - Khóa xóa các khoản chuyển khoản ở cả giao diện lẫn backend; với tiền mặt/thẻ/điểm cho phép xóa trước khi kết bill (tự hoàn lại điểm đã quy đổi).
- Phân hạng thành viên tự động dựa trên tổng chi tiêu tích lũy (`Bronze`, `Silver`, `Gold`, `Platinum`) và xác thực đổi điểm qua SĐT hoặc CCCD.

### 3. Bảo mật đa lớp & Cô lập dữ liệu theo chi nhánh
- Tách biệt luồng đăng nhập JWT cho Khách hàng và Nhân viên; áp dụng **Refresh Token Rotation** (`jwt:refresh:{tokenId}`), **Redis Logout Blacklist** (`jwt:blacklist:{jti}`) và **Rate Limiting** cửa sổ cố định trên Redis (`ratelimit:auth:{ip}`, trả `429 Too Many Requests`) cho `/api/v1/auth/**` (có cơ chế fallback `ConcurrentHashMap` khi chạy test không có Redis).
- Kết hợp `@PreAuthorize` theo role với lọc phạm vi chi nhánh (`hotelId`) tại tầng Service cho đặt phòng, buồng phòng, nhân sự, doanh thu tổng quan và kiểm duyệt đánh giá; chặn truy cập chéo dữ liệu khách hàng (IDOR).
- Ghi nhật ký kiểm toán bảo mật (`/api/v1/admin/audit-logs`) cho các thao tác đăng nhập, chặn rate limit, chỉnh sửa booking và hủy đơn tự động.

## Công nghệ sử dụng

- **Backend**: Java 21, Spring Boot 3.3.5, Spring Security 6, Spring Data JPA / Hibernate, PostgreSQL 16, Flyway, Redis 7, JJWT, SpringDoc OpenAPI 3.
- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS v4, Axios.
- **DevOps & Kiểm thử**: Docker, Docker Compose, GitHub Actions ([ci.yml](.github/workflows/ci.yml)), JUnit 5, Mockito, MockMvc, Testcontainers (`postgres:16-alpine`), H2.

## Kiến trúc thư mục & Cơ sở dữ liệu

```text
SpotkiHotel/
├── backend/                     # Spring Boot 3 API, Flyway SQL migrations & JUnit/Testcontainers
│   └── src/main/java/com/spotkihotel/
│       ├── config/              # SecurityConfig, OpenApiConfig, CacheConfig, DataSeeder
│       ├── controller/          # REST Controllers (/api/v1/...)
│       ├── dto/                 # Request/Response DTOs kèm Bean Validation
│       ├── entity/              # JPA Entities & Enums
│       ├── exception/           # GlobalExceptionHandler (@RestControllerAdvice)
│       ├── job/                 # Job nền tự động xử lý booking quá hạn
│       ├── repository/          # Spring Data JPA Specifications & Pessimistic Locks
│       ├── security/            # JwtService, TokenStoreService, RateLimitService & Filters
│       └── service/             # Logic nghiệp vụ, VietQR/SePay gateway, Audit Logging
├── web/                         # React + TypeScript + Vite SPA & Giao diện quản trị PMS
├── docker-compose.yml           # Chạy đồng bộ 4 container (postgres, redis, api, web)
└── .env.example                 # File mẫu biến môi trường
```

```mermaid
erDiagram
    HOTELS ||--o{ ROOMS : contains
    ROOMS ||--o{ BOOKINGS : reserved_in
    GUESTS ||--o{ BOOKINGS : places
    BOOKINGS ||--o{ BOOKING_SERVICES : uses
    SERVICES ||--o{ BOOKING_SERVICES : billed_as
    BOOKINGS ||--o{ PAYMENTS : paid_by
    BOOKINGS ||--o{ PAYMENT_GATEWAY_TRANSACTIONS : processed_via
    PAYMENTS ||--o| PAYMENT_GATEWAY_TRANSACTIONS : settles
    BOOKINGS ||--o| REVIEWS : reviewed_by
    ADMIN_USERS }o--o| HOTELS : assigned_to
```

## Hướng dẫn chạy dự án

### Cách 1: Chạy bằng Docker Compose (Khuyên dùng)

1. Tạo file `.env` từ file mẫu và điền các biến cấu hình (`JWT_SECRET`, `DB_PASS`, `VIETQR_*`):

```bash
cp .env.example .env
```

2. Build và khởi động toàn bộ 4 container:

```bash
docker compose up -d --build
```

- **Trang web & PMS Admin**: `http://localhost:5173`
- **API Base URL**: `http://localhost:8088`
- **Swagger / OpenAPI UI**: `http://localhost:8088/swagger-ui.html`

> **Kết nối Webhook SePay**: Mở HTTPS cho API (qua tên miền/reverse proxy trên VPS hoặc Cloudflare Tunnel khi test local) và trỏ webhook tiền vào (`application/json`) về `https://<domain>/api/v1/payments/gateway/vietqr-webhook` với API Key khớp `VIETQR_WEBHOOK_API_KEY` trong `.env`.

### Cách 2: Chạy test & dịch vụ riêng ở local

```bash
# Chạy kiểm thử Backend (dùng H2 in-memory; chạy thêm Testcontainers nếu có Docker)
cd backend && ./mvnw test

# Kiểm tra TypeScript & build Frontend
cd web && npm ci && npm run build
```

## Tài khoản mẫu (Tự động khởi tạo ở môi trường Dev)

| Vai trò | Phạm vi quyền | Tài khoản / Email | Mật khẩu |
| --- | --- | --- | --- |
| Quản trị hệ thống | Toàn chuỗi | `admin` | `Admin@12345` |
| Quản lý cơ sở | Chi nhánh #1 (Sài Gòn) — Vận hành & Đánh giá | `manager_sg` | `Manager@12345` |
| Lễ tân | Chi nhánh #1 — Đặt phòng & Phòng đang sử dụng | `reception_sg` | `Reception@12345` |
| Kế toán | Chi nhánh #1 — Tổng quan & Giao dịch | `accounting_sg` | `Accounting@12345` |
| Buồng phòng | Chi nhánh #1 — Hàng đợi dọn phòng & Xem phòng đang ở | `housekeeping_sg` | `Housekeeping@12345` |
| Khách hàng | Cổng đặt phòng & Tích điểm | `guest@spotkihotel.vn` | `Customer@12345` |
