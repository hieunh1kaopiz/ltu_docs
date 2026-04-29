# State Machine — Quy trình Cập nhật Tự động (v5.0)
## LTU Centralized Deployment System — Semaphore + Ansible + Build Artifact + Scheduling

---

## 0. Kiến trúc

### 0.1 Sơ đồ kiến trúc tổng thể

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

### 0.2 Luồng hoạt động

1. Semaphore nhận trigger → chạy Build CI playbook **trên Hub** (localhost connection)
2. Build CI: clone repo, `composer install`, `npm ci && npm run production` → đóng gói thành tarball
3. Tarball lưu tại `/var/artifacts/ltu/ltu-<tag>.tar.gz` trên Hub
4. Semaphore chạy Deploy playbook → Ansible SSH vào node → rsync artifact → giải nén → migrate → up
5. **Node production không cần composer, không cần npm, không build** — chỉ tải + giải nén → migrate

### 0.3 Hai cách trigger deploy

| Source | Ai | Cách |
|---|---|---|
| `ACF_HUB` | ACF admin | Mở Semaphore Web UI → chọn template → Run (hoặc đặt Schedule) |
| `CUSTOMER_SELF` | Customer admin | Mở ERP Deploy Management UI → nhấn Deploy (hoặc Đặt lịch) → ERP gọi `POST /api/project/{pid}/tasks` hoặc `POST /api/project/{pid}/schedules` tới Semaphore |

**Bên trong Semaphore trigger cùng Ansible playbook** → state machine bên dưới hoàn toàn giống nhau cho cả 2 nguồn.

---

## 1. Sơ đồ trạng thái

```mermaid
flowchart TD
    IDLE["<b>IDLE</b><br/>App running"]:::up
    SCHEDULED["<b>SCHEDULED</b><br/>Có lịch deploy đang chờ<br/>App vẫn chạy bình thường"]:::scheduled
    BUILD["<b>BUILD_ARTIFACT</b><br/>(on Hub)<br/>composer + npm<br/>→ tarball"]:::hub
    LOCK["<b>LOCK_ACQUIRE</b><br/>Semaphore concurrency<br/>+ flock w/ TTL+PID"]:::up
    PRE["<b>PRE_CHECK</b><br/>disk / DB / tag / RAM<br/>+ artifact exists"]:::up
    WARN["<b>WARN_BANNER</b><br/>ERP shows 5-min<br/>countdown banner"]:::up
    MAINT["<b>MAINTENANCE_ON</b><br/>artisan down<br/>+ grace 10s"]:::down
    LOGOUT["<b>FORCE_LOGOUT</b><br/>clear file sessions"]:::down
    BACKUP["<b>BACKUP</b><br/>mysqldump<br/>--single-transaction<br/>+ verify size/gz"]:::down
    DEPLOY["<b>DEPLOY_ARTIFACT</b><br/>rsync artifact<br/>+ git checkout tag<br/>+ migrate + cache"]:::down
    POST["<b>POST_CHECK</b><br/>version + migration<br/>+ manifest + DB<br/>+ HTTP health"]:::down
    UP["<b>APP_UP</b><br/>systemd reload php-fpm<br/>+ artisan up"]:::starting
    SUCCESS["<b>SUCCESS</b><br/>Semaphore alert<br/>CẢ 2 admin"]:::terminalOk
    CANCELLED["<b>CANCELLED</b><br/>release lock<br/>alert 2 admin"]:::terminalNeutral
    ROLLBACK["<b>ROLLBACK</b><br/>Ansible rescue:<br/>restore DB + code<br/>(+ previous artifact)"]:::down
    ROLLBACK_V["<b>ROLLBACK_VERIFY</b><br/>version + DB<br/>+ manifest + HTTP"]:::down
    FAILED["<b>FAILED</b><br/>maintenance STAYS ON<br/>lock HELD<br/>CRITICAL alert 2 admin"]:::terminalFail

    IDLE -->|"Trigger Deploy NGAY<br/>(ACF_HUB | CUSTOMER_SELF)"| BUILD
    IDLE -->|"Đặt lịch<br/>(ACF_HUB | CUSTOMER_SELF)"| SCHEDULED
    SCHEDULED -->|"Admin huỷ lịch"| IDLE
    SCHEDULED -->|"Admin sửa lịch"| SCHEDULED
    SCHEDULED -->|"Đến giờ hẹn<br/>(Semaphore cron trigger)"| BUILD
    BUILD -->|PASS| LOCK
    BUILD -->|FAIL| CANCELLED
    LOCK -->|ACQUIRED| PRE
    LOCK -->|BUSY / zombie| CANCELLED
    PRE -->|PASS| WARN
    PRE -->|FAIL| CANCELLED
    WARN -->|after countdown| MAINT
    WARN -->|Admin aborts| CANCELLED
    MAINT --> LOGOUT
    LOGOUT --> BACKUP
    BACKUP -->|PASS + verify OK| DEPLOY
    BACKUP -->|FAIL / verify FAIL| ROLLBACK
    DEPLOY -->|PASS| POST
    DEPLOY -->|FAIL / TIMEOUT| ROLLBACK
    POST -->|PASS incl. HTTP| UP
    POST -->|FAIL| ROLLBACK
    UP -->|main flow| SUCCESS
    UP -.->|from rollback| IDLE
    SUCCESS -->|auto| IDLE
    CANCELLED -->|auto| IDLE
    ROLLBACK -->|PASS| ROLLBACK_V
    ROLLBACK -->|FAIL| FAILED
    ROLLBACK_V -->|PASS| UP
    ROLLBACK_V -->|FAIL| FAILED
    FAILED -->|Manual ACF fix| IDLE

    %% Styles
    classDef up             fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20,rx:8,ry:8
    classDef down           fill:#ffccbc,stroke:#d84315,color:#bf360c,rx:8,ry:8
    classDef starting       fill:#fff9c4,stroke:#f9a825,color:#f57f17,rx:8,ry:8
    classDef terminalOk     fill:#81c784,stroke:#2e7d32,color:#ffffff,rx:8,ry:8
    classDef terminalNeutral fill:#90caf9,stroke:#1565c0,color:#ffffff,rx:8,ry:8
    classDef terminalFail   fill:#ef5350,stroke:#c62828,color:#ffffff,rx:8,ry:8
    classDef hub            fill:#ffb74d,stroke:#e65100,color:#212121,rx:8,ry:8
    classDef scheduled      fill:#ce93d8,stroke:#6a1b9a,color:#4a148c,rx:8,ry:8
```

