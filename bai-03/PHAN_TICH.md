# Phân tích và thiết kế: khung giờ đông chuyến của Be

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả | Trường hợp biên / lỗi |
|---|---|---|---|
| Xem chuyến từng giờ | Không có | In mỗi giờ và số chuyến, sau đó in tổng số giờ | Dữ liệu mẫu có 24 giờ; không thay đổi danh sách |
| Khung đông nhất | k là số nguyên từ 1 đến n | In khung bắt đầu sớm nhất có tổng lớn nhất và tổng chuyến | k=1 chọn 8h khi 8h và 18h cùng 510; k=n chỉ có khung 0h-(n-1)h; k sai in lỗi quy định |
| Khung vắng nhất | k là số nguyên từ 1 đến n | In khung bắt đầu sớm nhất có tổng nhỏ nhất và tổng chuyến | Nếu bằng nhau giữ khung sớm nhất; k=n chỉ có một khung |
| Trung bình trượt | k là số nguyên từ 1 đến n | In trung bình từng khung, làm tròn 1 chữ số thập phân | k=n có một giá trị; k sai in lỗi quy định |
| Thoát | Không có | In `Tạm biệt!` và dừng | — |
| Lựa chọn menu | 1–5 | Chạy chức năng tương ứng | Giá trị khác in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và tiếp tục |

Các hàm nghiệp vụ nhận dữ liệu qua tham số, không gọi `input()` hoặc `print()`. `check_window` kiểm tra dữ liệu nhập; lỗi được in dưới dạng `Lỗi: Số giờ phải là số nguyên từ 1 đến n` và menu tiếp tục.

## 2. Luồng chương trình

Tạo danh sách chuyến mẫu, lặp hiện menu và đọc lựa chọn. Lựa chọn 1 in từng giờ. Lựa chọn 2–4 kiểm tra k rồi gọi hàm tương ứng và định dạng kết quả. Lỗi dữ liệu được bắt tại thao tác đó, sau đó quay lại menu. Lựa chọn 5 in lời chào và kết thúc.

Mã giả `window_sums`:

```text
nếu k < 1 hoặc k > số giờ: trả []
tính tổng khung đầu tiên gồm k giờ, đưa vào kết quả
với mỗi giờ mới từ k đến n - 1:
    tổng mới = tổng cũ + chuyến giờ mới - chuyến giờ vừa rời khung
    thêm tổng mới vào kết quả
trả kết quả
```

## 3. Các bước, lưu đồ của `window_sums`; chạy tay k = 3

1. Kiểm tra k hợp lệ; không hợp lệ thì trả danh sách rỗng.
2. Cộng k phần tử đầu để tạo khung bắt đầu ở giờ 0.
3. Mỗi lần dịch khung sang phải một giờ, cộng giờ mới vào và trừ giờ vừa rời đi.
4. Lưu tổng mỗi khung, không sửa `trips`.

| Khung | Giờ thêm vào | Giờ bỏ ra | Tổng |
|---|---:|---:|---:|
| 0h-2h (khung đầu) | — | — | 80 |
| 1h-3h | 3h: 10 | 0h: 40 | 50 |
| 2h-4h | 4h: 20 | 1h: 25 | 45 |
| 3h-5h | 5h: 60 | 2h: 15 | 90 |
| 4h-6h | 6h: 180 | 3h: 10 | 260 |

Với n giờ có `n - k + 1` khung khi `1 ≤ k ≤ n`. Nếu k lớn hơn n thì không tồn tại đoạn k giờ liên tiếp nằm trọn trong dữ liệu, nên không có khung và trả `[]`.

## 4. Số khung; dấu so sánh trong `busiest`

`busiest` chỉ cập nhật khi tổng mới `>` tổng tốt nhất; `quietest` chỉ cập nhật khi tổng mới `<` tổng tốt nhất. Dùng `>=` hoặc `<=` sẽ thay khung đang giữ bằng khung xuất hiện sau. Với k=1, giờ 8 và giờ 18 đều có 510 chuyến; phép so sánh nghiêm ngặt giữ kết quả 8h-8h.

## 5. Số phép cộng và Big-O

Vét cạn cộng lại k số cho từng khung: `k × (n-k+1) = 100.000 × 200.001 = 20.000.100.000` phép cộng số chuyến. Cách cửa sổ trượt tính khung đầu bằng 99.999 phép cộng, sau đó có 200.000 lượt dịch; mỗi lượt gồm một phép cộng số mới và một phép trừ số rời đi, tổng 499.999 phép toán cộng/trừ. Cả hai đều tạo 200.001 tổng.

Vét cạn có thời gian O(nk), bộ nhớ phụ O(1) nếu chỉ giữ một tổng tại một thời điểm. Cửa sổ trượt có thời gian O(n), bộ nhớ O(n-k+1) do trả danh sách tổng. `busiest`, `quietest` và `moving_average` hiện dùng danh sách tổng này nên cũng dùng O(n-k+1) bộ nhớ phụ.
