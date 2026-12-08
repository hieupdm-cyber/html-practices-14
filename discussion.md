# Câu 1: Tại sao nên sử dụng POST thay vì GET?
Khi sử dụng method="GET", thông tin khách hàng như tên, email, giới tính, ngày bay và hạng ghế sẽ xuất hiện trực tiếp trên thanh địa chỉ URL khi gửi form. Điều này có nguy cơ làm lộ thông tin cá nhân.

Em nên sử dụng method="POST" vì dữ liệu được gửi trong phần body của HTTP Request thay vì URL. Ngoài ra, đặt vé là hành động tạo dữ liệu mới trên hệ thống nên POST phù hợp hơn về mặt ngữ nghĩa.

Tuy nhiên, POST không tự mã hóa dữ liệu, cần kết hợp với HTTPS để đảm bảo an toàn khi truyền tải.
# Câu 2: Sự khác biệt giữa <th> và <td> là gì?
- <th> (Table Header): Đại diện cho ô tiêu đề, mặc định được in đậm và căn giữa.
- <td> (Table Data): Đại diện cho ô chứa dữ liệu thông thường.
Em không sử dụng <td> rồi in đậm vì cách này chỉ thay đổi giao diện chứ không thay đổi ý nghĩa ngữ nghĩa của thẻ. Sử dụng <th> giúp trình duyệt và công cụ đọc màn hình nhận biết được đâu là tiêu đề của bảng, từ đó cải thiện khả năng truy cập (Accessibility) và đảm bảo đúng chuẩn Semantic HTML.