**Chú thích màu:**
- 🟢 **Xanh lá nhạt** — App vẫn UP (200), user truy cập bình thường
- 🟠 **Cam đậm** — State chạy trên **Hub** (không ảnh hưởng production node)
- 🟠 **Cam nhạt** — App DOWN (503), đang trong maintenance (trên node)
- 🟡 **Vàng** — App đang khởi động lại
- 🟣 **Tím nhạt** — SCHEDULED: có lịch deploy đang chờ, app vẫn UP
- 🟢 **Xanh lá đậm** — Terminal state thành công
- 🔵 **Xanh dương** — Terminal state trung tính (huỷ)
- 🔴 **Đỏ** — Terminal state lỗi, cần can thiệp thủ công

---

## 2. Bảng mô tả trạng thái

| State | Tên | Nơi chạy | App status | Timeout | Có thể cancel? |
|---|---|---|---|---|---|
| **IDLE** | Chờ | — | ✅ UP (200) | — | — |
| **SCHEDULED** | Có lịch deploy đang chờ | Hub | ✅ UP (200) | Cho tới giờ hẹn | ✅ (huỷ lịch) |
| **BUILD_ARTIFACT** | Build trên Hub | Hub | ✅ UP (200) | ~10 phút | ✅ |
| **LOCK_ACQUIRE** | Khóa đồng thời | Node | ✅ UP (200) | < 5s | ✅ |
| **PRE_CHECK** | Kiểm tra trước | Node | ✅ UP (200) | 30s | ✅ |
| **WARN_BANNER** | Cảnh báo user | Node (UI) | ✅ UP (200) | 5 phút | ✅ |
| **MAINTENANCE_ON** | Bảo trì | Node | ❌ 503 | 15s | ❌ |
| **FORCE_LOGOUT** | Đăng xuất | Node | ❌ 503 | 10s | ❌ |
| **BACKUP** | Sao lưu + verify | Node | ❌ 503 | 5 phút | ❌ |
| **DEPLOY_ARTIFACT** | Giải nén + migrate | Node | ❌ 503 | ~2 phút | ❌ |
| **POST_CHECK** | Kiểm tra sau (+HTTP) | Node | ❌ 503 | 1 phút | ❌ |
| **APP_UP** | Khởi động lại | Node | 🔄 Starting | 1 phút | ❌ |
| **SUCCESS** | Thành công | — | ✅ UP (200) | < 5s | — |
| **ROLLBACK** | Hoàn tác | Node | ❌ 503 | ~3 phút | ❌ |
| **ROLLBACK_VERIFY** | Verify rollback | Node | ❌ 503 | 1 phút | ❌ |
| **FAILED** | Thất bại | — | ❌ 503 | ∞ | — |
| **CANCELLED** | Đã hủy | — | ✅ UP (200) | — | — |

**Tổng downtime tối đa: ~9 phút** (từ MAINTENANCE_ON đến APP_UP).

---

## 3. Bảng chuyển trạng thái

| From | Event | To | Ghi chú |
|---|---|---|---|
| IDLE | Admin click "Deploy ngay" | BUILD_ARTIFACT | Semaphore trigger build playbook trên Hub |
| IDLE | Admin click "Đặt lịch" + chọn thời điểm | SCHEDULED | Tạo Semaphore schedule qua API |
| SCHEDULED | Admin click "Huỷ lịch" | IDLE | Xoá Semaphore schedule |
| SCHEDULED | Admin click "Sửa lịch" + thời điểm mới | SCHEDULED | Xoá schedule cũ + tạo mới |
| SCHEDULED | Đến giờ hẹn (Semaphore cron trigger) | BUILD_ARTIFACT | Chạy như deploy thường |
| SCHEDULED | Conflict: đến giờ nhưng lock BUSY | CANCELLED | Email báo "Scheduled deploy skipped do conflict" |
| BUILD_ARTIFACT | Build + đóng gói xong, tarball xuất hiện | LOCK_ACQUIRE | Chuyển sang deploy playbook, SSH vào node |
| BUILD_ARTIFACT | composer/npm fail | CANCELLED | Node production chưa bị đụng |
| LOCK_ACQUIRE | Semaphore concurrency OK + flock PASS | PRE_CHECK | — |
| LOCK_ACQUIRE | flock BUSY **và** không phải zombie | CANCELLED | — |
| LOCK_ACQUIRE | flock BUSY **nhưng** PID không tồn tại (zombie) | PRE_CHECK | Auto recover: xóa lock cũ, tạo mới |
| PRE_CHECK | Tất cả PASS + artifact tồn tại trên Hub | WARN_BANNER | App vẫn UP |
| PRE_CHECK | FAIL | CANCELLED | — |
| WARN_BANNER | Countdown 5 phút kết thúc | MAINTENANCE_ON | ERP hiện banner cho user |
| WARN_BANNER | Admin cancel giữa chừng | CANCELLED | — |
| MAINTENANCE_ON | `artisan down` + grace 10s | FORCE_LOGOUT | — |
| FORCE_LOGOUT | Xoá file sessions | BACKUP | — |
| BACKUP | Dump PASS + verify size + `gunzip -t` OK | DEPLOY_ARTIFACT | — |
| BACKUP | Dump FAIL hoặc verify FAIL | ROLLBACK | — |
| DEPLOY_ARTIFACT | rsync + unpack + migrate + cache PASS | POST_CHECK | — |
| DEPLOY_ARTIFACT | Bất kỳ bước FAIL | ROLLBACK | Ansible rescue |
| POST_CHECK | Version + DB + manifest + HTTP health PASS | APP_UP | — |
| POST_CHECK | Bất kỳ check FAIL | ROLLBACK | — |
| APP_UP | PASS | SUCCESS hoặc IDLE-old | SUCCESS từ main, IDLE-old từ rollback |
| SUCCESS | Auto | IDLE | Semaphore alert 2 admin |
| ROLLBACK | Restore PASS | ROLLBACK_VERIFY | — |
| ROLLBACK | Restore FAIL | FAILED | — |
| ROLLBACK_VERIFY | PASS | APP_UP → IDLE-old | Alert "Rolled back" 2 admin |
| ROLLBACK_VERIFY | FAIL | FAILED | — |
| FAILED | ACF fix thủ công | IDLE | Release lock thủ công |
| CANCELLED | Auto | IDLE | Release lock |

