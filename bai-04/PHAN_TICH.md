# Phân tích và thiết kế: nhập lô mã đơn Ahamove

## 1. Input / Output
| Chức năng | Input | Output thường | Bẫy |
|---|---|---|---|
| 1 Xem mã | Không cần | Dòng `<stt>. <mã>`, cuối `Có <n> mã` | Rỗng: `Có 0 mã` |
| 2 Kiểm tra lô | Mã phân cách dấu phẩy | `Lô <n> mã: không có mã lặp` hoặc thông tin lần lặp | Lô rỗng hoặc mã sai: `Lỗi: ...` |
| 3 Nhập lô | Chuỗi mã phân cách dấu phẩy | `Đã nhập <a> mã, bỏ <b> mã trùng`; dòng mã bị bỏ nếu có | Lô sai không nhập phần tử nào |
| 4 Tra mã | Chuỗi mã một đơn | `Mã <mã> ở vị trí <i>` hoặc `Chưa có mã <mã>` | Mã sai: `Lỗi: Mã đơn không hợp lệ: <chuỗi>` |
| 5 Thoát | Không cần | `Hệ thống có <n> mã. Tạm biệt!` | Không |

## 2. Luồng chương trình
1. Tạo `stock`, `known` và `positions` từ dữ liệu mẫu.
2. Hiển thị menu và đọc lựa chọn.
3. Với lô: tách chuỗi, chuẩn hóa từng mã bằng `normalize`, phát hiện lặp hoặc nhập.
4. Khi nhập thành công, mã mới được thêm vào cả `stock`, `known`; vị trí mới được ghi vào `positions`.
5. Khi tra, gọi `normalize` rồi tra trực tiếp trong `positions`.
6. Bắt `ValueError` và in `Lỗi: <nội dung>`.

## 3. Các bước, lưu đồ của first_duplicate; chạy tay
**B1.** Tạo từ điển rỗng `seen`.  
**B2.** Duyệt mã theo thứ tự, vị trí tính từ 1.  
**B3.** Nếu mã đã có trong `seen`, trả `(vị trí lần đầu, vị trí hiện tại)`.  
**B4.** Nếu chưa có, ghi mã và vị trí.

| Mã thứ | Mã | Đã gặp chưa | Từ điển sau bước |
|---|---|---|---|
| 1 | AH000201 | Chưa | AH000201->1 |
| 2 | AH000202 | Chưa | thêm AH000202->2 |
| 3 | AH000203 | Chưa | thêm AH000203->3 |
| 4 | AH000202 | Có ở vị trí 2 | Trả (2, 4) |

Việc dừng ngay tại mã thứ 4 nên không kiểm tra mã thứ 5.

## 4. Ba cấu trúc dữ liệu song song
`stock` là danh sách theo thứ tự nhập, dùng để xem toàn bộ hệ thống. `known` là tập hợp, dùng kiểm tra nhanh mã đã có hay chưa. `positions` ánh xạ mã -> vị trí 1-based, dùng tra vị trí mà không duyệt list.

Sau khi nhập thành công, ba cấu trúc phải cùng phản ánh dữ liệu: thêm cuối `stock`, thêm vào `known`, và thêm `positions[code] = len(stock)`. Mã trùng không cập nhật bất kỳ cấu trúc nào.

## 5. Số phép so và Big-O
Với lô 200.000 mã không lặp, bản cũ so từng mã mới với mọi mã đứng trước: tổng phép so khoảng `1+2+...+199999 ≈ 19.999.900.000`, không dùng công thức tối ưu.

- Kiểm tra lô mới: `O(n)` trung bình.
- Nhập lô mới: `O(n)` trung bình; phiên bản cũ tra list là `O(n²)`.
- Tra một mã mới: `O(1)` trung bình bằng `positions`; cũ duyệt list là `O(n)`.

Bộ nhớ phụ: tập `known`/từ điển `positions` và từ điển chạy tay đều cần `O(n)`.
