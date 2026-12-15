1. Structured Outputs là gì?
1.1 Structured Outputs là gì?
Structured Outputs là kỹ thuật yêu cầu LLM trả về dữ liệu theo 1 cấu trúc được định nghĩa trước, thay vì trả lời bằng văn bản tự do.

VD, bạn có thể yêu cầu LLM trả về:
    JSON Object
    Array
    String
    Number
    Boolean
    Nested Objects

Quan trọng hơn bạn có thể quy định chính xác:
    những field nào phải xuất hiện
    kiểu dữ liệu của từng field
    field nào bắt buộc 
    giá trị nào được phép xuất hiện
    cấu trúc dữ liệu lồng nhau như thế nào

Ý nghĩa đối với AI Engineer: Biến LLM từ một hệ thống tạo văn bản thành một thành phần có thể cung cấp dữ liệu theo hợp đồng (data contract) cho các thành phần phần mềm khác.


2. Structured Output Spectrum - 4 cấp độ
Có 4 cấp độ kiểm soát đầu ra của LLM:
Level 1 - Prompt-based
    Yêu cầu LLM trả về JSON thông qua Prompt
    VD:
        Return your answer in valid JSON.
    LLM vẫn có thể trả về JSON sai định dạng hoặc thêm nội dung ngoài JSON

Level 2 - JSON Mode
    API đảm bảo kết quả là JSON hợp lệ về cú pháp
    VD:
        {"price": 348}
    Nhưng không đảm bảo JSON có đúng cấu trúc mà ứng dụng mong muốn.

Level 3 - Schema Mode
    API đảm bảo đầu ra tuân theo JSON Schema được định nghĩa
    VD:
        {
        "product": "Sony WH-1000XM5",
        "price": 348,
        "in_stock": true
        }
    
Level 4 - Constrained Decoding
    Giới hạn những token mà model được phép sinh ra trong từng bước, nhằm đảm bảo kết quả phù hợp với các ràng buộc cấu trúc.

2.1 Prompt-based
Bạn chỉ cần viết prompt.
VD:
    Extract product information.

    Return the result in JSON format.
    Do not include explanations.

Vấn đề là LLM vẫn có thể trả về:
    Here is the JSON:

    {
        "product": "Sony WH-1000XM5",
        "price": 348
    }

Đây không phải JSON thuần vì có thêm đoạn văn bản phía trước.

Hoặc tệ hơn JSON có thể sai cú pháp (có dấy phẩy cuối cùng khiến JSON không hợp lệ).

2.2 JSON Mode
JSON Mode giải quyết vấn đề cú pháp.
Thay vì chỉ yêu cầu trong prompt, bạn sử dụng API parameter để yêu cầu model tạo JSON hợp lệ.

Ví dụ với OpenAI API:
    response_format = {
        "type": "json_object"
    }

Kết quả đảm bảo có thể parse thành JSON hợp lệ (với điều kiện đáp ứng các yêu cầu sử dụng API).

Tuy nhiên, JSON Mode không đảm bảo schema.

Ví dụ ứng dụng cần:
    {
        "product": "Sony WH-1000XM5",
        "price": 348,
        "in_stock": true
    }

Nhưng model có thể trả về:
    {
        "name": "Sony WH-1000XM5",
        "price": "348"
    }

JSON này hoàn toàn hợp lệ về cú pháp nhưng không đúng cấu trúc mong muốn.
    - name thay vì product.
    - price là string thay vì number.
    - Thiếu in_stock.

2.3 Schema Mode
Đây là cấp độ bạn nên đặc biệt chú ý khi xây dựng AI Applications.
Bạn không chỉ yêu cầu JSON mà còn cung cáp 1 schema mô tả cấu trúc dữ liệu cần trả về.

VD:
    {
        "type": "object",
        "properties": {
            "product": {
                "type": "string"
            },
            "price": {
                "type": "number"
            },
            "in_stock": {
                "type": "boolean"
            }
        },
        "required": [
            "product",
            "price",
            "in_stock"
        ]
    }

Như vậy, model phải trả về đúng cấu trúc đã quy định.

2.4 Constrained Decoding
Đây là phần đi sâu vào cách LLM sinh token.
Thông thường, LLM tạo câu trả lời bằng cách dự đoán token tiếp theo dựa trên những token đã xuất hiện.

VD:
    {"price":

Sau dấu :, nếu schema yêu cầu price là number, model chỉ được phép tiếp tục bằng những token phù hợp với giá trị số (hoặc cấu trúc số hợp lệ).

Nhưng token không hợp lệ sẽ bị loại bỏ khỏi tập token có thể lựa chọn.
Cơ chế này được gọi là Constrained Decoding.

