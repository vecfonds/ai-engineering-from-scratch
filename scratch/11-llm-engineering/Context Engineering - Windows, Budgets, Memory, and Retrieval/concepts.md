Prompt Engineering is a subset.
Context Engineering is the whole game.
A prompt is a string you type.
Context is everything that goes into the model's window: system instructions, retrieved documents, tool definitions, conversation history, few-shot examples, and the prompt itself. 
The best AI engineers in 2026 are context engineers. They decide what goes in, what stays out, and in what order.

1. Context Engineering là gì?
Prompt Engineering: thiết kế câu lệnh (Prompt) để hướng dẫn LLM trả lời đúng.
Context Engineering: thiết kế, lựa chọn, tổ chức và quản lý toàn bộ thông tin được đưa vào LLM để thực hiện nhiệm vụ.

VD: bạn xây dwungj 1 AI Conding Assistant có khả năng đọc code, sửa lỗi và giải thích source code.
Khi người dùng hỏi:
    Why does the login API return a 401 error?

LLM không thể chỉ dựa vào câu hỏi này. Nó có thể cần:
    System Prompt: quy định vai trò và nguyên tắc hoạt động
    Tool Definitions: các công cụ đọc file, tìm kiếm code, chạy test
    Retrieved Documents: tài liệu API, authentication và source code
    Conversation History: những gì người dùng đã trao đổi trước đó
    Few-shot examples: các ví dụ về cách xử lý lỗi
    User Query: câu hỏi hiện tại
    Generation Budget: dung lượng dành cho câu trả lời

Tất cả thông tin này kết hợp lại được gọi là Context.

Prompt Engineering vs Context Engineering
    Prompt Engineering
    Thiết kế instructions để LLM biết phải làm gì và làm như thế nào.

    Context Engineering
    Thiết kế toàn bộ thông tin LLM được cung cấp: Prompt + History + Tools + Retrieved Data + Memory + Examples.

Prompt Engineering là một phần của Context Engineering.

VD thực tế:
    Giả sử bạn đang xây dựng AI Assistant cho 1 ngân hàng.

Prompt Engineering sẽ tập trung vào việc hướng dẫn AI trả lời câu hỏi về giao dịch.

Context Engineering sẽ quyết định:
    lấy thông tin giao dịch nào từ Database?
    có lấy lịch sử giao dịch không?
    có cần sử dụng tool truy vấn transaction không?
    có cần đưa thông tin khác hàng vào context không?
    làm thế nào đẻ không đưa dữ liệu không liên quan vào LLM?


2. Context Window - không gian làm việc của LLM
2.1 Context window là gì?
Context Window là giới hạn lượng token mà 1 LLM có thể tiếp nhận trong 1 lần xử lý.

VD: 1 model có Context Window 128k tokens nghĩa là nó có thể xử lý 1 lượng context tối đa khoảng 128.000 tokens theo giới hạn của model.

Hãy tưởng tượng Context Window giống như RAM của máy tính:
    RAM có giới hạn
    không thể tải tất cả dữ liệu vào RAM
    phải lựa chọn dữ liệu cần thiết
    dữ liệu không quan trọng nên được loại bỏ
Context Window cũng tương tự.

2.2 Các thành phần chiếm context window

Giả sử một AI Coding Assistant có Context Window 128K tokens.

Thành phần	            Token
System Prompt	        500
Tool Definitions	    8.000
Retrieved Documents	    4.000
Conversation History	6.000
User Query	            200
Generation Budget	    4.000
Tổng cộng	            22.700

Điều quan trọng: không phải Context Window càng đầy thì kết quả càng tốt.

Một Context chứa 10.000 tokens thực sự liên quan đôi khi tốt hơn Context chứa 100.000 tokens nhưng có nhiều thông tin nhiễu.

Engineering Insight: Context Engineering không phải đưa càng nhiều thông tin vào model càng tốt. Mục tiêu là tối đa hóa tỷ lệ thông tin hữu ích trên tổng context.


3. Loss-in-the-Middle Problem
3.1 Loss-in-the-Middle là gì?
khi Context Window chứa rất nhiều thông tin, LLM có xu hướng xử lý thông tin ở đầu và cuối context tốt hơn thông tin nằm ở giữa.

