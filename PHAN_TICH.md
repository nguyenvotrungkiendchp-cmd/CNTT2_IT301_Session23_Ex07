# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ
## 1. brute với bộ 2
với bộ 2 là `[480]` và voucher `960` hàm `brute` hiện tại trả về cặp `0` và `0`
với bộ 2 là `[480]` và voucher `960` hàm `brute` hiện tại trả về cặp `0` và `0`
chạy tay hai vòng lặp khi `i` bằng `0` vòng lặp `j` chạy từ `i` đến hết danh sách nên `j` nhận giá trị `0` lúc này `prices[0] + prices[0]` bằng `480 + 480` là `960` khớp với `budget` nên hàm trả về ngay cặp `0` và `0`
dòng sai là `for j in range(i, len(prices)):` vì `j` bắt đầu từ `i` thay vì `i + 1` nên hàm tự ghép một phần tử với chính nó
bản đối chiếu sai nguy hiểm hơn hàm cần kiểm tra sai vì mọi hàm mới đều dựa vào nó để chấm đúng sai nếu bản đối chiếu sai thì hàm đúng như `find_hash` cũng bị báo sai làm nhóm bỏ nhầm hàm đúng hoặc giữ nhầm hàm sai
chạy tay hai vòng lặp khi `i` bằng `0` vòng lặp `j` chạy từ `i` đến hết danh sách nên `j` nhận giá trị `0` lúc này `prices[0] + prices[0]` bằng `480 + 480` là `960` khớp với `budget` nên hàm trả về ngay cặp `0` và `0`
dòng sai là `for j in range(i, len(prices)):` vì `j` bắt đầu từ `i` thay vì `i + 1` nên hàm tự ghép một phần tử với chính nó
bản đối chiếu sai nguy hiểm hơn hàm cần kiểm tra sai vì mọi hàm mới đều dựa vào nó để chấm đúng sai nếu bản đối chiếu sai thì hàm đúng như `find_hash` cũng bị báo sai làm nhóm bỏ nhầm hàm đúng hoặc giữ nhầm hàm sai
## 2. Bộ 5: hai cặp đúng
với bộ 5 là `[400 100 500 200]` và voucher `600` hàm `brute` trả về cặp `0` và `3` vì `400 + 200 = 600` còn hàm `find_hash` trả về cặp `1` và `2` vì `100 + 500 = 600`
với bộ 5 là `[400 100 500 200]` và voucher `600` hàm `brute` trả về cặp `0` và `3` vì `400 + 200 = 600` còn hàm `find_hash` trả về cặp `1` và `2` vì `100 + 500 = 600`
cả hai cặp đều đúng vì đều gồm hai vị trí khác nhau hợp lệ và có tổng đúng bằng `600`
dòng trong `is_valid` làm `find_hash` bị báo sai là `return result == brute(prices, budget)` vì nó dùng phép so sánh bằng ép kết quả phải trùng hệt cặp đầu tiên của `brute` thay vì chấp nhận mọi cặp hợp lệ
cả hai cặp đều đúng vì đều gồm hai vị trí khác nhau hợp lệ và có tổng đúng bằng `600`
dòng trong `is_valid` làm `find_hash` bị báo sai là `return result == brute(prices, budget)` vì nó dùng phép so sánh bằng ép kết quả phải trùng hệt cặp đầu tiên của `brute` thay vì chấp nhận mọi cặp hợp lệ
## 3. Ba điều kiện của một cặp hợp lệ
| Điều kiện | Kết quả sai bị loại (ví dụ) |
| hai vị trí phải nằm trong phạm vi danh sách từ `0` đến nhỏ hơn độ dài danh sách | loại cặp có chỉ số âm hoặc vượt quá độ dài ví dụ cặp `-1` và `1` hay cặp `1` và `4` trên danh sách có 4 phần tử |
| vị trí đầu phải nhỏ hơn vị trí sau | loại cặp ghép cùng một phần tử hoặc ngược thứ tự ví dụ cặp `0` và `0` hay cặp `3` và `0` |
| tổng hai giá tại hai vị trí phải bằng đúng giá trị voucher | loại cặp có tổng khác voucher ví dụ cặp `0` và `1` có giá `400 + 100 = 500` khác `600` |
## 4. Trường hợp không có cặp
khi không có cặp nào `is_valid` vẫn phải gọi `brute` để xác định chắc chắn bài toán thực sự vô nghiệm vì chỉ khi `brute` trả về `none` thì đáp án đúng duy nhất mới là `none` nếu không gọi thì khi hàm cần kiểm tra trả `none` ta không biết là vô nghiệm thật hay hàm bỏ sót đáp án
nếu hàm cần kiểm tra trả cặp `0` và `1` cho danh sách rỗng thì `brute` trả về `none` nên kết quả sai bị bắt ngay ở nhánh kiểm tra `brute` trả `none` và hàm trả về `false` vì kết quả không phải `none`
## 5. adjacent_only sau khi sửa
hàm `adjacent_only` qua được bộ 4 vì có cặp `480` và `250` tổng `730` đứng ngay cạnh nhau ở vị trí `2` và `3` và qua được bộ 5 vì có cặp `100` và `500` tổng `600` cũng đứng ngay cạnh nhau ở vị trí `1` và `2`
nếu bỏ bộ 6 khỏi danh sách kiểm tra thì `adjacent_only` sẽ đạt mọi bộ và bị tưởng nhầm là hàm đúng dù nó vẫn bỏ sót các cặp đúng không đứng kề nhau
## 6. Hai bộ dữ liệu bổ sung
bộ dữ liệu bắt hàm trả ngược thứ tự là `[100 200]` với voucher `300` vì chỉ có một cặp đúng là `0` và `1` nếu hàm trả ngược thành `1` và `0` sẽ bị điều kiện vị trí đầu nhỏ hơn vị trí sau loại ngay
bộ dữ liệu bắt hàm ghép một giá với chính nó là `[250 100]` với voucher `500` vì không có hai giá khác nhau cộng lại bằng `500` nhưng `250 + 250 = 500` nên nếu hàm tự ghép vị trí `0` với `0` sẽ bị bắt ngay
## 7. Chi phí của bộ đối chiếu
với `m` bộ dữ liệu mỗi bộ có `n` giá thì hàm `brute` chạy hai vòng lặp lồng nhau mất `o(n^2)` cho mỗi bộ nên tổng chi phí của `cross_check` là `o(m * n^2)` cộng thêm thời gian chạy hàm cần kiểm tra
bộ đối chiếu chỉ dùng dữ liệu nhỏ vì thuật toán vét cạn tốn thời gian bậc hai nếu đưa dữ liệu lớn sẽ chạy rất chậm trong khi dữ liệu nhỏ vẫn đủ phủ các trường hợp biên để kiểm tra tính đúng đắn
## 8. Kết quả cross_check sau khi sửa
| Hàm | Các bộ sai |
| `find_hash` | không sai bộ nào |
| `adjacent_only` | bộ `6` |
| hàm luôn trả `none` | bộ `3` `4` `5` `6` |
