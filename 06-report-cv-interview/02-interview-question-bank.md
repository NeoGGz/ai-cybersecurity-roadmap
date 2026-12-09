# Bài 13 (Tuần 10): Ngân hàng 40+ Câu hỏi Phỏng vấn Kỹ thuật AI / Cyber Security

> **Cách dùng hiệu quả nhất ở Tuần 10:** Tự che phần gợi ý và nói thành tiếng câu trả lời trong 1–2 phút cho mỗi câu. Sau đó bật **Prompt 5 (Mock Interview)** trong `DEEPTUTOR_SETUP.md` để DeepTutor hỏi ngẫu nhiên và vặn vẹo follow-up!

---

## Nhóm 1 — Mạng, Hệ thống & Security Nền tảng (10 câu)

1. **Gõ `https://example.com` và nhấn Enter, điều gì xảy ra?**
   - *Ý chính:* DNS Resolution → TCP 3-way Handshake (`SYN`, `SYN-ACK`, `ACK`) → TLS Handshake (xác minh chứng chỉ CA + trao đổi khóa phiên đối xứng) → HTTP Request/Response mã hóa → Trình duyệt render HTML/CSS/JS.
2. **HTTPS có chống được SQL Injection hay XSS không?**
   - *Ý chính:* **Không.** HTTPS chỉ mã hóa đường truyền (chống nghe lén/MITM giữa client và server). Payload SQLi/XSS vẫn được giải mã tại server hoặc thực thi tại trình duyệt bình thường.
3. **Phân biệt `401 Unauthorized` và `403 Forbidden`? Authentication vs Authorization?**
   - *Ý chính:* `401` = chưa xác thực / token sai (Authentication: "Bạn là ai?"). `403` = đã xác thực nhưng không đủ quyền truy cập tài nguyên đó (Authorization: "Bạn được làm gì?").
4. **So sánh Cookie/Session và JWT? Rủi ro bảo mật chính của JWT là gì?**
   - *Ý chính:* Session lưu trạng thái ở server (dễ thu hồi ngay); JWT stateless tự mang payload ký bởi server. Rủi ro JWT: Payload chỉ Base64 (không mã hóa — không chứa mật khẩu/bí mật), khó thu hồi trước hạn `exp`, lỗ hổng `alg: none`, secret yếu dễ brute-force, Algorithm Confusion.
5. **Ý nghĩa 3 cờ Cookie: `HttpOnly`, `Secure`, `SameSite`?**
   - *Ý chính:* `HttpOnly` chặn JS đọc cookie (giảm thiệt hại XSS); `Secure` chỉ gửi qua HTTPS; `SameSite` kiểm soát gửi cookie cross-site (chống CSRF).
6. **Phân biệt Encoding, Encryption và Hashing? Cho ví dụ mỗi loại.**
   - *Ý chính:* **Encoding** (Base64, URL) chỉ đổi biểu diễn dữ liệu, *không dùng key*, ai cũng đảo ngược được. **Encryption** (AES, RSA) dùng key bảo mật để mã hóa & giải mã 2 chiều. **Hashing** (SHA-256, bcrypt/Argon2 cho mật khẩu) băm 1 chiều không thể giải ngược.
7. **Tại sao lưu mật khẩu người dùng nên dùng `bcrypt`/`Argon2` kèm `Salt`, không dùng `MD5`/`SHA-256` thuần?**
   - *Ý chính:* `MD5`/`SHA-256` quá nhanh → GPU brute-force hàng tỷ mật khẩu/giây; `bcrypt`/`Argon2` cố tình chậm (cost factor + memory-hard) và `Salt` ngẫu nhiên cho mỗi user chống **Rainbow Table** và ngăn 2 user trùng mật khẩu có cùng hash.
