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


5. Similarity Metrics - Các phương pháp đo độ tương đồng
Embedding Model chuyển văn bản thành vector. Nhưng có một vấn đề:
Làm thế nào để máy tính xác định 2 vector có giống nhau hay không?

Ví dụ, người dùng tìm kiếm:
How can I reset my password?

Trong database có ba tài liệu:
- Document A: Steps to change your account password.
- Document B: How to reset your email password.
- Document C: How to make an online payment.

Sau khi chuyển thành vector, hệ thống phải xác định tài liệu nào gần với câu hỏi nhất.

Để làm điều đó, chúng ta sử dụng Similarity Metrics.

Có 3 phương pháp:
    Cosine Similarity
    Dot Product
    Euclidean Distance (L2 Distance)

5.1 Cosine Similarity
5.1.1 Khái niệm
Cosine Similarity là phương pháp đo độ tương đồng giữa 2 vector dựa trên góc giữa chúng.

Nó không chủ yếu quan tâm đến độ dài vector mà quan tâm đến hướng của vector.

5.1.2 Ý nghĩa
Cosine Similarity thường nằm trong khoảng từ -1 đến 1.
    1: cùng hướng
    0: vuông góc
    -1: ngược hướng

Trong các Embedding Model, cosine similarity thường được sử dụng để đánh giá mức độ tương đồng giữa 2 văn bản.

Lưu ý: điểm cosine không phải xác suất. Cosine = 0.9 không có nghĩa là 2 câu giống nhau 90%.

5.2 Dot Product
5.2.1 Khái niệm
Dot Product (tích vô hướng)
Dot Product là phép toán nhân 2 vector theo từng thành phần tương ứng rồi cộng các kết quả lại.

5.2.2 Khác biệt giữa Dot Product và Cosine Similarity
Dot Product quan tâm cả hướng và độ lớn của Vector.
Cosine Similarity tập trung vào hướng của Vector.

5.2.3 Khi nào sử dụng Dot Product
Dot Product rất phổ biến trong ML và Vector Search.
Nếu Embedding đã được chuẩn hóa L2 (L2-normalized), tức là:
    ||A|| = ||B|| = 1

Thì:
    A.B = Cosine(A,B)

Do đó, Dot Product có thể được sử dụng thay cho Cosine Similarity để tối ưu tính toán.

5.3 Euclidean Distance (L2 Distance)
5.3.1 Khái niệm
Euclidean Distance là phương pháp đo khoảng cách đường thẳng giữa 2 điểm trong không gian nhiều chiều.

Nói đơn giản:
- Hai vector càng gần nhau → Euclidean Distance càng nhỏ.
- Hai vector càng xa nhau → Euclidean Distance càng lớn.

Khoảng cách giữa 2 vector được tính bằng định lý Pythagoras.

5.3.2 Ý nghĩa kết quả
Khác với Cosine Similarity

Cosine Similarity	                        Euclidean Distance
Đo góc giữa hai vector	                    Đo khoảng cách giữa hai vector
Giá trị càng lớn thường càng giống	        Giá trị càng nhỏ thường càng giống
Không nhạy với độ lớn khi so sánh hướng	    Nhạy với độ lớn
Có thể âm	                                Luôn không âm

Lưu ý: Không có một ngưỡng Euclidean Distance chung để xác định hai câu có giống nhau hay không. Giá trị phụ thuộc vào embedding model và dữ liệu.

5.4 So sánh cả 3 phương pháp
Tiêu chí	                Cosine	Dot Product	    Euclidean
Đo hướng	                Có	    Có	            Gián tiếp
Đo độ lớn	                Không	Có	            Có
Kết quả tốt hơn khi	        Gần 1	Lớn hơn	        Nhỏ hơn 
Có thể âm	                Có	    Có	            Không
Phụ thuộc normalization	    Ít	    Có	            Có ảnh hưởng

5.5 L2 Normalization là gì?
L2 Normalization là quá trình chuẩn hóa vector sao cho độ dài của nó bằng 1.

Tại sao cần L2 Normalization?
Khi 2 vector đều có độ dài bằng 1:
    Cosine(A,B)=A.B

Điều này giúp sử dụng Dot Product để tính similarity hiệu quả hơn.

5.6 Ứng dụng trong RAG
Giả sử bạn đang xây dwungj 1 chatbot hỗ trợ khách hàng cho ngân hàng.

Database chứa:
ID	Document
D1	How to reset your password
D2	How to transfer money
D3	How to recover your account

Người dùng hỏi:
    I forgot my password. How can I get it back?

Quy trình hoạt động:
    1. User Query
    I forgot my password. How can I get it back?

    2. Embedding Model
    Chuyển Query thành Vector

    3. Vector Database
    D1 – Reset password
    Relevant

    D2 – Transfer money
    Less relevant

    D3 – Recover account
    Relevant


    4. Retrieve Top-K Documents
    Lấy những tài liệu có điểm similarity cao nhất.

    5. LLM
    Sử dụng tài liệu tìm được để tạo câu trả lời.


Trong bước 3, Vector Database sử dụng các phép đo similarity hoặc distance để tìm những vector phù hợp nhất.

VD: 
    Cosine Similarity: sắp xếp theo điểm từ cao xuống thấp
    Dot Product: sắp xếp theo ddiemr từ cao xuống thấp
    Euclidean Distance: sắp xếp theo khoảng cách từ thấp đến cao

Điểm quan trọng: Query Embedding và Document Embedding phải tương thích với nhau, thường phải sử dụng cùng 1 embedding model và cấu hnhf tương ứng.

5.7 Khi nào nên sử dụng phương pháp nào?
Trường hợp	                    Phương pháp
Semantic Search thông thường	Cosine Similarity
Vector đã L2-normalized	        Dot Product
Hệ thống dùng L2 distance	    Euclidean Distance
Vector Database	                Theo metric được hỗ trợ và benchmark

Một số Vector Database phổ biến:
- Pinecone.
- Qdrant.
- Weaviate.
- Milvus.

Các hệ thống này hỗ trợ những phương pháp tìm kiếm vector khác nhau.


Tổng kết:
Cosine Similarity: đo độ tương đồng dựa trên góc giữa 2 vector
Dot Product: tích vô hướng, phụ thuộc vả hướng và độ lớn
Euclidean Distance: đo khoảng cách giữa 2 vector
L2 Normalization: chuẩn hóa vector thành độ dài bằng 1
Khi cả 2 vector được L2-normalized, Dot Product bằng Cosine Similarity.


6. Vector Databases & HNSW
Nếu có 1 triệu hoặc 10 triệu vector, làm thế nào để tìm những vector gần với câu truy vấn nhất một cách nhanh chóng?
Đó chính là nhiệm vụ của Vector Database và các thuật toán tìm kiếm như HNSW.

