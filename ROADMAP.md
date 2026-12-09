# Lộ trình 10 Tuần Ôn tập AI / Cyber Security (Tích hợp DeepTutor)

> **Mục tiêu tuyển dụng:** Vị trí **AI / Cyber Security** (FPT Software & các doanh nghiệp tương đương)
> - **AI:** `Python`, `ML/DL`, `CV`, `NLP`
> - **Security:** Kiến thức bảo mật nền tảng, thực hành `CTF / Pentest`
>
> **Nguyên tắc vàng khi học cùng DeepTutor:**
> - **70% Tự thực hành tay:** Terminal Linux, Docker, Burp Suite, Nmap, PortSwigger Labs, picoCTF, code Python.
> - **30% Học tăng tốc cùng DeepTutor:** Hỏi đáp dựa trên Knowledge Base (`05-resources/` + notes cá nhân), sinh Quiz kiểm tra hiểu sâu, nhờ gợi ý kiểu Socratic khi kẹt CTF, và luyện phỏng vấn kỹ thuật (Mock Interview).

---

## Cấu trúc Workspace để DeepTutor đọc hiệu quả

```text
study hacker mu trang/
├── ROADMAP.md                 # Lộ trình tổng thể 10 tuần (file này)
├── DEEPTUTOR_SETUP.md         # Cách nạp vào DeepTutor + Bộ Prompt chuẩn
├── PROGRESS.md                # Nhật ký tiến độ & điểm yếu (DeepTutor đọc để ôn xoáy)
├── 01-security-foundations/   # Ghi chú Mạng, HTTP, Linux, Quy trình Pentest
├── 02-web-pentest-ctf/        # Write-up PortSwigger, picoCTF, OWASP Juice Shop
├── 03-ai-interview-prep/      # Tổng ôn Python, ML/DL, CV, NLP chuẩn phỏng vấn
├── 04-ai-security-capstone/   # Lý thuyết AI x Security & Dự án Đinh (Tuần 6–8)
└── 05-resources/              # PDF / Markdown chuẩn nạp vào Knowledge Base
```

---

## Giai đoạn 1 (Tuần 1–2): Nền tảng Hệ thống, Mạng & Tổng ôn Python / ML

### Tuần 1 — Cơ chế Mạng/Web, Tool Pentest & Python
- **Thực hành tay (70% — ~12h):**
  - Ôn TCP/IP, TCP 3-way handshake, DNS, HTTP/HTTPS, TLS, Cookie/Session/JWT, CORS.
  - Cài đặt & chạy thử: **Burp Suite Community**, **Nmap**, **curl**, **Docker**.
  - **Khởi động CTF:** Giải **OverTheWire Bandit** (Level 0 → 20) + 5–8 bài Easy (*General Skills* & *Web Exploitation*) trên **picoCTF**.
  - Ôn **Python** thực chiến: OOP, generator, decorator, `NumPy`/`Pandas`, tránh data leakage trong `scikit-learn`.
- **Dùng DeepTutor (30% — ~5h):**
  - Nạp thư mục workspace này + tài liệu nền trong `05-resources/` vào Knowledge Base `cyber-ai-prep`.
  - Dùng chế độ **Chat + Knowledge Base** để giải thích trực quan luồng 1 HTTP request đi qua DNS → TLS → Server → Cookie/JWT.
  - Bật chế độ **Quiz** cuối tuần: 15 câu trắc nghiệm + 3 câu hỏi tự luận ngắn về HTTP/JWT/Python OOP.
  - Cập nhật phần còn yếu vào `PROGRESS.md` rồi sync lại KB.

### Tuần 2 — Linux Pentest, Quy trình Pentest & ML/DL cốt lõi
- **Thực hành tay (70% — ~12h):**
  - Linux cho Pentest: quyền file (`chmod/chown`, SUID), process, cổng mạng (`ss/netstat`), Bind/Reverse Shell cơ bản.
  - Học 5 bước quy trình Pentest (*Recon → Scanning → Exploitation → Post-Exploitation → Reporting*).
  - Làm 3 phòng Free trên **TryHackMe**: *Network Services*, *Burp Suite: The Basics*, *Intro to Offensive Security*.
  - Code lại 1 notebook Python xử lý **Imbalanced Data** (SMOTE, `class_weight`, so sánh Accuracy vs Precision/Recall/F1/PR-AUC).
- **Dùng DeepTutor (30% — ~5h):**
  - Nhờ DeepTutor hỏi xoáy (**Interview Drill**) các khái niệm ML/DL cốt lõi: Bias–Variance, Overfitting, Loss functions, và lý do **Precision/Recall/PR-AUC** quan trọng hơn Accuracy trong bài toán phát hiện tấn công mạng.
  - Dùng **Deep Solve** khi cần phân tích đầu ra lệnh `nmap` hoặc cấu trúc gói tin khó hiểu.

