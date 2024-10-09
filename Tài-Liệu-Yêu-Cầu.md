# 1. Giới Thiệu

## 1.1. Mục Đích
Tài liệu này mô tả các yêu cầu của ứng dụng Spotify Clone, một ứng dụng phát nhạc trực tuyến giúp người dùng nghe nhạc, quản lý danh sách phát, và tương tác với các bài hát yêu thích của họ. Mục tiêu là tạo ra một ứng dụng có giao diện thân thiện với người dùng và cung cấp các tính năng tương tự như Spotify.

## 1.2. Phạm Vi
Ứng dụng Spotify Clone sẽ cho phép người dùng tạo tài khoản, nghe nhạc, thêm bài hát vào danh sách yêu thích, và quản lý danh sách phát cá nhân. Nó sẽ bao gồm một hệ thống điều khiển âm lượng và tính năng xác thực người dùng.

## 1.3. Đối Tượng và Phạm Vi Áp Dụng
- **Người dùng cuối**: Cá nhân sử dụng ứng dụng để phát nhạc, quản lý bài hát và danh sách phát.
- **Nhà phát triển**: Những người phát triển và bảo trì ứng dụng.
- **Quản lý dự án**: Những người chịu trách nhiệm giám sát quá trình phát triển.

# 2. Yêu Cầu Chức Năng

## 2.1. Nghe Nhạc
- **Mô tả**: Người dùng có thể tìm kiếm và phát nhạc trực tiếp từ ứng dụng.
- **Yêu cầu**:
  - Người dùng có thể nhấn vào một bài hát để bắt đầu phát.
  - Có nút điều khiển phát/dừng và tua bài hát.
  - Có khả năng tiếp tục phát nhạc sau khi thoát ứng dụng (tùy chọn).

## 2.2. Thêm Bài Hát vào Thư Viện
- **Mô tả**: Người dùng có thể thêm bài hát vào danh sách phát hoặc thư viện cá nhân.
- **Yêu cầu**:
  - Người dùng có thể chọn bài hát từ danh sách và thêm vào thư viện hoặc danh sách phát.
  - Người dùng có thể quản lý và xóa bài hát khỏi thư viện.

## 2.3. Yêu Thích Bài Hát
- **Mô tả**: Người dùng có thể đánh dấu bài hát là "yêu thích" để dễ dàng truy cập sau này.
- **Yêu cầu**:
  - Nút yêu thích có thể bật/tắt cho từng bài hát.
  - Danh sách bài hát yêu thích có thể được truy cập từ menu riêng.

## 2.4. Điều Khiển Âm Lượng
- **Mô tả**: Người dùng có thể điều chỉnh âm lượng hoặc tắt tiếng khi phát nhạc.
- **Yêu cầu**:
  - Có thanh trượt để điều chỉnh âm lượng.
  - Nút tắt âm cho phép người dùng tắt nhạc nhanh chóng.

## 2.5. Quản Lý Tài Khoản
- **Mô tả**: Người dùng có thể tạo tài khoản và đăng nhập để lưu trữ bài hát và danh sách phát cá nhân.
- **Yêu cầu**:
  - Người dùng có thể đăng ký, đăng nhập, và đăng xuất.
  - Khi đăng nhập, người dùng sẽ có quyền truy cập vào các bài hát và danh sách phát đã lưu.
  - Có tính năng reset mật khẩu khi cần thiết.

# 3. Yêu Cầu Phi Chức Năng

## 3.1. Giao Diện Người Dùng
- Giao diện phải thân thiện với người dùng, trực quan và dễ sử dụng.
- Giao diện phải phản hồi nhanh, hiển thị rõ ràng các nút điều khiển nhạc.
- Phải hỗ trợ thiết kế đáp ứng (responsive design) để sử dụng trên cả máy tính và thiết bị di động.

## 3.2. Hiệu Suất
- Ứng dụng phải có khả năng phát nhạc liên tục, không bị gián đoạn.
- Tốc độ phản hồi của ứng dụng (tìm kiếm nhạc, điều khiển phát nhạc) phải dưới 1 giây.
- Ứng dụng phải có khả năng xử lý ít nhất 10,000 người dùng đồng thời.

## 3.3. Bảo Mật
- Thông tin người dùng, bao gồm email và mật khẩu, phải được mã hóa trước khi lưu trữ.
- Xác thực người dùng phải được thực hiện thông qua hệ thống bảo mật của Supabase.
- Dữ liệu cá nhân và dữ liệu âm nhạc phải được lưu trữ và bảo vệ một cách an toàn.

## 3.4. Khả Năng Mở Rộng
- Cơ sở dữ liệu và ứng dụng phải có khả năng mở rộng để hỗ trợ số lượng người dùng và bài hát tăng lên theo thời gian.
- Ứng dụng phải hỗ trợ tích hợp thêm các tính năng mới mà không làm ảnh hưởng đến hiệu suất hiện tại.

# 4. Các Ràng Buộc

- Ứng dụng phải được xây dựng bằng React và Next.js.
- Ứng dụng phải sử dụng Supabase cho việc quản lý dữ liệu người dùng và âm nhạc.
- Cơ sở dữ liệu phải được triển khai trên PostgreSQL.
- Tailwind CSS phải được sử dụng để tạo giao diện người dùng phản hồi nhanh.

# 5. Lộ Trình Phát Triển

## 5.1. Phiên Bản 1.0
- Tính năng cơ bản: phát nhạc, quản lý danh sách phát, yêu thích bài hát.
- Đăng nhập và quản lý tài khoản.
- Thiết kế giao diện đáp ứng.