---

## 4. Entry/Exit Actions

Playbook được tách thành **2 playbook riêng** do Semaphore gọi tuần tự:

1. `build.yml` — chạy trên Hub (`hosts: localhost`, `connection: local`) → sản phẩm là tarball
2. `deploy.yml` — chạy trên Node (`hosts: {{ target_instance }}`, SSH) → tiêu thụ tarball

### 4.1 BUILD_ARTIFACT (trên Hub — `build.yml`)

```yaml
- hosts: localhost
  connection: local
  gather_facts: no
  vars:
    deploy_tag: "{{ deploy_tag }}"
    workspace: "/var/build/ltu/{{ deploy_tag }}"
    artifact_dir: "/var/artifacts/ltu"
    artifact_name: "ltu-{{ deploy_tag }}.tar.gz"

  tasks:
    - name: Create workspace
      file:
        path: "{{ workspace }}"
        state: directory

    - name: Clone repo at tag
      git:
        repo: "git@github.com:ltu/erp.git"
        dest: "{{ workspace }}/src"
        version: "{{ deploy_tag }}"
        depth: 1
        force: yes

    - name: Composer install (no-dev, optimized)
      command: composer install --no-dev --optimize-autoloader --no-interaction --prefer-dist
      args:
        chdir: "{{ workspace }}/src"
      async: 900
      poll: 10

    - name: Copy npm configuration (if LTU uses private registry)
      copy:
        src: /etc/ltu-build/.npmrc
        dest: "{{ workspace }}/src/.npmrc"
        mode: "0600"
      when: ltu_uses_private_npm_registry | default(false)

    - name: npm ci
      command: npm ci --prefer-offline --no-audit
      args:
        chdir: "{{ workspace }}/src"
      async: 900
      poll: 10

    - name: Laravel Mix production build
      command: npm run production
      args:
        chdir: "{{ workspace }}/src"
      async: 900
      poll: 15

    - name: Remove dev-only files before packaging
      file:
        path: "{{ workspace }}/src/{{ item }}"
        state: absent
      loop:
        - node_modules
        - tests
        - .git
        - .npmrc
        - .env

    - name: Create artifact directory
      file:
        path: "{{ artifact_dir }}"
        state: directory

    - name: Package as tarball
      archive:
        path: "{{ workspace }}/src/"
        dest: "{{ artifact_dir }}/{{ artifact_name }}"
        format: gz

    - name: Compute artifact checksum
      stat:
        path: "{{ artifact_dir }}/{{ artifact_name }}"
        checksum_algorithm: sha256
      register: artifact_info

    - name: Save checksum for deploy playbook to verify
      copy:
        content: "{{ artifact_info.stat.checksum }}"
        dest: "{{ artifact_dir }}/{{ artifact_name }}.sha256"

    - name: Retention — keep last 10 artifacts
      shell: "ls -1t {{ artifact_dir }}/ltu-*.tar.gz | tail -n +11 | xargs -r rm -f"

    - name: Cleanup workspace
      file:
        path: "{{ workspace }}"
        state: absent
```

**Ghi chú quan trọng:**
- Build chạy trên Hub, **không ảnh hưởng** production node
- Build fail → CANCELLED, production vẫn UP nguyên vẹn
- Artifact retention 10 bản gần nhất → đủ cho rollback nhiều bước
- Checksum sha256 được lưu để deploy playbook verify trước khi giải nén
- Cần khảo sát xem LTU dùng npm public hay private registry để quyết định copy `.npmrc`

### 4.2 Deploy playbook skeleton (`deploy.yml`)

```yaml
- hosts: "{{ target_instance }}"
  become: yes
  vars:
    deploy_tag: "{{ deploy_tag }}"
    artifact_name: "ltu-{{ deploy_tag }}.tar.gz"
    artifact_hub_path: "/var/artifacts/ltu/{{ artifact_name }}"
    triggered_by: "{{ lookup('env', 'SEMAPHORE_USER_NAME') | default('unknown') }}"
    source: "{{ source | default('ACF_HUB') }}"

  pre_tasks:
    - block:
        # LOCK_ACQUIRE + PRE_CHECK + WARN_BANNER
      rescue:
        - name: Abort (no rollback, app vẫn UP)
          set_fact:
            final_state: "CANCELLED"
        - meta: end_play

  tasks:
    - block:
        # MAINTENANCE_ON → FORCE_LOGOUT → BACKUP → DEPLOY_ARTIFACT → POST_CHECK → APP_UP

      rescue:
        # ROLLBACK

      always:
        # Release lock nếu không FAILED + ghi audit log
```

### 4.3 LOCK_ACQUIRE (có TTL + PID check)

```yaml
- name: Check existing lock file
  stat:
    path: /var/run/ltu/deploy.lock
  register: lock_stat

- name: Detect zombie lock — PID không tồn tại hoặc TTL hết hạn
  shell: |
    if [ ! -f /var/run/ltu/deploy.lock ]; then echo "no-lock"; exit 0; fi
    pid=$(head -1 /var/run/ltu/deploy.lock)
    ts=$(sed -n '2p' /var/run/ltu/deploy.lock)
    now=$(date +%s)
    # TTL = 30 phút = 1800s
    if [ -z "$pid" ] || ! kill -0 "$pid" 2>/dev/null; then
      echo "zombie-pid"; exit 0
    fi
    if [ -n "$ts" ] && [ $((now - ts)) -gt 1800 ]; then
      echo "zombie-ttl"; exit 0
    fi
    echo "active"
  register: lock_state
  changed_when: false

- name: Fail if lock is actively held
  fail:
    msg: "Another deploy in progress. Lock held by active PID."
  when: lock_state.stdout == "active"

- name: Remove zombie lock (if any)
  file:
    path: /var/run/ltu/deploy.lock
    state: absent
  when: lock_state.stdout in ['zombie-pid', 'zombie-ttl']

- name: Create lock file (task_id + timestamp)
  copy:
    content: |
      {{ semaphore_task_id | default('manual') }}
      {{ ansible_date_time.epoch }}
      {{ triggered_by }}
    dest: /var/run/ltu/deploy.lock
    mode: "0644"
```

### 4.4 PRE_CHECK (+verify artifact tồn tại trên Hub)

