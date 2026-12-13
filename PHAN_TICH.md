Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

1. Chạy tay kịch bản với mã hiện tại
Thêm YC01, YC02, YC03: waiting là YC01, YC02, YC03.
add_urgent GAP1: waiting là YC01, YC02, YC03, GAP1.
serve lần 1: waiting còn YC01, YC02, YC03, trả về GAP1.
serve lần 2: waiting còn YC01, YC02, trả về YC03.
serve lần 3: waiting còn YC01, trả về YC02.
add YC04: waiting là YC01, YC04.
serve lần 4: waiting còn YC01, trả về YC04.
serve lần 5: waiting rỗng, trả về YC01.
serve lần 6: waiting rỗng nên pop báo lỗi IndexError: pop from an empty deque.
Hàng đang hoạt động như ADT ngăn xếp Stack vì cùng thêm và lấy ở một đầu bên phải.

2. Vì sao GAP1 vẫn ra đầu tiên
GAP1 tình cờ ra trước chỉ vì được gọi append sau cùng ngay trước lệnh serve bằng pop ở cuối hàng.
Nếu thêm một yêu cầu thường sau GAP1 thì yêu cầu thường đó nằm ở cuối nên sẽ bị pop ra trước cả GAP1, làm yêu cầu gấp vẫn phải chờ.

3. Sửa serve, add_urgent và hai yêu cầu gấp
Sửa add_urgent dùng appendleft để đưa vào đầu hàng và serve dùng popleft để lấy ở đầu hàng.
Với hai yêu cầu gấp G1 rồi G2: G1 vào đầu trước, sau đó G2 vào trước G1 nên G2 được phục vụ trước G1, đúng với đặc tả nhiều yêu cầu gấp thì cái đến sau đứng trước.

4. Hàng rỗng
Sửa serve kiểm tra if not self.waiting: return None trước khi gọi popleft.
Không nên ghi None vào recent vì recent chỉ lưu mã 3 yêu cầu đã được phục vụ gần nhất.

5. recent với maxlen
Khi đã đủ 3 mã mà thêm mới bằng appendleft ở đầu bên trái thì mã cũ nhất ở cuối bên phải tự động bị bỏ.
Nếu đổi sang append ở bên phải thì mã cũ nhất ở bên trái bị đẩy bỏ, còn mã mới nhất nằm ở cuối nên recent_list phải đảo ngược thứ tự danh sách khi trả về.

6. Bộ dữ liệu thử
Hàng rỗng gọi serve: mong đợi None và recent_list rỗng; sau sửa đều đúng.
Chỉ có yêu cầu gấp G1 rồi G2: mong đợi phục vụ G2 rồi G1; sau sửa đều đúng.
Phục vụ 5 lượt A, B, C, D, E rồi xem gần nhất: mong đợi E, D, C; sau sửa đều đúng.
Xen kẽ thêm A, B, thêm gấp G1, phục vụ 1, thêm C, phục vụ hết: mong đợi phục vụ lần lượt G1, A, B, C; sau sửa đều đúng.

7. Big-O của bốn thao tác sau khi sửa
add: O 1 vì append vào cuối deque.
add_urgent: O 1 vì appendleft vào đầu deque.
serve: O 1 vì popleft ở đầu deque và appendleft vào recent.
recent_list: O 1 vì chuyển tối đa 3 phần tử của recent sang list.
