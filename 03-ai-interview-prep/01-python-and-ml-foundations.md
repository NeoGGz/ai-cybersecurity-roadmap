# Bài 7 (Tuần 1–2): Python Chuẩn Kỹ sư & Nền tảng ML/DL (Trọng tâm Imbalanced Data cho Security)

> **Mục tiêu bài học:** Hệ thống hóa nhanh các chủ đề **Python** và **ML/DL** hay bị hỏi xoáy nhất khi phỏng vấn kỹ sư AI / Cyber Security, đặc biệt nhấn mạnh cách áp dụng vào bài toán phát hiện tấn công mạng.

---

## 1. Python Chuẩn Kỹ sư (Những điểm hay bị hỏi bẫy)

### 1.1. Mutable vs Immutable & Bẫy tham số mặc định
- **Immutable (Bất biến):** `int`, `float`, `str`, `tuple`, `frozenset`.
- **Mutable (Khả biến):** `list`, `dict`, `set`.
- **Bẫy kinh điển:**
  ```python
  # ❌ SAI — list mặc định được tạo 1 lần duy nhất và dùng chung giữa các lần gọi!
  def add_alert(item, alerts=[]):
      alerts.append(item)
      return alerts

  # ✅ ĐÚNG
  def add_alert(item, alerts=None):
      if alerts is None:
          alerts = []
      alerts.append(item)
      return alerts
  ```
- **Shallow Copy vs Deep Copy:** `copy.copy()` chỉ sao chép lớp ngoài (list lồng nhau vẫn trỏ cùng vùng nhớ); `copy.deepcopy()` sao chép đệ quy toàn bộ đối tượng con.

### 1.2. Generator (`yield`) — Cực quan trọng khi đọc file Log hàng GB
Thay vì `readlines()` nạp toàn bộ file log 10GB vào RAM gây tràn bộ nhớ (OOM), dùng Generator đọc từng dòng theo cơ chế **lazy evaluation** (tốn $O(1)$ bộ nhớ):
```python
def stream_suspicious_logs(filepath: str):
    with open(filepath, "r", encoding="utf-8") as f:
        for line in f:
            if "UNION SELECT" in line or "../" in line:
                yield line.strip()
```

### 1.3. Decorator — Ứng dụng thực tế (Logging, Timing, Auth/Rate-Limit)
```python
import time
from functools import wraps

def measure_latency(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {(time.perf_counter() - start)*1000:.2f} ms")
        return result
    return wrapper
```

### 1.4. Tránh Data Leakage trong `scikit-learn` (Câu hỏi loại ứng viên cực mạnh!)
- **Sai lầm phổ biến:** Gọi `StandardScaler().fit_transform(X)` hoặc `TfidfVectorizer().fit_transform(X)` **trước khi** `train_test_split` → thông tin thống kê của tập Test bị rò rỉ sang tập Train, khiến điểm đánh giá cao giả tạo!
- **Cách làm chuẩn:** Luôn `train_test_split` trước (hoặc dùng `sklearn.pipeline.Pipeline`), chỉ gọi `.fit()` trên tập Train và `.transform()` trên tập Validation/Test!

---

## 2. Nền tảng Machine Learning & Deep Learning cốt lõi

### 2.1. Bias–Variance Tradeoff & Overfitting
- **Underfitting (High Bias):** Mô hình quá đơn giản, học kém trên cả Train lẫn Validation. *Khắc phục:* tăng độ phức tạp mô hình, thêm feature, giảm regularization, train thêm epoch.
- **Overfitting (High Variance):** Mô hình học thuộc nhiễu của tập Train (Train loss rất thấp nhưng Val loss tăng). *Khắc phục:*
  - Thêm dữ liệu / **Data Augmentation**.
  - **Regularization:** **L1 (Lasso)** ép trọng số về đúng 0 (tự chọn đặc trưng - feature selection); **L2 (Ridge / Weight Decay)** làm nhỏ đều trọng số.
  - Trong Deep Learning: **Dropout**, **Early Stopping**, **BatchNorm / LayerNorm**, giảm kích thước mô hình.