6.1 Vector Database là gì?
Vector Database là hệ quản trị cơ sở dữ liệu được thiết kế để lưu trữ, lập chỉ mục và tìm kiếm dữ liệu vector.

Khi người dùng hỏi:
    I forgot my password. How can I get it back?

Hệ thống sẽ:
    1. chuyển câu hỏi thành Query Embedding
    2. tìm các vector gàn với Query Embedding
    3. Lấy những tài liệu tương ứng
    4. Đưa tài liệu vào LLM để tạo ra câu trả lời

Một số Vector Database phổ biến:
- Qdrant: mã nguồn mở, hỗ trợ nhiều loại tìm kiếm vector.
- Pinecone: dịch vụ Vector Database được quản lý.
- Weaviate: hỗ trợ vector search và các tính năng tìm kiếm khác.
- Milvus: phù hợp với các hệ thống tìm kiếm vector quy mô lớn.

Ngoài ra, PostgreSQL cũng có thể tìm kiếm vector thông qua extension như pgvector. Vì vậy, không phỉa cứ dùng SQL Database là không thể làm Vector Search.

6.2 Tại sao không tìm kiếm tuần tự tất cả Vector?
Giả sử chúng ta có:
    1.000.000 documents
    mỗi document có 1 embedding 1.536 chiều
    cần tìm 10 documents gần với query

một cách đơn giản là tính Cosine Similarity giữa query và toàn bộ 1 triệu vector, sau đó sắp xếp kết quả lấy top 10.
Đây gọi là Exact Nearest Neighbor Search (Exact NN).

Exact Nearest Neighbor Search
Exact NN tìm kiếm chính xác các vector gần nhất bằng cách so sánh query với toàn bộ vector trong dataset.

Ưu: 
    Kết quả chính xác
    không bỏ sót vector gần nhất
    dễ triển khai và kiểm chứng

Nhược:
    phải tính toán với toàn bộ vector
    chi phí tính toán tăng khi dữ liệu lớn
    Có thể gây ra độ trễ cao khi hệ thống có hàng triệu hoặc hàng tỉ vector

Về độ phức tạp, nếu có N vector, mỗi vector có d chiều, việc so sánh toàn bộ thường tốn khoảng:
    O(Nxd)

sau đó toàn lần lựa chọn hoặc sắp xếp Top-K.

Lưu ý: Exact Search vẫn rất hữu ích khi dataset nhỏ, cần kết quả tuyệt đối chính xác hoặc muốn làm baseline để đánh giá thuật toán ANN.

6.3 Approximate Nearest Neighbor (ANN)
ANN là nhóm thuật toán tìm kiếm những vector gần nhất 1 cách xấp xỉ, thay vì kiểm tra tất cả vector.

Ý tưởng:
    Exact NN: kiểm tra toàn bộ vector
    ANN: sử dụng cấu trúc dữ liệu hoặc index để nhanh chóng tìm ra những ứng viên chó khả năng gần nhất

ANN thường dánh đổi 1 phần độ chính xác để đổi lấy tốc độ và tìm kiếm nhanh hơn.

Một khái niệm quan trọng là Recall:
                Số kết quả đúng tìm được
    Recall@K = --------------------------
                Số kết qảu đúng thực tế

VD:
    Exact NN tìm được Top 10 kết quả chính xác
    ANN tìm được 9 trong 10 kết quả đó

    Khi ấy: Recall@10=0.9=90%

Recall càng cao thì kết quả ANN càng gần với kết quả Exact NN.

Một số thuật toán ANN phổ biến:
    HNSW - Graph-based search
    IVF - Inverted File Index
    LSH  - Locality Sensitive Hashing

6.4 HNSW - Hierarchical Navigable Small World 
HNSW là thuật toán ANN sử dụng cấu trúc đồ thị (Graph) nhiều tầng để tìm kiếm các vector gần nhất.

Thay vì so sánh Query với toàn bộ vector,thuật toán có thể đi qua các node được kết nối để tìm những khu vực có khả năng chứa kết quả gần nhất.

6.2 HNSW hoạt động như thế nào?
Điểm đặc biệt của HNSW là sử dụng nhiều tầng Graph.

Layer 0: chứa tất cả các Node
Layer 1: chứa 1 tập con các Node
Layer 2: chứa 1 tập con nhỏ hơn nữa
Các Layer cao hơn có mật độ Node thấp hơn

Hãy tưởng tượng việc tìm kiếm trong 1 thành phố:
    Layer cao: giống như bản đồ toàn thành phố, giúp xác định khu vực cần tìm
    Layer trung gian: xác định quận hoặc khu phố
    Layer 0: tìm chính xác địa điểm gần nhất trong khu vực đó

Quy trình tìm kiếm:
    1. Bắt đầu từ một Node ở Layer cao nhất.
    2. Tìm Node gần Query hơn trong Layer hiện tại.
    3. Di chuyển qua các Node lân cận cho đến khi không tìm được Node tốt hơn.
    4. Đi xuống Layer thấp hơn, tiếp tục tìm kiếm.
    5. Tại Layer 0, thực hiện tìm kiếm chi tiết hơn và chọn Top-K kết quả.

Điểm cần nhớ: HNSW không cần duyệt qua tất cả Node. Nó tận dụng các kết nối trong Graph để nhanh chóng tiếp cận khu vực chứa những vector gần Query.

6.5 HNSW có 2 giai đoạn
A. Index Construction - xây dựng Index
Tạo thêm vector vào Database:
    Tạo Node tương ứng với Vector
    Xác định những node lân cận
    Tạo kết nối giữa các Vector
    Phân bổ Node vào các Layer
Quá trình này tạo nên Graph để phục vụ tìm kiếm sau này.

B. Quyery Search - tìm kiếm
Khi có Query Vector:
    bắt đầu từ Layer cao
    tìm kiếm qua các Node lân cận
    đi xuống các Layer thấp hơn
    Thu thập các ứng viên tốt nhất
    trả về Top-K vector gần nhất

Index được xây dựng trước giúp quá trình truy vấn nhanh hơn.

6.6 Những tham số quan trọng của HNSW
Khi sử dụng HNSW, bạn sẽ thường gặp 3 tham số:

Tham số	        Ý nghĩa
M	            Số lượng kết nối tối đa được duy trì cho mỗi Node (theo cấu hình của index)
ef_construct	Quy mô danh sách ứng viên được xem xét khi xây dựng Index
ef / ef_search	Quy mô danh sách ứng viên được xem xét trong lúc tìm kiếm

Tên tham số có thể khác nhau tùy Vector Database.

M ảnh hưởng đến số lượng kết nối trong Graph
    M lớn: Graph có nhiều kết nối hơn, có thể cải thiện khả năng tìm kiếm nhưng tiêu tốn nhiều RAM hơn
    M nhỏ: Graph ít kết nối hơn, tiết kiệm bộ nhớ nhưng có thể làm giảm chất lượng tìm kiếm

