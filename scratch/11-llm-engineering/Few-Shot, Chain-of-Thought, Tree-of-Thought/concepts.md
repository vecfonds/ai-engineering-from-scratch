Few-Shot Prompting: cung cấp ví dụ để LLM học theo mẫu
Chain-of-Thought (CoT): chia bài toán thành các bước suy luận
Self-Consistency: tạo nhiều hướng giải quyết rồi chọn kết quả nhất quán
Tree-of-Thought (ToT): khám phá nhiều nhánh suy luận và chọn nhánh tốt hơn
React: kết hợp suy luận với hành động, chẳng hạn gọi API hoặc tìm kiếm thông tin

1. Zero-Shot là gì?
Zero-Shot nghĩa là yêu cầu LLM thực hiện 1 nhiệm vụ mà không cung cấp ví dụ minh họa.
VD: xây dựng 1 ứng dụng phân loại cảm xúc bình luận.
    Classify the sentiment of this review.

    Review: "The food was delicious and the service was excellent."

    Return one of:
    - Positive
    - Negative
    - Neutral

LLM sẽ tự hiểu yêu cầu và trả lời:
    Positive

Ở đây, bạn chỉ cung cấp:
    - Nhiệm vụ cần thực hiện.
    - Dữ liệu đầu vào.
    - Yêu cầu về kết quả đầu ra.
Không có ví dụ nào để LLM bắt chước.

2. Few-Shot Prompting là gì?
Few-Shot nghĩa là cung cấp 1 số ví dụ đầu vào và đầu ra trước khi đưa ra yêu cầu thực tế.


So sánh
Tiêu chí	        Zero-Shot	    Few-Shot
Ví dụ mẫu	        Không	        Có
Prompt	            Ngắn	        Dài hơn
Chi phí token	    Thấp	        Cao hơn
Học theo format	    Tự suy ra	    Dựa vào ví dụ
Tác vụ phức tạp	    Có thể hạn chế	Thường hữu ích hơn

Khi nào sử dụng?
    Zero-Shot: câu hỏi đơn giản, nhiệm vụ phổ biến, không cần format đặc biệt
    Few-Shot: phân loại dữ liệu, trích xuất thông tin, xử lý domain chuyên biệt hoặc yêu cầu output theo 1 cấu trúc nhất định

Lưu ý: Few-Shot không phải fine-tuning. Bạn không cập nhật trọng số của model. Bạn chỉ đưa ví dụ vào Context Window để model sử dụng trong lần inference đó.

3. Example Selection - cách chọn ví dụ Few-Shot
Không phải cứ cung cấp nhiều ví dụ là kết quả sẽ tốt hơn.

Giả sử bạn xây dựng AI phân loại câu hỏi của khách hàng cho hệ thống Banking.

Có 3 nhóm:
    - PAYMENT: Câu hỏi về thanh toán.
    - ACCOUNT: Câu hỏi về tài khoản.
    - CARD: Câu hỏi về thẻ ngân hàng.

Người dùng nhập:
    I cannot withdraw money from my account using my debit card.

Bạn cần chọn các ví dụ để LLM hiểu cách phân loại.

3.1 Semantic Similarity - độ tương đồng ngữ nghĩa
Chọn những ví dụ có ý nghĩa gần với câu hỏi đầu vào.

VD:
Example	    Nội dung	                    Label
1	        My debit card is not working	CARD
2	        I cannot transfer money	        PAYMENT
3	        How can I reset my password?	ACCOUNT
4	        My card was declined at ATM	    CARD
5	        How do I check my balance?	    ACCOUNT

Trong hệ thống thực tế, bạn có thể dùng Embedding để chuyển câu hỏi thành vector, sau đó tìm những ví dụ gần nhất bằng Cosine Similarity.
                        A.B
    Similarity(A,B)=-----------
                    ||A|| ||B||

