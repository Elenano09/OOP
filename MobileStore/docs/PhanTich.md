# Phân tích yêu cầu – MobileStore

## 1. Tác nhân

| Tên | Loại | Mô tả | Quyền hạn |
|---|---|---|---|
| Khách vãng lai | Chính | Người dùng chưa đăng nhập. | Đăng ký, kích hoạt, đăng nhập, đặt lại mật khẩu; tìm và xem điện thoại; hỏi chatbot. |
| Khách hàng | Chính | Người dùng đã đăng nhập, kế thừa Khách vãng lai. | Thêm quyền dùng giỏ hàng, đặt hàng, thanh toán, theo dõi đơn của chính mình. |
| Quản trị viên | Chính | Người vận hành cửa hàng, kế thừa Khách hàng. | Thêm quyền quản lý sản phẩm, đơn hàng, voucher, tài khoản và xem thống kê. |
| Dịch vụ Email | Phụ | Hệ thống ngoài gửi OTP và hóa đơn (chế độ File hoặc SMTP). | Chỉ nhận yêu cầu gửi email từ Server. |
| Cổng thanh toán mô phỏng | Phụ | Hệ thống ngoài giả lập thanh toán online. | Chỉ nhận yêu cầu thanh toán và trả kết quả cho Server. |

## 2. Use case

Dấu (*) là chức năng đề xuất thêm, chưa được nêu rõ trong mô tả hệ thống.

### 2.1. Tài khoản

| Mã | Tên | Tác nhân chính | Mô tả | Ưu tiên |
|---|---|---|---|---|
| UC-01 | Đăng ký tài khoản | Khách vãng lai | Tạo tài khoản mới và nhận mã OTP kích hoạt qua email. | Bắt buộc |
| UC-02 | Kích hoạt tài khoản bằng OTP | Khách vãng lai | Nhập mã OTP để kích hoạt tài khoản vừa đăng ký. | Bắt buộc |
| UC-03 | Gửi lại mã OTP | Khách vãng lai | Yêu cầu gửi mã OTP mới khi mã cũ hết hạn hoặc chưa nhận được. | Nên có |
| UC-04 | Đăng nhập | Khách vãng lai | Đăng nhập bằng email và mật khẩu để được cấp quyền theo vai trò. | Bắt buộc |
| UC-05 | Đăng xuất | Khách hàng | Kết thúc phiên làm việc và thu hồi token. | Bắt buộc |
| UC-06 | Đặt lại mật khẩu | Khách vãng lai | Đặt mật khẩu mới sau khi xác thực bằng OTP gửi qua email. | Nên có |
| UC-07 | Cập nhật thông tin cá nhân (*) | Khách hàng | Sửa hồ sơ, địa chỉ nhận hàng hoặc đổi mật khẩu. | Mở rộng |

### 2.2. Mua sắm

| Mã | Tên | Tác nhân chính | Mô tả | Ưu tiên |
|---|---|---|---|---|
| UC-08 | Tìm kiếm và lọc điện thoại | Khách vãng lai | Tìm điện thoại theo tên, hãng hoặc khoảng giá. | Bắt buộc |
| UC-09 | Xem chi tiết điện thoại | Khách vãng lai | Xem giá, cấu hình và tình trạng còn hàng của một điện thoại. | Bắt buộc |
| UC-10 | Thêm vào giỏ hàng | Khách hàng | Chọn điện thoại và số lượng để đưa vào giỏ. | Bắt buộc |
| UC-11 | Quản lý giỏ hàng | Khách hàng | Xem, đổi số lượng hoặc xóa sản phẩm trong giỏ. | Bắt buộc |

### 2.3. Đơn hàng

| Mã | Tên | Tác nhân chính | Mô tả | Ưu tiên |
|---|---|---|---|---|
| UC-12 | Đặt hàng | Khách hàng | Nhập thông tin giao hàng, chọn phương thức thanh toán và tạo đơn từ giỏ. | Bắt buộc |
| UC-13 | Áp dụng voucher | Khách hàng | Nhập mã giảm giá để được tính lại tổng tiền đơn hàng. | Bắt buộc |
| UC-14 | Xác nhận đơn bằng OTP | Khách hàng | Nhập mã OTP nhận qua email để xác nhận đơn hàng. | Bắt buộc |
| UC-15 | Thanh toán khi nhận hàng (COD) | Khách hàng | Chọn trả tiền mặt khi nhận hàng. | Bắt buộc |
| UC-16 | Thanh toán online mô phỏng | Khách hàng | Thanh toán đơn qua cổng mô phỏng và nhận kết quả thành công hoặc thất bại. | Bắt buộc |
| UC-17 | Nhận email hóa đơn | Khách hàng | Nhận hóa đơn của đơn hàng qua email. | Bắt buộc |
| UC-18 | Theo dõi đơn hàng | Khách hàng | Xem danh sách, chi tiết và trạng thái các đơn của mình. | Bắt buộc |
| UC-19 | Hủy đơn hàng (*) | Khách hàng | Hủy đơn khi đơn chưa được giao. | Nên có |

### 2.4. Chatbot

| Mã | Tên | Tác nhân chính | Mô tả | Ưu tiên |
|---|---|---|---|---|
| UC-20 | Tư vấn chọn điện thoại | Khách vãng lai | Hỏi chatbot để được gợi ý máy theo hãng hoặc ngân sách. | Bắt buộc |
| UC-21 | Hỏi đáp chính sách | Khách vãng lai | Hỏi về phí ship, thanh toán, bảo hành và voucher. | Nên có |
| UC-22 | Tra cứu đơn hàng qua chatbot | Khách hàng | Hỏi chatbot về trạng thái đơn hàng của mình. | Nên có |

### 2.5. Quản trị

| Mã | Tên | Tác nhân chính | Mô tả | Ưu tiên |
|---|---|---|---|---|
| UC-23 | Quản lý sản phẩm (*) | Quản trị viên | Thêm, sửa, ẩn điện thoại và cập nhật tồn kho. | Bắt buộc |
| UC-24 | Quản lý đơn hàng (*) | Quản trị viên | Xem mọi đơn và cập nhật trạng thái xử lý, giao hàng. | Bắt buộc |
| UC-25 | Quản lý voucher (*) | Quản trị viên | Tạo, sửa hoặc ngừng mã giảm giá. | Nên có |
| UC-26 | Quản lý tài khoản (*) | Quản trị viên | Xem, khóa hoặc mở khóa tài khoản khách hàng. | Nên có |
| UC-27 | Thống kê doanh thu (*) | Quản trị viên | Xem doanh thu và sản phẩm bán chạy theo thời gian. | Mở rộng |
