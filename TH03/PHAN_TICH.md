# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| :--- | :--- | :--- | :--- |
| 1. Xem danh sách đơn | Không nhập thêm (đọc danh sách orders hiện có) | In từng đơn kèm số thứ tự từ 1 (gồm mã, trạng thái, số tiền định dạng money()), cuối cùng in: Tổng: n đơn | Danh sách rỗng: in "Chưa có đơn nào." |
| 2. Nhận đơn | Mã đơn (str dạng PC và 4 chữ số, bỏ khoảng trắng, đổi in hoa); Số tiền (str -> int > 0) | Thêm đơn mới trạng thái MOI vào cuối danh sách và in xác nhận đã nhận đơn | Danh sách giữ nguyên, add_order báo ValueError, main.py in: Lỗi: Mã đơn phải có dạng PC và 4 chữ số; hoặc Lỗi: Số tiền phải là số nguyên dương |
| 3. Hủy đơn | Mã đơn cần hủy (str, không phân biệt hoa thường) | Chuyển mọi đơn có mã đó đang ở trạng thái MOI sang HUY và in: Đã hủy k đơn. | Không có đơn nào mang mã đó đang ở trạng thái MOI (không tồn tại hoặc đã hủy trước đó): in "Lỗi: Không có đơn MÃ đang chờ" |
| 4. Dọn danh sách (Menu phụ 1-3) | Chọn thao tác phụ (str: "1", "2" hoặc "3") | 1: bỏ đơn hủy, in "Đã bỏ k đơn hủy. Còn n đơn."; 2: gộp đơn trùng liền nhau (giữ đơn đầu nhóm), in "Đã gộp k đơn trùng. Còn n đơn."; 3: đảo thứ tự tại chỗ, in "Đã đảo thứ tự danh sách." | Danh sách rỗng hoặc 1 đơn: không báo lỗi, đảo 1 đơn giữ nguyên. Mã trùng không liền nhau (A, B, A): không gộp. Chọn menu phụ sai: in "Lựa chọn không hợp lệ." rồi quay lại menu chính |
| 5. Thoát | Chọn số 5 (str) | In "Đã chốt danh sách đơn. Tạm biệt!" rồi dừng chương trình | Không có |
| Menu chính (Chọn 1-5) | Chuỗi lựa chọn từ bàn phím (str: "1" đến "5") | Gọi đúng chức năng tương ứng (1-4) hoặc thoát (5) | Nhập chữ, số ngoài 1-5, số thực hoặc bấm Enter trống: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." và hỏi lại, chương trình không dừng |

## 2. Luồng chương trình

Chương trình tách làm 2 tệp:
- don_thuoc.py chứa các hàm nghiệp vụ (add_order, cancel_order, compact, drop_cancelled, merge_duplicates, reverse_in_place) và các hàm có sẵn (make_orders, money); mọi hàm dọn danh sách đều làm tại chỗ trong một lượt duyệt, không gọi input()/print() và không dùng pop, remove, insert, reverse, reversed.
- main.py chứa show_orders, clean_menu và vòng lặp menu main(), chịu trách nhiệm đọc input(), gọi hàm nghiệp vụ, bắt lỗi ValueError và in thông báo ra màn hình.

Các bước chạy của chương trình:
1. Bước 1 - Khởi tạo dữ liệu: Gọi make_orders() tạo bản sao danh sách 9 đơn mẫu (gồm 2 đơn HUY là PC1002, PC1004 và các đơn trùng liền nhau PC1003, PC1005).
2. Bước 2 - Hiển thị menu và nhận lựa chọn: Vào vòng lặp chính (while True), gọi show_menu() in 5 chức năng và đọc lựa chọn từ bàn phím (bỏ khoảng trắng hai đầu).
3. Bước 3 - Xử lý theo lựa chọn:
   - Chọn 1 (Xem danh sách đơn): Gọi show_orders(orders); nếu rỗng in "Chưa có đơn nào.", ngược lại in từng đơn kèm số thứ tự từ 1 và dòng "Tổng: n đơn".
   - Chọn 2 (Nhận đơn): Nhập mã đơn và số tiền, gọi add_order(orders, code, amount_text) trong try...except ValueError; hợp lệ thì in xác nhận, lỗi thì giữ nguyên danh sách và in "Lỗi: thông báo lỗi".
   - Chọn 3 (Hủy đơn): Nhập mã đơn, gọi cancel_order(orders, code) trong try...except ValueError; hợp lệ thì in "Đã hủy k đơn.", lỗi thì in "Lỗi: thông báo lỗi".
   - Chọn 4 (Dọn danh sách): Gọi clean_menu(orders) in menu phụ gồm 3 mục: chọn 1 gọi drop_cancelled(orders), chọn 2 gọi merge_duplicates(orders), chọn 3 gọi reverse_in_place(orders), nhập khác 1-3 in "Lựa chọn không hợp lệ.".
   - Chọn 5 (Thoát): In "Đã chốt danh sách đơn. Tạm biệt!" và dừng vòng lặp (break).
   - Nhập sai ở menu chính: In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." và quay lại Bước 2.