Trong đó:
    A: Vector của câu hỏi người dùng
    B: vector của 1 ví dụ
    Kết quả càng gần 1 thì 2 vector càng cùng hướng

Đây chính là nền tảng của Semantic Example Selection

3.2 Label Diversity - Đa dạng nhãn
Không nên chỉ cung cấp những ví dụ thuộc 1 nhãn.

3.3 Difficulty Matching - tương đồng về độ khó
Ví dụ cũng nên có độ phức tạp tương đương với dữ liệu thực tế.
Nếu đầu vào là 1 câu hỏi phức tạp có nhiều vấn đề, không nên chỉ sử dụng những ví dụ cực kỳ đơn giản.

3.4 Nên sử dụng bao nhiêu examples?
- Dưới 3: Có thể chưa đủ thông tin để nhận diện pattern.
- 3–5: Là điểm khởi đầu hợp lý cho nhiều tác vụ.
- Trên 5: Có thể xuất hiện diminishing returns (lợi ích tăng thêm giảm dần).

Đây không phải quy tắc cố định. Số lượng tối ưu cần được kiểm tra bằng thực nghiệm.

Điểm quan trọng: Chất lượng ví dụ thường quan trọng hơn số lượng ví dụ.

4. Chain-of-Thought (CoT)
4.1 CoT là gì?
Chain-of-Thought là kỹ thuật prompting nhằm khuyến khích LLM xử lý 1 bài toán thông qua các bước trung gian thay vì chỉ đưa ra kết quả cuối cùng.

4.2 Tại sao CoT có thể cải thiện kết quả?
LLM hoạt động bằng cách dự đoán token tiếp theo dựa trên Context hiện tại.
Khi sử dụng CoT, các token trung gian được sinh ra sẽ trở thành 1 phần Context cho những token tiếp theo.

Mỗi bước tạo thêm thông tin để model tiếp tục xử lý.

Có thể hiểu CoT như việc cho LLM 1 tờ giấy nháp để giải quyết bài toán nhiều bước.

Lưu ý: Đây là cách giải thích trực quan về cơ chế tính toán qua token, không có nghĩa mọi bước suy luận được sinh ra đều đúng hoặc phản ánh chính xác quá trình xử lý nội bộ của model.

4.3 Hai loại CoT
A. Zero-Shot CoT
Không cần cung cấp ví dụ. Chỉ cần thêm câu kích hoạt:
    Let's think step by step.

B. Few-Shot CoT
Cung cấp ví dụ kèm theo các bước giải thích.
Khác biệt chính: Few-Shot CoT cho LLM thấy cả ví dụ lẫn cách trình bày quá trình giải quyết.

4.4. Khi nào không nên dùng CoT?
- Câu hỏi đơn giản: Thủ đô của Pháp là gì?
- Phân loại một câu đơn giản.
- Tác vụ yêu cầu phản hồi nhanh.
- Tác vụ có hàng nghìn request mỗi giây mà không cần suy luận phức tạp.

Vì CoT có thể làm tăng số lượng output token, latency và chi phí.

Lưu ý với Reasoning Models: Những model có khả năng suy luận tích hợp đã thực hiện reasoning nội bộ. Không nhất thiết phải thêm câu Let's think step by step vào mọi prompt. Bạn nên tập trung vào việc xác định nhiệm vụ, cung cấp dữ liệu, ràng buộc và định dạng kết quả.

5. Self-Consistency - nhiều hướng suy luận, một kết quả
5.1 Vấn đề của CoT
CoT có 1 hạn chế: nếu model suy luận sai ở 1 bước, những bước tiếp theo có thể tiếp tục dựa trên giả định sai đó.

5.2 Self-Consistency hoạt động như nào?
Quy trình:
    1. Nhận bài toán đầu vào
    2. gửi cùng 1 Prompt nhiều lần đến LLM
    3. Sử dụng Temperature lớn hơn 0 để tạo ra những hướng suy luận khác nhau
    4. Trích xuất câu trả lời cuối cùng của mỗi lần
    5. Đếm số phiếu của từng đáp án
    6. Chọn đáp án có số phiếu cao nhất

