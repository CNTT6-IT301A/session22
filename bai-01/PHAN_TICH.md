# Phân tích và thiết kế: ghép sách dùng hết phiếu quà tặng Fahasa

## 1. Input / Output
| Chức năng | Input | Output thường | Bẫy |
|---|---|---|---|
| 1 Xem sách | Không cần | Dòng `<stt>. <mã> | <tên> | <giá>` rồi `Có <n> cuốn` | Kho rỗng: `Có 0 cuốn` |
| 2 Tìm một phiếu | Chuỗi số tiền, ví dụ `200.000` | `Phiếu 200.000đ: FH101 ... + FH104 ...` | Không có cặp hoặc chỉ một cuốn cùng giá: dòng không có cặp |
| 3 Tìm nhiều phiếu | Chuỗi phân cách `;`, ví dụ `200000; 90000` | Một dòng cho mỗi phiếu theo thứ tự nhập | Rỗng: `Chưa nhập phiếu nào`; phiếu thứ k sai: `Phiếu thứ k: <lỗi>` |
| 4 Thêm sách | Mã, tên, giá | `Đã thêm <mã> | <tên> | <giá>` | Mã/tên/giá trùng hoặc sai không thay đổi kho |
| 5 Thoát | Không cần | `Kho có <n> cuốn. Tạm biệt!` | Không |

Các thông báo lỗi đều in dạng `Lỗi: <nội dung>`.

## 2. Luồng chương trình
1. Tạo kho mẫu bằng `make_books()` và tập mã `codes`.
2. In menu và đọc lựa chọn.
3. Gọi hàm nghiệp vụ tương ứng; hàm không tự đọc hoặc in.
4. Định dạng và in kết quả ở `main.py`.
5. Mọi `ValueError` được bắt và in ngay; lựa chọn ngoài 1-5 báo lỗi menu.
6. Chọn 5 thì in lời thoát và kết thúc.

## 3. Các bước và lưu đồ của find_pair; chạy tay phiếu 200.000đ
**B1.** Tạo từ điển rỗng `seen`, ánh xạ giá -> cuốn.  
**B2.** Duyệt từng cuốn theo thứ tự kho.  
**B3.** Tính giá cần tìm `needed = voucher - price`.  
**B4.** Tra `needed` trước trong `seen`. Nếu có, trả cuốn đã lưu và cuốn hiện tại.  
**B5.** Chỉ sau khi tra xong mới lưu `price -> book`.

| Cuốn đang xét | Giá cần tìm | Có trong từ điển chưa | Từ điển sau bước |
|---|---|---|---|
| FH101, 65.000 | 135.000 | Không | 65.000->FH101 |
| FH102, 120.000 | 80.000 | Không | thêm 120.000->FH102 |
| FH103, 85.000 | 115.000 | Không | thêm 85.000->FH103 |
| FH104, 135.000 | 65.000 | Có | Trả FH101 + FH104 |

## 4. Tra trước, ghi sau; hai cuốn cùng giá
Nếu ghi cuốn trước rồi mới tra, phiếu 240.000 có thể tìm thấy chính cuốn 120.000 đang xét và trả cặp sai. Tra trước bảo đảm cuốn hiện tại chưa xuất hiện trong `seen`; sau khi có cuốn thứ hai, tra giá phần bù của nó mới ghi. Lưu đồ: `needed -> tra seen -> có cặp / không; ghi giá hiện tại -> bước kế tiếp`.

Hai cuốn cùng 85.000 hợp lệ vì khi duyệt cuốn thứ hai, từ điển đã lưu cuốn 85.000 đầu tiên; hai cuốn là hai phần tử khác nhau của list.

## 5. Số cặp của vét cạn và Big-O
Vét cạn thử `n(n-1)/2` cặp. Với 8 cuốn: `8*7/2 = 28` cặp. Với 200.000 cuốn: `200.000*199.999/2 = 19.999.900.000` cặp.

- Bảng băm: trung bình `O(n)` thời gian cho một lượt tìm, `O(n)` bộ nhớ phụ nếu lưu mọi giá đã gặp.
- Vét cạn: `O(n²)` thời gian, `O(1)` bộ nhớ phụ.
