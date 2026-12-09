# 03 — Checklist Tổng ôn AI cho JD AI / Cyber Security

Tài liệu này giúp bạn và DeepTutor rà soát toàn bộ vế **AI (`Python, ML/DL, CV, NLP`)** đúng trọng tâm phỏng vấn kỹ thuật, có liên kết với bài toán Cyber Security.

---

## 1. Python chuẩn Kỹ sư AI & Security
- [ ] OOP (Class, Inheritance, `@staticmethod`, `@classmethod`, Dunder methods).
- [ ] Mutable vs Immutable, Shallow copy vs Deep copy, Generator (`yield`), Decorator.
- [ ] Xử lý dữ liệu với `NumPy`, `Pandas`; gọi HTTP API bằng `requests`/`httpx`; xây API nhanh bằng `FastAPI`.
- [ ] Viết script tự động hóa (đọc log, parse JSON/regex, đa luồng cơ bản với `concurrent.futures`).

## 2. Machine Learning & Deep Learning cốt lõi
- [ ] Bias–Variance Tradeoff, Overfitting/Underfitting và cách khắc phục (L1/L2, Dropout, BatchNorm, Early Stopping, Data Augmentation).
- [ ] Gradient Descent, SGD, Adam; Vanishing/Exploding Gradient; Activation functions (ReLU, GELU, Sigmoid, Softmax).
- [ ] **CỰC QUAN TRỌNG VỚI SECURITY — Imbalanced Data & Metrics:**
  - Tại sao trong phát hiện tấn công mạng (tỷ lệ tấn công < 1%), **Accuracy 99% vẫn vô nghĩa**?
  - Phân biệt **Precision** (giảm False Positive / giảm báo động giả cho SOC) vs **Recall** (giảm False Negative / không bỏ sót tấn công thật), **F1-Score**, **ROC-AUC** vs **PR-AUC**.
  - Cách xử lý: `class_weight`, Oversampling (SMOTE), Undersampling, điều chỉnh Classification Threshold theo chi phí nghiệp vụ.

## 3. Computer Vision (CV)
- [ ] Phép tích chập (Convolution), Padding, Stride, Pooling, Receptive Field.
- [ ] Kiến trúc nền tảng: **ResNet** (vì sao Skip Connection giải quyết suy giảm gradient?), **Vision Transformer (ViT)**.
- [ ] Bài toán phổ biến: Classification, Object Detection (**YOLO**, Anchor-free, **IoU**, **NMS**, **mAP**), Segmentation.
- [ ] **Góc nhìn Security cho CV:** **Adversarial Examples** (FGSM, PGD — nhiễu nhỏ khiến model nhận nhầm đối tượng), Data Poisoning / Backdoor Trigger, ứng dụng CV phát hiện trang web Phishing giả mạo giao diện.

## 4. Natural Language Processing (NLP) & LLM
- [ ] Tiền xử lý & Tokenization (BPE, WordPiece), TF-IDF vs Word Embeddings vs Contextual Embeddings.
- [ ] Kiến trúc **Transformer**: Self-Attention (`Q, K, V`, công thức chia $\sqrt{d_k}$), Positional Encoding, Encoder-only (BERT) vs Decoder-only (GPT/Llama).
- [ ] Fine-tuning hiệu quả (LoRA / PEFT) và kiến trúc **RAG** (Chunking, Embedding, Vector DB, Hybrid Search, Reranking).
- [ ] **Góc nhìn Security cho NLP/LLM:** Dùng NLP phân loại email Phishing / URL độc hại / payload SQLi-XSS; rủi ro **OWASP Top 10 for LLM** (Prompt Injection, RAG Data Leakage, Insecure Output Handling).

## 5. Chuẩn bị trình bày Đồ án AI đã làm ở trường
Ghi tóm tắt 1–2 dự án CV/NLP bạn từng làm vào đây theo khung **STAR kỹ thuật**:
- **Bài toán & Dữ liệu:** (Số lượng mẫu, mất cân bằng ra sao, tiền xử lý gì?)
- **Mô hình & Lý do chọn:** (Tại sao chọn mô hình này thay vì mô hình khác?)
- **Kết quả & Tối ưu:** (Metric trước và sau khi cải thiện?)
- **Nếu đưa ra sản xuất (Production) thì có rủi ro bảo mật nào?**
