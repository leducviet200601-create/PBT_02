Phần A :
Câu A1:
type="email" → Ô nhập text, thường có bàn phím email trên mobile (có @, .com), hiển thị giống textbox → Tự kiểm tra định dạng có ký tự @ và domain hợp lệ → Dùng cho đăng ký tài khoản, nhập email nhận hóa đơn
type="password" → Ô nhập text nhưng ký tự được ẩn (••••) → Không validate nội dung nhưng có thể kết hợp required, minlength → Dùng cho đăng nhập, đặt mật khẩu
type="number" → Ô nhập số, có nút tăng/giảm (spinner) → Chỉ cho nhập số, có thể giới hạn min/max → Dùng để nhập số lượng sản phẩm khi mua hàng
type="tel" → Ô nhập số điện thoại, mobile hiển thị bàn phím số → Không validate chặt chẽ (chỉ hỗ trợ pattern) → Dùng cho nhập số điện thoại giao hàng
type="url" → Ô nhập text → Tự kiểm tra định dạng URL (phải có http/https) → Dùng khi người bán nhập link sản phẩm hoặc website
type="date" → Hiển thị bộ chọn ngày (calendar picker) → Tự kiểm tra đúng định dạng ngày → Dùng chọn ngày giao hàng hoặc ngày sinh
type="time" → Hiển thị bộ chọn giờ → Kiểm tra định dạng giờ hợp lệ → Dùng chọn khung giờ giao hàng
type="file" → Nút chọn file từ máy → Có thể giới hạn loại file bằng accept → Dùng để upload ảnh sản phẩm hoặc avatar
type="checkbox" → Ô vuông tích chọn nhiều giá trị → Không validate riêng (có thể required) → Dùng chọn nhiều tùy chọn như “Nhận email khuyến mãi”, chọn nhiều filter sản phẩm
type="radio" → Nhóm nút tròn, chỉ chọn 1 trong nhiều → Đảm bảo chỉ chọn một giá trị trong nhóm → Dùng chọn phương thức thanh toán (COD, thẻ, ví điện tử)  

Câu A2:
TH1:
<input type="text" required value="">
Kết quả :Không submit được 
Lý do :
required bắt buộc phải có giá trị
value="" nghĩa là đang rỗng
Trình duyệt sẽ báo lỗi kiểu: "Please fill out this field."

TH2:
<input type="email" value="abc">
Kết quả :Không submit được 
Lý do:
type="email" yêu cầu đúng định dạng email
"abc" không có @ và domain
Trình duyệt báo lỗi: "Please include an '@' in the email address.".

TH3:
<input type="number" min="1" max="10" value="15">
Kết quả : Không submit được 
Lý do :
Giá trị phải nằm trong [1, 10]
15 > max
 Lỗi: "Value must be less than or equal to 10."

TH4:
<input type="text" pattern="[0-9]{10}" value="abc123">
Kết quả :Không submit được 
Lý do :
pattern="[0-9]{10}" yêu cầu đúng 10 chữ số
"abc123":
Có chữ cái 
Không đủ 10 ký tự 
Lỗi: "Please match the requested format."

TH5:
<input type="password" minlength="8" value="123">
Kết quả : Không submit được 
Lý do:
minlength="8" yêu cầu ≥ 8 ký tự
"123" chỉ có 3 ký tự
Lỗi: "Please lengthen this text to 8 characters or more."

Câu A3 :
1. Tại sao <label for="email"> quan trọng cho người dùng screen reader?
<label for="email"> giúp liên kết rõ ràng giữa nhãn (label) và ô nhập liệu (input) thông qua thuộc tính for và id. Khi đó, screen reader có thể đọc chính xác tên của trường input (ví dụ: “Email”) thay vì chỉ đọc chung chung là “edit text”.
-Điều này giúp người dùng khiếm thị:
    Hiểu được mục đích của ô nhập liệu
    Biết cần nhập thông tin gì
    Điều hướng form dễ dàng hơn.
2. Khi nào dùng <fieldset> + <legend>? Cho ví dụ cụ thể. 

<fieldset> và <legend> được sử dụng khi cần nhóm các input có liên quan về mặt ngữ nghĩa, đặc biệt là các lựa chọn cùng một chủ đề.
Chúng giúp screen reader hiểu rằng các phần tử bên trong thuộc cùng một nhóm và cung cấp ngữ cảnh chung.
Ví dụ cụ thể :
<fieldset>
  <legend>Phương thức thanh toán</legend>

  <input type="radio" id="cod" name="payment">
  <label for="cod">Thanh toán khi nhận hàng</label>

  <input type="radio" id="card" name="payment">
  <label for="card">Thẻ tín dụng</label>
