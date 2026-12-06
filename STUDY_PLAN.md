# Kế hoạch & Nhật ký học tập (Study Plan)

> File này dùng để theo dõi **em đang học tới đâu** và **buổi tiếp theo cần làm gì**. Sau mỗi buổi học, hãy đánh dấu `[x]` và cập nhật mục **Trạng thái hiện tại**.

---

## Trạng thái hiện tại (Current Checkpoint)

- **Ngày cập nhật:** 2026-12-06
- **Module đang học:** `01-intro` — Introduction to Machine Learning
- **Đã xong hôm nay (Buổi 1 & Buổi 2):**
  - Thiết lập repo cá nhân `ml-zoomcamp-journey`, `.gitignore`, `README.md`, khung `01-intro` và push lên GitHub (`main`).
  - Hoàn thành lý thuyết `1.1` → `1.5` (ML vs Rules, Supervised ML, CRISP-DM, Model Selection).
  - Cài xong `.venv` (Python 3.14.6), thư viện ML (`jupyter`, `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `seaborn`) và chạy thử thành công trong Jupyter Notebook.
- **Việc cần làm buổi tiếp theo (Buổi 3):**
  1. Thực hành `1.7 Introduction to NumPy` (vừa xem `07-numpy.md` / video vừa chạy code).
  2. Thực hành `1.8 Linear Algebra Refresher` (nhân vector, nhân ma trận).

---

## Lộ trình chi tiết — Tuần 1: `01-intro`

- [x] **Buổi 1 (Setup & Khái niệm cơ bản):**
  - [x] Khởi tạo repo & cấu trúc thư mục học tập
  - [x] Đọc `1.1` What is ML & `1.2` ML vs Rule-Based Systems
- [x] **Buổi 2 (Quy trình dự án & Môi trường):**
  - [x] Đọc `1.3` Supervised ML, `1.4` CRISP-DM, `1.5` Model Selection
  - [x] Cài `.venv` trên máy & cấu hình chạy được Jupyter Notebook trong VS Code
  - [ ] Đồng bộ thêm tóm tắt vào `01-intro/notes.md` (nếu cần)
- [ ] **Buổi 3 (NumPy & Đại số tuyến tính):**
  - [ ] Thực hành `1.7` Introduction to NumPy
  - [ ] Thực hành `1.8` Linear Algebra Refresher (vector, matrix multiplication)
- [ ] **Buổi 4 (Pandas):**
  - [ ] Thực hành `1.9` Introduction to Pandas (DataFrame, lọc dữ liệu, missing values, `groupby`)
- [ ] **Buổi 5 (Homework 1 & Tổng kết):**
  - [ ] Tải `car_fuel_efficiency_2026.csv` (xem lệnh trong `01-intro/README.md`)
  - [ ] Hoàn thành `homework.ipynb` theo đề `cohorts/2026/homework/01-intro/homework.md`
  - [ ] Tick hoàn thành `01-intro` trong `README.md` và `git push`

---

## Tổng quan lộ trình các tuần tiếp theo

### Giai đoạn 1: Core Machine Learning
- [ ] **Tuần 2 — `02-regression`:** EDA, Linear Regression, Regularization, RMSE (Car Price Prediction)
- [ ] **Tuần 3 — `03-classification`:** Churn Prediction, One-hot Encoding, Logistic Regression, Feature Importance
- [ ] **Tuần 4 — `04-evaluation`:** Confusion Matrix, Precision/Recall/F1, ROC & AUC, Cross-Validation
- [ ] **Tuần 5 — `05-deployment`:** Model Serialization (`pickle`), FastAPI, Docker
- [ ] **Tuần 6 — `06-trees`:** Decision Trees, Random Forest, XGBoost, Hyperparameter Tuning
- [ ] **Tuần 7 — `projects` (Midterm):** Tự làm 1 dự án End-to-End từ EDA đến API + Docker

### Giai đoạn 2: Deep Learning & Production Deployment
- [ ] **Tuần 8 — `08-deep-learning`:** Neural Networks, PyTorch/Keras, CNN, Transfer Learning
- [ ] **Tuần 9 — `09-serverless`:** Serverless với AWS Lambda & API Gateway
- [ ] **Tuần 10 — `10-kubernetes`:** Kubernetes & TensorFlow Serving
- [ ] **Tuần 11 — `11-kserve`:** Phục vụ model với KServe
- [ ] **Tuần 12+ — `projects` (Capstone 1 & 2):** Hoàn thiện 1–2 dự án tổng hợp cho portfolio
