# BKDocs Mobile App Wiki

Chào mừng đến với **Wiki chính thức của dự án BKDocs Mobile App**.  
Trang này lưu trữ toàn bộ tài liệu của dự án, bao gồm thông tin tổng quan, nghiên cứu thị trường, mô hình kinh doanh và luồng người dùng.

---

### Thông tin dự án
**Dự án:** Ứng dụng quản lý & chia sẻ tài liệu học tập cho sinh viên Bách Khoa  

**Nhóm:** L02_TTTK  
**Thành viên:**

| Họ và tên              | MSSV     | Vai trò                  |
|------------------------|----------|--------------------------|
| Trần Thành Tài         | 2213001  | Trưởng nhóm / Frontend   |
| Nguyễn Trường Thịnh    |          | Backend                  |
| Nguyễn Minh Khánh      |          | Backend                  |
| Dương Minh Thuận       |          | Frontend                 |

---

## Mục lục
* [Tổng quan dự án](#tổng-quan-dự-án)
* [Nghiên cứu thị trường](#nghiên-cứu-thị-trường)
* [Mô hình kinh doanh (Business Canvas)](#mô-hình-kinh-doanh-business-canvas)
* [Tính năng MVP](#tính-năng-mvp)
* [Luồng người dùng (User Flows)](#luồng-người-dùng-user-flows)

---

## 1. Tổng quan dự án

## 2. Nghiên cứu thị trường

## 3. Mô hình kinh doanh (Business Canvas)

## 4. Tính năng MVP

### 4.1. Giới thiệu về MVP
Minimum Viable Product (MVP) là phiên bản sản phẩm tối thiểu khả thi, tập trung vào các tính năng cốt lõi để giải quyết vấn đề chính của người dùng mà không cần đầu tư quá nhiều tài nguyên. Trong dự án này, MVP nhằm xây dựng một ứng dụng quản lý và chia sẻ tài liệu học tập cho sinh viên Bách Khoa, giải quyết pain point chính: tài liệu phân tán, trùng lặp và thiếu cập nhật. MVP sẽ giúp kiểm tra tính khả thi, thu thập phản hồi từ người dùng thực tế (sinh viên và giảng viên), và mở rộng dần dựa trên dữ liệu sử dụng.

Các tính năng MVP được xác định dựa trên phân tích pain point, câu hỏi phản biện (Why, How, Who, Where), và các core features đã đề xuất:
- **Why**: Chưa có giải pháp thống nhất vì các nguồn tài liệu hiện tại (Drive, Zalo, group) phân tán và không có kiểm soát chất lượng.
- **How**: Xây dựng ứng dụng web/mobile đơn giản với chức năng upload/download, phân quyền (sinh viên tải về/tải lên, giảng viên/admin duyệt).
- **Who**: Người dùng chính là sinh viên Bách Khoa (tìm kiếm và chia sẻ), giảng viên/khoa (cung cấp tài liệu chính thức).
- **Where**: Sử dụng trong môi trường học tập, nghiên cứu tại trường.
- **Core Features**: Tìm kiếm/tải về/tải lên/đánh giá tài liệu cho sinh viên; tải lên theo khoa cho quản trị viên; gợi ý tài liệu liên quan từ hệ thống.

Để ưu tiên, nhóm sử dụng **Impact-Effort Matrix**, một công cụ phổ biến trong quản lý sản phẩm để phân loại tính năng dựa trên tác động (impact) đến người dùng và nỗ lực (effort) phát triển. Ma trận chia thành 4 quadrant:
- **High Impact, Low Effort (Do it now)**: Ưu tiên hàng đầu cho MVP.
- **High Impact, High Effort (Do it next)**: Thêm vào MVP nếu cần hoặc giai đoạn sau.
- **Low Impact, Low Effort (Do it if/when there is time)**: Có thể thêm nếu dư thời gian.
- **Low Impact, High Effort (Don't do it)**: Tránh trong MVP để tiết kiệm tài nguyên.

Dựa trên ma trận - xem hình minh họa bên dưới, nhóm đã phân loại các tính năng tiềm năng từ core features và mở rộng.

<img width="996" height="776" alt="Screenshot 2025-10-05 at 02 09 15" src="https://github.com/user-attachments/assets/9fda0240-4421-4a11-a4b2-7fbc81ef9826" />

### 4.2. Phân Loại Tính Năng Theo Impact-Effort Matrix
Dưới đây là phân loại chi tiết các tính năng dựa trên ma trận. Impact được đánh giá dựa trên khả năng giải quyết pain point (ví dụ: tìm kiếm nhanh giúp giảm thời gian tìm tài liệu phân tán). Effort dựa trên độ phức tạp kỹ thuật (ví dụ: tích hợp AI gợi ý yêu cầu effort cao hơn).

- **High Impact, Low Effort (Do it now - Ưu tiên cho MVP cốt lõi)**:
  - **Tìm kiếm tài liệu**: Cho phép sinh viên tìm kiếm tài liệu theo từ khóa, môn học, khoa. Impact cao vì trực tiếp giải quyết pain point tìm kiếm phân tán; effort thấp vì sử dụng công cụ tìm kiếm cơ bản (ví dụ: Elasticsearch hoặc SQL query).
  - **Tải xuống tài liệu**: Người dùng tải về tài liệu dễ dàng. Impact cao vì hỗ trợ truy cập nhanh; effort thấp với tích hợp download file đơn giản.

- **High Impact, High Effort (Do it next - Thêm vào MVP mở rộng hoặc phiên bản 1.1)**:
  - **Tải lên tài liệu**: Sinh viên và giảng viên tải lên tài liệu mới theo môn học/khoa. Impact cao để giảm trùng lặp và khuyến khích chia sẻ; effort cao vì cần xử lý file lớn, phân quyền.
  - **Admin duyệt tài liệu**: Quản trị viên (giảng viên/khoa) kiểm duyệt chất lượng trước khi công khai. Impact cao để đảm bảo tính chính xác và tránh tài liệu kém chất lượng; effort cao do cần workflow duyệt thủ công hoặc tự động.
  - **Gợi ý tài liệu liên quan**: Hệ thống gợi ý dựa trên môn học hoặc lịch sử sử dụng. Impact cao để tăng tính cập nhật; effort cao vì cần thuật toán recommendation (ví dụ: dựa trên metadata hoặc ML cơ bản).
  - **Thông báo tài liệu mới**: Gửi thông báo push/email khi có tài liệu mới liên quan. Impact cao để giữ người dùng cập nhật; effort cao do cần tích hợp notification system.

- **Low Impact, Low Effort (Do it if/when there is time - Tùy chọn cho MVP)**:
  - **Hỗ trợ cá nhân hóa**: Cho phép người dùng tùy chỉnh giao diện hoặc lưu tài liệu yêu thích. Impact thấp vì không trực tiếp giải quyết pain point chính; effort thấp.
  - **Đánh giá tài liệu**: Sinh viên đánh giá (rate/star) tài liệu. Impact thấp nhưng hỗ trợ chất lượng; effort thấp với form rating đơn giản.
  - **Thống kê lượt tải/xem**: Hiển thị số lượt tải/xem cho mỗi tài liệu. Impact thấp nhưng giúp đo lường sử dụng; effort thấp với counter database.
  - **Bình luận/Nhận xét**: Cho phép comment dưới tài liệu. Impact thấp vì có thể dẫn đến spam; effort thấp.

- **Low Impact, High Effort (Don't do it - Không bao gồm trong MVP)**:
  - **Báo cáo tài liệu vi phạm**: Người dùng báo cáo tài liệu xấu. Impact thấp vì ít xảy ra ban đầu; effort cao do cần moderation system.
  - **Đa ngôn ngữ**: Hỗ trợ nhiều ngôn ngữ (Anh-Việt). Impact thấp vì người dùng chính là sinh viên Việt Nam; effort cao.
  - **Ghi chú trong tài liệu**: Cho phép ghi chú trực tiếp trên file. Impact thấp; effort cao vì cần editor tích hợp.
  - **Xếp hạng người dùng đóng góp**: Bảng xếp hạng người tải lên nhiều nhất. Impact thấp; effort cao do cần gamification.

### 4.3. Các Tính Năng MVP Được Chọn Và Giải Thích

Dựa trên ma trận, MVP sẽ tập trung vào quadrant "Do it now" và một phần "Do it next" để đảm bảo sản phẩm khả thi nhưng vẫn giải quyết core problem. MVP bao gồm 5 tính năng chính, ưu tiên impact cao để thu hút người dùng ban đầu (sinh viên Bách Khoa). Tổng effort ước tính: Thấp đến trung bình, thời gian phát triển khoảng 4-6 tuần với team nhỏ.

1. **Tìm kiếm tài liệu (High Impact, Low Effort)**:
   - **Giải thích**: Tính năng cốt lõi cho sinh viên, cho phép tìm kiếm nhanh theo từ khóa, môn học, khoa, năm học. Sử dụng bộ lọc cơ bản để giảm thời gian tìm kiếm từ các nguồn phân tán. Điều này trực tiếp giải quyết pain point chính, tăng giá trị sử dụng ngay lập tức.
   - **Lý do ưu tiên**: Impact cao nhất, effort thấp, là "cửa ngõ" để người dùng tiếp cận ứng dụng.

2. **Tải xuống tài liệu (High Impact, Low Effort)**:
   - **Giải thích**: Cho phép tải về file (PDF, slides, đề thi) miễn phí, với hỗ trợ xem trước. Đảm bảo tài liệu được lưu trữ tập trung, tránh trùng lặp.
   - **Lý do ưu tiên**: Bổ trợ cho tìm kiếm, giúp người dùng dễ dàng truy cập mà không cần đăng nhập phức tạp.

3. **Tải lên tài liệu (High Impact, High Effort)**:
   - **Giải thích**: Sinh viên/giảng viên tải lên tài liệu mới, phân loại theo khoa/môn học. Yêu cầu đăng nhập để theo dõi nguồn gốc.
   - **Lý do ưu tiên**: Cần thiết để xây dựng kho tài liệu chung, dù effort cao hơn nhưng không thể thiếu trong MVP để khuyến khích chia sẻ.

4. **Admin duyệt tài liệu (High Impact, High Effort)**:
   - **Giải thích**: Quản trị viên duyệt trước khi công khai, đảm bảo chất lượng và tính chính thức (ví dụ: giảng viên xác nhận đề thi cũ).
   - **Lý do ưu tiên**: Giải quyết thách thức kiểm duyệt, tránh tài liệu kém chất lượng lan truyền.

5. **Gợi ý tài liệu liên quan (High Impact, High Effort)**:
   - **Giải thích**: Dựa trên metadata (môn học, từ khóa), gợi ý tài liệu tương tự. Ban đầu dùng rule-based, sau nâng cấp ML.
   - **Lý do ưu tiên**: Tăng tính cập nhật, giúp sinh viên khám phá tài liệu mới mà không cần tìm thủ công.

Các tính năng khác (như đánh giá hoặc thông báo) sẽ được thêm ở phiên bản sau dựa trên feedback.

## 5. Luồng người dùng (User Flows)