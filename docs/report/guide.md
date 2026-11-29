# Hướng dẫn Chụp ảnh Minh chứng — Nhóm G (Security Hardening)

**Người thực hiện:** Nguyễn Lê Đức Nhật — `24120403`  
**Môi trường:** Ubuntu 22.04 LTS Server trên **VMware Workstation/Player** + Terminal **PowerShell trên Windows** (để kiểm thử SSH/Fail2ban từ máy ngoài)  
**Thư mục đích lưu ảnh:** [`docs/report/screenshots/`](screenshots/README.md) (trên nhánh `report`, gắn link trực tiếp trong [`docs/report/report.md`](report.md))

---

## Tổng quan 5 ảnh cần bổ sung

| STT | Tên file cần lưu | Mục trong báo cáo | Nội dung chính cần thể hiện |
|---|---|---|---|
| 1 | `10-ufw-status-verbose.png` | Chương 3.1 (Hình 10) | UFW `active`, chính sách `deny (incoming)` / `allow (outgoing)`, chỉ mở cổng `22`, `80`, `443` |
| 2 | `11-sshd-effective-config-keyauth.png` | Chương 3.2 (Hình 11) | Cấu hình hiệu lực `sshd -T`, đăng nhập SSH key thành công và từ chối mật khẩu (`Permission denied (publickey)`) |
| 3 | `12-fail2ban-live-ban.png` | Chương 3.3 (Hình 12) | Demo ban trực tiếp IP trên jail `sshd` (`Currently banned: 1`) và log `Ban` trong Fail2ban |
| 4 | `13-auditd-rules-and-ausearch.png` | Chương 3.4 (Hình 13) | Luật `auditctl -l`, truy cập `/etc/passwd`, kết quả `ausearch` và trạng thái còn hoạt động sau reboot |
| 5 | `14-lynis-before-after-score.png` | Chương 3.5 (Hình 14) | Điểm Lynis 3.0.7 tăng từ `60` → `63` và đối chiếu 3 mục đã khắc phục (`FIRE-4512`, `ACCT-9630`, `SSH-7408`) |

---

## Bước 0: Chuẩn bị trước khi chụp

1. Bật máy ảo Ubuntu trên VMware (máy thực hành cá nhân `NhatNguyen-US` với tài khoản `nguyennhat`, hoặc máy chủ chung `todo-primary` nếu đã tích hợp — khi chụp trên `todo-primary` chỉ cần thay `nguyennhat` và `<IP_VM_UBUNTU>` tương ứng) và đăng nhập trực tiếp trên **VMware Console**. Giữ cửa sổ console này luôn mở để phòng trường hợp SSH từ Windows bị Fail2ban chặn ở Ảnh 12.
2. Nhánh `report` hiện đã hợp nhất sẵn cả `security/`, `docs/evidence/G01–G03/` và `docs/report/screenshots/`. Do đó cả Ubuntu (`~/projects/taskops`) và Windows (`F:\TaskOps`) đều có thể làm việc trực tiếp trên nhánh `report` (nếu Ubuntu chưa kéo `report`, các file cấu hình và dữ liệu Lynis/Auditd vẫn có trên `feat/security-hardening`).
3. Trên Windows, dùng tổ hợp phím **`Win + Shift + S`** (Snipping Tool) để khoanh chụp gọn phần cửa sổ terminal có lệnh + kết quả.
4. Chạy lệnh kiểm tra nhanh nhánh Git, IP hiện tại và dịch vụ:

**[Ubuntu — VMware Console]**
```bash
cd ~/projects/taskops
git fetch origin
git checkout report
git pull origin report
ip -br addr
systemctl is-active ssh fail2ban auditd
```

> **Lưu ý bảo mật:** Tuyệt đối **không** chụp nội dung file khóa riêng (`%USERPROFILE%\.ssh\taskops_lab_ed25519` trên Windows hoặc các khóa riêng trong `~/.ssh/` trên Ubuntu) hay nội dung `/etc/shadow`. Các lệnh bên dưới đều an toàn để chụp nguyên màn hình.

---

## Chi tiết lệnh và nội dung chụp cho từng ảnh

