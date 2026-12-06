# Phân tích và thiết kế: mã vận đơn J&T

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1.1 Kiểm tra một mã | Mã vận đơn (chuỗi) | Mã JT8402193752 hợp lệ. | Đúng dạng nhưng sai chữ số cuối: Mã JT8402193753 sai chữ số kiểm tra.; sai định dạng: Lỗi: Mã vận đơn phải gồm JT và 10 chữ số |
| 1.2 Tính chữ số kiểm tra | 9 chữ số đầu (chuỗi) | Mã đầy đủ: JT2604559019 | Lỗi: Cần đúng 9 chữ số |
| 2. Nhận đơn | Mã vận đơn (chuỗi), tên người nhận (chuỗi) | Đã nhận JT2604559019 cho Phạm Minh Thư. Có 4 đơn. | Lỗi: Mã vận đơn phải gồm JT và 10 chữ số; Lỗi: Mã vận đơn sai chữ số kiểm tra; Lỗi: Mã JT8402193752 đã được nhận; Lỗi: Người nhận không được để trống |
| 3. Kiểm tra lô mã | Một chuỗi |`Hợp lệ 2/4 mã. và Mã sai: JT12345, JT9999999990 | Mã sai |
| 4. Xem đơn đã nhận | Không nhập gì | Mỗi đơn một dòng: 4. JT2604559019 \| Phạm Minh Thư | Chưa có đơn nào. |
| 5. Thoát | Không nhập gì | Đã đóng ca nhận hàng. Tạm biệt! | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. (menu phụ của chức năng 1: Lựa chọn không hợp lệ.) |

## 2. Luồng chương trình

1. main() tạo danh sách đơn bằng make_parcels(), rồi lặp: in menu, đọc lựa chọn.
2. Rẽ nhánh: 1. Vào menu phụ, 2. Nhận đơn, 3. Kiểm tra lô, 4. In danh sách đơn.
3. Mọi ValueError từ các hàm nghiệp vụ được bắt một chỗ trong main() và in Lỗi: (thông báo), rồi quay lại menu.
4. Nhập: 5. In lời chào và thoát vòng lặp.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| clean | Chuỗi rỗng thì trả về "" | Làm sạch text[1:]; nếu text[0] là dấu cách hoặc gạch ngang thì bỏ, không thì thêm text[0].upper() vào đầu | Mỗi lần gọi chuỗi ngắn đi 1 ký tự nên sẽ về rỗng |
| luhn_sum | Chuỗi rỗng thì trả về 0 | Lấy chữ số cuối + luhn_sum(digits[:-1], not double) | Mỗi lần gọi bỏ 1 chữ số cuối nên sẽ về rỗng |
| invalid_codes | List rỗng thì trả về [] | Xét mã đầu codes[0], gọi invalid_codes(codes[1:]), nếu mã đầu sai thì đặt nó lên đầu kết quả | Mỗi lần gọi list ngắn đi 1 phần tử nên sẽ về rỗng |

Chạy tay luhn_sum("8402193752", False):

| Tầng | Chữ số | Gấp đôi? | Giá trị cộng |
|---|---|---|---|
| 1 | 2 | Không | 2 |
| 2 | 5 | Có (10, trừ 9) | 1 |
| 3 | 7 | Không | 7 |
| 4 | 3 | Có | 6 |
| 5 | 9 | Không | 9 |
| 6 | 1 | Có | 2 |
| 7 | 2 | Không | 2 |
| 8 | 0 | Có | 0 |
| 9 | 4 | Không | 4 |
| 10 | 8 | Có (16, trừ 9) | 7 |
| 11 | Rỗng | Trường hợp cơ sở | 0 |

## 4. Chi phí chép chuỗi khi cắt text[1:]

Mỗi lần text[1:] tạo một chuỗi mới và chép lại toàn bộ phần còn lại. Chuỗi dài n ký tự thì tổng số ký tự phải chép là (n-1) + (n-2) + ... + 1, nên chi phí tăng theo bình phương độ dài.
