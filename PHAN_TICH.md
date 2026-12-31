# Phân tích lỗi: trung bình trượt lượt tìm kiếm

## 1. Chạy tay mã hiện tại (k = 3)

Với `counts = [40, 55, 70, 120, 90, 60, 30, 85]` và `k = 3`, ban đầu `total = sum(counts[:3]) = 40 + 55 + 70 = 165`.

| i | counts[i] | total sau vòng | Tổng đúng của cửa sổ |
|---|---|---|---|
| 3 | 120 | 165 + 120 = 285 | 55 + 70 + 120 = 245 |
| 4 | 90 | 285 + 90 = 375 | 70 + 120 + 90 = 280 |
| 5 | 60 | 375 + 60 = 435 | 120 + 90 + 60 = 270 |
| 6 | 30 | 435 + 30 = 465 | 90 + 60 + 30 = 180 |
| 7 | 85 | 465 + 85 = 550 | 60 + 30 + 85 = 175 |

## 2. Lỗi làm tổng chỉ tăng

- **Dòng gây lỗi:** Dòng 6 trong hàm `window_sums` của `luot_tim_kiem.py`:
  `total += counts[i]`
- **Vi phạm bước nào:** Trái với **Bước 3 (B3)** của giải thuật (*"cộng giờ mới và trừ giờ vừa ra khỏi cửa sổ"*).
- **Giờ nào đáng lẽ phải được trừ ở vòng `i = 3`?** Đó là `counts[i - k] = counts[3 - 3] = counts[0] = 40`.

## 3. Vì sao k = 8 vẫn đúng

- Với `k = 8` (bằng đúng độ dài `len(counts) = 8`), `range(8, 8)` là rỗng nên vòng lặp `for` **không chạy lần nào**. Hàm chỉ tính `total = sum(counts[:8]) = 550` rồi trả về `[550]`, dẫn đến trung bình là `550 / 8 = 68.75` (in ra `68.8`).
- **Bài học về chọn dữ liệu thử:** Chỉ kiểm thử với trường hợp biên `k = n` không hề kích hoạt vòng lặp trượt cửa sổ. Dữ liệu thử cần đa dạng, bao phủ cả trường hợp thông thường (`1 < k < n`) để vòng lặp thực sự chạy, lẫn các trường hợp biên (`k = 1`, `k = n`, `k > n`, `k <= 0`).

## 4. k lớn hơn số giờ

- **Với `k = 9`, mã hiện tại trả về gì và vì sao?** Trả về `[550]` (nên `average_line` in ra `550 / 9 = 61.1`). Do hàm thiếu điều kiện kiểm tra `k > len(counts)`, biểu thức `counts[:9]` vẫn lấy toàn bộ 8 phần tử có sẵn, và vòng lặp `range(9, 8)` không chạy nên `[550]` bị trả về.
- **Theo đặc tả phải trả về gì?** Phải trả về danh sách rỗng `[]` (để `average_line` in `(không đủ dữ liệu)`).
- **Vì sao `[]` hợp lý hơn báo lỗi?** Vì dữ liệu ít hơn `k` giờ là một tình huống nghiệp vụ bình thường (ví dụ quán mới mở hoặc chưa đủ giờ thống kê), không phải lỗi đầu vào sai. Trả về `[]` giúp biểu đồ hiển thị trạng thái *(không đủ dữ liệu)* một cách êm ái thay vì làm sập chương trình.

## 5. k = 0

- **Lỗi `ZeroDivisionError` phát sinh ở hàm nào?** Phát sinh ở hàm `moving_average` tại dòng `[total / k for total in window_sums(counts, k)]`.
- **Vì sao nên báo `ValueError` ngay trong `window_sums`?** Vì `k <= 0` là tham số không hợp lệ ngay từ bước tạo cửa sổ (`window_sums`). Kiểm tra và ném lỗi `ValueError("k phải lớn hơn 0")` sớm (fail-fast) giúp báo đúng bản chất lỗi đầu vào, ngăn lỗi lan sang các hàm tính toán phía sau như `moving_average` và đảm bảo các nơi gọi trực tiếp `window_sums` cũng được bảo vệ.

## 6. Chạy tay sau khi sửa (k = 3)

Với `counts = [40, 55, 70, 120, 90, 60, 30, 85]` và `k = 3`:
- Cửa sổ 0 (giờ 0, 1, 2): `40 + 55 + 70` = **165** (TB: `55.0`)
- Cửa sổ 1 (giờ 1, 2, 3): `165 + 120 - 40` = **245** (TB: `81.7`)
- Cửa sổ 2 (giờ 2, 3, 4): `245 + 90 - 55` = **280** (TB: `93.3`)
- Cửa sổ 3 (giờ 3, 4, 5): `280 + 60 - 70` = **270** (TB: `90.0`)
- Cửa sổ 4 (giờ 4, 5, 6): `270 + 30 - 120` = **180** (TB: `60.0`)
- Cửa sổ 5 (giờ 5, 6, 7): `180 + 85 - 90` = **175** (TB: `58.3`)

Trung bình cao nhất là **93.3** (tổng 280 lượt), nằm ở ba giờ **giờ 2, giờ 3, giờ 4** (`[70, 120, 90]`).

## 7. Số phép tính và độ phức tạp

Với $n = 200.000$ giờ và $k = 50.000$ (có $n - k + 1 = 150.001$ cửa sổ):
- **Cách tính lại từ đầu (`sum` mỗi cửa sổ):** Mỗi cửa sổ cần $k - 1 \approx 50.000$ phép cộng. Tổng cộng khoảng $150.001 \times 50.000 \approx 7,5 \times 10^9$ (7,5 tỷ) phép cộng. Độ phức tạp thời gian: $O(n \cdot k)$.
- **Cửa sổ trượt:** Cửa sổ đầu cần $k - 1 = 49.999$ phép cộng. Mỗi cửa sổ tiếp theo ($150.000$ cửa sổ) cần đúng 1 phép cộng và 1 phép trừ (2 phép tính). Tổng cộng khoảng $49.999 + 150.000 \times 2 \approx 350.000$ phép cộng/trừ (xấp xỉ $2n - k$). Độ phức tạp thời gian: $O(n)$.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `counts = [40, 55, 70, 120, 90, 60, 30, 85]`, `k = 1` | `[40, 55, 70, 120, 90, 60, 30, 85]` (`TB 1 giờ: 40.0 55.0 70.0 120.0 90.0 60.0 30.0 85.0`) | `TB 1 giờ: 40.0 55.0 70.0 120.0 90.0 60.0 30.0 85.0` |
| `counts = [40, 55, 70, 120, 90, 60, 30, 85]`, `k = 8` (`k = n`) | `[550]` (`TB 8 giờ: 68.8`) | `TB 8 giờ: 68.8` |
| `counts = [40, 55, 70, 120, 90, 60, 30, 85]`, `k = 9` (`k = n + 1`) | `[]` (`TB 9 giờ: (không đủ dữ liệu)`) | `TB 9 giờ: (không đủ dữ liệu)` |
| `counts = []`, `k = 1` (dãy rỗng) | `[]` (`TB 1 giờ: (không đủ dữ liệu)`) | `TB 1 giờ: (không đủ dữ liệu)` |
| `counts = [40, 55, 70, 120, 90, 60, 30, 85]`, `k = 0` | `ValueError: k phải lớn hơn 0` | `Lỗi: k phải lớn hơn 0` |
```[cite: 5, 6, 7]