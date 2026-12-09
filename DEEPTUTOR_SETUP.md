# Hướng dẫn Tích hợp Workspace này với DeepTutor

Tài liệu này giúp bạn biến thư mục `study hacker mu trang` thành **Knowledge Base (Workbase)** sống để DeepTutor đồng hành đúng theo lộ trình 10 tuần.

---

## 1. Cách nạp Workspace vào DeepTutor

### Cách A — Qua giao diện Web Workspace UI
1. Mở DeepTutor → chọn biểu tượng **Folder / Resources** (góc trên bên trái) → **Knowledge Center** → **New knowledge base**.
2. Đặt tên Knowledge Base: `cyber-ai-prep`.
3. Kéo thả các file Markdown trong thư mục này (`ROADMAP.md`, `PROGRESS.md`, và các ghi chú trong `01` → `04`) cùng các tài liệu PDF/MD bạn tải về trong `05-resources/`.
4. Khi vào **Chat / Quiz / Deep Solve**, bấm dấu **`+` → Knowledge → chọn `cyber-ai-prep`** để mọi câu trả lời đều bám sát lộ trình và ghi chú của bạn.

### Cách B — Qua DeepTutor CLI (khuyên dùng để đồng bộ nhanh hàng tuần)
Chạy từ thư mục `study hacker mu trang`:

```bash
# Tạo Knowledge Base từ toàn bộ thư mục học tập
deeptutor kb create cyber-ai-prep --docs-dir "."

# Kiểm tra danh sách nguồn đã nạp
deeptutor kb list-sources cyber-ai-prep

# Mỗi cuối tuần sau khi cập nhật notes & PROGRESS.md, chạy sync lại
deeptutor kb sync cyber-ai-prep
```

> **Mẹo chia Knowledge Base khi tài liệu nhiều lên (từ Tuần 4+):**
> Nếu `05-resources/` có nhiều PDF nặng, hãy tách thành 2 KB cho RAG truy xuất chính xác hơn:
> - `kb-my-workspace`: chứa `ROADMAP.md`, `PROGRESS.md`, ghi chú cá nhân và write-ups (sync mỗi tuần).
> - `kb-references`: chứa PDF/tài liệu chuẩn OWASP, paper CV/NLP/AI Security trong `05-resources/` (chỉ cần sync khi thêm tài liệu mới).

---

## 2. Quy trình học hàng tuần với DeepTutor (Workflow 3 bước)

1. **Đầu tuần (15 phút):** Mở Chat gắn KB `cyber-ai-prep`, hỏi DeepTutor: *"Đọc `ROADMAP.md` và `PROGRESS.md`, tóm tắt mục tiêu tuần này và nhắc lại 3 điểm yếu tuần trước tôi cần ôn kèm."*
2. **Trong tuần (70% thực hành tay / 30% DeepTutor):**
   - Thực hành lab trên PortSwigger / picoCTF / Docker / Python trước.
   - Chỉ dùng DeepTutor để giải thích sâu khái niệm khó, gợi ý khi bí CTF > 25 phút, hoặc review code/write-up.
3. **Cuối tuần (45 phút):**
   - Chạy **Quiz 10–15 câu** trên DeepTutor dựa trên ghi chú tuần đó.
   - Ghi lại các câu sai/chưa chắc vào mục *"Điểm yếu cần ôn lại"* trong `PROGRESS.md`, rồi chạy `deeptutor kb sync`.

---

## 3. Bộ 5 Prompt Chuẩn để dùng trong DeepTutor

### Prompt 1 — Gia sư CTF / Lab theo kiểu Socratic (KHÔNG spoil đáp án)
```text
Hãy đóng vai gia sư Cyber Security theo phương pháp Socratic. Tôi đang giải lab/CTF sau:
- Nền tảng & Tên bài: [VD: PortSwigger - SQLi UNION attack]
- Những gì tôi đã thử: [liệt kê ngắn]
- Quan sát được từ Burp Suite / kết quả: [mô tả]

QUY TẮC BẮT BUỘC:
1. KHÔNG đưa payload hoàn chỉnh hoặc đáp án cuối cùng.
2. Chỉ đưa ra 1 gợi ý nhỏ về hướng tư duy hoặc 1 câu hỏi dẫn dắt để tôi tự kiểm chứng bước tiếp theo.
3. Giải thích ngắn gọn "tại sao nên kiểm tra hướng đó" dưới góc nhìn cơ chế HTTP/Backend.
```

### Prompt 2 — Luyện tư duy AppSec (Tìm lỗi & Vá lỗi trong code)
```text
Đưa cho tôi một đoạn code ngắn (20–40 dòng bằng Python/FastAPI hoặc Node.js) có chứa MỘT lỗ hổng thuộc chủ đề tôi đang học trong ROADMAP.md (chưa tiết lộ tên lỗ hổng).
Chờ tôi phân tích: (1) Lỗ hổng nằm ở dòng nào, (2) Kẻ tấn công khai thác ra sao, (3) Cách viết lại code an toàn.
Sau khi tôi trả lời, hãy chấm điểm trên thang 10 và chỉ ra edge case tôi bỏ sót.
```

### Prompt 3 — Ôn phỏng vấn AI gắn với bối cảnh Cyber Security
```text
Dựa trên file 03-ai-interview-prep/AI_CHECKLIST.md và PROGRESS.md, hãy hỏi tôi lần lượt từng câu hỏi phỏng vấn kỹ thuật (tổng 5 câu) về [Python / ML / CV / NLP].
Ưu tiên các câu có liên hệ thực tế với bài toán Cyber Security (ví dụ: dữ liệu mất cân bằng, false positive, adversarial attack, bảo mật RAG).
Chờ tôi trả lời từng câu rồi mới nhận xét ngắn gọn và hỏi câu tiếp theo.
```

### Prompt 4 — Review Write-up CTF / Báo cáo Pentest
```text
Hãy đóng vai Senior Security Engineer review bài write-up trong thư mục 02-web-pentest-ctf/ dưới đây.
Đánh giá theo 4 tiêu chí:
1. Mô tả Root Cause (nguyên nhân gốc rễ trong logic/code) đã đủ sâu chưa?
2. Các bước tái hiện (PoC) có rõ ràng để người khác làm theo được không?
3. Đánh giá tác động (Impact) có thực tế không?
4. Đề xuất vá lỗi (Remediation) đã an toàn tuyệt đối chưa hay vẫn có cách bypass?
```

### Prompt 5 — Mock Interview toàn diện cho JD FPT Software (Tuần 10)
```text
Hãy đóng vai Technical Interviewer của FPT Software phỏng vấn vị trí Fresher/Junior AI & Cyber Security (yêu cầu: Python, ML/DL, CV, NLP và Kiến thức bảo mật, CTF/Pentest).
Dựa trên ROADMAP.md, PROGRESS.md và dự án trong 04-ai-security-capstone/, hãy thực hiện buổi phỏng vấn 45 phút:
- Hỏi từng câu một, có câu hỏi follow-up xoáy sâu vào chỗ tôi trả lời chưa chắc.
- Đan xen: 40% Security/Pentest, 35% AI (ML/DL/CV/NLP), 25% Giao thoa AI x Security & dự án cá nhân.
- Cuối buổi chấm điểm từng mảng (thang 10) và liệt kê 5 lỗ hổng kiến thức cần ôn gấp.
```
