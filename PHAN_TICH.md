# Phân tích và thiết kế: sơ đồ ghế CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem sơ đồ ghế** | Không nhập thêm (`hall`: `list[list[str]]`) | Sơ đồ từng hàng `A..E` kèm `======MÀN HÌNH=====` và dòng `Còn trống <a>/<n> ghế` | - **Bẫy 1 (các hàng dùng chung):** đặt ghế hàng A chỉ đổi hàng A, không ảnh hưởng hàng B..E |
| **2. Đặt ghế** | `seat_text` (`str`, ví dụ `"a5"`, `"C5"`) | Chuyển ô thành `"X"`, in `Đã đặt ghế <GHẾ>.` | - **Bẫy 2 (sai dạng như `5B`, `CC5`, `""`):** `Lỗi: Ghế không hợp lệ`<br>- **Bẫy 2 (ngoài phòng như `F1`, `B11`, `A0`):** `Lỗi: Ghế ngoài phòng chiếu`<br>- **Bẫy 3 (đã có người đặt):** `Lỗi: Ghế <GHẾ> đã có người đặt` |
| **3. Hủy ghế** | `seat_text` (`str`, ví dụ `"c6"`, `"C6"`) | Chuyển ô thành `"."`, in `Đã hủy ghế <GHẾ>.` | - **Bẫy 2:** `Lỗi: Ghế không hợp lệ` hoặc `Lỗi: Ghế ngoài phòng chiếu`<br>- **Bẫy 3 (ghế đang trống):** `Lỗi: Ghế <GHẾ> chưa được đặt` |
| **4. Tìm ghế ngồi cùng nhau** | `count_text` (`str`, số nguyên `1..10`) | In `Gợi ý: <ghế đầu> đến <ghế cuối>` (ví dụ `Gợi ý: A5 đến A7`, `Gợi ý: B1 đến B10`) | - **Bẫy 4 (không đủ `k` ghế liền nhau):** `Không còn đủ ghế liền nhau.`<br>- **Bẫy 5 (ngoài `1..10` hoặc không phải số nguyên):** `Lỗi: Số người phải là số nguyên từ 1 đến 10` |
| **Menu & Thoát (5)** | `choice` (`str`, `"1"`–`"5"`) | Gọi chức năng 1–4; `"5"` in `Chúc quý khách xem phim vui vẻ!` và dừng | - **Bẫy 5 (menu sai như `"x"`, `"9"`, `""`):** `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

```text
HÀM main():
    hall <- make_sample_hall()
    LẶP VÔ HẠN:
        In menu chính (1-5)
        choice <- strip(input("Chọn chức năng (1-5): "))
        NẾU choice == "1":
            In render(hall)
            free, total <- free_count(hall)
            In "Còn trống <free>/<total> ghế"
        NGƯỢC LẠI NẾU choice == "2":
            seat_text <- input("Ghế (ví dụ C5): ")
            Thử seat_name <- book(hall, seat_text) -> In "Đã đặt ghế <seat_name>."
            Bắt ValueError err -> In "Lỗi: " + err
        NGƯỢC LẠI NẾU choice == "3":
            seat_text <- input("Ghế (ví dụ C5): ")
            Thử seat_name <- cancel(hall, seat_text) -> In "Đã hủy ghế <seat_name>."
            Bắt ValueError err -> In "Lỗi: " + err
        NGƯỢC LẠI NẾU choice == "4":
            count_text <- strip(input("Số người: "))
            Nếu không phải số nguyên từ 1 đến 10:
                In "Lỗi: Số người phải là số nguyên từ 1 đến 10"
            Ngược lại:
                block <- find_block(hall, int(count_text))
                Nếu block == None -> In "Không còn đủ ghế liền nhau."
                Ngược lại -> In "Gợi ý: <block[0]> đến <block[1]>"
        NGƯỢC LẠI NẾU choice == "5":
            In "Chúc quý khách xem phim vui vẻ!"
            THOÁT VÒNG LẶP
        NGƯỢC LẠI:
            In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Sơ đồ tham chiếu; kiểm chứng bằng is

### Cách sai: `hall_bad = [["."] * 3] * 2`
Toán tử `* 2` trên list ngoài **không nhân bản list con**, mà sao chép **cùng một tham chiếu** tới duy nhất một đối tượng list hàng `['.', '.', '.']`:

```text
hall_bad ─► [ ref_0 , ref_0 ]
                │       │
                └───┬───┘
                    ▼
             ['.', '.', '.']   (cả hall_bad[0] và hall_bad[1] trỏ cùng 1 list!)
```

Khi đặt `hall_bad[0][1] = "X"`, cả `hall_bad[0]` lẫn `hall_bad[1]` cùng biến đổi thành `['.', 'X', '.']`.

### Cách đúng: `hall_good = [["."] * cols for _ in range(rows)]` (`make_hall(2, 3)`)
Biểu thức `["."] * cols` được đánh giá mới ở mỗi vòng lặp `for _ in range(rows)`, tạo ra `rows` đối tượng list hoàn toàn độc lập:

```text
hall_good ─► [ ref_0 , ref_1 ]
                 │       │
                 ▼       ▼
        ['.', '.', '.'] ['.', '.', '.']   (mỗi hàng là 1 list riêng)
```

### Kiểm chứng bằng `is`
- Với `hall_bad = [["."] * 3] * 2`: `hall_bad[0] is hall_bad[1]` trả về **`True`** (dùng chung 1 list).
- Với `hall_good = make_hall(2, 3)`: `hall_good[0] is hall_good[1]` trả về **`False`** (2 list riêng biệt; sửa `hall_good[0][1] = "X"` không làm đổi `hall_good[1][1]`).

## 4. Công thức chỉ số và Big-O

**Công thức đổi tên ghế `"C5"` thành chỉ số `(row_idx, col_idx)` (tính từ `0`):**
Sau khi chuẩn hóa `clean = text.strip().upper()` (với `clean = "C5"`):
- Chỉ số hàng: `row_idx = ord(clean[0]) - ord("A")` $\implies$ `ord("C") - ord("A") = 67 - 65 = 2`.
- Chỉ số ghế: `col_idx = int(clean[1:]) - 1` $\implies$ `5 - 1 = 4`.
- Kết quả: `(2, 4)` (truy cập trực tiếp `hall[2][4]`).

| Thao tác | Big-O theo R, C | Lý do |
|---|---|---|
| **Đặt ghế (`book`)** | $O(1)$ | Quy đổi tên ghế sang `(row_idx, col_idx)` tốn $O(1)$ và truy cập/gán trực tiếp `hall[row_idx][col_idx]` mất thời gian hằng số $O(1)$. |
| **Đếm ghế trống (`free_count`)** | $O(R \cdot C)$ | Phải duyệt qua toàn bộ $R$ hàng, mỗi hàng $C$ ghế để đếm số ô có giá trị `"."`. |
| **Tìm khối ghế (`find_block`)** | $O(R \cdot C)$ | Duyệt mỗi hàng đúng 1 lượt từ trái sang phải, cập nhật biến đếm ghế trống liên tiếp `streak` tại mỗi ô trong tối đa $R \times C$ ô *(tốt nhất $O(k)$ nếu khối nằm ngay đầu hàng A)*. |