</fieldset>

3. aria-label dùng khi nào? Tại sao KHÔNG nên dùng khi đã có <label>?

aria-label được sử dụng khi một phần tử không có nhãn hiển thị trên giao diện nhưng vẫn cần cung cấp mô tả cho screen reader. 
Không nên dùng aria-label khi đã có <label> vì:
Có thể gây trùng lặp hoặc xung đột thông tin mà screen reader đọc
Làm mất tính nhất quán nếu nội dung giữa label và aria-label khác nhau
Vi phạm nguyên tắc: ưu tiên sử dụng HTML semantic (như <label>) trước, chỉ dùng ARIA khi không có giải pháp HTML phù hợp.

Câu A4 :
1. Thuộc tính loading="lazy" trên <img> là gì? Cải thiện gì? Khi nào KHÔNG nên dùng?

loading="lazy" là thuộc tính giúp trì hoãn việc tải ảnh cho đến khi ảnh gần xuất hiện trong viewport (màn hình người dùng).

Cải thiện:

Giảm thời gian tải ban đầu (page load nhanh hơn)
Giảm băng thông (không tải ảnh chưa cần thiết)
Cải thiện hiệu năng, đặc biệt với trang có nhiều ảnh (ví dụ: danh sách sản phẩm)

Khi KHÔNG nên dùng:

Ảnh ở trên cùng (above-the-fold) → cần hiển thị ngay
Ảnh quan trọng cho UX ban đầu (banner, hero image)
Khi gây hiện tượng ảnh xuất hiện trễ làm xấu trải nghiệm người dùng. 

2. Tại sao nên cung cấp nhiều <source> trong <video>? Kể tên ít nhất 3 format phổ biến

Mỗi trình duyệt hỗ trợ các định dạng video khác nhau. Việc cung cấp nhiều <source> giúp:
    Tăng khả năng tương thích giữa các trình duyệt
    Đảm bảo video vẫn phát được nếu một format không được hỗ trợ 
Ví dụ :
<video controls>
  <source src="video.mp4" type="video/mp4">
  <source src="video.webm" type="video/webm">
  <source src="video.ogg" type="video/ogg">
</video>
3 .format phổ biến:
    MP4 (phổ biến nhất)
    WebM
    Ogg.


3. Thuộc tính alt trên <img> dùng để làm gì?

alt (alternative text) cung cấp mô tả cho hình ảnh khi:
    Ảnh không tải được
    Người dùng sử dụng screen reader
    Công cụ tìm kiếm đọc nội dung (SEO)
Giúp cải thiện accessibility và khả năng hiểu nội dung trang.

Viết alt cho các trường hợp:

a. Ảnh sản phẩm iPhone 16
alt nên mô tả rõ sản phẩm:
alt="iPhone 16 màu đen, màn hình 6.1 inch, thiết kế viền mỏng"

b. Ảnh trang trí (decorative)
Không mang ý nghĩa nội dung → để rỗng:
alt=""
c. Ảnh biểu đồ doanh thu Q1/2026
Mô tả nội dung chính của biểu đồ:
alt="Biểu đồ doanh thu quý 1 năm 2026, tăng trưởng từ tháng 1 đến tháng 3, cao nhất vào tháng 3".

Câu A5:
1. Khi nào dùng Cách 1 (<img> đơn lẻ)?
Dùng khi hình ảnh độc lập, không cần chú thích đi kèm hoặc nội dung đã đủ rõ trong ngữ cảnh xung quanh.
 Đặc điểm:
    Đơn giản, nhẹ
    Không cần thêm mô tả hiển thị
    Thường dùng cho ảnh trang trí hoặc icon.
Ví dụ :
<img src="cart-icon.png" alt="Giỏ hàng">
<img src="sale-banner.jpg" alt="Khuyến mãi giảm giá 50%">

2. Khi nào dùng Cách 2 (<figure> + <figcaption>)?

Dùng khi hình ảnh cần chú thích rõ ràng, và caption là một phần quan trọng của nội dung.
Đặc điểm:
    Mang tính semantic cao hơn
    Liên kết chặt chẽ giữa ảnh và mô tả
    Tốt cho accessibility và nội dung học thuật / sản phẩm.
Ví dụ :
<figure>
  <img src="iphone.jpg" alt="iPhone 16 Pro Max 256GB Titan">
  <figcaption>iPhone 16 Pro Max — 25.990.000đ</figcaption>
</figure>
<figure>
  <img src="camera-test.jpg" alt="Ảnh chụp thử bằng camera iPhone 16 ban đêm">
  <figcaption>Ảnh chụp trong điều kiện thiếu sáng</figcaption>
