# BÁO CÁO ĐỒ ÁN THỰC HÀNH
## Môn học: Hệ điều hành Linux & Ứng dụng

---

<div align="center">

**ĐẠI HỌC QUỐC GIA TP. HỒ CHÍ MINH**  
**TRƯỜNG ĐẠI HỌC KHOA HỌC TỰ NHIÊN**  
**KHOA CÔNG NGHỆ THÔNG TIN**

# HỆ THỐNG TASKOPS: ỨNG DỤNG WEB QUẢN LÝ CÔNG VIỆC VÀ BỘ CÔNG CỤ VẬN HÀNH, BẢO MẬT, SAO LƯU TRÊN LINUX

**Loại hình đồ án:** Đồ án hợp nhất (Thành phần 1: Hạ tầng, Web & Bảo mật · Thành phần 2: Ứng dụng & CSDL · Thành phần 3: Vận hành & Tự động hóa)

</div>

---

### Thông tin nhóm thực hiện

| STT | Họ và tên | MSSV | Tài khoản VM / Git | Vai trò chính | Thành phần phụ trách |
|---|---|---|---|---|---|
| 1 | Nguyễn Hữu Tường Vân | `24120489` | `van` (`Nguyen Van`) | Hạ tầng VM, lưu trữ & mạng | Thành phần 1 (Nhóm A: A01–A10) |
| 2 | Huỳnh Minh Thuận | `24120459` | `thuan` (`Thuan54`) | Ứng dụng Web, CSDL, Reverse Proxy, Systemd & Logrotate | Thành phần 1 (Nhóm E), Thành phần 2 (Nhóm B, C, D, H) & Thành phần 3 (Nhóm F5) |
| 3 | Nguyễn Lê Đức Nhật | `24120403` | `nhat` (`NguyenNhatUS`) | Gia cố bảo mật hệ thống | Thành phần 1 (Nhóm G: G01–G03) |
| 4 | Nguyễn Tấn Vinh | `24120492` | `vinh` (`vight`) | Toolkit Core & Lập lịch sao lưu | Thành phần 3 (Nhóm F1: F01–F05, F6: F15) |
| 5 | Huỳnh Bá Thi | `24120251` | `thi` (`Huynh Ba Thi`) | Triển khai tự động, Sao lưu, Khôi phục & Giám sát | Thành phần 3 (Nhóm F2: F06–F07, F3: F08–F11, F4: F12–F13) |

---

## Mục lục

