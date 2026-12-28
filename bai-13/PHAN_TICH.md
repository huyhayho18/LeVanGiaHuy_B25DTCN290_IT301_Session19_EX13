# Phân tích và thiết kế: lịch sử đơn của khách

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `lower_bound`, `upper_bound` | `items: list`, `key: Callable`, `value: Any` | `int` (chỉ số biên đầu/sau nhóm) | Rỗng: `0`; ngoài biên: `len(items)` |
| `orders_of` | `orders: list[dict]`, `customer: str` | `list[str]` mã đơn theo thời gian | Không có / rỗng: `[]` |
| `orders_in_period` | `orders: list[dict]`, `customer`, `start`, `end: str` | `list[str]` mã đơn trong `[start, end)` | `start > end`: `Khoảng thời gian không hợp lệ: <start> - <end>`; rỗng: `[]` |
| `summary` | `orders: list[dict]`, `customer: str` | `<khach>: <k> đơn, đầu tiên <m1>, gần nhất <m2>` | Không có: `<khach>: không có đơn` |

## 2. Giải thuật hai hàm tìm và lưu đồ

- Khởi tạo `lo = 0`, `hi = len(items)`, `ket_qua = len(items)`.
- Lặp khi `lo < hi`: `mid = (lo + hi) // 2`.
  - Ở `lower_bound`: nếu `key(items[mid]) >= value`, ghi `ket_qua = mid`, `hi = mid`; ngược lại `lo = mid + 1`.
  - Ở `upper_bound`: chỉ khác ở điều kiện `key(items[mid]) > value`.
- Lưu đồ:
  `[lo, hi, ket_qua=n] -> [lo < hi?] --No--> [Trả ket_qua]`
  `       --Yes--> [mid=(lo+hi)//2] -> [điều kiện >= / > ?] --Yes--> [ket_qua=mid; hi=mid]`
  `                                                          --No--> [lo=mid+1]`

## 3. Chạy tay với "KH03"

Trên `ORDERS` (7 phần tử, chỉ số 0..6):
- `lower_bound(ORDERS, by_customer, "KH03")` -> `1` (đầu nhóm `KH03`).
- `upper_bound(ORDERS, by_customer, "KH03")` -> `4` (ngay sau nhóm `KH03`).
- Lát cắt `orders[1:4]` -> `GH322`, `GH507`, `GH611`.

## 4. Khóa tuple (mã khách, thời điểm)

Python so sánh tuple theo từng phần tử từ trái sang phải:
- Nếu `khach` khác nhau (ví dụ `KH02` vs `KH03`), so sánh `khach` đã quyết định thứ tự.
- Nếu `khach` bằng nhau, so sánh tiếp `luc` (`"YYYY-MM-DD HH:MM"`).
Nhờ đó `lower_bound(orders, by_customer_time, (customer, start))` tìm đúng biên dưới của khoảng `[start, end)` trong nhóm đơn của `customer`.

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `summary(ORDERS, "KH03")` (Bẫy 1) | `KH03: 3 đơn, đầu tiên GH322, gần nhất GH611` | Khớp |
| `orders_of(ORDERS, "KH04")` (Bẫy 2) | `[]` | Khớp |
| `orders_in_period(ORDERS, "KH03", "2026-12-01 00:00", "2026-12-02 10:05")` (Bẫy 3) | `["GH507"]` | Khớp |
| `orders_in_period(ORDERS, "KH03", "2026-12-03", "2026-12-01")` (Bẫy 3) | `Khoảng thời gian không hợp lệ: 2026-12-03 - 2026-12-01` | Khớp |
| `orders_of([], "KH01")` (Bẫy 4) | `[]` | Khớp |
| 200.000 đơn, 20.000 lượt `orders_of` (Bẫy 5) | `< 2s`, khớp duyệt lọc | Khớp (~0.88s) |

## 6. Độ phức tạp

- `lower_bound`, `upper_bound`: thời gian `O(log n)`, bộ nhớ phụ `O(1)`.
- `orders_of`, `orders_in_period`, `summary`: thời gian `O(log n + k)` (với `k` là số đơn khớp), bộ nhớ phụ `O(k)` cho danh sách kết quả.
- So với duyệt cả list `O(n)` cho mỗi cuộc gọi, tìm kiếm nhị phân theo khóa đáp ứng tốt 20.000 truy vấn trên 200.000 đơn.