# Bài 1 (Tuần 1): Mạng máy tính, HTTP/HTTPS, Xác thực (Cookie/Session/JWT) & CORS

> **Mục tiêu bài học:** Hiểu rõ toàn bộ luồng dữ liệu khi trình duyệt/app giao tiếp với máy chủ. Đây là nền tảng bắt buộc của mọi vị trí Web Pentest, AppSec và cũng là nhóm câu hỏi phổ biến nhất trong phỏng vấn Security Fresher/Junior.

---

## 1. Hành trình của một URL: Gõ `https://example.com` và nhấn Enter

Đây là câu hỏi phỏng vấn kinh điển. Hãy nắm chắc 5 bước cốt lõi:

1. **DNS Resolution (Phân giải tên miền):**
   - Trình duyệt kiểm tra cache (Browser cache → OS cache `/etc/hosts` → Router → ISP Recursive DNS Resolver).
   - Nếu chưa có, Resolver đi hỏi lần lượt: Root Server → TLD Server (`.com`) → Authoritative Name Server của `example.com` để lấy địa chỉ IP (bản ghi `A` cho IPv4, `AAAA` cho IPv6).
2. **TCP 3-Way Handshake (Thiết lập kết nối tin cậy ở tầng Transport - Layer 4):**
   - Client gửi `SYN` (kèm số thứ tự `seq=x`).
   - Server trả về `SYN-ACK` (`seq=y`, `ack=x+1`).
   - Client gửi `ACK` (`ack=y+1`). Kết nối TCP được thiết lập (thường qua port `443` cho HTTPS hoặc `80` cho HTTP).
3. **TLS Handshake (Mã hóa kênh truyền cho HTTPS):**
   - Client gửi `ClientHello` (phiên bản TLS, danh sách Cipher Suites).
   - Server gửi `ServerHello` + **Digital Certificate** (chứa Public Key do CA uy tín ký).
   - Client xác minh chứng chỉ số → hai bên trao đổi khóa phiên (**Session Key** — mã hóa đối xứng AES/ChaCha20 dùng cho tốc độ nhanh, trao đổi an toàn nhờ mã hóa bất đối xứng ECDHE/RSA).
   - *Góc nhìn Security:* HTTPS bảo vệ **tính bí mật** (chống nghe lén MITM), **tính toàn vẹn** (chống sửa gói tin trên đường truyền), và **xác thực server** (đúng domain thật). **Lưu ý:** HTTPS *không* ngăn được lỗ hổng ở tầng ứng dụng như SQLi, XSS hay IDOR!
4. **HTTP Request & Response (Tầng Application - Layer 7):**
   - Trình duyệt gửi HTTP Request qua đường hầm TLS đã mã hóa.
   - Server xử lý (Reverse Proxy/Nginx → App Backend → Database) và trả về HTTP Response.
5. **Render trên trình duyệt:** Trình duyệt parse HTML, tải CSS/JS/ảnh, thực thi JavaScript.

---

## 2. Cấu trúc HTTP Request & Response (Đọc hiểu bằng mắt thường)

### Ví dụ HTTP Request
```http
POST /api/v1/profile/update HTTP/1.1
Host: app.example.com
User-Agent: Mozilla/5.0
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Cookie: session_id=abc123xyz
Origin: https://app.example.com

{"display_name": "Minh", "role": "user"}
```

### Ví dụ HTTP Response
```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Set-Cookie: session_id=abc123xyz; HttpOnly; Secure; SameSite=Lax
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: default-src 'self'
X-Content-Type-Options: nosniff

{"status": "updated"}
```

### Những nhóm Status Code cần thuộc lòng
- **`2xx` (Thành công):** `200 OK`, `201 Created`, `204 No Content`.
- **`3xx` (Chuyển hướng):** `301/302 Redirect` (hay gặp trong Open Redirect hoặc kiểm tra auth redirect), `304 Not Modified`.
- **`4xx` (Lỗi phía Client):** `400 Bad Request`, **`401 Unauthorized`** (chưa đăng nhập / token sai), **`403 Forbidden`** (đã đăng nhập nhưng không đủ quyền), `404 Not Found`, `405 Method Not Allowed`, `429 Too Many Requests` (rate limit).
- **`5xx` (Lỗi phía Server):** `500 Internal Server Error` (dấu hiệu vàng khi fuzzing/test SQLi hoặc input lỗi chưa được xử lý!), `502 Bad Gateway`, `503 Service Unavailable`.

---

## 3. Cơ chế Xác thực: Cookie vs Session vs JWT

