# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

Với `prices = [259, 99, 149, 389, 129, 99, 459, 75, 199]` (`n = 9`) và `k = 3`:

| Lượt | min_index | List sau lượt |
|---|---|---|
| Ban đầu | — | `[259, 99, 149, 389, 129, 99, 459, 75, 199]` |
| `i = 0` | `7` (giá trị `75`) | `[75, 99, 149, 389, 129, 99, 459, 259, 199]` |
| `i = 1` | `1` (giá trị `99`) | `[75, 99, 149, 389, 129, 99, 459, 259, 199]` |
| `i = 2` | `5` (giá trị `99`) | `[75, 99, 99, 389, 129, 149, 459, 259, 199]` |

> Lưu ý: Ở lượt `i = 1`, vì điều kiện so sánh là `<` chặt (`prices[j] < prices[min_index]`), phần tử `99` tại chỉ số `5` không ghi đè `min_index = 1`.

**Vì sao kết quả `[75, 99, 99]` đúng mà trang shop vẫn bị lỗi?**

Sau 3 lượt, 3 phần tử đầu của list đúng là 3 giá nhỏ nhất theo thứ tự tăng dần nên `prices[:3]` trả về `[75, 99, 99]` đúng. Tuy nhiên, thuật toán đã hoán đổi **trực tiếp trên chính list `prices` gốc** được truyền vào (sắp xếp tại chỗ / in-place), làm xáo trộn thứ tự đăng bán của các sản phẩm trên trang shop (`259` bị đẩy xuống vị trí `7`, `149` bị đẩy xuống vị trí `5`, `75` và `99` bị đưa lên đầu).

## 2. Lỗi đổi list gốc

- **Dòng gây lỗi:** dòng `9` trong mã gốc:
  ```python
  prices[i], prices[min_index] = prices[min_index], prices[i]
  ```
  Do `prices` là list (kiểu khả biến / mutable) truyền vào theo tham chiếu, thao tác gán phần tử trên `prices` làm thay đổi trực tiếp list gốc bên ngoài hàm.
- **Cách sửa:** tạo một bản sao nông của list trước khi chạy Selection sort, ví dụ `data = prices.copy()` (hoặc `prices[:]`), rồi toàn bộ việc so sánh và hoán đổi thực hiện trên `data`, cuối cùng trả về `data[:limit]`. Như vậy vẫn dùng đúng giải thuật chạy tối đa `k` lượt Selection sort mà không làm đổi list `prices` gốc.

## 3. Lỗi với k âm

- **Với `k = -2`, vòng `for` chạy mấy lượt?**
  Chạy **0 lượt**, vì trong Python `range(-2)` là rỗng.
- **`prices[:-2]` trả về gì?**
  Trong Python, chỉ số âm trong lát cắt tính từ cuối list, nên `prices[:-2]` trả về toàn bộ các phần tử **trừ 2 phần tử cuối**.
  - Trong kịch bản chạy thử của mã gốc, biến `prices` đã bị lời gọi `cheapest_k(prices, 3)` trước đó sửa thành `[75, 99, 99, 389, 129, 149, 459, 259, 199]`, nên `prices[:-2]` trả về `[75, 99, 99, 389, 129, 149, 459]` (7 phần tử).
  - Kể cả nếu truyền list gốc chưa bị sửa `[259, 99, 149, 389, 129, 99, 459, 75, 199]`, `prices[:-2]` vẫn trả về 7 phần tử `[259, 99, 149, 389, 129, 99, 459]` thay vì `[]`.
- **Vì sao `k = 0` lại tình cờ đúng?**
  Vì `range(0)` chạy 0 lượt và lát cắt `prices[:0]` lấy từ đầu đến trước chỉ số `0`, trả về list rỗng `[]` đúng với đặc tả.
- **Cách sửa:** kiểm tra sớm ở đầu hàm `if k <= 0 or not prices: return []`.

## 4. Lỗi khi k lớn hơn số món

Với `prices = [120, 80, 95, 60]` (`n = 4`, chỉ số hợp lệ `0..3`) và `k = 10`:

- Lượt `i = 0` (`min_index = 3`): `[60, 80, 95, 120]`
- Lượt `i = 1` (`min_index = 1`): `[60, 80, 95, 120]`
- Lượt `i = 2` (`min_index = 2`): `[60, 80, 95, 120]`
- Lượt `i = 3` (`min_index = 3`, vòng trong `range(4, 4)` rỗng): `[60, 80, 95, 120]`
- **Lượt xảy ra lỗi:** lượt thứ 5 (`i = 4`).
- **Dòng xảy ra lỗi:** dòng `9` (`prices[i], prices[min_index] = prices[min_index], prices[i]`).
- **Vì sao:** khi `i = 4`, `min_index = 4`, vòng lặp trong `for j in range(5, 4)` rỗng nên không chạy thân vòng trong. Đến dòng `9`, Python đánh giá vế phải trước và truy cập `prices[min_index]` (tức `prices[4]`), vượt quá chỉ số hợp lệ lớn nhất là `3` nên phát sinh `IndexError: list index out of range`.
- **Cách sửa:** giới hạn số lượng phần tử lấy ra `limit = min(k, len(data))` và chỉ chạy vòng lặp tối đa `min(limit, len(data) - 1)` lượt (vì Selection sort trên `n` phần tử chỉ cần tối đa `n - 1` lượt; lượt cuối `i = n - 1` chỉ còn 1 phần tử nên đã đúng chỗ).

