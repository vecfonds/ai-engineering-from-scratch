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

