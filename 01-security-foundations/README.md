# 01 — Nền tảng Hệ thống, Mạng & Quy trình Pentest (Tuần 1–2)

Lưu toàn bộ ghi chú cá nhân của Tuần 1–2 tại thư mục này dưới dạng các file `.md` nhỏ (ví dụ: `networking-http.md`, `linux-pentest.md`, `burp-nmap-cheatsheet.md`) để DeepTutor đọc và tạo Quiz chính xác.

## Checklist kiến thức bắt buộc phải tự giải thích được (không nhìn tài liệu)

### 1. Mạng & Giao thức Web
- [ ] Mô tả trọn vẹn điều gì xảy ra khi gõ `https://example.com` và nhấn Enter (DNS → TCP 3-way handshake → TLS handshake → HTTP Request/Response).
- [ ] Phân biệt HTTP methods (`GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`) và nhóm Status Codes (`2xx`, `3xx`, `4xx`, `5xx`).
- [ ] Phân biệt **Cookie**, **Session**, và **JWT** (cấu trúc Header.Payload.Signature, cờ `HttpOnly`, `Secure`, `SameSite`).
- [ ] Hiểu rõ **SOP (Same-Origin Policy)** và **CORS** (tại sao cấu hình `Access-Control-Allow-Origin: *` kết hợp `Credentials` lại nguy hiểm).

### 2. Linux & Công cụ Pentest cơ bản
- [ ] Phân quyền Linux (`rwx`, `chmod`, `chown`, bit `SUID`/`SGID`), tìm file bằng `find`, lọc log bằng `grep/awk/sed`.
- [ ] Kiểm tra process và cổng đang mở (`ps aux`, `ss -tulnp`).
- [ ] Dùng **Nmap** cơ bản: quét cổng (`-sS`, `-sV`, `-sC`, `-p-`, `-oN`).
- [ ] Dùng **Burp Suite Community**: cấu hình Proxy, chặn/sửa request bằng Intercept, gửi lại bằng Repeater, giải mã nhanh bằng Decoder.

### 3. Quy trình Pentest chuẩn (5 bước)
1. **Reconnaissance** (Thu thập thông tin thụ động & chủ động)
2. **Scanning & Enumeration** (Quét cổng, dịch vụ, thư mục ẩn, công nghệ web)
3. **Exploitation** (Khai thác lỗ hổng có kiểm soát trong phạm vi cho phép)
4. **Post-Exploitation** (Đánh giá mức độ ảnh hưởng, leo thang đặc quyền nếu trong scope)
5. **Reporting** (Viết báo cáo rõ nguyên nhân, bằng chứng PoC, mức độ nghiêm trọng và cách vá)