```yaml
- name: Verify artifact exists on Hub
  delegate_to: localhost
  stat:
    path: "{{ artifact_hub_path }}"
  register: artifact_stat
  failed_when: not artifact_stat.stat.exists

- name: Verify artifact checksum file exists
  delegate_to: localhost
  stat:
    path: "{{ artifact_hub_path }}.sha256"
  register: checksum_stat
  failed_when: not checksum_stat.stat.exists

- name: Check disk (need >=15GB free)
  shell: df -BG / | awk 'NR==2 {exit ($4+0 < 15)}'

- name: Check RAM < 85%
  shell: free | awk 'NR==2 {exit ($3/$2*100 >= 85)}'

- name: Check DB connectivity (Laravel 5.5)
  command: php artisan tinker --execute="DB::connection()->getPdo(); echo 'OK';"
  register: db_check
  failed_when: "'OK' not in db_check.stdout"
  args:
    chdir: "{{ app_path }}"

- name: Check deploy_tag exists on GitHub
  command: git ls-remote --tags origin refs/tags/{{ deploy_tag }}
  register: tag_check
  failed_when: deploy_tag not in tag_check.stdout
  args:
    chdir: "{{ app_path }}"
```

### 4.5 WARN_BANNER

```yaml
- name: Write warning banner flag (read by ERP UI)
  copy:
    content: |
      {
        "active": true,
        "countdown_end": "{{ (ansible_date_time.epoch | int + 300) | string }}",
        "deploy_tag": "{{ deploy_tag }}",
        "message": "Hệ thống sẽ bảo trì trong 5 phút. Vui lòng lưu công việc của bạn."
      }
    dest: "{{ app_path }}/storage/app/deploy_warning.json"
    mode: "0644"

- name: Wait 5 minutes (show banner to users)
  pause:
    seconds: 300

- name: Check if admin cancelled during countdown
  stat:
    path: "{{ app_path }}/storage/app/deploy_cancel.flag"
  register: cancel_flag
  failed_when: cancel_flag.stat.exists

- name: Clear warning flag
  file:
    path: "{{ app_path }}/storage/app/deploy_warning.json"
    state: absent
```

**Frontend ERP cần:**
- Poll endpoint `GET /admin/deployment/warning-status` mỗi 30s
- Nếu `active=true`, hiện sticky banner trên toàn app với countdown
- Nút "Huỷ deploy" trên banner tạo file `deploy_cancel.flag` → task trên phát hiện

### 4.6 MAINTENANCE_ON

```yaml
- name: Enable Laravel maintenance mode
  command: php artisan down --retry=60 --message="Đang cập nhật hệ thống"
  args:
    chdir: "{{ app_path }}"

- name: Grace period for in-flight requests
  pause:
    seconds: 10
```

### 4.7 FORCE_LOGOUT

```yaml
# Laravel 5.5 mặc định SESSION_DRIVER=file
- name: Clear file-based sessions
  find:
    paths: "{{ app_path }}/storage/framework/sessions"
    patterns: "sess_*"
    file_type: file
  register: session_files

- name: Delete session files
  file:
    path: "{{ item.path }}"
    state: absent
  loop: "{{ session_files.files }}"
  loop_control:
    label: "{{ item.path | basename }}"
```

Ghi chú: nếu khảo sát thấy dự án dùng `SESSION_DRIVER=database`, thay bằng task truncate bảng `sessions`.

### 4.8 BACKUP (có verify sau dump)

```yaml
- name: Set backup path fact
  set_fact:
    backup_path: "/var/backups/ltu/{{ ansible_date_time.iso8601_basic_short }}-{{ semaphore_task_id | default('manual') }}"

- name: Create backup directory
  file:
    path: "{{ backup_path }}"
    state: directory

- name: Dump and compress DB (--single-transaction REQUIRED)
  shell: >
    mysqldump --single-transaction --quick --routines --triggers
    -u{{ db_user }} -p{{ db_pass }} {{ db_name }}
    | gzip > {{ backup_path }}/db.sql.gz
  no_log: true
  async: 300
  poll: 5

- name: Verify dump file exists and has non-trivial size
  stat:
    path: "{{ backup_path }}/db.sql.gz"
  register: dump_stat
  failed_when: not dump_stat.stat.exists or dump_stat.stat.size < 1024

- name: Verify dump integrity (gunzip -t)
  command: "gunzip -t {{ backup_path }}/db.sql.gz"

- name: Verify dump tail shows end-of-dump marker
  shell: "gunzip -c {{ backup_path }}/db.sql.gz | tail -5 | grep -q 'Dump completed'"

- name: Save previous git tag
  shell: "git describe --tags --abbrev=0 > {{ backup_path }}/previous_tag"
  args:
    chdir: "{{ app_path }}"

- name: Save previous artifact name for rollback
  shell: "cat {{ app_path }}/storage/app/deployed_artifact.txt 2>/dev/null > {{ backup_path }}/previous_artifact || echo 'none' > {{ backup_path }}/previous_artifact"

- name: Snapshot .env
  copy:
    src: "{{ app_path }}/.env"
    dest: "{{ backup_path }}/.env.snapshot"
    remote_src: yes

- name: Retention — keep last 7 backups
  shell: "ls -1td /var/backups/ltu/*/ | tail -n +8 | xargs -r rm -rf"
```

**Verify bắt buộc sau mỗi dump:**
1. File tồn tại
2. Size > 1KB (tránh empty/truncated dump)
3. `gunzip -t` integrity check
4. Tail có marker "Dump completed"

### 4.9 DEPLOY_ARTIFACT

