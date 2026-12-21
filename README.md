# Nhom12
# Dự báo lưu lượng giao thông sử dụng học máy

**Nhóm 12 · Dữ liệu PEMS08 · Dự báo trước 5 phút**

[![Mở notebook trên Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danday05122005-bit/Nhom12/blob/main/Du_bao_luu_luong.ipynb)

[Xem notebook trên GitHub](Du_bao_luu_luong.ipynb) · [Tải dữ liệu PEMS08](https://raw.githubusercontent.com/danday05122005-bit/Nhom12/main/PEMS08%20.npz)

Nhóm sử dụng lưu lượng trong **12 khoảng đo gần nhất** để dự báo số xe trong **khoảng 5 phút tiếp theo**. Đồ án so sánh năm phương pháp trên cùng tập kiểm tra và cung cấp dashboard để đối chiếu lưu lượng dự báo với số đo thực tế.

## Hướng dẫn chạy trên Colab

### 1. Chuẩn bị dữ liệu

1. Bấm **Tải dữ liệu PEMS08** ở đầu trang.
2. Trong Google Drive, tạo thư mục `Do_an_Nhom12` ngay trong **Drive của tôi**.
3. Tải file dữ liệu đã tải về lên thư mục đó. File trong repo có tên `PEMS08 .npz` với một dấu cách trước `.npz`. Notebook cũng nhận tên `PEMS08.npz`.
4. Bấm **Open in Colab** ở đầu README để mở notebook.

Thư mục dữ liệu trên Colab sẽ là `/content/drive/MyDrive/Do_an_Nhom12`.

### 2. Kết nối Drive và chạy notebook

1. Trong Colab, bấm **Connect** để kết nối phiên chạy.
2. **Chạy ô code thứ hai trước**, nhận biết bằng dòng `drive.mount("/content/drive")`. Cấp quyền truy cập Drive khi Colab yêu cầu.
3. Kiểm tra đầu ra của ô này có dòng `Kích thước dữ liệu lưu lượng: (17856, 170)`.
4. Chạy lần lượt các ô từ **ô thứ ba trở xuống**. Đếm theo vị trí từ trên xuống, vì số `In [ ]` hiển thị thứ tự thực thi và có thể thay đổi. Ô đầu tiên dùng để liệt kê file trong Drive và có thể bỏ qua.

| Vị trí trong notebook | Nội dung chạy | Đầu ra để kiểm tra |
|---|---|---|
| Ô 2 | Gắn Drive và đọc PEMS08 | Ma trận lưu lượng `(17856, 170)` |
| Ô 3–6 | Tạo cửa sổ, chia tập, kiểm tra và tạo đặc trưng | 12.487 mẫu Train, 2.678 mẫu Validation, 2.679 mẫu Test |
| Ô 7–15 | Huấn luyện, dự báo và phân tích kết quả từng phương pháp | Các chỉ số MAE, RMSE và biểu đồ kiểm tra |
| Ô 16 | Tổng hợp cả năm phương pháp trên Test | Bảng có năm dòng, sắp xếp theo MAE |
| Ô 17–19 | Cài FastAPI/Uvicorn, mở web và cập nhật dashboard | Trang web có bộ lọc, chỉ số và biểu đồ |

### 3. Mở và thử dashboard

1. Chạy ô có `%pip -q install fastapi uvicorn`.
2. Chạy ô kế tiếp có `app = FastAPI(...)`. Colab sẽ mở trang web của phiên chạy.
3. Chạy **ô cuối cùng** có `@app.get("/api/dashboard")`. Khi thấy dòng **Đã cập nhật dashboard**, quay lại tab web và nhấn **Ctrl+F5**.
4. Chọn **XGBoost**, **cảm biến 0**, **mốc bắt đầu 0** và **72 mốc hiển thị**, rồi bấm nút dự báo. Dashboard sẽ vẽ hai đường **Số đo thực tế** và **Dự báo**. Di chuột lên biểu đồ để xem giá trị tại từng mốc.
5. Đổi sang **Lấy mốc gần nhất**, giữ nguyên cảm biến và đoạn xem, rồi so sánh MAE và RMSE của hai phương pháp trên cùng đoạn.

> Trang demo được phục vụ từ phiên Colab đang chạy. Nếu phiên bị ngắt, kết nối lại và chạy lại notebook theo thứ tự trên.

<details>
<summary>Xử lý lỗi thường gặp</summary>

| Hiện tượng | Cách xử lý |
|---|---|
| Ô đầu tiên báo không tìm thấy thư mục | Chạy ô thứ hai để gắn Drive trước. |
| Báo chưa tìm thấy file PEMS08 | Kiểm tra file `.npz` nằm trong `MyDrive/Do_an_Nhom12` của tài khoản Drive đã kết nối. Kiểm tra trình duyệt có thêm hậu tố như `(1)` vào tên file hay không. |
| Báo `NameError` khi chạy một ô | Chạy các ô phía trên theo thứ tự để tạo những biến mà ô đó sử dụng. |
| Web vẫn hiện trang dự báo đơn giản | Chạy ô cuối, quay lại tab web và nhấn **Ctrl+F5**. |
| Colab không mở tab web | Kiểm tra trình duyệt có chặn cửa sổ bật lên từ Colab hay không. |

</details>

## Giao diện demo

Dashboard cho phép chọn phương pháp, cảm biến và đoạn dữ liệu kiểm tra. **MAE và RMSE trên giao diện** được tính riêng cho đoạn đang xem. Bảng kết quả bên dưới sử dụng toàn bộ tập Test.


<img width="1890" height="891" alt="image" src="https://github.com/user-attachments/assets/3e77994f-7f3a-4e5a-8a3c-69c926c85afd" />

## Quy trình dự báo

```mermaid
flowchart TD
    A["PEMS08 · 17.856 mốc × 170 cảm biến"] --> B["Tạo cửa sổ 12 mốc và chia tập theo thời gian"]
    B --> C["Mốc gần nhất · Linear Regression · XGBoost · Hai cách dùng LSTM"]
    C --> D["Dự báo mốc 5 phút tiếp theo trên tập Test"]
    D --> E["Tính MAE và RMSE toàn tập"]
    D --> F["FastAPI trả dữ liệu theo bộ lọc"]
    F --> G["Dashboard vẽ thực tế và dự báo"]
```

| Phương pháp | Cách dự báo |
|---|---|
| **Mốc gần nhất** | Dùng số xe vừa đo làm dự báo cho mốc kế tiếp. Đây là mốc so sánh. |
| **Linear Regression** | Học một mô hình cho từng cảm biến từ 15 đặc trưng đầu vào. |
| **XGBoost** | Dùng một mô hình cây tăng cường chung cho dữ liệu của các cảm biến. |
| **LSTM trực tiếp** | Nhận chuỗi 12 mốc và dự báo lưu lượng tại mốc tiếp theo. |
| **LSTM dự báo mức thay đổi** | Dự báo lưu lượng tăng hoặc giảm bao nhiêu rồi cộng mức thay đổi vào số xe vừa đo. |

Linear Regression và XGBoost dùng 15 đặc trưng gồm 12 giá trị lịch sử, trung bình, độ lệch chuẩn và chênh lệch giữa hai mốc cuối. Hai phương án LSTM dùng chuỗi đầu vào được chuẩn hóa bằng thông số tính từ tập Train.

## Kết quả trên tập kiểm tra

Kết quả từ ô tổng hợp trong notebook, tính trên cùng **2.679 mốc × 170 cảm biến**.

| Phương pháp | MAE (xe) ↓ | RMSE (xe) ↓ |
|---|---:|---:|
| **XGBoost** | **14,25** | **21,85** |
| Linear Regression | 14,52 | 22,16 |
| LSTM dự báo mức thay đổi | 15,27 | 23,70 |
| Mốc gần nhất | 16,02 | 24,77 |
| LSTM trực tiếp | 17,49 | 26,29 |

**MAE** cho biết dự báo lệch trung bình bao nhiêu xe. **RMSE** nhạy hơn với những lần dự báo lệch lớn. Trên tập kiểm tra này, XGBoost đạt cả hai chỉ số thấp nhất, với MAE giảm khoảng **11%** so với phương pháp lấy mốc gần nhất.

## Tệp trong dự án

| Tệp | Vai trò |
|---|---|
| [`Du_bao_luu_luong.ipynb`](Du_bao_luu_luong.ipynb) | Tiền xử lý, huấn luyện, đánh giá, API FastAPI và giao diện dashboard. |
| [`PEMS08 .npz`](PEMS08%20.npz) | Dữ liệu đầu vào. Notebook lấy kênh lưu lượng từ mảng `data`. |
| `README.md` | Hướng dẫn tái lập kết quả và chạy demo. |
