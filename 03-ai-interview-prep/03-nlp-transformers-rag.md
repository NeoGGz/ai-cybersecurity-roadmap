# Bài 9 (Tuần 4–5): Tổng ôn NLP, Transformer, LLM & Kiến trúc RAG

> **Mục tiêu bài học:** Làm chủ nền tảng **NLP & LLM** — đây là mảng giao thoa mạnh nhất với Cyber Security năm 2026 (vừa dùng để phát hiện phishing/payload/log, vừa là mục tiêu của AI Red Teaming & Guardrails).

---

## 1. Từ Văn bản thô đến Vector (Tokenization & Embeddings)

- **Subword Tokenization (BPE, WordPiece, SentencePiece):** Thay vì tách theo từng từ (từ điển quá lớn, gặp từ mới bị `<UNK>`) hay từng ký tự (chuỗi quá dài), mô hình hiện đại tách từ thành các mảnh phổ biến (subwords).
  - *Mẹo giao thoa Security:* Trong bài toán phát hiện **SQLi / XSS / URL Phishing**, **Character-level n-grams** (`char_wb` trong TF-IDF) hoặc byte-level BPE thường hiệu quả hơn word-level vì payload tấn công chứa rất nhiều ký hiệu đặc biệt (`'`, `--`, `%20`, `../`, `<script>`).
- **Static Embeddings (Word2Vec, GloVe) vs Contextual Embeddings (BERT, GPT):**
  - Static: Từ *"bank"* luôn có 1 vector duy nhất dù là "ngân hàng" hay "bờ sông".
  - Contextual: Vector của mỗi token thay đổi linh hoạt theo toàn bộ ngữ cảnh xung quanh nhờ cơ chế **Self-Attention**.

---

## 2. Kiến trúc Transformer & Self-Attention (Câu hỏi cốt lõi của NLP!)

### Công thức Scaled Dot-Product Attention
$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$$

- **Ý nghĩa trực giác của $Q, K, V$:**
  - **Query ($Q$):** Token hiện tại đang "tìm kiếm thông tin gì"?
  - **Key ($K$):** Các token khác trong câu "chứa thông tin về chủ đề gì"?
  - **Value ($V$):** Nội dung thực sự được trích xuất ra từ các token đó (có trọng số bằng điểm tương đồng $\text{softmax}(QK^T / \sqrt{d_k})$).
- **Câu hỏi phỏng vấn kinh điển: Tại sao phải chia cho $\sqrt{d_k}$?**
  - Khi số chiều $d_k$ lớn, tích vô hướng $QK^T$ có phương sai lớn (giá trị rất dương hoặc rất âm) → đưa qua hàm `softmax` sẽ bị **bão hòa** (đầu ra gần như one-hot `[1, 0, 0...]`), khiến **gradient gần bằng 0 (vanishing gradient)** không học được! Chia cho $\sqrt{d_k}$ giữ phương sai ổn định bằng $1$.
- **Multi-Head Attention:** Chạy song song nhiều đầu Attention trên các không gian chiếu khác nhau để cùng lúc học nhiều loại quan hệ (ngữ pháp, đại từ chỉ ai, ngữ nghĩa...).
- **Positional Encoding (Sinusoidal / RoPE):** Vì Attention xử lý song song toàn bộ câu nên không tự biết thứ tự từ → cần tiêm thông tin vị trí vào token.

### Phân biệt 3 họ kiến trúc Transformer
1. **Encoder-only (BERT, RoBERTa, DeBERTa):** Attention 2 chiều (bidirectional) → cực mạnh cho **Phân loại văn bản (Phishing/SQLi/Guardrail), NER, Embedding cho RAG**.
2. **Decoder-only (GPT, Claude, Llama, Qwen):** Causal/Masked Attention (chỉ nhìn các token phía trước để sinh token tiếp theo) → chuẩn cho **LLM sinh văn bản & AI Agent**.
3. **Encoder-Decoder (T5, BART):** Mạnh cho dịch máy, tóm tắt văn bản.

---

## 3. Fine-tuning Hiệu quả (LoRA / PEFT) & Hallucination

