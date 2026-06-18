Đáp án lựa chọn: C

Phân tích:
Phương án C là tối ưu nhất vì sử dụng đúng công cụ cho từng loại công việc, đồng thời giảm thiểu việc chuyển đổi ngữ cảnh (Context Switching) và tận dụng tối đa phạm vi hiểu ngữ cảnh (Context Window) của từng công cụ.

Đối với việc viết tài liệu API Guide, Web Chat có khả năng xử lý ngôn ngữ tự nhiên tốt, hỗ trợ trình bày nội dung Markdown rõ ràng và dễ đọc. Với tác vụ tái cấu trúc lớp Book, trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant) có thể phân tích nhiều tệp trong toàn bộ dự án cùng lúc, hiểu được mối quan hệ giữa Book.java, BookService.java, BookController.java và BookRepository.java, từ đó cập nhật đồng bộ các thay đổi. Đối với các lỗi cú pháp nhỏ như thiếu dấu ; hoặc khai báo sai kiểu dữ liệu, trợ lý lập trình tiêu chuẩn (Inline Assistant) ngay trong IDE là nhanh và hiệu quả nhất vì có thể sửa trực tiếp tại vị trí lỗi mà không cần rời khỏi môi trường làm việc.

Cách tiếp cận này giúp lập trình viên giảm thời gian sao chép dữ liệu giữa các công cụ, hạn chế mất ngữ cảnh dự án và nâng cao năng suất làm việc.

Nhược điểm của phương án A

Phương án A yêu cầu liên tục sao chép mã nguồn từ IDE sang Web Chat rồi sao chép kết quả ngược trở lại. Điều này gây ra nhiều lần chuyển đổi ngữ cảnh, làm giảm hiệu suất làm việc và tăng nguy cơ bỏ sót thông tin. Ngoài ra, Web Chat không thể nhìn thấy toàn bộ cấu trúc dự án nếu người dùng không cung cấp đầy đủ các tệp liên quan, nên việc refactor nhiều file đồng bộ dễ xảy ra sai sót.

Nhược điểm của phương án B

Phương án B sử dụng Inline Assistant cho mọi tác vụ nên chưa tối ưu. Công cụ này rất mạnh trong việc hỗ trợ viết mã và sửa lỗi tại chỗ, nhưng thường không phù hợp để tạo tài liệu nghiệp vụ dài hoặc phân tích kiến trúc trên phạm vi toàn bộ dự án. Khả năng hiểu ngữ cảnh của Inline Assistant thường giới hạn ở tệp đang mở hoặc một vùng mã nhỏ, nên việc refactor đồng bộ nhiều tệp phụ thuộc lẫn nhau sẽ khó chính xác bằng các trợ lý cấp cao có khả năng phân tích toàn bộ repository.
