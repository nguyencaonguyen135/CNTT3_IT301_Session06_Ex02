# Phân tích lỗi: hàng chờ đặt xe tại sân bay

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác | Nội dung hàng sau thao tác | Kết quả trả về |
|---|---|---|
| `join` YC01, YC02, YC03, YC04 | `[YC01, YC02, YC03, YC04]` | — |
| `serve()` lần 1 | `[YC01, YC02, YC03]` | `YC04` |
| `serve()` lần 2 | `[YC01, YC02]` | `YC03` |
| `position("YC04")` | `[YC01, YC02]` | Phát sinh `ValueError`; kịch bản dừng |

Thao tác làm sai thứ tự là `serve()` dùng `pop()`: nó lấy phần tử cuối nên người đặt sau được phục vụ trước (LIFO), trái với quy định FIFO.

## 2. serve đúng; Big-O; hàng 300 và 200.000 người

`serve()` cần trả `None` nếu hàng rỗng; nếu không, lấy phần tử đầu bằng `pop(0)`. Với list, thao tác này dịch n − 1 tham chiếu sang trái nên có chi phí O(n): hàng 300 người dịch 299 tham chiếu, còn hàng 200.000 người dịch 199.999 tham chiếu cho một lượt phục vụ. Đổi lại, thứ tự phục vụ đúng yêu cầu.

## 3. position: vì sao nhỏ hơn một; mã không có

`list.index(code)` trả chỉ số bắt đầu từ 0, còn số thứ tự trong hàng bắt đầu từ 1, nên cần cộng 1. Nếu mã không có, `index` phát sinh `ValueError`; lớp bắt riêng lỗi này và trả `None` theo đặc tả.

## 4. cancel

`list.remove(code)` phát sinh `ValueError` khi mã không có trong hàng. Bản sửa bắt `ValueError` và trả `False`; nếu xóa được mã thì trả `True`.

## 5. Số phần tử phải xét trong trường hợp xấu nhất

`position` và `cancel` đều có thể phải tìm đến hết hàng, nên mỗi thao tác xét tối đa n phần tử (O(n)). `cancel` còn có thể phải dịch các phần tử phía sau vị trí bị xóa; tổng chi phí vẫn là O(n).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng; gọi `serve()` | `None`, hàng vẫn rỗng | Đúng như mong đợi |
| Hàng `[YC01, YC02]`; `cancel("YC09")` | `False`, hàng không đổi | Đúng như mong đợi |
| Hàng `[YC01, YC02, YC03]`; `position("YC01")` | `1` | Đúng như mong đợi |
| Hàng `[YC01, YC02, YC03]`; `position("YC03")` | `3` | Đúng như mong đợi |
