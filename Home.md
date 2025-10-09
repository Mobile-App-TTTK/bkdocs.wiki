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
| Nguyễn Trường Thịnh    | 2213298  | Backend                  |
| Nguyễn Minh Khánh      | 2211523  | Backend                  |
| Dương Minh Thuận       | 2114930  | Frontend                 |

---

## 1. Tổng quan dự án

* Tên dự án: BKDocs
* Slogan: "Made for BK, by BK"
* Mô tả ngắn: BKDocs là ứng dụng di động được xây dựng bởi sinh viên Bách khoa và dành cho sinh viên Bách khoa. Ứng dụng hướng đến việc tập trung hóa tài nguyên học tập, giúp sinh viên lưu trữ, tìm kiếm và chia sẻ tài liệu một cách dễ dàng. Bằng cách giải quyết tình trạng tài liệu phân tán và khó tra cứu, BKDocs giúp sinh viên tiết kiệm thời gian, học tập hiệu quả hơn, đồng thời tạo nên một cộng đồng chia sẻ tài liệu phù hợp với đặc thù từng môn học tại Bách khoa.

## 2. Nghiên cứu thị trường

### 2.1. Các Sản phẩm Tương tự trên Thị trường

Dựa trên khảo sát từ nhiều nguồn trực tuyến, nhóm đã xác định một số nền tảng phổ biến trong việc **quản lý và chia sẻ tài liệu học tập** cho sinh viên đại học. Các nền tảng này tập trung vào giải quyết vấn đề **phân tán tài liệu**, giúp người học dễ dàng **tìm kiếm, lưu trữ**.

#### **Studocu**

Studocu là nền tảng toàn cầu cho sinh viên đại học, cho phép tải lên và chia sẻ các loại tài liệu như ghi chú, slide, đề thi cũ.
**Tính năng chính:**

* AI tự động tổ chức tài liệu thành *Smart Notes*, *Quizzes*, và *Flashcards*
* Tìm kiếm theo khóa học/trường đại học, hỗ trợ đa ngôn ngữ
* Kho dữ liệu hơn **50 triệu tài liệu** và **60 triệu người dùng hàng tháng**

**Hạn chế:**

* Chất lượng tài liệu phụ thuộc vào người dùng (thiếu kiểm duyệt chính thức).
* Không có cơ chế xác thực tài liệu học thuật hoặc giảng viên.

#### **Course Hero**

Course Hero tập trung vào sinh viên quốc tế, đặc biệt là Mỹ. Người dùng có thể tải tài liệu để **có quyền truy cập** các nội dung khác.
**Tính năng chính:**

* AI hỗ trợ giải thích từng bước, cung cấp *tutor trực tuyến*
* Tìm kiếm theo trường học và khóa học
* Hàng triệu tài liệu gồm notes, slides, exams

**Hạn chế:**

* Bắt buộc đăng ký hoặc upload để mở khóa nội dung
* Có rủi ro bản quyền khi chia sẻ tài liệu học thuật.

#### **Google Classroom**

Google Classroom là công cụ **miễn phí từ Google**, chủ yếu phục vụ giáo viên và học sinh/sinh viên.
**Tính năng chính:**

* Tạo lớp học ảo để chia sẻ *assignments*, *slides*, *notes*
* Tích hợp với Google Drive và Google Meet
* Cung cấp feedback thời gian thực và analytics

**Hạn chế:**

* Phụ thuộc vào giảng viên khởi tạo lớp học
* Không hỗ trợ chia sẻ tự do giữa sinh viên
* Thiếu tính năng AI hoặc gợi ý nội dung học tập.

#### **Quizlet**

Quizlet là ứng dụng học tập dựa trên **flashcards**, giúp người học ôn luyện nhanh qua *study sets* và *quizzes*.
**Tính năng chính:**

* Tạo và chia sẻ flashcards miễn phí
* Nhiều chế độ học tập như *Learn*, *Test*, *Match*
* Tự động tạo study guide từ tài liệu upload

**Hạn chế:**

* Tập trung vào flashcards, không phù hợp cho tài liệu học đầy đủ như slides hay đề thi
* Một số tính năng nâng cao yêu cầu gói membership.

#### **Evernote**

Evernote là ứng dụng ghi chép đa nền tảng, hỗ trợ lưu trữ và chia sẻ notes, tài liệu.
**Tính năng chính:**

* Tạo notebooks theo môn học, upload/scan notes
* Tổ chức bằng *tags*, tìm kiếm nâng cao
* Chia sẻ qua link hoặc lời mời, đồng bộ trên nhiều thiết bị

