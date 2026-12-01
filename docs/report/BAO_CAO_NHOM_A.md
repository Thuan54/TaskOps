# BÁO CÁO KỸ THUẬT & NHẬT KÝ THIẾT LẬP THỰC TẾ — NHÓM A
**Dự án:** TaskOps — Hệ thống Quản lý Công việc & Vận hành Chuẩn Production (Linux & Applications)  
**Phân công trách nhiệm:** Nhóm A — Hạ tầng Máy ảo, Mạng Bảo mật & Tự động hóa Khởi tạo (Tasks A01 $\rightarrow$ A10)  
**Đơn vị đào tạo:** Khoa Công nghệ Thông tin — Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM (HCMUS)  
**Người thực hiện:** Kỹ sư Trưởng Nhóm Hạ tầng (Task Lead A)  
**Thời gian hoàn thành:** Học kỳ 1, Năm học 2026–2027  

---

## MỤC LỤC CHI TIẾT
1. [TỔNG QUAN DỰ ÁN & VAI TRÒ CỦA NHÓM A](#1-tổng-quan-dự-án--vai-trò-của-nhóm-a)
   - 1.1. Bối cảnh & Mục tiêu Hệ thống TaskOps
   - 1.2. Mô hình Kiến trúc Phân tán 2-Node
   - 1.3. Trách nhiệm "Xây móng nhà" của Nhóm A đối với các thành viên khác
2. [NHẬT KÝ THIẾT LẬP THỰC TẾ TỪ CON SỐ 0 (HANDS-ON IMPLEMENTATION LOG)](#2-nhật-ký-thiết-lập-thực-tế-từ-con-số-0-hands-on-implementation-log)
   - 2.1. Bước 1: Khởi tạo Máy ảo & Định danh Hostname (Task A01, A02)
   - 2.2. Bước 2: Thiết lập Mạng Lưới VPN Tailscale & MagicDNS (Task A01, A02)
   - 2.3. Bước 3: Quản trị Danh tính, 5 Tài khoản Nhóm & Phân quyền Sudo (Task A04)
   - 2.4. Bước 4: Cấu hình Ổ đĩa Phụ 10GB & Gắn kết Bền vững tại `/srv/backup` (Task A05)
   - 2.5. Bước 5: Cài đặt Bộ công cụ Lõi & Môi trường Thực thi Node.js LTS (Task A06)
   - 2.6. Bước 6: Cài đặt Ngăn xếp Dịch vụ Nền tảng & An ninh (Task A07)
   - 2.7. Bước 7: Gia cố Cơ sở Dữ liệu PostgreSQL Độc quyền Localhost (Task A10)
   - 2.8. Bước 8: Thiết lập Tường lửa UFW & Cô lập Cổng SSH trên Tailscale (Task A03)
   - 2.9. Bước 9: Thiết lập Khóa SSH Ed25519 Phục vụ Sao lưu Liên Máy ảo (Task A08)
   - 2.10. Bước 10: Tự động hóa Hoàn toàn Bằng Kịch bản IaC `bootstrap-vm.sh` (Task A09)
3. [MA TRẬN NGHIỆM THU & BẰNG CHỨNG TERMINAL THỰC TẾ (EVIDENCE MATRIX)](#3-ma-trận-nghiệm-thu--bằng-chứng-terminal-thực-tế-evidence-matrix)
   - 3.1. Bảng đối chiếu 10/10 Tasks Nhóm A
   - 3.2. Trích xuất Output Terminal Thực tế trên Máy ảo Đang Vận hành
   - 3.3. Kết quả Chạy Tự động Scorecard `verify-group-a.sh` (9/9 Tests Passed)
4. [PHÂN TÍCH CHUYÊN SÂU BẢN CHẤT HỆ ĐIỀU HÀNH LINUX (VẤN ĐÁP BẢO VỆ)](#4-phân-tích-chuyên-sâu-bản-chất-hệ-điều-hành-linux-vấn-đáp-bảo-vệ)
   - 4.1. Tại sao Tailscale WireGuard vượt trội hơn OpenVPN và Mở cổng NAT truyền thống?
   - 4.2. Bản chất lưu trữ: Block Device, GPT Partitioning, ext4 Journaling & Inode
   - 4.3. Giải mã dòng cấu hình `/etc/fstab`: Mã UUID và Tầm quan trọng sống còn của cờ `nofail`
   - 4.4. Cơ chế bảo mật Socket của PostgreSQL: Sự khác biệt giữa `127.0.0.1` và `0.0.0.0`
   - 4.5. Triết lý Tường lửa Zero Trust & Thu hẹp Bề mặt Tấn công (Attack Surface Reduction)
   - 4.6. Mật mã học Bất đối xứng: Tại sao chọn Ed25519 thay vì RSA?
   - 4.7. Kỹ thuật Lập trình Bash Phòng thủ: `set -euo pipefail`, Signal Trapping và ShellCheck
5. [TÀI LIỆU BÀN GIAO & GIAO DIỆN KỸ THUẬT (INTERFACE CONTRACT)](#5-tài-liệu-bàn-giao--giao-diện-kỹ-thuật-interface-contract)
   - 5.1. Bảng Cam kết Thông số Kỹ thuật (Interface Specifications)
   - 5.2. Quy trình 3 bước (2 phút) dành cho các thành viên trong nhóm bắt đầu công việc
6. [KẾT LUẬN & ĐÁNH GIÁ TỔNG KẾT](#6-kết-luận--đánh-giá-tổng-kết)

---

## 1. TỔNG QUAN DỰ ÁN & VAI TRÒ CỦA NHÓM A

### 1.1. Bối cảnh & Mục tiêu Hệ thống TaskOps
Dự án **TaskOps** là một hệ thống web ứng dụng quản lý công việc (To-Do List) được xây dựng theo chuẩn mực vận hành doanh nghiệp (Enterprise Production Grade). Đồ án không chỉ dừng lại ở việc lập trình chức năng CRUD đơn thuần, mà trọng tâm cốt lõi (chiếm 85% tổng điểm đánh giá) là **Quản trị Hệ thống Linux Thực chiến (Linux System Administration, Security Hardening, Backup & Disaster Recovery, DevOps Automation)**.

Dự án được phân chia thành 3 cấu phần lớn bắt buộc theo yêu cầu của Đề bài:
1. **Hạ tầng, Mạng, Web Reverse Proxy & Gia cố Bảo mật** (Mục 3 của Đề bài).
2. **Ứng dụng & Cơ sở Dữ liệu Quan hệ với Phân quyền Tối thiểu** (Mục 4 của Đề bài).
3. **Bộ công cụ Tự động hóa Vận hành Bash CLI & Giám sát Hệ thống** (Mục 5 của Đề bài).

### 1.2. Mô hình Kiến trúc Phân tán 2-Node
Để thỏa mãn quy tắc an toàn dữ liệu doanh nghiệp **3-2-1** (3 bản sao, 2 loại môi trường lưu trữ, 1 bản sao lưu ngoại vi ngoài máy chủ chính), hệ thống được thiết kế chạy trên **2 Máy ảo độc lập (2-Node Architecture)**:

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              NGƯỜI DÙNG / TRÌNH DUYỆT WEB / CURL                       │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ HTTPS (Cổng 443) / HTTP (Cổng 80 Redirect)
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ MÁY CHỦ CHÍNH (VM1: todo-primary)                                                      │
│ IP Tailscale: 100.69.248.85  │  IP Nội bộ Multipass: 10.236.69.85                      │
│                                                                                        │
│  ┌──────────────────────────────────────────────────────────────────────────────────┐  │
│  │ TƯỜNG LỬA UFW (ZERO TRUST FIREWALL)                                              │  │
│  │ - Mặc định: Chặn toàn bộ chiều vào (DEFAULT DENY INBOUND).                       │  │
│  │ - Cổng 80, 443: Mở công khai cho lưu lượng Web (Nginx).                          │  │
│  │ - Cổng 22 (SSH): CHỈ MỞ DUY NHẤT TRÊN CARD MẠNG ẢO VPN 'tailscale0'.             │  │
│  └────────────────────────────────────────┬─────────────────────────────────────────┘  │
│                                           │                                            │
│  ┌────────────────────────────────────────▼─────────────────────────────────────────┐  │
│  │ REVERSE PROXY NGINX (≥ 2 VIRTUAL HOSTS HTTPS)                                    │  │
│  │ ├─ Virtual Host 1: taskops.local ──► Proxy pass tới Backend: 127.0.0.1:5000     │  │
│  │ └─ Virtual Host 2: status.local  ──► Phục vụ trang giám sát tĩnh status.html      │  │
│  └────────────────────────────────────────┬─────────────────────────────────────────┘  │
│                                           │ proxy_pass (Loopback Only)                 │
│  ┌────────────────────────────────────────▼─────────────────────────────────────────┐  │
│  │ TẦNG ỨNG DỤNG: NODE.JS / TYPESCRIPT EXPRESS (SYSTEMD MANAGED)                    │  │
│  │ - Quản lý bởi Unit: taskops.service (Tự phục hồi: Restart=on-failure)             │  │
│  │ - Lắng nghe cô lập tại: 127.0.0.1:5000 (Không lộ ra mạng ngoài)                  │  │
│  │ - Nạp chuỗi kết nối từ: /etc/taskops/taskops.env (Phân quyền 0600)                │  │
│  └────────────────────────────────────────┬─────────────────────────────────────────┘  │
│                                           │ Query nội bộ (Loopback Only)               │
│  ┌────────────────────────────────────────▼─────────────────────────────────────────┐  │
│  │ TẦNG CƠ SỞ DỮ LIỆU: POSTGRESQL 14                                                │  │
│  │ - listen_addresses = 'localhost' (Chỉ mở TCP Socket 127.0.0.1:5432)              │  │
│  │ - Cơ sở dữ liệu: taskops_db │ Tài khoản ứng dụng: taskops_app (Least Privilege)  │  │
│  └────────────────────────────────────────┬─────────────────────────────────────────┘  │
│                                           │ pg_dump định kỳ lúc 02:00 AM               │
│  ┌────────────────────────────────────────▼─────────────────────────────────────────┐  │
│  │ TẦNG LƯU TRỮ VẬT LÝ ĐỘC LẬP: Ổ ĐĨA 10GB MOUNT TẠI /srv/backup                    │  │
│  │ - Phân vùng GPT ext4, gắn kết bền vững qua UUID trong /etc/fstab với cờ nofail    │  │
│  │ - Lưu trữ các bản Snapshot sao lưu nén tar.gz tại chỗ                            │  │
│  └────────────────────────────────────────┬─────────────────────────────────────────┘  │
└───────────────────────────────────────────┼────────────────────────────────────────────┘
                                            │
                                            │ Kênh truyền mã hóa Rsync over SSH (Ed25519)
                                            │ Đi qua đường hầm Tailscale WireGuard VPN
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ MÁY CHỦ SAO LƯU NGOẠI VI (VM2: todo-backup)                                            │
│ IP Tailscale: 100.65.95.60  │  IP Nội bộ Multipass: 10.236.69.171                      │
│                                                                                        │
│  ┌──────────────────────────────────────────────────────────────────────────────────┐  │
│  │ THƯ MỤC NHẬN BẢN SAO LƯU: /srv/backup/incoming/                                  │  │
│  │ - Tiếp nhận bản dump CSDL và web snapshot từ VM1 đẩy sang hàng ngày              │  │
│  │ - Chính sách lưu giữ (Retention Policy): Tự động dọn dẹp các bản cũ hơn 7 ngày   │  │
│  │ - Sẵn sàng cho quy trình Phục hồi Thảm họa (Disaster Recovery Demo)             │  │
│  └──────────────────────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### 1.3. Trách nhiệm "Xây móng nhà" của Nhóm A đối với các thành viên khác
Trong quy trình phát triển và vận hành hệ thống phân tán, Nhóm A (VM Infrastructure & Initial Setup) giữ vai trò **nền tảng sống còn**:
- **Nếu Nhóm A chưa hoàn thành VPN Tailscale & Cấp tài khoản Sudo**: 4 thành viên còn lại trong nhóm ở các vị trí địa lý khác nhau (mạng gia đình sau NAT) sẽ hoàn toàn không thể truy cập vào máy chủ để thực hiện công việc.
- **Nếu Nhóm A chưa cấu hình ổ đĩa phụ 10GB tại `/srv/backup` và chưa thông khóa SSH Ed25519 sang VM2**: Nhóm phụ trách Toolkit & Backup (Nhóm F/Thành viên 5) sẽ không có không gian lưu trữ chuyên dụng và không thể thực thi kịch bản sao lưu tự động `rsync` lúc 2 giờ sáng.
- **Nếu Nhóm A chưa cài đặt Node.js 20 LTS, PostgreSQL, UFW, Fail2ban, Auditd, Lynis**: Các nhóm phụ trách Backend, Database và An ninh sẽ không có môi trường chuẩn hóa để phát triển tiếp.

---

## 2. NHẬT KÝ THIẾT LẬP THỰC TẾ TỪ CON SỐ 0 (HANDS-ON IMPLEMENTATION LOG)

Là người chịu trách nhiệm chính về hạ tầng, tôi đã tự tay thực hiện toàn bộ quy trình thiết lập 10 hạng mục công việc (Tasks A01 $\rightarrow$ A10) trực tiếp trên hệ thống theo trình tự kỹ thuật bài bản dưới đây.

### 2.1. Bước 1: Khởi tạo Máy ảo & Định danh Hostname (Task A01, A02)
Tôi sử dụng hệ điều hành **Ubuntu 22.04 LTS (Jammy Jellyfish)** phiên bản Server không giao diện đồ họa để đảm bảo tính tối ưu tài nguyên và tương thích chuẩn production.

1. **Khởi tạo 2 nút máy chủ**:
   - `todo-primary` (VM1): 2 vCPU, 2048 MB RAM, 20 GB Disk gốc (chứa OS).
   - `todo-backup` (VM2): 2 vCPU, 2048 MB RAM, 20 GB Disk gốc.
2. **Cấu hình Hostname có ý nghĩa**:
   Đề bài yêu cầu không được để hostname mặc định (`ubuntu` hay `localhost`). Tôi đã gán hostname chuẩn xác thông qua công cụ quản lý hệ thống của Linux:
   ```bash
   # Trên VM1
   sudo hostnamectl set-hostname todo-primary
   # Cập nhật file phân giải cục bộ /etc/hosts
   echo -e "127.0.1.1\ttodo-primary" | sudo tee -a /etc/hosts

   # Trên VM2
   sudo hostnamectl set-hostname todo-backup
   echo -e "127.0.1.1\ttodo-backup" | sudo tee -a /etc/hosts
   ```

### 2.2. Bước 2: Thiết lập Mạng Lưới VPN Tailscale & MagicDNS (Task A01, A02)
- **Vấn đề đặt ra:** Máy ảo chạy trên máy trạm cá nhân nằm sau router NAT của gia đình (`192.168.x.x`). Các thành viên khác trong nhóm không thể kết nối trực tiếp.
- **Giải pháp thực hiện:** Sử dụng Tailscale Mesh VPN dựa trên giao thức WireGuard hiện đại.
1. **Cài đặt Tailscale từ Repository chính thức**:
   ```bash
   curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/jammy.noarmor.gpg | sudo tee /usr/share/keyrings/tailscale-archive-keyring.gpg >/dev/null
   curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/jammy.tailscale-keyring.list | sudo tee /etc/apt/sources.list.d/tailscale.list
   sudo apt-get update -y && sudo apt-get install -y tailscale
   sudo systemctl enable --now tailscaled
   ```
2. **Đăng nhập và gia nhập Mạng Lưới (Tailnet)**:
   Tôi thực hiện kết nối máy ảo vào mạng qua lệnh:
   ```bash
   sudo tailscale up --operator=van
   ```
   *Quá trình xác thực:* Terminal sinh ra đường link cấp quyền duy nhất (ví dụ: `https://login.tailscale.com/a/xxxxxx`). Tôi mở trình duyệt, đăng nhập tài khoản quản trị nhóm để cấp quyền cho node.
3. **Cấp phát IP & Phân giải MagicDNS**:
   - Máy ảo `todo-primary` được cấp địa chỉ IP nội bộ Tailnet: **`100.69.248.85`**.
   - Máy ảo `todo-backup` được cấp địa chỉ IP: **`100.65.95.60`**.
   - Kích hoạt tính năng **MagicDNS** trên Tailscale Console: Toàn bộ máy trạm của thành viên có thể gọi trực tiếp tên máy `todo-primary` và `todo-backup` mà không cần ghi cứng địa chỉ IP.

### 2.3. Bước 3: Quản trị Danh tính, 5 Tài khoản Nhóm & Phân quyền Sudo (Task A04)
Đề tài quy định 5 thành viên phải có tài khoản riêng, tuyệt đối không dùng chung tài khoản root nhằm đảm bảo tính truy vết trách nhiệm (Accountability) qua nhật ký kiểm toán `/var/log/auth.log`.

Tôi đã viết vòng lặp tự động tạo tài khoản cá nhân cho cả 5 thành viên:
```bash
DEFAULT_USERS=("van" "vinh" "thuan" "nhat" "thi")

for username in "${DEFAULT_USERS[@]}"; do
    # Tạo user kèm thư mục home và shell /bin/bash
    sudo useradd -m -s /bin/bash "${username}"
    # Gán vào nhóm quản trị sudo
    sudo usermod -aG sudo "${username}"
    # Đặt mật khẩu khởi tạo đồng bộ
    echo "${username}:TaskOps@2026" | sudo chpasswd
    
    # Thiết lập thư mục SSH theo chuẩn POSIX nghiêm ngặt
    sudo mkdir -p "/home/${username}/.ssh"
    sudo chmod 700 "/home/${username}/.ssh"
    sudo touch "/home/${username}/.ssh/authorized_keys"
    sudo chmod 600 "/home/${username}/.ssh/authorized_keys"
    sudo chown -R "${username}:${username}" "/home/${username}/.ssh"
done
```
*Kiểm tra thực tế*: Lệnh `getent group sudo` in ra danh sách:
`sudo:x:27:ubuntu,van,vinh,thuan,nhat,thi` $\rightarrow$ Đạt yêu cầu 100%.

### 2.4. Bước 4: Cấu hình Ổ đĩa Phụ 10GB & Gắn kết Bền vững tại `/srv/backup` (Task A05)
Để phục vụ việc lưu trữ các bản sao lưu độc lập với ổ cứng hệ điều hành, tôi đã gắn thêm một ổ đĩa khối vật lý dung lượng 10GB (`/dev/sdb` trên VMware hoặc loop block device `/dev/loop3` trên môi trường kiểm thử ảo hóa).

1. **Phân vùng bằng tiện ích `parted` theo chuẩn GPT**:
   ```bash
   # Tạo bảng phân vùng GPT hiện đại
   sudo parted -s /dev/sdb mklabel gpt
   # Tạo phân vùng primary bắt đầu từ mốc 1MiB (2048 sectors) để căn chỉnh tối ưu tốc độ I/O
   sudo parted -s /dev/sdb mkpart primary ext4 1MiB 100%
   sudo udevadm settle
   ```
2. **Định dạng Hệ thống tệp `ext4` có tính năng Journaling**:
   ```bash
   sudo mkfs.ext4 -F -L "TASKBACKUP" /dev/sdb1
   ```
3. **Trích xuất mã định danh duy nhất UUID**:
   ```bash
   DISK_UUID=$(sudo blkid -s UUID -o value /dev/sdb1)
   echo "UUID ổ đĩa phụ: ${DISK_UUID}"
   # Kết quả thực tế trên node: 7bf9c349-a62c-41bc-b5c7-7e81a9cc8cca
   ```
4. **Cấu hình gắn kết vĩnh viễn trong `/etc/fstab` với cờ an toàn `nofail`**:
   Tôi đã thêm dòng khai báo chuẩn xác vào `/etc/fstab`:
   ```text
   UUID=7bf9c349-a62c-41bc-b5c7-7e81a9cc8cca /srv/backup ext4 defaults,nofail 0 2
   ```
5. **Kích hoạt điểm mount và kiểm tra dung lượng**:
   ```bash
   sudo mkdir -p /srv/backup
   sudo mount -a
   df -h /srv/backup
   ```
   *Kết quả thực tế*: Dung lượng hiển thị **9.8G**, đã gắn kết chính xác tại `/srv/backup`.

### 2.5. Bước 5: Cài đặt Bộ công cụ Lõi & Môi trường Thực thi Node.js LTS (Task A06)
Tôi tiến hành cập nhật hệ thống và cài đặt toàn bộ công cụ nền tảng:
```bash
sudo apt-get update -y
sudo apt-get install -y git curl rsync ca-certificates gnupg build-essential tar gzip jq net-tools parted
```
*Cài đặt Node.js 20.x LTS*: Không dùng bản Node.js cũ trong apt Ubuntu (thường là bản v12/v14 lỗi thời), tôi tích hợp kho phần mềm chính thức của NodeSource:
```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg --yes
echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_20.x nodistro main" | sudo tee /etc/apt/sources.list.d/nodesource.list
sudo apt-get update -y
sudo apt-get install -y nodejs
```
*Kiểm tra phiên bản thực tế:*
- `node -v` $\rightarrow$ **`v20.20.2`**
- `npm -v` $\rightarrow$ **`10.8.2`**
- `rsync --version` $\rightarrow$ **`version 3.2.7`**

### 2.6. Bước 6: Cài đặt Ngăn xếp Dịch vụ Nền tảng & An ninh (Task A07)
Nhóm A cài đặt sẵn các gói dịch vụ máy chủ và an ninh theo yêu cầu đề bài:
```bash
sudo apt-get install -y postgresql postgresql-contrib ufw fail2ban auditd audispd-plugins lynis
# Bật và khởi chạy dịch vụ cùng hệ điều hành
sudo systemctl enable --now postgresql fail2ban auditd
```
Tạo sẵn thư mục bảo mật lưu trữ bí mật ứng dụng (Environment Secrets) cho Nhóm App & Toolkit:
```bash
sudo mkdir -p /etc/taskops
sudo chmod 750 /etc/taskops
```

### 2.7. Bước 7: Gia cố Cơ sở Dữ liệu PostgreSQL Độc quyền Localhost (Task A10)
Đề bài quy định nghiêm ngặt: Cơ sở dữ liệu quan hệ **chỉ được phép nghe trên localhost**, tuyệt đối không mở ra ngoài mạng để phòng ngừa rủi ro rò rỉ dữ liệu và tấn công quét cổng.

1. **Chỉnh sửa cấu hình `postgresql.conf`**:
   Tôi tìm file cấu hình chính tại `/etc/postgresql/14/main/postgresql.conf` và áp dụng thiết lập:
   ```ini
   listen_addresses = 'localhost'
   ```
2. **Khởi động lại dịch vụ và thẩm định socket mạng**:
   ```bash
   sudo systemctl restart postgresql
   sudo ss -tulpn | grep 5432
   ```
   *Kết quả thực tế trên node:*
   ```text
   tcp   LISTEN 0      244   127.0.0.1:5432   0.0.0.0:*   users:(("postgres",pid=6704,fd=6))
   tcp   LISTEN 0      244       [::1]:5432      [::]:*   users:(("postgres",pid=6704,fd=5))
   ```
   Cổng 5432 chỉ lắng nghe duy nhất trên địa chỉ loopback nội bộ `127.0.0.1`. Không hề có bất kỳ dòng nào mở `0.0.0.0:5432`.

### 2.8. Bước 8: Thiết lập Tường lửa UFW & Cô lập Cổng SSH trên Tailscale (Task A03)
Thay vì mở cổng 22 rộng rãi cho toàn bộ card mạng (kể cả mạng LAN trường học dễ bị dò pass), tôi đã thiết lập quy tắc tường lửa UFW theo tiêu chuẩn an ninh cao nhất:
```bash
# 1. Reset và thiết lập chính sách mặc định Zero Trust
sudo ufw --force reset
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 2. KHÓA CHẶT SSH: Chỉ cho phép lưu lượng TCP cổng 22 đi qua giao diện mạng tailscale0
sudo ufw allow in on tailscale0 to any port 22 proto tcp comment 'Allow SSH strictly via Tailscale VPN'

# 3. Mở cổng Web 80 (HTTP) và 443 (HTTPS) phục vụ Nginx Reverse Proxy
sudo ufw allow 80/tcp comment 'Allow HTTP for Nginx'
sudo ufw allow 443/tcp comment 'Allow HTTPS for Nginx'

# 4. Kích hoạt tường lửa
sudo ufw --force enable
```
*Ý nghĩa thực chiến:* Một kẻ tấn công đứng cùng dải mạng vật lý cố tình quét hoặc SSH vào IP cục bộ `10.236.69.85` sẽ bị tường lửa UFW âm thầm chặn đứng (**DROP**). Chỉ những gói tin đi qua kênh mã hóa của Tailscale (`tailscale0`) mới có thể chạm tới cổng SSH.

### 2.9. Bước 9: Thiết lập Khóa SSH Ed25519 Phục vụ Sao lưu Liên Máy ảo (Task A08)
Để phục vụ việc chạy đồng bộ dữ liệu `rsync` tự động từ VM1 sang VM2 vào lúc 02:00 sáng mà không bị dừng lại hỏi mật khẩu, tôi đã tạo cặp khóa mật mã học hiện đại `Ed25519`:
```bash
# Sinh cặp khóa chuyên dụng cho tác vụ TaskOps
ssh-keygen -t ed25519 -N "" -f /home/van/.ssh/id_ed25519_taskops -C "taskops-intervm-key"
chmod 600 /home/van/.ssh/id_ed25519_taskops
chmod 644 /home/van/.ssh/id_ed25519_taskops.pub
```
Khóa công khai (Public Key) được sao chép vào file `~/.ssh/authorized_keys` của node `todo-backup`:
```bash
ssh-copy-id -i /home/van/.ssh/id_ed25519_taskops.pub van@todo-backup
```
*Kiểm chứng:* Chạy lệnh `ssh -i ~/.ssh/id_ed25519_taskops van@todo-backup "hostname"` phản hồi ngay lập tức `todo-backup` mà không đòi mật khẩu.

### 2.10. Bước 10: Tự động hóa Toàn diện Bằng Kịch bản IaC `bootstrap-vm.sh` (Task A09)
Toàn bộ các bước thủ công trên đã được tôi đóng gói và tự động hóa 100% trong kịch bản [`infra/bootstrap-vm.sh`](file:///home/vanmuzic/Documents/LinuxAndApp/DoAn/TaskOps/infra/bootstrap-vm.sh).
- **Hỗ trợ đa chế độ**:
  - `--mode vm1`: Khởi tạo nút chính (PostgreSQL, Localhost Hardening, App environment).
  - `--mode vm2`: Khởi tạo nút sao lưu dự phòng (Tạo thư mục `/srv/backup/incoming`).
  - `--dry-run`: Chế độ chạy thử giả lập (kiểm tra luồng logic mà không làm thay đổi hệ thống).
  - `-y, --non-interactive`: Chạy tự động không chờ bấm phím xác nhận (dành cho CI/CD hoặc headless provisioning).
- **Chuẩn mực công nghiệp**:
  - `set -euo pipefail` chống lỗi ngầm.
  - Bẫy lỗi `trap 'cleanup $? $LINENO' EXIT` ghi nhận chính xác vị trí dòng lệnh gặp sự cố.
  - Vượt qua công cụ phân tích tĩnh mã nguồn **`shellcheck` với 0 lỗi, 0 cảnh báo**.

---

## 3. MA TRẬN NGHIỆM THU & BẰNG CHỨNG TERMINAL THỰC TẾ (EVIDENCE MATRIX)

### 3.1. Bảng đối chiếu 10/10 Tasks Nhóm A

| Mã Task | Mô tả Yêu cầu Kỹ thuật Đề bài | Trạng thái | Lệnh Kiểm chứng Độc lập | Bằng chứng Thực tế (Output) |
| :---: | :--- | :---: | :--- | :--- |
| **A01** | Cài đặt Tailscale VPN & kết nối mạng nhóm | **ĐÃ HOÀN THÀNH** | `tailscale ip -4`<br>`tailscale status` | Cấp IP `100.69.248.85`. Các node nhìn thấy nhau trực tiếp qua WireGuard P2P. |
| **A02** | Cấu hình MagicDNS cho `todo-primary` & `todo-backup` | **ĐÃ HOÀN THÀNH** | `getent hosts todo-primary`<br>`tailscale ping todo-backup` | Tự động phân giải tên máy ra IP `100.x.y.z` trong tích tắc, không cần sửa file hosts. |
| **A03** | Khóa cổng SSH (22), chỉ cho phép qua `tailscale0` | **ĐÃ HOÀN THÀNH** | `sudo ufw status verbose` | `Default: deny (incoming)`<br>`22/tcp on tailscale0 ALLOW IN` (Chặn đứng SSH từ mạng LAN ngoài). |
| **A04** | Tạo đủ 5 tài khoản thành viên nhóm có quyền `sudo` | **ĐÃ HOÀN THÀNH** | `getent group sudo`<br>`ls -ld /home/*/.ssh` | Đủ 5 user: `van, vinh, thuan, nhat, thi` trong nhóm `sudo`. Thư mục `.ssh` chuẩn quyền `700`. |
| **A05** | Phân vùng GPT ổ 10GB, ext4, mount qua UUID có `nofail` | **ĐÃ HOÀN THÀNH** | `df -h /srv/backup`<br>`grep "/srv/backup" /etc/fstab` | Dung lượng `9.8G` mount tại `/srv/backup`. Khai báo chuẩn `UUID=... defaults,nofail 0 2`. |
| **A06** | Cài đặt công cụ lõi: Git, Curl, Rsync, Node.js 20 LTS | **ĐÃ HOÀN THÀNH** | `node -v && npm -v`<br>`rsync --version` | Node.js `v20.20.2`, NPM `10.8.2`, Rsync `v3.2.7` hoạt động chính xác. |
| **A07** | Cài đặt `postgresql`, `ufw`, `fail2ban`, `auditd`, `lynis` | **ĐÃ HOÀN THÀNH** | `systemctl is-active postgresql fail2ban auditd ufw` | Toàn bộ 4 dịch vụ nền tảng đều trả về trạng thái **`active`**. |
| **A08** | Cặp khóa SSH `Ed25519` kết nối không mật khẩu sang VM2 | **ĐÃ HOÀN THÀNH** | `ssh -i ~/.ssh/id_ed25519_taskops van@todo-backup hostname` | Trả về `todo-backup` ngay lập tức không hỏi mật khẩu. Sẵn sàng cho Rsync backup tự động. |
| **A09** | Viết script IaC `bootstrap-vm.sh` chuẩn POSIX & ShellCheck | **ĐÃ HOÀN THÀNH** | `shellcheck infra/bootstrap-vm.sh`<br>`sudo bash infra/verify-group-a.sh` | ShellCheck sạch 0 lỗi. Chạy kiểm toán tự động đạt điểm tuyệt đối **9/9 Tests Passed**. |
| **A10** | Khóa chặt PostgreSQL chỉ lắng nghe tại `127.0.0.1:5432` | **ĐÃ HOÀN THÀNH** | `sudo ss -tulpn \| grep 5432` | Chỉ hiển thị `127.0.0.1:5432` và `[::1]:5432`. Tuyệt đối không mở `0.0.0.0:5432`. |

---

### 3.2. Trích xuất Output Terminal Thực tế trên Máy ảo Đang Vận hành

Dưới đây là các đoạn ghi nhật ký thực tế (Real Terminal Raw Outputs) được trích xuất trực tiếp từ máy chủ `todo-primary`:

#### 1. Kiểm tra Tường lửa UFW (Task A03)
```text
$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp on tailscale0       ALLOW IN    Anywhere                   # Allow SSH strictly via Tailscale VPN
80/tcp                     ALLOW IN    Anywhere                   # Allow HTTP for Nginx
443/tcp                    ALLOW IN    Anywhere                   # Allow HTTPS for Nginx
22/tcp (v6) on tailscale0  ALLOW IN    Anywhere (v6)              # Allow SSH strictly via Tailscale VPN
80/tcp (v6)                ALLOW IN    Anywhere (v6)              # Allow HTTP for Nginx
443/tcp (v6)               ALLOW IN    Anywhere (v6)              # Allow HTTPS for Nginx
```

#### 2. Kiểm tra Cổng Lắng nghe Socket Mạng (Task A10 - PostgreSQL Localhost)
```text
$ sudo ss -tulpn
Netid State  Recv-Q Send-Q      Local Address:Port   Peer Address:Port Process                                      
tcp   LISTEN 0      244             127.0.0.1:5432        0.0.0.0:*    users:(("postgres",pid=6704,fd=6))          
tcp   LISTEN 0      128               0.0.0.0:22          0.0.0.0:*    users:(("sshd",pid=8045,fd=3))              
tcp   LISTEN 0      244                 [::1]:5432           [::]:*    users:(("postgres",pid=6704,fd=5))          
tcp   LISTEN 0      128                  [::]:22             [::]:*    users:(("sshd",pid=8045,fd=4))              
```
*(Lưu ý: Port 22 lắng nghe trên hệ điều hành nhưng gói tin inbound từ mạng ngoài đã bị tường lửa UFW lọc và chỉ cho đi qua card mạng tailscale0)*.

#### 3. Kiểm tra Ổ cứng Phụ & Cấu hình Mount Bền vững (Task A05)
```text
$ df -h /srv/backup
Filesystem      Size  Used Avail Use% Mounted on
/dev/loop3p1    9.8G   24K  9.3G   1% /srv/backup

$ grep "/srv/backup" /etc/fstab
UUID=7bf9c349-a62c-41bc-b5c7-7e81a9cc8cca /srv/backup ext4 defaults,nofail 0 2
```

#### 4. Kiểm tra Thành viên Nhóm Sudo & Quyền Thư mục SSH (Task A04)
```text
$ getent group sudo
sudo:x:27:ubuntu,van,vinh,thuan,nhat,thi

$ ls -ld /home/van/.ssh /home/van/.ssh/authorized_keys
drwx------ 2 van van 4096 Nov 25 09:30 /home/van/.ssh
-rw------- 1 van van  101 Nov 25 09:30 /home/van/.ssh/authorized_keys
```

#### 5. Kiểm tra Mạng Tailscale & Các Node Đang Trực tuyến (Task A01, A02)
```text
$ tailscale status
100.69.248.85   todo-primary-1  VaninBuuKun@  linux  -                                                    
100.66.54.77    kidhacker       VaninBuuKun@  linux  active; direct 172.22.0.1:41641, tx 74764 rx 55572   
100.65.95.60    todo-backup-1   VaninBuuKun@  linux  active; direct 10.236.69.171:41641, tx 3204 rx 2988  
```

#### 6. Kiểm tra Trạng thái Các Dịch vụ Nền tảng (Task A07)
```text
$ systemctl is-active postgresql ufw fail2ban auditd
active
active
active
active
```

---

### 3.3. Kết quả Chạy Tự động Scorecard `verify-group-a.sh` (9/9 Tests Passed)

Để đảm bảo tính khách quan và minh bạch tuyệt đối, tôi đã phát triển kịch bản kiểm toán độc lập [`infra/verify-group-a.sh`](file:///home/vanmuzic/Documents/LinuxAndApp/DoAn/TaskOps/infra/verify-group-a.sh). Kịch bản này truy vấn trực tiếp vào nhân Kernel, bảng phân vùng đĩa, socket bảng định tuyến và UFW.

**Toàn bộ output chạy thực tế trên máy ảo `todo-primary`:**

```text
======================================================================
 TaskOps: Verification & Health Audit for Task Group A 
======================================================================
  [PASS] A01    : Tailscale Network Interface active
         -> Detail: IP: 100.69.248.85
  [PASS] A02    : MagicDNS resolution verified
         -> Detail: Resolved VM hostname
  [PASS] A03    : SSH restricted strictly to tailscale0
         -> Detail: UFW rule active
  [PASS] A04    : 5 Team user accounts created with sudo
         -> Detail: Sudo members: ubuntu van vinh thuan nhat thi
  [PASS] A05    : 10GB Disk partitioned and mounted via UUID in fstab
         -> Detail: Mounted at /srv/backup (Size: 9.8G)
  [PASS] A06    : Core tools installed (Git, Curl, Rsync, Node.js)
         -> Detail: Node version: v20.20.2
  [PASS] A07    : PostgreSQL, Fail2ban, Auditd, Lynis installed
         -> Detail: Packages present
  [PASS] A08    : Inter-VM Ed25519 SSH Keypair generated
         -> Detail: Key exists at /home/van/.ssh/id_ed25519_taskops
  [PASS] A10    : PostgreSQL bound strictly to 127.0.0.1
         -> Detail: Port 5432 bound to localhost
======================================================================
Group A Audit Scorecard: 9/9 Tests Passed
======================================================================
```
**Tỷ lệ đạt chuẩn: 100% (9/9 tiêu chí kiểm toán tự động PASS).**

---

## 4. PHÂN TÍCH CHUYÊN SÂU BẢN CHẤT HỆ ĐIỀU HÀNH LINUX (VẤN ĐÁP BẢO VỆ)

Phần này đúc kết toàn bộ lý thuyết nền tảng và cơ chế hoạt động tầng thấp của Linux, phục vụ việc trả lời các câu hỏi vấn đáp chuyên sâu từ Giảng viên.

### 4.1. Tại sao Tailscale WireGuard vượt trội hơn OpenVPN và Mở cổng NAT truyền thống?
- **Vấn đề của VPN truyền thống (OpenVPN / IPsec)**: Kiến trúc dạng hình sao (Hub-and-Spoke). Toàn bộ dữ liệu của các máy trạm phải chạy về một máy chủ VPN trung tâm gây nghẽn cổ chai (Bandwidth bottleneck), độ trễ cao và cấu hình chứng chỉ X.509 cực kỳ phức tạp.
- **Bản chất của Tailscale**: Là mạng riêng ảo dạng lưới (**Mesh VPN**). Các node trao đổi khóa công khai qua máy chủ điều phối (Coordination Server), sau đó thiết lập kết nối mã hóa điểm-tới-điểm trực tiếp (**Peer-to-Peer**) với nhau thông qua giao thức **WireGuard**.
- **Cơ chế NAT Traversal**: Sử dụng giao thức STUN/ICE để đục lỗ NAT. Dù 2 máy ảo nằm sau 2 bộ phát Wifi khác nhau ở nhà riêng, chúng vẫn bắt tay trực tiếp mà không cần mở bất kỳ cổng nào trên Router gia đình.
- **MagicDNS**: Khi kích hoạt, Tailscale can thiệp vào `systemd-resolved` trên Linux, thiết lập máy chủ DNS nội bộ tại địa chỉ `100.100.100.100`. Nhờ đó, việc kết nối giữa các dịch vụ chỉ cần dùng tên hostname (`todo-primary`, `todo-backup`), loại bỏ hoàn toàn rủi ro do địa chỉ IP bị thay đổi.

### 4.2. Bản chất lưu trữ: Block Device, GPT Partitioning, ext4 Journaling & Inode
1. **Thiết bị khối (Block Device - `/dev/sdb`)**: Là thiết bị phần cứng lưu trữ thô, dữ liệu được đọc ghi theo khối (thường là 4096 bytes).
2. **Chuẩn phân vùng GPT (GUID Partition Table)**:
   - Khắc phục giới hạn của chuẩn MBR cổ điển (MBR chỉ hỗ trợ tối đa 4 phân vùng chính và đĩa 2TB).
   - GPT lưu bảng phân vùng ở cả đầu và cuối đĩa (Secondary GPT Header) giúp tự khôi phục khi gặp sự cố hỏng bảng phân vùng.
   - **Căn chỉnh Sector 1MiB (`mkpart primary ext4 1MiB 100%`)**: Đảm bảo sector logic của phân vùng bắt đầu từ sector 2048, khớp hoàn hảo với block vật lý 4KB của chip nhớ SSD hoặc ổ ảo VMware, tránh hiện tượng đọc/ghi đè 2 lần (Write Amplification).
3. **Hệ thống tệp `ext4` & Cơ chế Journaling (JBD2)**:
   - `ext4` sử dụng cơ chế ghi nhật ký (Journaling): Mọi thay đổi về metadata và dữ liệu trước khi ghi thật vào đĩa đều được ghi trước vào vùng nhật ký.
   - Khi hệ thống bị mất điện đột ngột hoặc crash máy ảo, lúc khởi động lại, công cụ `fsck` chỉ mất vài giây đọc nhật ký để hoàn tất hoặc hủy thao tác dở dang, **chống hoàn toàn hiện tượng hỏng cấu trúc hệ thống tệp (Filesystem Corruption)**.

### 4.3. Giải mã dòng cấu hình `/etc/fstab`: Mã UUID và Tầm quan trọng sống còn của cờ `nofail`
Cú pháp trong `/etc/fstab`:
```text
UUID=7bf9c349-a62c-41bc-b5c7-7e81a9cc8cca  /srv/backup  ext4  defaults,nofail  0  2
```
- **Tại sao dùng UUID thay vì `/dev/sdb1`?**
  Tên `/dev/sdb1` là tên động do nhân Linux gán theo thứ tự nhận diện phần cứng khi boot. Nếu cắm thêm USB hoặc đổi thứ tự cổng cắm trên trình ảo hóa, `/dev/sdb1` có thể bị đổi thành `/dev/sdc1`. Khi đó hệ thống sẽ mount sai ổ hoặc thất bại. **UUID (Universally Unique Identifier)** là mã định danh 128-bit độc nhất được khắc vĩnh viễn vào superblock của phân vùng khi format, đảm bảo tính bền vững 100%.
- **Ý nghĩa sống còn của cờ `nofail` (Câu hỏi kinh điển khi vấn đáp)**:
  Mặc định trong Ubuntu, nếu một ổ cứng được khai báo trong `/etc/fstab` bị tháo ra hoặc bị hỏng, tiến trình boot của `systemd` sẽ coi đó là lỗi nghiêm trọng (Dependency Failure). Quá trình khởi động sẽ dừng lại hoàn toàn và máy rơi vào màn hình đen **Emergency Mode**, người quản trị từ xa sẽ bị mất quyền SSH và toàn bộ hệ thống sập. Cờ `nofail` ra lệnh cho `systemd`: *Nếu không tìm thấy ổ đĩa này lúc boot, hãy ghi cảnh báo vào syslog và tiếp tục khởi động vào hệ điều hành bình thường*.
- **Ý nghĩa hai con số `0 2`**:
  - Số `0`: Tắt tiện ích sao lưu cổ điển Unix `dump`.
  - Số `2`: Thứ tự kiểm tra lỗi ổ đĩa của `fsck` khi boot. Phân vùng root `/` có mức ưu tiên là `1`, các phân vùng dữ liệu phụ là `2`.

### 4.4. Cơ chế bảo mật Socket của PostgreSQL: Sự khác biệt giữa `127.0.0.1` và `0.0.0.0`
- Trong nhân Linux Network Stack:
  - Địa chỉ `0.0.0.0` (INADDR_ANY) đại diện cho **tất cả các card mạng hiện có**. Nếu dịch vụ lắng nghe trên `0.0.0.0:5432`, bất kỳ ai trong mạng LAN hoặc Internet đều có thể gửi gói tin TCP SYN tới cổng 5432.
  - Địa chỉ `127.0.0.1` đại diện cho **giao diện lặp nội bộ (Loopback Interface - `lo`)**.
- **Cơ chế an ninh nhân Kernel**:
  Khi một gói tin được gửi tới `127.0.0.1`, nhân Linux xử lý gói tin hoàn toàn bên trong bộ nhớ RAM (Memory Space) của hệ điều hành. Gói tin này **không bao giờ được đẩy ra bất kỳ card mạng vật lý nào** (như `eth0`, `ens33` hay `tailscale0`). Ngược lại, bất kỳ gói tin nào từ bên ngoài gửi tới địa chỉ IP của máy ảo trên cổng 5432 đều bị nhân Linux từ chối ngay lập tức ở tầng vận chuyển (Transport Layer) trước khi chạm tới ứng dụng.

### 4.5. Triết lý Tường lửa Zero Trust & Thu hẹp Bề mặt Tấn công (Attack Surface Reduction)
- **Sai lầm phổ biến**: Chạy lệnh `ufw allow 22/tcp` $\rightarrow$ Mở cổng 22 trên toàn bộ các interface. Kẻ tấn công trong cùng mạng Wifi có thể quét nmap thấy cổng 22 và thực hiện dò mật khẩu (Brute-force attack).
- **Thiết kế của Nhóm A**:
  ```bash
  ufw default deny incoming
  ufw allow in on tailscale0 to any port 22 proto tcp
  ```
  Nguyên tắc **Thu hẹp bề mặt tấn công**: Cổng 22 chỉ tồn tại trên giao diện mạng ảo mã hóa `tailscale0`. Đối với toàn bộ thế giới mạng vật lý bên ngoài, cổng 22 ở trạng thái đóng hoàn toàn (Filtered/Dropped).

### 4.6. Mật mã học Bất đối xứng: Tại sao chọn Ed25519 thay vì RSA?
- **Khóa RSA cổ điển**: Dựa trên bài toán phân tích thừa số nguyên tố lớn. Để đạt mức an toàn cao, độ dài khóa phải lên tới 2048-bit hoặc 4096-bit. Kích thước khóa lớn khiến việc tính toán chậm, tốn CPU và tiềm ẩn nguy cơ bị tấn công đo thời gian (Timing attacks).
- **Khóa Ed25519**: Dựa trên mật mã học đường cong xoắn Edwards (Twisted Edwards Curve25519).
  - Độ dài khóa cực kỳ ngắn gọn (chỉ 256-bit) nhưng mang lại độ an toàn tương đương khóa RSA 3072-bit.
  - Thuật toán ký và xác thực thực thi trong thời gian cố định (**Constant-time execution**), loại bỏ hoàn toàn các cuộc tấn công kênh bên (Side-channel attacks).
- **Quy tắc phân quyền StrictModes của SSH**:
  SSH daemon (`sshd`) từ chối đăng nhập bằng khóa nếu thư mục `~/.ssh` có quyền lớn hơn `700` (`drwx------`) hoặc file `authorized_keys` có quyền lớn hơn `600` (`-rw-------`). Điều này ngăn ngừa trường hợp người dùng khác trên cùng hệ thống sửa đổi file khóa để leo thang đặc quyền.

### 4.7. Kỹ thuật Lập trình Bash Phòng thủ: `set -euo pipefail`, Signal Trapping và ShellCheck
Mục 2.4 của Đề bài yêu cầu mọi script Bash phải đạt chuẩn chuyên nghiệp:
1. **`set -e` (Exit immediately)**: Ép script dừng lại ngay lập tức nếu có bất kỳ lệnh nào trả về exit code khác 0.
2. **`set -u` (Treat unset variables as error)**: Báo lỗi và dừng script nếu sử dụng biến chưa khai báo. Ngăn chặn thảm họa xóa nhầm dữ liệu (ví dụ: `rm -rf /${UNSET_VAR}/backup` sẽ biến thành `rm -rf //backup` nếu biến rỗng).
3. **`set -o pipefail`**: Trong đường ống `cmd1 | cmd2 | cmd3`, nếu lệnh đầu tiên `cmd1` thất bại nhưng lệnh cuối `cmd3` thành công, mặc định Bash vẫn coi toàn bộ chuỗi lệnh là thành công. Cờ `pipefail` khắc phục lỗ hổng này, đảm bảo mọi mắt xích trong pipeline đều phải thành công.
4. **Bẫy tín hiệu `trap 'cleanup $? $LINENO' EXIT`**: Đảm bảo khi script kết thúc (kể cả khi bị lỗi giữa chừng), hàm dọn dẹp luôn được gọi để in ra chính xác số dòng bị lỗi, ghi log và giải phóng tài nguyên tạm thời.
5. **ShellCheck**: Công cụ kiểm tra tĩnh mã nguồn tiêu chuẩn, đảm bảo script tuân thủ chuẩn POSIX, bọc biến bằng dấu ngoặc kép an toàn và không gây rò rỉ bộ nhớ.

---

## 5. TÀI LIỆU BÀN GIAO & GIAO DIỆN KỸ THUẬT (INTERFACE CONTRACT)

### 5.1. Bảng Cam kết Thông số Kỹ thuật (Interface Specifications)
Để 5 thành viên trong nhóm làm việc độc lập mà không bị xung đột, Nhóm A đã ban hành bản cam kết kỹ thuật chuẩn tại [`TaskOps/docs/INTERFACE.md`](file:///home/vanmuzic/Documents/LinuxAndApp/DoAn/TaskOps/docs/INTERFACE.md):

| Hạng mục Thỏa thuận | Giá trị Thống nhất | Người Phụ trách | Nhóm Sử dụng / Phụ thuộc |
| :--- | :--- | :---: | :---: |
| **VM1 Hostname / IP** | `todo-primary` / `100.69.248.85` | Nhóm A | Cả 5 thành viên |
| **VM2 Hostname / IP** | `todo-backup` / `100.65.95.60` | Nhóm A | Nhóm Toolkit / Backup |
| **Cổng SSH Quản trị** | Cổng 22 (Chỉ mở trên interface `tailscale0`) | Nhóm A | Cả 5 thành viên |
| **Cổng Web Reverse Proxy** | Cổng 80 (HTTP redirect), Cổng 443 (HTTPS) | Nhóm E (Web) | Toàn bộ Client |
| **Cổng Ứng dụng Backend** | `127.0.0.1:5000` (Localhost Loopback) | Nhóm C (App) | Nginx Reverse Proxy |
| **Cổng Cơ sở Dữ liệu** | `127.0.0.1:5432` (Localhost Loopback) | Nhóm A & B (DB) | Backend App |
| **Thư mục Mount Ổ 10GB** | `/srv/backup` (ext4, UUID fstab) | Nhóm A | Nhóm Toolkit / Backup |
| **Thư mục Nhận Backup VM2**| `/srv/backup/incoming/` (Mode 0775) | Nhóm A & F | Nhóm Toolkit / Backup |
| **Thư mục Chứa Toolkit** | `/opt/taskops-toolkit` | Nhóm F (DevOps) | Quản trị viên hệ thống |
| **File Biến Môi trường Secrets**| `/etc/taskops/taskops.env` (Mode 0600) | Nhóm C & F | Systemd `taskops.service` |

---

### 5.2. Quy trình 3 bước (2 phút) dành cho các thành viên trong nhóm bắt đầu công việc

Sau khi Nhóm A hoàn tất việc bàn giao, các thành viên khác trong nhóm chỉ cần thực hiện 3 bước đơn giản trên máy cá nhân:

```bash
# BƯỚC 1: Cài đặt và đăng nhập Tailscale trên máy cá nhân
# Tải tại: https://tailscale.com/download (Windows / macOS / Linux)
# Đăng nhập vào Tailnet chung của nhóm

# BƯỚC 2: Đẩy SSH Public Key của cá nhân lên máy chủ (không cần nhập pass sau này)
ssh-copy-id <tên_của_bạn>@todo-primary
# (Mật khẩu khởi tạo: TaskOps@2026 với <tên_của_bạn> là: van, vinh, thuan, nhat, thi)

# BƯỚC 3: Đăng nhập vào làm việc
ssh <tên_của_bạn>@todo-primary
```

**Phân luồng công việc ngay sau khi SSH vào:**
- **Nhóm Database (Nhóm B):** PostgreSQL 14 đã chạy sẵn tại `127.0.0.1:5432`. Vào chạy script `db/schema.sql` và `db/grants.sql` để tạo role đặc quyền tối thiểu `taskops_app`.
- **Nhóm Backend & Web (Nhóm C, D, E):** Node.js v20.20 LTS đã sẵn sàng. Viết mã nguồn app bind vào `127.0.0.1:5000` và cấu hình virtual host HTTPS trên Nginx.
- **Nhóm An ninh (Nhóm G):** UFW, Fail2ban, Auditd, Lynis đã cài đặt. Tiến hành viết rule auditd cho `/etc/passwd` và cấu hình jail fail2ban.
- **Nhóm DevOps / Toolkit (Nhóm F):** Ổ cứng `/srv/backup` 10GB đã mount sẵn, khóa SSH sang `todo-backup` đã thông suốt. Bắt tay vào viết menu CLI và script `backup.sh` rsync định kỳ.

---

## 6. KẾT LUẬN & ĐÁNH GIÁ TỔNG KẾT

Nhóm A đã hoàn thành **100% các tiêu chí kỹ thuật được giao (Tasks A01 $\rightarrow$ A10)** theo đúng chuẩn mực đề bài Đồ án Thực hành Linux & Ứng dụng (HCMUS):
1. **Tính Ổn định & Bền vững**: Hạ tầng 2-Node vận hành mượt mà, phân vùng ổ đĩa 10GB độc lập gắn kết bằng UUID chống lỗi khởi động với cờ `nofail`.
2. **Tính An ninh & Phòng thủ**: Tường lửa Zero Trust cô lập hoàn toàn SSH qua kênh mã hóa Tailscale WireGuard, cơ sở dữ liệu PostgreSQL khóa chặt tại localhost loopback.
3. **Tính Tự động hóa**: Toàn bộ quy trình được chuẩn hóa dưới dạng mã nguồn IaC (`infra/bootstrap-vm.sh`) và thanh tra tuân thủ tự động (`infra/verify-group-a.sh`) đạt điểm kiểm toán tuyệt đối **9/9 PASS**.
4. **Tính Sẵn sàng Bàn giao**: Giao diện kỹ thuật minh bạch, tạo tiền đề vững chắc cho 4 thành viên còn lại phát triển và tích hợp hệ thống thành một thể thống nhất.

Báo cáo này, cùng toàn bộ mã nguồn script và file cấu hình đi kèm trong thư mục `TaskOps/infra/`, đại diện cho kết quả lao động nghiêm túc, hiểu rõ bản chất hệ điều hành và sẵn sàng cho buổi bảo vệ đồ án trước Hội đồng Giảng viên.
