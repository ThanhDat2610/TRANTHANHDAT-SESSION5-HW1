# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử và điểm | Lựa chọn `"1"` (`str`), sử dụng `bills` (`list[int]`) | Từng dòng `<stt>. <tiền>` (ví dụ `1. 45.000đ`), cuối cùng `Điểm: <p> - Hạng: <hạng>` | Bẫy 1 (rỗng): `Chưa có hóa đơn nào.`<br>Bẫy 2 (`< 10.000đ`): cộng `0` điểm; đúng `10.000đ`: cộng `1` điểm |
| 2. Thêm hóa đơn | Lựa chọn `"2"` (`str`), số tiền `amount_text` (`str` biểu diễn `int` trong `[1000, 5000000]`) | `Đã thêm hóa đơn <tiền>. Điểm mới: <p>.` | Bẫy 3 (ngoài `1.000–5.000.000` hoặc không phải số nguyên): `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000` (lịch sử giữ nguyên) |
| 3. Đếm hóa đơn lớn | Lựa chọn `"3"` (`str`), ngưỡng `threshold_text` (`str` biểu diễn số nguyên dương `> 0`) | `Có <k> hóa đơn từ <ngưỡng> trở lên.` (tính cả hóa đơn bằng ngưỡng) | Bẫy 1 (rỗng): `Có 0 hóa đơn từ <ngưỡng> trở lên.`<br>Bẫy 3 (không phải số nguyên dương): `Lỗi: Ngưỡng phải là số nguyên dương` |
| 4. Hóa đơn lớn nhất | Lựa chọn `"4"` (`str`), sử dụng `bills` (`list[int]`) | `Hóa đơn lớn nhất: <tiền>` | Bẫy 1 (rỗng, `largest` trả `None`): `Chưa có hóa đơn nào.` |
| 5. Thoát | Lựa chọn `"5"` (`str`) | `Cảm ơn quý khách. Hẹn gặp lại!` và dừng chương trình | — |
| Nhập menu sai | Chuỗi bất kỳ khác `"1"`..`"5"` (`str`) | — | Bẫy 4: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

```text
1. Khởi tạo bills = make_bills() (bản sao lịch sử mẫu).
2. Lặp vô hạn:
   a. In menu chính (show_menu()).
   b. Đọc choice = input("Chọn chức năng (1-5): ").strip().
   c. Nếu choice == "1": gọi show_history(bills).
      - Nếu bills rỗng -> in "Chưa có hóa đơn nào."
      - Ngược lại -> in từng dòng "<stt>. <money(bill)>", tính total_points(bills) và in "Điểm: <p> - Hạng: <tier(p)>".
   d. Nếu choice == "2": đọc số tiền, gọi add_bill(bills, amount_text).
      - Hợp lệ -> in "Đã thêm hóa đơn <money(amount)>. Điểm mới: <total_points(bills)>."
      - Bắt ValueError -> in "Lỗi: <thông báo>".
   e. Nếu choice == "3": gọi count_menu(bills), đọc ngưỡng.
      - Không phải số nguyên dương -> in "Lỗi: Ngưỡng phải là số nguyên dương".
      - Hợp lệ -> gọi count_big(bills, threshold), in "Có <k> hóa đơn từ <money(threshold)> trở lên."
   f. Nếu choice == "4": lấy max_bill = largest(bills).
      - Nếu None -> in "Chưa có hóa đơn nào."
      - Ngược lại -> in "Hóa đơn lớn nhất: <money(max_bill)>".
   g. Nếu choice == "5": in "Cảm ơn quý khách. Hẹn gặp lại!" và thoát vòng lặp.
   h. Trường hợp khác: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `total_points(bills)` | `len(bills) == 0` trả về `0` | `(bills[0] // 10000) + total_points(bills[1:])` | Mỗi lần gọi giảm độ dài `bills` đi 1 (`bills[1:]`), danh sách hữu hạn nên chắc chắn về `[]` |
| `count_big(bills, threshold)` | `len(bills) == 0` trả về `0` | `(1 nếu bills[0] >= threshold else 0) + count_big(bills[1:], threshold)` | Mỗi lần gọi cắt bỏ phần tử đầu nên độ dài giảm 1, chắc chắn chạm `[]` |
| `largest(bills)` | `len(bills) == 0` trả về `None`; `len(bills) == 1` trả về `bills[0]` | `largest_rest = largest(bills[1:])`, trả về giá trị lớn hơn giữa `bills[0]` và `largest_rest` | Mỗi lần gọi giảm độ dài `bills` đi 1, danh sách không rỗng sẽ chạm `len == 1` (rỗng dừng ngay ở `len == 0`) |

Chuỗi lời gọi của `total_points([45000, 120000, 59000])`:

```text
total_points([45000, 120000, 59000])
  = 4 + total_points([120000, 59000])
        = 12 + total_points([59000])
               = 5 + total_points([])
                     = 0
               <- 5 + 0 = 5
        <- 12 + 5 = 17
  <- 4 + 17 = 21
```

## 4. Hội viên có 5.000 hóa đơn

Khi hội viên có 5.000 hóa đơn, cả ba hàm đệ quy đều ném lỗi `RecursionError: maximum recursion depth exceeded`.

**Lý do:**
- Python đặt giới hạn độ sâu ngăn xếp lời gọi (call stack) mặc định là `1000` frame (`sys.getrecursionlimit()`). Mỗi hàm đệ quy trên đi sâu ~5.000 tầng lồng nhau nên vượt quá giới hạn này và bị ngắt.
- Ngoài ra, việc cắt lát `bills[1:]` ở mỗi bước tạo ra một bản sao list mới, khiến chi phí bộ nhớ và thời gian tăng lên $O(n^2)$ khi danh sách lớn.
