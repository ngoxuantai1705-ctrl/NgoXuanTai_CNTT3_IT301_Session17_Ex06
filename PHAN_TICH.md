# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

Danh sách giá ban đầu gồm 9 phần tử (chỉ số từ `0` đến `8`):

`prices = [259, 99, 149, 389, 129, 99, 459, 75, 199]`

Thực hiện Selection Sort trong `k = 3` lượt (`i = 0, 1, 2`):

| Lượt | `i` | `min_index` | Thao tác đổi chỗ | List sau lượt |
|---|---|---|---|---|
| Ban đầu | — | — | Chưa đổi chỗ | `[259, 99, 149, 389, 129, 99, 459, 75, 199]` |
| Lượt 1 | `0` | `7` (giá trị `75`) | Đổi chỗ vị trí `0` (`259`) và `7` (`75`) | `[75, 99, 149, 389, 129, 99, 459, 259, 199]` |
| Lượt 2 | `1` | `1` (giá trị `99`) | Đổi chỗ vị trí `1` (`99`) với chính nó (không đổi) | `[75, 99, 149, 389, 129, 99, 459, 259, 199]` |
| Lượt 3 | `2` | `5` (giá trị `99`) | Đổi chỗ vị trí `2` (`149`) và `5` (`99`) | `[75, 99, 99, 389, 129, 149, 459, 259, 199]` |

**Chi tiết từng lượt:**
- **Lượt 1 (`i = 0`):** Bắt đầu với `min_index = 0` (`259`). So sánh lần lượt với các phần tử từ `j = 1` đến `8`: gặp `99` (`j = 1`) nhỏ hơn nên cập nhật `min_index = 1`; gặp `99` (`j = 5`) không nhỏ hơn hẳn (`99 < 99` là sai) nên giữ nguyên; gặp `75` (`j = 7`) nhỏ hơn nên cập nhật `min_index = 7`. Kết thúc lượt, đổi chỗ phần tử ở vị trí `0` và `7`.
- **Lượt 2 (`i = 1`):** Bắt đầu với `min_index = 1` (`99`). Duyệt `j = 2..8`, không có phần tử nào nhỏ hơn hẳn `99`, nên `min_index` vẫn là `1`. Đổi chỗ vị trí `1` với chính nó, danh sách giữ nguyên.
- **Lượt 3 (`i = 2`):** Bắt đầu với `min_index = 2` (`149`). Duyệt `j = 3..8`: tại `j = 4` có `129 < 149` nên `min_index = 4`; tại `j = 5` có `99 < 129` nên `min_index = 5`. Kết thúc lượt, đổi chỗ vị trí `2` (`149`) và `5` (`99`).
- **Kết quả lấy `[:3]`:** `[75, 99, 99]`.

---

## 2. Lỗi đổi list gốc

### Vì sao kết quả 3 giá thấp nhất đúng nhưng list gốc bị thay đổi?
- Trong Python, `list` là kiểu dữ liệu có thể thay đổi trực tiếp (mutable) và khi truyền `prices` vào hàm `cheapest_k(prices, k)`, tham số `prices` bên trong hàm **trỏ tới đúng cùng một đối tượng list** với biến `prices` ở bên ngoài (`if __name__ == "__main__":`).
- Sau 3 lượt Selection Sort, 3 phần tử nhỏ nhất (`75, 99, 99`) đã được đưa về 3 vị trí đầu `0, 1, 2` theo thứ tự tăng dần, nên câu lệnh `return prices[:3]` trả về đúng `[75, 99, 99]`.
- Tuy nhiên, vì toàn bộ quá trình đổi chỗ được thực hiện **ngay trên `prices`** (in-place), nên list `prices` gốc đại diện cho thứ tự đăng bán của trang shop cũng bị xáo trộn theo thành `[75, 99, 99, 389, 129, 149, 459, 259, 199]` thay vì giữ nguyên `[259, 99, 149, 389, 129, 99, 459, 75, 199]`.

### Dòng code gây thay đổi list gốc và cách khắc phục
- **Dòng code gây lỗi** (dòng 9 trong bản gốc `gia_tot.py`):
  ```python
  prices[i], prices[min_index] = prices[min_index], prices[i]
  ```
  Dòng lệnh gán trực tiếp vào các chỉ số của tham số `prices` làm biến đổi nội dung của list gốc bên ngoài hàm.
