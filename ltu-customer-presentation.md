# Giải pháp Triển khai Tập trung LTU
## Tài liệu Trình bày Khách hàng

**Chuẩn bị bởi:** ACF
**Phiên bản:** 6.0 
**Ngày:** Tháng 4, 2026

---

## Mục lục

1. [Bài toán & Yêu cầu](#1-bài-toán--yêu-cầu)
2. [Hệ thống đáp ứng yêu cầu như thế nào](#2-hệ-thống-đáp-ứng-yêu-cầu-như-thế-nào)
3. [Kiến trúc hệ thống](#3-kiến-trúc-hệ-thống)
4. [Luồng hoạt động các Use Case](#4-luồng-hoạt-động-các-use-case)
5. [Kế hoạch triển khai](#5-kế-hoạch-triển-khai)
6. [Ưu điểm của giải pháp](#6-ưu-điểm-của-giải-pháp)
7. [Rủi ro & Biện pháp giảm thiểu](#7-rủi-ro--biện-pháp-giảm-thiểu)

---

## 1. Bài toán & Yêu cầu

### 1.1 Bối cảnh hiện tại

Hiện tại, LTU đang vận hành hệ thống ERP trên nhiều server riêng biệt, mỗi server phục vụ một khách hàng độc lập. Quy trình cập nhật phần mềm đang được thực hiện **thủ công** — đội kỹ thuật phải SSH vào từng server, chạy lệnh, kiểm tra kết quả, rồi lặp lại với server tiếp theo.

Khi số lượng instance tăng lên, cách làm này trở nên **không bền vững**:

| Vấn đề | Hệ quả |
|---|---|
| Deploy thủ công từng server | Tốn nhiều giờ mỗi lần cập nhật |
| Phụ thuộc hoàn toàn vào đội kỹ thuật ACF | Khách hàng không chủ động được lịch cập nhật |
| Không có cơ chế thông báo | Admin phải tự theo dõi, dễ bỏ sót |
| Dễ xảy ra lỗi do thao tác tay | Sai sót ảnh hưởng đến toàn bộ người dùng |
| Không thể đặt lịch deploy ngoài giờ | Admin phải thức đêm để chạy deploy ngoài giờ cao điểm |

### 1.2 Yêu cầu từ khách hàng

#### Giao diện quản trị (Admin Interface)

- Màn hình quản trị riêng biệt, yêu cầu đăng nhập
- Cho phép cập nhật phiên bản cho từng instance cụ thể hoặc là cập nhật hàng loạt nhiều instance cùng lúc
- Hiển thị thông báo **"Update Available"** khi có phiên bản mới
- Cho phép **đặt lịch deploy** cho từng instance hoặc nhiều instance cùng lúc

#### Giao diện quản trị tại từng instance (Admin ERP)

- Mỗi instance ERP có **màn hình quản lý deployment riêng**, nằm trong hệ thống hiện tại
- Admin của từng khách hàng **tự chủ động cập nhật phiên bản** — không cần phụ thuộc vào ACF
- Hiển thị thông báo **"Update Available"** khi có phiên bản mới trên GitHub
- Hiển thị **phiên bản đang chạy** và **lịch sử deploy** của instance đó
- Cho phép **đặt lịch deploy** vào thời điểm mong muốn (ví dụ: cuối tuần, ban đêm)

#### Quy trình cập nhật tự động (Update Process)

Từ màn hình quản trị của ERP hoặc màn hình Admin interface, Admin có thể thực hiện tuần tự:

1. **Ngắt kết nối người dùng** — force logout toàn bộ user đang online
2. **Dừng hệ thống** — chuyển instance sang maintenance mode
3. **Cài đặt tự động** — tải và cài đặt phiên bản mới đến khi hoàn tất
4. **Thông báo hoàn tất** — gửi email cho Admin khi quá trình kết thúc

#### Ràng buộc kỹ thuật

- **Source control:** GitHub — nguồn lấy source code chuẩn
- **Deployment channel:** Tích hợp luồng GitHub để trigger deploy
- **Tech stack:** Laravel 5.5, PHP 7.4+, MySQL, Vue.js 2.x, Node.js

---

## 2. Hệ thống đáp ứng yêu cầu như thế nào

### 2.1 Giao diện quản trị — Ansible Semaphore

**Yêu cầu:** Màn hình quản trị riêng, đăng nhập, cập nhật từng instance, hiển thị "Update Available", đặt lịch deploy.

**Giải pháp:** Sử dụng **Ansible Semaphore** — công cụ web UI open source dành riêng cho quản lý deployment.

| Yêu cầu | Cách đáp ứng |
|---|---|
| Màn hình đăng nhập riêng | Semaphore có hệ thống auth tích hợp, phân quyền user/admin |
| Cập nhật từng instance cụ thể | Semaphore cho phép chọn inventory target — chạy cho 1 hoặc nhiều instance |
| Hiển thị "Update Available" | Semaphore tích hợp GitHub repository, tự động phát hiện tag/release mới |
| Đặt lịch deploy | Semaphore có sẵn feature **Schedules** (cron-based) cho admin ACF |
| Audit log | Mọi action đều được ghi log: ai chạy, khi nào, kết quả gì |

```
Giao diện Semaphore:
┌──────────────────────────────────────────────────────┐
│  LTU Deployment Hub          [Logged in: admin]       │
├──────────────────────────────────────────────────────┤
│  Task Templates                                       │
│                                                       │
│  ► Build Artifact       [v2.4.1] [Run ▶] [📅 Schedule]│
│  ► Deploy LTU ERP       [v2.4.1 available] [Run ▶]   │
│  ► Rollback LTU ERP                       [Run ▶]    │
│                                                       │
├──────────────────────────────────────────────────────┤
│  Schedules                                            │
│  ⏰ client_a  Deploy v2.4.1  26/04 23:00  [Edit][Del] │
│  ⏰ client_c  Deploy v2.4.1  27/04 02:00  [Edit][Del] │
│                                                       │
├──────────────────────────────────────────────────────┤
│  Recent Jobs                                          │
│  ✓ client_a  v2.3.0→v2.4.0  2 days ago   8m 42s     │
│  ✗ client_b  v2.3.0→v2.4.0  3 days ago   FAILED      │
│  ✓ client_c  v2.2.1→v2.3.0  7 days ago   9m 15s     │
└──────────────────────────────────────────────────────┘
```

### 2.2 Giao diện quản trị tại từng instance

**Yêu cầu:** Mỗi khách hàng có màn hình tự quản lý deploy ngay trong ERP của mình, có thể đặt lịch deploy.

**Giải pháp:** Tích hợp thêm một trang **Deployment Manager** vào hệ thống ERP hiện tại. Trang này giao tiếp với Semaphore Hub qua REST API để:
- Trigger deploy ngay
- Đặt/sửa/huỷ lịch deploy
- Theo dõi quá trình deploy
- Theo dõi lịch sử deploy
```
Giao diện Deployment Manager (tích hợp trong ERP):
┌──────────────────────────────────────────────────────────┐
│  Quản lý Phiên bản                [Đăng nhập: admin]     │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Phiên bản hiện tại:   v2.3.0                           │
│  Phiên bản mới nhất:   v2.4.1  ● Có cập nhật mới        │
│                                                          │
│  [ Cập nhật ngay ]  [ 📅 Đặt lịch ]  [ Lịch sử ]        │
│                                                          │
├──────────────────────────────────────────────────────────┤
│  ⏰ Lịch đã đặt (1)                                       │
│  ┌────────────────────────────────────────────────────┐ │
│  │ v2.4.1 — 26/04/2026 23:00 (3 ngày 8 giờ nữa)       │ │
│  │ Đặt bởi: admin@ltu.local — 22/04 14:30             │ │
│  │ Lý do: "Deploy cuối tuần ngoài giờ"                │ │
│  │                      [Sửa lịch]   [Huỷ lịch]       │ │
│  └────────────────────────────────────────────────────┘ │
├──────────────────────────────────────────────────────────┤
│  Tiến trình cập nhật (thân thiện, không hiện raw log)    │
│                                                          │
│  ⚙️  Đang chuẩn bị gói cài đặt              ✓           │
│  🔍  Đang kiểm tra điều kiện                ✓           │
│  ⏰  Thông báo tới người dùng (5 phút)      ✓           │
│  🔧  Đang chuyển sang chế độ bảo trì        ✓           │
│  💾  Đang sao lưu dữ liệu                  ✓           │
│  📦  Đang cập nhật phần mềm                ⟳           │
│  ✅  Đang kiểm tra sau cập nhật             ⋯           │
│  🚀  Đang khởi động lại hệ thống            ⋯           │
│                                                          │
│  [Xem chi tiết kỹ thuật ▼]                              │
├──────────────────────────────────────────────────────────┤
│  Lịch sử triển khai                                      │
│  ✓  v2.3.0   15/04/2026  10:32   Thành công   8m 12s   │
│  ✗  v2.2.9   01/04/2026  09:15   Thất bại     3m 05s   │
│  ✓  v2.2.8   15/03/2026  14:00   Thành công   9m 48s   │
└──────────────────────────────────────────────────────────┘
```

| Yêu cầu | Cách đáp ứng |
|---|---|
| Màn hình nằm trong ERP | Thêm route `/admin/deployment` vào Laravel app hiện tại |
| Chỉ Admin được vào | Dùng middleware auth sẵn có của ERP — không cần hệ thống auth mới |
| Hiển thị "Update Available" | So sánh version hiện tại với GitHub Releases API |
| Xem lịch sử deploy | Lấy từ Semaphore API — toàn bộ lịch sử lưu trên Hub |
| Log realtime thân thiện | State Ansible được map sang bước tiếng Nhật có icon, ẩn raw log sau nút "Xem chi tiết kỹ thuật" |
| Đặt lịch deploy | Modal chọn datetime, lý do → ERP gọi Semaphore Schedules API |
| Huỷ/sửa lịch đã đặt | Section "Lịch đã đặt" với nút Sửa/Huỷ |
| Email nhắc nhở trước 1h | Laravel Scheduler trong ERP tự gửi reminder |
| Cảnh báo user trước khi maintenance | Banner hiển thị 5 phút trước với countdown, giúp user lưu công việc |

### 2.3 Tính năng đặt lịch deploy

**Luồng cơ bản (áp dụng cho cả 2 giao diện):**

1. Admin mở Deployment Manager (ERP) hoặc Semaphore UI → thấy "Có cập nhật mới: v2.4.1"
2. Click **"📅 Đặt lịch"** → modal / form hiện ra
3. Chọn datetime (ví dụ: 26/04/2026 23:00) + nhập lý do
4. Xác nhận → tạo Semaphore Schedule (cron entry)
5. Trước giờ hẹn 1 giờ → Email reminder gửi cho cả 2 admin (ACL + customer)
6. Đúng giờ hẹn → Semaphore tự trigger → deploy flow chạy như deploy thường
7. 5 phút trước khi maintenance → banner cảnh báo hiện cho user online
8. Deploy xong → Email kết quả gửi cho cả 2 admin

**Các quy tắc:**

- Chỉ cho **one-time schedule** — không recurring (mỗi deploy là sự kiện có chủ đích với tag cụ thể)
- Mỗi instance tại mỗi thời điểm chỉ có **1 pending schedule** — muốn đặt lịch mới phải huỷ lịch cũ trước
- Có thể **huỷ hoặc sửa** bất cứ lúc nào trước khi deploy bắt đầu
- Nếu đến giờ hẹn nhưng có deploy khác đang chạy → **skip + email** (không retry tự động)

### 2.4 Quy trình cập nhật tự động

**Yêu cầu:** 4 bước tự động — force logout → maintenance → cài đặt → email thông báo.

**Giải pháp:** Admin bấm nút → Semaphore → tuần tự:
1. **Build artifact trên Hub** (không đụng node production) — composer + npm build thành tarball
2. **Deploy artifact xuống node** — Ansible SSH, chỉ cần giải nén + migrate

Sau đó Semaphore gửi email kết quả cho **cả 2 admin** (ACL + khách hàng).

| Bước | Tên bước | Nơi chạy | App status |
|---|---|---|---|
| 1 | **Build Artifact** | Hub | ✅ UP (node vẫn phục vụ user) |
| 2 | Lock + Pre-check | Node | ✅ UP |
| 3 | **Cảnh báo user (5 phút)** | Node UI | ✅ UP |
| 4 | Maintenance mode ON | Node | ❌ DOWN |
| 5 | Force logout (xoá session) | Node | ❌ DOWN |
| 6 | Backup DB + verify | Node | ❌ DOWN |
| 7 | Deploy artifact (rsync + migrate) | Node | ❌ DOWN |
| 8 | Post-check (incl. HTTP health) | Node | ❌ DOWN |
| 9 | App UP (reload php-fpm + artisan up) | Node | 🚀 Starting |

> **Quan trọng:** Nếu bất kỳ bước nào từ 4–8 thất bại, Ansible **tự động rollback** (restore DB + artifact cũ). Email thông báo gửi cho **cả 2 admin** trong mọi trường hợp (SUCCESS / FAILED / CANCELLED / SCHEDULED_SKIPPED).

### 2.5 Ràng buộc kỹ thuật

| Ràng buộc | Cách xử lý |
|---|---|
| GitHub làm nguồn code chuẩn | Hub Build CI clone repo theo tag; Ansible chỉ tiêu thụ artifact đã build |
| Tích hợp luồng GitHub | ERP gọi GitHub Releases API để phát hiện tag mới, hiện badge "Có cập nhật" |
| Laravel 5.5, PHP 7.4+ | Không thay đổi stack ứng dụng — chỉ thêm 1 route `/admin/deployment` + 1 route `/_internal/health` |
| MySQL, Vue.js, Node.js | Node production không cần Node.js nữa — đã được build sẵn trên Hub |
| Đặt lịch | Laravel Scheduler built-in cho reminder email + Semaphore Schedules API cho cron trigger |

---

## 3. Kiến trúc hệ thống

### 3.1 Tổng quan

Hệ thống gồm 2 thành phần chính: **Deployment Hub** (trung tâm build + điều phối deploy) và các **Client Nodes** (server từng khách hàng có tích hợp màn hình quản lý).

Hub có thêm **Build CI** để build artifact trước khi Ansible SSH deploy. Node production không cần composer/npm. Semaphore cung cấp sẵn feature Schedules cho cả 2 giao diện đặt lịch.

```mermaid
flowchart LR
    %% ================= External nodes =================
    Admin["<b>Admin</b><br/>Opens Semaphore"]:::external
    Github["<b>Github</b><br/>Source of truth,<br/>tags/releases"]:::external
    Alerts["<b>Email / Slack</b><br/>Alert destinations"]:::external
    AdminERP["<b>Admin ERP</b><br/>Opens deploy management UI"]:::external

    %% ================= Deployment hub =================
    subgraph HUB["Deployment hub"]
        direction TB
        Semaphore["<b>Semaphore</b><br/>Web UI + APIs + auth<br/>+ Schedules"]:::semaphore
        BuildCI["<b>Build CI</b><br/>composer install<br/>+ npm run production<br/>→ tarball"]:::build
        ArtifactStore["<b>Artifact store</b><br/>/var/artifacts/ltu/<br/>ltu-&lt;tag&gt;.tar.gz"]:::build
        Ansible["<b>Ansible</b><br/>SSH deploy engine<br/>(no build on node)"]:::ansible
    end

    %% ================= Client nodes =================
    subgraph CLIENTS["Client nodes (xN)"]
        direction TB
        ERPDeploy["<b>ERP</b><br/>(Deploy management<br/>+ Schedule UI)"]:::client
        ERPApp["<b>ERP (Laravel 5.5)</b><br/>Nginx + PHP-FPM + app<br/>+ Scheduler cron"]:::client
        Mysql["<b>MySQL</b><br/>+ deploy_schedules<br/>table"]:::client
    end

    %% ================= Connections =================
    AdminERP -- "login / UI" --> ERPDeploy
    Semaphore --> Alerts
    Admin -- "login" --> Semaphore

    Github -. "tags" .-> Semaphore
    Github -. "tags" .-> ERPDeploy

    ERPDeploy -- "POST /tasks<br/>POST /schedules<br/>DELETE /schedules/{id}" --> Semaphore
    Semaphore -- "GET /tasks/{id}/output" --> ERPDeploy
    ERPDeploy <--> ERPApp

    Semaphore --> BuildCI
    BuildCI -- "produces" --> ArtifactStore
    Semaphore --> Ansible
    ArtifactStore -- "rsync artifact" --> Ansible
    Ansible -- "SSH deploy<br/>(no build, only copy+migrate)" --> CLIENTS

    %% ================= Styles =================
    classDef external   fill:#b0bec5,stroke:#546e7a,color:#102027,rx:8,ry:8;
    classDef client     fill:#eceff1,stroke:#90a4ae,color:#263238,rx:8,ry:8;
    classDef semaphore  fill:#6a1b9a,stroke:#4a148c,color:#ffffff,rx:8,ry:8;
    classDef ansible    fill:#cddc39,stroke:#9e9d24,color:#1b1b1b,rx:8,ry:8;
    classDef build      fill:#ffb74d,stroke:#e65100,color:#212121,rx:8,ry:8;

    style HUB     fill:#e3f2fd,stroke:#64b5f6,color:#0d47a1
    style CLIENTS fill:#e8f5e9,stroke:#81c784,color:#1b5e20
```

**Luồng hoạt động:**
1. Semaphore nhận trigger → chạy Build CI playbook trên Hub (localhost connection)
2. Build CI: clone repo, `composer install`, `npm ci && npm run production` → đóng gói thành tarball
3. Tarball lưu tại `/var/artifacts/ltu/ltu-<tag>.tar.gz` trên Hub
4. Semaphore chạy Deploy playbook → Ansible SSH vào node → rsync artifact → giải nén → migrate → up
5. Node production không cần composer, không cần npm, không build — chỉ tải + giải nén → migrate

### 3.2 Các thành phần chính

#### Trên Deployment Hub

| Thành phần | Vai trò |
|---|---|
| **Semaphore** | Giao diện web quản trị, xác thực, lịch sử deploy, REST API, **Schedules (cron-based)** |
| **Build CI** | Chạy `composer install` + `npm run production` → tạo tarball. Chạy trên Hub, không đụng node production |
| **Artifact store** | Lưu các tarball đã build (`/var/artifacts/ltu/ltu-<tag>.tar.gz`) + checksum sha256. Retention 10 bản gần nhất cho rollback |
| **Ansible** | Engine thực thi deployment qua SSH — chỉ rsync artifact + chạy migrate, không build |

#### Thêm vào mỗi ERP Instance

| Thành phần | Vai trò |
|---|---|
| **ERP Application** | Hệ thống nghiệp vụ của khách hàng (giữ nguyên) — Laravel 5.5, PHP 7.4 |
| **ERP deployment management** | Gọi GitHub API lấy version mới, gọi Semaphore API trigger/poll, giao diện hiển thị version + nút deploy + trạng thái thân thiện + lịch sử + **đặt lịch** |
| **Laravel Scheduler** | Cron mỗi phút check schedule sắp chạy → gửi email reminder 1h trước |
| **Table `deploy_schedules`** | Lưu `schedule_id` local đồng bộ với Semaphore |
| **Route `/_internal/health`** | Endpoint health check nội bộ (bypass maintenance), Ansible dùng để verify sau deploy |
| **MySQL** | Lưu trữ dữ liệu ERP + schedule metadata |

#### Bên ngoài

| Thành phần | Vai trò |
|---|---|
| **Admin** | Mở Semaphore UI để đăng nhập, điều hành deploy + đặt lịch |
| **Admin ERP** | Mở deploy management UI để tự deploy + đặt lịch + theo dõi |
| **Github** | Source of truth, cung cấp tags/releases |
| **Email / Slack** | Nơi nhận kết quả deploy (cả 2 admin đều nhận) |

### 3.3 Cơ chế tích hợp ERP ↔ Hub

Mỗi ERP instance giao tiếp với Hub qua **Semaphore REST API**. Đây là API có sẵn của Semaphore — không cần viết thêm backend.

```
ERP Instance A                    Semaphore Hub
     │                                 │
     │  GET /api/project/1/tasks       │
     │  (lấy lịch sử deploy)           │
     │────────────────────────────────►│
     │◄────────────────────────────────│
     │  [{ id, status, version, ... }] │
     │                                 │
     │  POST /api/project/1/tasks      │
     │  (trigger build.yml ngay)       │
     │────────────────────────────────►│
     │◄────────────────────────────────│
     │  { task_id: 42 }                │
     │                                 │
     │  POST /api/project/1/schedules  │
     │  (đặt lịch deploy)              │
     │  { cron_format, env vars }      │
     │────────────────────────────────►│
     │◄────────────────────────────────│
     │  { schedule_id: 87 }            │
     │                                 │
     │  GET /api/project/1/tasks/42    │
     │  (poll mỗi 2 giây)              │
     │────────────────────────────────►│
     │◄────────────────────────────────│
     │  { status: "running",           │
     │    stage: "BUILD_ARTIFACT" }    │
     │                                 │
     │  (ERP map stage                 │
     │   → "Đang chuẩn bị gói cài đặt")│
```

### 3.4 Cấu hình mỗi ERP instance

Mỗi instance chỉ cần thêm các biến vào file `.env` hiện tại:

```env
# Thêm vào .env của từng ERP instance
SEMAPHORE_URL=http://10.0.0.1          # IP nội bộ của Hub
SEMAPHORE_API_TOKEN=xxxxxxxxxxxx       # Token riêng, read+trigger only
SEMAPHORE_TEMPLATE_ID=1                # ID của template "Deploy LTU ERP"
SEMAPHORE_THIS_HOST=client_a           # Định danh của chính instance này

# Cho health check endpoint
INTERNAL_HEALTH_TOKEN=yyyyyyyyyyyy     # Token Ansible dùng để gọi /_internal/health
```

Cần chạy migration thêm table `deploy_schedules`:

Bảng này lưu thông tin các lịch deploy đã được admin đặt trên giao diện ERP. Mỗi bản ghi đại diện cho một lần đặt lịch, đồng bộ với Semaphore Schedules qua `semaphore_schedule_id`.
 
| Tên cột | Kiểu dữ liệu | Mô tả |
|---|---|---|
| `id` | BIGINT (PK, AUTO_INCREMENT) | Khóa chính, ID tự tăng của bản ghi trong ERP |
| `semaphore_schedule_id` | INT (NOT NULL) | ID của schedule tương ứng bên Semaphore Hub. Dùng để gọi API huỷ/sửa lịch |
| `instance_id` | VARCHAR(64) (NOT NULL) | Định danh của instance ERP (ví dụ: `client_a`, `client_b`) |
| `deploy_tag` | VARCHAR(32) (NOT NULL) | Phiên bản sẽ được deploy theo lịch (ví dụ: `v2.4.1`) |
| `scheduled_at` | DATETIME (NOT NULL) | Thời điểm lịch sẽ chạy (lưu ở múi giờ UTC) |
| `created_by` | VARCHAR(128) (NOT NULL) | Tài khoản admin đã tạo lịch (ví dụ: `admin@ltu.local`) |
| `reason` | TEXT (nullable) | Lý do đặt lịch, admin tự nhập (ví dụ: "Deploy cuối tuần ngoài giờ") |
| `status` | ENUM (default: `pending`) | Trạng thái hiện tại của lịch. Các giá trị: `pending`, `reminded`, `running`, `cancelled`, `completed` |
| `created_at` | DATETIME | Thời điểm bản ghi được tạo |
| `updated_at` | DATETIME | Thời điểm bản ghi được cập nhật lần cuối |
 
**Ý nghĩa các giá trị của `status`:**
 
| Giá trị | Ý nghĩa |
|---|---|
| `pending` | Lịch đã được đặt, đang chờ đến giờ hẹn |
| `reminded` | Đã gửi email nhắc nhở trước 1 giờ cho admin |
| `running` | Đang trong quá trình deploy theo lịch |
| `cancelled` | Admin đã huỷ lịch trước khi chạy |
| `completed` | Deploy theo lịch đã hoàn tất (thành công hoặc thất bại, xem lịch sử deploy để biết kết quả) |
 
**Chỉ mục (Index):**
 
| Tên chỉ mục | Cột | Mục đích |
|---|---|---|
| `idx_status_scheduled` | `(status, scheduled_at)` | Tăng tốc truy vấn các lịch sắp chạy (dùng cho cron gửi email reminder) |

### 3.5 Bảo mật kết nối

| Kết nối | Giao thức | Port | Kiểm soát |
|---|---|---|---|
| Admin ERP → Deployment Manager | HTTP/S | 80/443 | Middleware auth sẵn có của ERP |
| ERP → Semaphore Hub API | HTTP | 80 (nội bộ VPC) | API Token — chỉ quyền trigger 1 template |
| Hub Ansible → Node | SSH | 22 | SSH key-based, không dùng password |
| Hub Ansible → Node (rsync artifact) | SSH | 22 | Cùng kênh SSH, verify sha256 checksum |
| ERP → GitHub | HTTPS | 443 | Public API (chỉ đọc releases) |
| Hub → Email | SMTP/TLS | 587 | SMTP credentials |
| Ansible → `/_internal/health` | HTTP localhost | 80 | Internal token + Nginx localhost-only |

> **Quan trọng về bảo mật API Token:** Mỗi instance có token riêng, chỉ có quyền trigger đúng 1 task template và đọc log của task đó. Token không có quyền xem/sửa cấu hình Hub hay trigger deploy của instance khác.

---

## 4. Luồng hoạt động các Use Case

### Use Case 1 — Admin ACF cập nhật phiên bản cho một instance (trigger ngay)

**Kênh trigger:** Semaphore UI (Admin Interface)

```mermaid
sequenceDiagram
    actor Dev
    participant GH as GitHub
    actor Admin as Admin ACF
    participant Sema as Semaphore
    participant Build as Build CI (Hub)
    participant Ans as Ansible
    participant Node as Node (Client A)

    Dev->>GH: Push tag v2.4.1
    GH-->>Sema: Webhook / poll notify
    Sema->>Admin: Badge "Update Available"
    Admin->>Sema: Chọn instance A, tag v2.4.1, click Run
    Sema->>Build: Trigger build.yml
    Build->>Build: clone + composer + npm build
    Build-->>Sema: artifact ltu-v2.4.1.tar.gz
    Sema->>Ans: Trigger deploy.yml
    Ans->>Node: SSH + rsync artifact
    Node->>Node: [1] Pre-check + Lock
    Node->>Node: [2] Banner cảnh báo user 5 phút
    Node->>Node: [3] Maintenance ON + logout
    Node->>Node: [4] Backup DB + verify
    Node->>Node: [5] Extract artifact + migrate
    Node->>Node: [6] Post-check + HTTP health
    Node->>Node: [7] App UP
    Node-->>Ans: SUCCESS
    Ans-->>Sema: Job completed
    Sema->>Admin: Email "Deploy SUCCESS" (ACL + customer)
```

**Thời gian thực hiện:**
- Build trên Hub: ~10 phút (app node vẫn chạy)
- Deploy trên Node: ~9 phút (gồm 5 phút banner cảnh báo + 4 phút downtime thật)

### Use Case 2 — Admin ACF đặt lịch deploy cho một instance

**Kênh trigger:** Semaphore UI (Admin Interface) — dùng feature Schedules của Semaphore

```mermaid
sequenceDiagram
    actor Admin as Admin ACF
    participant Sema as Semaphore UI
    participant SchedSvc as Semaphore Scheduler
    participant Build as Build CI (Hub)
    participant Ans as Ansible
    participant Node

    Note over Admin: Thứ 2, 14:30
    Admin->>Sema: Chọn template "Deploy LTU ERP"
    Admin->>Sema: Click "📅 Schedule"
    Admin->>Sema: Cron: "0 23 26 4 *"<br/>(23:00 ngày 26/04)<br/>+ env: deploy_tag, target_host
    Sema-->>Admin: "Schedule created (ID: 87)"

    Note over Sema,SchedSvc: ... chờ 4 ngày ...

    Note over SchedSvc: Thứ 6, 23:00 (đúng giờ hẹn)
    SchedSvc->>Sema: Trigger task theo schedule
    Sema->>Build: build.yml
    Build-->>Sema: artifact ready
    Sema->>Ans: deploy.yml
    Ans->>Node: SSH, Pre-check OK

    Note over Node: 22:55 (banner 5 phút)
    Node->>Node: WARN_BANNER - users chuẩn bị

    Note over Node: 23:00 (maintenance)
    Ans->>Node: Maintenance ON + backup + deploy
    Node-->>Ans: SUCCESS

    Ans-->>Sema: Task completed
    Sema->>Admin: Email "SUCCESS" (ACL + customer)
```

**Thời gian:** Admin đặt lịch trong 1 phút, sau đó hệ thống tự chạy đúng giờ hẹn.

### Use Case 3 — Admin ACF sửa/huỷ lịch đã đặt

**Kênh:** Semaphore UI (Admin Interface)

```mermaid
sequenceDiagram
    actor Admin as Admin ACF
    participant Sema as Semaphore UI

    Note over Admin,Sema: Trường hợp HUỶ
    Admin->>Sema: Mở Schedules page
    Sema-->>Admin: Hiện list: #87 client_a 26/04 23:00
    Admin->>Sema: Click "Delete" trên #87
    Sema-->>Admin: Confirm dialog
    Admin->>Sema: Xác nhận
    Sema->>Sema: Xoá schedule #87 khỏi cron
    Sema-->>Admin: "Schedule deleted"

    Note over Admin,Sema: Trường hợp SỬA
    Admin->>Sema: Click "Edit" trên schedule
    Admin->>Sema: Đổi cron: "0 22 26 4 *" (22:00)
    Sema->>Sema: Update schedule
    Sema-->>Admin: "Schedule updated"
```

### Use Case 4 — Admin ACF deploy hàng loạt nhiều instances

**Kênh:** Semaphore UI (Admin Interface) — chọn inventory target là group

```mermaid
sequenceDiagram
    actor ACF as Admin ACF
    participant Sema as Semaphore
    participant Build as Build CI
    participant Ans as Ansible
    participant N1 as client_a
    participant N2 as client_b
    participant N3 as client_c

    ACF->>Sema: Run deploy template, target = ltu_nodes (group)
    Sema->>Build: build.yml (1 lần, dùng chung cho mọi node)
    Build-->>Sema: artifact ltu-v2.4.1.tar.gz

    Note over Ans: serial: 1 — từng node một
    Sema->>Ans: deploy.yml → client_a
    Ans->>N1: rsync artifact + deploy
    N1-->>Ans: SUCCESS

    Sema->>Ans: deploy.yml → client_b
    Ans->>N2: rsync artifact + deploy
    N2-->>Ans: SUCCESS

    Sema->>Ans: deploy.yml → client_c
    Ans->>N3: rsync artifact + deploy
    N3-->>Ans: ✗ FAIL
    Note over Ans: Dừng tại đây (strategy: fail-fast)
    Note over N3: Tự rollback về version cũ
    Sema->>ACF: Email "Bulk deploy: 2 success, 1 fail"
```

**Ưu điểm:** Build chỉ 1 lần, mọi node dùng chung artifact. Tiết kiệm đáng kể thời gian so với build lại từ đầu cho mỗi node.

### Use Case 5 — Admin ACF rollback nhanh về phiên bản trước

**Kênh:** Semaphore UI (Admin Interface)

```mermaid
sequenceDiagram
    actor Admin as Admin ACF
    participant Sema as Semaphore
    participant Ans as Ansible
    participant Store as Artifact store
    participant Node

    Admin->>Sema: Run template "Rollback LTU ERP", target=client_a
    Sema->>Ans: rollback.yml
    Ans->>Node: SSH, check current version v2.4.1
    Ans->>Store: Tìm artifact v2.4.0 trong /var/artifacts/
    Store-->>Ans: ltu-v2.4.0.tar.gz exists
    Ans->>Node: rsync artifact v2.4.0
    Ans->>Node: Maintenance ON + restore
    Ans->>Node: Rollback verify + App UP
    Node-->>Ans: SUCCESS, running v2.4.0
    Ans-->>Sema: Status: SUCCESS
    Sema->>Admin: Email "Rollback complete" (ACL + customer)
```

**Điểm mạnh:** Artifact store giữ lại 10 bản gần nhất → rollback về bất kỳ version nào trong 10 lần deploy gần đây, không cần build lại. Thời gian: ~5 phút.

### Use Case 6 — Admin ERP tự cập nhật ngay từ giao diện ERP

**Kênh trigger:** ERP Deployment Manager UI (Admin ERP)

```mermaid
sequenceDiagram
    actor Dev
    participant GH as GitHub
    actor AdminERP as Admin ERP
    participant ERP as ERP Client A
    participant Sema as Semaphore
    participant Build as Build CI (Hub)
    participant Ans as Ansible
    participant Node as Node A

    Dev->>GH: Push tag v2.4.1
    AdminERP->>ERP: Mở /admin/deployment
    ERP->>GH: GET /releases/latest
    GH-->>ERP: v2.4.1
    ERP-->>AdminERP: Hiện "Có cập nhật mới: v2.4.1"
    AdminERP->>ERP: Click [Cập nhật lên v2.4.1]
    ERP->>Sema: POST /api/tasks (trigger build)
    Sema-->>ERP: { task_id: 42 }
    ERP-->>AdminERP: Hiện trạng thái: "⚙️ Đang chuẩn bị gói cài đặt"

    Sema->>Build: build.yml
    Build-->>Sema: artifact ready
    Sema->>Ans: deploy.yml
    Ans->>Node: SSH
    Note over Node: Lock → Pre-check
    ERP-->>AdminERP: "🔍 Đang kiểm tra điều kiện"
    Note over Node: Banner 5 phút cho user
    ERP-->>AdminERP: "⏰ Thông báo tới người dùng"
    Note over Node: Maintenance + Backup + Deploy
    ERP-->>AdminERP: "💾 Đang sao lưu → 📦 Đang cập nhật"
    Note over Node: Post-check + App UP
    ERP-->>AdminERP: "✅ Cập nhật thành công"

    Sema->>AdminERP: Email (customer admin)
    Sema->>AdminERP: Email CC ACF admin
```

**Thời gian:** Tương tự UC1. Admin có thể đóng tab — email sẽ thông báo khi xong. UI không hiện raw log — hiển thị các bước bằng tiếng Nhật có icon. Raw log vẫn xem được qua nút "Xem chi tiết kỹ thuật".

### Use Case 7 — Admin ERP đặt lịch deploy từ giao diện ERP

**Kênh trigger:** ERP Deployment Manager UI (Admin ERP)

```mermaid
sequenceDiagram
    actor Admin as Admin ERP
    participant ERP
    participant DB as ERP MySQL
    participant Sema as Semaphore API
    participant Build as Build CI (Hub)
    participant Ans as Ansible
    participant Node

    Note over Admin: Thứ 2, 14:30
    Admin->>ERP: Mở /admin/deployment
    ERP-->>Admin: "Có cập nhật mới: v2.4.1"
    Admin->>ERP: Click "📅 Đặt lịch"
    Admin->>ERP: Chọn 26/04 23:00 + lý do
    ERP->>Sema: POST /api/.../schedules<br/>(cron: "0 23 26 4 *")
    Sema-->>ERP: { schedule_id: 87 }
    ERP->>DB: INSERT deploy_schedules
    ERP-->>Admin: "Đã đặt lịch ✓"

    Note over ERP,Sema: ... chờ 4 ngày ...

    Note over ERP: Thứ 6, 22:00 (1h trước hẹn)
    ERP->>ERP: Laravel Scheduler cron<br/>tìm schedule sắp chạy
    ERP->>Admin: Email reminder "Còn 1h"
    ERP->>DB: UPDATE status='reminded'

    Note over Sema: Thứ 6, 23:00 (đúng giờ hẹn)
    Sema->>Sema: Cron trigger → Build playbook
    Sema->>Build: build.yml
    Build-->>Sema: artifact ready

    Sema->>Ans: deploy.yml
    Ans->>Node: SSH, Pre-check OK

    Note over Node: 22:55 (trước maint 5p)
    Note over ERP: ERP detect state WARN_BANNER
    ERP-->>Admin: Banner "Còn 5 phút" hiện cho user

    Note over Node: 23:00 (maintenance)
    Ans->>Node: Maintenance ON + backup + deploy
    Node-->>Ans: SUCCESS

    Ans-->>Sema: Task completed
    Sema->>Admin: Email "SUCCESS" (ACL + customer)
    ERP->>DB: UPDATE status='completed'
```

**Thời gian thực tế user trải nghiệm:**
- 22:00 — Admin nhận email reminder, nhớ ra có deploy
- 22:55 — User online thấy banner 5 phút
- 23:00 — Bắt đầu maintenance
- 23:04 — Deploy xong, user có thể dùng lại

### Use Case 8 — Admin ERP huỷ/sửa lịch đã đặt

**Kênh:** ERP Deployment Manager UI (Admin ERP)

```mermaid
sequenceDiagram
    actor Admin as Admin ERP
    participant ERP
    participant DB as ERP MySQL
    participant Sema as Semaphore API

    Note over Admin,Sema: Trường hợp HUỶ
    Admin->>ERP: Click "Huỷ lịch" trên schedule #87
    ERP-->>Admin: Confirm dialog "Xác nhận huỷ?"
    Admin->>ERP: Xác nhận
    ERP->>Sema: DELETE /api/.../schedules/87
    Sema-->>ERP: 204 No Content
    ERP->>DB: UPDATE status='cancelled'
    ERP-->>Admin: "Đã huỷ lịch"
    ERP->>Admin: Email "Schedule cancelled" (2 admin)

    Note over Admin,Sema: Trường hợp SỬA
    Admin->>ERP: Click "Sửa lịch" + chọn datetime mới
    ERP->>Sema: DELETE schedule cũ (#87)
    Sema-->>ERP: OK
    ERP->>Sema: POST schedule mới
    Sema-->>ERP: { schedule_id: 88 }
    ERP->>DB: UPDATE record với schedule_id mới
    ERP-->>Admin: "Đã cập nhật lịch"
```

### Use Case 9 — Deploy thất bại, hệ thống tự rollback

**Có thể xảy ra với bất kỳ kênh trigger nào (Semaphore UI hoặc ERP UI)**

```mermaid
sequenceDiagram
    participant Trigger as Trigger (ERP hoặc Semaphore)
    participant Sema as Semaphore
    participant Ans as Ansible
    participant Node

    Trigger->>Sema: Trigger deploy v2.4.1
    Sema->>Ans: deploy.yml
    Ans->>Node: SSH, Pre-check OK
    Ans->>Node: Banner 5 phút + Maintenance ON
    Ans->>Node: Backup DB + verify OK
    Ans->>Node: Deploy artifact
    Ans->>Node: artisan migrate
    Node-->>Ans: ✗ Migration lỗi

    Note over Ans: Ansible rescue block triggered
    Ans->>Node: Restore DB từ backup
    Ans->>Node: Restore artifact cũ (v2.4.0)
    Ans->>Node: Rollback verify PASS
    Ans->>Node: reload php-fpm + artisan up
    Node-->>Ans: App UP với version cũ

    Ans-->>Sema: Status: ROLLED_BACK
    Sema->>Trigger: Email "Deploy FAILED — đã rollback về v2.4.0" (2 admin)
```

**Điểm mạnh:** Thay vì dừng và treo maintenance chờ ACF, hệ thống tự động rollback về version trước đó. Chỉ chuyển sang FAILED nếu cả rollback cũng fail.

### Use Case 10 — Pre-check từ chối deploy không an toàn

**Có thể xảy ra với bất kỳ kênh trigger nào**

```mermaid
sequenceDiagram
    participant Trigger as Trigger
    participant Sema as Semaphore
    participant Build as Build CI
    participant Ans as Ansible
    participant Node

    Trigger->>Sema: Trigger deploy
    Sema->>Build: build.yml
    Build-->>Sema: artifact ready
    Sema->>Ans: deploy.yml
    Ans->>Node: SSH, check disk

    Node-->>Ans: ✗ Disk 93% đã dùng
    Note over Ans: Pre-check FAIL
    Ans->>Node: KHÔNG đụng code
    Ans-->>Sema: Status: CANCELLED
    Sema->>Trigger: Email "Không thể deploy" (2 admin)
```

**App vẫn UP** — không vào maintenance, user không bị ảnh hưởng.

### Use Case 11 — Scheduled deploy đúng giờ nhưng bị conflict

**Áp dụng cho cả schedule từ Semaphore UI và ERP UI**

```mermaid
sequenceDiagram
    participant Sema as Semaphore
    participant Ans as Ansible
    participant Node
    participant Admin

    Note over Sema: 23:00 — Scheduled trigger
    Sema->>Ans: deploy.yml (from schedule)
    Ans->>Node: SSH, attempt LOCK_ACQUIRE
    Node-->>Ans: ✗ Lock BUSY<br/>(ACF đang chạy deploy khác)

    Note over Ans: CANCELLED branch
    Ans-->>Sema: Status: CANCELLED (conflict)
    Sema->>Admin: Email "Scheduled deploy SKIPPED do conflict" (2 admin)
    Note over Admin: Admin cần đặt lịch lại thủ công
```

**Xử lý:** Hệ thống không tự retry. Admin nhận email và tự đặt lịch lại vào thời điểm khác nếu muốn.

---

## 5. Kế hoạch triển khai

### 5.1 Tổng quan timeline

```
├────────────────┼────────────────┼────────────────┼────────────────┼────────────────┤
│  Phase 1       │  Phase 2       │  Phase 3       │  Phase 4       │  Phase 5       │
│  Setup Hub     │  Tích hợp ERP  │  Pilot 1       │  Mở rộng       │  Production    │
│  + Build CI    │  Deploy Screen │  instance      │  2-3 instances │  All instances │
│                │  + Schedule    │                │                │                │
└────────────────┴────────────────┴────────────────┴────────────────┴────────────────┘
```

### 5.2 Chi tiết từng Phase

#### Phase 1 — Setup Hub, Build CI & Ansible

| Hạng mục | Mô tả | Người thực hiện |
|---|---|---|
| Tạo VM Deployment Hub | Sakura Cloud VM, Ubuntu 22.04 | ACF DevOps |
| Cài đặt Semaphore | Web UI, REST API, auth | ACF DevOps |
| Cài đặt Build CI toolchain | PHP 7.4, Composer, Node.js, kiểm tra npm config của LTU | ACF DevOps |
| Cài đặt Ansible | Playbook cơ bản, test connection | ACF DevOps |
| Viết `build.yml` | Clone repo, composer, npm build, tar | ACF DevOps |
| Viết `deploy.yml` | Lock + Pre-check + banner + backup + deploy + post-check + up | ACF DevOps |
| Viết `rollback.yml` | Restore DB + artifact cũ | ACF DevOps |
| Test nội bộ | Môi trường mô phỏng | ACF DevOps |

**Bàn giao Phase 1:** Hub hoạt động, ACF có thể build + deploy qua Semaphore UI.

#### Phase 2 — Tích hợp màn hình Deploy + Schedule vào ERP

| Hạng mục | Mô tả | Người thực hiện |
|---|---|---|
| Viết DeploymentController | Gọi GitHub API + Semaphore API | ACF Dev |
| Viết giao diện deployment.blade.php | Version, nút deploy, status mapping | ACF Dev |
| Viết ScheduleController | CRUD schedule, gọi Semaphore Schedules API | ACF Dev |
| Migration `deploy_schedules` table | Lưu schedule metadata local | ACF Dev |
| Modal đặt lịch + UI "Lịch đã đặt" | Datetime picker, validate | ACF Dev |
| Laravel Scheduler cho reminder | Cron mỗi phút, gửi email 1h trước hẹn | ACF Dev |
| Email template reminder | Nội dung thân thiện tiếng Nhật | ACF Dev |
| Thêm route `/_internal/health` | Endpoint cho Ansible verify | ACF Dev |
| Banner cảnh báo 5 phút | Sticky banner + countdown | ACF Dev |
| Cấu hình `.env` cho instance pilot | SEMAPHORE_URL, TOKEN, etc. | ACF DevOps |
| Test end-to-end (deploy ngay) | Admin ERP flow đầy đủ | ACF Dev + LTU |
| Test end-to-end (đặt lịch) | Đặt lịch → reminder → chạy đúng giờ | ACF Dev + LTU |
| Test conflict handling | Đặt lịch trùng với deploy đang chạy | ACF Dev |
| Làm tài liệu hướng dẫn Admin LTU | Quy trình deploy, đặt lịch, nhận diện lỗi | ACF |

**Bàn giao Phase 2:** Admin LTU tự deploy ngay hoặc đặt lịch được từ giao diện ERP.

#### Phase 3 — Pilot 1 Instance đầu tiên

| Hạng mục | Mô tả |
|---|---|
| Thêm node vào Ansible inventory | 1 dòng cấu hình |
| Chạy deploy thử lần 1 | Giờ thấp điểm, Admin LTU giám sát |
| Xác minh banner cảnh báo hoạt động đúng | User thực sự thấy và có 5 phút chuẩn bị |
| Xác minh rollback tự động (test fail migration) | Rollback hoàn tất không cần can thiệp tay |
| Thử chức năng đặt lịch | End-to-end trên 1 instance thật |
| Điều chỉnh giao diện nếu cần | Dựa trên feedback thực tế |

**Bàn giao Phase 3:** 1 instance đầu tiên chạy production với hệ thống mới.

#### Phase 4 — Mở rộng 2–3 instances

| Hạng mục | Mô tả |
|---|---|
| Lặp lại quy trình Phase 2 | Cho 2–3 instance tiếp theo |
| Đào tạo Admin LTU | Sử dụng Semaphore UI, màn hình deploy trên ERP, đặt lịch, đọc trạng thái |
| Viết SOP nội bộ | Quy trình chuẩn khi deploy/rollback/alert |

**Bàn giao Phase 4:** Team LTU có thể tự vận hành, ACF hỗ trợ từ xa.

#### Phase 5 — Production toàn bộ

| Hạng mục | Mô tả |
|---|---|
| Onboard tất cả instances còn lại | Cấu hình `.env` + inventory cho mỗi instance |
| Deploy đầu tiên cho toàn bộ | Từng Admin LTU tự thực hiện, có thể batch deploy từ Hub |
| Chuyển giao tài liệu vận hành | Hướng dẫn sử dụng, xử lý khi lỗi |
| Handover chính thức | LTU tự vận hành, ACF hỗ trợ khi cần |

**Bàn giao Phase 5:** Hệ thống chạy production toàn bộ, LTU tự vận hành.

### 5.3 Điều kiện tiên quyết

Trước khi bắt đầu Phase 1, cần đảm bảo:

- [ ] Source code ERP đã được đưa lên GitHub
- [ ] GitHub Personal Access Token (read-only) đã được cấp cho Hub
- [ ] SSH access từ Hub vào tất cả Node servers
- [ ] Copy cấu hình npm (`.npmrc` nếu có) từ node hiện tại sang Hub Build CI
- [ ] SMTP credentials để Semaphore gửi email thông báo
- [ ] Danh sách email của cả 2 admin (ACL admin + customer admin per instance)
- [ ] Thống nhất cách đặt tên Git tag (ví dụ: `vX.Y.Z`)
- [ ] Danh sách tất cả instances cần tích hợp (IP, tên định danh)
- [ ] Phía LTU cung cấp chi tiết các step để deploy hệ thống hiện tại (xác nhận build script)
- [ ] Semaphore version phải hỗ trợ Schedules API (v2.9+)

---

## 6. Ưu điểm của giải pháp

### 6.1 Khách hàng chủ động hoàn toàn

| Trước | Sau |
|---|---|
| SSH vào từng server, chạy lệnh thủ công | **1 click** trên ERP Deployment Manager |
| Phải liên hệ ACF để yêu cầu cập nhật | Admin tự deploy trên màn hình quản lý deployment khi muốn |
| Phụ thuộc lịch của đội kỹ thuật ACF | Chủ động chọn thời điểm phù hợp |
| Admin phải thức đêm để deploy ngoài giờ | **Đặt lịch deploy**, hệ thống tự chạy đúng giờ |
| Mỗi lần deploy: 30–60 phút cho 5 servers | Build 1 lần trên Hub, deploy song song 5 servers trong ~9 phút mỗi server |
| Phải nhớ từng bước, dễ quên | Playbook thực thi đúng thứ tự, không bỏ bước |
| Không biết tiến trình đang đến đâu | Trạng thái bằng tiếng Nhật có icon, không cần đọc raw log |
| User không được báo trước | **Banner cảnh báo 5 phút** + **email reminder 1h** trước |
| Không biết deploy xong chưa nếu không theo dõi | Email thông báo tự động cho cả 2 admin khi hoàn tất |
| Không có lịch sử | Xem toàn bộ lịch sử deploy + **lịch đã đặt** của instance mình |

### 6.2 Tính năng Đặt lịch mang lại

- **Đặt lịch ngoài giờ** — deploy vào 23h, 1h sáng mà không cần ai thức
- **Email reminder 1h trước** — kịp huỷ nếu nhớ ra vấn đề
- **Banner cảnh báo 5 phút** cho user online đúng giờ hẹn
- **Audit log đầy đủ** — ai đặt, khi nào, lý do, ai huỷ/sửa

### 6.3 Downtime giảm đáng kể

| Bước | Trước (build trên node) | Sau (build trên Hub) |
|---|---|---|
| Build composer + npm | ~25 phút (trong downtime) | ~10 phút (ngoài downtime) |
| Deploy xuống node | ~5 phút | ~4 phút |
| Banner cảnh báo user | không có | 5 phút (app vẫn UP) |
| **Downtime thật** | **~30 phút** | **~4 phút** |

User chỉ bị gián đoạn thật sự trong 4 phút, thay vì 30 phút như giải pháp cũ.

### 6.4 Không cần học thêm công cụ mới

Admin của từng khách hàng **không cần biết** Ansible/Semaphore/cron. Họ chỉ cần vào đúng URL quen thuộc của hệ thống ERP và bấm một nút — giao diện hoàn toàn bằng tiếng Nhật. Đặt lịch bằng datetime picker thân thiện. Tiến trình hiện bằng các bước thân thiện có icon, không có raw log gây rối mắt.

### 6.5 Tích hợp tự nhiên, không phá vỡ hệ thống hiện tại

- **Không thay đổi** database schema, business logic, hay giao diện ERP hiện có
- Chỉ thêm **1 trang mới** (`/admin/deployment`) và **1 route health check** (`/_internal/health`) vào admin panel
- Stack giữ nguyên: Laravel 5.5, PHP 7.4, MySQL
- **Node production nhẹ hơn** — không cần cài Node.js / npm nữa (build đã chuyển lên Hub)

### 6.6 Không có custom code — không có gánh nặng bảo trì

Giải pháp sử dụng **100% open source tools** đã được cộng đồng hàng triệu người dùng kiểm chứng:

- **Ansible Semaphore:** Đang được dùng bởi hàng nghìn tổ chức trên thế giới
- **Ansible:** Standard tool của ngành DevOps, tài liệu phong phú

Khi cần nâng cấp: chỉ cần `apt upgrade` — không cần sửa code.

### 6.7 Bảo mật theo nguyên tắc tối thiểu đặc quyền

Mỗi ERP instance chỉ có thể:
- Trigger deploy cho **chính nó** — không thể deploy instance khác
- Đọc log của **task của mình** — không thể xem task của khách hàng khác
- **Không thể** thay đổi cấu hình Hub hay playbook
- **Không có Agent trên Node** — Ansible dùng SSH có sẵn, được audit kỹ
- **SSH key-based auth** — không có password truyền qua mạng
- **Artifact có checksum sha256** — verify tính toàn vẹn trước khi giải nén

### 6.8 Deploy an toàn với cơ chế bảo vệ nhiều lớp

1. **Build tách biệt** — Build fail không đụng production
2. **Pre-check** — kiểm tra disk, database, git tag, artifact tồn tại
3. **Banner cảnh báo 5 phút** — user có thời gian lưu công việc
4. **Backup có verify** — `mysqldump --single-transaction` + `gunzip -t` + tail marker check
5. **Atomic deployment** — thất bại → tự động rollback về version cũ
6. **HTTP health check** — xác minh app thực sự chạy được trước khi `artisan up`
7. **Email alert cho cả 2 admin** — Admin biết ngay khi có vấn đề dù đã đóng tab
8. **Lock có TTL + PID check** — tự phát hiện và recover zombie lock

### 6.9 Dễ mở rộng khi có khách hàng mới

Thêm instance mới:

```bash
# Bước 1: Thêm 1 dòng vào inventory.ini
client_d  ansible_host=10.0.1.104  node_name="Client D"

# Bước 2: Thêm 5 dòng vào .env của ERP mới
SEMAPHORE_URL=http://10.0.0.1
SEMAPHORE_API_TOKEN=xxx
SEMAPHORE_TEMPLATE_ID=1
SEMAPHORE_THIS_HOST=client_d
INTERNAL_HEALTH_TOKEN=yyy
```

**Không cần** thêm database record, không cần deploy code mới cho Hub, không cần viết thêm code.

### 6.10 Rollback tự động và thủ công

**Tự động:** Khi deploy fail sau maintenance, Ansible rescue block tự chạy — restore DB + artifact cũ trong ~3 phút.

**Thủ công:** Admin click Run trên template "Rollback LTU ERP" → Ansible dùng artifact đã lưu trong store (10 bản gần nhất) → rollback trong ~5 phút.

---

## 7. Rủi ro & Biện pháp giảm thiểu

### 7.1 Bảng rủi ro

| # | Rủi ro | Mức độ | Biện pháp giảm thiểu |
|---|---|---|---|
| R1 | Migration database lỗi giữa chừng | Cao | **Tự động rollback** (restore DB + artifact cũ); chỉ FAILED nếu rollback cũng fail |
| R2 | Network mất kết nối trong khi deploy | Trung bình | Ansible idempotent — chạy lại an toàn; artifact đã được checksum verify |
| R3 | Admin đặt lịch rồi quên → user không kịp chuẩn bị | Trung bình | Email reminder 1h trước + banner 5 phút cảnh báo user online |
| R4 | Hub server down | Trung bình | ERP vẫn chạy bình thường; chỉ mất khả năng deploy mới cho đến khi Hub up lại |
| R5 | Semaphore API Token bị lộ | Thấp | Token chỉ có quyền trigger 1 template; rotate định kỳ; lưu trong `.env` không commit lên git |
| R6 | Admin bấm deploy đồng thời từ nhiều instance | Thấp | Semaphore concurrency + flock với TTL; zombie lock tự recover |
| R7 | Sai phiên bản tag khi deploy | Thấp | Ansible verify tag tồn tại trên GitHub trước khi build |
| R8 | GitHub token bị lộ | Thấp | Token read-only, rotate định kỳ, lưu trong Semaphore Key Store (encrypted) |
| R9 | Build lỗi trên Hub | Trung bình | Build trên Hub → fail trước khi đụng production; email alert ngay |
| R10 | Artifact bị corrupt khi transfer | Thấp | Sha256 checksum verify trên node trước khi giải nén |
| R11 | Backup không khôi phục được | Cao | `--single-transaction` + `gunzip -t` + tail marker check; fail verify → không tiếp tục deploy |
| R12 | Sửa lịch: xoá cũ OK nhưng tạo mới FAIL → mất lịch | Trung bình | Alert admin ngay lập tức để tạo lại; log rõ trong audit |
| R13 | Scheduled deploy đúng giờ nhưng conflict (lock busy) | Thấp | CANCELLED + email báo, không retry tự động; admin đặt lại |
| R14 | Laravel Scheduler cron chết → không gửi reminder | Thấp | Monitoring cron health (uptime ping); deploy vẫn chạy đúng giờ hẹn nhờ Semaphore Schedules |
| R15 | Timezone mismatch giữa ERP và Semaphore | Trung bình | ERP convert datetime user chọn → UTC cron format; document rõ múi giờ hệ thống |

### 7.2 Chi tiết xử lý rủi ro quan trọng

#### R1 — Migration lỗi (rủi ro cao nhất)

**Cơ chế bảo vệ:**

```mermaid
flowchart TD
    Migrate[Bước migrate]
    MigrateOK{Thành công?}
    Rollback[Ansible rescue tự chạy]
    RestoreDB[Restore DB từ backup]
    RestoreArtifact[Restore artifact cũ]
    Verify[Rollback verify]
    RollbackOK{Verify PASS?}
    AppUpOld[App UP với version cũ]
    Failed[FAILED — cần ACF can thiệp]
    AppUpNew[App UP với version mới]
    EmailSuccess[Email SUCCESS 2 admin]
    EmailRollback[Email ROLLED_BACK 2 admin]
    EmailCritical[Email CRITICAL 2 admin]

    Migrate --> MigrateOK
    MigrateOK -- Yes --> AppUpNew
    AppUpNew --> EmailSuccess
    MigrateOK -- No --> Rollback
    Rollback --> RestoreDB
    RestoreDB --> RestoreArtifact
    RestoreArtifact --> Verify
    Verify --> RollbackOK
    RollbackOK -- Yes --> AppUpOld
    AppUpOld --> EmailRollback
    RollbackOK -- No --> Failed
    Failed --> EmailCritical

    style AppUpNew fill:#c8e6c9
    style AppUpOld fill:#fff9c4
    style Failed fill:#ef5350,color:#fff
    style EmailSuccess fill:#c8e6c9
    style EmailRollback fill:#fff9c4
    style EmailCritical fill:#ef5350,color:#fff
```

**Điểm mạnh:** Thay vì dừng và treo maintenance chờ ACF, hệ thống tự rollback trước. Chỉ cần ACF can thiệp khi rollback cũng fail (rất hiếm).

#### R11 — Backup không khôi phục được

**Cơ chế verify 3 tầng:**

1. **Dump bằng `--single-transaction --quick`** → snapshot consistent, không block tables lâu
2. **Verify ngay sau dump:**
   - File tồn tại + size > 1KB
   - `gunzip -t` — integrity check
   - `tail` có marker "Dump completed" — xác nhận dump xong
3. **Nếu bất kỳ check nào fail → ROLLBACK** (không tiếp tục deploy)

Điều này đảm bảo mọi backup được lưu đều có thể restore thành công.

#### R12 — Sửa lịch fail giữa chừng

**Kịch bản:** Admin sửa lịch từ 23:00 sang 22:00 → ERP gọi `DELETE /schedules/87` thành công → gọi `POST /schedules` với time mới → network timeout → không có schedule mới.

**Biện pháp:**
- ERP detect POST fail → alert admin ngay trên UI "Sửa lịch thất bại, vui lòng tạo lại"
- Status trong DB vẫn là `pending` nhưng semaphore_schedule_id không còn tồn tại
- Laravel Scheduler daily job check DB vs Semaphore: phát hiện mismatch → email alert ACF
- Admin UI hiển thị warning "Lịch đang ở trạng thái không đồng bộ, vui lòng đặt lại"

#### R13 — Conflict khi đến giờ scheduled

**Kịch bản:** 23:00 scheduled cho client_a. Cùng lúc ACF đang chạy bulk deploy xuống client_a → lock BUSY.

**Biện pháp:**
- Ansible playbook vào LOCK_ACQUIRE → detect BUSY → chuyển CANCELLED state
- Email gửi cho 2 admin với subject rõ: "[SKIPPED] Scheduled deploy conflict"
- Log chi tiết: lock đang giữ bởi task nào, từ khi nào
- Admin tự quyết có đặt lại lịch không — hệ thống không retry tự động (tránh loop)

#### R15 — Timezone mismatch

**Kịch bản:** ERP server chạy GMT+7, Semaphore Hub chạy UTC. Admin chọn "23:00 giờ Nhật" → nếu không convert → cron chạy lúc "23:00 UTC" (tức 6 giờ sáng hôm sau Nhật Nam).

**Biện pháp:**
- ERP luôn lưu `scheduled_at` ở UTC trong DB
- UI hiển thị theo timezone local của user (từ browser)
- Convert datetime user chọn → UTC → cron expression trước khi gửi Semaphore API
- Document rõ "Semaphore server timezone: UTC" trong SOP

### 7.3 Kế hoạch phục hồi (Recovery Plan)

| Tình huống | Thời gian phát hiện | Thời gian phục hồi | Hành động |
|---|---|---|---|
| Deploy lỗi migration | Tức thì | **~3 phút (auto rollback)** | Ansible rescue tự chạy |
| Rollback tự động lỗi | Email CRITICAL tức thì | 15–30 phút | ACF SSH can thiệp |
| Build fail (composer/npm) | Trước khi đụng node | < 2 phút | ACF fix build config, chạy lại |
| Hub server down | Khi Admin thử deploy | < 5 phút | `systemctl restart semaphore` trên Hub |
| Disk server đầy (pre-check bắt được) | Tức thì khi thử deploy | Dọn dẹp trước | ACF hỗ trợ dọn log/temp files |
| Artifact bị corrupt | Checksum verify bắt được | Re-build | ACF trigger build lại |
| Backup verify fail | Trước khi deploy_artifact | Cancel deploy | ACF investigate MySQL |
| Scheduled deploy conflict | Đúng giờ hẹn | Admin đặt lại | Không tự động retry |

---

## Tóm tắt

### Giải pháp mang lại

1. **Khách hàng tự chủ hoàn toàn** — Admin của từng instance tự deploy hoặc đặt lịch deploy khi muốn, không cần chờ ACF
2. **Hai giao diện đầy đủ tính năng tương đương** — Semaphore UI (ACF) và ERP UI (khách) đều có đầy đủ deploy ngay, đặt lịch, huỷ lịch, sửa lịch, rollback
3. **Đặt lịch ngoài giờ** — Không cần ai thức đêm, hệ thống tự chạy đúng giờ hẹn
4. **Email reminder 1h trước** — Kịp huỷ nếu có vấn đề phát sinh
5. **Tích hợp liền mạch** — UI tiếng Nhật trong ERP, không học công cụ mới
6. **Downtime giảm 85%** — từ ~30 phút xuống ~4 phút
7. **Cảnh báo user trước** — banner 5 phút cho user lưu công việc trước khi maintenance
8. **Tự động rollback** — khi deploy fail, hệ thống tự hoàn tác về version cũ
9. **Backup có verify** — đảm bảo mọi backup đều restore được
10. **HTTP health check** — xác minh app thật sự chạy được trước khi mở cửa cho user
11. **Email cho cả 2 admin** — cả ACL và khách hàng đều nhận thông báo kết quả
12. **Dễ mở rộng** — Thêm khách hàng mới chỉ mất vài phút cấu hình
13. **Không có custom agent** — Ansible kết nối trực tiếp qua SSH, bảo mật cao hơn

---

*Tài liệu này được chuẩn bị bởi ACF cho buổi trình bày giải pháp với khách hàng LTU.*
*Phiên bản 6.0 — tài liệu hoàn thiện, đầy đủ use case cho cả 2 giao diện quản trị.*
*Mọi thắc mắc xin liên hệ đội dự án ACF.*
