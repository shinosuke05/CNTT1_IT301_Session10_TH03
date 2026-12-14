# Phân tích và thiết kế: mẫu in Sapo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các mẫu in | Chọn menu '1' (str) | In danh sách đánh số từ 1. các mẫu hiện có trong templates | Không có đầu vào chuỗi mẫu; luôn hiển thị đầy đủ danh sách mẫu đang lưu. |
| 2. Thêm mẫu in | Chọn menu '2', nhập chuỗi raw (str) | Bỏ khoảng trắng hai đầu (clean), thêm vào cuối templates và in Đã thêm mẫu <n>. | Bẫy 1 (([)]): Lỗi: Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2<br>Bẫy 2 ("{" "}" / 'Lời cảm ơn "hẹn gặp lại'): hợp lệ thì thêm bình thường; thiếu nháy đóng in Lỗi: Vị trí 12: dấu nháy kép chưa được đóng<br>Bẫy 3 (a)(): Lỗi: Vị trí 2: dấu ')' không có dấu mở<br>Bẫy 4 ({[( ): Lỗi: Vị trí 3: dấu '(' chưa được đóng<br>Bẫy 5 (rỗng / > 200 ký tự): Lỗi: Mẫu in phải có từ 1 đến 200 ký tự (không thêm vào danh sách). |
| 3. Kiểm tra một mẫu | Chọn menu '3', chọn chế độ '1' hoặc '2' (str), nhập chuỗi raw (str) | Chế độ 1: in Hợp lệ<br>Chế độ 2: in Hợp lệ | Chế độ 1 (lỗi ngoặc): in Không hợp lệ<br>Chế độ 2 (lỗi ngoặc): in nguyên văn thông báo lỗi đầu tiên từ check_template (ví dụ Bẫy 1: Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2; Bẫy 2 thiếu nháy: Vị trí 12: dấu nháy kép chưa được đóng; Bẫy 3: Vị trí 2: dấu ')' không có dấu mở; Bẫy 4: Vị trí 3: dấu '(' chưa được đóng)<br>Bẫy 5 (menu phụ sai): in Lựa chọn không hợp lệ. và quay về menu chính; mẫu rỗng / > 200 ký tự in Lỗi: Mẫu in phải có từ 1 đến 200 ký tự. |
| 4. Thoát | Chọn menu '4' (str) | In Đã lưu các mẫu in. Tạm biệt! và kết thúc chương trình | Bẫy 5 (menu chính nhập sai, ví dụ 'x', '', '5'): in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4. và lặp lại menu chính, không dừng chương trình. |

## 2. Luồng chương trình
1. Khởi tạo danh sách mẫu ban đầu templates = make_templates().
2. Bắt đầu vòng lặp vô hạn while True:
   - Gọi show_menu() để hiển thị 4 chức năng.
   - Đọc choice = input("Chọn chức năng (1-4): ").strip().
   - Nếu choice == "1": duyệt templates với enumerate(..., start=1) và in từng dòng <stt>. <mẫu>.
   - Nếu choice == "2": đọc chuỗi mẫu raw; gọi add_template(templates, raw) trong khối try ... except ValueError. Nếu hợp lệ, in Đã thêm mẫu <len>.; nếu bắt được ValueError, in Lỗi: <thông báo>.
   - Nếu choice == "3": in menu phụ 1. Chỉ báo đúng/sai  2. Chi tiết lỗi và đọc mode.
     - Nếu mode không thuộc {"1", "2"}: in Lựa chọn không hợp lệ. và continue về menu chính.
     - Đọc chuỗi raw, gọi clean(raw) trong khối try ... except ValueError (nếu lỗi độ dài/rỗng thì in Lỗi: <thông báo> và continue).
     - Nếu mode == "1": in "Hợp lệ" nếu is_balanced(cleaned) đúng, ngược lại in "Không hợp lệ".
     - Nếu mode == "2": gọi err = check_template(cleaned); nếu err is None thì in "Hợp lệ", ngược lại in err.
   - Nếu choice == "4": in Đã lưu các mẫu in. Tạm biệt! và break thoát vòng lặp.
   - Trường hợp khác: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4..

Luồng xử lý bên trong check_template(text):
- Tạo stack = LinkedStack() và biến quote_pos = None.
- Duyệt từng ký tự ch kèm vị trí pos từ 1 đến len(text):
  - Gặp '"': bật/tắt trạng thái trong nháy kép (quote_pos = pos nếu đang None, ngược lại đặt về None).
  - Nếu quote_pos is not None: bỏ qua ký tự (không xét ngoặc bên trong nháy kép).
  - Nếu ch là ngoặc mở (, [, {: đẩy cặp (ch, pos) lên đỉnh stack.
  - Nếu ch là ngoặc đóng ), ], }:
    - Nếu stack.is_empty(): trả ngay "Vị trí <pos>: dấu '<ch>' không có dấu mở".
    - Ngược lại pop() lấy (open_ch, open_pos); nếu PAIRS[ch] != open_ch thì trả ngay "Vị trí <pos>: dấu '<ch>' không khớp với '<open_ch>' ở vị trí <open_pos>".
- Hết vòng lặp:
  - Nếu quote_pos is not None: trả "Vị trí <quote_pos>: dấu nháy kép chưa được đóng".
  - Nếu not stack.is_empty(): lấy (open_ch, open_pos) = stack.peek() (ngoặc mở gần cuối nhất) và trả "Vị trí <open_pos>: dấu '<open_ch>' chưa được đóng".
  - Ngược lại trả None.

## 3. Chạy tay check_template

| Mẫu | Ký tự (vị trí) | Ngăn xếp (đáy -> đỉnh) | Kết luận |
|---|---|---|---|
| Giảm (10%] | '(' (6) | [('(', 6)] | Đẩy ngoặc mở ( tại vị trí 6 lên đỉnh. |
| Giảm (10%] | ']' (10) | [] (sau khi pop) | pop() được ('(', 6); ']' không khớp '(' $\rightarrow$ dừng và trả lỗi: Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6. |
| ([)] | '(' (1) | [('(', 1)] | Đẩy ngoặc mở ( tại vị trí 1 lên đỉnh. |
| ([)] | '[' (2) | [('(', 1), ('[', 2)] | Đẩy ngoặc mở [ tại vị trí 2 lên đỉnh. |
| ([)] | ')' (3) | [('(', 1)] (sau khi pop) | pop() được ('[', 2); ')' không khớp '[' $\rightarrow$ dừng và trả lỗi: Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2. |

## 4. Big-O, bộ nhớ
 Vì sao chỉ đếm số ngoặc mở và đóng là không đủ:
  Việc đếm số lượng chỉ kiểm tra được tổng số ngoặc mở có bằng tổng số ngoặc đóng hay không, hoàn toàn bỏ qua thứ tự lồng nhau và vị trí ngữ cảnh. Ví dụ:
   Mẫu ([)] có 1 (, 1 ), 1 [, 1 ] (bằng nhau về số lượng) nhưng các cặp ngoặc đan chéo nhau sai cú pháp.
   Mẫu )( có 1 ) và 1 ( nhưng ngoặc đóng xuất hiện trước khi có ngoặc mở.
   Ngoặc nằm trong cặp dấu nháy kép "..." (như "(không xuất hóa đơn đỏ") là văn bản nguyên văn chứ không phải biến, nên nếu chỉ đếm ký tự ngoặc toàn chuỗi sẽ báo lỗi oan hoặc bù trừ sai cho ngoặc thật bên ngoài.
   Đếm số lượng cũng không xác định được vị trí ký tự đầu tiên gây lỗi để báo cho người dùng sửa.

 Độ phức tạp thời gian (Big-O) theo độ dài mẫu $n$:
   Hàm check_template(text) duyệt qua chuỗi text đúng một lượt từ trái sang phải ($n$ bước). Tại mỗi ký tự, các thao tác kiểm tra trạng thái nháy kép, push, pop, peek, is_empty của LinkedStack đều tốn $O(1)$. Do đó độ phức tạp thời gian là $O(n)$ trong mọi trường hợp (tốt nhất, trung bình và xấu nhất).

 Bộ nhớ ngăn xếp nhiều nhất khi nào:
   Ngăn xếp LinkedStack lưu các ngoặc mở chưa gặp ngoặc đóng tương ứng. Bộ nhớ phụ của ngăn xếp đạt cực đại $O(n)$ (lưu tối đa $n$ nút, với đề bài giới hạn tối đa $200$ nút) khi toàn bộ mẫu in đều là các dấu ngoặc mở liên tiếp nhau ở ngoài nháy kép mà không có dấu ngoặc đóng nào, ví dụ: "((([[[{{{..." (độ sâu lồng nhau bằng đúng chiều dài chuỗi $n$).