ef_construct: đây là tham số ảnh hưởng đến quá trình xây dựng Index
    giá trị lớn: xem xét nhiều ứng viên hơn khi tạo kết nối, thường giúp Graph có chất lượng tốt hơn
    GIá trị nhỏ: xây dựng Index nhanh hơn nhưng có thể làm giảm chất lượng tìm kiếm

ef_search: đây là tham số quan trọng khi thực hiện query 
    Giá trị lớn: xem xét nhiều ứng viên hơn, thường cải thiện Recall nhưng tăng độ trễ
    Giá trị nhỏ: tìm kiếm nhanh hơn nhưng có thể bỏ sót 1 số kết quả tốt

Ví dụ:
ef_search	Recall@10	Thời gian
20	        85%	        5 ms
50	        93%	        9 ms
100	        97%	        16 ms

6.7 Trade-off giữa Recall, Speed và Memory
Recall: chất lượng kết quả tìm kiếm
Speed: tốc độ truy vấn
Memory: bộ nhớ cần sử dụng

Tăng ef_search thường giúp tăng Recall nhưng giảm tốc độ
Tăng M thường làm tăng bộ nhớ sử dụng, đổi lại Graph có thể tìm kiếm tốt hơn
Tăng ef_constuct có thể cải thiện chất lượng index nhưng làm quá trình xây dựng chậm hơn

Không có một cấu hình tốt nhất cho mọi ứng dụng. Bạn cần benchmark trên dữ liệu thực tế và lựa chọn theo yêu cầu về độ trễ, Recall và tài nguyên.

Tổng kết:
    Vector Database chuyên lưu trữu và tìm kiếm vector
    Exact NN tìm kiếm chính xác nhưng phải kiểm tra toàn bộ vector
    ANN tìm kiếm xấp xỉ để tăng tốc
    HNSW sử dụng Graph nhiều tầng để điều hướng tìm keiems
    M, ef_construct, ef_search ảnh hưởng đến chất lượng index, tốc độ và bộ nhớ
    Qdrant là 1 công cụ thực tế để triển khai Vector Search trong ứng dụng AI


7. Chunking Strategies
7.1 Chunking là gì?
Chunking là quá trình chia 1 tài liệu lớn thành nhiều đoạn văn bản nhỏ hơn để xử lý, tạo Embedding và lưu vào Vector Database.

Tại sao cần Chunking?
cải thiện Retrival Quality
    Nếu tài liệu quá dài, 1 embedding có thể đại diện cho nhiều chủ đề khác nhau. Khi đó, việc tìm kiếm 1 chủ đề cụ thể có thể kém chính xác
Giảm lượng context không cần thiết
    LLM không cần đọc toàn bộ tài liệu 100 trqang nếu câu hỏi chỉ liên quan đến 1 đoạn nhỏ
kiểm soát token
    Các embedding model có thể giới hạn số token đầu vào. Chunking giúp kiểm soát kích thước văn bản truốc khi tạo embedding
tăng khả năng tái sử dụng
    một tài liệu có nhiều chủ đề có tể được truy xuất riêng biệt tùy theo câu hỏi

7.2 Chunk Size - kích thước Chunk
Chunk Size xác định số lượng token hoặc ký tự tối đa trong mỗi Chunk

Small Chunks
    Ưu:
        nội dung tập trung vào từng chủ đề nhỏ
        có thể tìm kiếm thông tin cụ thể tốt hơn
        ít nội dung dư thừa được đưa vào LLM
    
    Nhược:
        dễ mất ngữ cảnh
        một câu trả lời có thể cần nhiều Chunk
        tăng số lượng Embeddings và chi phí lưu trữ

Large Chunks
    Ưu:
        Giữ được nhiều ngữ cảnh hơn
        giảm số lượng Chunks
        Có thể cung cấp đủ thông tin để trả lời câu hỏi phức tạp
    
    Nhược:
        chứa nhiều thông tin không liên quan đến câu hỏi
        Embedding có thể đại diện cho nhiều chủ đề cùng lúc
        có thể làm tăng lượng context gửi vào LLM

không có chunk size tốt nhất cho mọi ứng dụng.

7.3 Chunk Overlap - phần nội dung chồng lấp
Chunk Overlap là phần nội dung được lặp lại giữa 2 Chunk liên tiếp.

Cách tính số Chunk:
        T - O 
    N = ------ (làm tròn lên)
        S - O

Trong đó:
    T: tổng số tokens
    S: Chunk Size
    O: Chunk Overlap

Ưu:
    giữ ngữ cảnh giữa các Chunk
    giảm nguy cơ tách 1 ý quan trọng thành 2 phần thiếu liên kết
    Có thể cải thiện chất lượng Retrieval

Nhược:
    tạo ra nội dung trùng lặp
    tăng số lượng tokens và embeddings
    có thể khiến kết quả Retrieval trả về nhiều Chunk gần như giống nhau

7.4 Fixed-Size Chunking

7.5 Recursive Character Text Splitting

7.6 Semantic Chunking
Semantic Chunking cố gắng nhóm những câu có ý nghĩa liên quan với nhau.

Semantic Chunking hoạt động như thế nào?
Một cách triển khai phổ biến:
    1. Chia tài liệu thành các câu.
    2. Sử dụng Embedding Model tạo vector cho từng câu.
    3. Tính Semantic Similarity giữa các câu liên tiếp hoặc các nhóm câu.
    4. Phát hiện những vị trí có sự thay đổi chủ đề đáng kể.
    5. Tạo Chunk tại những vị trí đó.

Ưu điểm:
    có thể giữ các ý liên quan trong cùng 1 Chunk
    hạn chế việc chia cắt giữa 2 chủ đề
    Hữu ích với tài liệu có cấu trúc chủ đề không đồng đều

hạn chế:
    Cần thêm embedding model để phân tích
    tốn thời gian và chi phí xử lý
    kết quả phụ thuộc vào cách xác định ngưỡng Semantic Similarity
    Không phải lúc nào 2 câu có Similarity cao cũng nên nằm chung 1 Chunk

Ví dụ: hai câu có thể cùng nói về Java nhưng thuộc hai phần khác nhau như Security và Memory Management. Nếu ghép chỉ vì Similarity cao, kết quả vẫn có thể không tối ưu.

6.7 Structure-Aware Chunking
Đây là phương pháp chia Chunk dựa trên cấu trúc vốn có của tài liệu.

Thay vì cắt văn bản theo số lượng tokens, chúng ta sử dụng những thành phần như:
- Heading.
- Subheading.
- Paragraph.
- Table.
- Code Block.
- Section.