### 2.2. Loss Function & Optimizer nhanh gọn
- **Binary Classification** (vd: Phishing vs Normal): `Binary Cross-Entropy (BCEWithLogitsLoss)`.
- **Multi-class Classification** (vd: Normal / SQLi / XSS / Path Traversal): `Cross-Entropy Loss` (kết hợp `Softmax`).
- **Imbalanced / Hard examples:** `Focal Loss` (giảm trọng số các mẫu dễ, tập trung phạt nặng mẫu khó & lớp thiểu số).
- **Optimizer:** **Adam / AdamW** (kết hợp Momentum + Adaptive Learning Rate; AdamW tách Weight Decay chuẩn hơn Adam cho Transformer).

---

## 3. Trọng tâm Giao thoa Security: Imbalanced Data & Evaluation Metrics

> **Bối cảnh thực tế:** Trong hệ thống phát hiện tấn công mạng (IDS/WAF/Phishing), **99.5% lưu lượng là bình thường** và chỉ **0.5% là tấn công**. Nếu một mô hình "lười biếng" đoán mọi thứ là *Normal*, Accuracy vẫn đạt **99.5%** nhưng bỏ sót 100% hacker!

### Confusion Matrix & Công thức cần thuộc lòng
- **TP (True Positive):** Tấn công thật → Model báo tấn công.
- **FP (False Positive — Báo động giả):** Request sạch → Model báo nhầm là tấn công *(quá nhiều FP làm đội SOC kiệt sức — Alert Fatigue, hoặc chặn nhầm khách hàng thật!)*.
- **FN (False Negative — Bỏ lọt tấn công):** Tấn công thật → Model cho qua *(nguy hiểm nhất về mặt bảo mật!)*.

$$\text{Precision} = \frac{TP}{TP + FP} \qquad \text{Recall} = \frac{TP}{TP + FN} \qquad F_1 = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$

### ROC-AUC vs PR-AUC (Điểm cộng lớn khi phỏng vấn!)
- Khi dữ liệu **cực kỳ mất cân bằng** (lớp âm chiếm 99%+), **ROC-AUC** thường trông vẫn rất cao (vì $FPR = \frac{FP}{FP+TN}$ bị mẫu số $TN$ khổng lồ kéo nhỏ xuống).
- **PR-AUC (Precision-Recall AUC)** phản ánh trung thực hơn nhiều chất lượng phát hiện lớp tấn công thiểu số!

### Code Python thực hành chuẩn (Pipeline + `class_weight` + Threshold Tuning)
```python
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, average_precision_score

# X: list payload/URL, y: 0 (normal), 1 (attack)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)

pipe = Pipeline([
    ("tfidf", TfidfVectorizer(analyzer="char_wb", ngram_range=(3, 5))),
    ("clf", LogisticRegression(class_weight="balanced", max_iter=1000))
])
pipe.fit(X_train, y_train)

probs = pipe.predict_proba(X_test)[:, 1]
preds = (probs >= 0.65).astype(int)  # Điều chỉnh threshold cân bằng FP vs FN
print("PR-AUC:", average_precision_score(y_test, probs))
print(classification_report(y_test, preds))
```

---

## 4. Bài tập Thực hành Tuần 1–2

- [ ] Tự code lại script Python trên với dữ liệu giả lập mất cân bằng (98% normal, 2% attack) và so sánh kết quả giữa `class_weight=None` vs `class_weight="balanced"`, so sánh Accuracy vs PR-AUC.
- [ ] Mở DeepTutor, dùng **Prompt 3** trong `DEEPTUTOR_SETUP.md` để luyện trả lời 5 câu hỏi phỏng vấn về Python & Imbalanced Data.
