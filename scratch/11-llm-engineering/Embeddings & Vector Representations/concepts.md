Text is discrete. Math is continuous. Every time you ask an LLM to find "similar" documents, compare meanings, or search beyond keywords, you're relying on a bridge between these two worlds. That bridge is an embedding. If you don't understand embeddings, you don't understand modern AI. You just use it.

Văn bản là rời rạc. Toán là liên tục. Mỗi khi bạn yêu cầu LLM tìm tài liệu "tương tự", so sánh ý nghĩa hoặc tìm kiếm ngoài từ khóa, bạn đang dựa vào cầu nối giữa 2 thế giời này. Nếu bạn không hiểu Embedding, bạn không hiểu AI hiện đại. Bạn chỉ cần sử dụng nó.

1. Embedding là gì?
1.1 Vấn đề
Giả sử bạn đang xây dựng 1 hệ thống tìm kiếm lịch sử hỗ trợ khách hàng.
Trong Database có 3 câu:

Câu	    Nội dung
A	    My payment didn't go through.
B	    My transaction was declined.
C	    My payment arrived successfully.

Người dùng tìm kiếm:
    My payment didn't go through.

Nếu sử dụng tìm kiếm từ khóa (keyword search), hệ thống sẽ tìm những câu có từ giống nhau như payment, didn't, go through.

Nhưng câu B có thể mô tả chính xác cùng một vấn đề với câu A, mặc dù cách sử dụng từ ngữ khác nhau.

Đây là vấn đề Vocabulary Mismatch - sự không khớp về từ vựng.
    A và B: khác từ ngữ nhưng gần giống về ý nghĩa
    A và C: có từ ngữ giống nhau nhưng ý nghĩa khác nhau

Keyword Search chủ yếu dựa trên từ khóa, không thực sự hiểu ý nghĩa ngữ nghĩa của câu.

1.2 Embedding giải quyết vấn đề như thế nào?
Embedding là quá trình chuyển đổi dữ liệu (text, hình ảnh, âm thanh,...) thành một vector số trong không gian nhiều chiều, nhằm biểu diễn các đặc trưng và ý nghĩa của dữ liệu đó.

Những câu có ý nghĩa tương tự -> Vector thường nằm gần nhau
Những câu có ý nghĩa khác nhau -> Vector thường nằm xa nhau

Đó là cách máy tính có thể tìm kiếm theo ý nghĩa thay vì chỉ dựa trên từ khóa.

1.3 Dense Vector là gì?
Embedding thường được biểu diễu bằng Dense Vector - Vector dày đặc.

VD một vector 5 chiều:
    V=[0.23,-0.41,0.87,0.12,-0.56]
Vector này có 5 dimensions (5 chiều).

Trong thực tế, embedding model có thể tạo ra vector gồm 768, 1024, 1536 hoặc 3072 chiều, tùy model.

Mỗi chiều đóng góp vào biểu diễn của dữ liệu. Tuy nhiên, chúng ta không thể đơn giản kết luận chiều thứ nhất đại diện cho chủ thể thanh toán hay chiều thứ 2 đại diện cho cảm xúc.

Điểm cần nhớ: không cần đọc và hiểu từng con số. Điều quan trọng là sử dụng các phép toán để so sánh những vector này.

2. Lịch sử phát triển của Embeddings
2.1 Word2Vec (2013)
Ý tưởng: huấn luyện Neural Network để dự đoán 1 từ dựa trên những từ xung quanh nó hoặc ngược lại.
Sau quá trình training, mô hình học được những vector có quan hệ ngữ nghĩa.

VD nổi tiếng:
    King - Man + Woman ~~ Queen

Điều này cho thấy vector có thể biểu diễn 1 số mối quan hệ giữa các từ.

Hạn chế của Word2Vec:
    Một từ chỉ có 1 vector cố định, bất kể ngữ cảnh

VD từ Bank:
    River Bank: bờ sông
    Bank account: tài khoản ngân hàng

Word2Vec không phân biệt được 2 ngữ cảnh này 1 cách trực tiếp.

2.2 Sentence-BERT (2019)
Chuyển từ việc biểu diễn từng từ sang biểu diễn toàn bộ câu.
Thay vì chỉ tạo Embedding cho 1 từ, mô hình tạo embedding cho cả câu hoặc đoạn văn.

VD:
    How do I reset my password?
    I need to change my password.

Hai câu này có cách viết khác nhau nhưng mang ý nghĩa gần nhau.

SBERT sử dụng Contrastive Learning để học cách đưa những cặp câu tương tự lại gần nhau và đẩy những cặp không tương tự ra xa nhau.