- **Cách khắc phục:** Tạo một bản sao của `prices` trước khi sắp xếp (ví dụ `copy_prices = prices.copy()` hoặc `copy_prices = list(prices)`), rồi chỉ thực hiện Selection Sort và cắt lát trả về trên bản sao `copy_prices`. Nhờ đó, list `prices` ban đầu hoàn toàn không bị thay đổi.

---

## 3. Lỗi với k âm (và trường hợp k = 0)

### Phân tích trường hợp `k = -2`
- **Số lượt vòng lặp:** Vòng lặp `for i in range(-2):` tạo ra dãy rỗng (vì mặc định `range(0, -2)` có `start = 0 >= stop = -2`), nên vòng lặp chạy **0 lượt**.
- **Kết quả của `prices[:-2]`:** Sau khi bỏ qua vòng lặp, hàm thực hiện `return prices[:-2]`. Trong Python, chỉ số cắt lát âm `-2` được hiểu là "lấy từ đầu list cho đến trước 2 phần tử cuối cùng" (tức là bỏ đi 2 phần tử cuối).
  - Trong file gốc (khi `prices` đã bị sửa bởi lần gọi `k = 3` trước đó), `prices[:-2]` trả về 7 phần tử: `[75, 99, 99, 389, 129, 149, 459]`.
  - Ngay cả khi `prices` chưa bị sửa, `prices[:-2]` vẫn trả về 7 phần tử `[259, 99, 149, 389, 129, 99, 459]`.
- **Hệ quả:** Khi `k = -2` do lỗi cấu hình, lẽ ra dải "Giá tốt" phải tắt và trả về `[]`, nhưng code cũ lại hiển thị gần như toàn bộ sản phẩm của shop và còn chưa được sắp xếp.

### Vì sao `k = 0` tình cờ cho kết quả đúng?
- Với `k = 0`:
  - `for i in range(0):` chạy **0 lượt** (dãy rỗng).
  - `return prices[:0]` cắt từ chỉ số `0` đến trước chỉ số `0`, nên luôn trả về list rỗng `[]`.
- Kết quả `[]` đúng theo mong đợi chỉ là do **tình cờ** khớp với hành vi của `range(0)` và slicing `[:0]`, chứ không phải do hàm đã kiểm tra điều kiện đầu vào `k <= 0`. Chính sự tình cờ này dễ che giấu lỗi thiếu bước kiểm tra biên cho trường hợp `k <= 0`, khiến lỗi chỉ bộc lộ rõ khi `k` mang giá trị âm.
- **Cách khắc phục:** Thêm điều kiện kiểm tra ngay đầu hàm:
  ```python
  if k <= 0 or not prices:
      return []
  ```

---

## 4. Lỗi khi k lớn hơn số món

Xét trường hợp `prices = [120, 80, 95, 60]` (có `len(prices) = 4`, các chỉ số hợp lệ là `0, 1, 2, 3`) và `k = 10`:

- Trong code gốc, vòng lặp ngoài viết `for i in range(k):`, tức `i` sẽ chạy lần lượt từ `0` đến `9`:
  - Với `i = 0, 1, 2`: các chỉ số đều nằm trong `[0, 3]`, vòng lặp tìm giá trị nhỏ nhất và đổi chỗ hoạt động bình thường.
  - Với `i = 3`: `min_index = 3`, vòng lặp trong `for j in range(4, 4):` không chạy (rỗng), lệnh `prices[3], prices[3] = prices[3], prices[3]` vẫn hợp lệ vì chỉ số `3` tồn tại.
  - **Đến lượt thứ 5 (`i = 4`):**
    1. Gán `min_index = 4`.
    2. Vòng lặp trong `for j in range(5, 4):` không chạy vì `5 >= 4`.
    3. Tới lệnh đổi chỗ `prices[i], prices[min_index] = prices[min_index], prices[i]`, Python cố truy cập `prices[4]`.
    4. Vì list chỉ có 4 phần tử (chỉ số lớn nhất là `3`), chương trình lập tức dừng đột ngột và ném ra ngoại lệ **`IndexError: list index out of range`**.
