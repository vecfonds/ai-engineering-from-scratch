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

3. JSON Schema - ngôn ngữ định nghĩa cấu trúc dữ liệu
3.1 JSON Schema là gì?
JSON Schema là 1 tiêu chuẩn dùng để mô tả và kiểm tra cấu trúc của JSON.
Nó giống như 1 bản thiết kế (blueprint) quy định JSON được phép chứa những dữ liệu gì.

VD, bạn xây dựng ứng dụng quản lý sinh viên và muốn LLM trích xuất thông tin từ hồ sơ.
Bạn muốn nhận kết quả:
    {
        "name": "Nguyen Van A",
        "age": 22,
        "gpa": 3.5,
        "is_graduated": true
    }

Bạn có thể định nghĩa JSON Schema:
    {
        "type": "object",
        "properties": {
            "name": {
                "type": "string"
            },
            "age": {
                "type": "integer"
            },
            "gpa": {
                "type": "number"
            },
            "is_graduated": {
                "type": "boolean"
            }
        },
        "required": [
            "name",
            "age",
            "gpa",
            "is_graduated"
        ]
    }

3.2 Các thành phần quan trọng
3.2.1 Type - kiểu dữ liệu
Type	Ý nghĩa	        Ví dụ
object	Đối tượng	    {"name": "A"}
string	Chuỗi	        "Nguyen Van A"
integer	Số nguyên	    22
number	Số	            3.5
boolean	Đúng/Sai	    true
array	Mảng	        [1, 2, 3]
null	Giá trị rỗng	null

3.2.2 Properties - các thuộc tính
Dùng để định nghĩa các field bên trong một object.

3.2.3 required - các field bắt buộc.

Lưu ý: trong JSON Schema nói chung, properties không tự động có nghĩa là bắt buộc. phải khai báo required riêng.

3.2.4 enum - giới hạn giá trị được phép
Giả sử bạn xây dựng hệ thống phân loại cảm xúc.
Bạn chỉ muốn LLM trả về 1 trong 3 giá trị:
    {
        "type": "string",
        "enum": [
            "positive",
            "negative",
            "neutral"
        ]
    }

LLM không được phép trả về một giá trị khác như "happy".

3.2.5 minimum và maximum - giới hạn số
    {
        "type": "integer",
        "minimum": 0,
        "maximum": 100
    }
Giá trị chỉ được nằm trong khoảng từ 0 đến 100.

3.2.6 items - kiểu dữ liệu của phần tử trong Array
    {
        "type": "array",
        "items": {
            "type": "string"
        }
    }

3.3 Nested Objects - object lồng nhau
VD:
    {
        "name": "Nguyen Van A",
        "contact": {
            "email": "a@gmail.com",
            "phone": "0123456789"
        },
        "skills": [
            "Python",
            "Java",
            "Machine Learning"
        ]
    }

Schema tương ứng:
    {
        "type": "object",
        "properties": {
            "name": {
                "type": "string"
            },
            "contact": {
                "type": "object",
                "properties": {
                    "email": {
                        "type": "string"
                    },
                    "phone": {
                        "type": "string"
                    }
                },
                "required": ["email", "phone"]
            },
            "skills": {
                "type": "array",
                "items": {
                    "type": "string"
                }
            }
        },
        "required": ["name", "contact", "skills"]
    }

Bạn sẽ gặp Nested Objects rất nhiều khi xây dựng:
    - AI Agents.
    - RAG pipelines.
    - Information Extraction.
    - AI Chatbots.
    - API integrations.

4. Pydantic - tạo Schema bằng Python
Đây là phần cực kỳ quan trọng khi triển khai Structured Outputs trong ứng dụng thực tế.

4.1 Pydantic là gì?
Pydantic là thư viện Python dùng để định nghĩa, parse và validate dữ liệu dựa trên type annotations.
Thay vì tự viết JSON Schema dài dòng, bạn có thể định nghĩa một Python class.

VD:
    from pydantic import BaseModel

    class Product(BaseModel):
        product: str
        price: float
        in_stock: bool

Bạn vừa định nghĩa một cấu trúc dữ liệu có ba field:
- product: string.
- price: float.
- in_stock: boolean.

Pydantic có thể tạo JSON Schema từ class này.

    print(Product.model_json_schema())

Như vậy, Pydantic giúp bạn sử dụng Python class làm định nghĩa dữ liệu thay vì phải viết JSON Schema thủ công.

4.2 Instructor là gì?
Thư viện Instructor.
Instructor giúp kết nối LLM với Pydantic để:
    định nghĩa output bằng Pydantic model
    gửi yêu cầu đến LLM
    nhận dữ liệu có cấu trúc
    Validate kết quả
    Retry khi kết quả không hợp lệ, tùy cấu hình

Có thể hình dung:
    Pydantic Model: định nghĩa cấu trúc dữ liệu
    LLM API + Instructor: yêu cầu LLM tạo dữ liệu theo cấu trúc
    Pydantic Validaton: kiểm tra kiểu dữ liệu và các ràng buộc
    Validated Python Object: ứng dụng sử dụng dữ liệu đã validate