Hiện tượng này gọi là Loss-in-the-Middle.

3.2. Tại sao vấn đề này quan trọng?
Giả sử bạn xây dựng một RAG Application cho tài liệu ngân hàng.

Người dùng hỏi:
What is the maximum transaction limit?

Hệ thống tìm được 5 documents:
Document	Relevance Score
Document A	0.95
Document B	0.60
Document C	0.20
Document D	0.80
Document E	0.50

Document A quan trọng nhất, Document C ít quan trọng nhất.

Nếu đưa tất cả vào context theo thứ tự ngẫu nhiên, LLM có thể không chú ý đúng mức đến thông tin quan trọng.

3.3 Cách giải quyết
Một chiến lược gọi là Context Reordering:
    thông tin quan trọng nhất đặt đầu
    thông tin quan trọng tiếp theo đặt ở cuối
    thông tin ít quan trọng đặt ở giữa

Lưu ý: Đây là một heuristic, không phải quy luật bắt buộc cho mọi model. Cách sắp xếp tốt nhất cần được đánh giá trên model và tác vụ thực tế.


4. Context Components
Một Context hoàn chỉnh thường bao gồm những thành phần sau:

4.1 System Prompt
System Prompt xác định:
    Vai trò của AI
    Hành vi cần tuân thủ
    Những giới hạn và quy tắc
    cách xử lý các yêu cầu

System Prompt thường được đặt ở đầu context và duy trì qua các lượt hội thoại.

VD:
    system_prompt = """
    You are a banking assistant.

    Rules:
    - Provide accurate information.
    - Never invent transaction data.
    - Use available tools to retrieve transaction details.
    - Protect customer information.
    """

4.2 Tool Definitions
Tool Definitions mô tả những công cụ mà LLM có thể sử dụng.

Mỗi Tool Definition đều tiêu tốn tokens.
Nếu bạn có 50 tools, nhưng câu hỏi hiện tại chỉ cần 2 tools, việc đưa cả 50 vào context là lãng phí.
Giải pháp: Dynamic Tool Selection - chỉ lựa chọn những tools cần thiết.

VD:
    tools = [
        {
            "name": "get_transaction",
            "description": "Retrieve transaction details",
            "parameters": {
                "transaction_id": "string"
            }
        },
        {
            "name": "get_account_balance",
            "description": "Retrieve account balance",
            "parameters": {
                "account_id": "string"
            }
        }
    ]

4.3 Retrieved Context
Đây là dữ liệu được lấy từ bên ngoài và đưa vào LLM.

VD:
    Documents từ Vector Database
    Nội dung từ website
    Source code
    Database records
    API responses

Trong RAG, Retrieved Context chính là phần kiến thức được truy xuất để bổ sung cho LLM.

4.4 Conversation History
Lịch sử hội thoại giúp LLM hiểu được ngữ cảnh trước đó.

Nếu không có Conversation History, LLM có thể không hiểu câu hỏi cuối cùng đang đề cập đến vấn đề gì.

Tuy nghiên, giữ toàn bộ lịch sử hội thoại sẽ khiến Context ngày càng lớn.

4.5 Few-shot Examples
Few-shot Examples là các ví dụ Input/Output được đưa vào context để hướng dẫn LLM cách thực hiện nhiệm vụ.

Khi nhận Input mới, LLM có thể dựa vào các ví dụ để tạo kết quả theo format mong muốn.

4.6 Generation Budget
Đây là lượng tokens dành riêng cho LLM tạo câu trả lời.

Nếu bạn sử dụng toàn bộ 128.000 tokens cho input, model sẽ không còn đủ không gian cho output.

Điểm cần nhớ: phải luôn dành 1 phần token budget cho Generation.

Tổng kết:
Context Engineering: thiết kế toàn bộ thông tin đưa vào LLM
Context Window: giới hạn tokens model có thể xử lý
Token Budget: phân bổ token cho từng thành phần
Loss-in-the-Middle: khó truy xuất thông tin ở giữa context dài
System Prompt: quy định hành vi của LLM
Tool Definitions: mô tả các công cụ LLM có thể sử dụng
Retrieved Context: dữ liệu được truy xuất từ bên ngoài
Conversation History: lịch sử hội thoại
Few-shot Examples: ví dụ hướng dẫn LLM
Generation Budget: Tokens dành cho câu trả lời


