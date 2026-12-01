# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

Điều kiện `i < 3` nên `i` chạy 0, 1, 2. Đơn ở vị trí 3 (DH1004, đơn cuối) không bao giờ được xét.

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 0 | 1 | DH0901 | không trùng, `i` tăng lên 1 |
| 2 | 1 | 1 | DH0902 (Đã hủy) | `continue`, `i` vẫn là 1 |
| 3 | 1 | 1 | DH0902 (Đã hủy) | lặp lại y hệt lượt 2 |

Từ lượt 2, `i` không đổi. Vòng lặp không dừng vì `continue` nhảy qua `i += 1`, nên `i` kẹt ở 1 và điều kiện `i < 2` luôn đúng.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

Dòng `continue` trong khối `if ... == "Đã hủy"`. Viết lại:

```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

Không, vì `continue` chạy trước `checked += 1`. Mã mới cộng `checked` ngay đầu thân vòng lặp nên đơn đã hủy được tính.

## 5. Tra mã DH0902 phải trả về gì

`(None, 3)`. Đơn đã hủy coi như không có, trả về vị trí 1 sẽ báo sai là đơn còn hiệu lực.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Tốt nhất: 1 đơn (đơn cần tìm đứng đầu). Xấu nhất: n đơn (đơn cần tìm đứng cuối, hoặc mã không có, hoặc là đơn đã hủy).

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `today`, tra DH1004 | (3, 4) | (3, 4) |
| Mã không có | `today`, tra DH9999 | (None, 4) | (None, 4) |
| Danh sách rỗng | `[]`, tra DH1001 | (None, 0) | (None, 0) |