### Ảnh 10 — Tường lửa UFW (`10-ufw-status-verbose.png`)

- **Lưu vào:** `docs/report/screenshots/10-ufw-status-verbose.png`
- **Thực hiện trên:** `[Ubuntu — VMware Console]`

```bash
clear
sudo ufw status verbose
echo "---"
sudo ufw status numbered
```

- **Những dòng bắt buộc phải thấy rõ trong ảnh:**
  - `Status: active`
  - `Logging: on (low)`
  - `Default: deny (incoming), allow (outgoing), disabled (routed)`
  - Chỉ có các luật cho phép vào trên cổng `22/tcp`, `80/tcp`, `443/tcp` (cả IPv4 và IPv6, khớp với `docs/evidence/G01/ufw-status-verbose.txt` và `docs/evidence/G01/ufw-status-numbered.txt`).
- *(Tùy chọn)* Bạn cũng có thể chạy `bash -n security/setup-ufw.sh && shellcheck security/setup-ufw.sh` (tại thư mục gốc repo `~/projects/taskops`) ngay phía dưới nếu muốn thể hiện script cấu hình sạch lỗi.

---

### Ảnh 11 — Gia cố SSH & Xác thực bằng khóa (`11-sshd-effective-config-keyauth.png`)

- **Lưu vào:** `docs/report/screenshots/11-sshd-effective-config-keyauth.png`
- **Thực hiện trên:** cả `[Ubuntu — VMware Console]` và `[Windows — PowerShell]` (có thể đặt 2 cửa sổ cạnh nhau rồi chụp chung 1 ảnh, hoặc ghép 2 khung gọn lại).

**1) Trên `[Ubuntu — VMware Console]`** — kiểm tra cấu hình `sshd` đang có hiệu lực:
```bash
clear
sudo /usr/sbin/sshd -T | grep -E '^(permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|authenticationmethods|allowusers|maxauthtries|loglevel) '
```

**2) Trên `[Windows — PowerShell]`** — thay `<IP_VM_UBUNTU>` bằng IP lấy ở Bước 0 (ví dụ `192.168.71.129`), chứng minh đăng nhập khóa thành công và đăng nhập mật khẩu bị từ chối:
```powershell
cls
ssh -i "$env:USERPROFILE\.ssh\taskops_lab_ed25519" -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -o PasswordAuthentication=no nguyennhat@<IP_VM_UBUNTU> "whoami; hostname"
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password -o PasswordAuthentication=yes nguyennhat@<IP_VM_UBUNTU>
```

> **Lưu ý:** Lệnh thứ 2 chỉ chạy **1 lần** để không làm Fail2ban tính lỗi trước khi sang Ảnh 12. File lưu cũ `docs/evidence/G02/sshd-effective-config.txt` được chụp trước khi G03 bổ sung `MaxAuthTries 3` và `LogLevel VERBOSE`, nên khi chạy `sshd -T` trực tiếp hiện tại bạn sẽ thấy đủ cả 8 thiết lập.

- **Những dòng bắt buộc phải thấy rõ trong ảnh:**
  - Các dòng cấu hình (chữ thường theo chuẩn đầu ra `sshd -T`): `permitrootlogin no`, `pubkeyauthentication yes`, `passwordauthentication no`, `kbdinteractiveauthentication no`, `authenticationmethods publickey`, `allowusers ...`, `maxauthtries 3`, `loglevel verbose`.
  - Lệnh SSH bằng khóa trả về tên user + hostname thành công.
  - Lệnh thử bằng mật khẩu bị từ chối với dòng `Permission denied (publickey)`.

---

### Ảnh 12 — Fail2ban kích hoạt Ban trực tiếp (`12-fail2ban-live-ban.png`)

- **Lưu vào:** `docs/report/screenshots/12-fail2ban-live-ban.png`
- **Thực hiện trên:** `[Windows — PowerShell]` (tạo lỗi) → `[Ubuntu — VMware Console]` (chụp kết quả ban và gỡ ban).

