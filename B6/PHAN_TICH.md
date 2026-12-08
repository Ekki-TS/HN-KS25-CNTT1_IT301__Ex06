# Phân tích và thiết kế: giá cổ phiếu SSI

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Thêm giá | cho nhập j cx đc xong ép kiểu sang int | đã thêm phiên n | Lỗi: Giá phải là số nguyên từ ... đến ... |
| 2. k phiên gần nhất | k (int > 0) | Danh sách giá và "Trung bình 3 phiên: 102.733đ" | Lỗi: Số phiên phải là số nguyên dương |
| 3. Mua bán tốt nhất | ko nhập gì | Mua phiên 4, bán phiên 10: lãi 8.100đ mỗi cổ phiếu. | ko có cách nào có lãi |
| 4. Đo hiệu năng | ko nhập gì | Bảng n, ms, byte | |
| 5. Thoát | ko nhập gì | Thoát chương trình| |

## 2. Luồng chương trình

Nạp giá mẫu => lặp: in menu => đọc lựa chọn => gọi hàm nghiệp vụ => in kết quả hoặc "Lỗi: ..." => dừng khi chọn 5

## 3. Thử mọi cặp và một lượt duyệt

| Cách | Số phép so sánh | Big-O | Ước tính 500.000 phiên |
|---|---|---|---|
| Thử mọi cặp | n(n-1)/2 | O(n^2) | khoảng 125 tỷ phép so sánh, cỡ 1 giờ |
| Một lượt | 2(n-1) | O(n) | khoảng 1 triệu phép so sánh, dưới 1 giây |

Chạy tay trên 10 phiên mẫu:

| Phiên | Giá | Phiên thấp nhất đến đây | Lãi tốt nhất |
|---|---|---|---|
| 1 | 97.500 | 1 | chưa có |
| 2 | 98.200 | 1 | 700 (1=>2) |
| 3 | 96.800 | 3 | 700 (1=>2) |
| 4 | 95.400 | 4 | 700 (1=>2) |
| 5 | 99.100 | 4 | 3.700 (4=>5) |
| 6 | 101.300 | 4 | 5.900 (4=>6) |
| 7 | 100.200 | 4 | 5.900 (4=>6) |
| 8 | 102.800 | 4 | 7.400 (4=>8) |
| 9 | 101.900 | 4 | 7.400 (4=>8) |
| 10 | 103.500 | 4 | 8.100 (4=>10) |

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: Python 3.14.5

| n | best_trade (ms) | getsizeof (byte) |
|---|---|---|
| 50.000 | 3,11 | 444.376 |
| 100.000 | 5,97 | 800.984 |
| 200.000 | 10,38 | 1.624.056 |
