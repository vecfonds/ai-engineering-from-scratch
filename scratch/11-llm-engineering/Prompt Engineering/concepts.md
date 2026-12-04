Khi xây dựng ứng dụng sử dụng LLM, bạn cần biết cách giao tiếp với mô hình để nhận được kết quả chính xác, nhất quán và có thể kiểm soát.


1. Tổng quan về Prompt Engineering
1.1 Prompt Engineering là gì?
Prompt Engineering (kỹ thuật thiết kế câu lệnh) là quá trình thiết kế và tối ưu hóa các chỉ dẫn đầu vào (prompt) để hướng dẫn LLM tạo ra kết quả mong muốn.

Điểm quan trọng:
Cùng 1 Model, cùng 1 nhiệm vụ nhưng chất lượng đầu ra có thể khác nhau đáng kể tùy thuộc vào cách thiết kế prompt.

1.2 Tại sao AI Engineer cần Prompt Engineering?
Khi xây dựng 1 ứng dụng AI, chúng ta thường không chỉ gửi câu hỏi trực tiếp đến LLM.
Nếu không thiết kế Prompt tốt, LLM có thể trả lời lan man, bỏ sót tiêu chí hoặc đưa ra kết luận thiếu căn cứ.
Prompt Engineering giúp chúng ta kiểm soát tốt hơn hành vi và đầu ra của LLM.

2. Anatomy of a Prompt - cấu trúc của Prompt
Một LLM API Call có thể sử dụng 3 thành phần:
    System Message: định nghĩa vai trò, quy tắc và giới hạn hành vi của LLM
    User Message: Yêu cầu hoặc nhiệm vụ cụ thể mà người dùng gửi đến
    Assistant Prefill (Optional): cung cấp 1 phần nội dung đầu ra để định hướng cách mô hình tiếp tục sinh văn bản

2.1 System Message
System Message là nơi định nghĩa các quy tắc và hành vi mà LLM cần tuân thủ trong quá trình thực hiện nhiệm vụ.

VD:
    You are an AI tutor specializing in Python.

    Rules:
    - Explain concepts clearly.
    - Use simple examples.
    - Avoid unnecessary technical jargon.
    - If you don't know something, say so.

Ở đây, chúng ta thiết lập:
Thành phần      Ý nghĩa
Identity        AI tutor
Domain          Python
Behavior        Giải thích rõ ràng
Constraints     Tránh thuật ngữ không cần thiết
Fallback        Không biết thì phải nói không biết

Quan trọng: System Message không đơn thuần là 1 câu mô tả vai trò. Nó còn là nơi thiết lập các quy tắc vận hành cho ứng dụng AI.

2.2 User Message
User Message là yêu cầu cụ thể mà người dùng gửi đến LLM.

VD:
    Explain Python decorators
    using a simple example.

Khi kết hợp với System Message ở trên, LLM sẽ hiểu rằng:
    nÓ đang đóng vai trò gia sư Python
    nó cần giải thích Decorators
    nó phải sử dụng ví dụ đơn giản
    nó nên tránh thuật ngữ phức tạp không cần thiết

Trong ứng dụng thực tế, User Message thường thay đổi liên tục theo từng yêu cầu của người dùng, còn System Message thường được giữ ổn định trong một phiên hoặc một luồng xử lý.

2.3 Assistant Prefill
Assistant Prefill nghĩa là chúng ta cung cấp 1 phần nội dung bắt đầu của câu trả lời để định hướng LLM tiếp tục sinh nội dung.

