# 04 — Giai đoạn Giao thoa AI × Cyber Security & Dự án Đinh (Tuần 6–8)

Đây là phần tạo ra **lợi thế cạnh tranh khác biệt nhất** cho CV của bạn khi ứng tuyển vị trí AI / Cyber Security.

---

## 1. Kiến thức bắt buộc nắm ở Tuần 6
- **OWASP Top 10 for LLM Applications:**
  - Prompt Injection (Direct & Indirect)
  - Sensitive Information Disclosure (rò rỉ system prompt, PII, tài liệu RAG trái phân quyền)
  - Insecure Output Handling (LLM sinh HTML/JS gây XSS hoặc câu lệnh gây SQLi/Command Injection)
  - Excessive Agency (AI Agent gọi tool/API nguy hiểm không có kiểm soát quyền)
- **Adversarial Machine Learning (cho CV & ML cổ điển):**
  - Evasion Attack (FGSM/PGD trên ảnh CV, hoặc obfuscation/encoding payload để lừa model phân loại Web attack)
  - Data Poisoning & Backdoor Attack
  - Phòng thủ cơ bản: Adversarial Training, Input Sanitization, Ensemble/Defense-in-Depth.

---

## 2. Chọn 1 trong 2 Phương án Dự án Đinh (Tuần 7–8)

### Phương án A — AI Web Attack & Phishing Detector + Adversarial Bypass Testing
- **Phù hợp nếu:** Bạn muốn nhấn mạnh `Python + ML/DL/NLP + Imbalanced Data + Web Pentest`.
- **Kiến trúc đề xuất:**
  1. Thu thập dataset công khai về payload SQLi/XSS/Normal HTTP requests hoặc Phishing URLs.
  2. Huấn luyện & so sánh 2 mô hình (ví dụ: `TF-IDF + LightGBM/Logistic Regression` làm baseline vs `DistilBERT / Character-level CNN` làm Deep Learning). Đánh giá bằng Precision, Recall, F1, PR-AUC và latency.
  3. Đóng gói thành REST API kiểm tra request bằng **FastAPI + Docker**.
  4. **Phần Red-Team / Pentest (ăn điểm tuyệt đối):** Viết script tạo biến thể bypass (URL encoding, double encoding, SQL comment `/**/`, case mutation) để kiểm thử xem model bị lừa bao nhiêu % → thực hiện Adversarial Training / normalization để vá và đo lại kết quả.

### Phương án B — Vulnerable LLM / RAG App + Automated Red-Teaming & Guardrails
- **Phù hợp nếu:** Bạn muốn nhấn mạnh `Python + NLP/LLM + RAG + Web/AI Red Teaming`.
- **Kiến trúc đề xuất:**
  1. Xây 1 ứng dụng web hỏi đáp tài liệu (RAG + FastAPI + Docker) cố tình chứa 3 lỗ hổng kinh điển: *Direct/Indirect Prompt Injection*, *Rò rỉ tài liệu nội bộ không đúng quyền (RBAC bypass trong RAG)*, và *Insecure Output Handling (XSS)*.
  2. Xây bộ **Automated Red-Team Test Suite** bằng Python với 30–50 test cases tấn công, tính chỉ số **ASR (Attack Success Rate)**.
  3. Bổ sung lớp phòng thủ (**Defense-in-Depth**): NLP Guardrail classifier phát hiện prompt injection + Metadata filtering theo quyền người dùng ở tầng Vector DB + Output escaping.
  4. So sánh bảng **ASR trước và sau phòng thủ** cùng độ trễ (latency overhead).

---

## 3. Tiêu chuẩn Repo GitHub trước khi đưa vào CV
- [ ] Chạy được nhanh bằng `docker compose up` hoặc hướng dẫn rõ ràng trong 3 bước.
- [ ] `README.md` có sơ đồ kiến trúc, bảng kết quả định lượng (trước vs sau phòng thủ), ảnh chụp demo.
- [ ] Có mục **Limitations & Future Work** thể hiện tư duy kỹ sư thực tế (không thần thánh hóa AI).