5.3 Temperature có vai trò gì?
Temperature được sử dụng để tạo ra sự đa dạng giữa các lần sinh output.
    Temperature=0: output thường ít biến động hơn
    Temperature=0.7: có nhiều khả năng tạo ra các hướng trả lời khác nhau
    Temperature quá cao: Output có thể thiếu ổn định

6. Tree-of-Thought (ToT)
6.1 ToT là gì?
Chain-of-Thought đi theo 1 hướng suy luận tuần tự.
Tree-of-Thought mở rộng ý tưởng này bằng cách cho LLM khám phá nhiều hướng giải quyết khác nhau, đánh giá từng hướng và tiếp tục phát triển những hướng có tiềm năng.

6.2 Ba thành phần của Tree-of-Thought
- Thought Generation - tạo các hướng suy luận
LLM tạo ra nhiều phương pháp giải quyết.
VD: bạn muốn xây dựng 1 ứng dụng học TA.
LLM đề xuất:
    A: Flashcard Learning
    B: AI Conversation
    C: IELTS Practice System

- State Evaluation - đánh giá các hướng
LLM hoặc bộ đánh giá khác chấm điểm từng phương án.
Ví dụ:
Ý tưởng	        Điểm
Flashcard	    0.6
AI Conversation	0.9
IELTS Practice	0.8

- Search Algorithm - thuật toán tìm kiếm
Tiếp tục mở rộng các nhánh có điểm tốt, loại bỏ các nhánh không tiềm năng.
Hai phương pháp phổ biến:
    BFS (Breadth-First Search): tìm kiếm theo chiều rộng
    DFS (Depth-First Search): tìm kiếm theo chiều sâu

6.3 Khi nào sử dụng ToT?
phù hợp với:
    Planning: lập kế hoạch phức tạp
    Puzzle Solving: giải câu đố
    Creative Problem Solving: giải quyết vấn dề sáng tạo có nhiều ràng buộc

không phù hợp với tác vụ đơn giản vì mỗi nhánh có thể cần thêm 1 lần gọi LLM.

Một số bài toán có không gian tìm kiếm rộng, khám phá nheieuf nhánh có thể hiệu quả hơn 1 chuỗi suy luận tuyến tính.


7. ReAct - Reasoning + Acting
7.1 ReAct là gì?
ReAct = Reasoning + Acting
Thay vì chỉ suy luận và đưa ra câu trả lời, LLM có thể thực hiện hành động thông qua Tools.

VD: người dùng hỏi:
    What is the population of the country where the Eiffel Tower is located?

LLM cần:
    1. Xác định Eiffel Tower nằm ở quốc gia nào
    2. tìm kiếm thông tin
    3. nhận kết quả từ công cụ
    4. tiếp tục xử lý
    5. trả lời người dùng


7.2 Thought - Action - Observation
Thought: tôi cần xác định quốc gia có Eiffel Tower
Action: Gọi Search Tool để tìm Eiffel Tower location
Observation: Tool trả về: Paris, France
Thought: đã biết quốc gia là France. Bây giờ cần tìm dân số
Action + Observation: gọi công cụ tìm dân số France và nhận kết quả
Final Answer: trả lời người dùng dựa trên dữ liệu đã thu thập

7.3 ReAct khác CoT như thế nào?
CoT	                                ReAct
Suy luận theo các bước	            Suy luận và hành động
Không bắt buộc dùng Tools	        Có thể gọi Tools
Dựa vào thông tin trong Context	    Có thể lấy dữ liệu bên ngoài
Giải toán, phân tích	            Search, API, Database, Calculator

ReAct không phải một framework. Nó là một pattern thiết kế cách LLM phối hợp giữa suy luận và sử dụng công cụ.


