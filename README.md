# Nhom12
# DỰ BÁO LƯU LƯỢNG GIAO THÔNG SỬ DỤNG HỌC MÁY

**Đề tài:** Dự báo lưu lượng giao thông sử dụng học máy  
**Nhóm thực hiện:** Nhóm 12  
**Bộ dữ liệu:** PEMS08

---

## 1. Giới thiệu đề tài

Đề tài nghiên cứu và xây dựng mô hình dự báo lưu lượng giao thông sử dụng các phương pháp học máy và học sâu. Hệ thống sử dụng dữ liệu giao thông thực tế từ bộ dữ liệu PEMS08 để phân tích lưu lượng phương tiện tại các cảm biến và dự báo lưu lượng trong 5 phút tiếp theo.

Mục tiêu là đánh giá, so sánh hiệu quả của các phương pháp dự báo và xây dựng giao diện trực quan để người dùng có thể thử nghiệm mô hình.

## 2. Bộ dữ liệu

Sử dụng bộ dữ liệu PEMS08 với các đặc điểm:

- 17.856 mốc thời gian.
- 170 cảm biến giao thông.
- Chu kỳ ghi nhận: 5 phút/lần.
- Dữ liệu đầu vào: lưu lượng phương tiện tại các cảm biến.

Dữ liệu được kiểm tra và tiền xử lý trước khi đưa vào huấn luyện mô hình.

## 3. Phương pháp thực hiện

Nghiên cứu triển khai và so sánh 5 phương pháp:

1. **Baseline (Last Value):** Sử dụng giá trị lưu lượng gần nhất làm kết quả dự báo.
2. **Linear Regression:** Sử dụng hồi quy tuyến tính để tìm mối quan hệ giữa các đặc trưng đầu vào và lưu lượng cần dự báo.
3. **XGBoost:** Sử dụng mô hình tăng cường gradient trên cây quyết định để dự báo lưu lượng giao thông.
4. **LSTM:** Sử dụng mạng nơ-ron hồi tiếp có bộ nhớ dài-ngắn hạn để học các phụ thuộc theo thời gian.
5. **LSTM dự báo mức thay đổi:** Dự báo mức thay đổi lưu lượng so với giá trị gần nhất thay vì dự báo trực tiếp giá trị lưu lượng.

### Quy trình dự báo

- Sử dụng dữ liệu 12 mốc gần nhất, tương ứng 60 phút.
- Xây dựng đặc trưng đầu vào cho các mô hình.
- Huấn luyện và đánh giá mô hình trên tập Train, Validation và Test.
- Dự báo lưu lượng giao thông tại mốc tiếp theo (5 phút).
- So sánh kết quả dự báo với lưu lượng thực tế.

## 4. Kết quả thực nghiệm

Sử dụng hai chỉ số đánh giá chính:

- **MAE:** Sai số tuyệt đối trung bình.
- **RMSE:** Căn bậc hai của sai số bình phương trung bình.

Một số kết quả thực nghiệm:

| Mô hình | Tập dữ liệu | MAE | RMSE |
|---|---|---:|---:|
| Baseline | Test | 16.02 | 24.77 |
| LSTM | Test | 17.49 | 26.29 |
| LSTM dự báo mức thay đổi | Test | 15.27 | 23.70 |
| Linear Regression | Validation | 14.10 | 21.75 |
| XGBoost | Validation | 13.93 | 21.59 |

*Lưu ý: Các kết quả trên thuộc những tập đánh giá khác nhau, cần đối chiếu cùng tập dữ liệu khi so sánh trực tiếp.*

## 5. Giao diện hệ thống

Hệ thống cung cấp giao diện trực quan cho phép:

- Lựa chọn phương pháp dự báo.
- Lựa chọn cảm biến cần kiểm tra.
- Chọn mốc bắt đầu dữ liệu.
- Điều chỉnh số mốc hiển thị.
- Xem biểu đồ lưu lượng thực tế và dự báo.
- Theo dõi các chỉ số đánh giá mô hình.

## 6. Cấu trúc dự án

```text
Nhom12/
│
├── notebooks/
│   └── Du_bao_luu_luong.ipynb
│
├── PEMS08.npz
│
└── README.md
```

## 7. Công nghệ sử dụng

- Python
- Google Colab
- NumPy
- Pandas
- Scikit-learn
- XGBoost
- TensorFlow / Keras
- Matplotlib

## 8. Hướng dẫn sử dụng

1. Truy cập notebook `Du_bao_luu_luong.ipynb`.
2. Mở notebook bằng Google Colab.
3. Chuẩn bị bộ dữ liệu PEMS08.
4. Thực hiện các bước tiền xử lý dữ liệu.
5. Huấn luyện và đánh giá các mô hình.
6. Chạy phần giao diện dự báo để kiểm tra kết quả.

## 9. Kết luận

Đề tài đã triển khai các phương pháp học máy và học sâu trong bài toán dự báo lưu lượng giao thông trên bộ dữ liệu PEMS08. Kết quả thực nghiệm cho thấy các mô hình có khả năng học và dự báo xu hướng lưu lượng giao thông từ dữ liệu lịch sử.

Thông qua việc so sánh các phương pháp, nhóm có cơ sở đánh giá ưu điểm và hạn chế của từng mô hình, đồng thời xây dựng giao diện hỗ trợ trực quan hóa kết quả dự báo.

---

**NHÓM 12 – DỰ BÁO LƯU LƯỢNG GIAO THÔNG SỬ DỤNG HỌC MÁY**
