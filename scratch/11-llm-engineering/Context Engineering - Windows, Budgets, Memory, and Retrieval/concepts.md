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

