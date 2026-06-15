# Machine Learning Final Project

Bài tập lớn cuối kỳ môn Học máy gồm 2 phần trong một notebook:

- Phần 1: Laptop Price Prediction — bài toán hồi quy.
- Phần 2: Customer Churn Prediction — bài toán phân loại nhị phân.

File báo cáo chính để nộp:

- `machine_learning_final_project.ipynb`

## Cấu trúc project

- `machine_learning_final_project.ipynb`: Notebook chính có Markdown tiếng Việt, code, biểu đồ, bảng đánh giá và kết luận.
- `laptop_price.csv`: Dataset cho bài toán hồi quy.
- `WA_Fn-UseC_-Telco-Customer-Churn.csv`: Dataset cho bài toán phân loại.
- `requirements.txt`: Danh sách thư viện cần cài.
- `best_laptop_price_model.pkl`: Mô hình hồi quy tốt nhất, được tạo sau khi chạy notebook.
- `best_customer_churn_model.pkl`: Mô hình phân loại tốt nhất, được tạo sau khi chạy notebook.

## Cách chạy

1. Mở terminal tại thư mục project.
2. Cài thư viện:

```bash
pip install -r requirements.txt
```

3. Mở Jupyter Notebook:

```bash
jupyter notebook machine_learning_final_project.ipynb
```

4. Chạy lần lượt các cell từ trên xuống dưới.

Notebook tự động tìm file CSV liên quan đến laptop và churn trong cùng thư mục. Không dùng dữ liệu giả làm kết quả chính.

## Hướng dẫn đẩy code lên GitHub

```bash
git init
git add .
git commit -m "final machine learning project"
git branch -M main
git remote add origin <link_repo_github>
git push -u origin main
```

## Ghi chú

Nếu đổi dataset, hãy đặt file CSV mới vào cùng thư mục với notebook và kiểm tra lại tên cột. Notebook đã có xử lý linh hoạt cho các tên cột phổ biến, nhưng dataset quá khác có thể cần chỉnh lại phần tiền xử lý.
