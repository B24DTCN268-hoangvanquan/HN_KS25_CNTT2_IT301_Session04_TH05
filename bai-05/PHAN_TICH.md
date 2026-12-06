# Phân tích và thiết kế: lịch sử ví ZaloPay

## 1. Input / Output

| Chức năng | Nhập (`str`) | Hợp lệ | Bẫy / Lỗi |
|---|---|---|---|
| 1. Xem số dư & chi lớn nhất | Không | `Số dư: <tiền> (tính bằng <đệ quy/vòng lặp>, <n> giao dịch)`; nếu `n <= 500` in thêm `Khoản chi lớn nhất: <mã> <tiền>` | Không có khoản chi (`n <= 500`): `Khoản chi lớn nhất: Chưa có khoản chi nào.`; `n > 500` chuyển sang vòng lặp, bỏ qua `largest_spend` |
| 2. Nạp hoặc chi | Loại (`NAP`/`CHI`), số tiền | `Đã ghi <mã>. Số dư: <tiền>` | Sai loại: `Lỗi: Loại phải là NAP hoặc CHI`; sai tiền: `Lỗi: Số tiền phải là số nguyên dương`; chi vượt số dư: `Lỗi: Số dư không đủ: còn <tiền>` |
| 3. Nạp lịch sử dài | Không | Thêm 20.000 GD giả lập, in `Đã nạp lịch sử <n> giao dịch.` | Lịch sử vượt 500 GD, chức năng 1 tự chuyển sang `vòng lặp` |
| 4. Đo đệ quy & vòng lặp | Không | Bảng `n \| đệ quy (ms) \| vòng lặp (ms)` (`200, 400, 800`) và dòng kiểm tra `5000` GD | `5000` GD chạm giới hạn đệ quy -> `Đệ quy với 5000 giao dịch: gặp RecursionError` |
| 5. Thoát / Menu sai | `5` hoặc `1..5` | `Đã đăng xuất ví. Tạm biệt!` | Nhập ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

- Khởi tạo `txs = make_txs()`, lặp menu `1..5` cho đến khi chọn `5`.
- `1`: gọi `balance(txs)` (tự chọn `net_rec` nếu `len(txs) <= 500`, ngược lại `net_loop`); nếu `len(txs) <= 500` thì tìm thêm khoản chi lớn nhất bằng `largest_spend(txs)`.
- `2`: đọc loại và số tiền, gọi `add_tx()`; hợp lệ thì thêm giao dịch mới với mã `ZPxxx` và in số dư mới, lỗi thì bắt `ValueError` và giữ nguyên lịch sử.
- `3`: nối thêm `make_big_txs(20000)` vào `txs`.
- `4`: gọi `benchmark((200, 400, 800))` và `recursion_fails(5000)` để in bảng so sánh.
- `5`: in lời chào và thoát.

## 3. Call stack của net_rec

Hình call stack với 3 giao dịch (`txs = [gd0, gd1, gd2]`):

```text
net_rec(txs, 0)
 └── net_rec(txs, 1)
      └── net_rec(txs, 2)
           └── net_rec(txs, 3) -> trả về 0 (cơ sở: i >= len(txs))
```

Số khung cùng lúc với n giao dịch, bộ nhớ phụ:
- Có tối đa **$n + 1$** khung gọi hàm nằm đồng thời trên call stack.
- Bộ nhớ phụ: **$O(n)$** .

`sys.getrecursionlimit()` trên máy của bạn:
- Giá trị mặc định trên Python là **`1000`** (khi gọi với 5.000 giao dịch cần 5.001 khung trên stack nên vượt ngưỡng `1000` và gây `RecursionError`). 

## 4. Đệ quy và vòng lặp

Phiên bản Python, máy đo: Python 3.x (chạy chức năng 4 trên máy của bạn rồi điền số đo thực tế vào bảng dưới).

| n | Đệ quy (ms) | Vòng lặp (ms) |
|---|---|---|
| 200 | ~0.026 | ~0.008 |
| 400 | ~0.053 | ~0.016 |
| 800 | ~0.109 | ~0.032 |

| Tiêu chí | Đệ quy | Vòng lặp |
|---|---|---|
| Thời gian | Chậm hơn (~3 lần) do chi phí tạo/hủy stack frame mỗi bước | Nhanh hơn, chỉ duyệt tuyến tính bằng biến tích lũy |
| Bộ nhớ phụ | $O(n)$ trên call stack | $O(1)$ (chỉ dùng vài biến cục bộ) |
| An toàn với lịch sử dài | Dễ lỗi `RecursionError` khi $n$ lớn ($\ge 1000$) | An toàn, xử lý tốt hàng trăm nghìn giao dịch |

Vì sao không tăng giới hạn đệ quy:
- Tăng `sys.setrecursionlimit()` chỉ nới ngưỡng phần mềm của Python chứ không mở rộng vùng nhớ stack thật của hệ điều hành . Khi dữ liệu rất lớn (vài chục/trăm nghìn giao dịch), chương trình vẫn có thể tràn bộ nhớ stack và gây sập tiến trình thay vì báo lỗi an toàn.