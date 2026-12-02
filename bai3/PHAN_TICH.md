phân tích lỗi: phát hiện đơn đặt trùng

1. các cặp (i, j) cho kết quả "trùng" với 5 đơn mẫu

| i | j | hai đơn         | lý do sai (so với chính nó / đếm hai lần / đúng) |
| - | - | --------------- | ------------------------------------------------ |
| 0 | 0 | dh3001 - dh3001 | so với chính nó                                  |
| 0 | 2 | dh3001 - dh3003 | đúng                                             |
| 1 | 1 | dh3002 - dh3002 | so với chính nó                                  |
| 2 | 0 | dh3003 - dh3001 | đếm hai lần (trùng cặp 0-2)                      |
| 2 | 2 | dh3003 - dh3003 | so với chính nó                                  |
| 3 | 3 | dh3004 - dh3004 | so với chính nó                                  |
| 4 | 1 | dh3005 - dh3002 | đếm hai lần (nếu dh3005 và dh3002 trùng nhau)    |


2. giá trị j bị bỏ sót và ví dụ

- biến `j` dùng `range(n - 1)` nên chỉ chạy từ `0` đến `n - 2`, hoàn toàn bỏ sót `j = n - 1` (đơn cuối cùng)
- **ví dụ:** giả sử sửa đơn 1 thành dh3001 và đơn 5 thành dh3005 (trùng với dh3001), khi `i = 0`, `j` chỉ chạy đến `3` nên không bao giờ so sánh đơn 1 (`i=0`) với đơn 5 (`j=4`), làm bỏ sót cặp trùng này
3. phạm vi đúng của vòng trong

cho vòng `j` chạy từ `i + 1` đến `n`: `for j in range(i + 1, n)`

cách này giúp `j` luôn lớn hơn `i` nên không so sánh một đơn với chính nó, mỗi cặp chỉ so đúng một lần và không bỏ sót đơn cuối

4. số lượt vòng trong khi n = 5

| i | các giá trị j | số lượt |
| - | ------------- | ------- |
| 0 | 1, 2, 3, 4    | 4       |
| 1 | 2, 3, 4       | 3       |
| 2 | 3, 4          | 2       |
| 3 | 4             | 1       |
| 4 | (không có)    | 0       |

tổng: 4 + 3 + 2 + 1 + 0 = 10 lượt

công thức n(n - 1)/2 cho: 5 × 4 / 2 = 10 lượt

5. vì sao là o(n²)

hàm có hai vòng lặp lồng nhau dependent: tổng số lượt thực hiện là


n(n-1)/2 = 0.5n^2 - 0.5n


khi lấy big-o, ta bỏ hằng số 0.5 và bỏ số hạng bậc thấp -0.5n, chỉ giữ lại thành phần bậc cao nhất nên độ phức tạp thời gian vẫn là o(n²)

6. tỉ lệ tăng khi n tăng 10 lần

- n = 100 → 4.950 lần so sánh
- n = 1.000 → 499.500 lần so sánh
- khi n tăng 10 lần, số lần so sánh tăng khoảng 100 lần (10²)

kết quả này hoàn toàn khớp với phản ánh của nhóm hạ tầng

7. số lần so sánh với 100.000 đơn

số lần so sánh ước tính:

100.000 \times 99.999 / 2 \approx 4.999.950.000