Tại sao cách này quan trọng?
Hãy tưởng tượng bạn đang xây dựng RAG cho:
- Tài liệu kỹ thuật.
- Tài liệu API.
- Documentation.
- Báo cáo tài chính.
- Tài liệu pháp lý.
- Sách giáo trình.
Nếu chỉ dùng Fixed-Size Chunking, bạn có thể cắt đôi một bảng hoặc một đoạn code, khiến thông tin mất ý nghĩa.

Structure-Aware Chunking giúp bảo toàn cấu trúc ngữ nghĩa của tài liệu.

7.8 Parent-Child Chunking
Đây là một kỹ thuật nâng cao rất đáng chú ý khi xây dựng RAG.

Vấn đề:
- Chunk nhỏ giúp tìm kiếm chính xác.
- Chunk lớn giúp LLM có đủ ngữ cảnh.
Vậy làm sao kết hợp ưu điểm của cả hai?

Câu trả lời là Parent-Child Chunking.

Chúng ta tạo hai cấp độ Chunk:
- Parent Chunk: đoạn văn lớn, chứa nhiều ngữ cảnh.
- Child Chunk: đoạn văn nhỏ, dùng để tìm kiếm.


Quy trình Retrieval
Giả sử người dùng hỏi:
What does Spring Boot provide?

Quy trình:
    1. Tạo Embedding cho câu hỏi.
    2. Tìm kiếm trong các Child Chunks.
    3. Tìm được Child 3 và Child 4.
    4. Sử dụng ID để xác định Parent Chunk tương ứng.
    5. Lấy Parent Chunk.
    6. Đưa Parent Chunk vào LLM làm Context.

Như vậy:
- Search trên Child để tăng độ chính xác.
- Retrieve Parent để giữ đủ ngữ cảnh.

Đây là cách kết hợp giữa Fine-grained Retrieval và Context-rich Generation.

Khi nào nên sử dụng?
Parent-Child Chunking phù hợp với:
- Tài liệu dài.
- Tài liệu kỹ thuật.
- Sách giáo trình.
- Tài liệu có nhiều đoạn liên quan chặt chẽ.
- Hệ thống hỏi đáp cần giữ nguyên ngữ cảnh rộng hơn đoạn được tìm thấy.
Tuy nhiên, kỹ thuật này cần thêm cơ chế lưu trữ và ánh xạ Parent ID – Child ID.

7.9 Metadata trong Chunking
Metadata là thông tin mô tả hoặc cung cấp ngữ cảnh cho dữ liệu.

VD:
    chunk = {
        "id": "chunk_001",

        "text": """
        Spring Boot simplifies Java application development.
        It provides dependency injection.
        """,

        "metadata": {
            "document_id": "doc_001",
            "source": "spring_boot_guide.pdf",
            "page": 12,
            "section": "Dependency Injection",
            "chunk_index": 3
        }
    }

Metadata mang lại nhiều lợi ích:
    1. Filtering

    Người dùng chỉ muốn tìm kiếm trong tài liệu Spring Boot:
    cú pháp filter thực tế phụ thuộc Vector Database.
    
    2. Citation
    Khi LLM trả lời, ứng dụng có thể chỉ ra:
    Source: spring_boot_guide.pdf, Page 12.

    3. Truy xuất Parent Chunk
    Có thể lưu parent_id trong Metadata của Child Chunk.

    4. Quản lý tài liệu
    Có thể lọc theo document ID, phiên bản, ngày cập nhật hoặc quyền truy cập.

Lưu ý: Metadata không tự động cải thiện Semantic Similarity. Nó giúp hệ thống lọc, định vị và quản lý dữ liệu hiệu quả hơn.


So sánh các Chunking Strategies

Strategy	        Cách hoạt động	                    Trường hợp phù hợp
Fixed-Size	        Chia theo kích thước cố định	    Văn bản đơn giản
Recursive	        Chia theo separator ưu tiên	        Tài liệu thông thường
Semantic	        Chia theo ý nghĩa	                Tài liệu nhiều chủ đề
Structure-Aware	    Dựa trên cấu trúc tài liệu	        PDF, Markdown, HTML, code
Parent-Child	    Tìm bằng Chunk nhỏ, lấy Chunk lớn	RAG cần nhiều ngữ cảnh

Tóm tắt:
Chunking: chia tài liệu lớn thành các đoạn nhỏ
Chunk Size: quyết định kích thước mỗi đoạn
Chunk Overlap: giữ lại một phần nội dung giữa các đoạn
Fixed-Size: chia theo kích thước cố định
Recursive: chia theo các separator có thứ tự ưu tiên
Semantic/Structure-aware: chia theo ngw3x nghĩa hoặc cấu trúc tài liệu
Parent-Child: Child nhỏ giúp Retrieval chi tiết; Parent lớn cung cấp ngữ cảnh cho LLM.

Chất lượng RAG không chỉ phụ thuộc vào Embedding Model hay Vector Database. Cách bạn Chunk tài liệu cũng ảnh hưởng trực tiếp đến chất lượng Retrieval và câu trả lời cuối cùng.


8. Bi-Encoder vs Cross-Encoder
Làm thế nào để xác định tài liệu nào thực sự liên quan nhất đến câu hỏi của người dùng?

Vector Search có thể tìm được những tài liệu có ý nghĩa gần với Query. Tuy nhiên, thứ tự kết quả chưa chắc đã phản ánh chính xác mức độ liên quan.

Để cải thiện điều này, chúng ta cần hiểu Bi-Encoder và Cross-Encoder.

8.1 Bi-Encoder là gì?
Bi-Encoder là kiến trúc sử dụng hai nhánh Encoder để mã hóa Query và Document thành 2 vector riêng biệt.
Hai nhánh thường dùng chung 1 bộ trọng số (Shared Weights), nhưng xử lý 2 đầu vào độc lập.

VD:
    Query: How can I reset my password?
    Document: How to recover a forgotten password?

Hai đầu vào được đưa qua Encoder riêng biệt.
Sau đó hệ thống tính Similarity giữa 2 vector để xác định mức độ liên quan.


Điểm đặc biệt quan trọng:
    Bi-Encoder mã hóa Query và Document độc lập
    điều này mang lại 1 lợi thế rất lớn:
        Document Embeddings có thể được tính toán trước và lưu vào Vector Database.

Khi người dùng gửi Query, hệ thống chỉ cần:
    1. Tạo Query Embedding.
    2. Tìm kiếm trong Vector Database.
    3. Trả về những Documents có Similarity cao.

Đây chính là lý do Bi-Encoder thường được sử dụng trong Semantic Search và bước Retrieval đầu tiên của RAG.

