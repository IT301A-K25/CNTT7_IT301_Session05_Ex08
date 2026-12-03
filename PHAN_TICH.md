# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch

Với list `["A", "B", "C", "D", "E", "F"]` ($n = 6$):

| Thao tác | Tham chiếu phải dịch | Số lượng | Mã hiện tại |
|---|---|---|---|
| `pop(0)` | `B`, `C`, `D`, `E`, `F` (dồn trái 1 vị trí) | 5 | 6 (`n - i = 6 - 0`) |
| `pop(5)` | Không có | 0 | 1 (`n - i = 6 - 5`) |
| `insert(0, x)` | `A`, `B`, `C`, `D`, `E`, `F` (dồn phải 1 vị trí) | 6 | 5 (`n - i - 1 = 6 - 0 - 1`) |
| `insert(6, x)` | Không có | 0 | -1 (`n - i - 1 = 6 - 6 - 1`) |

- **So sánh với mã hiện tại:**
  - Với `pop(i)`: công thức đúng là `n - i - 1`, nhưng mã hiện tại viết `n - i` (thừa 1, quên trừ phần tử bị lấy ra).
  - Với `insert(i, x)`: công thức đúng là `n - i`, nhưng mã hiện tại viết `n - i - 1` (thiếu 1).

## 2. pop(-1)

- **Cách mã hiện tại tính:** Mã hiện tại kiểm tra `-n <= i < n` hợp lệ nhưng không quy đổi chỉ số âm sang chỉ số dương, nên tính trực tiếp `n - i = 6 - (-1) = 7`.
- **Cách sửa:** Chỉ số `-1` phải được đổi thành `i + n = -1 + 6 = 5` trước khi áp công thức `n - i - 1 = 6 - 5 - 1 = 0`.

## 3. insert(99, x)

- **Vì sao ra số âm:** Mã hiện tại kẹp `i = 99` về `n = 6`, nhưng sau đó lại áp công thức sai `n - i - 1 = 6 - 6 - 1 = -1`.
- **Kẹp chỉ số rồi áp công thức đúng:** Khi `i = 99 > n`, kẹp `i = n = 6`. Áp công thức đúng `n - i = 6 - 6 = 0`. (Tương tự, nếu `i` âm sau khi cộng `n` vẫn `< 0` thì kẹp về `0`).

## 4. queue_cost: vì sao gấp đôi; công thức đóng

- **Vì sao gấp đôi:** Mã hiện tại dùng `k * shift_cost("pop", n, 0)`, tức là giả sử mỗi lần `pop(0)` hàng vẫn giữ nguyên độ dài `n` (và còn bị lỗi `shift_cost("pop", n, 0)` trả về `n` thay vì `n - 1`), nên với `k = n` cho ra $n^2$. Thực tế sau mỗi lần lấy, hàng ngắn đi 1 người: lần thứ $t$ ($0 \le t < k$) chỉ dịch $n - t - 1$ tham chiếu.
- **Công thức đóng khi $k = n$:**
  $$\sum_{t=0}^{n-1} (n - t - 1) = (n - 1) + (n - 2) + \dots + 0 = \frac{n(n - 1)}{2}$$
  So với $n^2$ của mã cũ, kết quả cũ lớn hơn khoảng gấp đôi ($\frac{n^2}{n(n-1)/2} \approx 2$).

## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()

- **Phục vụ bằng `pop(0)`:**
  - Tổng số tham chiếu phải dịch: $\frac{200000 \times 199999}{2} = 19.999.900.000$ (~20 tỷ).
  - Độ phức tạp: $O(n^2)$.
- **Đảo hàng một lần (`reverse()`) rồi phục vụ bằng `pop()`:**
  - Đảo list tại chỗ tốn khoảng $n / 2$ lần hoán đổi ($O(n)$), tương đương ~100.000 cặp (200.000 lần ghi tham chiếu).
  - Mỗi lần `pop()` ở cuối list dịch `0` tham chiếu, $n$ lần `pop()` tốn $O(n)$ thời gian và 0 lần dịch tham chiếu.
  - Tổng độ phức tạp: $O(n)$, nhanh hơn hàng trăm nghìn lần so với $O(n^2)$ của `pop(0)`.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| List rỗng: `shift_cost("pop", 0, 0)` | `ValueError("chỉ số không hợp lệ")` | `ValueError("chỉ số không hợp lệ")` |
| Chỉ số `-n`: `shift_cost("pop", 6, -6)` | `5` | `5` |
| `insert` chỉ số rất âm: `shift_cost("insert", 6, -99)` | `6` | `6` |
| `k` lớn hơn `n`: `queue_cost(5, 9)` | `10` | `10` |
