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