1. [Chương 1: Tổng quan Hệ thống & Phân công Công việc](#chương-1-tổng-quan-hệ-thống--phân-công-công-việc)
2. [Chương 2: Các bước Xây dựng & Cấu hình Hệ thống](#chương-2-các-bước-xây-dựng--cấu-hình-hệ-thống)
3. [Chương 3: Gia cố Bảo mật Hệ thống](#chương-3-gia-cố-bảo-mật-hệ-thống)
4. [Chương 4: Sao lưu & Khôi phục Dữ liệu](#chương-4-sao-lưu--khôi-phục-dữ-liệu)
5. [Chương 5: Bộ Công cụ Vận hành & Tự động hóa Bash](#chương-5-bộ-công-cụ-vận-hành--tự-động-hóa-bash)
6. [Chương 6: Đánh giá, Bảng kiểm Yêu cầu & Kịch bản Demo](#chương-6-đánh-giá-bảng-kiểm-yêu-cầu--kịch-bản-demo)
7. [Phụ lục](#phụ-lục)

---

## Chương 1: Tổng quan Hệ thống & Phân công Công việc

### 1.1 Hướng đồ án hợp nhất

Nhóm xây dựng **TaskOps** như một hệ thống hợp nhất duy nhất kết hợp ứng dụng web quản lý công việc (To-Do App) với hạ tầng máy chủ Linux được gia cố bảo mật và bộ công cụ vận hành tự động bằng Bash. Hệ thống bao phủ trọn vẹn ba thành phần bắt buộc của đề bài:

1. **Thành phần 1 — Hạ tầng, Web & Bảo mật:** Triển khai kiến trúc 2 máy ảo (VM1 phục vụ dịch vụ chính và VM2 tiếp nhận sao lưu theo nguyên tắc 3-2-1), cấu hình Nginx làm reverse proxy với tối thiểu 2 virtual host (`taskops.local` và `status.local`), TLS/HTTPS tự ký (kèm chuyển hướng HTTP → HTTPS) và gia cố toàn diện (UFW, SSH, Fail2ban, Auditd, Lynis).
2. **Thành phần 2 — Ứng dụng & Cơ sở dữ liệu:** Ứng dụng Node.js/Express + TypeScript kết hợp giao diện React/TypeScript, giao tiếp với PostgreSQL qua role đặc quyền tối thiểu (`taskops_app`), cô lập CSDL trên `127.0.0.1:5432`, vận hành qua dịch vụ systemd (`Restart=on-failure`, `EnvironmentFile` hạn chế quyền, log đẩy về `journald`).
3. **Thành phần 3 — Vận hành & Tự động hóa:** Bộ công cụ Bash `/opt/taskops-toolkit` với menu CLI tương tác điều phối các tác vụ triển khai (`deploy`), sao lưu (`backup`), khôi phục (`restore`), kiểm tra sức khỏe (`healthcheck`), xoay vòng log (`logrotate`) và cảnh báo đa kênh (Telegram / `msmtp`).

### 1.2 Môi trường triển khai, cấu hình VM & mạng

| Thành phần | Thông số cấu hình |
|---|---|
| **Trình ảo hóa** | VMware Workstation / Player |
| **Hệ điều hành khách** | Ubuntu 22.04 LTS Server (phiên bản không giao diện đồ họa — headless; một số thử nghiệm đơn lẻ của toolkit core kiểm chứng thêm trên Ubuntu 24.04) |
| **Máy chủ chính (VM1)** | Hostname: `todo-primary` · IP Host-Only: `192.168.56.10` |
| **Máy chủ sao lưu (VM2)** | Hostname: `todo-backup` · IP Host-Only: `192.168.56.20` |
| **Chế độ mạng** | Host-Only `192.168.56.0/24` (kết nối nội bộ giữa Host, VM1 và VM2) kết hợp mạng overlay **Tailscale** + **MagicDNS** phục vụ quản trị SSH từ xa giữa các thành viên (A01–A03) |
| **Lưu trữ bổ sung** | Ổ đĩa thứ hai dung lượng 10 GB (`/dev/sdb`, phân vùng `/dev/sdb1`, định dạng `ext4`), gắn bền vững qua `/etc/fstab` bằng `UUID` vào `/srv/backup` (`defaults,nofail 0 2`); trên VM2 thiết lập thư mục nhận `rsync` tại `/srv/backup/incoming/` |
| **Tài khoản quản trị** | 5 tài khoản non-root có quyền `sudo`: `van`, `vinh`, `thuan`, `nhat`, `thi` |

### 1.3 Kiến trúc tổng thể & Luồng xử lý End-to-End

```mermaid
flowchart TD
    Client["Client (Browser / curl)"] -->|"HTTP :80 -> 301 HTTPS :443"| UFW["UFW Firewall (Default Deny Inbound, Allow 22/80/443)"]
    UFW -->|"TCP :443 (TLS Self-Signed)"| Nginx["Nginx Reverse Proxy (VM1: todo-primary)"]

    subgraph VM1["VM1: todo-primary (192.168.56.10)"]
        Nginx -->|"vhost: taskops.local /"| StaticApp["Static React Build (/var/www/taskops-app)"]
        Nginx -->|"vhost: taskops.local /api/ (proxy_pass)"| Backend["Node.js + Express Backend (127.0.0.1:5000, taskops.service)"]
        Nginx -->|"vhost: status.local /"| StatusPage["Static Status Page (/var/www/taskops-status)"]
        Backend -->|"TCP 127.0.0.1:5432 (role: taskops_app)"| Postgres["PostgreSQL Database (db: taskops, table: tasks)"]
        Toolkit["TaskOps Bash Toolkit (/opt/taskops-toolkit)"] -->|"deploy / healthcheck / logrotate"| Nginx
        Toolkit -->|"status / restart / health"| Backend
        Toolkit -->|"pg_dump / restore"| Postgres
        Toolkit -->|"Luu tru cuc bo + retention 7 ngay"| Disk1["/srv/backup (10GB ext4 via /etc/fstab)"]
    end

    subgraph VM2["VM2: todo-backup (192.168.56.20)"]
        Disk2["/srv/backup/incoming/ (10GB ext4 via /etc/fstab)"]
    end

    Toolkit -->|"rsync -az qua SSH key (F10)"| Disk2
    Toolkit -->|"Canh bao su co (F13)"| Alert["Telegram Bot API / Email msmtp"]
```

**Mô tả luồng xử lý yêu cầu đầu-cuối (End-to-End Request Flow):**

1. **Client → Tường lửa & Nginx:** Người dùng hoặc `curl` gửi yêu cầu tới `taskops.local` hoặc `status.local`. UFW chỉ cho phép các gói tin đến các cổng `22`, `80`, `443`. Mọi yêu cầu HTTP tại cổng `80` được Nginx chuyển hướng `301` sang HTTPS cổng `443` sử dụng chứng chỉ tự ký.
2. **Nginx Virtual Host & Reverse Proxy:**
   - Với `status.local`: Nginx trả về trang HTML trạng thái hệ thống được cập nhật định kỳ bởi `logrotate.sh`.
   - Với `taskops.local`: Các đường dẫn tĩnh `/` phục vụ giao diện React đã build; các đường dẫn `/api/` được `proxy_pass` về `http://127.0.0.1:5000` kèm các header `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`.
3. **Ứng dụng Backend & Systemd:** Dịch vụ `taskops.service` (chạy bằng user non-root, đọc biến môi trường từ `/etc/taskops/taskops.env`) xử lý nghiệp vụ CRUD và `/api/health`, đẩy log trực tiếp ra `journald`.
4. **Cơ sở dữ liệu PostgreSQL:** PostgreSQL chỉ lắng nghe trên `127.0.0.1:5432`. Ứng dụng kết nối bằng role `taskops_app` chỉ được cấp quyền thao tác trên bảng `tasks`, hoàn toàn tách biệt với superuser `postgres`.
5. **Vận hành & Sao lưu ngoài máy (Off-host):** Bộ công cụ Bash thực hiện triển khai, giám sát, xoay vòng log và sao lưu định kỳ lúc 02:00 sang phân vùng `/srv/backup` trên VM1, sau đó đồng bộ qua `rsync` (xác thực khóa SSH) sang `/srv/backup/incoming/` trên VM2 và gửi cảnh báo qua Telegram/`msmtp` khi vượt ngưỡng hoặc có lỗi.

![Hình 1: Sơ đồ kiến trúc hệ thống và mô hình triển khai 2 VM](screenshots/01-architecture-vm-topology.png)

![Hình 2: Kiểm tra cấu hình mạng VM1, VM2 và mount bền vững /etc/fstab](screenshots/02-vm1-vm2-network-fstab.png)

### 1.4 Bảng phân công công việc (5 thành viên)

Bảng dưới đây ánh xạ toàn bộ các gói công việc trong tài liệu phân công (`Linux_Task.md`) lên 5 thành viên và 3 thành phần bắt buộc của đề bài:

| Thành viên | MSSV | Nhóm công việc (`Linux_Task.md`) | Chi tiết công việc phụ trách | Ánh xạ Thành phần đề bài | Tổng điểm task |
|---|---|---|---|---|---|
| **Nguyễn Hữu Tường Vân** | `24120489` | **Nhóm A** (A01–A10) | Tạo mạng Tailscale, MagicDNS VM1/VM2, giới hạn SSH qua Tailscale, tạo 5 user non-root, phân vùng/mount ổ 10GB `/srv/backup`, cài toolchain (Git, Curl, Rsync, Node.js, PostgreSQL, UFW, Fail2ban, Auditd, Lynis), SSH key VM1↔VM2, cấu hình PostgreSQL localhost, viết `infra/bootstrap-vm.sh` & `infra/verify-group-a.sh`. | Thành phần 1 (Hạ tầng & Mạng) | `8.25` |
| **Huỳnh Minh Thuận** | `24120459` | **Nhóm B, C, D, E, F5 & H** (B01–B02, C01–C04, D01, E01–E02, F14, H01) | Tạo bảng `tasks` và role đặc quyền tối thiểu `taskops_app` (`db/setup.sql`, `db/setup.sh`); xây dựng Backend Node.js/Express/TS (`app/src/server.ts`) nghe `127.0.0.1:5000` với CRUD & `/api/health`; xây dựng Frontend React/TS (`app/src/App.tsx`); tạo CA nội bộ & cert TLS `/etc/ssl/taskops/`; cấu hình Nginx ≥2 vhost (`taskops.local`, `status.local`) và redirect 80→443; xây dựng `taskops.service` (`EnvironmentFile`, `Restart=on-failure`, `journald`); viết `logrotate.sh` xoay/nén log và cập nhật `status.html`. | Thành phần 1 (Web/TLS), Thành phần 2 (Ứng dụng, CSDL & systemd) & Thành phần 3 (F5: Logrotate) | `9.00` |
| **Nguyễn Lê Đức Nhật** | `24120403` | **Nhóm G** (G01–G03) | Viết `security/setup-ufw.sh` & chính sách UFW (`deny incoming`, mở 22/80/443); gia cố SSH (`00-taskops-hardening.conf`); cấu hình Fail2ban (`sshd.local`) và demo ban trực tiếp; cấu hình Auditd (`50-taskops-identity.rules`) theo dõi `/etc/passwd`, `/etc/shadow`; chạy Lynis trước/sau (60 → 63 điểm) và thực hiện 3 khắc phục (`remediations.md`). | Thành phần 1 (Gia cố bảo mật) | `2.70` |
| **Nguyễn Tấn Vinh** | `24120492` | **Nhóm F1 & F6** (F01–F05, F15) | Thiết kế kiến trúc toolkit `/opt/taskops-toolkit`, menu CLI tương tác (`toolkit.sh`), `--help`, xử lý tham số `getopts`, structured logging Text/JSON (`lib/common.sh`), validation & `trap ERR/EXIT`; tạo `taskops-backup.{service,timer}` chạy lúc 02:00 hằng ngày kèm `Persistent=true` và `ExecStopPost` cảnh báo. | Thành phần 3 (F1: Toolkit Core & F6: Lập lịch sao lưu) | `9.50` |
| **Huỳnh Bá Thi** | `24120251` | **Nhóm F2, F3 & F4** (F06–F13) | Viết `deploy.sh` (test → reload → verify) kèm tự động rollback; viết `backup.sh` (`pg_dump` + web archive, retention 7 ngày, `rsync` sang VM2); viết `restore.sh` (khôi phục an toàn CSDL & web); viết `healthcheck.sh`, `health.conf`, `taskops-health.{service,timer}` kiểm tra CPU/RAM/disk/ports/services; tích hợp `lib/alert.sh` gửi cảnh báo Telegram & `msmtp`. | Thành phần 3 (F2: Deploy, F3: Backup/Restore & F4: Healthcheck/Alert) | `9.90` |

---

## Chương 2: Các bước Xây dựng & Cấu hình Hệ thống

### 2.1 Hạ tầng VM, Lưu trữ & Khởi tạo tự động (Nhóm A)

Toàn bộ quá trình chuẩn bị máy ảo trên Ubuntu 22.04 LTS Server được chuẩn hóa bằng script `infra/bootstrap-vm.sh` (hỗ trợ các cờ `-m vm1|vm2`, `-d <disk>`, `-n <hostname>`, `--dry-run`, tuân thủ `set -euo pipefail` và `trap 'cleanup $? $LINENO' EXIT`):

- **Định danh & Tài khoản quản trị:** Thiết lập hostname có ý nghĩa (`todo-primary` cho VM1 và `todo-backup` cho VM2); tạo 5 tài khoản non-root (`van`, `vinh`, `thuan`, `nhat`, `thi`) thuộc nhóm `sudo` để thực hiện mọi thao tác quản trị hằng ngày thay cho `root`.
- **Phân vùng & Mount bền vững (`/etc/fstab`):** Ổ đĩa phụ 10 GB (`/dev/sdb`) được phân vùng thành `/dev/sdb1`, định dạng `ext4` và gắn vào `/srv/backup` thông qua `UUID` trong `/etc/fstab` với tùy chọn `defaults,nofail 0 2`. Việc sử dụng `UUID` (thay cho `/dev/sdb1` dễ thay đổi thứ tự thiết bị) kết hợp cờ `nofail` đảm bảo hệ thống tự mount lại chính xác sau reboot và không bị treo quá trình khởi động nếu đĩa phụ gặp sự cố. Trên VM2, thư mục `/srv/backup/incoming` được tạo với quyền `775` để nhận dữ liệu `rsync`.
- **Mạng kết nối & Xác thực chéo giữa 2 VM:** Cấu hình địa chỉ tĩnh Host-Only (`192.168.56.10` và `192.168.56.20`), đồng thời kết nối Tailscale + MagicDNS cho phép SSH quản trị thông qua tên miền nội bộ an toàn. Cặp khóa SSH riêng `/root/.ssh/id_ed25519_taskops` được thiết lập từ VM1 sang VM2 phục vụ tác vụ sao lưu tự động không cần nhập mật khẩu.
- **Kiểm chứng tự động:** Script `infra/verify-group-a.sh` thực hiện kiểm tra chéo 10 hạng mục (Tailscale active, phân giải MagicDNS, tạo đủ 5 user, mountpoint `/srv/backup`, Node.js/PostgreSQL/UFW/Fail2ban/Auditd/Lynis, và cổng lắng nghe PostgreSQL).

![Hình 3: Kết quả kiểm tra hạ tầng Nhóm A bằng verify-group-a.sh](screenshots/03-bootstrap-verify.png)

### 2.2 Reverse Proxy Nginx & Triển khai TLS/HTTPS tự ký (Nhóm E)

#### Cấu hình Virtual Host và Reverse Proxy
Nginx trên VM1 (`todo-primary`) đóng vai trò điểm tiếp nhận lưu lượng web duy nhất từ bên ngoài, cấu hình tối thiểu hai virtual host độc lập:

1. **`taskops.local` (Ứng dụng chính):** Tham chiếu cấu hình mẫu tại `toolkit/conf/nginx-taskops.conf` (triển khai tại `/etc/nginx/sites-available/taskops`):
   - Phục vụ giao diện React đã build từ thư mục web root (hỗ trợ SPA routing qua `try_files $uri $uri/ /index.html;`) kèm nén Gzip.
   - Đường dẫn `location /api/` chuyển tiếp yêu cầu tới backend Node.js đang nghe nội bộ tại `http://127.0.0.1:5000` (`proxy_pass`), đồng thời truyền đầy đủ các header ngữ cảnh client gồm `Host`, `X-Real-IP`, `X-Forwarded-For` và `X-Forwarded-Proto`.
2. **`status.local` (Trang trạng thái hệ thống):** Phục vụ nội dung tĩnh tại `/var/www/taskops-status/index.html`, hiển thị thông số sức khỏe và lịch sử xoay vòng log do `logrotate.sh` xuất ra.

#### Lập luận lựa chọn Chứng chỉ tự ký (Self-Signed / CA nội bộ) thay cho Let's Encrypt
Trong môi trường triển khai thực tế trên Internet, chứng chỉ TLS thường được cấp tự động qua Let's Encrypt (`certbot`). Tuy nhiên, trên hệ thống lab TaskOps, việc sử dụng Let's Encrypt **không khả thi về mặt kỹ thuật** vì các lý do sau:

- **Cơ chế xác thực ACME:** Let's Encrypt sử dụng giao thức ACME (phổ biến là thử thách `HTTP-01` qua cổng `80` hoặc `TLS-ALPN-01` qua cổng `443`) yêu cầu máy chủ xác thực (ACME server) trên Internet phải phân giải được tên miền công khai qua DNS toàn cầu và kết nối trực tiếp tới máy chủ web của nhóm để kiểm tra quyền sở hữu tên miền.
- **Đặc thù mạng cô lập của VM lab:** Hai máy ảo của nhóm vận hành trong mạng nội bộ Host-Only (`192.168.56.0/24`) và sử dụng tên miền cục bộ nội bộ (`taskops.local`, `status.local`) không tồn tại trên DNS công cộng và không thể tiếp cận từ Internet. Do đó, mọi thử thách ACME của Let's Encrypt đều thất bại ngay từ bước phân giải tên miền và kết nối ngược.
- **Giải pháp áp dụng:** Nhóm sử dụng OpenSSL tạo cặp khóa và chứng chỉ tự ký (hoặc CA nội bộ) lưu tập trung tại `/etc/ssl/taskops/` với thời hạn 365 ngày (`rsa:2048`), cấu hình Nginx lắng nghe tại `listen 443 ssl;`, thiết lập khối `server` cổng `80` trả về chuyển hướng cưỡng bức `return 301 https://$host$request_uri;`, và mở cổng `443/tcp` trên UFW. Việc kiểm chứng được thực hiện bằng `curl -k -I http://taskops.local` (xác nhận mã `301 Moved Permanently` sang `https://`) và `curl -k https://taskops.local/api/todos`.

![Hình 4: Cấu hình 2 virtual host Nginx và kết quả chuyển hướng HTTP 80 sang HTTPS 443](screenshots/04-nginx-vhosts-https-redirect.png)

![Hình 5: Kiểm tra chứng chỉ TLS tự ký tại /etc/ssl/taskops/ và truy cập HTTPS đầu-cuối](screenshots/05-tls-certificate-verify.png)

### 2.3 Cơ sở dữ liệu PostgreSQL, Ứng dụng TaskOps & Systemd Service (Nhóm B, C, D, H)

#### Thiết kế CSDL & Nguyên tắc Đặc quyền Tối thiểu (`db/setup.sql`, `db/setup.sh`)
Quá trình khởi tạo CSDL được tự động hóa bằng `db/setup.sh` (nhận mật khẩu qua biến môi trường `TASKOPS_APP_PASSWORD` hoặc nhập ẩn khi chạy tương tác, không lưu mật khẩu vào mã nguồn) gọi `db/setup.sql` với `ON_ERROR_STOP=1`:

- **Cô lập mạng:** Trong `postgresql.conf`, tham số `listen_addresses` được cố định về `'localhost'` (chỉ nghe trên `127.0.0.1:5432`), loại bỏ hoàn toàn khả năng kết nối trực tiếp từ các máy khác vào cổng CSDL.
- **Role ứng dụng đặc quyền tối thiểu (`taskops_app`):**
  - Tạo role với thuộc tính giới hạn nghiêm ngặt: `LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS`.
  - Thu hồi quyền mặc định của `PUBLIC` (`REVOKE ALL ON DATABASE taskops FROM PUBLIC;`, `REVOKE CREATE ON SCHEMA public FROM PUBLIC;`).
  - Chỉ cấp `CONNECT` trên database `taskops`, `USAGE` trên schema `public`, quyền `SELECT, INSERT, UPDATE, DELETE` trên bảng `public.tasks` và `USAGE, SELECT` trên sequence `public.tasks_id_seq`.
- **Lược đồ dữ liệu (`public.tasks`):** Gồm `id` (`BIGSERIAL PRIMARY KEY`), `text` (`VARCHAR(200) NOT NULL CHECK (btrim(text) <> '')`), `completed` (`BOOLEAN NOT NULL DEFAULT FALSE`), `created_at` (`TIMESTAMPTZ NOT NULL DEFAULT NOW()`).

![Hình 6: Chứng minh PostgreSQL chỉ nghe 127.0.0.1:5432 (ss -tlnp) và phân quyền tối thiểu cho taskops_app](screenshots/06-postgresql-localhost-ss-grants.png)

#### Ứng dụng TaskOps Backend & Frontend (`app/src/`)
- **Backend (`app/src/server.ts`):** Viết bằng TypeScript trên nền Express (`^4.21.2`) và thư viện `pg` (`^8.13.3`), lắng nghe cố định tại `127.0.0.1:5000`. Toàn bộ tham số kết nối (`PORT`, `HOST`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`) được đọc từ biến môi trường, không hard-code bí mật. Các API chính gồm:
  - `GET /api/todos`: đọc danh sách công việc sắp xếp theo thời gian tạo mới nhất.
  - `POST /api/todos`: kiểm tra hợp lệ độ dài `1..200` ký tự và thêm công việc mới (trả về `201`).
  - `PATCH /api/todos/:id`: cập nhật trạng thái `completed`.
  - `DELETE /api/todos/:id` và `DELETE /api/todos/completed`: xóa công việc theo ID hoặc các công việc đã hoàn thành.
  - `GET /api/health` (tích hợp H01): kiểm tra kết nối sống tới PostgreSQL (`SELECT 1`) phục vụ Nginx và bộ công cụ giám sát.
- **Frontend (`app/src/App.tsx`):** Ứng dụng React 18 + TypeScript + TailwindCSS build bằng Vite ra thư mục tĩnh `app/static/`, giao tiếp với Backend qua tiền tố tương đối `/api/`.

![Hình 7: Giao diện ứng dụng TaskOps hoạt động đầu-cuối qua Nginx HTTPS tới PostgreSQL](screenshots/07-taskops-webapp-e2e.png)

#### Vòng đời dịch vụ Systemd & Bảo mật bí mật (`taskops.service` — Nhóm H)
Ứng dụng Backend được quản lý như một dịch vụ hệ thống qua unit `taskops.service`:
- Chạy dưới tài khoản hệ thống non-root với cơ chế tự phục hồi `Restart=on-failure`.
- Chuỗi kết nối và mật khẩu CSDL được tách hoàn toàn ra khỏi mã nguồn, lưu tại `EnvironmentFile=/etc/taskops/taskops.env` với quyền truy cập `0640` (chỉ `root` được đọc/ghi và nhóm dịch vụ `taskops` được đọc; người dùng khác hoàn toàn không có quyền).
- Toàn bộ `stdout` và `stderr` được chuyển thẳng về `journald`, cho phép truy vết tức thì bằng `journalctl -u taskops`.
- Kiểm chứng thực tế: Khi gửi tín hiệu `kill -9` tới tiến trình Node.js, systemd phát hiện tiến trình thoát bất thường và tự động khởi động lại tiến trình mới ngay sau đó, được ghi nhận đầy đủ trong log của `journalctl`.

![Hình 8: Trạng thái systemctl status taskops và quyền hạn chế 0640 của EnvironmentFile](screenshots/08-systemd-status-env-permissions.png)

![Hình 9: Kết quả mô phỏng sập tiến trình (kill -9) và systemd tự khởi động lại trong journalctl](screenshots/09-systemd-kill-autorestart-journal.png)

---

## Chương 3: Gia cố Bảo mật Hệ thống (Nhóm G)

Toàn bộ cấu hình gia cố bảo mật được lưu trữ tại thư mục `security/` cùng tài liệu đối chiếu và bằng chứng kiểm thử thực tế tại `docs/evidence/G01–G03` (trước khi triển khai trên cụm VM nhóm, các thiết lập đã được kiểm thử đầy đủ trên máy thực hành Ubuntu 22.04.5 LTS hostname `NhatNguyen-US`).

### 3.1 Tường lửa UFW (`security/setup-ufw.sh`, `security/ufw/*`)

Script `security/setup-ufw.sh` (tích hợp `set -euo pipefail`, `trap ERR`, `--help`, kiểm tra quyền `EUID == 0`) cấu hình tường lửa theo nguyên tắc phòng thủ mặc định:
- **Chính sách mặc định:** `deny (incoming)` (chặn toàn bộ kết nối từ ngoài vào), `allow (outgoing)` (cho phép máy cập nhật gói và gửi cảnh báo ra ngoài), bật logging mức `low`.

| Cổng / Giao thức | Lý do mở cổng | Dịch vụ sử dụng | Rủi ro & Bề mặt tấn công nếu bị khai thác | Biện pháp giảm thiểu bổ sung |
|---|---|---|---|---|
| **`22/tcp`** | Quản trị hệ thống từ xa và đồng bộ bản sao lưu `rsync` giữa VM1 và VM2. | OpenSSH (`sshd`) | Dò mật khẩu (brute-force), khai thác cấu hình SSH yếu hoặc chiếm quyền root. | Cấm `root`, bắt buộc khóa công khai, Fail2ban, `AllowUsers`, và giới hạn nguồn truy cập qua giao diện Tailscale (A03) trên VM nhóm. |
| **`80/tcp`** | Tiếp nhận truy cập HTTP thông thường để thực hiện chuyển hướng bắt buộc `301` sang HTTPS. | Nginx | Kẻ tấn công nghe lén lưu lượng chưa mã hóa nếu server trả về nội dung trực tiếp hoặc khai thác lỗi parser HTTP. | Chỉ trả về `301` chuyển hướng sang HTTPS, không phục vụ dữ liệu ứng dụng hay API qua cổng 80. |
| **`443/tcp`** | Cổng phục vụ chính thức cho ứng dụng Web (`taskops.local`) và trang trạng thái (`status.local`) trên kênh mã hóa TLS. | Nginx (HTTPS) | Tấn công tầng ứng dụng web (XSS, injection, DoS vào endpoint API) hoặc lỗ hổng cấu hình TLS. | Validate đầu vào chặt chẽ ở API Express, giới hạn kích thước dữ liệu, cô lập DB trên localhost; trên VM2 **không mở** cổng 80 và 443. |

![Hình 10: Trạng thái tường lửa UFW active với default deny incoming và chỉ mở 22/80/443](screenshots/10-ufw-status-verbose.png)

### 3.2 Gia cố SSH (`security/ssh/00-taskops-hardening.conf`)

File cấu hình thả vào `/etc/ssh/sshd_config.d/00-taskops-hardening.conf` áp dụng 8 tham số kiểm soát chặt chẽ, luôn kiểm tra cú pháp bằng `sshd -t` và cấu hình hiệu lực bằng `sshd -T` trước khi `systemctl reload ssh`:

| Thiết lập | Giá trị | Mục đích bảo mật |
|---|---|---|
| `PermitRootLogin` | `no` | Vô hiệu hóa đăng nhập trực tiếp bằng `root`; quản trị viên phải vào bằng tài khoản riêng rồi leo thang qua `sudo` để có dấu vết kiểm toán. |
| `PubkeyAuthentication` | `yes` | Bật cơ chế xác thực bất đối xứng bằng khóa công khai (`~/.ssh/authorized_keys`). |
| `PasswordAuthentication` | `no` | Vô hiệu hóa hoàn toàn đăng nhập bằng mật khẩu. |
| `KbdInteractiveAuthentication` | `no` | Tắt các phương thức hỏi-đáp tương tác qua bàn phím có thể lách chính sách mật khẩu. |
| `AuthenticationMethods` | `publickey` | Ép buộc luồng xác thực chỉ chấp nhận public key. |
| `AllowUsers` | `nguyennhat` *(lab)* / `van vinh thuan nhat thi` *(VM nhóm)* | Giới hạn danh sách trắng các tài khoản được phép mở phiên SSH. |
| `MaxAuthTries` | `3` | Giới hạn tối đa 3 lần thử xác thực trong một kết nối SSH (khắc phục đề xuất Lynis `SSH-7408`). |
| `LogLevel` | `VERBOSE` | Ghi lại chi tiết fingerprint của khóa và quá trình xác thực vào log phục vụ truy vết. |

**Phân tích đánh đổi (Trade-off):**
- **Tắt mật khẩu và giữ cổng 22:** Việc đặt `PasswordAuthentication no` giúp triệt tiêu nguy cơ tấn công dò mật khẩu tự động, nhưng đổi lại đòi hỏi người quản trị phải bảo vệ khóa riêng cẩn thận và luôn mở sẵn một kết nối hoặc console dự phòng để thử kết nối mới sau mỗi lần reload `sshd`. Nhóm chọn giữ cổng 22 thay vì đổi cổng cao vì đã kết hợp `AllowUsers`, bắt buộc public key và giới hạn qua Tailscale; nếu tạm thời bật đăng nhập mật khẩu để phục vụ demo nhanh, hệ thống sẽ chịu rủi ro bị brute-force trực tiếp lên mật khẩu người dùng và phải khôi phục lại `PasswordAuthentication no` ngay sau đó.

![Hình 11: Kết quả sshd -T xác nhận cấu hình gia cố và từ chối đăng nhập mật khẩu (Permission denied publickey)](screenshots/11-sshd-effective-config-keyauth.png)

### 3.3 Fail2ban bảo vệ SSH (`security/fail2ban/sshd.local`)

Trong khi gia cố SSH kiểm soát *ai* được phép đăng nhập và *bằng phương thức nào*, Fail2ban bổ sung lớp phòng thủ chủ động bằng cách đọc nhật ký `systemd` (`backend = systemd`) và tự động chặn IP nguồn có hành vi dò tìm lặp lại:
- **Thông số jail `sshd`:** `enabled = true`, `port = 22`, `filter = sshd`, `maxretry = 5`, `findtime = 10m`, `bantime = 5m`, `ignoreip = 127.0.0.1/8 ::1`.
- **Phân biệt `MaxAuthTries` và `maxretry`:** `MaxAuthTries 3` của OpenSSH giới hạn số lần thử trong phạm vi **một kết nối** TCP; trong khi `maxretry = 5` của Fail2ban cộng dồn số lần thất bại từ **cùng một IP qua nhiều kết nối** trong cửa sổ 10 phút trước khi ra lệnh chặn IP ở tầng tường lửa trong 5 phút.
- **Kết quả kiểm thử thực tế:** Khi thực hiện 5 lần kết nối thất bại bằng tên người dùng không hợp lệ từ máy Windows (`192.168.71.1`), Fail2ban đã ghi nhận `Total failed: 5` và tự động ban IP `192.168.71.1` (lúc `09:44:03` trong log thực nghiệm). Sau khi kiểm tra trạng thái `Currently banned: 1`, quản trị viên gỡ ban bằng `sudo fail2ban-client set sshd unbanip 192.168.71.1` (lúc `09:44:53`) và xác nhận đăng nhập bằng SSH key hoạt động bình thường trở lại.

![Hình 12: Demo kích hoạt ban trực tiếp trên Fail2ban jail sshd và nhật ký Ban/Unban](screenshots/12-fail2ban-live-ban.png)

### 3.4 Giám sát tệp nhạy cảm bằng Auditd (`security/auditd/50-taskops-identity.rules`)

Nhóm cấu hình `auditd` với hai luật nạp tại `/etc/audit/rules.d/50-taskops-identity.rules` (tải qua `augenrules --load`) để giám sát mọi thao tác đọc (`r`), ghi (`w`) và thay đổi thuộc tính (`a`) trên hai tệp danh tính trọng yếu:
```text
-w /etc/passwd -p rwa -k taskops_identity
-w /etc/shadow -p rwa -k taskops_identity
```

- **Kiểm thử truy vết & Tính bền vững sau reboot:** Khi chạy `cat /etc/passwd > /dev/null`, công cụ `ausearch -k taskops_identity` ghi nhận đầy đủ sự kiện (ví dụ sự kiện `799`: `syscall=openat`, `a2=O_RDONLY`, `comm=cat`, `exe=/usr/bin/cat`, `success=yes`, `auid=nguyennhat`, `key=taskops_identity`) và sự kiện `804` khi `sudo` đọc `/etc/shadow` (báo cáo chỉ lưu metadata kiểm toán, tuyệt đối không xuất nội dung `/etc/shadow`). Sau khi khởi động lại máy ảo, `systemctl is-active auditd` vẫn ở trạng thái `active` và `sudo auditctl -l` giữ nguyên cả hai luật. Auditd đóng vai trò ghi nhận bằng chứng pháp chứng (forensic audit trail), bổ trợ cho cơ chế phân quyền tệp tin của Linux.

![Hình 13: Danh sách luật auditctl -l, dấu vết ausearch khi đọc /etc/passwd và xác nhận sau reboot](screenshots/13-auditd-rules-and-ausearch.png)

### 3.5 Đánh giá & Khắc phục với Lynis (`security/lynis/`)

Nhóm chạy công cụ kiểm toán bảo mật **Lynis 3.0.7** trước và sau khi thực hiện gia cố, lưu đầy đủ log và báo cáo tại `security/lynis/before/` và `security/lynis/after/`.

- **Kết quả điểm gia cố (Hardening Index):** Tăng từ **60 điểm** (baseline) lên **63 điểm** (sau gia cố).
- **Ba mục khắc phục đã kiểm chứng đối chiếu (`security/lynis/remediations.md`):**

| Mã kiểm tra Lynis | Trạng thái trước (Baseline = 60) | Biện pháp khắc phục đã thực hiện | Trạng thái sau (Score = 63) |
|---|---|---|---|
| **`FIRE-4512`** | Cảnh báo chưa có luật firewall hoạt động. | Cài đặt, cấu hình chính sách `deny incoming` và kích hoạt UFW qua `setup-ufw.sh`. | Không còn cảnh báo thiếu luật tường lửa. |
| **`ACCT-9630`** | Auditd đang chạy nhưng bộ luật trống. | Bổ sung 2 luật giám sát `/etc/passwd` và `/etc/shadow` (`50-taskops-identity.rules`), kiểm thử truy cập và reboot. | Không còn đề xuất thiếu luật Auditd. |
| **`SSH-7408`** | Đề xuất thắt chặt `MaxAuthTries` và `LogLevel`. | Cấu hình `MaxAuthTries 3` và `LogLevel VERBOSE` trong `00-taskops-hardening.conf` (cùng với `PermitRootLogin no`, tắt mật khẩu, `AllowUsers`). | Hai đề xuất tương ứng đã được giải quyết hoàn toàn. |

- **Minh bạch các hạn chế còn tồn tại:** Quá trình quét lại vẫn ghi nhận cảnh báo `PKGS-7392` (417 bản cập nhật bảo mật đang chờ theo `apt-check`, đây là số gói chờ cập nhật của OS chứ không phải 417 lỗ hổng riêng lẻ) và một số đề xuất SSH phụ chưa áp dụng để giữ tương thích môi trường lab. Nhóm ghi nhận rõ trong `remediations.md` để lên lịch bảo trì cập nhật gói và đánh giá lại theo chu kỳ.

![Hình 14: So sánh hardening_index trước (60) và sau (63) trên Lynis 3.0.7 cùng 3 mục khắc phục](screenshots/14-lynis-before-after-score.png)

---

## Chương 4: Sao lưu & Khôi phục Dữ liệu (Nhóm F3 & F6)

### 4.1 Phạm vi sao lưu & Quy trình tạo Archive (`toolkit/bin/backup.sh`)

Script `backup.sh` thực hiện sao lưu toàn diện trạng thái ứng dụng và dữ liệu chỉ với một lần chạy:
1. **Kiểm tra tiền điều kiện (Preflight):** Xác nhận chạy bằng `root`, thư mục `/srv/backup` tồn tại và ghi được, các thư mục web nguồn tồn tại, PostgreSQL sẵn sàng (`pg_isready -q`), và dung lượng trống trên phân vùng `/srv/backup` đạt tối thiểu `MIN_FREE_MB=500` MB.
2. **Đóng gói dữ liệu & Kiểm tra toàn vẹn:**
   - Dump toàn bộ cơ sở dữ liệu `taskops` qua `sudo -u postgres pg_dump "$DB_NAME" | gzip > db.sql.gz` và kiểm tra ngay bằng `gzip -t`.
   - Nén mã nguồn tĩnh ứng dụng (`/var/www/taskops-app` → `web_app.tar.gz`) và trang trạng thái (`/var/www/taskops-status` → `web_status.tar.gz`).
   - Gom thành archive hợp nhất gắn nhãn thời gian `/srv/backup/taskops_backup_YYYY-MM-DD_HHMMSS.tar`, xác minh cấu trúc bằng `tar -tf`, và đặt quyền hạn chế `chmod 600`.

### 4.2 Đồng bộ sang VM2 theo chiến lược 3-2-1 (F10)

Sau khi tạo xong bản sao lưu cục bộ, hàm `sync_to_remote` đồng bộ archive sang máy chủ dự phòng VM2 (`todo-backup:/srv/backup/incoming/`):
- Lệnh thực thi: `rsync -az --partial` qua SSH với khóa riêng `/root/.ssh/id_ed25519_taskops` cùng các cờ an toàn cho chạy tự động: `BatchMode=yes` (không treo chờ nhập mật khẩu), `ConnectTimeout=10`, `StrictHostKeyChecking=accept-new`.
- **Xử lý lỗi chịu lỗi (Graceful degradation):** Nếu VM2 tạm tắt hoặc đứt kết nối mạng, `backup.sh` ghi cảnh báo `WARN` và gửi thông báo qua `alert.sh`, nhưng không hủy bản sao lưu cục bộ vừa tạo thành công trên VM1.

![Hình 15: Thực thi backup.sh tạo archive timestamp trên VM1 và đồng bộ rsync thành công sang VM2](screenshots/15-backup-run-rsync-vm2.png)

### 4.3 Chính sách lưu giữ (Retention 7 ngày — F09) & Phòng chống sự cố đĩa đầy

- **Chính sách lưu giữ tự động:** Hàm `apply_retention` kiểm tra hợp lệ `RETENTION_DAYS=7` (số nguyên `>= 1`), sau đó tự động tìm và xóa các archive `taskops_backup_*.tar` cũ hơn 7 ngày (`-mmin +10080`) ngay trong script, hoàn toàn không phụ thuộc thao tác thủ công.
- **Xử lý kịch bản đĩa đầy lúc 02:00 sáng:** Trước khi dump CSDL hay nén file, bước `preflight()` đo dung lượng trống thực tế bằng `df --output=avail -BM "$BACKUP_DIR"`. Nếu dung lượng còn dưới 500 MB (hoặc nếu ổ đĩa bị đầy giữa chừng khiến `pg_dump`/`tar` thất bại), cơ chế `die` / `trap ERR` sẽ dừng tiến trình ngay lập tức, dọn thư mục tạm `$WORK_DIR` qua `trap EXIT`, ghi log `ERROR` và kích hoạt `send_alert CRIT` qua Telegram/`msmtp` để quản trị viên xử lý kịp thời mà không để lại file archive hỏng hoặc làm đầy phân vùng gốc `/`.

![Hình 16: Kiểm chứng chính sách retention tự động xóa bản sao lưu quá hạn 7 ngày](screenshots/16-backup-retention-cleanup.png)

### 4.4 Lập lịch tự động bằng Systemd Timer (F15)

Thay vì dùng `cron` truyền thống, nhóm sử dụng cặp unit `taskops-backup.service` và `taskops-backup.timer`:

| Thông số cấu hình | Giá trị thực tế | Ý nghĩa vận hành |
|---|---|---|
| **Lịch chạy (`OnCalendar`)** | `*-*-* 02:00:00` | Tự động chạy vào 02:00 sáng mỗi ngày theo múi giờ VM (`Asia/Ho_Chi_Minh`). |
| **Chạy bù (`Persistent`)** | `true` | Nếu VM tắt đúng 02:00, systemd tự động chạy bù ngay khi máy bật lại (tính năng `cron` không có). |
| **Độ chính xác (`AccuracySec`)** | `1s` | Tránh trễ lịch ngẫu nhiên mặc định tới 1 phút của systemd. |
| **Ràng buộc ổ đĩa (`RequiresMountsFor`)** | `/srv/backup` | Chỉ chạy khi phân vùng sao lưu trong `/etc/fstab` đã mount, ngăn ghi nhầm vào đĩa hệ điều hành `/`. |
| **Giới hạn tài nguyên** | `Nice=10`, `IOSchedulingClass=idle`, `TimeoutStartSec=2h` | Nhường CPU và băng thông I/O cho Nginx/Node.js/PostgreSQL để không ảnh hưởng người dùng. |
| **Cảnh báo thất bại (`ExecStopPost`)** | Kiểm tra `$SERVICE_RESULT != success` | Tự động gọi `send_alert CRIT` thông báo ngay qua Telegram/`msmtp` nếu tác vụ sao lưu ngầm thất bại. |

![Hình 17: Trạng thái systemd timer taskops-backup.timer, lịch chạy 02:00 và ExecStopPost cảnh báo lỗi](screenshots/17-systemd-backup-timer-schedule.png)

### 4.5 Quy trình khôi phục 5 lớp an toàn (`toolkit/bin/restore.sh` — F11)

Vì khôi phục là thao tác ghi đè dữ liệu sản xuất, `restore.sh` (hỗ trợ `-f <archive>`, `-m all|db|web`, `-y`, `-h`) được thiết kế với **5 lớp bảo vệ**:

1. **Kiểm tra toàn vẹn trước khi tác động hệ thống:** Xác minh archive chứa đủ 3 thành phần (`db.sql.gz`, `web_app.tar.gz`, `web_status.tar.gz`) và chạy `gzip -t` / `tar -tzf` kiểm tra không bị hỏng trước khi chạm vào CSDL hay thư mục web.
2. **Xác nhận an toàn:** Yêu cầu người vận hành gõ chính xác `yes` (hoặc truyền cờ `-y` khi chạy tự động).
3. **Sao lưu hiện trạng trước khôi phục (`safety_backup`):** Tự động đóng gói trạng thái hiện tại thành `/srv/backup/pre_restore_YYYY-MM-DD_HHMMSS.tar` phòng trường hợp cần quay lại.
4. **Nạp CSDL vào database tạm trước khi thay thế (Atomic Swap):** Giải nén và nạp `db.sql.gz` vào một database tạm `TMP_DB` trước; chỉ khi nạp thành công không lỗi mới đổi chỗ thay thế database thật `taskops` và đảm bảo quyền cho role `taskops_app`. Nếu lỗi giữa chừng, `trap EXIT` tự xóa `TMP_DB` và database đang chạy vẫn nguyên vẹn.
5. **Staging thư mục web trước khi hoán đổi:** Giải nén `web_app.tar.gz` và `web_status.tar.gz` ra thư mục tạm trước khi đổi chỗ vào `/var/www/`.

**Kiểm chứng hủy & khôi phục dữ liệu thật:** Nhóm thực hiện kịch bản xóa toàn bộ bản ghi trong bảng `tasks` (hoặc làm hỏng nội dung web), chạy `sudo /opt/taskops-toolkit/toolkit.sh restore -y`, sau đó truy vấn lại PostgreSQL (`SELECT count(*) FROM tasks;`) và tải lại giao diện web để chứng minh toàn bộ dữ liệu trước thời điểm sự cố được phục hồi nguyên vẹn 100%.

![Hình 18: Quy trình hủy dữ liệu thực tế, chạy restore.sh và kiểm chứng dữ liệu phục hồi nguyên vẹn](screenshots/18-restore-disaster-recovery-verify.png)

---

## Chương 5: Bộ Công cụ Vận hành & Tự động hóa Bash (Nhóm F1, F2, F4, F5)

### 5.1 Kiến trúc Toolkit Core (`toolkit/toolkit.sh`, `toolkit/lib/common.sh` — F01–F05)

Bộ công cụ được triển khai tập trung tại `/opt/taskops-toolkit/` với điểm vào duy nhất `toolkit.sh`:

| Thành phần | Đường dẫn | Chức năng chính |
|---|---|---|
| **Điểm vào & Menu CLI** | `toolkit/toolkit.sh` | Cung cấp menu tương tác (xử lý nhập sai, không thoát ngang khi sub-script trả lỗi) hoặc chạy lệnh trực tiếp `toolkit.sh [tùy chọn] <lệnh>`. |
| **Thư viện lõi dùng chung** | `toolkit/lib/common.sh` | Chuẩn hóa `set -Eeuo pipefail`, `trap`, structured logging (Text/JSON), mã thoát chuẩn và hàm kiểm tra đầu vào. |
| **Thư viện cảnh báo** | `toolkit/lib/alert.sh` | Gửi cảnh báo qua Telegram Bot API và Email (`msmtp`). |
| **Các công cụ con (`bin/`)** | `deploy.sh`, `backup.sh`, `restore.sh`, `healthcheck.sh`, `logrotate.sh` | Thực thi từng nghiệp vụ vòng đời hệ thống, đều có `--help` và phân tích cờ qua `getopts` / bộ phân giải tham số chuẩn. |
| **Cấu hình & Systemd** | `conf/health.conf`, `systemd/taskops-{backup,health}.{service,timer}` | Khai báo ngưỡng giám sát và lịch chạy định kỳ. |

- **Xử lý tham số (`getopts` & tùy chọn dài):** `toolkit.sh` ánh xạ các tùy chọn dài đứng trước `<lệnh>` (`--help`, `--version`, `--verbose`, `--quiet`, `--json`, `--log-file=`) về cờ ngắn để `getopts` xử lý nhất quán (`-h`, `-V`, `-v`, `-q`, `-j`, `-l`), đồng thời giữ nguyên các tham số đứng sau `<lệnh>` cho công cụ con tự phân tích.
- **Structured Logging:** Hàm `_log` hỗ trợ hai định dạng Text (mặc định, có màu trên terminal) và JSON (`-j` / `LOG_FORMAT=json`), mỗi bản ghi chứa timestamp ISO-8601 kèm múi giờ, mức độ (`DEBUG/INFO/WARN/ERROR`), thành phần, PID, thông điệp và các cặp `key=value`. File log mặc định ghi vào `/var/log/taskops/toolkit.log` (tự động chuyển sang `~/.local/state/taskops/toolkit.log` nếu chạy bằng user thường không có quyền ghi `/var/log/`).
- **Bảng mã thoát chuẩn:** `0` (thành công), `1` (lỗi chung), `2` (sai tham số), `3` (thiếu công cụ), `4` (thiếu quyền), `5` (không tìm thấy file/thư mục), `130` (bị ngắt Ctrl+C).

![Hình 19: Menu CLI tương tác của toolkit.sh, xử lý nhập sai và output --help](screenshots/19-toolkit-menu-and-help.png)

![Hình 20: Kết quả structured logging dạng Text, JSON và kiểm chứng trap ERR/validation](screenshots/20-toolkit-logging-json-trap.png)

### 5.2 Phòng thủ lỗi & Validation

Tất cả script trong bộ công cụ áp dụng nghiêm ngặt `set -Eeuo pipefail` kết hợp `trap` trên `ERR`, `EXIT`, `INT` và `TERM`:
- **`-Eeuo pipefail` đã bảo vệ hệ thống ở đâu?**
  - Không có `-o pipefail`, khi `pg_dump` thất bại trong đường ống `pg_dump "$DB_NAME" | gzip > db.sql.gz`, mã thoát của toàn ống là `0` (do `gzip` nén chuỗi rỗng thành công) — dẫn đến tạo ra bản sao lưu rỗng nhưng báo thành công. Nhờ `pipefail`, lỗi của `pg_dump` được bắt ngay lập tức.
  - Kết hợp `set -E` (kế thừa `ERR` trap vào trong hàm) và các hàm kiểm tra đầu vào trong `common.sh` (`require_cmd`, `require_root`, `require_file`, `require_dir`, `validate_uint`, `validate_choice`, `validate_name`, `validate_path`, `confirm`), mọi tham số sai (ví dụ truyền chữ cái vào số ngày retention) bị chặn từ đầu với mã thoát `2`, tránh thao tác xóa nhầm dữ liệu.

### 5.3 Tự động triển khai & Rollback (`toolkit/bin/deploy.sh` — F06 & F07)

Script `deploy.sh` (hỗ trợ `-s/--src-web`, `-w/--web-root`, `-c/--nginx-conf`, `-u/--url`, `-r/--rollback [TAG]`, `-h/--help`) tự động hóa quy trình đưa phiên bản mới lên máy chủ theo chuỗi an toàn:
1. **Chụp Snapshot tiền triển khai:** Lưu toàn bộ thư mục web hiện tại và file cấu hình Nginx vào `/var/backups/taskops-deploy/<timestamp>` (quyền `700`).
2. **Triển khai & Phân quyền:** Đồng bộ bản build frontend mới sang web root, áp dụng phân quyền an toàn, sao chép file cấu hình Nginx mới.
3. **Test → Reload → Verify:** Chạy `nginx -t` kiểm tra cú pháp; nếu hợp lệ mới thực hiện `systemctl reload nginx`; sau đó kiểm tra HTTP status thực tế bằng `curl` tới `VERIFY_URL`.
4. **Tự động Rollback (F07):** Nếu `nginx -t` thất bại, `reload` lỗi hoặc verify không trả về mã HTTP thành công, `trap` lỗi `on_deploy_error` lập tức gọi `perform_rollback` khôi phục lại web root và cấu hình Nginx từ snapshot gần nhất, reload lại Nginx và gửi cảnh báo `WARN`/`CRIT`. Quản trị viên cũng có thể chủ động quay lui phiên bản bằng `sudo deploy.sh --rollback`.

![Hình 21: Demo deploy với cấu hình cố tình lỗi kích hoạt tự động rollback về snapshot gần nhất](screenshots/21-deploy-error-auto-rollback.png)

### 5.4 Giám sát sức khỏe & Hệ thống cảnh báo (`healthcheck.sh`, `alert.sh` — F12 & F13)

#### Giám sát định kỳ (`toolkit/bin/healthcheck.sh`, `toolkit/conf/health.conf`)
Dịch vụ `taskops-health.service` được `taskops-health.timer` kích hoạt tự động **mỗi 15 phút** (`OnBootSec=2min`, `OnUnitActiveSec=15min`, `Persistent=true`) để đối chiếu các chỉ số thực tế với ngưỡng trong `/etc/taskops-toolkit/health.conf`:

| Hạng mục kiểm tra | Ngưỡng / Giá trị chuẩn (`health.conf`) | Cách thức kiểm tra trong `healthcheck.sh` | Mức cảnh báo khi vượt ngưỡng |
|---|---|---|---|
| **CPU** | `MAX_CPU_USAGE=80` (%) | Đọc thông số idle từ `top -bn1` và tính phần trăm sử dụng. | `WARN` |
| **RAM** | `MAX_RAM_USAGE=85` (%) | Tính tỷ lệ bộ nhớ đang dùng qua `free -m`. | `WARN` |
| **Đĩa gốc (`/`)** | `MAX_ROOT_DISK_USAGE=90` (%) | Kiểm tra bằng `df / --output=pcent`. | `WARN` |
| **Đĩa sao lưu (`/srv/backup`)** | `MAX_BACKUP_DISK_USAGE=85` (%) | Kiểm tra bằng `df /srv/backup --output=pcent`. | `WARN` |
| **Cổng mạng lắng nghe** | `MONITORED_PORTS="80 443 5432 5000"` | Kiểm tra trạng thái `LISTEN` thực tế bằng `ss -tlnH`. | `CRIT` |
| **Dịch vụ systemd** | `MONITORED_SERVICES="postgresql nginx taskops"` | Kiểm tra `systemctl is-active --quiet` (hỗ trợ cả `taskops` / `taskops-app`). | `CRIT` |

#### Kiến trúc gửi cảnh báo bảo mật (`toolkit/lib/alert.sh` — F13)
Hàm `send_alert <MỨC> <NỘI DUNG>` đọc thông tin xác thực từ file bí mật ngoài repo (`/etc/taskops-toolkit/alert.env`) và hỗ trợ đồng thời hai kênh:
- **Telegram Bot API:** Truyền URL chứa `TELEGRAM_BOT_TOKEN` qua `stdin` của `curl` (`curl -K -`) thay vì đặt trên đối số dòng lệnh, giúp ngăn lộ token khi người dùng khác chạy `ps aux`.
- **Email qua `msmtp`:** Gửi email tới `ALERT_EMAIL_TO`, tự động loại bỏ ký tự xuống dòng trong tiêu đề để tránh chèn header giả (header injection).
- **Cô lập an toàn:** Việc `source "$ALERT_ENV_FILE"` chạy trong subshell `( ... )` để không làm rò biến token ra script gọi, tự động kiểm tra quyền file (`chmod 600`), và luôn trả về `0` (`|| true`) để sự cố mạng lúc gửi cảnh báo không làm gián đoạn tác vụ chính (như backup hay deploy).

![Hình 22: Mô phỏng dừng dịch vụ kích hoạt healthcheck phát hiện lỗi và gửi cảnh báo Telegram/msmtp](screenshots/22-healthcheck-alert-telegram-mail.png)

### 5.5 Xoay vòng Log & Trang trạng thái (`toolkit/bin/logrotate.sh` — F14)

Công cụ `logrotate.sh` đảm nhiệm hai nhiệm vụ định kỳ:
1. **Xoay vòng & Nén log:** Thực hiện xoay log vận hành của TaskOps (`/var/log/taskops/*.log`), nén các bản log xoay vòng bằng `gzip` (`.gz`), giữ lại tối đa `N` thế hệ theo cấu hình và tự động xóa các bản cũ vượt quá số thế hệ cho phép.
2. **Xuất trang trạng thái `status.html`:** Tổng hợp tình trạng hiện tại của các dịch vụ (`nginx`, `taskops`, `postgresql`), dung lượng ổ đĩa, thời điểm sao lưu gần nhất và ghi ra `/var/www/taskops-status/index.html` để Nginx phục vụ trên virtual host `status.local`.

![Hình 23: Kết quả chạy logrotate.sh nén log cũ và cập nhật trang status.local](screenshots/23-logrotate-and-status-page.png)

### 5.6 Kiểm tra chất lượng mã nguồn bằng ShellCheck

Toàn bộ các script Bash trong dự án (`toolkit/toolkit.sh`, `toolkit/lib/*.sh`, `toolkit/bin/*.sh`, `infra/bootstrap-vm.sh`, `infra/verify-group-a.sh`, `security/setup-ufw.sh`, `db/setup.sh`) đều được kiểm tra bằng `shellcheck` và đạt kết quả **sạch không còn lỗi**.

Các chỉ thị chú thích ngoại lệ được sử dụng có chủ đích và lý do kỹ thuật rõ ràng:
- `# shellcheck source=/dev/null`: dùng tại các dòng `source "$LIB_DIR/common.sh"` hoặc `source "$ALERT_ENV_FILE"` vì đường dẫn được xác định động theo `$SCRIPT_DIR` / `$TOOLKIT_DIR` lúc chạy nên ShellCheck không thể phân tích tĩnh nếu thiếu đường dẫn cố định.
- `# shellcheck disable=SC2034`: dùng tại khai báo `LOG_COMPONENT` trong `toolkit.sh` (biến được gán tại script gọi nhưng tham chiếu bên trong thư viện `lib/common.sh`) và biến `APP_DIR_DEFAULT` dự phòng cho bước tích hợp backend trong `deploy.sh`.

![Hình 24: Kết quả chạy shellcheck sạch không có lỗi trên toàn bộ script Bash](screenshots/24-shellcheck-clean-all.png)

---

## Chương 6: Đánh giá, Bảng kiểm Yêu cầu & Kịch bản Demo

### 6.1 Bảng kiểm đối chiếu yêu cầu đồ án (Mục 11 đề bài)

| Nhóm yêu cầu | Hạng mục kiểm tra | Trạng thái | Bằng chứng / Cấu hình tương ứng |
|---|---|---|---|
| **Hệ thống & Lưu trữ** | Cài Ubuntu 22.04 sạch, hostname có ý nghĩa (`todo-primary`, `todo-backup`) | Đạt | `infra/bootstrap-vm.sh`, Hình 2–3 |
| | Tài khoản quản trị non-root (`sudo`) cho công việc hằng ngày | Đạt | 5 tài khoản (`van`, `vinh`, `thuan`, `nhat`, `thi`) |
| | Vùng sao lưu riêng `/srv/backup` mount qua `/etc/fstab` bền vững sau reboot | Đạt | `UUID=... /srv/backup ext4 defaults,nofail 0 2`, Hình 2 |
| | Kiến trúc ≥ 2 VM (`todo-primary` & `todo-backup`) | Đạt | Hình 1–2 |
| **Gia cố bảo mật** | Tường lửa UFW mặc định chặn vào, chỉ mở 22, 80, 443 | Đạt | `security/setup-ufw.sh`, `security/ufw/*`, Hình 10 |
| | Gia cố SSH: cấm root, khóa công khai, `AllowUsers`, `MaxAuthTries 3` | Đạt | `security/ssh/00-taskops-hardening.conf`, Hình 11 |
| | Fail2ban bảo vệ SSH; kích hoạt ban trực tiếp khi demo | Đạt | `security/fail2ban/sshd.local`, Hình 12 |
| | Auditd theo dõi `/etc/passwd` & `/etc/shadow`; dấu vết đọc được sau reboot | Đạt | `security/auditd/50-taskops-identity.rules`, Hình 13 |
| | Chạy Lynis (baseline 60 → sau 63) & khắc phục 3 mục (`FIRE-4512`, `ACCT-9630`, `SSH-7408`) | Đạt | `security/lynis/{before,after,remediations.md}`, Hình 14 |
| **Sao lưu & Khôi phục** | Sao lưu tự động: nén, gắn nhãn thời gian, retention 7 ngày trong script | Đạt | `toolkit/bin/backup.sh`, Hình 15–16 |
| | Lập lịch tự động bằng systemd timer lúc 02:00 hằng ngày (`Persistent=true`) | Đạt | `toolkit/systemd/taskops-backup.{service,timer}`, Hình 17 |
| | Quy trình khôi phục trực tiếp dữ liệu thật và chứng minh toàn vẹn | Đạt | `toolkit/bin/restore.sh`, Hình 18 |
| **Tự động hóa** | Health-check kiểm tra trạng thái thật, dùng `set -euo pipefail` & `trap` | Đạt | `toolkit/bin/healthcheck.sh`, `lib/common.sh`, Hình 20, 22 |
| | Kênh cảnh báo (Telegram / `msmtp`) hoạt động khi mô phỏng lỗi | Đạt | `toolkit/lib/alert.sh`, Hình 22 |
| | Toàn bộ script qua ShellCheck sạch | Đạt | Hình 24 |
| **Thành phần 1 (Web)** | Nginx reverse proxy chuyển tiếp header + ≥ 2 virtual host (`taskops.local`, `status.local`) | Đạt | `toolkit/conf/nginx-taskops.conf`, Hình 4 |
| **Thành phần 2 (App & DB)** | App Node.js/Express CRUD + `/api/health`; PostgreSQL `taskops_app` tối thiểu quyền, nghe `127.0.0.1` (`ss`) | Đạt | `app/src/server.ts`, `db/setup.sql`, Hình 6–7 |
| | Systemd `taskops.service` (`Restart=on-failure`, `EnvironmentFile` `0640`, `journald`, kill tự restart) | Đạt | Hình 8–9 |
| **Thành phần 3 (Toolkit)** | Menu CLI, `deploy.sh` (test→reload→verify + rollback), `backup.sh` (`rsync` VM2), `restore.sh`, `healthcheck.sh`, `logrotate.sh`, `getopts` & `--help` | Đạt | `toolkit/`, Hình 15–24 |
| **TLS/HTTPS** | Chứng chỉ tự ký + chuyển hướng HTTP 80 → HTTPS 443 + mở cổng 443 + lập luận ACME | Đạt | Chương 2.2, Hình 4–5 |

### 6.2 Các điểm cần đồng nhất khi tích hợp lên VM chung & Hạn chế tồn đọng

1. **Đồng nhất đường dẫn web root và cấu trúc `toolkit/bin/`:** Hiện tại giữa các nhánh đang tồn tại sự khác biệt nhỏ cần chốt khi merge về `main`: `backup.sh` và `restore.sh` đang dùng `/var/www/taskops-app` và `/var/www/taskops-status`, trong khi `deploy.sh` mặc định `WEB_ROOT_DEFAULT="/var/www/taskops"`. Khi triển khai lên VM1 chung cần truyền đồng bộ `-w /var/www/taskops-app` (hoặc cập nhật mặc định trong `deploy.sh`), đồng thời giữ cấu trúc `toolkit/bin/*.sh` khớp hoàn toàn với lệnh gọi trong `toolkit.sh` và các file `.service`.
2. **Điều chỉnh chính sách SSH/UFW khi hợp nhất từ lab cá nhân lên VM1/VM2:** Thay `AllowUsers nguyennhat` trong `00-taskops-hardening.conf` bằng danh sách 5 tài khoản thành viên (`van vinh thuan nhat thi`) cùng tài khoản nhận `rsync`, và ràng buộc luật UFW cổng 22 chỉ cho phép từ dải Tailscale (`tailscale0`) theo yêu cầu A03; trên VM2 chỉ mở cổng SSH phục vụ `rsync`, không mở cổng 80/443.
3. **Cập nhật các gói bảo mật còn tồn đọng (`PKGS-7392`):** Lần quét Lynis vẫn ghi nhận 417 gói cập nhật bảo mật chờ xử lý; nhóm lên kế hoạch chạy `apt-get upgrade` có snapshot dự phòng và quét lại Lynis sau buổi demo.
4. **Mở rộng Fail2ban cho tầng web (khuyến khích):** Bổ sung jail Nginx (`nginx-http-auth` / `nginx-limit-req`) nếu ứng dụng mở rộng tính năng đăng nhập người dùng.

### 6.3 Kịch bản Demo trực tiếp (12–15 phút)

> **Lưu ý trước giờ demo:** Chụp **VM Snapshot** trạng thái sạch đang chạy ổn định trên cả VM1 (`todo-primary`) và VM2 (`todo-backup`) để sẵn sàng rollback nếu gặp sự cố bất ngờ.

| Giai đoạn | Thời lượng | Nội dung trình diễn & Lệnh kiểm chứng chính |
|---|---|---|
| **1. Hạ tầng & Dịch vụ** | 1–2 phút | Trình bày topo 2 VM, kiểm tra `df -h /srv/backup`, `sudo ufw status verbose`, `systemctl status nginx postgresql taskops` và `ss -tlnp` chứng minh PostgreSQL chỉ nghe `127.0.0.1:5432`. |
| **2. Luồng Web End-to-End & TLS** | 2–3 phút | Kiểm tra `curl -k -I http://taskops.local` (301 → HTTPS), `curl -k -H "Host: status.local" https://192.168.56.10`, thao tác thêm/hoàn thành/xóa task trên trình duyệt, sau đó `sudo kill -9 <PID>` chứng minh systemd tự khởi động lại trong `journalctl -u taskops`. |
| **3. Bảo mật trực tiếp** | 2 phút | Chạy mô phỏng đăng nhập SSH sai 5 lần để `sudo fail2ban-client status sshd` hiện IP bị ban; chạy `cat /etc/passwd > /dev/null` và truy xuất `sudo ausearch -k taskops_identity -ts recent`; đối chiếu điểm Lynis `60 → 63`. |
| **4. Sao lưu & Khôi phục** | 3 phút | Chạy backup tạo archive gắn timestamp và kiểm tra file xuất hiện trên VM2 (`/srv/backup/incoming/`), minh họa retention; sau đó chủ động `DELETE FROM tasks;` làm mất dữ liệu trên web, chạy `restore.sh` và kiểm chứng dữ liệu phục hồi nguyên vẹn trên web và DB. |
| **5. Tự động hóa & Cảnh báo** | 2–3 phút | Mở menu `toolkit.sh`; chạy `deploy.sh` với cấu hình Nginx cố tình lỗi để chứng minh tự động rollback; dừng dịch vụ (hoặc vượt ngưỡng) để `healthcheck.sh` phát hiện và bắn cảnh báo Telegram/`msmtp`; chạy `shellcheck` sạch trực tiếp trên bộ công cụ. |

---

## Phụ lục

### Phụ lục A: Danh mục script và file cấu hình thật trong gói nộp (`24120251_24120403_24120459_24120489_24120492.tar.gz`)

- **Hạ tầng & CSDL:** `infra/bootstrap-vm.sh`, `infra/verify-group-a.sh`, `db/setup.sql`, `db/setup.sh`, `/etc/fstab`, `app/src/server.ts`, `app/src/App.tsx`.
- **Web, TLS & Systemd:** `toolkit/conf/nginx-taskops.conf` (và các vhost `/etc/nginx/sites-available/{taskops.local,status.local}`), `/etc/ssl/taskops/`, `/etc/systemd/system/taskops.service`, `/etc/taskops/taskops.env` *(đã ẩn giá trị mật khẩu thật khi nộp)*.
- **Bảo mật:** `security/setup-ufw.sh`, `security/ufw/{user.rules,user6.rules,default-ufw,ufw.conf}`, `security/ssh/00-taskops-hardening.conf`, `security/fail2ban/sshd.local`, `security/auditd/50-taskops-identity.rules`, `security/lynis/{before,after,remediations.md}`.
- **Bộ công cụ Bash:** `toolkit/toolkit.sh`, `toolkit/lib/{common.sh,alert.sh}`, `toolkit/bin/{deploy.sh,backup.sh,restore.sh,healthcheck.sh,logrotate.sh}`, `toolkit/conf/health.conf`, `toolkit/systemd/{taskops-backup,taskops-health}.{service,timer}`.

### Phụ lục B: Danh mục 24 ảnh minh chứng trong thư mục `screenshots/`

Chi tiết hướng dẫn chụp, người phụ trách và ánh xạ các ảnh đã có sẵn trên nhánh `origin/toolkit/core` được liệt kê đầy đủ tại [screenshots/README.md](screenshots/README.md).
