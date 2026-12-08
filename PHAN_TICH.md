# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?
* **Dòng lệnh làm `size` tăng:** Lệnh `playlist.add_first(code)` ở cuối hàm `play_now` gọi phương thức `add_first`, bên trong phương thức này thực thi `self.size += 1`.
* **Dòng lệnh còn thiếu:** Khi gỡ node `ZM003` khỏi vị trí cũ (`prev.next = prev.next.next`), hàm không giảm biến đếm kích thước. Cần bổ sung dòng lệnh `playlist.size -= 1` ngay sau khi gỡ node (hoặc nối trực tiếp node đó lên đầu thay vì gọi `add_first`).

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm
* **Node `tail` trỏ tới:** Sau khi gỡ `ZM004` khỏi cuối danh sách, `playlist.tail` vẫn trỏ tới node `ZM004` cũ (đã bị ngắt khỏi chuỗi liên kết từ `head`), trong khi node cuối thực sự lúc này là `ZM002`.
* **Lệnh cần thêm:** Ngay sau câu lệnh gỡ node (`prev.next = prev.next.next`), kiểm tra nếu `prev.next is None` thì gán lại `playlist.tail = prev`.

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?
* Vòng lặp `while prev.next is not None:` bắt đầu kiểm tra từ `prev.next` (node thứ hai trở đi) nên bỏ qua node `head`.
* Khi `ZM004` đang nằm ở `head`, vòng lặp chạy đến hết danh sách mà không tìm thấy và không gỡ node nào. Sau đó hàm vẫn chạy tiếp lệnh `playlist.add_first("ZM004")`, tạo thêm một node `ZM004` thứ hai ở đầu danh sách.

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?
* Khi tìm `ZM999` không có trong danh sách, vòng lặp `while` chạy tới khi `prev` đứng ở node cuối (`prev.next` là `None`) rồi kết thúc bình thường.
* Hàm không kiểm tra trạng thái tìm thấy hay chưa sau vòng lặp nên luôn thực thi tiếp `playlist.add_first("ZM999")` và trả về `True`.

## 5. Vì sao ZM005 không xuất hiện?
* Phương thức `add_last("ZM005")` chèn node mới vào ngay sau `playlist.tail` (`self.tail.next = node`).
* Do lỗi cập nhật `tail` ở câu 2, `playlist.tail` vẫn đang trỏ tới node `ZM004` cũ đã tách rời khỏi danh sách chính. Vì vậy `ZM005` được nối vào sau node `ZM004` bị tách rời đó, khiến việc duyệt từ `head` (qua `to_text()`) không đi tới được `ZM005`.

## 6. Vì sao danh sách rỗng báo AttributeError?
* Trên danh sách rỗng, `playlist.head` có giá trị `None`.
* Lệnh `prev = playlist.head` gán `prev = None`, dẫn đến biểu thức điều kiện `while prev.next is not None:` truy cập thuộc tính `.next` trên đối tượng `None` (`NoneType`) và phát sinh lỗi `AttributeError`.

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp | Việc cần làm | Trả về |
|---|---|---|
| Danh sách rỗng | Kiểm tra `playlist.head is None`, không làm gì cả | `False` |
| Bài đã ở đầu | Kiểm tra `playlist.head.value == code`, giữ nguyên danh sách | `True` |
| Bài ở giữa | Gỡ node khỏi vị trí hiện tại (`prev.next = target.next`), nối node lên trước `head` và cập nhật `head` mới | `True` |
| Bài ở cuối | Gỡ node cuối (`prev.next = None`), cập nhật `playlist.tail = prev`, đưa node lên làm `head` mới | `True` |
| Không có bài | Duyệt hết danh sách không thấy `code`, giữ nguyên danh sách | `False` |

## 8. Big-O thời gian của play_now và lý do
* **Độ phức tạp thời gian:** $O(n)$, với $n$ là số lượng bài hát trong danh sách phát.
* **Lý do:** Trong trường hợp xấu nhất (bài cần tìm nằm ở cuối danh sách hoặc không tồn tại), vòng lặp `while` phải duyệt tuần tự qua toàn bộ $n$ node từ đầu đến cuối danh sách. Các thao tác hoán đổi con trỏ `next`, `head`, `tail` sau khi tìm thấy đều thực hiện trong thời gian hằng số $O(1)$.