# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| **Số đơn** | **n_orders // size** | **Số trang đúng** |
| ---------- | -------------------- | ----------------- |
| 6          | 6 // 3 = 2           | 2                 |
| 7          | 7 // 3 = 2           | 3                 |
| 0          | 0 // 3 = 0           | 0                 |

Công thức làm tròn lên:

```python
(n_orders + size - 1) // size
```

Giải thích: Công thức này giúp tính đủ số trang, kể cả trang cuối không có đủ `size` đơn hàng.

## 2. start của trang 1 và công thức đúng

Code hiện tại:

```python
start = page * size
```

Với trang 1 và size = 3:

```python
start = 1 * 3 = 3
```

Đây là lỗi vì đơn mới nhất nằm ở vị trí 0 trong danh sách đảo ngược `newest_first`.

Công thức đúng:

```python
start = (page - 1) * size
```

Với trang 1:

```python
start = (1 - 1) * 3 = 0
```

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

Trang 0 vẫn hiện đơn vì Python cho phép sử dụng chỉ số âm và lát cắt hợp lệ. Code hiện tại không kiểm tra số trang trước khi lấy dữ liệu.

Cần kiểm tra:

```python
if page < 1 or page > total_pages(len(orders), size):
    return []
```

Nếu trang nhỏ hơn 1 hoặc lớn hơn tổng số trang thì trả về danh sách rỗng.

## 4. Bộ nhớ phụ của orders[::-1]

Lệnh:

```python
newest_first = orders[::-1]
```

Tạo một danh sách mới chứa toàn bộ phần tử theo thứ tự ngược lại.

Với khách có 50.000 đơn hàng, lệnh này tạo thêm 50.000 phần tử.

Vì vậy:
- Số phần tử được sao chép: 50.000.
- Bộ nhớ phụ: O(n).
- Không phù hợp khi danh sách đơn hàng có kích thước lớn.

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

Đơn mới nhất của trang `page` nằm ở vị trí:

```python
index = len(orders) - 1 - (page - 1) * size
```

Với 7 đơn hàng, size = 3, page = 2:

```python
index = 7 - 1 - (2 - 1) * 3
index = 3
```

Danh sách ban đầu:

```python
["DH8001", "DH8002", "DH8003", "DH8004",
 "DH8005", "DH8006", "DH8007"]
```

Bảng chạy tay:

| **Lượt** | **i** | **Đơn thêm vào kết quả** |
| -------- | ----- | ------------------------ |
| 1        | 3     | DH8004                   |
| 2        | 2     | DH8003                   |
| 3        | 1     | DH8002                   |

Kết quả:

```python
['DH8004', 'DH8003', 'DH8002']
```

Ta chỉ duyệt các vị trí cần thiết và tạo list chứa đúng số đơn của trang, không sao chép toàn bộ danh sách ban đầu.

## 6. Bảng độ phức tạp

|               | **Thời gian** | **Bộ nhớ phụ** |
| ------------- | ------------- | -------------- |
| Trước khi sửa | O(n + size)   | O(n + size)    |
| Sau khi sửa   | O(size)       | O(size)        |

Trong đó:
- n: Tổng số đơn hàng.
- size: Số đơn hàng trên mỗi trang.

Giải thích:
- Trước khi sửa: `orders[::-1]` tạo bản sao toàn bộ danh sách, tốn O(n) thời gian và O(n) bộ nhớ; sau đó còn tạo list kết quả có tối đa size phần tử.
- Sau khi sửa: Duyệt trực tiếp bằng chỉ số, chỉ tạo list kết quả chứa tối đa size đơn hàng, không tạo bản sao toàn bộ danh sách.

**Kết luận:** Code sau khi sửa đáp ứng yêu cầu phân trang, hiển thị đơn mới nhất trước, kiểm tra số trang hợp lệ và tối ưu bộ nhớ phụ từ O(n) xuống O(size).