# 🏡 California House Price Prediction (Machine Learning Project)

Project thực hiện quy trình xây dựng mô hình Machine Learning dự đoán giá nhà trung bình tại California dựa trên tập dữ liệu chuẩn từ Scikit-Learn. Đây là dự án nền tảng giúp nắm vững quy trình xử lý dữ liệu bảng (Tabular Data) và tối ưu hóa thuật toán hồi quy.

---

## 🚀 1. Tổng quan dự án
* **Mục tiêu:** Dự đoán giá trị trung bình của nhà (`MedHouseVal`) tại các khu vực dựa trên các đặc trưng về vị trí, thu nhập cư dân và cấu trúc nhà.
* **Thuật toán sử dụng:**
  1. *Linear Regression* (Baseline model)
  2. *Decision Tree Regressor*
  3. *Random Forest Regressor* (Advanced Ensemble model)
* **Thư viện chính:** `Python`, `Pandas`, `NumPy`, `Scikit-Learn`, `Matplotlib`, `Seaborn`.

---

## 📊 2. Kết quả đánh giá mô hình (Model Evaluation)
Các mô hình được đánh giá trên tập Test (20% dữ liệu) sử dụng các chỉ số **RMSE** (Root Mean Squared Error) và **$R^2$ Score**:

| Mô hình (Model) | RMSE (Sai số thấp hơn là tốt) | $R^2$ Score (Càng gần 1.0 càng tốt) |
| :--- | :---: | :---: |
| **Linear Regression** | 0.7456 | 0.5758 |
| **Decision Tree Regressor** | 0.7021 | 0.6238 |
| **Random Forest Regressor** | **0.5059** | **0.8047** *(Best Model)* |

*Nhận xét:* Mô hình **Random Forest** mang lại hiệu suất vượt trội, giải thích được hơn **80% phương sai** của dữ liệu giá nhà nhờ khả năng giảm thiểu hiện tượng Overfitting của các cây quyết định đơn lẻ.

---

## ⚙️ 3. Hướng dẫn chạy dự án (Getting Started)
1. Clone repository này về máy:
   ```bash
   git clone [https://github.com/TEN_GITHUB_CUA_BAN/house-price-prediction.git](https://github.com/TEN_GITHUB_CUA_BAN/house-price-prediction.git)