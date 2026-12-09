# Bài 2 (Tuần 1–2): Thực chiến Burp Suite, Nmap, Wireshark & Dựng Lab Docker

> **Mục tiêu bài học:** Thành thạo bộ 4 công cụ xương sống của mọi bài Pentest/CTF và dựng được môi trường thực hành hợp pháp ngay trên máy cá nhân.

---

## 1. Burp Suite Community Edition — "Vũ khí số 1" cho Web/API Pentest

Burp Suite hoạt động như một **Intercepting Proxy** đứng giữa trình duyệt của bạn và máy chủ web, cho phép bạn nhìn thấy, chặn lại, chỉnh sửa và gửi lại mọi HTTP/HTTPS request.

### 4 tab quan trọng nhất cần thành thạo ngay ở Tuần 1–2
1. **Proxy → Intercept & HTTP history:**
   - Mở **Built-in Chromium Browser** ngay trong tab `Proxy → Intercept → Open Browser` (cách nhanh nhất, không cần cấu hình chứng chỉ CA thủ công cho Chrome/Firefox!).
   - Bật `Intercept is on` để giữ request lại sửa tham số trước khi gửi lên server, hoặc tắt `Intercept` và xem toàn bộ lịch sử request trong `HTTP history`.
2. **Repeater (`Ctrl + R` để gửi request sang Repeater):**
   - Tab bạn sẽ dùng **80% thời gian làm Pentest/CTF**. Cho phép sửa đi sửa lại 1 request (thử payload SQLi, đổi `user_id=101` thành `user_id=102` để test IDOR, đổi HTTP method `GET` → `PUT`) và xem ngay response trả về.
3. **Decoder:**
   - Mã hóa / giải mã nhanh `URL encoding`, `Base64`, `HTML entities`, `Hex` (rất hay gặp trong cookie, JWT, tham số URL và CTF).
4. **Target → Site map:**
   - Lập bản đồ toàn bộ endpoint, file JS, API của trang web mục tiêu.

---

## 2. Nmap — Quét mạng & Khám phá dịch vụ (Recon / Enumeration)

Nmap giúp bạn biết trên một máy chủ mục tiêu đang mở những cổng (port) nào và chạy phần mềm/phiên bản gì.

> **Cảnh báo đạo đức & pháp lý:** Chỉ chạy Nmap lên **máy lab của chính bạn** (`127.0.0.1`, container Docker local), máy lab TryHackMe/HTB, hoặc hệ thống có văn bản cho phép (scope rõ ràng). Tuyệt đối không quét website/IP ngẫu nhiên ngoài Internet!

### Bảng lệnh Nmap hay dùng nhất trong thực tế & CTF
```bash
# 1. Quét nhanh 1000 cổng phổ biến kèm nhận diện phiên bản dịch vụ (-sV) và script mặc định (-sC)
nmap -sV -sC 127.0.0.1

# 2. Quét toàn bộ 65535 cổng (tránh bỏ sót dịch vụ chạy ở port lạ như 3000, 8080, 9000)
nmap -p- --min-rate 1000 127.0.0.1

# 3. Quét chỉ định danh sách cổng cụ thể và lưu kết quả ra file để đưa vào báo cáo
nmap -p 22,80,443,3000,8080 -sV -sC -oN scan_result.txt 127.0.0.1

# 4. Quét không ping trước (-Pn) khi máy mục tiêu chặn ICMP Ping
nmap -Pn -sV 127.0.0.1
```

### Đọc hiểu trạng thái cổng (Port State)
- **`open`:** Có dịch vụ đang lắng nghe → mục tiêu để kiểm tra tiếp (Enumeration).
- **`closed`:** Không có dịch vụ lắng nghe, nhưng firewall không chặn gói tin (trả về `RST`).
- **`filtered`:** Firewall/WAF đang chặn hoặc drop gói tin thăm dò.

---

## 3. Wireshark — Phân tích gói tin mạng (Góc nhìn Blue Team & Forensics CTF)

Trong các bài CTF mảng Forensics và điều tra sự cố Blue Team, bạn thường nhận file `.pcap` / `.pcapng`.

### 6 bộ lọc (Display Filter) cơ bản phải nhớ
```text
http                         # Chỉ hiện gói tin HTTP
http.request.method == POST  # Lọc các request gửi dữ liệu (đăng nhập, upload, payload)
dns                          # Xem tên miền nào đã bị truy vấn
ip.addr == 192.168.1.10      # Lọc lưu lượng liên quan tới 1 IP cụ thể
tcp.port == 8080             # Lọc theo cổng TCP
http contains "flag"         # Tìm nhanh chuỗi văn bản trong nội dung HTTP (rất hữu ích khi giải CTF)
```
*Mẹo hay dùng nhất:* Chuột phải vào một gói tin TCP/HTTP đáng nghi → chọn **Follow → HTTP Stream** (hoặc **TCP Stream**) để đọc trọn vẹn cuộc hội thoại dạng văn bản rõ!

---

## 4. Tự dựng Lab Thực hành Cục bộ bằng Docker

Thay vì phụ thuộc Internet, bạn có thể dựng ngay 2 ứng dụng web cố tình chứa lỗ hổng nổi tiếng nhất thế giới ngay trên máy Windows (khi bật Docker Desktop):

### Lab 1: OWASP Juice Shop (Hiện đại — Node.js/Angular/REST API)
```powershell
docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```
Mở trình duyệt tại `http://127.0.0.1:3000` (hoặc mở qua Burp Built-in Browser để bắt toàn bộ API!).

### Lab 2: DVWA — Damn Vulnerable Web Application (Kinh điển — PHP/MySQL)
```powershell
docker run --rm -p 127.0.0.1:8081:80 vulnerables/web-dvwa
```
Mở `http://127.0.0.1:8081` (mặc định tài khoản `admin` / mật khẩu `password` → bấm *Create / Reset Database*).

---

## 5. Bài tập Thực hành Tuần 1–2

- [ ] Tải và cài đặt **Burp Suite Community Edition** (từ `portswigger.net`).
- [ ] Khởi chạy `bkimminich/juice-shop` bằng Docker ở cổng `3000`.
- [ ] Chạy `nmap -p 3000 -sV 127.0.0.1` và ghi nhận output của Nmap.
- [ ] Mở `http://127.0.0.1:3000` bằng **Burp Built-in Browser**, thực hiện đăng ký tài khoản hoặc tìm kiếm 1 sản phẩm, sau đó tìm request API tương ứng trong **Proxy → HTTP history**, gửi sang **Repeater** và thử đổi tham số tìm kiếm `q=...`.
- [ ] Hoàn thành phòng miễn phí **Burp Suite: The Basics** trên TryHackMe.