**Hạn chế:**

* Không chuyên biệt cho môi trường đại học
* Thiếu tính năng cộng đồng, AI học tập, và hỗ trợ tiếng Việt.

### 2.2. Bảng So Sánh Tổng Hợp

| Tiêu chí                                           | **Studocu**                | **Course Hero**           | **Google Classroom**         | **Quizlet**          | **Evernote**                    |
| -------------------------------------------------- | -------------------------- | ------------------------- | ---------------------------- | -------------------- | ------------------------------- |
| **Đối tượng chính**                                | Sinh viên đại học toàn cầu | Sinh viên đại học quốc tế | Giáo viên & sinh viên        | Học sinh & sinh viên | Người học & nhân viên văn phòng |
| **Chia sẻ tài liệu**                               | Upload & tải xuống       | Upload & mở khóa        | Qua lớp học               | Flashcards        | Notes & links                 |
| **AI hỗ trợ học tập**                              | Smart Notes, Quizzes     | Giải thích, tutor AI    | Hạn chế                   | Flashcard AI       | Hạn chế                      |
| **Phân quyền & kiểm duyệt**                        | Người dùng cộng đồng     | Người dùng cộng đồng    | Giáo viên quản lý          | Không có           | Giới hạn                     |
| **Ngôn ngữ hỗ trợ**                                | Đa ngôn ngữ             | Tiếng Anh chủ yếu      | Đa ngôn ngữ               | Đa ngôn ngữ       | Đa ngôn ngữ                  |
| **Tùy chỉnh theo chương trình học Việt Nam**       | Không có                         | Không có                        | Có thể nhưng không tối ưu | Không có                   | Không có                              |
| **Hướng đến cộng đồng địa phương ** | Không có                       | Không có                        | Theo lớp học              | Không có                   | Không có                             |

### 2.3. Nhận Định & Cơ Hội

Các nền tảng trên đều **giải quyết bài toán chia sẻ và lưu trữ tài liệu học tập**, nhưng hướng đến **thị trường toàn cầu** và **mô hình người dùng mở**, dẫn đến một số hạn chế khi áp dụng trong môi trường đại học Việt Nam:

**Khoảng trống thị trường (Market Gaps):**

* **Thiếu nền tảng nội địa hóa:** Không nền tảng nào tích hợp chương trình học của các trường Việt Nam (như Đại học Bách Khoa).
* **Thiếu kiểm duyệt chất lượng:** Tài liệu phụ thuộc vào người dùng, không có sự xác nhận từ giảng viên hoặc khoa.
* **Chưa hỗ trợ tốt tiếng Việt và AI trong học thuật của Việt Nam:** Phần lớn công cụ AI chỉ dùng tiếng Anh, nên chưa phù hợp với cách dùng từ và thuật ngữ học thuật tiếng Việt.
* **Rào cản truy cập:** Một số nền tảng yêu cầu *upload để unlock* hoặc trả phí mới xem đầy đủ tài liệu.

**Cơ hội cho ứng dụng nhóm:**

* Tập trung vào **cộng đồng sinh viên Bách Khoa**, nơi nhu cầu chia sẻ tài liệu nội bộ rất lớn nhưng phân tán (Drive, Zalo...).
* Tích hợp **phân quyền kiểm duyệt**: giảng viên/khoa có thể duyệt tài liệu chính thức, tăng độ tin cậy.
* Xây dựng **AI gợi ý tài liệu học tập** dựa trên **môn học, khoa, và chương trình đào tạo Việt Nam**.
* Hỗ trợ **100% tiếng Việt**, phù hợp với thói quen sinh viên.
* Không yêu cầu upload để unlock tài liệu, khuyến khích **chia sẻ tự nguyện** và **cộng đồng học tập chất lượng**.

**Dự báo tiềm năng ban đầu:**
Giai đoạn thử nghiệm dự kiến thu hút **1.000–5.000 sinh viên Đại học Bách Khoa**, triển khai qua các **kênh truyền thông nội bộ sinh viên** và **thử nghiệm tại các khoa có nhu cầu cao** như:

* Công nghệ Thông tin,
* Điện – Điện tử,
* Cơ khí.

### Tóm tắt ngắn
Các nền tảng quốc tế như Studocu hay Course Hero có ưu thế về dữ liệu toàn cầu và AI, nhưng lại thiếu **tính phù hợp với người dùng Việt Nam**, như **ngôn ngữ, kiểm duyệt nội dung**, và **kết nối với cộng đồng học thuật trong nước**. Ứng dụng của nhóm hướng đến việc trở thành **nền tảng học tập dành riêng cho sinh viên Việt Nam – đặc biệt là sinh viên Đại học Bách Khoa**, tập trung vào **nội dung chất lượng, phù hợp với chương trình học trong nước**, và **AI hiểu tiếng Việt**, giúp tạo nên **sự khác biệt rõ ràng** so với các sản phẩm hiện có.

