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


2. RAG hoạt động như thế nào?
RAG có 4 bước chính:
    User Query: người dùng đặt câu hỏi
    Retrieve: tìm kiếm các đoạn tài liệu liên quan
    Augment Prompt: đưa tài liệu tìm được vào Prompt
    Generate: LLM tạo câu trả lời dựa trên Context

RAG = Retrieve + Augment + Generate
3 thành phần này là nền tảng của hầu hết hệ thống RAG.

Hai giai đoạn quan trọng trong RAG
Trong thực tế RAG thường được chia thành 2 giai đoạn:
A. Indexing (Offline): Chuẩn bị dữ liệu trước khi người dùng đặt câu hỏi
    Documents: thu thập tài liệu
    Chunking: chia tài liệu thành các đoạn nhỏ
    Embedding: chuyển các đoạn văn bản thành Vector
    Storage: lưu Vector và nội dung vào Vector Database

B. Query (Online): xử lý câu hỏi của người dùng
    Embed Query: chuyển câu hỏi thành Vector
    Vector Search: tìm kiếm những đoạn tài liệu tương đồng
    Retrieve Top-K: lấy những đoạn phù hợp nhâtss
    Build Prompt: đưa các đoạn tài liệu vào Prompt
    Generate: gửi Prompt đến LLM để tạo câu trả lời

Indexing không cần thực hiện lại mỗi khi người dùng đặt câu hỏi. Nó chỉ cần chạy khi có tài liệu mới hoặc tài liệu được cập nhật.

3. Phân biệt RAG và Fine-tuning
cả 2 phương pháp đều có thể giúp cải thiện ứng dụng AI, nhưng cách hoạt động hoàn toàn khác nhau.

Tiêu chí	        RAG	                                Fine-tuning
Cách hoạt động	    Cung cấp Context	                Thay đổi Model Weights
Cập nhật kiến thức	Cập nhật tài liệu	                Cần huấn luyện lại
Chi phí	            Thường thấp hơn	                    Có thể cao
Truy xuất nguồn	    Có thể trích dẫn	                Khó truy vết
Phù hợp	            Kiến thức riêng, dữ liệu thay đổi	Phong cách, hành vi, mẫu đầu ra         

VD: bạn muốn chatbot biết chính sách mới nhất của Ngân hàng -> RAG
    bạn muốn model trả lời theo 1 phong cách hoặc định dạng chuyên biệt -> Fine-tuning có thể phù hợp

RAG thay đổi thông tin được cung cấp cho Model
Fine-tuning: thay đổi các tham số bên trong Model

Lưu ý: Hai phương pháp không loại trừ nhau. Một ứng dụng thực tế có thể sử dụng cả RAG và Fine-tuning.

2. Embedding Models trong RAG

2.1. Embedding là gì?
Embedding là kỹ thuật chuyển đổi dữ liệu (Text, Image, Audio...) thành một dãy số thực gọi là Vector, sao cho những dữ liệu có ý nghĩa hoặc đặc điểm tương tự nhau thường có các Vector gần nhau trong không gian Vector.

Một số đặc điểm quan trọng:
    Embedding Model không đơn giản chuyển từng từ thành một con số
    Nó tạo ra vector biểu diễn ngữ nghĩa (Semantic Representation)
    Mỗi Model có thẻ tạo Vector với số chiều (Dimensions) khác nhau
    Vector có thể được so sánh bằng các phép toán trong không gian nhiều chiều

Mỗi phần tử là một giá trị số thực.

2.2 Embedding Space là gì?
Embedding Space là không gian toán học nơi các Vector được biểu diễn.

Điểm cần nhớ: Những Vector gần nhau thường biểu diễn những nội dung tương tự nhau, nhưng mức độ tương tự còn phụ thuộc vào Embedding Model, dữ liệu và cách đo khoảng cách.

2.3 Các Embedding Models phổ biến
Không phải tất cả Embedding Models đều giống nhau. Mỗi Model có kiến trúc, số chiều Vector, chất lượng tìm kiếm và chi phí khác nhau.

Một số thuật ngữ cần hiểu:
    Provider: nhà cung cấp Model
    Dimensions: số chiều của Vector đầu ra
    Open-weight: Model có trọng số được công khai để tải về và sử dụng theo giấy phép tương ứng
    Multilingual: hỗ trợ nhiều ngôn ngữ
    Domain-specific: được tối ưu cho lĩnh vực cụ thể như Code, Finance hoặc Law


Nên chọn model nào?
Ví dụ, khi xây dựng chatbot tiếng Việt:
- text-embedding-3-small: Một lựa chọn đáng cân nhắc khi muốn sử dụng API.
- BGE-M3: Đáng cân nhắc cho hệ thống đa ngôn ngữ và các kiểu truy xuất khác nhau.
- all-MiniLM-L6-v2: Phù hợp để học tập, thử nghiệm và xây dựng prototype.

Không nên chọn model chỉ dựa trên Dimensions. Model có nhiều Dimensions hơn không đồng nghĩa chắc chắn tìm kiếm tốt hơn.