```yaml
- name: Fetch and verify artifact checksum
  delegate_to: localhost
  slurp:
    src: "{{ artifact_hub_path }}.sha256"
  register: checksum_content

- name: Transfer artifact from Hub to Node
  synchronize:
    src: "{{ artifact_hub_path }}"
    dest: "/tmp/{{ artifact_name }}"
    mode: push

- name: Verify artifact checksum on Node
  stat:
    path: "/tmp/{{ artifact_name }}"
    checksum_algorithm: sha256
  register: local_artifact
  failed_when: local_artifact.stat.checksum != (checksum_content.content | b64decode | trim)

- name: Stop git from tracking (artifact is source of truth)
  command: git stash --include-untracked
  args:
    chdir: "{{ app_path }}"
  ignore_errors: yes

- name: Checkout the exact tag
  command: "git checkout {{ deploy_tag }}"
  args:
    chdir: "{{ app_path }}"

- name: Extract artifact over app directory
  unarchive:
    src: "/tmp/{{ artifact_name }}"
    dest: "{{ app_path }}/"
    remote_src: yes
    exclude:
      - storage
      - .env

- name: Record deployed artifact name
  copy:
    content: "{{ artifact_name }}"
    dest: "{{ app_path }}/storage/app/deployed_artifact.txt"

- name: Run migrations
  command: php artisan migrate --force --no-interaction
  args:
    chdir: "{{ app_path }}"
  async: 600
  poll: 10

- name: Cache Laravel config/route/view
  command: "php artisan {{ item }}"
  loop:
    - config:cache
    - route:cache
    - view:cache
  args:
    chdir: "{{ app_path }}"

- name: Cleanup artifact on node
  file:
    path: "/tmp/{{ artifact_name }}"
    state: absent
```

**Ghi chú:**
- `vendor/` và `public/js`, `public/css` đã build sẵn → chỉ giải nén
- Không còn `composer install` và `npm run production` trên node
- Thời gian: rsync (30s-2m) + migrate + cache ≈ **2 phút**

### 4.10 POST_CHECK (+HTTP health check)

```yaml
- name: Verify git tag matches
  shell: "[ \"$(git describe --tags --abbrev=0)\" = \"{{ deploy_tag }}\" ]"
  args:
    chdir: "{{ app_path }}"

- name: Verify no pending migrations
  shell: "! php artisan migrate:status 2>/dev/null | grep -q '| N |'"
  args:
    chdir: "{{ app_path }}"

- name: Verify mix-manifest came from new artifact
  stat:
    path: "{{ app_path }}/public/mix-manifest.json"
  register: manifest_stat
  failed_when: not manifest_stat.stat.exists

- name: Verify Laravel bootstraps
  command: php artisan tinker --execute="echo app()->version();"
  register: app_version
  failed_when: "'5.5' not in app_version.stdout"
  args:
    chdir: "{{ app_path }}"

- name: Verify DB query works
  command: php artisan tinker --execute="echo DB::table('migrations')->count();"
  register: db_query
  failed_when: "not (db_query.stdout | trim | regex_search('^[0-9]+$'))"
  args:
    chdir: "{{ app_path }}"

- name: HTTP health check via localhost (bypass maintenance via $except)
  uri:
    url: "http://127.0.0.1/_internal/health"
    headers:
      Host: "{{ app_domain }}"
      X-Internal-Token: "{{ internal_token }}"
    status_code: 200
    timeout: 10
  register: health_result
  failed_when: health_result.status != 200 or health_result.json.app_version != deploy_tag
```

**Endpoint `/_internal/health`** cần được thêm vào Laravel app (code change 1 lần):

```php
// routes/web.php
Route::get('/_internal/health', function () {
    return response()->json([
        'status' => 'ok',
        'app_version' => trim(shell_exec('git describe --tags --abbrev=0')),
        'db' => DB::connection()->getPdo() ? 'ok' : 'fail',
        'php' => PHP_VERSION,
    ]);
})->middleware('internal.token');

// app/Http/Middleware/CheckForMaintenanceMode.php
protected $except = [
    '_internal/health',
];
```

### 4.11 APP_UP

```yaml
- name: Reload php-fpm (reset OPcache)
  systemd:
    name: php-fpm
    state: reloaded

- name: Disable maintenance mode
  command: php artisan up
  args:
    chdir: "{{ app_path }}"
```

Thứ tự `reload php-fpm` → `artisan up` để tránh race — khi maintenance tắt, các worker đã load code mới.

### 4.12 ROLLBACK (Ansible rescue block)

```yaml
rescue:
  - name: Read previous tag
    slurp:
      src: "{{ backup_path }}/previous_tag"
    register: prev_tag_file

  - name: Set prev_tag fact
    set_fact:
      prev_tag: "{{ prev_tag_file.content | b64decode | trim }}"

  - name: Read previous artifact name
    slurp:
      src: "{{ backup_path }}/previous_artifact"
    register: prev_artifact_file

  - name: Set previous artifact fact
    set_fact:
      prev_artifact: "{{ prev_artifact_file.content | b64decode | trim }}"

  # Thứ tự đúng: restore DB TRƯỚC checkout code để code/schema luôn khớp
  - name: Restore MySQL dump FIRST
    shell: "gunzip < {{ backup_path }}/db.sql.gz | mysql -u{{ db_user }} -p{{ db_pass }} {{ db_name }}"
    no_log: true

  - name: Checkout previous tag
    command: "git checkout {{ prev_tag }}"
    args:
      chdir: "{{ app_path }}"

  - name: Check previous artifact exists on Hub
    delegate_to: localhost
    stat:
      path: "/var/artifacts/ltu/{{ prev_artifact }}"
    register: prev_artifact_stat
    when: prev_artifact != 'none'

  - name: Transfer previous artifact
    synchronize:
      src: "/var/artifacts/ltu/{{ prev_artifact }}"
      dest: "/tmp/{{ prev_artifact }}"
      mode: push
    when: prev_artifact != 'none' and prev_artifact_stat.stat.exists

  - name: Extract previous artifact
    unarchive:
      src: "/tmp/{{ prev_artifact }}"
      dest: "{{ app_path }}/"
      remote_src: yes
      exclude:
        - storage
        - .env
    when: prev_artifact != 'none' and prev_artifact_stat.stat.exists

  - name: Rebuild Laravel cache
    command: "php artisan {{ item }}"
    loop:
      - config:cache
      - route:cache
      - view:cache
    args:
      chdir: "{{ app_path }}"
```

### 4.13 ROLLBACK_VERIFY

```yaml
- name: Verify rollback — git tag
  shell: "[ \"$(git describe --tags --abbrev=0)\" = \"{{ prev_tag }}\" ]"
  args:
    chdir: "{{ app_path }}"

- name: Verify rollback — DB readable
  command: php artisan tinker --execute="echo DB::table('migrations')->count();"
  register: rb_db
  failed_when: "not (rb_db.stdout | trim | regex_search('^[0-9]+$'))"
  args:
    chdir: "{{ app_path }}"

- name: Verify rollback — assets present
  stat:
    path: "{{ app_path }}/public/mix-manifest.json"
  register: rb_manifest
  failed_when: not rb_manifest.stat.exists

- name: Verify rollback — HTTP health check
  uri:
    url: "http://127.0.0.1/_internal/health"
    headers:
      Host: "{{ app_domain }}"
      X-Internal-Token: "{{ internal_token }}"
    status_code: 200
  register: rb_health
  failed_when: rb_health.json.app_version != prev_tag
```