- **LoRA (Low-Rank Adaptation):** Thay vì cập nhật toàn bộ hàng tỷ tham số trọng số $W \in \mathbb{R}^{d \times k}$, đóng băng $W$ và chỉ huấn luyện 2 ma trận hạng thấp $A \in \mathbb{R}^{r \times k}, B \in \mathbb{R}^{d \times r}$ ($r \ll \min(d, k)$) sao cho $\Delta W = BA$. Giảm mạnh VRAM và thời gian train.
- **QLoRA:** Lượng tử hóa (quantize) mô hình gốc xuống 4-bit (NF4) + gắn adapter LoRA để fine-tune LLM lớn trên 1 GPU đơn.
- **Hallucination (Ảo giác):** Mô hình tự bịa thông tin nghe rất thuyết phục. *Cách giảm:* dùng **RAG** (neo câu trả lời vào nguồn thật), hạ `temperature`, ép trả lời kèm trích dẫn, hoặc dùng bước kiểm chứng (LLM-as-a-Judge / Verifier).

---

## 4. Kiến trúc RAG (Retrieval-Augmented Generation) — Trọng tâm của cả AI & AI Security

### Luồng hoạt động chuẩn của RAG hiện đại
1. **Ingestion (Nạp dữ liệu):** Parse PDF/MD → **Chunking** (chia đoạn có overlap, giữ cấu trúc heading) → Tính **Embedding** → Lưu vào Vector Database (FAISS, Qdrant, Chroma...).
2. **Retrieval (Truy xuất):**
   - **Hybrid Search:** Kết hợp **Dense Retrieval** (Vector Cosine Similarity — hiểu ngữ nghĩa) + **Sparse Retrieval** (**BM25** — khớp chính xác từ khóa như mã `CVE-2025-xxxx`, tên hàm, lỗi HTTP).
   - **Reranking:** Dùng mô hình Cross-Encoder (vd BGE-Reranker) chấm điểm lại Top-20 đoạn văn để chọn ra Top-5 chuẩn xác nhất đưa vào prompt.
3. **Generation & Evaluation:** Đưa ngữ cảnh vào LLM sinh câu trả lời. Đánh giá chất lượng RAG bằng 3 chỉ số cốt lõi (**RAG Triad / RAGAS**):
   - *Context Relevance* (đoạn truy xuất có liên quan không?)
   - *Faithfulness / Groundedness* (câu trả lời có bám sát ngữ cảnh, không bịa không?)
   - *Answer Relevance* (có trả lời đúng câu hỏi người dùng không?).

> **Cầu nối sang Tuần 6 (Security cho RAG):** Nếu hệ thống RAG nạp chung tài liệu của cả Nhân viên và Giám đốc vào 1 Vector DB mà **không kiểm tra quyền (Metadata Filtering theo RBAC) trước khi truy xuất**, kẻ tấn công chỉ cần hỏi khéo là đọc được tài liệu mật! Ngoài ra, nếu tài liệu nạp vào chứa lệnh ẩn, nó sẽ kích hoạt **Indirect Prompt Injection**!

---

## 5. Khung Chuẩn bị Trình bày Đồ án AI ở trường (Tuần 5)

Chọn 1–2 đồ án CV/NLP bạn đã làm và viết nháp 5 gạch đầu dòng vào ghi chú cá nhân:
1. **Bài toán:** Giải quyết vấn đề gì? Đầu vào / đầu ra là gì?
2. **Dữ liệu:** Nguồn, kích thước, vấn đề dữ liệu (nhiễu, mất cân bằng) và cách bạn xử lý.
3. **Baseline → Cải tiến:** Bạn bắt đầu từ baseline nào, nâng cấp gì (mô hình, augmentation, loss, hyperparams) và con số cải thiện cụ thể ra sao?
4. **Điểm khó nhất gặp phải & Cách giải quyết:** (Nhà tuyển dụng rất thích hỏi phần này để biết bạn có thật sự tự code không!).
5. **Tư duy mở rộng sang Security:** Nếu triển khai hệ thống này ra thực tế, nó có thể bị tấn công theo kiểu nào và bạn sẽ bảo vệ ra sao?
