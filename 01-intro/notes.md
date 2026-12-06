# Notes — Module 01: Introduction to Machine Learning

## 1. Tóm tắt bài toán
- **Bài toán minh họa (Car Price Prediction / Spam Detection):**
  - *Car Price Prediction:* Dự đoán giá xe dựa trên các thuộc tính (hãng, năm sản xuất, số km đã đi, mã lực...). Đây là bài toán **Regression** (đầu ra là số thực liên tục).
  - *Spam Detection:* Phân loại email là spam hoặc không spam. Đây là bài toán **Binary Classification** (đầu ra là nhãn rời rạc).
- **Supervised Learning:** Học hàm ánh xạ $g(X) \approx y$, trong đó:
  - $X$: Feature matrix (ma trận đặc trưng, mỗi hàng là 1 quan sát, mỗi cột là 1 feature).
  - $y$: Target vector (biến mục tiêu cần dự đoán).

## 2. Metric đánh giá
- *(Module 1 giới thiệu khái niệm đánh giá trên tập Validation và Test; các metric cụ thể như RMSE, Accuracy, Precision/Recall, AUC sẽ học sâu ở Module 2 và 4).*
- **Nguyên tắc chia dữ liệu:**
  - **Train (~60%):** Dùng để huấn luyện các mô hình.
  - **Validation (~20%):** Dùng để so sánh và chọn mô hình tốt nhất.
  - **Test (~20%):** Dùng **một lần duy nhất** ở cuối cùng để đánh giá khách quan mô hình đã chọn.

## 3. Lựa chọn model
- **ML vs Rule-Based:** Dùng ML khi luật quá phức tạp, thay đổi liên tục theo thời gian (ví dụ: spam email), hoặc khó viết tay bằng `if-else`.
- **Quy trình chọn model (Model Selection):**
  1. Huấn luyện nhiều mô hình ứng viên trên tập **Train**.
  2. Đánh giá từng mô hình trên tập **Validation** và chọn mô hình tốt nhất.
  3. Kiểm tra lại mô hình tốt nhất trên tập **Test** để đảm bảo không bị may mắn ngẫu nhiên (*multiple comparisons problem*).

## 4. Các lỗi & lưu ý khi triển khai / thực hành
- **Multiple Comparisons Problem:** Thử quá nhiều mô hình trên cùng tập Validation có thể khiến một mô hình "ăn may" đạt điểm cao. Giải pháp: giữ tập Test độc lập hoàn toàn cho bước kiểm tra cuối.
- **Data Leakage (Rò rỉ dữ liệu):** Không để thông tin từ tập Validation/Test lọt vào quá trình huấn luyện hoặc chuẩn hóa dữ liệu.
- **Môi trường & Git:**
  - Không commit file dữ liệu (`.csv`), môi trường ảo (`.venv/`), hoặc cache (`.ipynb_checkpoints/`).
  - Ghi rõ phiên bản thư viện (`pd.__version__`, `np.__version__`) khi làm bài tập để đảm bảo tái lập (*reproducibility*).

## 5. Ghi chú tự học chi tiết (cập nhật khi xem bài giảng)
- **CRISP-DM (6 bước):**
  1. Business Understanding
  2. Data Understanding
  3. Data Preparation
  4. Modeling
  5. Evaluation
  6. Deployment
- **NumPy & Linear Algebra:** *(Ghi chú các phép toán vector-matrix, dot product, identity matrix, inverse...)*
- **Pandas:** *(Ghi chú đọc CSV, `head()`, `info()`, `describe()`, lọc dữ liệu, xử lý missing values, `groupby()`...)*