HTTP là giao thức **Stateless** (không nhớ trạng thái giữa các request). Để biết bạn đã đăng nhập, ứng dụng dùng 2 mô hình chính:

| Tiêu chí | Session-based (Stateful) | JWT — JSON Web Token (Stateless) |
| :--- | :--- | :--- |
| **Cách hoạt động** | Server tạo `session_id` ngẫu nhiên, lưu thông tin user trong Redis/DB, gửi `session_id` về trình duyệt qua `Set-Cookie`. | Server ký chuỗi `Header.Payload.Signature` chứa thông tin user (vd: `user_id`, `role`, `exp`), gửi về client. Client gửi kèm ở header `Authorization: Bearer <token>` hoặc Cookie. |
| **Ưu điểm** | Thu hồi phiên (logout/ban user) lập tức bằng cách xóa session ở Redis/DB. | Dễ mở rộng (microservices) vì server chỉ cần kiểm tra chữ ký, không cần query DB session. |
| **Rủi ro bảo mật chính** | Session Hijacking (mất cookie qua XSS), Session Fixation, CSRF. | **Không dễ thu hồi ngay** trước khi hết hạn (`exp`), lộ thông tin nhạy cảm nếu nhét vào Payload (Payload chỉ mã hóa Base64URL, *ai cũng decode đọc được*!), lỗ hổng `alg: none`, secret yếu dễ brute-force. |

### 3 Cờ bảo mật bắt buộc của Cookie (Hay bị hỏi phỏng vấn!)
1. **`HttpOnly`:** Chặn JavaScript (`document.cookie`) đọc cookie → giảm thiểu mất session khi trang bị XSS.
2. **`Secure`:** Chỉ gửi cookie qua kết nối HTTPS (không gửi qua HTTP thường).
3. **`SameSite` (`Strict` / `Lax` / `None`):** Kiểm soát việc trình duyệt có tự động đính kèm cookie trong request xuất phát từ trang web khác hay không → lớp phòng thủ quan trọng chống **CSRF**.

---

## 4. SOP (Same-Origin Policy) & CORS

- **Origin** gồm 3 thành phần: `Scheme (http/https)` + `Host (domain)` + `Port`. Khác bất kỳ thành phần nào là **Cross-Origin**.
- **SOP (Same-Origin Policy):** Cơ chế mặc định của trình duyệt ngăn JavaScript ở `https://evil.com` **đọc dữ liệu response** từ `https://bank.com` (dù trình duyệt có thể vẫn gửi request đi).
- **CORS (Cross-Origin Resource Sharing):** Cơ chế nới lỏng SOP có kiểm soát bằng các HTTP Response Headers do Server trả về:
  - `Access-Control-Allow-Origin: https://frontend.bank.com`
  - `Access-Control-Allow-Credentials: true`
- **Lỗi cấu hình CORS nguy hiểm nhất trong Pentest:**
  - Server phản chiếu lại (reflect) bất kỳ `Origin` nào từ request vào `Access-Control-Allow-Origin` **kèm** `Access-Control-Allow-Credentials: true` → Trang `https://evil.com` có thể dùng JS đọc trộm dữ liệu cá nhân/API của nạn nhân đang đăng nhập!

---

## 5. Bài tập Thực hành (Tự bấm tay ngay!)

1. **Quan sát toàn bộ HTTP headers bằng `curl`:**
   ```bash
   curl -I https://example.com
   curl -v https://httpbin.org/headers
   ```
   *Yêu cầu:* Xác định phiên bản TLS, status code, và danh sách security headers (hoặc thiếu header nào).
2. **Decode một chuỗi JWT bằng tay (không cần cài tool):**
   - Mở `https://jwt.io`, thử đổi `"role": "user"` thành `"role": "admin"` ở Payload và quan sát phần **Signature** thay đổi ra sao → hiểu vì sao không biết secret key thì không thể tự ký lại hợp lệ.
3. **Dùng Chrome/Edge DevTools (`F12` → tab Network & Application):**
   - Đăng nhập một trang web bất kỳ bạn đang dùng, xem Cookies trong tab `Application` và kiểm tra xem cookie phiên đăng nhập có bật đủ `HttpOnly`, `Secure`, `SameSite` không.

---

## 6. Tự kiểm tra cùng DeepTutor

Gắn Knowledge Base `cyber-ai-prep` và gửi cho DeepTutor:
> *"Dựa trên `01-security-foundations/01-networking-http-auth.md`, hãy đặt cho tôi 5 câu hỏi tình huống ngắn về sự khác nhau giữa 401 vs 403, JWT vs Session, và lỗi cấu hình CORS. Chờ tôi trả lời từng câu rồi mới chấm điểm."*
