### 1. Số tham chiếu phải dịch chuyển

Với danh sách A, B, C, D, E, F:

- `pop(0)`: Dịch 5 phần tử còn lại.
- `pop(5)`: Không cần dịch phần tử nào.
- `insert(0)`: Dịch 6 phần tử sang phải.
- `insert(6)`: Chèn cuối danh sách nên không cần dịch.

Mã cũ tính sai số phần tử phải dịch ở cả 4 trường hợp.

### 2. Lỗi pop tại chỉ số -1

Mã cũ giữ nguyên chỉ số -1 nên tính ra 7 lần dịch. Thực tế phải đổi -1 thành 5 (lấy -1 + 6). Sau đó tính lại, kết quả là 0 vì xóa phần tử cuối không cần dịch.

### 3. Lỗi insert tại chỉ số 99

Chỉ số 99 phải được giới hạn về 6 vì danh sách có 6 phần tử. Chèn vào cuối nên số lần dịch là 0, không phải -1 như kết quả của mã cũ.

### 4. Lỗi trong queue_cost

Mã cũ dùng độ dài hàng cố định cho mọi lần phục vụ nên tính chi phí cao hơn thực tế. Khi lấy từng người ra, số phần tử cần dịch cũng giảm dần.

Công thức đúng khi phục vụ hết hàng là:

`n * (n - 1) / 2`

Với 200.000 người, tổng số tham chiếu phải dịch là 19.999.900.000.

### 5. So sánh hai cách phục vụ

- Dùng `pop(0)`: Phải dịch chuyển phần tử sau mỗi lần lấy, tổng độ phức tạp O(n²).
- Đảo danh sách một lần rồi dùng `pop()` ở cuối: Chỉ tốn O(n) để đảo danh sách, các lần lấy sau không phải dịch phần tử.

Vì vậy, cách thứ hai phù hợp hơn khi hàng có nhiều người.

### 6. Kiểm tra dữ liệu

- List rỗng: `pop(0)` báo lỗi, `insert(0)` dịch 0 phần tử, `queue_cost(0, 3)` bằng 0.
- `pop(-6)` với 6 phần tử: Kết quả 5.
- `insert(-99)` với 6 phần tử: Kết quả 6.
- Với n = 5, k = 9: Tổng chi phí là 10.
