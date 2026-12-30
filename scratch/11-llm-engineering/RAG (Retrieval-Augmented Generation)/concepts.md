Your LLM knows everything up to its training cutoff.
It knows nothing about your company's docs, your codebase, or last week's meeting notes.
RAG solves this by retrieving relevant documents and stuffing them into the prompt.
It's the most deployed pattern in production AI.
if you build one thing from this course, build a RAG pipeline.

Xây dựng ứng dụng AI có khả năng truy xuát và sử dụng dữ liệu riêng.

1. RAG là gì?
RAG = Retrieval-Augmented Generation
Sinh nội dung được tăng cường bằng truy xuất thông tin.

1.1 Vấn đề: LLM khoonggg biết dữ liệu riêng của bạn
Giả sử bạn xây dựng một chatbot cho ngân hàng.

Khách hàng hỏi:
Chính sách hoàn tiền dành cho khách hàng doanh nghiệp là gì?

Bạn có một tài liệu nội bộ quy định:
Khách hàng doanh nghiệp được hoàn tiền trong vòng 60 ngày. Số tiền hoàn lại được tính theo tỷ lệ thời gian sử dụng dịch vụ.

Nhưng LLM không được huấn luyện trên tài liệu nội bộ này.

Nếu không có thêm thông tin, LLM có thể:
- Trả lời dựa trên kiến thức chung.
- Đưa ra chính sách không chính xác.
- Tự tạo ra thông tin (Hallucination).
Vấn đề cốt lõi: LLM không thể tự biết những thông tin chưa từng được cung cấp cho nó.

1.2 RAG giải quyết vấn đề như thế nào?
Thay vì huấn luyện lại LLM bằng toàn bộ tài liệu ngân hàng, chúng ta sử dụng RAG.

Khi khách hàng đặt câu hỏi:
    1. Hệ thống tìm kiếm tài liệu liên quan đến câu hỏi.
    2. Lấy những đoạn văn bản phù hợp.
    3. Đưa các đoạn văn bản vào Prompt.
    4. Gửi Prompt cùng câu hỏi đến LLM.
    5. LLM sử dụng thông tin vừa được cung cấp để trả lời.

Điểm quan trọng: LLM không cần phải học thuộc tài liệu ngân hàng. Hệ thống chỉ cần cung cấp tài liệu phù hợp ngay tại thời điểm người dùng đặt câu hỏi.