Nếu tất cả PASS → tiếp tục APP_UP để đưa app trở lại (với bản cũ).
Nếu FAIL → raise exception → Semaphore task = failed → email 2 admin.

### 4.14 SCHEDULED

**Entry:** Khi Admin đặt lịch thành công, ERP gọi Semaphore Schedules API tạo cron entry.

```
POST /api/project/{project_id}/schedules
Authorization: Bearer <token>
Content-Type: application/json

{
  "project_id": 1,
  "template_id": 2,
  "name": "client_a-deploy-v2.4.1-20260426-2300",
  "cron_format": "0 23 26 4 *",
  "active": true,
  "environment": {
    "deploy_tag": "v2.4.1",
    "target_host": "client_a",
    "source": "CUSTOMER_SELF",
    "triggered_by": "admin@client-a.com",
    "scheduled_reason": "Deploy cuối tuần ngoài giờ"
  }
}
```

**State lưu trữ:** ERP lưu `schedule_id` trả về từ Semaphore vào database local:

```sql
CREATE TABLE deploy_schedules (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    semaphore_schedule_id INT NOT NULL,
    instance_id VARCHAR(64) NOT NULL,
    deploy_tag VARCHAR(32) NOT NULL,
    scheduled_at DATETIME NOT NULL,
    created_by VARCHAR(128) NOT NULL,
    reason TEXT,
    status ENUM('pending', 'reminded', 'running', 'cancelled', 'completed') DEFAULT 'pending',
    created_at DATETIME,
    updated_at DATETIME,
    INDEX idx_status_scheduled (status, scheduled_at)
);
```

**Exit (huỷ lịch):** `DELETE /api/project/{pid}/schedules/{schedule_id}` + ERP update `status = 'cancelled'`.

**Exit (sửa lịch):** Xoá schedule cũ + tạo mới (Semaphore không hỗ trợ PUT atomic) → ERP update record với `schedule_id` mới.

**Exit (đến giờ hẹn):** Semaphore cron tự trigger → Ansible playbook chạy như deploy thường. ERP polling phát hiện task running → update `status = 'running'`.

### 4.15 Email reminder 1 giờ trước

ERP có Laravel Scheduler (cron job mỗi phút) check:

```php
// app/Console/Commands/SendDeployReminder.php
public function handle()
{
    $upcomingDeploys = DB::table('deploy_schedules')
        ->where('status', 'pending')
        ->whereBetween('scheduled_at', [
            now()->addMinutes(58),
            now()->addMinutes(62)
        ])
        ->get();

    foreach ($upcomingDeploys as $schedule) {
        Mail::to([$aclAdmin, $schedule->created_by])
            ->send(new DeployReminderMail($schedule));

        DB::table('deploy_schedules')
            ->where('id', $schedule->id)
            ->update(['status' => 'reminded']);
    }
}
```

Laravel Scheduler config:
```php
$schedule->command('deploy:send-reminder')->everyMinute();
```

**Nội dung email reminder:**
```
[LTU] Nhắc nhở: Cập nhật hệ thống trong 1 giờ

Kính gửi Admin,

Hệ thống sẽ được cập nhật theo lịch đã đặt:

• Instance: Client A
• Phiên bản: v2.3.0 → v2.4.1
• Thời điểm: 26/04/2026 23:00 (còn 1 giờ)
• Đặt bởi: admin@client-a.com
• Lý do: Deploy cuối tuần ngoài giờ

Nếu cần huỷ lịch, vui lòng truy cập:
→ https://erp.client-a.com/admin/deployment

Trân trọng.
```

### 4.16 SUCCESS / FAILED / CANCELLED — Semaphore xử lý notification

Không cần Ansible task custom gửi email. Semaphore tự gửi khi task kết thúc:

**Setup trong Semaphore Project Settings → Alerts:**
- `On Success` + `On Failure`: enable cả hai
- Email recipients: cấu hình 2 group:
  - `acl-admin@ltu.local` (chung cho mọi instance)
  - `customer-admin-{{ instance_id }}@...` (per-instance, lấy từ inventory var)

Template email chứa Task ID, status, deploy tag, triggered by, link tới Semaphore task output để xem log.

Audit log ghi vào file:

```yaml
always:
  - name: Append audit log
    lineinfile:
      path: /var/log/ltu/audit.log
      line: "{{ ansible_date_time.iso8601 }} {{ semaphore_task_id | default('-') }} {{ source }} {{ triggered_by }} {{ deploy_tag }} {{ final_state | default('UNKNOWN') }}"
      create: yes

  - name: Release lock (except on FAILED)
    file:
      path: /var/run/ltu/deploy.lock
      state: absent
    when: final_state != 'FAILED'
```

### 4.17 Conflict handling (đến giờ nhưng lock BUSY)

Khi đến giờ scheduled nhưng có deploy khác đang chạy, Ansible playbook vào LOCK_ACQUIRE → phát hiện lock active → chuyển CANCELLED state. Email gửi cho cả 2 admin có tag đặc biệt:

```
[LTU] Scheduled deploy SKIPPED do conflict

Scheduled deploy v2.4.1 cho Client A (đặt bởi admin@client-a.com)
đã bị SKIP lúc 23:00 ngày 26/04 vì:
→ Instance đang có deploy khác chạy (task #342 - triggered by ACF)

Vui lòng đặt lịch lại nếu cần.
```

---

## 5. Flow phụ: Đặt lịch / Huỷ lịch / Sửa lịch

### 5.1 Đặt lịch

```mermaid
sequenceDiagram
    actor Admin
    participant ERP
    participant DB as ERP DB
    participant Sema as Semaphore API

    Admin->>ERP: Click "Đặt lịch" + chọn datetime + reason
    ERP->>ERP: Validate: không phải quá khứ,<br/>không trùng lịch khác,<br/>cảnh báo nếu trong giờ cao điểm
    ERP->>Sema: POST /api/.../schedules (cron_format, env vars)
    Sema-->>ERP: { schedule_id: 87 }
    ERP->>DB: INSERT INTO deploy_schedules
    ERP-->>Admin: "Đã đặt lịch v2.4.1 lúc 26/04 23:00"

    Note over ERP: Trước giờ hẹn 1h
    ERP->>Admin: Email reminder (scheduler cron)

    Note over Sema: Đúng giờ hẹn
    Sema->>Sema: Cron trigger → Build + Deploy flow
```