## 3. Mô hình kinh doanh (Business Canvas)

<img width="772" height="540" alt="bkdocs-business canvasArtboard 1" src="https://github.com/user-attachments/assets/5aaa92df-548c-4471-98ed-e869b104ffc4" />

Unique Value Proposition: Hệ thống gợi ý và phân loại tài liệu theo môn học cụ thể tại Bách Khoa, giúp sinh viên dễ tìm đúng cái mình cần. Sử dụng gợi ý dựa trên dữ liệu (recommendation) để đề xuất tài liệu phù hợp với từng sinh viên. Hơn nữa, vì chính sinh viên Bách Khoa phát triển ứng dụng, nên nắm rõ khó khăn, nhu cầu thực tế, và thói quen học tập của người dùng.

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
### 5.1. User Flow cho tính năng tìm kiếm tài liệu

<img width="1667" height="630" alt="User Flow search" src="https://github.com/user-attachments/assets/66e08a6b-ed12-421b-a5b5-d6ae9bb85c85" />

Biểu đồ mô tả quy trình tìm kiếm tài liệu: người dùng bắt đầu tại trang tìm kiếm, có thể nhập từ khóa hoặc dùng bộ lọc, hệ thống kiểm tra và hiển thị kết quả; người dùng xem danh sách, đánh giá tính phù hợp, chọn tài liệu để xem chi tiết hoặc quay lại tìm kiếm nếu chưa tìm thấy tài liệu phù hợp.

Mô tả chi tiết theo bước:
1. Start — điểm bắt đầu của luồng.
2. Truy cập trang tìm kiếm — người dùng vào giao diện tìm kiếm.
3. Nhánh thao tác tìm kiếm:
   - **Nhập từ khóa**: người dùng gõ từ khóa và gửi truy vấn.
   - **Dùng bộ lọc**: người dùng áp dụng bộ lọc (lọc theo khoa, môn, v.v) để thu hẹp kết quả.
4. Quyết định: “Có kết quả?”:
   - **Yes**: nếu hệ thống trả về ít nhất một kết quả thì tiếp tục sang Hiển thị danh sách kết quả.
   - **No**: nếu không có kết quả nào khớp, hệ thống Hiển thị thông báo (thông báo không tìm thấy).
5. Hiển thị danh sách kết quả — hiển thị các kết quả khớp với tìm kiếm của người dùng.
6. Quyết định: “Kết quả có phù hợp?”:
   - **Yes**: người dùng chọn một tài liệu trong danh sách, sau đó xem chi tiết.
   - **No**: nếu không có tài liệu phù hợp, luồng quay lại Truy cập trang tìm kiếm (người dùng có thể sửa từ khóa hoặc thay đổi bộ lọc).
7. End — kết thúc luồng.

### 5.1. User Flow cho tính năng tải tài liệu

<img width="1407" height="390" alt="User Flow download" src="https://github.com/user-attachments/assets/d942a236-09c2-4250-9128-43fe3b12d815" />

Biểu đồ mô tả quy trình tải tài liệu từ khi người dùng bắt đầu cho đến khi kết thúc. Quy trình cho phép xem trước tài liệu để quyết định có tải tài liệu hay không. Nếu muốn tải tài liệu, thực hiện thao tác “Tải xuống”, ứng dụng sẽ kiểm tra kết quả tải và thông báo thành công hoặc thất bại (với khả năng thử lại).

Mô tả theo từng bước:
1. Start (bắt đầu) — Điểm khởi hành của luồng.
2. Hiển thị chi tiết tài liệu: cho phép người dùng xem trước tài liệu
3. Quyết định: “Có tài không?”:
   - **Yes**: tiếp tục sang bước 4.
   - **No**: quay lại Tìm kiếm tài liệu
4. Nhấn nút “Tải xuống”: hệ thống thực hiện hành động tải tài liệu.
5. Quyết định: “Tải thành công?”:
   - **Yes**: dẫn đến Thông báo thành công.
   - **No**: dẫn đến Thông báo thất bại.
6. Thông báo thành công — hiển thị thông báo thành công cho người dùng, sau đó luồng kết thúc.
7. Thông báo thất bại — hiển thị lỗi thất bại; luồng có khả năng quay lại bước 4 để người dùng thử lại.
8. End — Kết thúc luồng.