Làm thế nào để LLM duy trì được ngữ cảnh khi cuộc hội thoại ngày càng dài, nhưng không vượt quá Context Window?
Đây là nhiệm vụ của Context Compression và Memory Systems.

7. Context Compression
7.1 Context Compression là gì?
Context Compression là quá trình giảm lượng thông tin đưa vào Context Window nhưng vẫn cố gắng giữa lại những thông tin quan trọng đối với nhiệm vụ.

Ví dụ, người dùng trò chuyện với AI Assistant:

    User: I am building a Java Spring Boot application.

    Assistant: What database are you using?

    User: PostgreSQL.

    Assistant: What authentication method?

    User: JWT.

    Assistant: What is the problem?

    User: My login API returns 401.

    Assistant: Are you using Spring Security?

    User: Yes, Spring Security 6.


Sau nhiều lượt hội thoại, lịch sử có thể chứa hàng chục nghìn tokens.
Tuy nhiên. khi cần hỗ trợ sửa lỗi login API, LLM chủ yếu cần nhớ:
    Project:
    - Java Spring Boot
    - PostgreSQL
    - Spring Security 6
    - JWT authentication

    Current issue:
    - Login API returns 401

Chúng ta đã giảm lượng thông tin nhưng vẫn giữ được những dữ liệu quan trọng.

7.2 Ba phương pháp Context Compression
A. Truncation
Truncation là cắt bỏ 1 phần Context, thường là những thông tin cũ nhất.

VD:
Original History: 
    Message 1: Hello.
    Message 2: How are you?
    Message 3: I am building a Java project.
    Message 4: I use PostgreSQL.
    Message 5: My login API returns 401.

Sau Truncation:
    Message 3: I am building a Java project.
    Message 4: I use PostgreSQL.
    Message 5: My login API returns 401.

Ưu điểm:
    đơn giản
    nhanh
    không cần gọi LLM để tóm tắt

Nhược điểm:
    có thể mất thông tin quan trọng
    không hiểu được mức độ quan trọng của từng Message
    có thể mất thông tin cần thiết nằm ở đầu hội thoại

B. Summarization
Summarization là sử dụng LLM để tóm tắt lịch sử hội thoại thành 1 nội dung ngắn hơn.

VD:
Origin:
    User: I am building an e-commerce application.
    User: The backend uses Spring Boot.
    User: The frontend uses ReactJS.
    User: The database is MySQL.
    User: I use JWT for authentication.
    User: I want to implement Google Login.
    User: I also need role-based authorization.

Summarized:
    Project: E-commerce application.

    Tech Stack:
    - Backend: Spring Boot
    - Frontend: ReactJS
    - Database: MySQL

    Authentication:
    - JWT
    - Planning Google Login

    Authorization:
    - Role-based access control

Ưu điểm:
    giữ được ý nghĩa tổng thể
    giảm lượng tokens
    có thể loại bỏ thông tin trùng lặp

nhược điểm:
    có thể bỏ sót chi tiết
    có thể làm sai lệch thông tin khi tóm tắt
    tốn thêm chi phí và thời gian gọi LLM

C. Sliding Window 
Sliding Window là kỹ thuật chỉ giữ lại 1 số lượng Message gần nhất trong Context.

Ưu điểm:
    dễ triển khai
    context có kích thước tương đối ổn định
    giữ được thông tin gần nhất

Nhược điểm:
    có thể mất thông tin quan trọng từ những Message cũ
    không hiểu ngữ nghĩa hoặc mức độ liên quan của Message

7.3 So sánh 3 phương pháp
Tiêu chí	    Truncation	    Summarization	    Sliding Window
Cách hoạt động	Cắt bỏ	        Tóm tắt	            Giữ N messages gần nhất
Giữ ý nghĩa	    Không đảm bảo	Tương đối tốt	    Giữ nguyên phần còn lại
Chi phí LLM	    Không bắt buộc	Có	                Không bắt buộc
Triển khai	    Dễ	            Trung bình	        Dễ
Rủi ro	        Mất thông tin	Sai lệch tóm tắt	Mất thông tin cũ