2.3 Instruction-tuned Embeddings
Các embedding model hiện đại như E5 và GTE có thể sử dụng instruction hoặc prefix để xác định nhiệm vụ.

VD:
    search_query: password reset

    search_document: To reset your password, click...

Điều này giúp mô hình hiểu vai trò của dữ liệu đầu vào trong từng tác vụ.

Tóm tắt quá trình phát triển:
Công nghệ	        Đặc điểm
Word2Vec	        Embedding cho từng từ
Sentence-BERT	    Embedding cho câu, đoạn văn
Instruction-tuned	Embedding có hướng dẫn theo tác vụ


3. Modern Embedding Models - các mô hình Embedding hiện đại
Khi xây dựng API Application hoặc RAG, chúng ta nên sử dụng Embedding Model nào?

Không phải tất cả Embedding Model đều giống nhau. Chúng khác nhau về:
    Chất lượng biểu diễn ngữ nghĩa
    Số chiều (Dimensions)
    Context Length
    Khả năng hỗ trợ đa ngôn ngữ
    Chi phí sử dụng
    Khả năng chạy Local hoặc qua API

3.1 Embedding Model là gì?
Embedding Model là mô hình AI nhận dữ liệu đầu vào và chuyển đỏi nó thành vector số.

Có 2 cách phổ biến để sử dụng Embedding Model:
    Hosted API: gửi text đến nhà cung cấp như OpenAI hoặc Google, nhận vector trả về.
    Open-weight Model: tải model về và chạy trên máy tính hoặc server của mình.

Ví dụ:
Hosted API	                Open-weight
OpenAI Embeddings	        BGE-M3
Google Gemini Embedding	    Qwen3-Embedding
Cohere Embed	            Nomic Embed

3.2 Những Embedding Model phổ biến

3.3 MTEB là gì?
MTEB (Massive Text Embedding Benchmark) là benchmark dùng để đánh giá chất lượng embedding model trên nhiều tác vụ:
    Retrieval: tìm kiếm tài liệu liên quan
    Classification: phân loại văn bản
    Clustering: nhóm các văn bản tương tự
    RerankingL sắp xếp lại kết quả tìm kiếm
    Semantic Similarity: đánh giá độ tương đồng ngữ nghĩa

Điểm MTEB càng cao thường cho thấy model càng tốt trên tác vụ benchmark tương ứng.

Tuy nhiên, không nên chọn model chỉ dựa trên điểm MTEB tổng hợp. Cần đánh giá trên dữ liệu thực tế của ứng dụng.

4.4 Dimensions ảnh hưởng như thế nào?
Giả sử chúng ta có 2 model:
    Model A: 768 dimensions
    Model B: 3072 dimentions

Một vector có 768 chiều sẽ ít giá trị số hơn vector có 3072 chiều.

Điều này ảnh hưởng trực tiếp đến dung lượng lưu trữ.

Giả sử mỗi dimention được lưu dưới dạng float32 (4 bytes)

Dimensions	Kích thước mỗi vector
768	        3 KB
1.536	    6 KB
3.072	    12 KB
4.096	    16 KB

Nếu lưu 1 triệu vectors:
    - 768 dimensions: khoảng 3 GB.
    - 1.536 dimensions: khoảng 6 GB.
    - 3.072 dimensions: khoảng 12 GB.

Chưa tính metadata và overhead của Vector Database.

Kết luận:
    Dimensions càng lớn thì dung lượng lưu trữ và chi phí tính toán thường càng tăng. Nhưng nhiều dimensions hơn không đồng nghĩa chắc chắn với chất lượng retrieval tốt hơn.

4.5. Nên chọn model nào khi xây dựng RAG?
Các tình huống lựa chọn

Dễ triển khai
OpenAI text-embedding-3-small
Phù hợp khi muốn nhanh chóng xây dựng prototype RAG, sử dụng API và không muốn quản lý hạ tầng model.

Đa ngôn ngữ, self-hosted
BGE-M3
Đáng thử nghiệm khi dữ liệu có tiếng Việt và tiếng Anh, đồng thời muốn kiểm soát việc triển khai.

Model open-weight hiện đại
Qwen3-Embedding
Phù hợp để benchmark khi cần chất lượng retrieval cao, hỗ trợ nhiều ngôn ngữ và instruction-based embedding.

Không nên mặc định một model luôn tốt nhất cho mọi loại dữ liệu.

Tóm tắt:
    Embedding Model chuyển text thành vector
    Dimensions quyết định số lượng giá trị trong vector
    Context Length giới hạn lượng token đầu vào mà model hỗ trợ
    MTEB giúp đánh giá chất lượng model trên nhiều tác vụ
    Chọn model cần cân nhắc chất lượng, chi phí, ngôn ngữ và khả năng triển khai

    