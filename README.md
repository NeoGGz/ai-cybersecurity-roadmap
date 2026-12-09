# AI × Cyber Security — Giáo trình & Lộ trình 10 Tuần (Tích hợp DeepTutor)

Hệ thống giáo trình tự học **10 tuần** bám sát định hướng **AI / Cyber Security** (`Python, ML/DL, CV, NLP` kết hợp `Web/API Pentest, CTF, AI Security`), được tổ chức gọn theo từng thư mục để dễ học trực tiếp trên GitHub hoặc nạp làm Knowledge Base cho **DeepTutor**.

---

## Điều hướng Nhanh (Bắt đầu từ đây)

- **[ROADMAP.md](./ROADMAP.md)** — Lộ trình tổng thể 10 tuần (70% thực hành tay + 30% học cùng DeepTutor).
- **[DEEPTUTOR_SETUP.md](./DEEPTUTOR_SETUP.md)** — Cách nạp workspace này vào DeepTutor + 5 bộ Prompt chuẩn.
- **[PROGRESS.md](./PROGRESS.md)** — Nhật ký tiến độ, bộ đếm lab & danh sách điểm yếu cần ôn lại.

---

## Hệ thống Giáo trình Chi tiết (13 Bài học theo từng Folder)

### 📁 `01-security-foundations/` — Nền tảng Bảo mật (Tuần 1–2)
- [Checklist tổng quan Tuần 1–2](./01-security-foundations/README.md)
- **[Bài 1: Mạng máy tính, HTTP/HTTPS, Cookie/Session/JWT & CORS](./01-security-foundations/01-networking-http-auth.md)**
- **[Bài 2: Thực chiến Burp Suite, Nmap, Wireshark & Dựng Lab Docker](./01-security-foundations/02-tools-burp-nmap-docker.md)**
- **[Bài 3: Linux cho Pentest, Quy trình Pentest & Nhập môn CTF (Bandit / picoCTF)](./01-security-foundations/03-linux-pentest-methodology.md)**

### 📁 `02-web-pentest-ctf/` — Web/API Pentest & CTF (Tuần 3–5)
- **[Bài 4: OWASP Top 10 (Phần 1) — SQLi, IDOR, Path Traversal & Command Injection](./02-web-pentest-ctf/01-owasp-part1-injection-access.md)**
- **[Bài 5: OWASP Top 10 (Phần 2) — XSS, CSRF, Auth/JWT, SSRF & File Upload](./02-web-pentest-ctf/02-owasp-part2-client-auth-ssrf.md)**
- **[Bài 6: OWASP API Security Top 10 & CTF Playbook Đa Mảng](./02-web-pentest-ctf/03-api-security-and-ctf-playbook.md)**
- [Mẫu Write-up CTF / PortSwigger chuẩn GitHub](./02-web-pentest-ctf/WRITEUP_TEMPLATE.md)

### 📁 `03-ai-interview-prep/` — Tổng ôn AI Chuẩn Phỏng vấn (Song song Tuần 1–5)
- [Checklist tổng ôn AI (`Python, ML/DL, CV, NLP`)](./03-ai-interview-prep/AI_CHECKLIST.md)
- **[Bài 7: Python Chuẩn Kỹ sư & Nền tảng ML/DL (Trọng tâm Imbalanced Data)](./03-ai-interview-prep/01-python-and-ml-foundations.md)**
- **[Bài 8: Tổng ôn Computer Vision (CNN, ResNet, ViT, YOLO, Security cho CV)](./03-ai-interview-prep/02-computer-vision-deep-dive.md)**
- **[Bài 9: Tổng ôn NLP, Transformer, LoRA & Kiến trúc RAG](./03-ai-interview-prep/03-nlp-transformers-rag.md)**

### 📁 `04-ai-security-capstone/` — Giao thoa AI × Cyber Security & Dự án Đinh (Tuần 6–8)
- [So sánh 2 Phương án Dự án Đinh](./04-ai-security-capstone/CAPSTONE_OPTIONS.md)
- **[Bài 10: Security for AI — OWASP Top 10 for LLM, Adversarial ML (CV) & MITRE ATLAS](./04-ai-security-capstone/01-security-for-ai-llm-cv.md)**
- **[Bài 11: AI for Security & Bản thiết kế Kỹ thuật Dự án Đinh (Blueprint)](./04-ai-security-capstone/02-ai-for-security-and-capstone-blueprint.md)**

### 📁 `05-resources/` — Tài liệu Chuẩn nạp vào DeepTutor
- [Danh sách 9 tài liệu PDF/MD miễn phí nên nạp vào Knowledge Base](./05-resources/SOURCES_TO_LOAD.md)

### 📁 `06-report-cv-interview/` — Pentest Report, CV & Phỏng vấn (Tuần 9–10)
- **[Bài 12: Hướng dẫn Viết Báo cáo Pentest Chuẩn & Tối ưu CV AI / Cyber Security](./06-report-cv-interview/01-pentest-report-and-cv-guide.md)**
- **[Bài 13: Ngân hàng 40 Câu hỏi Phỏng vấn Kỹ thuật AI / Cyber Security](./06-report-cv-interview/02-interview-question-bank.md)**

---

## Đồng bộ nhanh vào DeepTutor

- **Qua Web UI:** `Knowledge Center → New knowledge base` → dán trực tiếp URL GitHub repo này (`https://github.com/NeoGGz/ai-cybersecurity-roadmap`).
- **Qua CLI:**
  ```powershell
  deeptutor start --home C:\Users\Admin\.deeptutor
  ```
  Hoặc gắn nguồn GitHub trực tiếp:
  ```powershell
  deeptutor kb add-github-source <kb-name> https://github.com/NeoGGz/ai-cybersecurity-roadmap
  deeptutor kb sync <kb-name>
  ```