Engineering Insight: trong ứng dụng thực tế, bạn có thể kết hợp cả 3 phương pháp thay vì chỉ sử dụng 1 phương pháp.

VD:
    Sliding Window để giữ các Message gần nhất
    Summarization để lưu thông tin từ các cuộc hội thoại cũ
    Truncation để loại bỏ những dữ liệu không cần thiết


8. Các chiến lược Context Compression nâng cao
8.1 Relevance Filtering
Relevance Filtering là quá trình đánh giá mức độ liên quan của thông tin đối với câu hỏi hiện đại, sau đó loại bỏ những thông tin không cần thiết.

Kỹ thuật này đặc biệt quan trọng trong RAG.

Ví dụ:
    Người dùng hỏi:
    How does JWT authentication work in Spring Security?

Hệ thống RAG tìm được 5 documents:
Document	Nội dung	                    Relevance
D1	        JWT Authentication	            0.95
D2	        Spring Security Filter Chain	0.92
D3	        PostgreSQL Indexing	            0.15
D4	        Password Encryption	            0.75
D5	        ReactJS Components	            0.10

Giả sử Threshold = 0.70.
Hệ thống chỉ giữ lại:
    - D1: 0.95
    - D2: 0.92
    - D4: 0.75

Có nhiều cách tính Relevance Socre:
    Keyword Matching: so sánh từ khóa giữa Query và Document
    Semantic Similarity: sử dụng Embeddings để đo độ tương đồng ngữ nghĩa
    Cross-Encoder Reranking: dùng model để đánh giá trực tiếp mức độ liên quan giữa Query và Document

Trong thực tế, Semantic Similarity kết hợp Reranking thường hữu ích hơn việc chỉ so sánh từ khóa.

Lưu ý: Không nên chọn Threshold tùy tiện. Nếu Threshold quá cao, hệ thống có thể loại bỏ cả tài liệu thực sự cần thiết.

8.2 Tool Pruning
Tool Pruning là quá trình loại bỏ những Tool Definitions không cần thiết khỏi Context.

Hãy tưởng tượng bạn xây dựng một AI Agent có 50 tools:
- 10 tools liên quan đến Code.
- 10 tools liên quan đến Database.
- 10 tools liên quan đến Email.
- 10 tools liên quan đến Calendar.
- 10 tools liên quan đến Web Search.

Người dùng hỏi:
Find the bug in my login function.

LLM chỉ cần những công cụ liên quan đến Code.

Không cần đưa các công cụ Calendar hay Email vào Context.

Lợi ích: 
    Giảm số lượng Tokens
    giảm chi phí API
    Giúp model tập trung vào các công cụ phù hợp
    Giảm nguy cơ lựa chọn nhầm tool

8.3 Recursive Summarization
Recursive Summarization là kỹ thuật tóm tắt theo nhiều cấp độ.

Thay vì đưa 1 tài liệu dài trực tiếp vào LLM, chúng ta chia nhỏ tài liệu, tóm tắt từng phần rồi tiếp tục tổng hợp các bản tóm tắt.

Ví dụ thực tế:
- Bước 1: Chia tài liệu thành 6 sections.
- Bước 2: Tóm tắt từng section.
- Bước 3: Kết hợp 6 bản tóm tắt.
- Bước 4: Tạo bản tóm tắt cuối cùng.

Ưu điểm:
    xử lý được tài liệu rất dài
    giảm lượng Tokens
    dễ quán lý tài liệu theo từng phần

Nhược điểm:
    thông tin chi tiết có thể bị mất qua nhiều cấp độ tóm tắt
    các bản tóm tắt có thể tích lũy sai lệch
    cần thiết kế cấu trúc summary phù hợp

Engineering Insight: nếu cần trả lời câu hỏi về 1 chi tttieets cụ thể trong tài liệu 50 trang, không enen chỉ dựa vào bản tóm tắt 500 tokens. Hãy kết hợp Summary với Retrieval để lấy lại nội dung gốc khi cần.


9. Memory Systems - hệ thống bộ nhớ của AI
Giúp AI Assistant hoặc AI Agent có khả năng duy trì thông tin qua nhiều lượt hội thoại.