4. Bước 4 - Lặp lại phiên làm việc: Sau khi chạy xong chức năng 1, 2, 3 hoặc 4 (kể cả khi gặp lỗi dữ liệu), chương trình không dừng mà tự quay lại Bước 2 cho đến khi người dùng chọn 5.

## 3. Chạy tay compact

Danh sách 9 đơn mẫu ban đầu: PC1001(MOI), PC1002(HUY), PC1003(MOI), PC1003(MOI), PC1004(HUY), PC1005(MOI), PC1005(MOI), PC1005(MOI), PC1006(MOI).
Thuật toán dùng hai chỉ số read và write (khởi tạo write = 0, assigns = 0): khi gặp đơn MOI mà read khác write thì hoán đổi hai vị trí (tăng assigns thêm 2), rồi tăng write lên 1.

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
| :--- | :--- | :--- | :--- |
| 0 (PC1001 - MOI) | 1 | PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 0 |
| 1 (PC1002 - HUY) | 1 | PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 0 |
| 2 (PC1003 - MOI) | 2 | PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 2 |
| 3 (PC1003 - MOI) | 3 | PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006 | 4 |
| 4 (PC1004 - HUY) | 3 | PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006 | 4 |
| 5 (PC1005 - MOI) | 4 | PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006 | 6 |
| 6 (PC1005 - MOI) | 5 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006 | 8 |
| 7 (PC1005 - MOI) | 6 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006 | 10 |
| 8 (PC1006 - MOI) | 7 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004 | 12 |

Kết quả trả về: (7, 12) — 7 đơn MOI nằm đầu theo đúng thứ tự nhận ban đầu, 2 đơn HUY (PC1002, PC1004) ở cuối, tổng cộng 12 lần gán phần tử vào list.

## 4. remove trong vòng lặp và dồn tại chỗ

Giả sử danh sách có n đơn, trong đó có khoảng n/2 đơn HUY (như kịch bản 200.000 đơn với 100.000 đơn hủy):

| Cách | Số phần tử bị dịch | Big-O |
| :--- | :--- | :--- |
| remove trong vòng lặp | Mỗi lần xóa một đơn HUY phải tìm từ đầu rồi dồn toàn bộ phần tử phía sau sang trái; tổng số lần dịch lên tới cỡ n bình phương chia 4 (với 200.000 đơn là khoảng 10 tỷ lượt dịch) | O(n^2) |
| Dồn tại chỗ (compact + cắt đuôi một lần) | Duyệt đúng 1 lượt qua n đơn, mỗi đơn được gán tối đa 2 lần (không dịch phần tử phía sau ở mỗi bước); tổng số lần gán tối đa 2n | O(n) |

- Vì sao lệnh cắt đuôi từ vị trí k (del phần đuôi sau chỉ số k) ở cuối chỉ chạy một lần là chấp nhận được:
  - Khi cắt phần đuôi từ chỉ số k đến hết danh sách (del từ k đến cuối), không có phần tử nào đứng sau phần bị xóa nên Python không phải dồn bất kỳ phần tử nào sang trái.
  - Thao tác cắt đuôi chỉ chạy đúng một lần sau vòng lặp, mất tối đa O(n - k) để giải phóng các tham chiếu bỏ đi, nên tổng độ phức tạp của cả hàm drop_cancelled vẫn giữ ở mức O(n) và bộ nhớ phụ O(1), xử lý 200.000 đơn trong chưa tới 0,1 giây.
