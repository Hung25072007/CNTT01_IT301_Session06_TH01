# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem quầy thuốc | Không cần nhập | In danh sách thuốc, số hộp, `size`, `capacity`, `copies` | Quầy rỗng thì không có thuốc để hiển thị |
| 2. Nhập thuốc | Mã thuốc (str), tên thuốc (str), số hộp (int) | Mã đã có: cộng số hộp và in `Đã cộng thêm <mã>: còn <n> hộp.` Mã mới: thêm cuối và in `Đã thêm mới <mã>: còn <n> hộp.` | Mã sai định dạng, số hộp không phải số nguyên dương, tên trống khi thêm mã mới: thông báo lỗi tương ứng, không thay đổi quầy |
| 3. Tra cứu thuốc | Mã thuốc (str) | `Vị trí <i>: <tên>, còn <n> hộp (so sánh <k> mã).` | Không tìm thấy: `Không có thuốc này (so sánh <k> mã).` |
| 4. Bán thuốc | Mã thuốc (str), số hộp (int) | Trừ số hộp đã bán khỏi số lượng tồn kho | Mã không tồn tại, số hộp không hợp lệ hoặc bán quá số lượng đang có: thông báo lỗi, không thay đổi quầy |
| 5. Thoát | Lựa chọn 5 (int) | In lời chào tạm biệt và kết thúc chương trình | Không có |
| Menu | Lựa chọn (str/int) | Thực hiện chức năng tương ứng | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo quầy thuốc bằng hàm `make_shelf()`.
2. Hiển thị menu gồm 5 chức năng.
3. Nhận lựa chọn từ người dùng.
4. Kiểm tra lựa chọn:
   - Chọn 1: Duyệt danh sách bằng `items()`, in thông tin từng thuốc và tình trạng bộ nhớ.
   - Chọn 2: Nhập mã, tên, số hộp; kiểm tra dữ liệu hợp lệ. Nếu mã đã tồn tại thì cộng dồn số hộp, nếu chưa có thì gọi `append()` để thêm thuốc.
   - Chọn 3: Nhập mã thuốc, gọi `find()` để tìm vị trí và đếm số lần so sánh mã.
   - Chọn 4: Nhập mã thuốc và số hộp cần bán; kiểm tra mã tồn tại, số lượng hợp lệ và số lượng tồn kho trước khi cập nhật.
   - Chọn 5: Kết thúc chương trình.
   - Trường hợp khác: In thông báo lựa chọn không hợp lệ.
5. Sau mỗi chức năng, quay lại menu chính.
6. Chương trình chỉ kết thúc khi người dùng chọn 5.

**Nguyên tắc xử lý:**
- Các hàm nghiệp vụ không sử dụng `input()` và `print()`.
- Dữ liệu `_data` chỉ được đọc hoặc gán bằng chỉ số.
- Khi mảng đầy, tạo vùng lưu trữ mới có dung lượng gấp đôi và chép các phần tử cũ sang.
- Chỉ tăng `copies` khi thực sự chép phần tử.
- Các thao tác nhập hoặc bán không hợp lệ không được làm thay đổi quầy thuốc.

## 3. Mảng động khi thêm 1 đến 9 thuốc

Giả sử mảng ban đầu rỗng, `capacity = 1`, `size = 0`, `copies = 0`.

| Lần thêm | size | capacity | copies |
|---:|---:|---:|---:|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 2 | 1 |
| 3 | 3 | 4 | 3 |
| 4 | 4 | 4 | 3 |
| 5 | 5 | 8 | 7 |
| 6 | 6 | 8 | 7 |
| 7 | 7 | 8 | 7 |
| 8 | 8 | 8 | 7 |
| 9 | 9 | 16 | 15 |

**Tổng số lần chép khi thêm n thuốc:**

Khi mở rộng, số phần tử được chép lần lượt là:

`1 + 2 + 4 + 8 + ...`

Đây là cấp số nhân có công bội 2.

Với n phần tử, tổng số lần chép nhỏ hơn `2n`, do đó tổng số lần chép có độ phức tạp O(n).

Mặc dù một lần mở rộng có thể phải chép nhiều phần tử, nhưng việc mở rộng không xảy ra sau mỗi lần thêm. Vì vậy, chi phí trung bình của thao tác thêm thuốc là O(1).

## 4. Tìm theo mã và Big-O

| Thao tác | Big-O | Lý do |
|---|---|---|
| `append()` không mở rộng | O(1) | Gán thuốc vào ô trống tiếp theo bằng chỉ số |
| `append()` có mở rộng | O(n) | Tạo vùng mới và chép toàn bộ phần tử cũ |
| `append()` trung bình | O(1) | Mảng tăng gấp đôi nên số lần chép được phân bổ qua nhiều lần thêm |
| `find()` mã ở đầu | O(1) | Chỉ cần so sánh phần tử đầu tiên |
| `find()` mã ở cuối | O(n) | Phải duyệt gần hết danh sách |
| `find()` không có mã | O(n) | Phải kiểm tra toàn bộ thuốc |
| `items()` | O(n) | Duyệt từ vị trí 0 đến `size - 1`, bỏ qua các ô trống |

**Số lần so sánh của `find()`:**

- Mã ở đầu: 1 lần so sánh.
- Mã ở cuối: n lần so sánh.
- Không tìm thấy: n lần so sánh.

**Kết luận:**

Mảng động giúp việc thêm thuốc ở cuối danh sách nhanh với chi phí trung bình O(1). Khi cần tìm thuốc theo mã, chương trình sử dụng tìm kiếm tuyến tính O(n). Việc quản lý `size`, `capacity` và `copies` giúp theo dõi chính xác dung lượng và chi phí sao chép của mảng.