9.1 Memory Systems là gì?
Memory Systems là cơ chế giúp AI lưu trữ, quản lý và truy xuất thông tin đã biết để sử dụng trong hiện tại và tương lai.

AI không cần yêu cầu người dùng cung cấp lại tất cả thông tin.

9.2 Ba loại Memory chính
- Short-term Memory
- Long-term Memory
- Episodic Memory

9.3 Short-term Memory (STM)
Short-term Memory là bộ nhớ ngắn hạn, chứa thông tin trong cuộc hội thoại hiện tại.

Short-term Memory thường được lưu trực tiếp trong Conversation Context.

Đặc điểm:
    phạm vi: cuộc hội thoại hiện tại
    dữ liệu: các messages gần đây và trạng thái đang làm việc
    vòng đời: thường kết thúc hoặc được chuyển đổi khi phiên hội thoại kết thúc
    quản lý: Sliding Window, Truncation, Summarization

VD: Conversation History trong ChatGPT chính là một hình thức thông tin phục vụ Short-term Memory.

9.4 Long-term Memory (LTM)
Long-term Memory là bộ nhớ dài hạn, lưu trữ những thông tin có giá trị qua nhiều phiên hội thoại.

Khi bắt đầu một cuộc hội thoại mới, hệ thống có thể truy xuất những thông tin phù hợp và đưa chúng vào Context.

Đặc điểm:
    phạm vi: nhiều cuộc hội thoại
    Dữ liệu: Preferences, facts, project information 
    vòng đời: có thể tồn tại lâu dài
    quản lý: Database, files hoặc các hệ thống lưu trữ khác

Một số cách triển khai:
Storage	        Mục đích
PostgreSQL	    Lưu facts và preferences có cấu trúc
Redis	        Lưu dữ liệu truy cập nhanh
JSON / Markdown	Lưu thông tin đơn giản
Vector Database	Truy xuất thông tin theo ngữ nghĩa

Ví dụ, một file MEMORY.md:
    # User Preferences

    - Preferred language: Vietnamese
    - Wants step-by-step explanations

    # Project

    - Backend: Spring Boot
    - Database: PostgreSQL
    - Frontend: ReactJS

Khi Agent khởi động, nó có thể đọc file này để lấy thông tin cần thiết.

9.5 Episodic Memory
Episodic Memory lưu lại những sự kiện hoặc trải nghiệm cụ thể trong quá khứ.

VD:
    Episode 1:

    Date: December 20

    Task: Debug Spring Security.

    Problem:
    Login API returned 401.

    Cause:
    JWT authentication filter was not configured correctly.

    Solution:
    Fixed the filter chain configuration.


Sau đó, vào ngày khác, người dùng gặp vấn đề tương tự:
    User: My Spring Boot login API returns 401 again.

Hệ thống có thể truy xuất Episode 1 để tìm kinh nghiệm xử lý trước đó.

Đặc điểm:
    lưu lại sự kiện cụ thể
    có thông tin về thời gian và hoàn cảnh
    có thể chứa vấn đề, nguyên nhân và cách giải quyết
    thường được truy xuất bằng Embeddings và Semantic Similarity

9.6. So sánh ba loại Memory

Tiêu chí	Short-term	                    Long-term	                    Episodic
Mục đích	Nhớ cuộc hội thoại hiện tại	    Nhớ thông tin lâu dài	        Nhớ sự kiện quá khứ
Dữ liệu	    Recent messages	                Facts, preferences	            Experiences
Phạm vi	    Session	                        Nhiều sessions	                Nhiều sessions
Truy xuất	Trực tiếp	                    Theo key hoặc semantic search	Theo sự tương đồng
Ví dụ	    Câu hỏi trước đó	            User thích Python	            Đã sửa lỗi JWT

Short-term: What are we talking about now? - Current conversation
Long-term: What do we know about the user or project? - User and project fcts
Episodic: What happened in the past? - Past debugging experiences

Lưu ý: không phải lúc nào cũng cần đưa cả 3 loại Memory vào Context. Hệ thống nên chỉ lấy những thông tin liên quan đến nhiệm vụ hiện tại.


10. Dynamic Context Assembly
10.1 Dynamic Context Assembly là gì?
Dynamic Context Assembly là quá trình xây dựng Context một cách linh hoạt dựa trên câu hỏi hiện tại, thay vì sử dụng 1 Context cố định cho mọi yêu cầu.