- **Cách khắc phục:** Giới hạn số lượt chạy và số phần tử trả về bằng `limit = min(k, len(copy_prices))`, sau đó chạy `for i in range(limit):` và trả về `copy_prices[:limit]`. Khi `k > len(prices)`, hàm chỉ sắp xếp tối đa `len(prices)` phần tử hiện có và trả về toàn bộ list đã sắp xếp tăng dần.

---

## 5. Số phép so sánh của k lượt

Giả sử danh sách có $n$ phần tử và ta chạy $k$ lượt Selection Sort (với $0 \le k \le n$).

### Công thức tổng quát
Ở mỗi lượt thứ $i$ ($i = 0, 1, \dots, k - 1$), vòng lặp trong `for j in range(i + 1, n):` thực hiện $n - 1 - i$ phép so sánh `copy_prices[j] < copy_prices[min_index]`:
- Lượt 1 ($i = 0$): $n - 1$ phép so sánh.
- Lượt 2 ($i = 1$): $n - 2$ phép so sánh.
- ...
- Lượt $k$ ($i = k - 1$): $n - k$ phép so sánh.

Tổng số phép so sánh sau $k$ lượt là tổng của cấp số cộng gồm $k$ số hạng:

$$S(n, k) = (n - 1) + (n - 2) + \dots + (n - k) = \frac{k(2n - k - 1)}{2} = k \cdot n - \frac{k(k + 1)}{2}$$

*(Lưu ý: Nếu $k = n$, lượt cuối cùng $i = n - 1$ có $n - n = 0$ phép so sánh, nên công thức trên vẫn cho đúng $\frac{n(n - 1)}{2}$.)*

### Tính với $n = 2.000$, $k = 5$
- Từng lượt: $1.999 + 1.998 + 1.997 + 1.996 + 1.995$.
- Áp dụng công thức:
  $$S(2.000, 5) = \frac{5 \times (2 \times 2.000 - 5 - 1)}{2} = \frac{5 \times 3.994}{2} = 5 \times 1.997 = 9.985 \text{ phép so sánh.}$$

### So sánh với việc sắp xếp toàn bộ list
- Khi sắp xếp toàn bộ list bằng Selection Sort ($n - 1 = 1.999$ lượt):
  $$S_{\text{toàn bộ}}(2.000) = \frac{n(n - 1)}{2} = \frac{2.000 \times 1.999}{2} = 1.999.000 \text{ phép so sánh.}$$
- **Nhận xét:**
  - Chạy $k = 5$ lượt chỉ cần **9.985** phép so sánh, ít hơn **1.989.015** phép so sánh so với sắp xếp toàn bộ.
  - Tỉ lệ: $\frac{1.999.000}{9.985} \approx 200{,}2$ lần (tức chạy 5 lượt chỉ tốn khoảng **0,5%** số phép so sánh của sắp xếp toàn bộ, nhanh hơn khoảng **200 lần**).

---

## 6. Khi nào chạy k lượt

- **Khi nào nên chạy `k` lượt:**
  - Khi $k$ **rất nhỏ so với $n$** ($k \ll n$), ví dụ shop có hàng nghìn sản phẩm ($n = 2.000$) nhưng chỉ cần lấy top $k = 3, 5, 10$ sản phẩm rẻ nhất cho dải "Giá tốt".
  - Khi đó, số phép so sánh xấp xỉ $k \cdot n$ (tăng tuyến tính theo $n$ khi $k$ nhỏ), tiết kiệm rất nhiều công sức so với $\frac{n^2}{2}$ của việc sắp xếp cả danh sách.
- **Khi nào hai cách có chi phí tương đương:**
  - Khi $k$ **gần bằng hoặc lớn hơn $n$** ($k \approx n$ hoặc $k \ge n - 1$): vì `limit = min(k, n)`, số lượt thực hiện gần như (hoặc đúng bằng) $n - 1$ lượt có so sánh, nên tổng số phép so sánh tương đương (hoặc bằng hệt) $\frac{n(n - 1)}{2}$.
  - Ngay cả khi $k$ bằng một nửa $n$ ($k = \frac{n}{2}$), số phép so sánh đã là $\frac{n}{2} \cdot \frac{3n - 2}{4} \approx \frac{3}{8}n^2$, chiếm tới **75%** số phép so sánh của sắp xếp toàn bộ ($\frac{1}{2}n^2$) — cả hai cách lúc này đều có chi phí bậc $O(n^2)$ và không còn chênh lệch đáng kể.

