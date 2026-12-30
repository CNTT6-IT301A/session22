# Phân tích và thiết kế: ghép phụ kiện theo ngân sách FPT Shop

## 1. Input / Output
| Chức năng | Input | Output thường | Bẫy |
|---|---|---|---|
| 1 Xem danh mục | Không cần | Dòng `<stt>. <mã> | <tên> | <giá>`, cuối `Có <n> phụ kiện` | Rỗng: `Có 0 phụ kiện` |
| 2 Ghép vừa đúng | Ngân sách | `<ngân sách>: <cặp>, <bước> bước` | Không có cặp: dòng không có cặp |
| 3 Ghép sát nhất | Ngân sách | `<ngân sách>: <cặp>, còn dư <tiền>` | Không đủ hai món: `không đủ mua hai món` |
| 4 Thêm phụ kiện | Giá, mã, tên | `Đã thêm <mã> ở vị trí <i>` | Dữ liệu sai hoặc trùng không thêm |
| 5 Thoát | Không cần | `Danh mục có <n> phụ kiện. Tạm biệt!` | Không |

## 2. Luồng chương trình
1. Tạo danh mục đã sắp xếp theo `(giá, mã)`.
2. In menu và đọc lựa chọn.
3. Với ghép đúng: đặt `lo` đầu, `hi` cuối, tính tổng và dịch con trỏ.
4. Với ghép sát: lưu kỷ lục tổng không vượt khi cần.
5. Khi thêm, kiểm tra dữ liệu rồi chèn bằng tìm kiếm nhị phân thủ công.
6. Bắt `ValueError` và in `Lỗi: <nội dung>`.

## 3. Các bước, lưu đồ của exact_pair; chạy tay
**B1.** Gán `lo=0`, `hi=n-1`.  
**B2.** Khi `lo<hi`, cộng giá ở hai con trỏ; tăng số bước.  
**B3.** Tổng bằng ngân sách: trả cặp và dừng.  
**B4.** Tổng nhỏ: tăng `lo`; tổng lớn: giảm `hi`.

Chạy tay ngân sách 800.000:
| Bước | lo | hi | Tổng | Dịch |
|---|---:|---:|---:|---|
| 1 | 0 | 7 | 980.000 | hi giảm |
| 2 | 0 | 6 | 740.000 | lo tăng |
| 3 | 1 | 6 | 800.000 | Tìm thấy cặp FS201 + FS202 |

Chạy tay ngân sách 180.000:
| Bước | lo | hi | Tổng | Dịch |
|---|---:|---:|---:|---|
| 1 | 0 | 7 | 980.000 | hi giảm |
| 2 | 0 | 6 | 740.000 | hi giảm |
| 3 | 0 | 5 | 580.000 | hi giảm |
| 4 | 0 | 4 | 480.000 | hi giảm |
| 5 | 0 | 3 | 340.000 | hi giảm |
| 6 | 0 | 2 | 340.000 | hi giảm |
| 7 | 0 | 1 | 240.000 | hi giảm; kết thúc, không có cặp |

## 4. Vì sao bỏ được một món
Danh mục phải sắp xếp tăng dần theo giá. Nếu tổng hai đầu nhỏ hơn ngân sách, giữ nguyên `hi`: mọi cặp dùng `lo` và một chỉ số lớn hơn `lo` đều có tổng không lớn hơn tổng hiện tại, nên không thể vừa đúng; vì vậy bỏ món rẻ ở `lo` bằng `lo++`.

Nếu tổng lớn hơn ngân sách, giảm `hi` sẽ làm tổng nhỏ hơn với mọi cặp giữ `lo`, nên không bỏ mất cặp hợp lệ.

Điều kiện dừng `lo<hi` ngăn ghép một món với chính nó.

## 5. Thiết kế closest_pair; chạy tay 1.000.000đ
Nếu tổng không vượt ngân sách, ghi nó là kỷ lục nếu lớn hơn kỷ lục cũ, rồi tăng `lo` để thử tổng có thể lớn hơn. Nếu tổng vượt ngân sách, giảm `hi` để giảm tổng.

Giữ cặp gặp trước khi tổng bằng nhau bằng cách chỉ ghi kỷ lục khi `total > best_total`.

Chạy tay: cặp 90.000 + 890.000 = 980.000 được ghi; sau đó con trỏ dịch để thử các cặp tốt hơn nhưng không vượt; kết quả là `FS204 Dán màn hình + FS205 Tai nghe không dây`, còn dư 20.000đ.

## 6. Big-O
Hai hàm ghép đều dùng tối đa một vòng `while` và trong trường hợp tốt có thể dừng sớm. Độ phức tạp thời gian là `O(n)`; bộ nhớ phụ `O(1)`.

Thêm phụ kiện chèn thủ công bằng tìm vị trí rồi `insert`: tìm `O(log n)` bằng binary search nhưng dịch phần tử ở phía sau nên tổng là `O(n)`, bộ nhớ phụ `O(1)`.

Thử mọi cặp cần `O(n²)` thời gian. Hai con trỏ cải thiện xuống `O(n)`.
