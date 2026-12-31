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


3. Vector Similarity
Sau khi Embedding Model chuyển văn bản thành Vector, hệ thống cần xác định:

Vector nào gần với Vector của câu hỏi nhất?

Hệ thống cần tính toán độ tương đồng giữa Query Vector và từng Document Vector, sau đó xếp hạng kết quả.

Có ba phương pháp phổ biến:
    1. Cosine Similarity.
    2. Dot Product.
    3. L2 Distance (Euclidean Distance).

3.1. Cosine Similarity
Cosine Similarity đo độ tương đồng giữa hai Vector bằng cách tính Cosine của góc tạo bởi chúng.

Lưu ý: Cosine Similarity bằng 0 không nhất thiết có nghĩa hai câu hoàn toàn không liên quan về ngữ nghĩa.

Vì sao Cosine Similarity hữu ích trong RAG?
Hãy xem hai Vector
Chúng có độ dài khác nhau

Nhưng chúng cùng hướng.

Cosine Similarity vẫn bằng 1.

Điều này có nghĩa phương pháp này chỉ quan tâm đến hướng của Vector, không quan tâm độ lớn của Vector.

Đây là một đặc điểm hữu ích khi so sánh các văn bản có độ dài khác nhau.

3.2. Dot Product
Dot Product (tích vô hướng) là phép nhân hai Vector theo từng phần tử tương ứng rồi cộng các kết quả lại.

Điểm khác biệt với Cosine Similarity
Dot Product bị ảnh hưởng bởi cả:
- Hướng của Vector.
- Độ lớn (Magnitude) của Vector.

Khi nào sử dụng Dot Product?
- Khi Magnitude mang thông tin hữu ích.
- Khi Embedding Model được thiết kế hoặc huấn luyện để sử dụng Dot Product.
- Khi hệ thống đã chuẩn hóa Vector thì Dot Product và Cosine Similarity cho cùng thứ hạng.

3.3. L2 Distance (Euclidean Distance)
L2 Distance đo khoảng cách đường thẳng giữa hai điểm trong không gian Vector.

Hãy tưởng tượng:
- Vector A là một điểm.
- Vector B là một điểm khác.
- L2 Distance là khoảng cách giữa hai điểm đó.

Khác với hai phương pháp trước:
- Cosine Similarity: Giá trị càng lớn càng tương đồng.
- Dot Product: Thường giá trị càng lớn càng tương đồng.
- L2 Distance: Giá trị càng nhỏ thì hai Vector càng gần nhau.

Theo tài liệu, Cosine Similarity thường là lựa chọn mặc định trong RAG. Tuy nhiên, không phải hệ thống nào cũng phải sử dụng Cosine. Cần tuân theo cách Embedding Model được thiết kế và đánh giá thực nghiệm.


4. Chunking Strategies
4.1. Chunking là gì?
Chunking là quá trình chia một tài liệu lớn thành nhiều đoạn văn bản nhỏ hơn, gọi là Chunks.

Ví dụ, bạn có một tài liệu hướng dẫn sử dụng hệ thống ngân hàng dài 100 trang.

Thay vì đưa toàn bộ 100 trang vào một Embedding Model, bạn chia tài liệu thành những đoạn nhỏ.

Sau khi chia nhỏ:
    1. Mỗi Chunk được chuyển thành một Vector bằng Embedding Model.
    2. Các Vector được lưu trong Vector Database.
    3. Khi người dùng đặt câu hỏi, hệ thống tìm những Chunks liên quan nhất.
    4. Chỉ những Chunks phù hợp mới được đưa vào Context của LLM.