## 5. Số phép so sánh của k lượt

Với `n` món và `k` lượt ($0 < k \le n - 1$):

$$\text{Số phép so sánh} = (n - 1) + (n - 2) + \dots + (n - k) = k \cdot n - \frac{k(k + 1)}{2}$$

(Nếu $k \ge n$, hàm giới hạn tối đa $n - 1$ lượt nên số phép so sánh là $\frac{n(n - 1)}{2}$.)

Tính cho `n = 2.000`, `k = 5`:

- **Chạy `k = 5` lượt:**
  $$(2000 - 1) + (2000 - 2) + (2000 - 3) + (2000 - 4) + (2000 - 5) = 1999 + 1998 + 1997 + 1996 + 1995 = 9.985 \text{ phép so sánh}$$
- **Xếp cả list bằng Selection sort (`n - 1 = 1.999` lượt):**
  $$\frac{2000 \times 1999}{2} = 1.999.000 \text{ phép so sánh}$$
- **So sánh:** chạy 5 lượt ít hơn khoảng **200,2 lần** (chỉ bằng **~0,50%** số phép so sánh của việc sắp xếp cả list).

## 6. Khi nào chạy k lượt

- **Nên chạy `k` lượt Selection sort** khi `k` rất nhỏ so với `n` ($k \ll n$), ví dụ `n = 2.000`, `k = 3..6`. Khi đó chi phí là $O(k \cdot n)$ thay vì $O(n^2)$ của Selection sort toàn bộ (khi `k` là hằng số nhỏ, chi phí tăng tuyến tính theo `n`).
- **Có khi nào hai cách tốn như nhau không?**
  Có. Khi `k = n - 1` hoặc `k >= n`, cả hai cách đều phải chạy đủ `n - 1` lượt và tốn đúng $\frac{n(n - 1)}{2}$ phép so sánh. Ngoài ra, khi `k` khá lớn gần `n` (ví dụ $k = n/2$ đã tốn xấp xỉ `75%` số phép so sánh của toàn bộ Selection sort), việc chỉ chạy `k` lượt không còn tiết kiệm đáng kể nữa.

## 7. Bộ nhớ phụ

- **Bộ nhớ phụ sau khi sửa:** $O(n)$, vì hàm tạo bản sao `data = prices.copy()` dài `n` phần tử để không sửa list gốc (các biến chỉ số `i`, `j`, `min_index`, `limit` chỉ tốn $O(1)$; list kết quả trả về dài tối đa `k` phần tử nên là $O(k) \le O(n)$).
- **Ý tưởng giữ list gốc mà không chép cả list:**
  - Chỉ đọc `prices` và duy trì một cấu trúc phụ kích thước tối đa `k` (ví dụ: list `k` giá nhỏ nhất đã gặp luôn được giữ thứ tự, hoặc max-heap cỡ `k`) để cập nhật khi duyệt qua `prices` → không sửa `prices`, bộ nhớ phụ giảm xuống $O(k)$.
  - Hoặc giữ cách tìm min `k` lượt nhưng thay vì hoán đổi phần tử trong `prices`, lưu lại các **chỉ số đã chọn** vào một tập hợp/list cỡ `k` để bỏ qua ở các lượt sau → không sửa `prices`, bộ nhớ phụ là $O(k)$.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `prices = []`, `k = 3` (list rỗng) | `[]` | `[]` (list gốc: `[]`) |
| `prices = [259, 99, 149]`, `k = 0` (`k = 0`) | `[]` | `[]` (list gốc: `[259, 99, 149]`) |
| `prices = [259, 99, 149]`, `k = -2` (`k` âm) | `[]` | `[]` (list gốc: `[259, 99, 149]`) |
| `prices = [120, 80, 95, 60]`, `k = 10` (`k > n`) | `[60, 80, 95, 120]` | `[60, 80, 95, 120]` (list gốc: `[120, 80, 95, 60]`) |
| `prices = [150, 99, 99, 75, 99]`, `k = 4` (giá trùng nhau) | `[75, 99, 99, 99]` | `[75, 99, 99, 99]` (list gốc: `[150, 99, 99, 75, 99]`) |

Đã chạy kiểm chứng tự động:
- `python gia_tot.py` in đúng toàn bộ 5 dòng theo đặc tả, list gốc giữ nguyên thứ tự đăng bán.
- `pytest -q` đạt `5 passed` (tất cả 5 test đều xanh, gồm cả test ngẫu nhiên 300 lượt).
