# Phân tích lỗi: kiểm tra bảng xếp hạng chuyến FUTA

## 1. Chạy tay mã hiện tại

Mã cũ dùng `range(len(ranking))`, lấy `ranking[k + 1]` và kiểm tra `a[1] >= b[1]`.

### Máy chủ A

Dữ liệu: FT101 (05:30, 250), FT103 (09:15, 250), FT110 (10:00, 275), FT108 (06:30, 290).

| k | Cặp được so | Điều kiện `a[1] >= b[1]` | Kết quả |
|---:|---|---|---|
| 0 | FT101 (250) và FT103 (250) | 250 >= 250: đúng | Trả sai ngay: FT101 đứng trước FT103 |

Hàm dừng ngay ở cặp đầu tiên, nên không xét các cặp còn lại. Đây là báo sai vì hai chuyến cùng giá được phép đứng theo giờ tăng dần; 05:30 đứng trước 09:15 là đúng.

### Tuyến một chuyến

Dữ liệu: `[("07:00", 310, "FT102")]`.

| k | Truy cập | Kết quả |
|---:|---|---|
| 0 | `ranking[0]` và `ranking[1]` | `ranking[1]` không tồn tại, phát sinh `IndexError` |

## 2. Dòng làm bảng đúng bị báo sai

Dòng gây lỗi:

```python
if a[1] >= b[1]:
```

Điều kiện này coi hai chuyến bằng giá là sai, trong khi đặc tả chỉ báo sai khi giá chuyến trước lớn hơn giá chuyến sau; nếu giá bằng nhau thì phải xét giờ khởi hành.

## 3. Dòng gây IndexError

Dòng gây lỗi:

```python
a, b = ranking[k], ranking[k + 1]
```

Vòng lặp `range(len(ranking))` cho phép `k` nhận cả chỉ số cuối cùng, nên `k + 1` vượt phạm vi list. Với list một chuyến, lỗi xảy ra ngay ở k = 0.

Máy chủ B và C không gặp IndexError trong mã cũ vì hàm đã return khi tìm thấy cặp vi phạm trước khi vòng lặp chạm đến chỉ số cuối. Máy chủ B return ở k = 0; máy chủ C return ở k = 1.

## 4. Vì sao chỉ đổi >= thành > chưa đủ?

Khi đổi thành `>`, hai chuyến cùng giá không còn bị báo sai chỉ vì bằng giá. Tuy nhiên, nếu chỉ so giá thì máy chủ B có hai chuyến giá 250 nhưng giờ 09:15 đứng trước 05:30 vẫn không bị phát hiện: `250 > 250` là sai.

Điều kiện còn thiếu là khi hai giá bằng nhau, phải so giờ khởi hành. Đồng thời phải sửa giới hạn vòng lặp để không truy cập vượt chỉ số.

Nếu chỉ đổi toán tử mà giữ `range(len(ranking))`, bảng không có cặp vi phạm cũng có thể đi đến phần tử cuối rồi phát sinh IndexError.

## 5. Điều kiện đúng bằng hai cách

### Cách 1: So sánh tuple

Vì mỗi chuyến có cấu trúc (giờ, giá, mã), khóa sắp xếp cần so là (giá, giờ):

```python
if (a[1], a[0]) > (b[1], b[0]):
    return "Sai ở vị trí %d: %s đứng trước %s" % (k + 1, a[2], b[2])
```

Python so sánh tuple theo thứ tự từ trái sang phải: so giá trước; chỉ khi giá bằng nhau mới so giờ.

### Cách 2: if lồng nhau

```python
if a[1] > b[1]:
    return "Sai ở vị trí %d: %s đứng trước %s" % (k + 1, a[2], b[2])
elif a[1] == b[1]:
    if a[0] > b[0]:
        return "Sai ở vị trí %d: %s đứng trước %s" % (k + 1, a[2], b[2])
```

### Chạy tay hai cách trên máy chủ B

Cặp đầu tiên:
- a = FT103, giờ 09:15, giá 250.
- b = FT101, giờ 05:30, giá 250.
- So giá: 250 bằng 250.
- So giờ: 09:15 lớn hơn 05:30.
- Kết luận: sai tại vị trí 1, FT103 đứng trước FT101.

Cả hai cách đều trả về: `Sai ở vị trí 1: FT103 đứng trước FT101`.

## 6. Các lỗi ảnh hưởng đến loại bảng

| Loại bảng | Ảnh hưởng của mã cũ |
|---|---|
| Bảng đúng có hai chuyến cùng giá | Có thể báo sai do dùng `>=` |
| Bảng sai giờ khi cùng giá | Có thể báo sai nhưng không xác định đúng quy tắc; nếu chỉ đổi thành `>` thì bỏ lọt |
| Bảng sai giá | Phát hiện được nếu gặp cặp giá giảm trước khi chạm cuối list |
| Bảng rỗng | Vòng lặp không chạy, trả Đúng thứ tự |
| Bảng một chuyến | Truy cập phần tử thứ hai không tồn tại, gây IndexError |

## 7. Số phép so sánh và độ phức tạp

Với n chuyến có n - 1 cặp kề nhau. Hàm có thể phải kiểm tra tối đa n - 1 cặp trước khi kết luận.

- Thời gian: O(n), vì mỗi cặp được xét tối đa một lần.
- Bộ nhớ phụ: O(1), vì chỉ dùng một số biến tham chiếu đến các tuple, không tạo list mới.
- Hàm có thể dừng sớm nếu phát hiện cặp sai.

So với cách dùng `sorted` rồi so sánh hai list:
- Xếp lại bằng `sorted` cần O(n log n) thời gian, sau đó so sánh tối đa O(n).
- `sorted` tạo list mới nên cần O(n) bộ nhớ phụ (không tính chi tiết bộ nhớ nội bộ của thuật toán sắp xếp).
- Cách kiểm tra cặp kề nhau trực tiếp nhanh hơn về bậc thời gian, dùng ít bộ nhớ hơn và không sửa bảng đầu vào.

## 8. Bốn bộ dữ liệu thử

| Trường hợp | Dữ liệu | Kết quả mong đợi | Kết quả thực tế |
|---|---|---|---|
| Bảng rỗng | `[]` | Đúng thứ tự | Đúng thứ tự |
| Hai chuyến trùng giá và giờ | `[("07:00", 310, "FT102"), ("07:00", 310, "FT112")]` | Đúng thứ tự | Đúng thứ tự |
| Cặp sai ở cuối | `[("05:00", 200, "FT1"), ("06:00", 250, "FT2"), ("08:00", 300, "FT3"), ("07:00", 275, "FT4")]` | Sai ở vị trí 3: FT3 đứng trước FT4 | Sai ở vị trí 3: FT3 đứng trước FT4 |
| Cặp sai ở đầu | `[("09:15", 250, "FT103"), ("05:30", 250, "FT101"), ("10:00", 275, "FT110")]` | Sai ở vị trí 1: FT103 đứng trước FT101 | Sai ở vị trí 1: FT103 đứng trước FT101 |

## Kết luận

Cần sửa hai điểm trong `check_ranking`:
1. Chỉ duyệt đến cặp kề nhau cuối cùng bằng `range(len(ranking) - 1)`.
2. So sánh khóa `(giá, giờ)` bằng `(a[1], a[0]) > (b[1], b[0])`.

Cách sửa này phát hiện đúng thứ tự giá và giờ, chấp nhận hai chuyến trùng cả giá lẫn giờ, xử lý được bảng rỗng và bảng một chuyến, đồng thời không thay đổi dữ liệu đầu vào.