Context được xây dựng lại tùy theo từng câu hỏi.

Dynamic Context Assembly giúp tiết kiệm tài nguyên và tăng chất lượng thông tin đưa vào LLM.

10.2 Quy trình 6 bước
Classify Query Intent
    Xác định mục đích của câu hỏi: Code, Research, Email, Calendar, Data,...
Select Relevant Tools
    Chỉ chọn các tools cần thiết cho nhiệm vụ
Retrieve Relevant Documents
    Truy xuất tài liệu phù hợp, không lấy 1 tập documents cố định
Include Relevant History
    chọn những lượt hội thoại có liên quan
Add Few-shot Examples
    Chọn các ví dụ phù hợp với loại nhiệm vụ
Order by Importance
    Đặt thông tin quan trọng ở vị trí phù hợp trong Context

10.3 Ví dụ thực tế
Bạn xây dựng một AI Assistant hỗ trợ Software Engineer.

Người dùng hỏi:
    Find the bug in my Spring Boot authentication service.

Hệ thống sẽ xử lý:
Bước	Hành động
1	    Intent = Code / Debug
2	    Chọn read_file, search_code, run_command
3	    Retrieve tài liệu Spring Security, JWT
4	    Lấy lịch sử liên quan đến authentication
5	    Thêm ví dụ Debugging
6	    Sắp xếp Context theo mức độ quan trọng

Kết quả: LLM nhận được 1 Context tập trung vào vấn đề Authentication thay vì phải xử lý tất cả thông tin trong hệ thống.

11. Ứng dụng Context Engineering trong thực tế
11.1 Claude Code - AI Coding Agent
Claude Code không đưa toàn bộ codebase vào Context ngay từ đầu.
Thay vào đó:
    System Prompt chứa các quy tắc hoạt động
    Tool Definitions cung cấp khả năng thao tác
    khi cần đọc file, nội dung file được đưa vào Context
    Khi cần tìm kiếm, kết quả tìm kiếm được bổ sung
    lịch sử cũ có thể được tóm tắt
    CLAUDE.md cung cấp thông tin dự án lâu dài

Đây là ví dụ về Context được quản lý theo nhu cầu.

11.2 Cursor - AI Code Editor
Cursor có thể index codebase và sử dụng Embeddings để tìm những đoạn code liên quan đến câu hỏi.

Ví dụ:

Bạn có một codebase gồm 500.000 dòng code.

Thay vì đưa toàn bộ code vào LLM, hệ thống tìm các đoạn code liên quan và chỉ đưa một số đoạn phù hợp vào Context.

Đây là mô hình:
    Index -> Retrieve -> Context

11.3 RAG as Context Engineering
RAG không đơn thuần là một kỹ thuật tìm kiếm tài liệu.

Mục tiêu cuối cùng của RAG là đưa đúng thông tin vào Context Window tại đúng thời điểm.

RAG Pipeline
    Documents
    Chunking
    Embeddings
    Retrieval + Reranking
    Context Window
    LLM Generation

Các kiến thức đã học kết nối với nhau:
    Tokenizer: đếm và xử lý tokens
    Embeddings: biểu diễn dữ liệu thành Vector
    Retrieval: tìm kiếm dữ liệu liên quan
    Rerankinng: xếp hạng kết quả
    Context Engineering: quyết định dữ liệu nào vào Context
    Prompt Engineering: hướng dẫn LLM xử lý Context

Tổng kết:
Context Window: giới hạn tokens của Model
Token budget: phân bổ tokens
Loss-in-the-Middle: vấn đề vị trí thông tin
Context Compresstion: giảm lượng thông tin
Truncation: cắt bỏ thông tin
Summarization: tóm tắt thông tin
Sliding Window: giữ các Message gần nhất
Relevance Filtering: lọc thông tin liên quan
Tool Pruning: loại bỏ tools không cần thiết
Recursive Summarization: tóm tắt nhiều cấp
Shot-term Memory: bộ nhớ phiên hiện tại
Long-term Memory: bộ nhớ dài hạn
Episodic Memory: bộ nhớ sự kiện
Dynamic Context Assembly: xây dựng Context theo từng Query 
