# Phân tích và thiết kế: mã vận đơn J&T

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | mã vận đơn (str) hoặc 9 chữ số đầu (str) | Mã hợp lệ.  | Lỗi: Mã vận đơn phải gồm JT và 10 chữ số , Mã  sai chữ số kiểm tra. |
| 2  | mã vận đơn (str), người nhận (str) | Nhận đơn thành công, thêm vào danh sách | Lỗi sai định dạng, sai chữ số kiểm tra, mã đã nhận, thiếu người nhận |
| 3  | chuỗi các mã cách nhau dấu phẩy (str) | Hợp lệ  mã.| Lô rỗng hoặc không có mã sai thì không in dòng Mã sai: |
| 4  | Không có | In ra danh sách các đơn đã nhận | Danh sách trống |
| Menu chính, menu phụ | lựa chọn (str) | Hiển thị menu | Menu phụ: Lựa chọn không hợp lệ. |

## 2. Luồng chương trình
1. Khởi tạo: Tạo danh sách 3 đơn hàng mẫu đã nhận bằng hàm make_parcels().
2. Vòng lặp chính (while True):
  - Hiển thị menu chính (1 đến 5) và nhận lựa chọn từ người dùng.
  - Chọn 1 (Kiểm tra mã vận đơn): Hiển thị menu phụ (1 kiểm tra một mã, 2 tính chữ số kiểm tra). Làm sạch chuỗi nhập bằng clean(), kiểm tra định dạng JT + 10 số và tổng Luhn, sau đó in kết quả hoặc thông báo lỗi.
  - Chọn 2 (Nhận đơn): Nhập mã vận đơn và tên người nhận. Gọi hàm receive() để kiểm tra định dạng, Luhn, trùng lặp, tên người nhận; hợp lệ thì thêm vào danh sách, sai thì báo lỗi.
  - Chọn 3 (Kiểm tra lô mã): Nhập chuỗi mã cách nhau bởi dấu phẩy, tách thành danh sách và lọc mã sai bằng hàm đệ quy invalid_codes(). In tỷ lệ hợp lệ và danh sách mã sai (nếu có).
  - Chọn 4 (Xem đơn đã nhận): Duyệt và in danh sách các đơn đã nhận hiện có.
  - Chọn 5 (Thoát): Thoát khỏi vòng lặp và kết thúc chương trình.
  - Nhập sai menu: In thông báo lỗi tương ứng và quay lại đầu vòng lặp.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| clean | text == "" trả về "" | Bỏ qua ký tự đầu nếu là ' ' hoặc '-', ngược lại lấy text[0].upper() nối với clean(text[1:]) | Mỗi lần gọi cắt bỏ 1 ký tự đầu (text[1:]), độ dài chuỗi giảm dần về 0. |
| luhn_sum | digits == "" trả về 0 | Lấy chữ số cuối digits[-1], nhân đôi (trừ 9 nếu > 9) khi double=True, cộng với luhn_sum(digits[:-1], not double) | Mỗi lần gọi cắt bỏ 1 chữ số cuối (digits[:-1]), độ dài chuỗi giảm dần về 0. |
| invalid_codes | codes == [] trả về [] | Kiểm tra clean(codes[0]), nếu sai thì giữ lại trong kết quả và nối với invalid_codes(codes[1:]) | Mỗi lần gọi bỏ 1 phần tử đầu (codes[1:]), số phần tử giảm dần về 0. |

Chạy tay luhn_sum("8402193752", False):

| Tầng | Chữ số | Gấp đôi? | Giá trị cộng |
|---|---|---|---|
| 1 | 2 | Không | 2 |
| 2 | 5 | Có | 1 |
| 3 | 7 | Không | 7 |
| 4 | 3 | Có | 6 |
| 5 | 9 | Không | 9 |
| 6 | 1 | Có | 2 |
| 7 | 2 | Không | 2 |
| 8 | 0 | Có | 0 |
| 9 | 4 | Không | 4 |
| 10 | 8 | Có | 7 |
| 11 (cơ sở) | "" | Không | 0 |

Tổng cộng = 40 (chia hết cho 10 -> mã hợp lệ).

## 4. Chi phí chép chuỗi khi cắt text[1:]
Tổng số ký tự phải chép:
Khi cắt text[1:] qua từng tầng của chuỗi độ dài n, số ký tự phải sao chép lần lượt là (n - 1) + (n - 2) + ... + 1 + 0 = n(n - 1) / 2 ký tự.

Big-O:
Độ phức tạp thời gian và bộ nhớ phụ là O(n^2) vì chuỗi trong Python là bất biến (immutable), mỗi lần cắt text[1:] đều tạo ra một chuỗi bản sao mới.