8.2 Cross-Encoder là gì?
Cross-Encoder cũng sử dụng 1 Encoder, nhưng cách xử lý khác hoàn toàn.
Thay vì mã hóa Query và Document thành hai vector độc lập, Cross-Encoder nhận cả hai đầu vào cùng lúc.

Hai nội dung được kết hợp thành một đầu vào cho Model.

Điểm quan trọng:
    Cross-Encoder có thể xem xét mối quan hệ giữa từng thành phần của Query và Document thông qua cơ chế Attention.

    Ví dụ, nó có thể nhận ra:
    - reset my password
    - recover a forgotten password
    Hai cụm từ có cách viết khác nhau nhưng có ý nghĩa rất gần nhau.

Cross-Encoder thường cho khả năng đánh giá độ liên quan tốt hơn Bi-Encoder, nhưng phải chạy Model cho từng cặp Query-Document

Vì vậy, nó tốn chi phí tính toán hơn và không phù hợp để so sánh trực tiếp với hàng triệu Documents trong mỗi truy vấn.

Tiêu chí	            Bi-Encoder	                        Cross-Encoder
Input	                Query và Document riêng biệt	    Query + Document cùng lúc
Output	                Hai Embedding Vectors	            Relevance Score
Cách so sánh	        Cosine / Dot Product	            Model trực tiếp đánh giá cặp văn bản
Tốc độ	                Nhanh	                            Chậm hơn
Chi phí tính toán	    Thấp hơn khi tìm kiếm quy mô lớn	Cao hơn
Precompute Document	    Có	                                Không thể precompute điểm cho mọi Query
Use case	            Initial Retrieval	                Reranking

Ví dụ trực quan
Giả sử có 1 triệu Documents.

Nếu dùng Bi-Encoder:
    1. Tạo Embedding cho 1 triệu Documents trước.
    2. Lưu chúng vào Vector Database.
    3. Khi có Query, tạo một Query Embedding.
    4. Dùng ANN để tìm Top 100 Documents.
Không cần chạy lại Embedding Model cho toàn bộ 1 triệu Documents mỗi lần người dùng đặt câu hỏi.

Nếu dùng Cross-Encoder:

Nếu muốn đánh giá toàn bộ 1 triệu Documents với một Query, phải xử lý 1 triệu cặp Query–Document.

Điều này rất tốn tài nguyên và thời gian.

Vì vậy, chúng ta thường kết hợp cả hai.

8.4 Reranking là gì?
Reranking là quá trình đánh giá và sắp xếp lại các kết quả retrieval theo mức độ liên quan với Query.

Quy trình Reranking

User Query: How can I reset my Password?
Bi-Encoder: Tạo Query Embedding
Vector Database: Initial Retrieval - Top 100
Cross-Encoder: Đánh giá 100 cặp Query-Document
Reranked Top 5: chọn 5 tài liệu liên quan nhất
LLM: Generate Answer using Retrieved Context


Tại sao không dùng Cross-Encoder ngay từ đầu?
Giả sử có 1 triệu Documents.

Nếu sử dụng Cross-Encoder để đánh giá tất cả Documents:
- Phải xử lý 1 triệu cặp Query–Document.
- Tốn thời gian và GPU/CPU.
- Latency có thể quá cao đối với ứng dụng thực tế.

Nếu kết hợp Bi-Encoder và Cross-Encoder:
- Bi-Encoder nhanh chóng lọc 1 triệu Documents xuống Top 100.
- Cross-Encoder chỉ đánh giá 100 Documents.
- Chọn Top 5 hoặc Top 10 để đưa vào LLM.

Như vậy, chúng ta tận dụng:
- Bi-Encoder: tốc độ và khả năng mở rộng.
- Cross-Encoder: khả năng đánh giá độ liên quan chi tiết.

8.5 Các mô hình Bi-Encoder và Cross-Encoder phổ biến

8.5.1 Bi-Encoder Models
Một số mô hình Embedding phổ biến:
    Sentence Transformers
    Framework Python hỗ trợ Sentence Embeddings, Semantic Search và Cross-Encoder.

    BGE
    Dòng Embedding Model của BAAI, có các model phục vụ Retrieval và Reranking.

    Qwen3-Embedding
    Dòng Embedding Model đa ngôn ngữ, hỗ trợ instruction-based retrieval.


8.5.2 Cross-Encoder / Reranker Models
Một số ví dụ:
- cross-encoder/ms-marco-MiniLM-L-6-v2
- BAAI/bge-reranker-base
- BAAI/bge-reranker-large
- BAAI/bge-reranker-v2-m3
Các mô hình này nhận cặp Query–Document và trả về điểm đánh giá độ liên quan.

Lưu ý: Embedding Model và Reranker Model là hai vai trò khác nhau. Không nên mặc định một Embedding Model có thể thay thế trực tiếp một Cross-Encoder.

8.6 Một số lưu ý khi triển khai thực tế
Thứ nhất: Score không nhất thiết là xác suất.
Score chỉ có ý nghĩa theo cách mà model được huấn luyện. Bạn nên dùng nó để xếp hạng, không tự động diễn giải thành xác suất.

Thứ hai: Model phải phù hợp với ngôn ngữ.

Model all-MiniLM-L6-v2 và ms-marco-MiniLM-L-6-v2 chủ yếu được thiết kế cho tiếng Anh.

Nếu xây dựng RAG tiếng Việt, hãy thử các Embedding và Reranker đa ngôn ngữ như những model thuộc BGE-M3 hoặc BGE Reranker v2 M3, rồi đánh giá trên dữ liệu tiếng Việt thực tế.

Thứ ba: Không nhất thiết phải dùng Reranker cho mọi ứng dụng.

Nếu dữ liệu ít, câu hỏi đơn giản và chất lượng Retrieval đã tốt, Reranking có thể không đáng với phần latency bổ sung.

8.7 Đánh giá hiệu quả Reranking
Làm sao biết Reranker có thực sự cải thiện hệ thống RAG?
Chúng ta cần đánh giá Retrieval trước và sau Reranking.

Một số Metrics quan trọng:

Recall@K: đo xem hệ thống có tìm được bao nhiêu tài liệu quan trọng trong Top-K.
            Relevant documents trong Top-K
Recall@K = --------------------------------
            Tổng số relevant documents

MRR - Mean Reciprocal Rank: đánh giá vị trí xuất hiện của kết quả liên quan đầu tiên
                    1
RR = ------------------------------
     Rank của kết quả đúng đầu tiên

Ví dụ:
- Kết quả đúng đầu tiên ở vị trí 1 → RR = 1.
- Ở vị trí 2 → RR = 0.5.
- Ở vị trí 4 → RR = 0.25.
MRR là trung bình RR trên nhiều truy vấn.

NDCG - Normalized Discounted Cumulative Gain
NDCG đánh giá chất lượng thứ tự xếp hạng, có thể xét nhiều mức độ liên quan khác nhau.

