# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem danh mục | Không có | Các dòng sản phẩm theo thứ tự giá rồi mã, sau đó `Có n sản phẩm` | Danh mục rỗng in `Có 0 sản phẩm` |
| Lọc trong khoảng | Hai giá nguyên từ 0 đến 200.000.000 | Các sản phẩm có `giá từ <= giá <= giá đến`, kể cả hai đầu; cuối danh sách có số lượng | Giá từ lớn hơn giá đến: `Lỗi: Khoảng giá không hợp lệ: <từ> - <đến>`; khoảng hợp lệ nhưng không có sản phẩm: `Có 0 sản phẩm` |
| Lọc dưới mức | Một giá | Sản phẩm có giá nhỏ hơn hẳn mức nhập | Không có kết quả: `Có 0 sản phẩm`; giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000` |
| Lọc từ mức trở lên | Một giá | Sản phẩm có giá lớn hơn hoặc bằng mức nhập | Không có kết quả: `Có 0 sản phẩm`; giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000` |
| Gợi ý ngân sách | Một giá | Sản phẩm đắt nhất không vượt ngân sách và sản phẩm rẻ nhất vượt ngân sách | Thấp hơn mọi giá: gợi ý vừa túi tiền `không có`; cao hơn mọi giá: gợi ý vượt ngân sách `không có`; danh mục rỗng: cả hai `không có` |
| Thêm sản phẩm | Giá, mã NK kèm 4 chữ số, tên 1–40 ký tự | `Đã thêm <mã> ở vị trí <i>` (vị trí bắt đầu từ 1) | Giá, mã, tên sai hoặc mã trùng: in đúng thông báo `Lỗi: ...`, danh mục không đổi |
| Menu phụ / chính | Lựa chọn dạng chuỗi | Chạy chức năng hoặc quay lại / thoát | Chọn lọc sai: `Lỗi: Lựa chọn lọc phải từ 1 đến 4`; chọn menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

Khởi tạo danh mục và tập mã hiện có. Menu chính nhận lựa chọn: xem danh mục; vào menu lọc; nhập ngân sách để in hai gợi ý; nhập giá, mã, tên để thêm; hoặc thoát. Menu lọc nhận 1 để đọc hai đầu khoảng, 2 để lọc dưới giá, 3 để lọc từ giá trở lên, 4 để quay lại. Các thao tác nhập liệu bắt lỗi `ValueError` tại menu, in `Lỗi: ...` rồi tiếp tục vòng lặp. Hàm nghiệp vụ chỉ xử lý dữ liệu, không đọc hay in.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu

Danh mục sắp theo bộ `(giá, mã, tên)`. Dùng `bisect_left(catalog, (giá,))`: vì tuple `(giá,)` ngắn hơn mọi tuple sản phẩm bắt đầu cùng giá, nó đứng trước tất cả sản phẩm có giá đó. Bảng chỉ số Python (0-based) trên danh mục mẫu:

| Mốc | Kết quả `bisect_left(catalog, (mốc,))` | Ý nghĩa |
|---:|---:|---|
| 3.990.000 | 1 | Đầu nhóm giá 3.990.000 |
| 4.000.000 | 3 | Đầu tiên có giá lớn hơn hoặc bằng 4.000.000 |
| 8.990.000 | 4 | Đầu nhóm giá 8.990.000 |
| 9.000.000 | 6 | Đầu tiên có giá lớn hơn hoặc bằng 9.000.000 |

Lọc dưới giá `p`: `bisect_left(catalog, (p,))` là điểm cắt, lấy lát `catalog[:điểm_cắt]`. Lọc từ giá trở lên lấy `catalog[điểm_cắt:]`. Gợi ý ngân sách dùng mốc `(ngân sách + 1,)`; phần tử trước mốc là sản phẩm đắt nhất không quá ngân sách, phần tử tại mốc là sản phẩm rẻ nhất vượt ngân sách.

## 4. Mốc "giá đến + 1"

Để lấy cả sản phẩm giá đúng bằng `high`, điểm kết thúc cần đứng sau toàn bộ sản phẩm giá `high`. Giá là số nguyên nên mốc `(high + 1,)` đứng trước nhóm giá kế tiếp, do đó lát cắt `[bisect_left((low,)):bisect_left((high + 1,))]` bao gồm cả hai đầu. `bisect_right(catalog, (high,))` cho điểm chèn ngay trước các bộ `(high, mã, tên)`: tuple mốc ngắn `(high,)` không bằng các tuple sản phẩm và đứng trước chúng. Vì vậy lát cắt kết thúc tại điểm đó sẽ bỏ các sản phẩm đúng giá `high`. Mốc `high + 1` giải quyết đúng ranh giới bao gồm này.

## 5. Big-O

Mỗi mốc `bisect_left` tốn `O(log n)`. Lọc tạo lát cắt nên tổng thời gian là `O(log n + k)`, với `k` là số sản phẩm trả về; bộ nhớ cho kết quả là `O(k)`. Gợi ý dùng một phép tìm nhị phân và truy cập chỉ số, tốn `O(log n)` thời gian và `O(1)` bộ nhớ phụ. Thêm sản phẩm tìm vị trí bằng `bisect_left` trong `O(log n)`, nhưng chèn vào list có thể dịch chuyển `O(n)` phần tử; tổng thể `O(n)`. Chèn theo `(giá, mã)` đặt mã mới sau các mã nhỏ hơn trong cùng nhóm giá.