**Cột mốc cuối Tuần 2:**
- [ ] Bắt & chỉnh sửa được HTTP request bằng Burp Suite Proxy/Repeater.
- [ ] Giải xong Bandit (0–20) + tối thiểu 8 bài picoCTF.
- [ ] Ghi chú đầy đủ vào `01-security-foundations/` và hoàn thành Quiz tuần 1–2 trên DeepTutor ≥ 80%.

---

## Giai đoạn 2 (Tuần 3–5): Thực chiến Web/API Pentest, CTF & Tổng ôn CV / NLP

### Tuần 3 — OWASP Top 10 (Phần 1: Injection & Access Control) + Ôn CV
- **Thực hành tay (70% — ~13h):**
  - Thực hành khai thác + tìm cách vá code cho: **SQL Injection**, **Broken Access Control (IDOR)**, **Path Traversal / LFI**, **OS Command Injection**.
  - Hoàn thành **12–15 labs** trên **PortSwigger Web Security Academy**.
  - Ghi lại ít nhất 2 bài phân tích vào `02-web-pentest-ctf/`.
- **Dùng DeepTutor (30% — ~5h):**
  - Nạp tài liệu **OWASP Top 10** & **OWASP API Top 10** vào `05-resources/` và sync KB.
  - Khi kẹt lab PortSwigger > 25 phút: dùng **Prompt Socratic CTF Tutor** (trong `DEEPTUTOR_SETUP.md`) để DeepTutor gợi ý hướng kiểm tra mà *không lộ lời giải*.
  - Ôn **Computer Vision (CV)** cùng DeepTutor: nhờ nó sinh bộ câu hỏi về CNN, ResNet, ViT, YOLO (IoU, NMS, mAP), Transfer Learning và giải thích lại bằng lời của chính bạn.

### Tuần 4 — OWASP Top 10 (Phần 2: Client-side, Auth, SSRF) + Ôn NLP/LLM
- **Thực hành tay (70% — ~13h):**
  - Thực hành: **XSS** (Reflected/Stored/DOM), **CSRF**, **Authentication & JWT**, **SSRF**, **File Upload**.
  - Hoàn thành thêm **12–15 labs** trên **PortSwigger Academy**.
  - Tự dựng **OWASP Juice Shop** bằng Docker, tìm tối thiểu 8–10 lỗ hổng.
- **Dùng DeepTutor (30% — ~5h):**
  - Dán đoạn code mẫu (Python/JS) có lỗ hổng vào DeepTutor và yêu cầu **tự bạn chỉ ra lỗi + đề xuất cách vá**, sau đó để DeepTutor chấm điểm & phản biện (luyện tư duy AppSec).
  - Ôn **NLP & LLM** cùng DeepTutor: Tokenization, Embeddings, Self-Attention/Transformer, Fine-tuning (BERT/LoRA), RAG pipeline & đánh giá chất lượng RAG.

### Tuần 5 — Tham gia CTF thực tế & Hoàn thiện 3 Write-up GitHub
- **Thực hành tay (75% — ~14h):**
  - Tham gia **1 giải CTF cuối tuần thật** trên `ctftime.org` (hoặc cày **picoCTF / Hack The Box Starting Point Tier 0–1** các mảng Web, Crypto cơ bản, Forensics/Log).
  - Viết hoàn chỉnh **3 bài Write-up** theo mẫu trong `02-web-pentest-ctf/WRITEUP_TEMPLATE.md` và đẩy lên GitHub.
- **Dùng DeepTutor (25% — ~4h):**
  - Dùng DeepTutor **review bài Write-up** (kiểm tra độ rõ ràng, tính chặt chẽ của phần Root Cause & Remediation — sửa lỗi diễn đạt kỹ thuật).
  - Luyện trình bày 1–2 đồ án AI ở trường với DeepTutor đóng vai Technical Lead vặn vẹo các câu hỏi sâu về dữ liệu và kiến trúc.

**Cột mốc cuối Tuần 5:**
- [ ] Đạt **25–30+ labs PortSwigger**.
- [ ] Có trải nghiệm thi ít nhất 1 giải CTF thực tế hoặc profile picoCTF rõ ràng.
- [ ] 3 bài Write-up chỉn chu đã public trên GitHub.

---

## Giai đoạn 3 (Tuần 6–8): Giao thoa AI × Cyber Security & Dự án Đinh

### Tuần 6 — Kiến thức 2 chiều: Security for AI & AI for Security
- **Thực hành tay (65% — ~11h):**
  - Hoàn thành mục **Web LLM Attacks** trên PortSwigger + chơi **Lakera Gandalf** (tối thiểu vượt Level 5–6).
  - Thử chạy 1 notebook demo **Adversarial Attack (FGSM)** trên mô hình ảnh CV đơn giản (PyTorch) để thấy tận mắt cách nhiễu đánh lừa model CV.
  - **Bài tập thưởng cực chất:** Đọc mã nguồn **chính DeepTutor** trên máy bạn (FastAPI + RAG pipeline) để tự vẽ sơ đồ luồng dữ liệu và liệt kê 3–5 bề mặt tấn công (Attack Surface) của một ứng dụng RAG thực tế.