VD, muốn LLM tạo JSON:
    Assistant:
    {
    "name":

Mô hình sẽ tiếp tục sinh phần còn lại.

Tuy nhiên, cần phân biệt:
    Prefill: định hướng nội dung bắt đàu của đầu ra
    Structured Outputs: sử dụng cơ chế định dạng có cấu trúc để ràng buộc đầu ra theo schema.

Trong các ứng dụng sử dụng OpenAI API, Structured Outputs thường là lựa chọn phù hợp khi cần đảm bảo kết quả tuân thủ JSON Schema.

Có thể hình dung:
        LLM nhần đầu vào
            System: bạn là gia sư Python, giải thích rõ ràng và sử dụng ví dụ đơn giản
            User: Explain Python decorators
        
        LLM xử lý và sinh câu trả lời

        Assistant: Python decorators are a way to modify the behavior of a function without changing its original code...


3. Role Prompting - Kỹ thuật xác định vài trò cho LLM
3.1 Role Prompting là gì?
Role Prompting là kỹ thuật chỉ định 1 vai trò (Role) hoặc 1 danh tính (Identity) cho LLM để định hướng cách mô hình xử lý yêu cầu và tạo câu trả lời.

3.2 Tại sao Role Prompting có tác dụng?
LLM được huấn luyện dựa trên lượng lớn văn bản từ nhiều lĩnh vực khác nhau.
Trong quá trình huấn luyện, mô hình ohjc được các mối quan hệ giữa:
    ngôn ngữ
    kiến thức chuyên ngành
    phong cách viết
    cách giải thích
    cách trình bày thông tin

Khi bạn cung cấp 1 vai trò, bạn đang đưa thêm ngữ cảnh để mô hình lựa chọn cách phản hồi phù hợp hơn.

Lưu ý: Role Prompting không cung cấp thêm kiến thức thực tế cho mô hình, cũng không biến mô hình thành chuyên gia thực sự. Nó chủ yếu định hướng cách sử dụng kiến thức và cách trình bày.

3.3 Các loại Role thường gặp
Role                Ứng dụng
Expert              phân tích chuyên sâu
Teacher/Tutor       Giải thích và giảng dạy
Software Engineer   Giải thích và review code
Data Analyst        Phân tích dữ liệu
Technical Writer    Viết tài liệu kỹ thuật
Intervewer          Mô phỏng phỏng vấn
Product Manager     phân tích yêu cầu sản phẩm

Trong thực tế, bạn sử dụng Role Prompting để xây dựng nhiều chức năng AI khác nhau.

VD, trong ứng dụng PkKemis:
    You are an experienced Vietnamese
    high-school Chemistry teacher.

    Your task is to help students understand
    Chemistry concepts.

    Rules:
    - Explain concepts step by step.
    - Use examples from everyday life.
    - Adjust explanations to grade 12 level.
    - Never invent scientific facts.

Đây chính là cách định nghĩa hành vi của AI Tutor.

3.4 Kết hợp nhiều Role và Context
Role giúp định hướng cách suy nghĩ và trình bày.
Context và Requirements mới cung cấp những thông tin cụ thể để giải quyết nhiệm vụ.

4. Instruction Clarity - Làm rõ yêu cầu
4.1 Instruction Clarity là gì?
Instruction Clarity (độ rõ ràng của chỉ dẫn) là kỹ thuật diễn đạt yêu cầu 1 cách cụ thể, rõ ràng và không mơ hồ để LLM hiểu chính xác nhiệm vụ cần thực hiện.

Nguyên tắc:
    Specific beats vague - yêu cầu cụ thể tốt hơn yêu cầu chung chung.

4.2 Năm nguyên tắc viết Instruction rõ ràng
4.2.1 Specify the Format - xác định định dạng
Cho LLM biết bạn muốn kết quả được trình bày như thế nào.

4.2.2 Specify the Length - Xác định độ dài
cho LLM biết giới hạn độ dài đầu ra.
Điều này đặc biệt hữu ích khi xây dựng API cần đầu ra nhất quán.

4.2.3 Specify the Audience - xác định đối tượng đọc
Cùng 1 kiến thức nhưng đối tượng khác nhau sẽ cần cách giải thích khác nhau.

4.2.4 Specify What to Include AND Exclude
Đây là cách keiemr soát phạm vi nội dung.
Bạn không chỉ nói LLM cần làm gì mà còn nói rõ những gì không cần làm.

4.2.5 Give a Concrete Example - cung cấp ví dụ cụ thể
Đôi khi diễn đạt bằng ngôn ngữ không đủ để mô tả chính xác kết quả mong muốn.
Ví dụ đầu ra giúp LLM hiểu rõ cấu trúc và phong cách bạn mong muốn.
Kỹ thuật sử dụng các ví dụ đầu vào và đầu ra như vậy còn có tên riêng là Few-Shot Prompting. 

5. Output Format Control - Kiểm soát định dạng đầu ra
5.1 Output Format Control là gì?
là kỹ thuật hướng dẫn LLM trả về kết quả theo 1 cấu trúc hoặc định dạng cụ thể thay vì để mô hình tự do tạo văn bản.

5.2 Các định dạng phổ biến
A. JSON
JSON thường được sử dụng khi LLM cần giao tiếp với Backend hoặc các thành phần khác trong hệ thống.

B. XML
XML cho phép phân chia nội dung thành những vùng có cấu trúc rõ ràng.
XML cũng thường được sử dụng để phân tách các thành phần trong Prompt, đặc biệt khi xây dựng các ứng dụng với Claude.

C. Markdown
Markdown phù hợp với nội dung dành cho con người đọc.

D. Numbered List
Khi cần số lượng mục chính xác

E. Delimiter Patterns
Delimiter là các ký hiệu dùng để phân tách những phần khác nhau trong nội dung.

Việc sử dụng delimiter giúp phân biệt dữ liệu đầu vào và các vùng nội dung cần xử lý.

Lưu ý quan trọng: Yêu cầu JSON trong Prompt thông thường không đảm bảo JSON hợp lệ. Nếu ứng dụng cần đầu ra đáng tin cậy, hãy sử dụng Structured Outputs hoặc JSON Schema khi API hỗ trợ, sau đó vẫn kiểm tra dữ liệu ở Backend.