Tại sao cần Chunking?
Có 4 lý do chính:
    1. Context Window
    LLM có giới hạn số Token có thể tiếp nhận trong một lần xử lý.
    Nếu đưa một tài liệu quá lớn vào Prompt, bạn có thể vượt quá Context Window hoặc tiêu tốn quá nhiều Token.

    2. Retrieval Accuracy
    Giả sử một tài liệu có 10 chủ đề khác nhau.
    Nếu toàn bộ tài liệu chỉ được biểu diễn bằng một Vector, Vector đó có thể không đại diện tốt cho từng chủ đề riêng biệt.
    Chia nhỏ giúp hệ thống tìm được đúng phần nội dung cần thiết.

    3. Computational Efficiency
    Thay vì truy xuất và đưa toàn bộ tài liệu vào Prompt, hệ thống chỉ cần lấy những đoạn liên quan.

    4. Better Context Relevance
    LLM nhận được thông tin tập trung hơn, hạn chế việc phải xử lý những nội dung không liên quan.

4.2. Chunk Size là gì?
Chunk Size là kích thước của mỗi Chunk.

Thông thường, Chunk Size được tính bằng Token thay vì số ký tự.

Chunk Size nhỏ có ưu điểm và nhược điểm gì?
Ưu điểm:
- Nội dung tập trung.
- Dễ tìm kiếm thông tin cụ thể.
- Ít thông tin thừa khi đưa vào Prompt.
Nhược điểm:
- Có thể mất ngữ cảnh.
- Một câu trả lời có thể bị chia thành nhiều Chunks.
- Có thể cần truy xuất nhiều Chunks để khôi phục thông tin đầy đủ.

Chunk Size lớn có ưu điểm và nhược điểm gì?
Ưu điểm:
- Giữ được nhiều ngữ cảnh.
- Ít bị chia cắt thông tin liên quan.
- Có thể chứa đầy đủ một chủ đề.
Nhược điểm:
- Có thể chứa nhiều nội dung không liên quan.
- Tốn nhiều Token khi đưa vào LLM.
- Vector có thể đại diện cho nhiều chủ đề khác nhau, làm giảm độ chính xác của Retrieval.

Kết luận: Không có một Chunk Size hoàn hảo cho mọi ứng dụng RAG.

Bạn cần thử nghiệm dựa trên dữ liệu thực tế và câu hỏi người dùng.

4.3. Chunk Overlap là gì?
Đây là một khái niệm rất quan trọng.

Chunk Overlap là phần nội dung được lặp lại giữa hai Chunks liên tiếp.

Mục đích là tránh mất thông tin khi chia tài liệu thành các đoạn nhỏ.

Tại sao cần Overlap?
Hãy tưởng tượng một câu bị chia đôi:

Chunk 1:
Khách hàng muốn thực hiện giao dịch chuyển tiền quốc tế cần...

Chunk 2:
...cung cấp đầy đủ thông tin người thụ hưởng và mã SWIFT.

Nếu không có Overlap, hai phần có thể bị tách rời và khó hiểu khi được truy xuất riêng lẻ.

Overlap giúp giữ lại một phần ngữ cảnh giữa các Chunks.

4.4. Fixed-size Chunking
Fixed-size Chunking là phương pháp chia tài liệu thành các đoạn có kích thước cố định.

Ví dụ:
- Chunk Size = 500 Tokens.
- Chunk Overlap = 50 Tokens.
Hệ thống cứ đọc lần lượt nội dung và tạo các Chunks theo kích thước đã thiết lập.

Ưu điểm
- Dễ triển khai.
- Tốc độ xử lý nhanh.
- Dễ kiểm soát Chunk Size.
- Không cần phân tích cấu trúc ngữ nghĩa phức tạp.
Nhược điểm
Fixed-size Chunking không quan tâm đến ranh giới ngữ nghĩa của văn bản.

Ví dụ, một đoạn văn có thể bị chia giữa câu hoặc giữa một ý tưởng đang được giải thích.

Điều này có thể làm mất ngữ cảnh khi Retrieval.

Khi nào sử dụng?
- Tài liệu có cấu trúc đơn giản.
- Muốn xây dựng RAG Prototype nhanh.
- Muốn có một baseline để so sánh với các chiến lược Chunking khác.

4.5. Semantic Chunking
Khác với Fixed-size Chunking, Semantic Chunking chia tài liệu dựa trên ý nghĩa (Semantic Meaning) của nội dung.

Thay vì chỉ quan tâm đến số lượng Tokens, hệ thống cố gắng xác định những câu nào có nội dung liên quan với nhau.

