# Danh mục & Hướng dẫn Bổ sung Ảnh Minh chứng (`screenshots/`)

Thư mục này chứa toàn bộ **24 ảnh minh chứng** được liên kết trực tiếp trong báo cáo kỹ thuật [Bao_Cao_Do_An_TaskOps.md](../Bao_Cao_Do_An_TaskOps.md).

## Quy ước chung cho thành viên

1. **Đặt đúng tên file:** Giữ nguyên tên file `.png` ở cột **Tên file** dưới đây (chữ thường, dùng dấu gạch ngang `-`, không dấu tiếng Việt).
2. **Bảo mật thông tin nhạy cảm:** Tuyệt đối **che hoặc không chụp** nội dung khóa riêng SSH (`id_ed25519`), mật khẩu CSDL trong `taskops.env`, `TELEGRAM_BOT_TOKEN`, hoặc nội dung `/etc/shadow`.
3. **Độ rõ nét:** Chụp cửa sổ terminal hoặc trình duyệt đủ rõ để đọc được lệnh đã chạy và kết quả đầu ra.
4. **Ảnh đã có sẵn trên repo:** Các ảnh đánh dấu `Có sẵn ở origin/toolkit/core` có thể copy trực tiếp từ nhánh `origin/toolkit/core` (thư mục `docs/evidence/img/`) vào `docs/report/screenshots/` và đổi sang tên tương ứng (hoặc chụp lại trên VM tích hợp cuối cùng để đồng nhất hostname `todo-primary`).

---

## Bảng phân công bổ sung 24 ảnh minh chứng