Ví dụ:
- Document rất liên quan: relevance = 3.
- Document tương đối liên quan: relevance = 2.
- Document ít liên quan: relevance = 1.
- Không liên quan: relevance = 0.
NDCG thưởng cho việc đưa những tài liệu có mức độ liên quan cao lên đầu danh sách.

Điểm cần nhớ: Recall đánh giá khả năng tìm được tài liệu liên quan; MRR và NDCG quan tâm nhiều hơn đến thứ tự kết quả.

Tổng kết:

Bi--Encoder
    Bi-Encoder tạo Query Embedding và Document Embedding riêng biệt. Document Embeddings được tạo trước và lưu trong Vector Database.
    mã hóa Query và Document độc lập
    tạo Embedding Vector
    nhanh, phù hợp Initial Retrieval
    có thể precompute Document Embeddings

Cross-Encoder
    nhận Query và Document cùng lúc (xử lý cặp Query–Document)
    đánh giá trực tiếp mức độ liên quan (dự đoán relevance score)
    thường chính xác hơn cho việc xếp hạng
    tốn chi phí tính toán hơn

Reranking
    Bi-Encoder lấy Top-K ứng viên
    Cross-Encoder đánh giá lại (Cross-Encoder đánh giá lại các ứng viên được Initial Retrieval tìm thấy.)
    sắp xếp và chọn những tài liệu tốt nhất
    đưa kết quả vào LLM

Kiến trúc quan trọng để nâng cao chất lượng Retrieval trong RAG:  
    Bi-Encoder -> Vector Search -> Cross-Encoder -> LLM


9. Matryoshka Embeddings
Một vấn đề quan trọng khi triển khai hệ thống Retrieval quy mô lớn là:

Nếu mỗi Embedding có 3.072 chiều và chúng ta lưu hàng triệu vector, liệu có cách nào giảm số chiều vector để tiết kiệm bộ nhớ và tăng tốc tìm kiếm mà không làm mất quá nhiều thông tin?


Thay vì tạo một Embedding mà thông tin chỉ có thể sử dụng khi giữ nguyên toàn bộ vector, mô hình được huấn luyện để những phần đầu của vector cũng costheer biểu diễn thông tin hữu ích.

Điểm đặc biệt là các vector ngắn hơn vẫn có thể giữ được khả năng biểu diễn ngữ nghĩa tương đối tốt.

Lưu ý: Không phải mọi Embedding Model đều hỗ trợ đặc tính Matryoshka. Bạn cần dùng model được huấn luyện hoặc hỗ trợ Matryoshka Representation Learning.

9.1 Ý tưởng cốt lõi của Matryoshka Embeddings
Thông thường, khi tạo Embedding, chúng ta nhận được 1 vector có số chiều cố định.

Ví dụ:
Nếu muốn sử dụng vector 256 chiều, một cách đơn giản là lấy 256 phần tử đầu tiên:

Tuy nhiên, với Embedding Model thông thường, việc cắt vector như vậy có thể khiến chất lượng giảm mạnh.

Tại sao?
Vì mô hình thông thường không được huấn luyện để đảm bảo rằng 256 chiều đầu tiên đã chứa đủ thông tin hữu ích.

Matryoshka giải quyết vấn đề bằng cách huấn luyện Model để các prefix của vector có thể hoạt động độc lập ở nhiều kích thước.

Điều quan trọng không phải là vector ngắn hơn đơn thuần, mà là Model đã được huấn luyện để những phần vector ngắn hơn vẫn có ý nghĩa.

9.2 Matryoshka Representation Learning (MRL)
Vậy làm thế nào để Model học được rằng 256, 512 hay 768 chiều đầu tiên đều có thể sử dụng được?

Câu trả lời là Matryoshka Representation Learning (MRL) – phương pháp huấn luyện Embedding Model với nhiều kích thước vector cùng lúc.

9.2.1 Huấn luyện nhiều cấp độ Embedding
Giả sử Model tạo ra vector 1.024 chiều:
Trong quá trình huấn luyện, thay vì chỉ đánh giá toàn bộ 1.024 chiều, MRL còn đánh giá các prefix:
Mỗi prefix được sử dụng để tính một Loss riêng.

Ví dụ:
- Loss ở 64 chiều.
- Loss ở 128 chiều.
- Loss ở 256 chiều.
- Loss ở 512 chiều.
- Loss ở 1.024 chiều.
Sau đó, các Loss được kết hợp thành một Objective:

Nhờ vậy, Model phải học cách giữ thông tin hữu ích ở nhiều cấp độ kích thước khác nhau.

MRL huấn luyện Model sao cho mối quan hệ này vẫn được thể hiện ở nhiều kích thước: Ý nghĩa là Model được tối ưu để các kích thước nhỏ hơn vẫn có thể thực hiện nhiệm vụ tốt nhất có thể.

9.3 Tại sao Matryoshka Embeddings hữu ích?
Có 3 lợi ích quan trọng.
9.3.1 Giảm Storage - tiết kiệm bộ nhớ
Giả sử mỗi phần tử vector được lưu dưới dạng float32, tức 4 bytes.

Dung lượng một vector xấp xỉ:
    Storage = Dimensions x 4 bytes

Dimensions	Dung lượng/vector
256	        1 KB
512	        2 KB
768	        3 KB
1.024	    4 KB
1.536	    6 KB
3.072	    12 KB

Ví dụ, lưu 1 triệu vector:
Dung lượng dữ liệu vector float32, chưa tính metadata và overhead của Database.

Nếu giảm từ 1.024 chiều xuống 256 chiều:
- Trước: khoảng 4 GB.
- Sau: khoảng 1 GB.
- Tiết kiệm khoảng 75% dung lượng vector.

Đây là lợi ích rất lớn khi hệ thống có hàng triệu hoặc hàng tỷ Embeddings.

9.3.2 Tăng tốc Vector Search 
Khi sử dụng Cosine Similarity hoặc Dot Product, hệ thống cần thực hiện phép tính trên các chiều của vector.

Ví dụ:
- Vector 1.024 chiều: khoảng 1.024 phép nhân cho Dot Product.
- Vector 256 chiều: khoảng 256 phép nhân.
Về lý thuyết, phần tính toán Dot Product giảm khoảng 75%.

Điều này có thể giúp:
- Giảm chi phí tính toán.
- Giảm lượng dữ liệu phải đọc từ RAM.
- Tăng tốc quá trình tìm kiếm.
Tuy nhiên, tốc độ thực tế còn phụ thuộc vào Vector Database, Index, RAM, CPU và số lượng vector. Không nên mặc định giảm 75% số chiều sẽ làm toàn bộ hệ thống nhanh hơn 75%.

9.3.3 Linh hoạt lựa chọn kích thước

