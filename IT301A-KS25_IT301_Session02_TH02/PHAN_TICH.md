# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem kho sách** | Không | Danh sách từng đầu sách kèm STT dạng `1. FB001 \| Đắc Nhân Tâm \| tồn 12 \| 86.000đ` và dòng tổng: `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>` | Kho rỗng in: `Kho sách đang trống.` |
| **2. Nhập sách** | - Mã đã có: `Mã sách` (str), `Số lượng nhập thêm` (str)<br>- Mã mới: `Mã sách` (str), `Tên sách` (str), `Giá bán (đồng)` (str), `Số lượng nhập` (str) | - Mã đã có: `Mã đã có: <tên> (tồn <n>).` và `Đã cộng thêm sách. Tồn mới: <n_mới>.`<br>- Mã mới: `Đã thêm sách mới <MÃ>. Kho có <n> đầu sách.` | - Số lượng không hợp lệ: `Lỗi: Số lượng phải là số nguyên dương`<br>- Mã sách rỗng: `Lỗi: Mã sách không được để trống`<br>- Tên sách rỗng: `Lỗi: Tên sách không được để trống`<br>- Giá bán không hợp lệ: `Lỗi: Giá bán phải là số nguyên dương` |
| **3. Bán sách** | `Mã sách` (str), `Số lượng bán` (str) | `Đã bán. <tên sách> còn <n> cuốn.` | - Mã sách không có: `Lỗi: Mã sách <MÃ> không có trong kho`<br>- Bán quá tồn: `Lỗi: Không đủ sách: còn <n> cuốn`<br>- Số lượng không hợp lệ: `Lỗi: Số lượng phải là số nguyên dương` |
| **4. Top 3 sách tồn nhiều nhất** | Không | Dòng tiêu đề `Top 3 sách tồn nhiều nhất:` và danh sách tối đa 3 đầu sách tồn cao nhất có số thứ tự | Kho rỗng in: `Kho sách đang trống.` (Nếu kho có ít hơn 3 đầu sách thì in toàn bộ sách hiện có). |
| **Menu chính** | Lựa chọn `1-5` (str) | Gọi chức năng tương ứng; chọn `5` in `Đã đóng sổ kho. Hẹn gặp lại!` và thoát | Nhập ngoài 1-5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hiển thị lại menu. |

## 2. Luồng chương trình

1. **Khởi tạo:** Gọi `make_books()` để tạo bản sao kho sách ban đầu.
2. **Vòng lặp menu (`while True`):**
   * Gọi `show_menu()` in tiêu đề và 5 lựa chọn.
   * Đọc lựa chọn từ người dùng bằng `input("Chọn chức năng (1-5): ")`.
   * **Nếu chọn 1:** Gọi `show_books(books)` để in danh sách và tổng hợp kho.
   * **Nếu chọn 2:** Gọi `receive_menu(books)`:
     * Nhập mã sách, kiểm tra tồn tại qua `find_book(books, code)`.
     * Nếu mã đã có: Hiển thị tên, tồn hiện tại; nhập số lượng và gọi `add_stock()`. Bắt lỗi `ValueError` để in `Lỗi: <thông báo>`.
     * Nếu mã mới: Nhập tên, giá bán, số lượng và gọi `add_book()`. Bắt lỗi `ValueError` để in `Lỗi: <thông báo>`.
   * **Nếu chọn 3:** Gọi `sell_menu(books)`:
     * Nhập mã sách và số lượng bán, gọi `sell_book()`. Bắt lỗi `ValueError` để in `Lỗi: <thông báo>`.
   * **Nếu chọn 4:** Gọi `top_menu(books)` để in top 3 sách tồn nhiều nhất.
   * **Nếu chọn 5:** In `Đã đóng sổ kho. Hẹn gặp lại!` và kết thúc vòng lặp (`break`).
   * **Nếu lựa chọn khác:** In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và lặp lại.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

* **Vì sao không sắp xếp thẳng trên danh sách kho:**
  * Danh sách kho gốc lưu trữ theo thứ tự cố định (thứ tự nhập/đăng ký ban đầu). Nếu dùng `.sort()` trực tiếp trên `books`, thứ tự ban đầu sẽ bị thay đổi vĩnh viễn, làm sai lệch sổ kho khi đối chiếu và làm xáo trộn thứ tự hiển thị ở chức năng 1.
  * Ngoài ra, quy tắc nghiệp vụ yêu cầu các sách có cùng số lượng tồn phải giữ nguyên thứ tự ban đầu trong kho.
* **Cách thực hiện và bộ nhớ phụ:**
  * Sử dụng `sorted(books, key=lambda b: b[2], reverse=True)[:k]`. Thuật toán `sorted()` của Python là thuật toán sắp xếp ổn định (*stable sort*), đảm bảo giữ nguyên thứ tự tương đối của các phần tử có tồn kho bằng nhau (ví dụ FB002 đứng trước FB004 cùng tồn 25).
  * Bộ nhớ phụ tốn thêm là **$O(n)$** để tạo một danh sách mới chứa tham chiếu đến các đầu sách đã được sắp xếp, hoàn toàn không làm biến đổi danh sách `books` gốc.

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| **Chức năng 1 (Xem kho sách)** | $O(n)$ | Duyệt qua toàn bộ $n$ đầu sách một lần để định dạng in ấn và tính tổng số cuốn, tổng giá trị kho. |
| **Chức năng 2 (Nhập sách)** | $O(n)$ | Cần gọi `find_book` tìm kiếm tuần tự qua danh sách $n$ phần tử để kiểm tra mã sách đã có hay chưa. Thao tác thêm mới vào cuối danh sách tốn $O(1)$. |
| **Chức năng 3 (Bán sách)** | $O(n)$ | Cần gọi `find_book` tìm kiếm tuần tự qua danh sách $n$ phần tử để định vị đầu sách cần trừ tồn kho. |
| **Chức năng 4 (Top 3 sách tồn nhiều nhất)** | $O(n \log n)$ | Hàm `sorted()` sắp xếp danh sách $n$ đầu sách theo thuật toán Timsort tốn thời gian $O(n \log n)$, sau đó cắt lấy 3 phần tử tốn $O(1)$. |
