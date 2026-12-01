# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

Dòng lệnh gây lỗi trong hàm `top_prices` là:

```python
prices.sort(reverse=True)
```

Lệnh `sort()` sắp xếp trực tiếp trên danh sách ban đầu, làm thay đổi thứ tự giá niêm yết của gian hàng.

Cách sửa:

```python
ranked = sorted(prices, reverse=True)
return ranked[:k]
```

Hàm `sorted()` tạo ra một danh sách mới đã được sắp xếp, không làm thay đổi danh sách `prices` ban đầu.

Bộ nhớ phụ sau khi sửa là **O(n)** vì `sorted()` tạo thêm một danh sách chứa n phần tử.

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

Nếu viết:

```python
ranked = prices.sort(reverse=True)
return ranked[:k]
```

Chương trình sẽ xảy ra lỗi `TypeError`.

Nguyên nhân là phương thức `list.sort()` chỉ sắp xếp danh sách tại chỗ và trả về giá trị `None`, không trả về danh sách đã sắp xếp.

Do đó, biến `ranked` nhận giá trị `None` và không thể thực hiện thao tác cắt lát `ranked[:k]`.

Ngoài ra, lệnh `sort()` vẫn làm thay đổi danh sách `prices` ban đầu.

## 3. Bản sao trong average_price

Dòng lệnh:

```python
copy = prices[:]
```

Tạo ra một danh sách mới là bản sao của `prices`.

Với gian hàng có 100.000 sản phẩm, lệnh này tạo thêm 100.000 phần tử, gây tốn bộ nhớ không cần thiết.

Hàm `average_price` không cần tạo bản sao vì chỉ cần duyệt danh sách để tính tổng, không cần sửa đổi dữ liệu.

Cách sửa là duyệt trực tiếp `prices`:

```python
total = 0
for p in prices:
    total += p
```

- Trước khi sửa: Bộ nhớ phụ O(n).
- Sau khi sửa: Bộ nhớ phụ O(1).

## 4. ZeroDivisionError và cách sửa

Hàm `average_price([])` gây lỗi `ZeroDivisionError` vì danh sách rỗng có độ dài bằng 0.

Khi thực hiện phép chia:

```python
total / len(prices)
```

Chương trình sẽ thực hiện phép chia cho 0, gây ra lỗi.

Cách sửa:

```python
if not prices:
    return None
```

Cần kiểm tra danh sách rỗng trước khi tính trung bình. Nếu không có sản phẩm thì trả về `None`.

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

Lệnh:

```python
discounted = prices
```

Không tạo ra một danh sách mới.

Hai biến `discounted` và `prices` cùng tham chiếu đến một danh sách trong bộ nhớ. Vì vậy, khi thay đổi dữ liệu thông qua `discounted`, danh sách `prices` cũng bị thay đổi.

Lệnh trực tiếp làm giảm giá niêm yết là:

```python
discounted[i] = discounted[i] * (100 - percent) // 100
```

Lệnh này cập nhật giá trị của từng phần tử trong danh sách ban đầu, khiến toàn bộ giá niêm yết bị giảm 10%.

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

Có thể sửa hàm bằng cách tìm giá thấp nhất trước, sau đó tính giá sau giảm trực tiếp mà không cần tạo danh sách mới.

Code sửa:

```python
def cheapest_after_discount(prices, percent):
    if not prices:
        return None

    cheapest = min(prices)
    return cheapest * (100 - percent) // 100
```

Giải thích:

- `min(prices)` tìm giá thấp nhất trong danh sách.
- Tính giá sau giảm bằng công thức `cheapest * (100 - percent) // 100`.
- Không tạo danh sách mới.
- Không thay đổi bất kỳ phần tử nào trong `prices`.

Bộ nhớ phụ là O(1) vì chỉ sử dụng một biến đơn để lưu giá thấp nhất.

Không cần tạo danh sách giá sau giảm vì tất cả sản phẩm đều được giảm cùng một tỷ lệ phần trăm. Giá thấp nhất ban đầu sau khi giảm vẫn là giá thấp nhất sau giảm.

## 7. Bảng độ phức tạp sau khi sửa

| Hàm                       | Thời gian  | Bộ nhớ phụ |
| ------------------------- | ---------- | ---------- |
| `top_prices`              | O(n log n) | O(n)       |
| `average_price`           | O(n)       | O(1)       |
| `cheapest_after_discount` | O(n)       | O(1)       |

**Kết luận:**

Sau khi sửa, cả ba hàm đều không làm thay đổi danh sách giá niêm yết ban đầu. Hàm `average_price` và `cheapest_after_discount` chỉ sử dụng bộ nhớ phụ O(1), giúp tiết kiệm bộ nhớ khi xử lý gian hàng có số lượng sản phẩm lớn.