Một hệ thống có thể có nhiều yêu cầu khác nhau:
Use case	                    Lựa chọn có thể thử
Thiết bị hạn chế tài nguyên	    128–256 chiều
Semantic Search thông thường	256–512 chiều
Retrieval cần chất lượng cao	512–1.024 chiều
Ưu tiên giữ tối đa thông tin	Full dimensions

Các kích thước trên chỉ là gợi ý để thiết kế benchmark, không phải tiêu chuẩn chung.

Điểm mạnh của MRL là bạn có thể thử nhiều kích thước từ cùng một Model mà không nhất thiết phải huấn luyện một Model riêng cho từng kích thước.

Để có kết quả Semantic Search đáng tin cậy, embedding phải được tạo bởi Model hỗ trợ Matryoshka.

9.4 Normalize sau khi Truncate
Một bước quan trọng là chuẩn hóa vector sau khi cắt.

Tại sao cần làm điều này?

Khi cắt vector, độ dài (Norm) của vector có thể thay đổi. Nếu sử dụng Cosine Similarity thì việc chuẩn hóa giúp vector có Norm bằng 1 và thuận tiện khi tính Dot Product.

Lưu ý: Một số Model hoặc thư viện đã tự động Normalize Embeddings. Bạn cần kiểm tra tài liệu của Model để tránh thực hiện không cần thiết.

9.5 Matryoshka và Vector Database
Khi đưa Matryoshka Embeddings vào Vector Database, bạn cần lưu ý một điểm:
    Vector Database cần biết chính xác số chiều của Vector được lưu trong mỗi Vector Field.

Có hai cách triển khai phổ biến.
Cách 1: Tạo Collection riêng cho từng kích thước

Ưu điểm:
- Dễ benchmark.
- Dễ lựa chọn cấu hình phù hợp.
- Mỗi Collection có Index riêng.
Nhược điểm:
- Có thể phải lưu trữ nhiều bản vector.
- Tăng chi phí quản lý dữ liệu.


Cách 2: Sử dụng Multiple Named Vectors
Một số Vector Database như Qdrant hỗ trợ nhiều Vector Fields trong cùng một Point.

Khi đó, bạn có thể chọn Vector Field phù hợp cho từng truy vấn.


Điểm quan trọng: các vector ở những kích thước khác nhau phải được tạo từ cùng một Model hỗ trợ Matryoshka và có cùng cách xử lý tương ứng.

9.6 Matryoshka Embeddings khác gì với PCA và Quantization?

Kỹ thuật	    Cách hoạt động	                                                Mục tiêu
Matryoshka	    Lấy prefix của Embedding được huấn luyện theo nhiều kích thước	Giảm số chiều
PCA	            Biến đổi dữ liệu sang các thành phần chính	                    Giảm chiều dữ liệu
Quantization	Biểu diễn giá trị vector bằng dạng số ít bit hơn	            Giảm bộ nhớ

Matryoshka
    Giữ lại một số chiều đầu tiên.

PCA – Principal Component Analysis
    PCA sử dụng phép biến đổi toán học để tìm những hướng có phương sai lớn trong dữ liệu.
    Khác với Matryoshka, PCA không đơn giản là cắt bỏ các chiều cuối. Nó tạo ra một không gian biểu diễn mới.

Quantization
    Quantization giảm độ chính xác biểu diễn của từng phần tử vector.
    Ví dụ:
    - float32: 32 bits.
    - float16: 16 bits.
    - int8: 8 bits.
    - binary: thường sử dụng 1 bit cho mỗi chiều.


Một điểm cần nhớ:
- Matryoshka giảm số chiều.
- Quantization giảm số bits trên mỗi chiều.
- PCA biến đổi không gian vector.

9.7 Đánh giá chất lượng Matryoshka Embeddings
Làm thế nào để quyết định nên sử dụng 256, 512 hay 1.024 chiều?

Bạn cần thực hiện Benchmark trên Dataset thực tế.

Ví dụ:
Dimensions	Recall@10	Storage / 1M vectors
128	        82%	        0.512 GB
256	        89%	        1.024 GB
512	        94%	        2.048 GB
1.024	    97%	        4.096 GB

Bạn có thể nhận thấy:
- 128 chiều tiết kiệm bộ nhớ nhất nhưng Recall thấp hơn.
- 256 chiều là lựa chọn cân bằng trong ví dụ.
- 1.024 chiều có Recall cao nhất nhưng cần nhiều bộ nhớ hơn.
Không nên chọn số chiều chỉ dựa vào Storage. Bạn cần đánh giá cả:
    1. Retrieval Quality.
    2. Search Latency.
    3. Index Memory.
    4. Embedding Storage.
    5. Chi phí vận hành.
Một lưu ý quan trọng: Nếu sử dụng HNSW, bạn cũng cần benchmark lại Index sau khi thay đổi số chiều. Hiệu quả thực tế không chỉ phụ thuộc vào kích thước vector.

9.8 Khi nào nên sử dụng Matryoshka Embeddings?

Trường hợp	                                Có nên cân nhắc?
Hàng triệu Documents	                    Có
Muốn giảm RAM và Storage	                Có
Vector Search cần tốc độ cao	            Có
Dataset nhỏ, không có vấn đề về tài nguyên	Chưa chắc cần
Model không hỗ trợ Matryoshka	            Không nên tùy tiện truncate

Đối với hệ thống RAG, Matryoshka có thể hữu ích khi bạn cần cân bằng giữa:
- Retrieval Quality.
- Search Speed.
- Storage Cost.
Đây là một kỹ thuật tối ưu hóa khá thực tế khi hệ thống AI bắt đầu mở rộng quy mô.


Tổng kết:
Matryoshka Embeddings cho phép sử dụng Embedding ở nhiều kích thước.
MRL huấn luyện Model để các prefix của Vector vẫn giữ được thông tin hữu ích.
Truncate giúp giảm số chiều vector.
Giảm số chiều có thể tiết kiệm Storage và tăng tốc Vector Search
Không phải mọi Embedding Mdel đều hỗ tợ Matryoshka
Cần benchmark Recall, Latency và Memory để lựa chọn số chiều phù hợp


10. Binary Quantization - Lượng tử hóa nhị phân
Kỹ thuật này giảm lượng thông tin cần lưu trữ cho mỗi chiều của Embedding.

10.1. Vấn đề: Embeddings chiếm nhiều bộ nhớ
Giả sử một embedding có 1.024 dimensions.

Thông thường, mỗi dimension được lưu dưới dạng float32, tức là sử dụng 32 bits.
    1024 x 32 = 32768 bits

Tương đương:
    32768 / 8 = 4096 bytes

như vậy, mỗi vector cần khoảng 4KB.

Nếu có 1 triệu vector:
    1000000 x 4KB ~ 4GB