8. **SOP và CORS là gì? Lỗi cấu hình CORS nào nguy hiểm nhất?**
   - *Ý chính:* SOP ngăn trang khác origin đọc response; CORS mở rộng có kiểm soát qua header. Nguy hiểm nhất: phản chiếu `Origin` tùy ý vào `Access-Control-Allow-Origin` kèm `Access-Control-Allow-Credentials: true`.
9. **Phân biệt Bind Shell và Reverse Shell?**
   - *Ý chính:* Bind Shell nạn nhân mở port chờ attacker kết nối vào (hay bị firewall inbound chặn); Reverse Shell nạn nhân chủ động kết nối ra máy attacker (dễ vượt firewall hơn).
10. **Bit SUID trên Linux là gì và tại sao Pentester hay tìm nó bằng `find / -perm -4000`?**
    - *Ý chính:* File thực thi có SUID chạy dưới quyền chủ sở hữu (thường là `root`). Nếu binary đó có lỗi hoặc cho phép gọi lệnh hệ thống (GTFOBins), user thường có thể leo thang đặc quyền lên `root`.

---

## Nhóm 2 — Web/API Pentest & Tình huống Thực chiến (10 câu)

11. **SQL Injection là gì? Cách phòng chống triệt để nhất là gì? Escape ký tự `'` có đủ không?**
    - *Ý chính:* Nối untrusted input vào câu SQL làm thay đổi cấu trúc lệnh. Cách triệt để: **Parameterized Query (Prepared Statement)** tách biệt code SQL và data. Chỉ escape `'` *không đủ* (dễ sót trường hợp tham số số nguyên `WHERE id = 1 OR 1=1`, hoặc bypass theo encoding/DBMS khác nhau).
12. **Phân biệt 3 loại XSS (Reflected, Stored, DOM) và cách phòng chống?**
    - *Ý chính:* Reflected (phản chiếu từ request), Stored (lưu trong DB — nguy hiểm nhất), DOM (lỗi hoàn toàn ở JS phía client). Phòng chống: Context-aware Output Encoding, DOMPurify nếu cần HTML, CSP, cookie `HttpOnly`.
13. **Phân biệt XSS và CSRF?**
    - *Ý chính:* XSS chạy mã JS trong ngữ cảnh trang nạn nhân (đọc được dữ liệu, vượt qua cả Anti-CSRF token!); CSRF chỉ ép trình duyệt gửi request thay đổi trạng thái nhờ cookie tự đính kèm (không đọc được response do SOP).
14. **IDOR / BOLA là gì? Tại sao tool scan tự động khó phát hiện ra nó?**
    - *Ý chính:* Đổi ID tài nguyên (`/orders/102` → `/orders/103`) đọc/sửa dữ liệu người khác do server quên kiểm tra ownership. Tool tự động không hiểu logic phân quyền giữa 2 tài khoản nên cần con người/Pentester test bằng 2 phiên đăng nhập.
15. **SSRF là gì? Kể 2 tác động nghiêm trọng của SSRF trên môi trường Cloud.**
    - *Ý chính:* Ép server gửi request thay mình. Tác động: (1) quét và khai thác dịch vụ nội bộ (`127.0.0.1`, Redis, admin panel nội bộ), (2) đọc Cloud Metadata (`169.254.169.254`) lấy IAM credentials (khắc phục bằng Allowlist + chặn IP private + bật IMDSv2).
16. **Mass Assignment là gì? Cách phòng chống trong Python/FastAPI?**
    - *Ý chính:* Client gửi thừa trường nhạy cảm (`"is_admin": true`) và backend bind thẳng toàn bộ JSON vào DB model. Khắc phục: khai báo Pydantic input schema tường minh chỉ nhận các trường cho phép.
17. **Tình huống thực chiến 1: Nếu đưa em một trang Đăng nhập (Login), em sẽ kiểm thử những gì?**
    - *Ý chính:* SQLi/NoSQLi, Username Enumeration (lỗi/timing khác nhau), Brute-force / thiếu Rate Limit, Weak password policy, Bypass MFA/OTP, Session Fixation / Cookie flags (`HttpOnly`, `Secure`, `SameSite`), lỗ hổng JWT, Default credentials, lộ thông tin qua HTTPS/HTTP.