Tóm tắt:
Structured Outputs      định dạng đầu ra của LLM
JSON Mode               đảm bảo JSON hợp lệ về cú pháp
Schema Mode             đảm baaor cấu trúc theo schema
Constrained Decoding    giới hạn token khi sinh đầu ra
JSON Schema             mô tả cấu trúc JSON
Pydantic                Định nghĩa và validate dữ liệu Python
Instructor              Kết nối LLM với Pydantic, hỗ trợ retry

Lưu ý: Structured Outputs đảm bảo cấu trúc, không đảm bảo tính chính xác của thông tin. Dữ liệu vẫn đúng kiểu và đúng schema nhưng sai về nội dung.
Đây là lý do bạn vẫn cần kiểm tra tính chính xác về mặt ngữ nghĩa và đối chiếu dữ liệu nguồn.

5. Constrained Decoding - giới hạn quá trình sinh token
LLM không tạo ra toàn bộ câu trả lời cùng 1 lúc. Nó sinh từ token một.

Tại mỗi bước, model dự đoán xác suất của các token tiếp theo.
Model lựa chọn token dựa trên xác suất và chiến lược decoding.

Nhưng nếu chúng ta yêu cầu Output theo JSON schema, thì model không thể tùy ý sinh một đoạn văn bản.
Nó phải tạo ra cấu trúc phù hợp với schema.
Đây chính là mục đích của Constrained Decoding.

5.1 Constrained Decoding hoạt động như thế nào?
Constrained Decoding là kỹ thuật giới hạn tập hợp token mà model được phép lựa chọn tại mỗi bước sinh.
Thay vì cho phép model chọn bất kỳ token nào, hệ thống sẽ xác định token nào hợp lệ dựa trên các ràng buộc.

Quy trình:
LLM dự đoán token tiếp theo: tạo xác suất cho các token
Constraint Engine: kiểm tra các token có hợp lệ với schema không
Token Masking: loại bỏ token không hợp lệ
Chọn token hợp lệ: Sampling hoặc greedy decoding
Tiếp tục sinh token: cho đến khi hoàn thành output

5.2 Token Masking - cơ chế loại bỏ token
Token masking không làm cho model thông minh hơn. Nó chỉ giới hạn những gì model được phép sinh ra.

6. Grammar-based Decoding
Một phương pháp khác để kiểm soát output.

6.1 Grammar là gì?
Grammar (ngữ pháp) trong lập trình là tập hợp quy tắc xác định cấu trúc hợp lệ của 1 ngôn ngữ.

Ví dụ, JSON có những quy tắc:
    - Object bắt đầu bằng { và kết thúc bằng }.
    - Key phải được đặt trong dấu ".
    - Key và value được phân tách bằng dấu :.
    - Các cặp key-value được phân tách bằng dấu ,.

6.2 Grammar kết hớp với Constrained Decoding
Thay vì chỉ kiểm tra token có phải số hay không, hệ thống có thể sử dụng 1 tập hợp quy tắc để kiểm soát toàn bộ cấu trúc.
Hệ thống theo dõi vị trí hiện tại trong grammar và chỉ cho phép các token phù hợp với vị trí đó.

7. Structured Outputs vs Function Calling
7.1 Structured Outputs
Mục tiêu: yêu cầu LLM trả về dữ liệu theo một cấu trúc xác định

7.2 Function Calling (Tool Calling)
Mục tiêu: cho phép LLM yêu cầu ứng dụng thực hiện 1 hành động qua 1 function/tool đã được cung cấp.

7.3 So sánh

Tiêu chí	            Structured Outputs	                Function Calling
Mục đích	            Trả về dữ liệu có cấu trúc	        Yêu cầu thực hiện hành động
Output	                JSON theo schema	                Tool call arguments
Có gọi function không?	Không nhất thiết	                Có, nếu tool call được thực thi
Ví dụ	                Extract thông tin	                Tra cứu thời tiết
Ứng dụng	            Data extraction, classification	    AI Agents, tool use

Function calling cũng thường sử dụng schema để định nghĩa arguments. Tuy nhiên, 1 tool call không đồng nghĩa với việc function đã được thực thi.

LLM chỉ đề xuất hoặc phát ra yêu cầu gọi tool. Backend mới là thành phần thực thi function.

8. Những vấn đề cần chú ý khi sử dụng Structured Outputs
Structured Outputs không giải quyết tất cả vấn đề của LLM.

Có bốn vấn đề bạn cần nhớ:
Vấn đề	                Giải thích	                            Cách xử lý
Hallucination	        Dữ liệu đúng schema nhưng sai nội dung	Đối chiếu nguồn
Missing information	    Nguồn không cung cấp đủ thông tin	    Cho phép null
Schema complexity	    Schema quá phức tạp	                    Thiết kế schema đơn giản
Validation errors	    Dữ liệu không đáp ứng ràng buộc	        Validate và xử lý lỗi

Tổng kết: Structured Outputs Architecture

LLM Input: Prompt + User Data
Structure Output Constraints: JSON Schema / Pydantic
Constrained Generation: Grammar/token masking
Structured Output: JSON matching the schema
Application Validation & Processing: Business logic / Database / API

