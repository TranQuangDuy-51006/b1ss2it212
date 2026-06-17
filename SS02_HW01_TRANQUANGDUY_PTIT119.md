# BÀI 1: Phân tích & Lựa chọn (Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh)

## Đáp án lựa chọn

**Phương án C**

## Phân tích

Phương án C là lựa chọn tối ưu nhất vì sử dụng đúng công cụ cho từng loại công việc, tận dụng thế mạnh của mỗi công cụ và giảm thiểu việc chuyển đổi ngữ cảnh (Context Switching).

- Đối với việc viết tài liệu API bằng Markdown, Web Chat có khả năng xử lý ngôn ngữ tự nhiên tốt, hỗ trợ xây dựng nội dung, diễn giải nghiệp vụ và trình bày tài liệu rõ ràng.
- Đối với việc tái cấu trúc lớp Book trên nhiều tệp tin liên quan (Book.java, BookService.java, BookController.java, BookRepository.java), Trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant) có thể truy cập và phân tích toàn bộ mã nguồn của dự án, hiểu được mối quan hệ giữa các tệp và thực hiện cập nhật đồng bộ trên phạm vi rộng.
- Đối với các lỗi cú pháp nhỏ như thiếu dấu chấm phẩy hoặc khai báo sai kiểu dữ liệu, Trợ lý lập trình tiêu chuẩn (Inline Assistant) có thể phát hiện và sửa trực tiếp ngay trong IDE với tốc độ rất nhanh.

Cách tiếp cận này giúp lập trình viên tận dụng tối đa phạm vi hiểu ngữ cảnh của từng công cụ, giảm thao tác sao chép thủ công và nâng cao năng suất làm việc.

## Nhược điểm của phương án A

Phương án A sử dụng Web Chat cho tất cả tác vụ nên lập trình viên phải liên tục sao chép mã nguồn từ IDE sang trình duyệt và ngược lại. Điều này gây ra chi phí chuyển đổi ngữ cảnh lớn, tốn thời gian và dễ phát sinh sai sót khi làm việc với nhiều tệp tin.

Ngoài ra, Web Chat thường không có khả năng truy cập trực tiếp toàn bộ cấu trúc dự án nên việc refactor đồng bộ nhiều file phụ thuộc lẫn nhau trở nên khó khăn và dễ bỏ sót.

## Nhược điểm của phương án B

Phương án B sử dụng Inline Code Assistant cho mọi tác vụ nên phù hợp với các chỉnh sửa nhỏ hoặc gợi ý mã nguồn tại chỗ, nhưng không phải công cụ tối ưu để viết tài liệu dài hoặc phân tích nghiệp vụ.

Bên cạnh đó, Inline Assistant thường có phạm vi ngữ cảnh hẹp hơn so với Agentic Assistant, nên khả năng hiểu và cập nhật đồng bộ nhiều tệp trên toàn bộ dự án còn hạn chế. Điều này làm giảm hiệu quả khi thực hiện các tác vụ refactor quy mô lớn.