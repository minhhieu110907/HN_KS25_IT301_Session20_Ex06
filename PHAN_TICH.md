# Phân tích và thiết kế: danh sách chờ nâng hạng Vietnam Airlines

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách ưu tiên | Chọn `"1"` (`str`) | Danh sách ưu tiên dạng `1. <mã> <tên> \| <hạng> \| <điểm> điểm \| <giờ>` (không sửa danh sách gốc) | Danh sách trống in `Lỗi: Danh sách chờ đang trống`; dữ liệu 30.000 khách xếp xong trong `< 2 giây` |
| 2. Thêm hành khách chờ | `code`, `name`, `tier_text`, `points_text`, `time_text` (`str`) | `Đã thêm <MÃ>` (chuẩn hóa mã viết hoa, hạng chuẩn trong `TIERS`) | Kiểm tra theo thứ tự: `Mã hành khách phải có dạng VN và 4 chữ số`, `Hành khách đã trong danh sách chờ: <mã>`, `Tên hành khách không được để trống`, `Hạng thẻ phải là một trong: Bạch kim, Vàng, Titan, Bạc, Thường`, `Điểm tích lũy phải là số nguyên từ 0 đến 10000000`, `Giờ check-in phải có dạng HH:MM` |
| 3. Cấp ghế Thương gia | `seats_text` (`str` số nguyên `1..n`) | `Được nâng hạng:` kèm danh sách $k$ khách đầu ưu tiên, rồi `Còn <m> hành khách chờ`; người còn lại giữ thứ tự đăng ký | Danh sách rỗng báo `Lỗi: Danh sách chờ đang trống`; số ghế ngoài `[1, n]` hoặc không phải số nguyên báo `Lỗi: Số ghế phải từ 1 đến <n>` |
| 4. Thoát / Khác | Chọn `"4"` hoặc chuỗi khác | `"4"` in `Tạm biệt!` và kết thúc | Lựa chọn khác in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo `waitlist = make_waitlist()` gồm 7 hành khách mẫu theo thứ tự đăng ký chờ.
2. Lặp vô hạn hiển thị `show_menu()` và đọc `choice`:
   - `choice == "1"`: nếu `waitlist` rỗng thì báo lỗi; ngược lại gọi `priority_list(waitlist)` và in qua `show_rows(...)`.
   - `choice == "2"`: nhập 5 trường thông tin, gọi `add_passenger(...)` trong khối `try...except ValueError` để in `Đã thêm <mã>` hoặc `Lỗi: <thông báo>`.
   - `choice == "3"`: nhập số ghế trống, gọi `upgrade(waitlist, seats_text)` trong `try...except ValueError`, in `Được nâng hạng:`, danh sách được cấp và số khách còn lại.
   - `choice == "4"`: in `Tạm biệt!` và thoát vòng lặp.
   - Khác: in thông báo lựa chọn không hợp lệ.

## 3. Khóa tuple, chạy tay

### Khóa tuple của `priority_list`
Hàm dùng một lần `sorted` với khóa:
```python
key = lambda passenger: (TIER_RANK[passenger[2]], -passenger[3], passenger[4], passenger[0])
```
Python so sánh hai tuple từng phần tử từ trái sang phải:
1. `TIER_RANK[passenger[2]]` (`int`): `Bạch kim` = `0`, `Vàng` = `1`, `Titan` = `2`, `Bạc` = `3`, `Thường` = `4` $\to$ số nhỏ đứng trước (hạng cao trước).
2. `-passenger[3]` (`int`): đổi dấu điểm tích lũy $\to$ điểm cao thành số âm nhỏ hơn nên đứng trước.
3. `passenger[4]` (`str`, `"HH:MM"`): so sánh tăng dần $\to$ check-in sớm đứng trước.
4. `passenger[0]` (`str`, `"VNxxxx"`): nếu cả 3 tiêu chí trên bằng nhau thì mã nhỏ đứng trước.

### Chạy tay trên 7 hành khách mẫu
| Hành khách | Khóa tuple `(hạng, -điểm, giờ, mã)` | Thứ tự sau xếp |
|---|---|---|
| `VN1001` (An, Bạc, 52000, 06:40) | `(3, -52000, "06:40", "VN1001")` | Hạng 6 |
| `VN1002` (Bình, Vàng, 88000, 06:55) | `(1, -88000, "06:55", "VN1002")` | Hạng 4 |
| `VN1003` (Chi, Bạch kim, 150000, 07:20) | `(0, -150000, "07:20", "VN1003")` | Hạng 1 |
| `VN1004` (Dũng, Vàng, 88000, 06:30) | `(1, -88000, "06:30", "VN1004")` | Hạng 3 |
| `VN1005` (Giang, Titan, 61000, 06:10) | `(2, -61000, "06:10", "VN1005")` | Hạng 5 |
| `VN1006` (Hà, Thường, 0, 06:05) | `(4, 0, "06:05", "VN1006")` | Hạng 7 |
| `VN1007` (Khánh, Vàng, 120000, 07:05) | `(1, -120000, "07:05", "VN1007")` | Hạng 2 |

Kết quả đúng: `VN1003 -> VN1007 -> VN1004 -> VN1002 -> VN1005 -> VN1001 -> VN1006`.

## 4. Hai cách làm sai và kết quả sai

1. **So sánh tên hạng thẻ như chuỗi** (`key=lambda r: (r[2], -r[3], r[4], r[0])`):
   - Do thứ tự bảng chữ cái/Unicode tiếng Việt (`"Bạc" < "Bạch kim" < "Thường" < "Titan" < "Vàng"`), kết quả bị đảo lộn thành:
     `['VN1001', 'VN1003', 'VN1006', 'VN1005', 'VN1007', 'VN1004', 'VN1002']` (`Bạc` đứng đầu, `Thường` đứng trên `Titan` và `Vàng`).
2. **Dùng `reverse=True` với khóa `(TIER_RANK[r[2]], r[3], r[4])`**:
   - Đảo ngược cả bảng xếp hạng: `Thường` (`4`) thành lớn nhất nên đứng đầu, `Bạch kim` (`0`) bị đẩy xuống cuối; ngoài ra `VN1002` (`06:55`) bị xếp trước `VN1004` (`06:30`). Kết quả sai thu được là:
     `['VN1006', 'VN1001', 'VN1005', 'VN1007', 'VN1002', 'VN1004', 'VN1003']`.

## 5. Big-O

- **`priority_list(waitlist)`**:
  - Thời gian: **$O(n \log n)$** (dùng Timsort của Python với $n$ hành khách, mỗi phần tử tạo khóa tuple tốn $O(1)$).
  - Bộ nhớ phụ: **$O(n)$** để tạo list mới và mảng khóa tạm.
- **`upgrade(waitlist, seats_text)`**:
  - Thời gian: **$O(n \log n + k \cdot n)$** (gồm một lần gọi `priority_list` tốn $O(n \log n)$ và $k$ lần `waitlist.remove(p)` mỗi lần $O(n)$).
  - Bộ nhớ phụ: **$O(n)$** cho danh sách ưu tiên tạm.
- **Vì sao tra `TIER_RANK` là $O(1)$**:
  - `TIER_RANK` là `dict` (bảng băm). Khi tra `TIER_RANK[tier]`, Python tính mã băm của chuỗi `tier` và truy cập trực tiếp vào ô nhớ tương ứng trong bảng băm với thời gian trung bình hằng số $O(1)$ (không cần duyệt qua `TIERS`).