**1) Trên `[Windows — PowerShell]`** — mô phỏng 6 lần đăng nhập sai liên tiếp bằng user không hợp lệ (thay `<IP_VM_UBUNTU>`):
```powershell
1..6 | ForEach-Object {
    Write-Host "Lan thu $_"
    ssh -o BatchMode=yes -o PubkeyAuthentication=no -o PreferredAuthentications=password -o ConnectTimeout=3 taskops_invalid_user@<IP_VM_UBUNTU>
    Start-Sleep -Seconds 1
}
```

**2) Trên `[Ubuntu — VMware Console]`** — chạy ngay sau bước 1 và **chụp ảnh ở đây**:
```bash
clear
sudo fail2ban-client status sshd
echo "---"
sudo grep -E 'Ban|Unban' /var/log/fail2ban.log | tail -n 10
```

- **Những dòng bắt buộc phải thấy rõ trong ảnh:**
  - `Status for the jail: sshd`
  - `Total failed:` ≥ `5`
  - `Currently banned: 1`
  - `Banned IP list:` chứa IP máy Windows (ví dụ `192.168.71.1`)
  - Dòng log `NOTICE  [sshd] Ban <IP_Windows>` trong `/var/log/fail2ban.log`.
- *(Mẹo kiểm chứng thêm)* Khi đang bị ban, bạn có thể thử chạy nhanh `ssh -o ConnectTimeout=3 -i "$env:USERPROFILE\.ssh\taskops_lab_ed25519" nguyennhat@<IP_VM_UBUNTU>` từ PowerShell để thấy kết nối bị chặn thực sự ở tầng mạng (timeout/refused), đồng thời đối chiếu thêm với bằng chứng lịch sử đã lưu tại `docs/evidence/G02/fail2ban-sshd-ban.txt` và `docs/evidence/G02/fail2ban-ban-events.txt`.

**3) Gỡ ban ngay sau khi chụp xong** (thay `<IP_WINDOWS>` bằng IP vừa hiện trong `Banned IP list`):
```bash
sudo fail2ban-client set sshd unbanip <IP_WINDOWS>
sudo fail2ban-client status sshd
```
Sau đó từ Windows chạy lại lệnh SSH bằng khóa ở Ảnh 11 để chắc chắn đã vào lại bình thường.

---

### Ảnh 13 — Auditd giám sát `/etc/passwd`, `/etc/shadow` & bền vững sau Reboot (`13-auditd-rules-and-ausearch.png`)

- **Lưu vào:** `docs/report/screenshots/13-auditd-rules-and-ausearch.png`
- **Thực hiện trên:** `[Ubuntu — VMware Console]`

```bash
cd ~/projects/taskops
clear
sudo auditctl -l
cat /etc/passwd > /dev/null
sudo ausearch -k taskops_identity -ts recent -i | tail -n 25
echo "=== Sau reboot ==="
cat docs/evidence/G03/audit-after-reboot.txt
```

> **Giải thích hay khi chụp:** Chính lệnh `sudo ausearch ...` cũng kích hoạt `sudo` mở `/etc/shadow` để xác thực, nên `ausearch` sẽ ghi nhận dấu vết cho **cả hai** tệp `/etc/passwd` (`comm=cat`, `auid=nguyennhat`) và `/etc/shadow` (`comm=sudo`, `auid=nguyennhat`) giống như sự kiện `799` và `804` bạn đã lưu trong `docs/evidence/G03/` — mà không làm lộ nội dung mật khẩu trong `/etc/shadow`. Nếu muốn chụp trực tiếp phiên reboot mới, hãy chạy `sudo reboot`, đăng nhập lại rồi chạy `systemctl is-active auditd && sudo auditctl -l`.

- **Những dòng bắt buộc phải thấy rõ trong ảnh:**
  - Hai luật `-w /etc/passwd -p rwa -k taskops_identity` và `-w /etc/shadow -p rwa -k taskops_identity`.
  - Bản ghi `ausearch` có `name=/etc/passwd`, `comm=cat`, `exe=/usr/bin/cat`, `syscall=openat`, `a2=O_RDONLY`, `success=yes`, `auid=...`, `key=taskops_identity` (và/hoặc `name=/etc/shadow`, `comm=sudo`).
  - Trạng thái `active` của `auditd` và 2 luật vẫn còn nạp sau reboot.