- **Dùng DeepTutor (35% — ~6h):**
  - Nạp PDF **OWASP Top 10 for LLM Applications** + 1–2 paper ngắn về *Adversarial Examples (CV)* và *ML for Intrusion/Phishing Detection* vào `05-resources/` → sync KB.
  - Yêu cầu DeepTutor so sánh các hướng tấn công & phòng thủ giữa CV (`FGSM/PGD`, `Data Poisoning`) và NLP/LLM (`Prompt Injection`, `RAG Poisoning`, `Insecure Output Handling`).

### Tuần 7–8 — Xây dựng Dự án Đinh (Capstone Project) trên GitHub
*(Chi tiết 2 phương án ở `04-ai-security-capstone/CAPSTONE_OPTIONS.md`)*
- **Thực hành tay (75% — ~26–30h / 2 tuần):**
  - **Tuần 7:** Xây dựng hệ thống cốt lõi (Phương án A: *AI Web Attack/Phishing Detector API* hoặc Phương án B: *Vulnerable RAG App + Red-Team Test Suite*) chạy bằng Python/FastAPI + Docker.
  - **Tuần 8:** Thực hiện **kiểm thử tấn công / bypass (Red-Teaming)** lên chính mô hình, bổ sung lớp phòng thủ (Adversarial Training hoặc NLP Guardrails), đo chỉ số định lượng (F1/PR-AUC hoặc Attack Success Rate trước & sau phòng thủ), hoàn thiện `README.md` có sơ đồ kiến trúc.
- **Dùng DeepTutor (25% — ~8–10h / 2 tuần):**
  - Dùng DeepTutor làm **Architecture Reviewer** (đọc thiết kế + kết quả benchmark trong `04-ai-security-capstone/` để chỉ ra lỗ hổng thí nghiệm hoặc cách làm metric thuyết phục hơn).
  - Sinh bộ **20 câu hỏi phỏng vấn xoáy sâu vào chính dự án này** để luyện bảo vệ dự án trước hội đồng phỏng vấn.

**Cột mốc cuối Tuần 8:**
- [ ] 1 repo **AI × Cyber Security** chạy được bằng 1 lệnh `docker compose up`, có bảng kết quả đo lường rõ ràng.

---

## Giai đoạn 4 (Tuần 9–10): Pentest Report, CV & Phỏng vấn Kỹ thuật

### Tuần 9 — Báo cáo Pentest mẫu & Tối ưu CV
- **Thực hành tay (70% — ~12h):**
  - Viết **1 Báo cáo Pentest PDF hoàn chỉnh** từ 4–5 lỗ hổng tìm được trên OWASP Juice Shop / crAPI (có Executive Summary, CVSS, PoC, Code Remediation).
  - Hoàn thiện CV 1–2 trang tập trung 2 cột trụ: **AI (`Python, ML/DL, CV, NLP`)** + **Security (`OWASP Top 10, CTF/Pentest, Burp Suite, Nmap, AI Security`)** + Kinh nghiệm IT.
- **Dùng DeepTutor (30% — ~5h):**
  - Đưa bản nháp Báo cáo Pentest và CV vào workspace, nhờ DeepTutor đối chiếu với yêu cầu JD để rà soát xem còn thiếu từ khóa kỹ thuật hay điểm nào viết chưa đủ thuyết phục.

### Tuần 10 — Tổng ôn & Mock Interview toàn diện
- **Dùng DeepTutor (50% — ~9h):**
  - Chạy **3 phiên Mock Interview** toàn diện với DeepTutor (gắn KB toàn bộ workspace + `PROGRESS.md` để nó đánh thẳng vào các phần bạn từng ghi chú là yếu):
    1. *Phiên 1 (45 phút):* AI Technical (`Python, ML/DL, CV, NLP`, Imbalanced Data, Dự án AI).
    2. *Phiên 2 (45 phút):* Security Technical (Mạng/HTTP, OWASP Top 10, tình huống Pentest chức năng Login/Upload/API, kinh nghiệm CTF).
    3. *Phiên 3 (45 phút):* Giao thoa AI × Security & Bảo vệ Dự án Đinh.
- **Thực hành tay (50% — ~9h):**
  - Ôn lại ngay các lab PortSwigger hoặc khái niệm AI bạn trả lời còn ngập ngừng trong các buổi Mock Interview.
  - Chuẩn bị sẵn 3 câu hỏi thông minh để hỏi ngược nhà tuyển dụng FPT Software.

**Cột mốc cuối Tuần 10 — Sẵn sàng nộp CV:**
- [ ] CV hoàn chỉnh + Link GitHub (Dự án AI × Security + 3 Write-ups + 1 Pentest Report mẫu).
- [ ] Trả lời trôi chảy 3 phiên Mock Interview không cần tra tài liệu.