18. **Tình huống thực chiến 2: Nếu đưa em một chức năng Upload ảnh đại diện, em sẽ test gì?**
    - *Ý chính:* Upload file thực thi (`.php`, `.jsp`, `.html`/`.svg` chứa JS gây Stored XSS), bypass `Content-Type` & double extension (`.php.jpg`), Path Traversal trong tên file (`../`), ảnh quá lớn gây DoS / ImageMagick vulnerability (Pixel Flood), xem file có lưu trực tiếp trong web root và thực thi được không.
19. **Quy trình Pentest gồm mấy bước? Nếu em phát hiện lỗi nghiêm trọng trên hệ thống thật thì làm gì tiếp?**
    - *Ý chính:* 5 bước (Recon → Scanning → Exploitation → Post-Exploitation → Reporting). Khi thấy lỗi nghiêm trọng: dừng ở mức PoC an toàn (không trích xuất hàng loạt dữ liệu thật hay gây gián đoạn), ghi nhận bằng chứng và báo ngay cho đầu mối dự án theo quy trình escalation.
20. **Kể về một bài CTF hoặc lab Pentest đáng nhớ nhất em từng giải.**
    - *Ý chính:* Dùng cấu trúc 60 giây: *Đề bài cho gì → Em gặp bế tắc ở đâu → Manh mối nào giúp em tìm ra Root Cause → Em khai thác thế nào (và cách vá nếu là ứng dụng thật).*

---

## Nhóm 3 — AI Technical: Python, ML/DL, CV, NLP (12 câu)

21. **Sự khác nhau giữa List, Tuple, Set, Dict trong Python và độ phức tạp tra cứu `in`?**
    - *Ý chính:* List/Tuple tra cứu `in` là $O(n)$; Set/Dict dùng Hash Table nên tra cứu trung bình $O(1)$. Tuple bất biến nên dùng làm key của Dict được, List thì không.
22. **Generator (`yield`) dùng để làm gì? Khi nào nên dùng?**
    - *Ý chính:* Sinh từng phần tử theo nhu cầu (lazy evaluation), tốn bộ nhớ $O(1)$ thay vì nạp cả danh sách vào RAM — cực hữu ích khi đọc file log/dataset hàng GB.
23. **Data Leakage trong Machine Learning là gì? Cho ví dụ kinh điển và cách tránh.**
    - *Ý chính:* Thông tin từ tập Test vô tình lọt vào quá trình Train (vd: gọi `StandardScaler`/`TfidfVectorizer` trên toàn bộ data trước khi `train_test_split`, hoặc để cùng một user/session xuất hiện ở cả Train và Test). Tránh bằng `Pipeline` và chia tập trước mọi bước fit.
24. **Overfitting là gì? Liệt kê 5 cách giảm Overfitting và phân biệt L1 vs L2 Regularization.**
    - *Ý chính:* Học quá khớp tập Train, tổng quát hóa kém trên Test. 5 cách: thêm data/Augmentation, Regularization (L1/L2), Dropout, Early Stopping, đơn giản hóa mô hình. **L1** tạo nghiệm thưa (ép trọng số về đúng 0 — feature selection); **L2** làm nhỏ đều trọng số.
25. **Tại sao bài toán phát hiện tấn công mạng / gian lận không dùng Accuracy? Nên dùng Metric nào?**
    - *Ý chính:* Vì dữ liệu cực mất cân bằng (99%+ là normal). Nên dùng **Precision**, **Recall**, **F1-Score** và đặc biệt là **PR-AUC** (nhạy với lớp dương thiểu số hơn ROC-AUC). Cần cân chỉnh ngưỡng quyết định (threshold) theo chi phí giữa FP (báo động giả) và FN (bỏ lọt tấn công).