---

### Ảnh 14 — Lynis trước/sau & 3 mục khắc phục (`14-lynis-before-after-score.png`)

- **Lưu vào:** `docs/report/screenshots/14-lynis-before-after-score.png`
- **Thực hiện trên:** `[Ubuntu — VMware Console]` (đứng trong repo `~/projects/taskops` đang chứa thư mục `security/lynis/` trên nhánh `report`).

```bash
cd ~/projects/taskops
git checkout report
clear
echo "=== DIEM LYNIS TRUOC VA SAU ==="
grep -H -E '^(lynis_version|hardening_index)=' security/lynis/before/lynis-report.dat security/lynis/after/lynis-report.dat
echo "=== DOI CHIEU 3 MUC KHAC PHUC (TRUOC) ==="
grep -E '^(warning|suggestion)\[\]=(FIRE-4512|ACCT-9630)' security/lynis/before/lynis-report.dat
grep -E '^suggestion\[\]=SSH-7408.*(MaxAuthTries|LogLevel)' security/lynis/before/lynis-report.dat
echo "=== DOI CHIEU 3 MUC KHAC PHUC (SAU) ==="
grep -E '^(warning|suggestion)\[\]=(FIRE-4512|ACCT-9630)' security/lynis/after/lynis-report.dat || echo "FIRE-4512 va ACCT-9630: Da khac phuc (khong con canh bao)"
grep -E '^suggestion\[\]=SSH-7408.*(MaxAuthTries|LogLevel)' security/lynis/after/lynis-report.dat || echo "SSH-7408 (MaxAuthTries, LogLevel): Da khac phuc (khong con de xuat)"
```

- **Những dòng bắt buộc phải thấy rõ trong ảnh** (đã kiểm chứng khớp với file thật trong nhánh `report` / `feat/security-hardening`):
  - `lynis_version=3.0.7`
  - `security/lynis/before/lynis-report.dat:hardening_index=60`
  - `security/lynis/after/lynis-report.dat:hardening_index=63`
  - Ở phần **TRƯỚC**:
    - `warning[]=FIRE-4512|iptables module(s) loaded, but no rules active|-|-|`
    - `suggestion[]=ACCT-9630|Audit daemon is enabled with an empty ruleset. Disable the daemon or define rules|-|-|`
    - `suggestion[]=SSH-7408|Consider hardening SSH configuration|LogLevel (set INFO to VERBOSE)|-|`
    - `suggestion[]=SSH-7408|Consider hardening SSH configuration|MaxAuthTries (set 6 to 3)|-|`
  - Ở phần **SAU**: xác nhận cả `FIRE-4512`, `ACCT-9630`, và 2 đề xuất `SSH-7408` (`MaxAuthTries`, `LogLevel`) đã biến mất hoàn toàn.

---

## Bước cuối: Lưu ảnh vào repo và đẩy lên nhánh `report`

Sau khi chụp xong 5 file ảnh và chép vào thư mục `docs/report/screenshots/` trên máy Windows (`F:\TaskOps\docs\report\screenshots\`):

1. Kiểm tra đủ đúng 5 tên file:
   - `10-ufw-status-verbose.png`
   - `11-sshd-effective-config-keyauth.png`
   - `12-fail2ban-live-ban.png`
   - `13-auditd-rules-and-ausearch.png`
   - `14-lynis-before-after-score.png`

2. Chạy trên PowerShell tại `F:\TaskOps` để đẩy lên GitHub:
```powershell
git fetch origin
git checkout report
git pull origin report
git add docs/report/screenshots/10-ufw-status-verbose.png `
        docs/report/screenshots/11-sshd-effective-config-keyauth.png `
        docs/report/screenshots/12-fail2ban-live-ban.png `
        docs/report/screenshots/13-auditd-rules-and-ausearch.png `
        docs/report/screenshots/14-lynis-before-after-score.png
git commit -m "docs(evidence): add Group G security screenshots"
git push origin report
```