</figure>

Phần C 
Câu C1 :
Lỗi 1: Dòng 2 — Input "Tên" không có <label for>
Vi phạm accessibility, screen reader không biết đây là trường gì
Sửa:
<label for="name">Tên:</label>
<input type="text" id="name" name="name" required>
Lỗi 2: Dòng 4 — Input email không có <label>
 Chỉ dùng placeholder là không đủ cho accessibility
Sửa:
<label for="email">Email:</label>
<input type="email" id="email" name="email" required>
Lỗi 3: Dòng 6–7 — Password không có label
 Không xác định được trường nào là mật khẩu / nhập lại
Sửa:
<label for="password">Mật khẩu:</label>
<input type="password" id="password" name="password" minlength="8" required>

<label for="confirm">Nhập lại mật khẩu:</label>
<input type="password" id="confirm" name="confirm" required>
Lỗi 4: Dòng 9 — Phone dùng type="text"
Không tận dụng validation của HTML5
Sửa:
<label for="phone">Phone:</label>
<input type="tel" id="phone" name="phone" pattern="[0-9]{10}" required>
Lỗi 5: Dòng 9 — Dùng value mặc định cho số điện thoại
Không nên pre-fill dữ liệu cá nhân → gây hiểu nhầm
Sửa:
Xóa value và dùng placeholder nếu cần
<input type="tel" id="phone" name="phone" placeholder="0901234567">
Lỗi 6: Dòng 11–14 — <select> không có label
Không rõ dropdown dùng để làm gì
Sửa:
<label for="city">Thành phố:</label>
<select id="city" name="city" required>
    <option value="">Chọn thành phố</option>
    <option value="hn">Hà Nội</option>
    <option value="hcm">TP.HCM</option>
</select>
Lỗi 7: Dòng 16–18 — Checkbox thiếu input
Có label nhưng không có input → không thể tương tác
 Sửa:
<input type="checkbox" id="terms" name="terms" required>
<label for="terms">Tôi đồng ý điều khoản</label>
Lỗi 8: Toàn form — Thiếu name attributes
Form submit sẽ không gửi dữ liệu nếu không có name
 Sửa:
(Đã bổ sung name trong tất cả các input ở trên)

Câu C2:
1. Regex pattern
CMND/CCCD (đúng 12 chữ số):
pattern="[0-9]{12}"
Giải thích: Chỉ cho phép các ký tự số từ 0–9 và yêu cầu đúng 12 ký tự.
Số tài khoản (10–15 chữ số):
pattern="[0-9]{10,15}"
Giải thích: Chỉ cho phép các ký tự số và độ dài từ 10 đến 15 chữ số.
2. HTML5 validation có đủ an toàn cho ứng dụng ngân hàng không? Tại sao?
HTML5 validation không đủ an toàn cho ứng dụng ngân hàng.
Lý do:
Validation chỉ thực hiện ở phía client (trình duyệt), người dùng có thể dễ dàng bỏ qua.
Có thể tắt validation bằng thuộc tính novalidate hoặc chỉnh sửa HTML bằng DevTools.
Có thể gửi request trực tiếp đến server bằng các công cụ như Postman hoặc curl mà không cần thông qua giao diện.
Kết luận: HTML5 validation chỉ hỗ trợ cải thiện trải nghiệm người dùng, không có giá trị đảm bảo an toàn. Hệ thống ngân hàng bắt buộc phải kiểm tra dữ liệu ở phía backend.
3. Ba loại validation HTML5 không thể thực hiện
So sánh giữa các trường dữ liệu
Ví dụ: kiểm tra mật khẩu và nhập lại mật khẩu có trùng nhau hay không.
Kiểm tra dữ liệu với hệ thống
Ví dụ: kiểm tra số tài khoản có tồn tại hoặc CMND đã được đăng ký chưa.
Kiểm tra logic nghiệp vụ phức tạp
Ví dụ: PIN không được là dãy số dễ đoán như 123456, hoặc email phải thuộc một domain cụ thể.
4. Hai rủi ro bảo mật nếu chỉ validate phía frontend
Bị bypass validation và chèn dữ liệu độc hại
Người dùng có thể gửi dữ liệu không hợp lệ hoặc mã độc như SQL Injection hoặc XSS nếu backend không kiểm tra lại.
Gian lận và thao túng dữ liệu
Người dùng có thể gửi các giá trị không hợp lệ như số tài khoản sai, số tiền bất thường, gây sai lệch dữ liệu hoặc ảnh hưởng đến hệ thống tài chính.