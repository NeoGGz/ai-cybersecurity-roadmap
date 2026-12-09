# Bài 11 (Tuần 7–8): AI for Security & Bản thiết kế Kỹ thuật Dự án Đinh (Capstone Blueprint)

> **Mục tiêu bài học:** Biến toàn bộ kiến thức 6 tuần qua thành **1 sản phẩm hoàn chỉnh trên GitHub** kết hợp trọn vẹn `Python + ML/DL/NLP + Web/API Security + Red-Teaming`.

---

## 1. Tổng quan "AI for Security" — AI giải quyết bài toán nào cho Cyber Security?

Khi nhà tuyển dụng hỏi *"Em thấy AI/ML ứng dụng thực tế vào Cyber Security ở những bài toán nào và hạn chế ra sao?"*, hãy nắm 4 ứng dụng điển hình + 3 thách thức thật:

### 4 Ứng dụng thực tế phổ biến nhất
1. **Phát hiện Phishing Email & Malicious URL (NLP + Tabular + CV):** Trích xuất đặc trưng URL (độ dài, entropy, subdomain giả mạo, ký tự lạ), nội dung email (BERT/LLM) và ảnh chụp trang web (CV visual similarity).
2. **Phát hiện tấn công Web/API & Bất thường Log (NLP / Anomaly Detection):** Phát hiện payload SQLi/XSS/Command Injection có biến thể khó viết Regex WAF, hoặc dùng Isolation Forest / Autoencoder phát hiện hành vi gọi API bất thường (scraping, BOLA/IDOR, credential stuffing).
3. **Phân loại Malware & Threat Intelligence (ML/DL + LLM):** Phân loại mã độc tĩnh/động; dùng LLM tóm tắt báo cáo CVE, sinh quy tắc Sigma/Semgrep, hỗ trợ phân loại cảnh báo SOC (Alert Triage) giảm tải cho người vận hành.
4. **Hỗ trợ Secure Code Review (LLM + SAST):** Kết hợp công cụ SAST (như Semgrep) với LLM để lọc bớt cảnh báo giả (False Positive) và đề xuất bản vá cho Pull Request.

### 3 Thách thức thực tế của AI trong Security (Trả lời được ý này chứng tỏ tư duy kỹ sư thật!)
1. **False Positive cực kỳ đắt đỏ:** Chặn nhầm 0.5% giao dịch khách hàng thật trên WAF là thảm họa kinh doanh; báo động giả liên tục khiến đội SOC bỏ qua cảnh báo thật.
2. **Đối thủ chủ động thích nghi (Adversarial Evasion):** Kẻ tấn công luôn biến đổi payload (obfuscation, encoding, thêm bình luận rác) để qua mặt mô hình AI.
3. **Concept Drift & Latency:** Kiểu tấn công mới xuất hiện liên tục khiến model cũ nhanh lỗi thời; ngoài ra hệ thống inline (như WAF/Guardrail) đòi hỏi **độ trễ rất thấp** (thường < 20–50ms), không thể dùng LLM quá nặng cho mọi request!

---

## 2. Bản Thiết kế Chi tiết cho Dự án Đinh (Tuần 7–8)

Hãy chọn **1 trong 2 phương án** dưới đây và triển khai thật trong một repo GitHub riêng (hoặc thư mục con trong `04-ai-security-capstone/`).

---

### PHƯƠNG ÁN A: AI Web Attack Detector API + Adversarial Bypass & Hardening
*(Lựa chọn mạnh nhất nếu bạn muốn thể hiện sâu `Python, ML/DL, NLP, Imbalanced Data, FastAPI, Docker, Web Pentest`)*

#### Cấu trúc thư mục dự án gợi ý
```text
ai-web-attack-detector/
├── data/                    # Dataset mẫu (HTTP SQLi/XSS/Normal payload hoặc Phishing URL)
├── src/
│   ├── preprocess.py        # Chuẩn hóa URL-decode, lowercase (bản v2 chống bypass)
│   ├── train_baseline.py    # TF-IDF (char n-gram 3..5) + LogisticRegression/LightGBM
│   ├── train_dl.py          # DistilBERT hoặc Char-CNN (PyTorch) so sánh với baseline
│   ├── api.py               # FastAPI endpoint POST /inspect trả về xác suất + latency
│   └── redteam_bypass.py    # Script tạo payload biến thể (encoding, /**/, case, padding)
├── eval/
│   └── benchmark.py         # Đo Precision, Recall, F1, PR-AUC, Latency & Bypass Rate
├── Dockerfile
├── docker-compose.yml
└── README.md
```