Semantic Chunking hoạt động như thế nào?
Một cách triển khai phổ biến:
    1. Chia tài liệu thành các câu (Sentences).
    2. Sử dụng Embedding Model chuyển từng câu thành Vector.
    3. Tính Similarity giữa các câu liên tiếp hoặc các nhóm câu.
    4. Xác định những vị trí có sự thay đổi ngữ nghĩa đáng kể.
    5. Chia tài liệu tại những vị trí đó.

Ưu điểm
- Giữ được sự liên kết về ngữ nghĩa.
- Hạn chế chia cắt các ý tưởng liên quan.
- Có thể cải thiện chất lượng Retrieval đối với tài liệu có cấu trúc nội dung phức tạp.
Nhược điểm
- Phức tạp hơn Fixed-size Chunking.
- Phải tính Embedding cho các câu hoặc nhóm câu.
- Tốn thêm thời gian và chi phí xử lý.
- Kết quả phụ thuộc vào Embedding Model và ngưỡng Similarity.
Khi nào sử dụng?

Khi tài liệu chứa nhiều chủ đề, các đoạn văn có độ dài không đồng đều và việc giữ nguyên ngữ nghĩa quan trọng hơn việc duy trì kích thước cố định.

4.6. Recursive Character Text Splitting
Đây là một chiến lược Chunking rất phổ biến trong các framework xây dựng RAG.

Recursive Chunking cố gắng chia tài liệu theo các ranh giới tự nhiên, theo thứ tự ưu tiên.

Ví dụ, hệ thống có thể ưu tiên:
    1. Paragraph (\n\n)
    2. Line Break (\n)
    3. Sentence (. )
    4. Space ( )
    5. Character

Ý tưởng là:
- Cố gắng chia theo Paragraph trước.
- Nếu Paragraph quá dài, chia tiếp theo Line Break.
- Nếu vẫn quá dài, chia theo Sentence.
- Nếu vẫn quá dài, tiếp tục chia nhỏ hơn.

Với Chunk Size = 100 ký tự, hệ thống sẽ cố gắng giữ các đoạn văn hoặc phần nội dung liên quan trong cùng một Chunk, miễn là không vượt quá giới hạn.

Điểm khác biệt là hệ thống không lập tức cắt ngang văn bản tại vị trí ký tự thứ 100 nếu có thể tìm được một ranh giới phù hợp hơn.

So sánh Fixed-size và Recursive Chunking
Tiêu chí	    Fixed-size	    Recursive
Cách chia	    Theo kích thước	Theo ranh giới ưu tiên
Giữ Paragraph	Không đảm bảo	Có cố gắng
Triển khai	    Đơn giản	    Phức tạp hơn
Ngữ cảnh	    Có thể bị cắt	Thường được bảo toàn tốt hơn

Lưu ý: Recursive Character Text Splitting không thực sự hiểu ngữ nghĩa như Semantic Chunking. Nó chủ yếu dựa trên cấu trúc và dấu phân cách của văn bản.

4.7. So sánh các Chunking Strategies
Strategy	Cơ chế	            Ưu điểm chính
Fixed-size	Kích thước cố định	Đơn giản, nhanh
Semantic	Ý nghĩa nội dung	Giữ ngữ nghĩa
Recursive	Ranh giới phân cấp	Giữ cấu trúc văn bản

Ví dụ:
- Tài liệu FAQ đơn giản: Fixed-size hoặc Recursive.
- Tài liệu kỹ thuật có nhiều đoạn giải thích: Recursive.
- Tài liệu có chủ đề thay đổi liên tục: Semantic có thể đáng thử nghiệm.

Tổng kết:
Chunking	    Chia tài liệu thành các đoạn nhỏ
Chunk	        Một đoạn văn bản sau khi chia
Chunk Size	    Kích thước mỗi đoạn
Chunk Overlap	Nội dung trùng lặp giữa các đoạn
Fixed-size	    Chia theo kích thước cố định
Semantic	    Chia theo ngữ nghĩa
Recursive	    Chia theo ranh giới phân cấp