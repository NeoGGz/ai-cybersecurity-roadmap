# Bài 8 (Tuần 3): Tổng ôn Computer Vision (CV) Chuẩn Phỏng vấn Kỹ thuật

> **Mục tiêu bài học:** Hệ thống hóa nhanh các kiến trúc và khái niệm Computer Vision cốt lõi trong JD (`CV`) để trả lời mạch lạc mọi câu hỏi kỹ thuật, kèm góc nhìn bảo mật cho mô hình thị giác máy tính.

---

## 1. CNN (Convolutional Neural Network) — Nền tảng bắt buộc

### Các phép toán cốt lõi
- **Convolution (Tích chập):** Trượt bộ lọc (kernel, vd $3\times 3$) qua ảnh để trích xuất đặc trưng cục bộ (tầng nông học cạnh/góc, tầng sâu học bộ phận/đối tượng).
  - Công thức kích thước đầu ra:
    $$O = \left\lfloor \frac{W - K + 2P}{S} \right\rfloor + 1$$
    *(với $W$: kích thước ảnh đầu vào, $K$: kernel size, $P$: padding, $S$: stride)*.
- **1×1 Convolution:** Dùng để tăng/giảm số kênh (channel dimension) cực hiệu quả về mặt tính toán (bottleneck trong ResNet/MobileNet) mà không thay đổi kích thước không gian $(H, W)$.
- **Pooling (MaxPool / AveragePool):** Giảm chiều không gian, tăng tính bất biến với dịch chuyển nhỏ (translation invariance) và mở rộng **Receptive Field** (vùng ảnh gốc mà 1 neuron ở tầng sâu "nhìn thấy").
- **Batch Normalization:** Chuẩn hóa phân phối đầu vào của từng tầng theo mini-batch → giúp huấn luyện ổn định hơn, dùng learning rate cao hơn và có tác dụng regularization nhẹ. *(Lưu ý: ở lúc Inference/Test, BatchNorm dùng `running_mean` và `running_var` tích lũy từ lúc train, không tính theo batch hiện tại → luôn nhớ gọi `model.eval()`!).*

---

## 2. Các Kiến trúc CV Tiêu biểu hay bị hỏi Phỏng vấn

### 2.1. ResNet & Skip Connection (Residual Block)
- **Vấn đề:** Khi mạng CNN quá sâu (50–100+ tầng), xảy ra hiện tượng **Degradation** & **Vanishing Gradient** (mạng sâu hơn lại cho lỗi train cao hơn mạng nông).
- **Giải pháp:** Học phần dư $F(x)$ thay vì ánh xạ trực tiếp $H(x)$, cộng đường tắt (**Skip Connection**): $y = F(x) + x$.
- **Tại sao hiệu quả?** Khi lan truyền ngược (backpropagation), đạo hàm $\frac{\partial y}{\partial x} = \frac{\partial F(x)}{\partial x} + 1$ luôn có số hạng `+ 1` làm "đường cao tốc" đưa gradient truyền thẳng về các tầng đầu mà không bị triệt tiêu!

### 2.2. Vision Transformer (ViT)
- Chia ảnh thành các mảnh vuông nhỏ cố định (**Patches**, vd $16\times 16$), trải phẳng thành vector, cộng thêm **Positional Embedding** rồi đưa qua Transformer Encoder như một chuỗi token trong NLP.
- **So sánh nhanh CNN vs ViT:**
  - **CNN:** Có **inductive bias** mạnh về tính cục bộ (locality) và bất biến dịch chuyển → học tốt ngay cả khi **dữ liệu ít/trung bình**, tốc độ suy luận nhanh trên thiết bị biên (Edge).
  - **ViT:** Bắt quan hệ toàn cục (global context) ngay từ tầng đầu nhờ Self-Attention → vượt trội khi **dữ liệu rất lớn / pretrain lớn**, nhưng dễ overfit nếu train từ đầu trên dataset nhỏ.

---

## 3. Các Bài toán CV Thực tế & Metrics đánh giá