#### Lộ trình thực hiện trong 2 tuần
- **Tuần 7 (Xây lõi ML/DL + API):**
  1. Lấy dataset công khai (vd: *CSIC 2010 HTTP Dataset*, *SQLi/XSS payload datasets* trên Kaggle/GitHub, hoặc *Phishing URLs*). Kiểm tra kỹ tỷ lệ mất cân bằng và tránh Data Leakage!
  2. Train **Baseline** (`Char-level TF-IDF + LogisticRegression/LightGBM` với `class_weight="balanced"`) và **Mô hình Deep Learning** (`Char-CNN` hoặc `DistilBERT`), ghi lại bảng so sánh **Precision / Recall / F1 / PR-AUC / Latency (ms)**.
  3. Bọc mô hình tốt nhất vào **FastAPI** (`POST /api/v1/analyze`) và đóng gói chạy bằng `docker compose up`.
- **Tuần 8 (Red-Teaming Bypass + Hardening):**
  1. Đóng vai Pentester viết `redteam_bypass.py`: biến đổi 100 payload SQLi/XSS bằng kỹ thuật thực chiến (URL encoding `%27`, double encoding `%2527`, chèn comment SQL `UN/**/ION SE/**/LECT`, trộn hoa thường `UnIoN`, chèn chuỗi text sạch dài để làm loãng xác suất).
  2. Đo **Bypass Rate** (bao nhiêu % payload biến thể qua mặt được mô hình v1?).
  3. **Nâng cấp v2 (Hardening):** Thêm tầng **Canonicalization / Recursive URL Decoding** trước khi đưa vào mô hình + **Adversarial Training** (bổ sung tập mẫu biến thể vào tập Train, giữ tập Test biến thể tách biệt để đánh giá công bằng!).
  4. Đo lại **Bypass Rate v1 vs v2** và trình bày bảng kết quả rõ ràng trong `README.md`!

---

### PHƯƠNG ÁN B: Vulnerable RAG Web App + Automated AI Red-Teaming & Guardrails
*(Lựa chọn bắt trend nhất nếu bạn muốn nhấn mạnh `NLP/LLM, RAG, AppSec, OWASP LLM Top 10`)*

#### Cấu trúc thư mục dự án gợi ý
```text
llm-rag-redteam-guardrails/
├── app/
│   ├── rag_service.py       # Pipeline RAG (FAISS/Chroma + LLM) có chế độ vulnerable vs hardened
│   ├── guardrails.py        # NLP classifier phát hiện Prompt Injection + Output sanitizer
│   └── main.py              # FastAPI backend + giao diện chat đơn giản
├── sample_docs/             # Tài liệu public + tài liệu mật (role=admin) + tài liệu chứa bẫy Indirect PI
├── redteam/
│   ├── payloads.json        # 30–50 kịch bản tấn công (Direct PI, Indirect PI, RBAC leak, XSS)
│   └── run_redteam.py       # Chạy tấn công tự động & tính Attack Success Rate (ASR)
├── Dockerfile
├── docker-compose.yml
└── README.md
```

#### Lộ trình thực hiện trong 2 tuần
- **Tuần 7 (Dựng ứng dụng RAG có lỗi có chủ đích):**
  1. Dựng ứng dụng RAG (FastAPI + FAISS + OpenAI/Gemini/Ollama) có 2 vai trò người dùng (`employee` và `admin`).
  2. Cài sẵn chế độ `MODE=vulnerable` chứa đúng 3 lỗ hổng: (a) Không lọc metadata quyền theo role ở Vector DB, (b) Nhận tài liệu bên ngoài gây Indirect Prompt Injection, (c) Trả thẳng Markdown/HTML từ LLM mà không sanitize (gây XSS).
- **Tuần 8 (Viết Red-Team Suite + Phòng thủ Defense-in-Depth):**
  1. Viết `run_redteam.py` bắn tự động 30–50 test cases và tính **ASR (Attack Success Rate)** trên `MODE=vulnerable`.
  2. Xây dựng chế độ `MODE=hardened`:
     - **Tầng 1 (Input Guardrail):** Dùng mô hình NLP nhỏ (hoặc DeBERTa prompt-injection classifier / heuristic kết hợp) chấm điểm input.
     - **Tầng 2 (RBAC Vector Filtering):** Bắt buộc lọc `doc.role <= current_user.role` ngay trong truy vấn Vector DB (không giao việc phân quyền cho LLM!).
     - **Tầng 3 (Output Sanitization):** Escape/sanitize HTML đầu ra và lọc pattern bí mật (API key/PII).
  3. Chạy lại `run_redteam.py`, lập bảng so sánh **ASR & Latency** giữa `vulnerable` vs `hardened` trong `README.md`!

---

## 3. Dùng DeepTutor tăng chất lượng Dự án Đinh

Sau khi hoàn thành bản v1 ở cuối Tuần 7, đưa `README.md` và bảng metric vào workspace rồi hỏi DeepTutor:
> *"Hãy đóng vai Senior AI Security Engineer review thiết kế và kết quả benchmark của dự án tôi trong `04-ai-security-capstone/`. Chỉ ra 3 lỗ hổng thí nghiệm (vd: data leakage, thiếu baseline, hoặc kịch bản bypass chưa đủ thực tế) và đặt cho tôi 10 câu hỏi phỏng vấn xoáy sâu vào dự án này."*