26. **ResNet giải quyết vấn đề gì bằng Skip Connection?**
    - *Ý chính:* Giải quyết Degradation & Vanishing Gradient ở mạng rất sâu nhờ đường cộng tắt $y = F(x) + x$, giúp đạo hàm có số hạng `+ 1` truyền ngược thuận lợi về các tầng đầu.
27. **Giải thích IoU, NMS và mAP@0.5:0.95 trong Object Detection (YOLO).**
    - *Ý chính:* IoU đo độ chồng lấn giữa box dự đoán và ground truth; NMS lọc các box trùng lặp trên cùng 1 đối tượng; mAP là trung bình Average Precision trên mọi lớp (và trên nhiều ngưỡng IoU từ 0.5 đến 0.95).
28. **So sánh CNN và Vision Transformer (ViT) — khi nào chọn cái nào?**
    - *Ý chính:* CNN mạnh về inductive bias cục bộ, hiệu quả khi ít dữ liệu và cần tốc độ suy luận nhanh; ViT nắm bắt ngữ cảnh toàn cục tốt, vượt trội khi pretrain trên lượng dữ liệu khổng lồ.
29. **Trong công thức Self-Attention $\text{softmax}(QK^T / \sqrt{d_k})V$, tại sao phải chia cho $\sqrt{d_k}$?**
    - *Ý chính:* Khi $d_k$ lớn, phương sai của $QK^T$ tăng tỷ lệ với $d_k$, đẩy `softmax` vào vùng bão hòa có gradient cực nhỏ (vanishing gradient). Chia $\sqrt{d_k}$ chuẩn hóa phương sai về 1 giúp quá trình học ổn định.
30. **Phân biệt Encoder-only (BERT) và Decoder-only (GPT/Llama)? Khi nào dùng BERT thay vì LLM lớn?**
    - *Ý chính:* BERT nhìn ngữ cảnh 2 chiều, nhẹ, tốc độ suy luận siêu nhanh (< 20ms) → lý tưởng cho bài toán phân loại tốc độ cao (lọc spam/phishing, WAF/Guardrail inline). Decoder-only mạnh về sinh văn bản, suy luận mở và gọi tool (Agent).
31. **LoRA hoạt động thế nào và ưu điểm so với Full Fine-tuning?**
    - *Ý chính:* Đóng băng trọng số gốc $W$, chỉ huấn luyện 2 ma trận hạng thấp $B \cdot A$ làm phần cập nhật $\Delta W$ → giảm hàng chục lần số tham số huấn luyện & VRAM, dễ đổi adapter theo tác vụ.
32. **Kiến trúc RAG hoạt động ra sao? Làm sao cải thiện chất lượng truy xuất (Retrieval)?**
    - *Ý chính:* Ingestion (Chunk → Embed → Vector DB) → Retrieval → Generation. Cải thiện bằng: chia chunk thông minh giữ cấu trúc, **Hybrid Search** (Vector + BM25), **Reranking** (Cross-Encoder), Query Rewriting, và đánh giá bằng Faithfulness / Context Relevance.

---

## Nhóm 4 — Giao thoa AI × Cyber Security & Câu hỏi Chốt (8 câu)

33. **Phân biệt Direct Prompt Injection và Indirect Prompt Injection? Cách giảm thiểu Indirect Prompt Injection trong ứng dụng RAG/Agent?**
    - *Ý chính:* Direct do user nhập trực tiếp; Indirect ẩn trong tài liệu/web bên ngoài mà RAG/Agent đọc vào. Giảm thiểu: tách biệt vùng dữ liệu untrusted, áp dụng Least Privilege cho tool, Human-in-the-Loop cho hành động nguy hiểm, Guardrails đầu vào/ra.