### 5.2 Huỷ lịch

```mermaid
sequenceDiagram
    actor Admin
    participant ERP
    participant DB as ERP DB
    participant Sema as Semaphore API

    Admin->>ERP: Click "Huỷ lịch" trên schedule #87
    ERP->>Admin: Confirm dialog "Bạn chắc chắn huỷ?"
    Admin->>ERP: Xác nhận
    ERP->>Sema: DELETE /api/.../schedules/87
    Sema-->>ERP: 204 No Content
    ERP->>DB: UPDATE status = 'cancelled'
    ERP-->>Admin: "Đã huỷ lịch deploy"
    ERP->>Admin: Email "Schedule cancelled" (2 admin)
```

### 5.3 Sửa lịch

Semaphore API không hỗ trợ PUT schedule atomic. ERP thực hiện xoá + tạo mới:

```mermaid
sequenceDiagram
    actor Admin
    participant ERP
    participant Sema as Semaphore API

    Admin->>ERP: Click "Sửa lịch" + chọn datetime mới
    ERP->>Sema: DELETE schedule cũ
    Sema-->>ERP: OK
    ERP->>Sema: POST schedule mới
    Sema-->>ERP: { schedule_id: 88 (mới) }
    ERP->>ERP: UPDATE DB với schedule_id mới
    ERP-->>Admin: "Đã cập nhật lịch"
```

**Rủi ro:** Nếu POST mới fail sau khi DELETE thành công → mất lịch. ERP cần handle: fail → alert admin ngay, để admin tạo lại.

---

## 6. Flow phụ: Update Available Detection

Requirement yêu cầu hiển thị "Update Available" trên cả 2 UI (Semaphore + ERP).

