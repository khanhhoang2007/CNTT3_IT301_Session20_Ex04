# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng             | Dữ liệu nhập (kiểu)                | Kết quả in ra khi hợp lệ                                                 | Thông báo trong các bẫy                                                                                    |
| --------------------- | ---------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| 1. Xem các bưu cục    | Không                              | Mỗi dòng: `<số>. <tên>: <n> bưu phẩm`                                    | Bưu cục rỗng in `0 bưu phẩm`                                                                               |
| 2. Nhận bưu phẩm      | Số bưu cục, mã, giờ (đều là chuỗi) | `Đã nhận <mã> tại bưu cục <tên>`                                         | Xem thứ tự lỗi bên dưới                                                                                    |
| 3. Xem bảng kê chung  | Không                              | Các dòng `<stt>. <giờ> \| <mã>` và `Tổng <n> bưu phẩm, <c> phép so sánh` | Không có bưu phẩm: `Tổng 0 bưu phẩm, 0 phép so sánh`                                                       |
| 4. Xem theo khung giờ | Giờ bắt đầu, giờ kết thúc (chuỗi)  | Các bưu phẩm trong khung, tính cả hai đầu                                | `Không có bưu phẩm trong khung giờ này`; `Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc`; giờ sai dạng |
| 5. Thoát              | Không                              | Dừng chương trình                                                        | Không                                                                                                      |

Thứ tự kiểm tra ở chức năng 2 (gặp lỗi đầu tiên thì dừng, in sau `Lỗi:`):

1. `Bưu cục phải từ 1 đến <k>`
2. `Mã bưu phẩm phải có dạng VP và 4 chữ số`
3. `Mã bưu phẩm đã có: <mã>`
4. `Giờ phải có dạng HH:MM từ 06:00 đến 21:00`
5. `Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>)`

Các bẫy:

| Bẫy                                     | Cách xử lý                                                           |
| --------------------------------------- | -------------------------------------------------------------------- |
| Cùng giờ ở nhiều bưu cục                | Bưu cục đứng trước đi trước (VP1001 trước VP1002)                    |
| Không có bưu cục, hoặc mọi bưu cục rỗng | Trả list rỗng, 0 phép so sánh                                        |
| Chỉ một bưu cục                         | Trả list mới, 0 phép so sánh                                         |
| Không sửa dữ liệu                       | Khi trộn chỉ đọc list cũ và ghi vào list mới                         |
| Bưu cục sai, mã và giờ cũng sai         | Chỉ báo lỗi bưu cục                                                  |
| 20 bưu cục, 40.000 bưu phẩm             | Trộn hai list đã xếp, không xếp lại, không dùng `sort()`, `sorted()` |

## 2. Luồng chương trình

```
Tạo dữ liệu mẫu
Lặp:
    In menu, đọc lựa chọn
    Nếu 1: in tên và số bưu phẩm từng bưu cục
    Nếu 2: đọc 3 dòng, gọi add_parcel
    Nếu 3: gọi merge_all, in bảng kê và tổng
    Nếu 4: đọc 2 giờ, gọi in_window, in kết quả
    Nếu 5: thoát
    Khác: báo lỗi lựa chọn
    Nếu có ValueError: in "Lỗi: ..." rồi lặp tiếp
```

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

Các bước của `merge_all`:

1. `result` là list rỗng, `total = 0`.
2. Lấy từng bưu cục theo thứ tự, trộn `result` (bên trái) với list của bưu cục (bên phải).
3. Trong `merge_two`: khi cả hai list còn phần tử, so giờ ở đầu hai list (1 phép so sánh). Nếu giờ bên trái `<=` giờ bên phải thì lấy bên trái, ngược lại lấy bên phải.
4. Một list hết thì chép nốt list còn lại (không tốn phép so sánh).
5. Cộng số phép so sánh vào `total`. Hết bưu cục thì trả `result`, `total`.

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[result = rỗng, total = 0]
    B --> C{Còn bưu cục?}
    C -- Không --> Z([Trả result, total])
    C -- Có --> D[left = result, right = bưu cục kế tiếp<br/>new = rỗng, i = 0, j = 0]
    D --> E{i và j còn trong list?}
    E -- Có --> F[total = total + 1]
    F --> G{"giờ left[i] <= giờ right[j]?"}
    G -- Có --> H["Thêm left[i] vào new, i = i + 1"]
    G -- Không --> I["Thêm right[j] vào new, j = j + 1"]
    H --> E
    I --> E
    E -- Không --> J[Chép phần còn lại vào new<br/>result = new]
    J --> C
```

Chạy tay trên dữ liệu mẫu (viết `giờ/mã`, mã bỏ chữ VP):

| Bước      | Kết quả sau khi trộn                                                                           | So sánh của bước | Tổng |
| --------- | ---------------------------------------------------------------------------------------------- | ---------------- | ---- |
| Cầu Giấy  | 07:10/1001, 08:40/1004, 10:05/1007                                                             | 0                | 0    |
| Hà Đông   | 07:10/1001, 07:10/1002, 08:40/1004, 09:00/1005, 10:05/1007                                     | 4                | 4    |
| Long Biên | 06:55/1003, 07:10/1001, 07:10/1002, 08:40/1004, 08:40/1006, 09:00/1005, 10:05/1007, 11:30/1008 | 7                | 11   |

Chi tiết bước Hà Đông:

| Lần so | Trái       | Phải       | Lấy                       |
| ------ | ---------- | ---------- | ------------------------- |
| 1      | 07:10/1001 | 07:10/1002 | 1001 (cùng giờ, lấy trái) |
| 2      | 08:40/1004 | 07:10/1002 | 1002                      |
| 3      | 08:40/1004 | 09:00/1005 | 1004                      |
| 4      | 10:05/1007 | 09:00/1005 | 1005                      |

Bên phải hết, chép nốt 1007.

## 4. Quy định cùng giờ

- `result` luôn chứa các bưu cục **đứng trước** và luôn được đặt bên **trái**.
- Điều kiện `<=` làm cho khi cùng giờ thì lấy bên trái, tức là lấy bưu cục đứng trước.
- Trong cùng một list, phần tử được lấy từ trái sang phải nên thứ tự cũ không đổi.
- Vì vậy lần in nào cũng ra cùng một thứ tự. Nếu dùng `<` thì cùng giờ sẽ lấy bên phải, tức là sai quy định.

## 5. Chi phí khi có k bưu cục

Mỗi bưu cục có m bưu phẩm. Ở lần trộn thứ i, `result` mới có i·m phần tử, tức là phải chép i·m phần tử.

Tổng = m + 2m + ... + km = m·k·(k+1)/2 ≈ k²·m/2.

Với k = 20, m = 2000: 420.000 lần chép.

**Cách tốn ít hơn (chỉ mô tả):** trộn theo từng cặp bưu cục đứng cạnh nhau (1 với 2, 3 với 4, ...), rồi lại trộn từng cặp kết quả, đến khi còn một list. Có khoảng log₂k vòng, mỗi vòng chép nhiều nhất k·m phần tử, tổng khoảng k·m·log₂k (nhiều nhất 200.000 với ví dụ trên). Phải ghép các list cạnh nhau và giữ list đứng trước ở bên trái để không sai quy định cùng giờ. Số phép so sánh khi đó có thể khác 11, nên bài này vẫn dùng trộn lần lượt như đề yêu cầu.
