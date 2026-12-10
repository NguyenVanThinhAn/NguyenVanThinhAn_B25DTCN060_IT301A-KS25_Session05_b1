# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng             | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ                          | Thông báo trong các bẫy                                                          |
| --------------------- | ------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------- |
| 1.Xem lịch sử và điểm | Không có            | Hiển thị các bill và điểm nhận được qua từng bill | Chưa có hóa đơn nào                                                              |
| 2.Thêm hóa đơn        | Integer             | Đã thêm hóa đơn thành công                        | Số tiền không phải là số nguyên dương, và nằm ngoài hành vi 1.000 đến 5.000.000. |
| 3.Đếm hóa đơn lớn     | Không có            | Đã hiển thị các hóa đơn lớn                       | Chưa có hóa đơn lớn nào với ngưỡng                                               |
| 4.Hóa đơn lớn nhất    | Không có            | Hóa đơn lớn nhất                                  | Chưa có hóa đơn nào                                                              |
| 5.Thoát               | Không có            | Đã thoát chương trình                             | Không có                                                                         |

## 2. Luồng chương trình

1.Xem lịch sử và điểm:
-Quét mảng được truyền vào -> dùng fstring để đưa các dữ liệu vào format "Điểm: <p> - Hạng: <hạng>" -> in ra mỗi phần tử trong từng lần lặp

2.Thêm hóa đơn:
-Nhập số tiền từ người dùng -> truyền vào hàm add_bill để kiểm tra hợp lệ (số nguyên từ 1.000 đến 5.000.000) và thêm vào cuối mảng -> gọi total_points tính điểm mới -> dùng fstring in ra format "Đã thêm hóa đơn <tiền>. Điểm mới: <p>." (nếu lỗi ValueError thì in "Lỗi: <thông báo>")

3.Đếm hóa đơn lớn:
-Nhập ngưỡng từ người dùng -> kiểm tra ngưỡng phải là số nguyên dương (sai thì in "Lỗi: Ngưỡng phải là số nguyên dương") -> truyền vào hàm count_big để đệ quy đếm các hóa đơn >= ngưỡng -> in ra format "Có <k> hóa đơn từ <ngưỡng> trở lên."

4.Hóa đơn lớn nhất:
-Truyền mảng vào hàm largest để đệ quy tìm hóa đơn lớn nhất -> nếu trả về None thì in "Chưa có hóa đơn nào." -> nếu có thì in "Hóa đơn lớn nhất: <tiền>"

5.Thoát:
-In "Cảm ơn quý khách. Hẹn gặp lại!" -> dừng vòng lặp menu

## 3. Ba hàm đệ quy

| Hàm          | Trường hợp cơ sở                                             | Bước đệ quy                                                                                    | Vì sao dừng                                                                    |
| ------------ | ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| total_points | `len(bills) == 0` -> trả về `0`                              | `(bills[0] // 10000) + total_points(bills[1:])`                                                | Mỗi lần gọi cắt bỏ phần tử đầu `bills[1:]`, độ dài giảm `1` tiến về `0` (`[]`) |
| count_big    | `len(bills) == 0` -> trả về `0`                              | `(1 nếu bills[0] >= threshold else 0) + count_big(bills[1:], threshold)`                       | Mỗi lần gọi cắt bỏ phần tử đầu `bills[1:]`, độ dài giảm `1` tiến về `0` (`[]`) |
| largest      | `len(bills) == 0` -> `None`; `len(bills) == 1` -> `bills[0]` | `rest = largest(bills[1:])` -> trả về `bills[0]` nếu `bills[0] > rest` ngược lại trả về `rest` | Mỗi lần gọi cắt bỏ phần tử đầu `bills[1:]`, độ dài giảm `1` tiến về `1`        |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):

- `total_points([45000, 120000, 59000])` = `4 + total_points([120000, 59000])`
- `total_points([120000, 59000])` = `12 + total_points([59000])`
- `total_points([59000])` = `5 + total_points([])`
- `total_points([])` = `0` (cơ sở)
- Quay lên: `5 + 0 = 5` -> `12 + 5 = 17` -> `4 + 17 = 21`

## 4. Hội viên có 5.000 hóa đơn

- Các hàm đệ quy sẽ gặp lỗi `RecursionError` và bị dừng chương trình, vì mỗi lần gọi chỉ cắt bớt 1 phần tử nên cần tới `5.000` tầng đệ quy trong khi giới hạn mặc định của Python chỉ khoảng `1.000` tầng.
- Ngoài ra, việc cắt mảng `bills[1:]` ở mỗi bước còn tạo ra nhiều bản sao list mới làm tốn thêm thời gian và bộ nhớ $O(n^2)$.