---

## 7. Bộ nhớ phụ

### Phân tích bộ nhớ phụ theo $n$
- Trong code gốc (đổi chỗ trực tiếp trên `prices`), thuật toán chỉ dùng một số lượng cố định các biến phụ (`i`, `j`, `min_index`), nên bộ nhớ phụ là **$O(1)$** (không phụ thuộc vào $n$), nhưng phải trả giá bằng việc làm thay đổi list gốc.
- Trong bản đã sửa, để bảo toàn list gốc, ta sao chép toàn bộ danh sách bằng `copy_prices = prices.copy()`. Bản sao này chứa đúng $n$ phần tử, nên bộ nhớ phụ cần dùng là **$O(n)$** (tỉ lệ thuận với độ dài list đầu vào). Khi $n$ rất lớn mà $k$ rất nhỏ, việc nhân đôi toàn bộ list có thể gây tốn bộ nhớ không cần thiết.

### Ý tưởng giữ list gốc mà không cần sao chép toàn bộ list
Có thể giữ nguyên tư duy cơ bản của Selection Sort (chỉ đọc `prices`, không đổi chỗ phần tử trong `prices`) để giảm bộ nhớ phụ từ $O(n)$ xuống **$O(k)$**:

- **Ý tưởng (lưu các chỉ số đã chọn):**
  1. Tạo hai list nhỏ ban đầu rỗng: `result = []` (lưu tối đa $k$ giá thấp nhất) và `chosen_indices = []` (lưu tối đa $k$ chỉ số của các phần tử đã chọn).
  2. Lặp `limit = min(k, len(prices))` lượt. Ở mỗi lượt, duyệt toàn bộ `j` từ `0` đến `n - 1` trên list gốc `prices`, bỏ qua các chỉ số `j` đã nằm trong `chosen_indices`, và tìm `min_index` có giá trị `prices[j]` nhỏ nhất trong các phần tử còn lại.
  3. Thêm `prices[min_index]` vào `result` và thêm `min_index` vào `chosen_indices`.
- **Đánh giá:**
  - List gốc `prices` chỉ được đọc, hoàn toàn không bị thay đổi.
  - Không cần sao chép toàn bộ $n$ phần tử; bộ nhớ phụ chỉ gồm `result` và `chosen_indices` có độ dài tối đa $k$, tức là **$O(k)$** (nhỏ hơn nhiều so với $O(n)$ khi $k \ll n$).
  - *(Lưu ý: Không dùng mảng đánh dấu `used = [False] * n` vì mảng đó lại tốn $O(n)$ bộ nhớ; thay vào đó chỉ lưu tối đa $k$ chỉ số đã chọn, phù hợp khi $k$ nhỏ.)*

---

## 8. Bộ dữ liệu thử

Kiểm thử hàm `cheapest_k(prices, k)` sau khi sửa trên 5 bộ dữ liệu biên và đặc biệt (đồng thời xác nhận list gốc không thay đổi sau khi gọi hàm):

| Trường hợp | Dữ liệu (`prices`, `k`) | Kết quả mong đợi | Kết quả thực tế sau khi chạy | List gốc giữ nguyên? |
|---|---|---|---|---|
| 1. List rỗng | `prices = []`, `k = 3` | `[]` | `[]` | Có (`[]`) |
| 2. `k = 0` | `prices = [259, 99, 149, 75]`, `k = 0` | `[]` | `[]` | Có (`[259, 99, 149, 75]`) |
| 3. `k` âm | `prices = [259, 99, 149, 75]`, `k = -2` | `[]` | `[]` | Có (`[259, 99, 149, 75]`) |
| 4. `k` lớn hơn số phần tử | `prices = [120, 80, 95, 60]`, `k = 10` | `[60, 80, 95, 120]` | `[60, 80, 95, 120]` | Có (`[120, 80, 95, 60]`) |
| 5. Giá trị trùng nhau | `prices = [99, 259, 99, 75, 99, 149]`, `k = 4` | `[75, 99, 99, 99]` | `[75, 99, 99, 99]` | Có (`[99, 259, 99, 75, 99, 149]`) |