8. Structured Prompting
Khi prompt ngày càng phức tạp, bạn cần tổ chức nội dung thành các phần rõ ràng.
Có 3 cách phổ biến

8.1 XML Tags
    <context>
    You are reviewing a pull request.
    The codebase uses TypeScript and React.
    </context>

    <task>
    Review the code for bugs and security issues.
    </task>

    <code>
    {code_content}
    </code>

    <output_format>
    List each issue with:
    - File
    - Line
    - Severity
    - Description
    </output_format>

Mục đích:
    Phân biệt Context và Task
    phân biệt Input và Output Format
    giúp model hiểu ranh giới giữa các thành phần

8.2 Markdown Headers
    ## Role
    Senior Backend Engineer.

    ## Task
    Review this API endpoint.

    ## Input
    {api_code}

    ## Rules
    - Focus on security vulnerabilities.
    - Identify potential bugs.
    - Suggest remediation.

8.3 Delimiters
    ---INPUT---
    {user_text}
    ---END INPUT---

    ---INSTRUCTIONS---
    Summarize the input in 3 bullet points.
    ---END INSTRUCTIONS---

Cả 3 cacshy đều giúp tổ chức Prompt. Không có 1 định dạng nào luôn tốt nhất trong mọi model và mọi tác vụ.


9. Prompt Chaining
9.1 Prompt Chaining là gì?
Đây là kỹ thuật chia 1 nhiệm vụ phức tạp thành nhiều Prompt liên tiếp.
Output của Prompt trước trở thành input của Prompt tiếp theo.

Ví dụ: Xây dựng AI phân tích CV và đề xuất công việc.
Input: CV của ứng viên

Prompt 1 – Information Extraction
Trích xuất kỹ năng, kinh nghiệm, học vấn.

Prompt 2 – Candidate Analysis
Phân tích điểm mạnh, điểm yếu và mức độ phù hợp.

Prompt 3 – Job Recommendation
Đề xuất các vị trí phù hợp.

Final Output
Danh sách công việc phù hợp cùng lý do.

9.2 Tại sao cần Prompt Chaining?
- mỗi bước có nhiệm vụ nhỏ và rõ ràng
- có thể kiểm tra output sau từng bước
- có thể sử dụng model khác nhau cho từng bước
- dễ debug khi kết quả không chính xác

VD:
    Model rẻ xử lý extraction
    Model mạnh xử lý Analysis
    Model phù hợp xử lý Recommendation

Đây là một kỹ thuật rất hữu ích khi xây LLM Application trong thực tế.


Tổng hợp các kỹ thuật
Kỹ thuật	            Ý tưởng chính	                Trường hợp sử dụng
Zero-Shot	            Chỉ đưa yêu cầu	                Tác vụ đơn giản
Few-Shot	            Cung cấp ví dụ	                Classification, Extraction
CoT	                    Suy luận nhiều bước	            Bài toán phức tạp
Self-Consistency	    Nhiều lần suy luận, bỏ phiếu	Tăng độ ổn định
ToT	                    Khám phá nhiều nhánh	        Planning, Puzzle
ReAct	                Suy luận và sử dụng Tools	    AI Agents
Structured Prompting	Tổ chức Prompt	                Prompt phức tạp
Prompt Chaining	        Chia nhiệm vụ thành chuỗi	    Workflow nhiều bước

Few-Shot cung cấp demonstrations (ví dụ mẫu) ngay trong Prompt. Không cần Fine-tuning.
Self-Consistency lấy mẫu nhiều reasoning paths rồi dùng Majority Voting trên các đáp án.
CoT là suy luận tuyến tính; ToT tạo, đánh giá và mở rộng nhiều nhánh.
ReAct kết hợp suy luận với hành động như gọi Search, Calculator hoặc API.
Đây là cơ chế cốt lõi của Prompt Chaining: output của một prompt trở thành input cho prompt tiếp theo.