| Bài toán | Mô tả ngắn | Kiến trúc phổ biến | Metrics chính |
| :--- | :--- | :--- | :--- |
| **Image Classification** | Phân loại toàn bộ ảnh thuộc lớp nào | ResNet, ConvNeXt, EfficientNet, ViT | Accuracy, Top-5 Acc, F1-Score |
| **Object Detection** | Xác định vị trí (Bounding Box) + Nhãn nhiều đối tượng | **Two-stage:** Faster R-CNN (chính xác cao).<br>**One-stage:** **YOLO (v8/v11)**, RT-DETR (realtime nhanh). | **IoU**, **mAP@0.5**, **mAP@0.5:0.95**, FPS |
| **Semantic / Instance Segmentation** | Phân loại tới từng pixel | U-Net, Mask R-CNN, SAM (Segment Anything) | **mIoU**, **Dice Coefficient** |
| **Face Verification / Visual Matching** | So sánh 2 ảnh có giống nhau không (Metric Learning) | ArcFace, Siamese Network, CLIP Embeddings | Cosine Similarity, EER, FAR/FRR |

### 3 Khái niệm Object Detection (YOLO) gần như chắc chắn bị hỏi:
1. **IoU (Intersection over Union):** Tỷ lệ diện tích phần giao chia phần hợp giữa hộp dự đoán ($B_p$) và hộp nhãn thật ($B_{gt}$): $\text{IoU} = \frac{\text{Area}(B_p \cap B_{gt})}{\text{Area}(B_p \cup B_{gt})}$.
2. **NMS (Non-Maximum Suppression):** Khi mô hình dự đoán nhiều hộp chồng lấn lên cùng 1 vật thể, NMS giữ lại hộp có confidence cao nhất và loại bỏ các hộp trùng lặp có IoU vượt ngưỡng (vd `0.45`).
3. **mAP (mean Average Precision):** Tính diện tích dưới đường cong Precision–Recall (**AP**) cho từng lớp ở một ngưỡng IoU (vd `mAP@0.5`), rồi lấy trung bình trên tất cả các lớp. `mAP@0.5:0.95` là trung bình trên 10 ngưỡng IoU từ `0.50` đến `0.95` (khắt khe hơn nhiều).

---

## 4. Transfer Learning, Data Augmentation & Góc nhìn Cyber Security cho CV

### Thực chiến khi dữ liệu ít
- **Transfer Learning:** Dùng backbone đã pretrain trên ImageNet (hoặc CLIP/DINOv2). Nếu dataset rất nhỏ → *freeze backbone*, chỉ train lớp đầu ra (linear probe); nếu dataset vừa → *unfreeze* các tầng cuối và fine-tune với learning rate nhỏ.
- **Data Augmentation:** Flip, Random Crop, Color Jitter, Mosaic/MixUp (YOLO). *Cẩn thận ngữ cảnh:* không lật ngang (Horizontal Flip) nếu bài toán là nhận diện chữ số/biển báo rẽ trái-phải!

### Liên kết CV × Cyber Security (Câu trả lời "ăn điểm" cho JD FSOFT!)
1. **Security for CV:** Mô hình CV cực kỳ nhạy cảm với **Adversarial Examples** (nhiễu nhỏ mắt người không thấy như FGSM/PGD có thể làm xe tự lái nhìn biển "STOP" thành biển tốc độ, hoặc vượt mặt hệ thống nhận diện khuôn mặt — Presentation Attack / Deepfake Spoofing).
2. **CV for Security:**
   - **Phishing Webpage Detection bằng Visual Similarity:** Dùng CNN/CLIP so sánh ảnh chụp màn hình trang web nghi vấn với ảnh mẫu trang đăng nhập ngân hàng thật (bắt được các trang phishing dùng ảnh/CSS thay vì text HTML!).
   - **Malware Visualization:** Biểu diễn file nhị phân thành ảnh grayscale rồi phân loại họ mã độc bằng CNN.

---

## 5. Tự kiểm tra cùng DeepTutor (Tuần 3)

> *"Dựa trên `03-ai-interview-prep/02-computer-vision-deep-dive.md`, hãy đóng vai interviewer hỏi tôi 5 câu về ResNet Skip Connection, IoU/NMS/mAP trong YOLO, sự khác nhau giữa CNN và ViT, và rủi ro bảo mật của mô hình CV."*
