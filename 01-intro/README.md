# Module 01: Introduction to Machine Learning

## Mục tiêu module
- Hiểu bản chất Machine Learning và sự khác biệt với hệ thống dựa trên luật (Rule-Based Systems).
- Nắm vững khái niệm Supervised Learning (features, target, feature matrix, regression/classification/ranking).
- Áp dụng quy trình **CRISP-DM** để tổ chức dự án ML bài bản.
- Hiểu quy trình chia dữ liệu (Train / Validation / Test) và chọn model (tránh lỗi *multiple comparisons*).
- Thiết lập môi trường Python và làm quen với **NumPy**, **Linear Algebra**, **Pandas**.

## Dataset & Lệnh tải (Homework 1 - Cohort 2026)

Dataset: **Car Fuel Efficiency (2026)**
- Link trực tiếp: https://raw.githubusercontent.com/DataTalksClub/machine-learning-zoomcamp/main/cohorts/2026/data/car_fuel_efficiency_2026.csv

Tải bằng terminal (file `.csv` đã được `.gitignore` bỏ qua, không commit lên Git):

**Windows PowerShell:**
```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/DataTalksClub/machine-learning-zoomcamp/main/cohorts/2026/data/car_fuel_efficiency_2026.csv" -OutFile "car_fuel_efficiency_2026.csv"
```

**Linux / macOS / GitHub Codespaces:**
```bash
wget https://raw.githubusercontent.com/DataTalksClub/machine-learning-zoomcamp/main/cohorts/2026/data/car_fuel_efficiency_2026.csv
```

## Cài đặt môi trường cục bộ (Windows)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install jupyter numpy pandas scikit-learn matplotlib seaborn
```

## Checklist bài học (theo khóa gốc)
- [ ] 1.1 Introduction to Machine Learning
- [ ] 1.2 ML vs Rule-Based Systems
- [ ] 1.3 Supervised Machine Learning
- [ ] 1.4 CRISP-DM
- [ ] 1.5 The Modelling Step (Model Selection Process)
- [ ] 1.6 Setting up the Environment
- [ ] 1.7 Introduction to NumPy
- [ ] 1.8 Linear Algebra Refresher
- [ ] 1.9 Introduction to Pandas
- [ ] 1.10 Summary & Homework 1