| STT | Tên file | Mục trong báo cáo | Phụ trách (Thành viên / Nhóm) | Nội dung cần chụp / Lệnh thực thi | Trạng thái / Nguồn có sẵn |
|---|---|---|---|---|---|
| 1 | `01-architecture-vm-topology.png` | Chương 1 (Hình 1) | Nguyễn Hữu Tường Vân (Nhóm A) | Ảnh xuất sơ đồ kiến trúc hệ thống 2 VM (hoặc screenshot từ VMware cho thấy cả 2 VM `todo-primary` và `todo-backup` đang chạy). | Cần bổ sung |
| 2 | `02-vm1-vm2-network-fstab.png` | Chương 1 (Hình 2) | Nguyễn Hữu Tường Vân (Nhóm A) | Terminal trên VM1 & VM2 chạy: `hostnamectl`, `ip -br addr`, `tailscale status`, `lsblk`, `df -h /srv/backup`, `cat /etc/fstab`. | Cần bổ sung |
| 3 | `03-bootstrap-verify.png` | Chương 2.1 (Hình 3) | Nguyễn Hữu Tường Vân (Nhóm A) | Kết quả chạy `sudo bash infra/verify-group-a.sh` cho thấy các hạng mục A01–A10 đạt `PASS`. | Cần bổ sung |
| 4 | `04-nginx-vhosts-https-redirect.png` | Chương 2.2 (Hình 4) | Huỳnh Minh Thuận (Nhóm E) | Terminal chạy `sudo nginx -t`, `ls -l /etc/nginx/sites-enabled/`, `curl -k -I http://taskops.local` (trả về `301` sang `https://`) và `curl -k -H "Host: status.local" https://192.168.56.10`. | Cần bổ sung |
| 5 | `05-tls-certificate-verify.png` | Chương 2.2 (Hình 5) | Huỳnh Minh Thuận (Nhóm E) | Kết quả `ls -l /etc/ssl/taskops/` và `openssl x509 -in /etc/ssl/taskops/<cert>.crt -noout -subject -issuer -dates` kèm phản hồi `curl -k https://taskops.local/api/todos`. | Cần bổ sung |
| 6 | `06-postgresql-localhost-ss-grants.png` | Chương 2.3 (Hình 6) | Huỳnh Minh Thuận & Nguyễn Hữu Tường Vân (Nhóm A, B) | Kết quả `sudo ss -tlnp \| grep 5432` (chỉ nghe `127.0.0.1:5432`) và truy vấn `psql` xem quyền của role `taskops_app` (`\du taskops_app`, `\dp tasks`). | Cần bổ sung |
| 7 | `07-taskops-webapp-e2e.png` | Chương 2.3 (Hình 7) | Huỳnh Minh Thuận (Nhóm C, D) | Ảnh trình duyệt truy cập `https://taskops.local` hiển thị giao diện To-Do App đã thêm/đánh dấu task và kết quả `SELECT * FROM tasks;` trong PostgreSQL khớp nhau. | Cần bổ sung |
| 8 | `08-systemd-status-env-permissions.png` | Chương 2.3 (Hình 8) | Huỳnh Minh Thuận (Nhóm H) | Kết quả `systemctl status taskops --no-pager` (active, enabled), `ls -l /etc/taskops/taskops.env` (quyền `0640`, không hiển thị nội dung mật khẩu). | Cần bổ sung |
| 9 | `09-systemd-kill-autorestart-journal.png` | Chương 2.3 (Hình 9) | Huỳnh Minh Thuận (Nhóm H) | Chạy `sudo kill -9 <PID_taskops>`, chờ 2–3 giây rồi chạy `systemctl status taskops` (PID mới) và `journalctl -u taskops -n 20 --no-pager` thấy log tự khởi động lại. | Cần bổ sung |
| 10 | `10-ufw-status-verbose.png` | Chương 3.1 (Hình 10) | Nguyễn Lê Đức Nhật (Nhóm G01) | Kết quả `sudo ufw status verbose` và `sudo ufw status numbered` (có sẵn dữ liệu text tại `docs/evidence/G01/`, cần chụp ảnh terminal trên VM). | Cần bổ sung |
| 11 | `11-sshd-effective-config-keyauth.png` | Chương 3.2 (Hình 11) | Nguyễn Lê Đức Nhật (Nhóm G02) | Kết quả `sudo /usr/sbin/sshd -T \| grep -E '^(permitrootlogin\|pubkeyauthentication\|passwordauthentication\|allowusers\|maxauthtries\|loglevel) '` và thử SSH bằng mật khẩu bị `Permission denied (publickey)`. | Cần bổ sung |
| 12 | `12-fail2ban-live-ban.png` | Chương 3.3 (Hình 12) | Nguyễn Lê Đức Nhật (Nhóm G02) | Kết quả `sudo fail2ban-client status sshd` đang hiển thị `Currently banned: 1` với IP bị chặn và `tail` log `Ban` trong `/var/log/fail2ban.log`. | Cần bổ sung |
| 13 | `13-auditd-rules-and-ausearch.png` | Chương 3.4 (Hình 13) | Nguyễn Lê Đức Nhật (Nhóm G03) | Kết quả `sudo auditctl -l`, `cat /etc/passwd > /dev/null`, `sudo ausearch -k taskops_identity -ts recent` và `systemctl is-active auditd` sau reboot. | Cần bổ sung |
| 14 | `14-lynis-before-after-score.png` | Chương 3.5 (Hình 14) | Nguyễn Lê Đức Nhật (Nhóm G03) | Kết quả chạy `grep -H -E '^(lynis_version\|hardening_index)=' security/lynis/before/lynis-report.dat security/lynis/after/lynis-report.dat` và kết quả đối chiếu 3 mã `FIRE-4512`, `ACCT-9630`, `SSH-7408`. | Cần bổ sung |
| 15 | `15-backup-run-rsync-vm2.png` | Chương 4.2 (Hình 15) | Huỳnh Bá Thi (Nhóm F3: F08, F10) | Terminal VM1 chạy `sudo /opt/taskops-toolkit/toolkit.sh backup` thấy tạo `.tar` + đồng bộ `rsync` sang VM2, kèm `ls -lh /srv/backup/incoming/` trên VM2. | Cần bổ sung |
| 16 | `16-backup-retention-cleanup.png` | Chương 4.3 (Hình 16) | Huỳnh Bá Thi (Nhóm F3: F09) | Chạy test retention (tạo file giả `touch -d "10 days ago" /srv/backup/taskops_backup_old.tar`), chạy `backup.sh` và thấy log xóa bản cũ hơn 7 ngày. | Cần bổ sung |
| 17 | `17-systemd-backup-timer-schedule.png` | Chương 4.4 (Hình 17) | Nguyễn Tấn Vinh (Nhóm F6: F15) | Ghép hoặc chọn ảnh rõ nhất từ bộ ảnh F15 đã chụp (`systemctl list-timers taskops-backup.timer`, lịch `02:00`, chạy tay thành công và `ExecStopPost` cảnh báo lỗi). | **Có sẵn ở `origin/toolkit/core`:** `docs/evidence/img/f15-cai-dat-list-timers.png`, `f15-lich-0200.png`, `f15-chay-tay-thanh-cong.png`, `f15-loi-va-canh-bao-1.png`, `f15-loi-va-canh-bao-2.png` |
| 18 | `18-restore-disaster-recovery-verify.png` | Chương 4.5 (Hình 18) | Huỳnh Bá Thi (Nhóm F3: F11) | Terminal cho thấy bước xóa dữ liệu bảng `tasks` (`DELETE FROM tasks;` -> 0 rows), chạy `sudo /opt/taskops-toolkit/toolkit.sh restore -y`, và kiểm tra lại số dòng + dữ liệu trên web phục hồi nguyên vẹn. | Cần bổ sung |
| 19 | `19-toolkit-menu-and-help.png` | Chương 5.1 (Hình 19) | Nguyễn Tấn Vinh (Nhóm F1: F01–F03) | Màn hình menu tương tác `toolkit.sh` (bao gồm xử lý nhập sai) và màn hình `./toolkit/toolkit.sh --help`. | **Có sẵn ở `origin/toolkit/core`:** `docs/evidence/img/f01-menu-nhap-sai.png`, `f02-help.png`, `f03-sai-tuy-chon.png` |
| 20 | `20-toolkit-logging-json-trap.png` | Chương 5.1 & 5.2 (Hình 20) | Nguyễn Tấn Vinh (Nhóm F1: F04–F05) | Log dạng Text/JSON trong `toolkit.log` và kiểm chứng `validate_uint` / `trap ERR`. | **Có sẵn ở `origin/toolkit/core`:** `docs/evidence/img/f04-f05-lenh-sai-json-log.png`, `f05-validate-debug-trap.png` |
| 21 | `21-deploy-error-auto-rollback.png` | Chương 5.3 (Hình 21) | Huỳnh Bá Thi (Nhóm F2: F06–F07) | Chạy `deploy.sh` với file cấu hình Nginx cố tình lỗi cú pháp → thấy `nginx -t` báo lỗi và script tự động rollback về snapshot trước đó, web vẫn sống HTTP 200. | Cần bổ sung |
| 22 | `22-healthcheck-alert-telegram-mail.png` | Chương 5.4 (Hình 22) | Huỳnh Bá Thi (Nhóm F4: F12–F13) | Dừng thử dịch vụ (vd `sudo systemctl stop nginx`), chạy `healthcheck.sh` báo lỗi `CRIT` kèm ảnh chụp tin nhắn cảnh báo nhận được trên Telegram (hoặc email `msmtp`). | Cần bổ sung |
| 23 | `23-logrotate-and-status-page.png` | Chương 5.5 (Hình 23) | Huỳnh Minh Thuận (Nhóm F5: F14) | Terminal chạy `logrotate.sh`, kiểm tra các file log xoay vòng `.gz` (`ls -lh /var/log/taskops/`) và ảnh trình duyệt/curl xem trang `status.local`. | Cần bổ sung |
| 24 | `24-shellcheck-clean-all.png` | Chương 5.6 (Hình 24) | Nguyễn Tấn Vinh, Huỳnh Bá Thi & Huỳnh Minh Thuận | Chạy `shellcheck -x toolkit/toolkit.sh toolkit/lib/*.sh toolkit/bin/*.sh infra/*.sh security/setup-ufw.sh db/setup.sh && echo "SHELLCHECK CLEAN"` ra kết quả sạch hoàn toàn. | **Có sẵn phần core ở `origin/toolkit/core`:** `docs/evidence/img/f05-shellcheck-sach.png` (nên chụp lại bản chạy trên toàn bộ script sau khi merge) |