34. **Insecure Output Handling trong ứng dụng LLM là gì? Cho ví dụ cụ thể.**
    - *Ý chính:* Tin tưởng output của LLM đưa thẳng vào trình duyệt (`innerHTML` → XSS), Database (SQLi) hoặc shell (RCE). Khắc phục: luôn coi output LLM là untrusted input và áp dụng đầy đủ encoding/parameterized query/schema validation.
35. **Hệ thống RAG doanh nghiệp có nguy cơ rò rỉ dữ liệu phân quyền thế nào? Sửa bằng cách nào?**
    - *Ý chính:* Nạp chung tài liệu nhiều phòng ban vào cùng Vector DB mà chỉ dặn LLM bằng prompt *"không tiết lộ tài liệu mật"* là **KHÔNG an toàn** (dễ bị prompt injection). Bắt buộc lọc quyền (**Metadata Filtering theo role/ACL**) ngay tại truy vấn Vector DB trước khi trả đoạn văn cho LLM!
36. **Adversarial Example (FGSM/PGD) trong Computer Vision là gì? Tại sao nguy hiểm và phòng thủ ra sao?**
    - *Ý chính:* Cộng nhiễu cực nhỏ theo dấu gradient làm tăng Loss để đánh lừa model ảnh phân loại sai mà mắt người không nhận ra. Phòng thủ: Adversarial Training, kiểm tra đầu vào, phát hiện bất thường, không phụ thuộc 1 mô hình đơn lẻ.
37. **Nếu xây hệ thống AI phát hiện tấn công Web (SQLi/XSS), em gặp những thách thức thực tế nào?**
    - *Ý chính:* (1) Dữ liệu mất cân bằng & chi phí False Positive rất cao, (2) Kẻ tấn công obfuscate/encode payload để bypass (cần canonicalization + adversarial testing), (3) Yêu cầu độ trễ inline cực thấp (nên dùng mô hình nhẹ như Char-TFIDF/LightGBM hoặc DistilBERT quantized, không dùng LLM lớn cho từng HTTP request), (4) Concept Drift theo thời gian.
38. **Tại sao em đang học AI và đã có kinh nghiệm IT lại muốn chuyển sang / kết hợp Cyber Security?**
    - *Gợi ý trả lời chân thành & thuyết phục:* *"Trong quá trình học AI và đi làm IT, em nhận ra việc xây sản phẩm chỉ là một nửa — bảo vệ ứng dụng Web/API và các hệ thống AI mới đang là bài toán cấp thiết và dài hạn. Nền tảng code + AI giúp em không chỉ nhìn bảo mật từ góc độ chạy công cụ, mà hiểu sâu source code, hiểu mô hình ML/LLM và có thể vừa kiểm thử vừa tự động hóa bảo mật."*
39. **Em thích mảng Offensive (Pentest) hay Defensive (Blue Team / AppSec) hơn?**
    - *Gợi ý:* *"Em hứng thú với cả hai và định hướng dài hạn theo AppSec / AI Security: cần tư duy tấn công (Pentest/CTF) để tìm ra lỗi thật, nhưng mục tiêu cuối cùng là hiểu code và phối hợp vá lỗi, xây cơ chế phòng thủ bền vững cho sản phẩm."*
40. **3 câu thông minh nên hỏi ngược nhà tuyển dụng FPT Software cuối buổi:**
    1. *"JD hiện có cả AI và Cyber Security — vị trí này sẽ làm trực tiếp dự án giao thoa AI × Security, hay sau phỏng vấn sẽ phân về team AI hoặc team Security riêng ạ?"*
    2. *"Trong 2–3 tháng đầu onboarding, team kỳ vọng một bạn Fresher/Junior tập trung sâu vào mảng kỹ thuật nào nhất để bắt nhịp nhanh với dự án?"*
    3. *"Team hiện đang áp dụng AI/LLM vào quy trình bảo mật hoặc kiểm thử bảo mật cho các dự án AI khách hàng ở mức độ nào ạ?"*
