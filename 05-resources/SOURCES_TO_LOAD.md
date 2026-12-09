# 05 — Danh sách Tài liệu Chuẩn nên nạp vào DeepTutor Knowledge Base

Tải các tài liệu miễn phí, uy tín dưới đây (định dạng PDF hoặc Markdown) bỏ vào thư mục `05-resources/` rồi chạy `deeptutor kb sync` để DeepTutor trả lời có trích dẫn chính xác, hạn chế ảo giác (hallucination).

---

## Nhóm 1 — Nạp ngay ở Tuần 1–2 (Nền tảng)
1. **HTTP & Web Security Notes (từ MDN Web Docs):** Xuất PDF các bài *An overview of HTTP*, *HTTP cookies*, *CORS*, *CSP* (https://developer.mozilla.org/en-US/docs/Web/HTTP).
2. **Nmap Reference Guide (bản tóm tắt cheat sheet)** & **Linux Command Line Cheat Sheet**.
3. **File `ROADMAP.md` & `PROGRESS.md`** ở thư mục gốc (để DeepTutor luôn bám sát tiến độ).

## Nhóm 2 — Nạp ở Tuần 3–5 (Web/API Pentest & AppSec)
4. **OWASP Top 10 (Web Application Security Risks):** Tải tài liệu chính thức từ https://owasp.org/www-project-top-ten/
5. **OWASP API Security Top 10:** Tải PDF chính thức từ https://owasp.org/API-Security/
6. **OWASP Cheat Sheet Series (chọn lọc 6–8 bài cốt lõi):** Tải file `.md` từ GitHub `OWASP/CheatSheetSeries` cho các chủ đề: *SQL Injection Prevention*, *XSS Prevention*, *Authentication*, *Authorization*, *SSRF Prevention*, *JWT Security*.

## Nhóm 3 — Nạp ở Tuần 6–8 (AI × Cyber Security)
7. **OWASP Top 10 for Large Language Model Applications:** Tải PDF chính thức mới nhất từ https://genai.owasp.org/
8. **MITRE ATLAS (Adversarial Threat Landscape for AI Systems):** Tải tài liệu tổng quan kỹ thuật tấn công hệ thống AI/ML từ https://atlas.mitre.org/
9. **1–2 bài báo nền tảng về Adversarial ML (CV/NLP):** Ví dụ bài gốc *Explaining and Harnessing Adversarial Examples* (Goodfellow et al. — FGSM) từ arXiv để ôn vững mảng CV Security.

---

> **Lưu ý khi nạp tài liệu vào RAG của DeepTutor:**
> Đừng nhồi hàng trăm file PDF dài ngàn trang cùng lúc sẽ làm nhiễu kết quả truy xuất (retrieval noise). Hãy chỉ nạp **đúng 2–3 tài liệu của giai đoạn đang học** (tổng cộng ~8–10 tài liệu tinh gọn là đẹp nhất!).