Đây mới chỉ là dữ liệu vector, chưa tính metadata và index của Vector Database.

Với hệ thống RAG có hàng triệu hoặc hàng chục triệu documents, chi phí lưu trữ và tìm kiếm có thể tăng đáng kể.

Binary Quantization được sử dụng để giải quyết vấn đề này.

10.2. Binary Quantization là gì?
Binary Quantization (BQ) là kỹ thuật chuyển mỗi giá trị trong embedding thành 1 bit nhị phân.

10.3. Tiết kiệm bộ nhớ như thế nào?
Binary Quantization có thể giảm dung lượng vector khoảng 32 lần so với Float32.

Ví dụ:
- Float32: 4 KB/vector.
- Binary: 128 bytes/vector.
- 1 triệu vectors: khoảng 4 GB giảm xuống 128 MB.
Đây là lợi ích rất lớn khi xây dựng hệ thống Semantic Search hoặc RAG quy mô lớn.

10.4. Hamming Distance – Đo độ tương đồng giữa Binary Vectors
Khi sử dụng Float32, chúng ta thường dùng Cosine Similarity hoặc Euclidean Distance.

Nhưng khi embedding đã được chuyển thành binary, một phương pháp thường dùng là Hamming Distance.

Hamming Distance đo số lượng vị trí mà hai binary vectors khác nhau.

VD:
A = 1 0 1 1 0 1 0 0
B = 1 1 1 0 0 1 1 0
    ─ ─ ─ ─ ─ ─ ─ ─

So sánh từng vị trí:
A = 1 0 1 1 0 1 0 0
B = 1 1 1 0 0 1 1 0
      X   X       X

Có 3 vị trí khác nhau.
    HammingDistance(A,B)=3

Nguyên tắc:
- Hamming Distance thấp → hai vectors giống nhau hơn.
- Hamming Distance cao → hai vectors khác nhau hơn.

Với 2 vector có cùng số dimensions d, có thể chuẩn hóa thành:
                      HammingDistance(A,B)  
    Similarity = 1 - ----------------------
                               d

Lưu ý: Đây là similarity dựa trên tỷ lệ bit trùng nhau, không phải Cosine Similarity ban đầu.

10.6. Binary Quantization trong RAG
Một vấn đề của Binary Quantization lf khi chuyển Float32 thành Binary, chúng ta mất thông tin về độ lớn của các giá trị.

Ví dụ:
    Original:
    [0.91, 0.72, -0.83, -0.21]

    Binary:
    [1,    1,     0,     0]

Hai giá trị 0.91 và 0.72 đều biến thành 1.

Thông tin về độ lớn đã bị mất.

Điều này có thể khiến kết quả tìm kiếm kém chính xác hơn.

Giải pháp: Two-stage Retrieval

Một kiến trúc thường được sử dụng là kết hợp Binary Quantization với Rescoring.

User Query
    Ví dụ: "How does JWT authentication work?"

Query Embedding
    Chuyển query thành embedding

Stage 1: Binary Retrieval
    Fast Search
    Dùng binary vectors + Hamming Distance
    Top 100 candidates

Stage 2: Rescoring
    Higher Precision
    Dùng original vectors hoặc representation có độ chính xác cao hơn để tính lại similarity
    Top 10 documents

LLM Generation
    Đưa các documents phù hợp vào context để sinh câu trả lời


Giải thích:
    1. Người dùng gửi query.
    2. Hệ thống tạo query embedding.
    3. Binary Retrieval tìm nhanh 100 documents có khả năng liên quan.
    4. Rescoring tính lại độ tương đồng với biểu diễn có độ chính xác cao hơn.
    5. Chọn 10 documents tốt nhất.
    6. Đưa vào LLM để tạo câu trả lời.

Điểm quan trọng: Binary Quantization giúp Stage 1 tìm kiếm nhanh và tiết kiệm bộ nhớ. Rescoring giúp cải thiện chất lượng kết quả.

10.7. Khi nào nên sử dụng Binary Quantization?
Nên cân nhắc khi:
    Dataset có hàng triệu hoặc hàng chục triệu vectors
    chi phí RAM và storage là vấn đề lớn
    cần tìm kiếm vector với tốc độ cao
    có thể chấp nhận một mức suy giảm Recall ở bước retrieval đầu tiên
    có khả năng triển khai Rescoring để cải thiện chất lượng

Không nên áp dụng 1 cách máy móc khi:
    Dataset nhỏ, Float32 vẫn đáp ứng tốt
    Yêu cầu độ chính xác tìm kiếm cao
    Model embedding không tương thích tốt với phương pháp Quantization
    chưa có benchmark để đánh giá mức suy giảm chất lượng

Trong thực tế, cần benchmark Recall@K, latency, RAM, storage và chất lượng cuối cùng của RAG. Không phải cứ nén 32 lần thì toàn bộ hệ thống sẽ nhanh hơn 32 lần.

Tổng kết:
Binary Quantization chuyển đổi dimension thành 1 bit.
Float32 dùng 32 bits/dimension, Binary chỉ dùng 1bit/dimension
Hamming distance thường được sử dụng để so sánh binary vectors.
Binary Retrieval nhanh và tiết kiệm bộ nhớ nhưng có thể giảm độ chính xác
Rescoring giúp cải thiện chất lượng kết quả trước khi đưa context vào LLM


11. Đánh giá chất lượng Semantic Search
Một hệ thống Semantic Search không thể chỉ đánh giá bằng cách nhìn vài kết quả rồi kết luận tốt hay không.
Chúng ta cần một bộ dữ liệu kiểm thử gồm:
    Query: câu hỏi tìm kiếm
    Relevant Documents: các tài liệu thực sự phù hợp
    Retrieved Documents: các tài liệu hệ thống tìm được

Ví dụ:
Query	                    Relevant Documents
How to implement JWT?	    Document A, B
How to deploy Docker?	    Document C, D
How to connect PostgreSQL?	Document E

11.1 Precision@K
Đo tỷ lệ kết quả tìm được trong Top-K thực sự liên quan.
                  Relevant documents in Top-K
    Precision@K = ----------------------------
                               K

11.2 Recall@K
Đo tỷ lệ tài liệu liên quan được tìm thấy trong Top-K.
                Relevant documents in Top-K
    Recall@K = -----------------------------
                Total relevant documents

Ví dụ:
    - Có tổng cộng 4 documents liên quan.
    - Top-5 tìm được 3 documents liên quan.

    Recall@5=3/4=0.75

Phân biệt:
    Precision cao: ít kết quả không liên quan
    Recall cao: ít bỏ sót tài liệu liên quan

Trong RAG, Recall ở bước retrieval thường rất quan trọng: nếu tài liệu cần thiết không được retrieve, LLM sẽ không cso đủ context để trả lời.