**Nhánh 1 — Semaphore UI (ACF admin):**
- Custom script trong Semaphore chạy `GET /repos/{owner}/{repo}/releases/latest` định kỳ (cron job qua Semaphore's Schedule feature)
- So sánh với tag hiện tại của từng instance (lấy qua Ansible ad-hoc: `git describe --tags`)
- Hiển thị badge trong Semaphore UI: "Update Available: v2.5.0" cho các instance chưa up-to-date

**Nhánh 2 — ERP Deploy Management UI (customer admin):**
- ERP có cron job (Laravel Scheduler) poll GitHub API mỗi 5-10 phút
- Lưu `latest_available_tag` vào DB (bảng `system_settings`)
- So sánh với tag đang chạy (lấy từ `git describe --tags` qua `exec` hoặc lưu sẵn trong DB khi deploy xong)
- Badge "Update Available" hiển thị ở góc màn hình ERP Deploy Management

**Alternative (giảm poll):** GitHub webhook → Semaphore endpoint `/api/webhook/github` (cần custom) → Semaphore ghi vào DB → ERP + Admin UI cùng đọc.

---

## 7. Log realtime & UI status mapping

ERP UI không hiện raw Ansible log mà map state → bước thân thiện.

### Mapping bảng

| Ansible state | Hiển thị trên ERP UI (tiếng Việt) | Icon |
|---|---|---|
| *(IDLE - no schedule)* | Sẵn sàng | ⚪ |
| SCHEDULED | Có lịch chờ: {datetime} | ⏰ |
| BUILD_ARTIFACT | Đang chuẩn bị gói cài đặt trên máy chủ trung tâm | ⚙️ |
| LOCK_ACQUIRE | Đang khoá hệ thống | 🔒 |
| PRE_CHECK | Đang kiểm tra điều kiện | 🔍 |
| WARN_BANNER | Thông báo tới người dùng (5 phút) | ⏰ |
| MAINTENANCE_ON | Đang chuyển sang chế độ bảo trì | 🔧 |
| FORCE_LOGOUT | Đang đăng xuất người dùng | 🚪 |
| BACKUP | Đang sao lưu dữ liệu | 💾 |
| DEPLOY_ARTIFACT | Đang cập nhật phần mềm | 📦 |
| POST_CHECK | Đang kiểm tra sau cập nhật | ✅ |
| APP_UP | Đang khởi động lại hệ thống | 🚀 |
| SUCCESS | Cập nhật thành công | ✅ |
| ROLLBACK | Đang hoàn tác do lỗi | ↩️ |
| FAILED | Cập nhật thất bại — đã thông báo kỹ thuật | ❌ |

### Luồng giao tiếp

1. ERP UI gọi `POST /api/project/{pid}/tasks` → nhận `task_id`
2. ERP UI poll `GET /api/project/{pid}/tasks/{task_id}` mỗi 2s → nhận status + `status_key` custom field
3. `status_key` do playbook ghi vào biến custom của Semaphore task
4. ERP UI đọc `status_key` → lookup bảng trên → render message

**Raw log vẫn có nút "Xem chi tiết kỹ thuật"** — mở modal cho ai muốn xem.

### Banner cảnh báo 5 phút

Khi state = WARN_BANNER, ERP UI hiển thị sticky banner trên tất cả trang:

```
╔════════════════════════════════════════════════════╗
║ ⏰ Hệ thống sẽ bảo trì trong 4 phút 23 giây        ║
║ Vui lòng lưu công việc của bạn. Phiên bản mới: v2.4.1 ║
║                                          [Huỷ]     ║
╚════════════════════════════════════════════════════╝
```

Nút "Huỷ" chỉ hiển thị cho user có quyền admin deployment.

---

## 8. Quy tắc bất biến (Invariants)

```
1. LOCK có TTL 30 phút + PID check. Deploy mới tự phát hiện zombie lock
   (PID không tồn tại hoặc TTL expired) và cleanup.
   FAILED: lock GIỮ NGUYÊN đến khi ACF can thiệp.

2. FAILED → KHÔNG tự động artisan up.

3. BACKUP nằm SAU FORCE_LOGOUT → snapshot DB consistent.

4. BACKUP PHẢI có `--single-transaction --quick` và verify:
   - File exists + size > 1KB
   - `gunzip -t` PASS
   - Tail có marker "Dump completed"
   Verify FAIL → ROLLBACK.

5. PRE_CHECK FAIL → CANCELLED, app vẫn UP.
   FAIL sau MAINTENANCE_ON → Ansible rescue → ROLLBACK.

6. BUILD_ARTIFACT chạy TRÊN HUB, không đụng node production.
   Build FAIL → CANCELLED, production UP nguyên vẹn.

7. Node production KHÔNG có composer, KHÔNG có npm build.
   Chỉ tiêu thụ artifact tarball đã build sẵn.

8. ROLLBACK thứ tự: restore DB → checkout code → giải nén artifact cũ.
   Tránh composer chạy với schema không khớp code.

9. ROLLBACK → bắt buộc qua ROLLBACK_VERIFY (incl. HTTP health) trước APP_UP.

10. APP_UP thứ tự: reload php-fpm TRƯỚC artisan up.

11. POST_CHECK bắt buộc có HTTP health check local
    (bypass maintenance qua route $except).

12. Session flush: chỉ xoá file `storage/framework/sessions/`.

13. Email notification: Semaphore tự gửi CẢ 2 admin
    (acl-admin + customer-admin) ở SUCCESS/FAILED/CANCELLED.

14. Command Laravel compat 5.5:
    KHÔNG dùng db:monitor, config:show, about (Laravel 9+).

15. Playbook dùng 2 file tách biệt:
    - build.yml trên Hub (connection: local)
    - deploy.yml trên Node (SSH)
    Semaphore chạy tuần tự build.yml → deploy.yml.

16. Ansible task có `become: yes` để reload php-fpm + `no_log: true` cho
    mọi task chạm credential.

17. ERP trigger qua Semaphore API, KHÔNG shell_exec trên node.

18. UI mapping state → bước thân thiện. Raw log chỉ hiện khi user
    bấm "Xem chi tiết kỹ thuật".

19. Banner cảnh báo user 5 phút trước MAINTENANCE_ON.

20. Audit log ghi mọi transition: timestamp, task_id, source,
    triggered_by, deploy_tag, final_state.

21. SCHEDULED chỉ tồn tại ONE-TIME, không recurring.
    Mỗi deploy là một sự kiện có tag cụ thể, không lặp lại tự động.

22. Chỉ cho phép 1 pending schedule per instance tại mỗi thời điểm.
    Admin muốn đặt lịch mới phải huỷ lịch cũ trước.

23. Scheduled deploy bị conflict (lock busy) → CANCELLED + email báo.
    KHÔNG retry tự động. Admin phải đặt lịch lại thủ công.

24. Email reminder gửi đúng 1 lần cho mỗi schedule, ~1 giờ trước giờ hẹn.
    Gửi cho cả 2 admin (ACL + customer) giống email success/fail.

25. Huỷ lịch: ERP gọi Semaphore DELETE API + update DB local.
    Gửi email thông báo 2 admin.

26. Sửa lịch = xoá lịch cũ + tạo lịch mới (Semaphore không hỗ trợ PUT).
    Nếu tạo mới fail sau khi xoá → alert admin khẩn cấp để tạo lại.

27. UI cảnh báo khi đặt lịch trong giờ cao điểm (8h-22h) nhưng KHÔNG cấm.
    Admin có quyền tự quyết, cảnh báo chỉ để reminder.

28. Audit log SCHEDULED ghi: ai tạo, khi nào, giờ hẹn, lý do,
    ai huỷ/sửa (nếu có), và kết quả cuối cùng (ran / cancelled / conflict).
```

---

## 9. Timeout & Downtime budget

| State | Nơi chạy | Timeout | App status |
|---|---|---|---|
| BUILD_ARTIFACT | Hub | ~10 phút | UP (hub only) |
| LOCK_ACQUIRE | Node | 5s | UP |
| PRE_CHECK | Node | 30s | UP |
| WARN_BANNER | Node (UI) | 5 phút | UP |
| MAINTENANCE_ON | Node | 15s | → DOWN |
| FORCE_LOGOUT | Node | 10s | DOWN |
| BACKUP (+verify) | Node | 5 phút | DOWN |
| DEPLOY_ARTIFACT | Node | 2 phút | DOWN |
| POST_CHECK | Node | 1 phút | DOWN |
| APP_UP | Node | 1 phút | Starting |
| **DOWNTIME TỔNG** | | **~9 phút** | |
| ROLLBACK + VERIFY | Node | +4 phút | DOWN |

Build 10 phút trên Hub không tính vào downtime vì node production vẫn phục vụ user bình thường trong suốt thời gian build.

Ansible playbook timeout overall: set `ANSIBLE_TIMEOUT=3600` (1 giờ) để đủ buffer cho rollback.

Scheduled deploy chạy đúng flow như trigger ngay — downtime tổng vẫn ~9 phút. Khác biệt: user có thời gian chuẩn bị từ trước (đặt lịch cách giờ hiện tại).

---

## 10. Phân biệt trigger source

| Khía cạnh | `ACF_HUB` | `CUSTOMER_SELF` |
|---|---|---|
| UI | Semaphore Web UI | ERP Deploy Management UI |
| Auth | Semaphore user (LDAP/local) | Customer admin của ERP |
| Trigger ngay | Click Run trên Semaphore | ERP POST `/api/.../tasks` |
| Đặt lịch | Semaphore Schedules UI | ERP "Đặt lịch" modal |
| Huỷ/Sửa lịch | Semaphore Schedules UI | ERP "Lịch đã đặt" section |
| Chọn tag | Semaphore survey var | ERP dropdown (lọc tag stable) |
| Log realtime | Semaphore UI native | ERP poll `GET /tasks/{id}/output` map thân thiện |
| Email kết thúc | Semaphore → CẢ 2 admin | Semaphore → CẢ 2 admin |
| Email reminder 1h trước | Semaphore (nếu enable) | ERP Laravel Scheduler |
| Rollback manual | ACF có SSH + Semaphore | Chờ ACF |

**Playbook Ansible giống nhau** trong cả 2 trường hợp. Khác biệt chỉ ở tầng trigger, permission, notification recipient và nguồn var `source` (dùng để phân biệt trong audit log).

---

*State Machine — LTU Automatic Update Process v5.0*
*Tài liệu hoàn thiện — tất cả nội dung đều nằm trong file này.*
