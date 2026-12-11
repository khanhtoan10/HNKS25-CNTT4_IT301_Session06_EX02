# Phân tích lỗi: nhật ký chuyến đi và mô phỏng mảng động

## 1. Các lần mở rộng khi mô phỏng 10 lần append

Mảng đầy khi `size == capacity`, các lần mở rộng khi append 10 lần (capacity ban đầu là 1):

- Lần append thứ 2: size trước khi ghi là 1, capacity 1 lên 2, phải chép 1 tham chiếu
- Lần append thứ 3: size là 2, capacity 2 lên 4, phải chép 2 tham chiếu
- Lần append thứ 5: size là 4, capacity 4 lên 8, phải chép 4 tham chiếu
- Lần append thứ 9: size là 8, capacity 8 lên 16, phải chép 8 tham chiếu

Tổng chép đúng là 1 + 2 + 4 + 8 = 15, capacity cuối là 16, mã cũ chỉ ra 4 vì mỗi lần chỉ cộng 1

Dòng đếm sai: `copies += 1` trong simulate_append. Mỗi lần mở rộng phải chép toàn bộ `size` tham chiếu đang có, nên phải sửa thành `copies += size`

## 2. Tổng số tham chiếu đã chép với n = 2^k; O(1) khấu hao

Với n = 2^k lần append, các lần mở rộng xảy ra khi size bằng 1, 2, 4, ..., 2^(k-1), nên tổng chép là 1 + 2 + 4 + ... + 2^(k-1) = 2^k - 1 = n - 1

Vậy n lần append chỉ chép khoảng n tham chiếu, trung bình mỗi lần append chỉ chép chưa tới 1 tham chiếu, tức là hằng số. Đó là "O(1) khấu hao": có vài lần append đắt (phải chép nhiều) nhưng chia đều ra cho cả n lần thì mỗi lần vẫn O(1)

## 3. Chi phí của log = log + [event]

Mỗi lần `log + [event]` tạo một list mới và chép toàn bộ tham chiếu của `log` cũ, khi `log` đang có k phần tử thì chép k tham chiếu. Với n sự kiện, tổng chép là 0 + 1 + 2 + ... + (n - 1) = n(n - 1) / 2

Với 100.000 sự kiện, tổng là khoảng 5 tỷ tham chiếu (4.999.950.000), big-O là O(n²). Sửa bằng `log.append(event)`, mỗi lần O(1) khấu hao nên cả hàm O(n)

## 4. Thời gian đo được

Đo build_log của mã cũ:

- 5.000 sự kiện: 0,023 giây
- 10.000 sự kiện: 0,093 giây
- 20.000 sự kiện: 0,425 giây

Khi n gấp đôi thì thời gian tăng gần gấp 4 lần (0,023 lên 0,093 lên 0,425), đúng với O(n²), với 100.000 sự kiện sẽ lâu gấp khoảng 25 lần so với 20.000 sự kiện

Phiên bản Python và máy đo: Python 3.12.3, Linux x86_64 , sau khi sửa, 100.000 sự kiện chỉ mất khoảng 0,01 giây

## 5. sys.getsizeof đo phần nào

`sys.getsizeof(log)` chỉ đo phần của chính list, tức vùng chứa các tham chiếu (mỗi tham chiếu 8 byte cộng phần đầu của list), nó không đo các đối tượng mà list trỏ tới

Vì vậy list chứa một bản ghi 1.000 ký tự vẫn có getsizeof nhỏ (khoảng 64 byte), vì list chỉ giữ một tham chiếu tới chuỗi, còn chuỗi 1.000 ký tự nằm ở chỗ khác. Muốn ra tổng dung lượng thì phải cộng thêm `sys.getsizeof` của từng bản ghi trong list

## 6. Bộ dữ liệu thử

- simulate_append với n = 0: mong đợi `(1, 0)` (chưa append nên không chép). Sau khi sửa: `(1, 0)`
- simulate_append với n = 10: mong đợi `(16, 15)`. Sau khi sửa: `(16, 15)`. Với n = 1000: mong đợi `(1024, 1023)`, sau khi sửa: `(1024, 1023)`
- log_bytes với list rỗng `[]`: mong đợi bằng `sys.getsizeof([])`. Sau khi sửa: đúng. Với `[record]` (record dài 1.000 ký tự): mong đợi bằng `sys.getsizeof([record]) + sys.getsizeof(record)`. Sau khi sửa: đúng
