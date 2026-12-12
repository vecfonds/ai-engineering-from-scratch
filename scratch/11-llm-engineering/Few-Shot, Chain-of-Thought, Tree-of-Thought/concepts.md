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

