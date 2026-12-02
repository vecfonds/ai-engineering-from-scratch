Training a neural network is nothing more than finding the bottom of a valley.
Huấn luyện 1 mạng lưới thần kinh không gì khác hơn là tìm đáy thung lũng.

1. Opimization là gì?
Optimization (tối ưu hóa) là quá trình tìm kiếm các giá trị đầu vào để làm cho 1 hàm số đạt giá trị nhỏ nhất hoặc lớn nhất.
Trong ML, chúng ta muốn tìm các Weights và Biases sao cho Loss Function nhỏ nhất.

1.2 Optimization liên quan gì đến Neural Network?
Một Neural Network có thể chứa hàng triệu hoặc hàng tỷ Parameters.
VD, mô hình có:
    W = {w1, w2, ... , wn}
Mỗi weight ảnh hưởng đến kết quả dự đoán của mô hình.

Quá trình Training về cơ bản:
    Đưa dữ liệu vào Neural Network
    Mô hình tạo ra dự đoán
    Tính Loss để đo mức độ sai lệch
    Tính Gradient để biết càn điều chỉnh Weight theo hướng nào
    Optimization Algorithm cập nhật Weight
    Lặp lại quá trình trên

Điểm quan trọng:
    Loss Funciton: cho biết mô hình sai bao nhiêu
    Gradient: cho biết Loss thay đổi theo từng Weight như thế nào
    Optimizer: quyết định cách cập nhật weight

2. Gradient Descent
- Gradient cho biết hướng và tốc độ thay đổi của Loss theo Parameters
- Gradient Descent di chuyển ngược Gradient để giảm Loss
- Parameters được cập nhật lặp đi lặp lại theo công thức
    W(new) = W(old)-a dentaL(W)

3. Learning Rate - Tốc độ học

3.1 Learning Rate là gì?
Learning Rate (LR) là một Hyperparameter quyết định kích thước bước cập nhật Parameters trong mỗi lần thực hiện Gradient Descent.
Nói đơn giản:
    Gradient quyết định hướng đi
    Learning Rate quyết định khoảng cách di chuyển

3.2 Learning Rate quá nhỏ (too small)
- Training rất chậm
- Cần nhiều Epochs hơn
- Tốn thời gian và tài nguyên tính toán
- Có thể chưa đạt được nghiệm tốt trong giới hạn thời gian Training

3.3 Learning Rate quá lớn (too large)
Nếu LR quá lớn, mô hình có thể:
- Liên tục vượt qua điểm tối ưu
- Dao động quanh điểm tối ưu
- Loss tăng giảm thất thường
- Thậm chí Diverge (phân kỳ), khiến Loss ngày càng lớn

3.4 Learning Rate phù hợp (Good Learing Rate)
Không tồn tại một LR tối ưu cho tất cả mô hình và Dataset.
LR phù hợp phụ thuộc vào:
    Dataset
    Model Architecture
    Loss Function
    Optimizer
    Training Configuration

4. Batch, SGD và Mini-batch Gradient Descent
Trong thực tế, Machine Learning sử dụng Dataset chứa hàng nghìn, hàng triệu, thậm chí hàng tỷ Samples.

Vấn đề đặt ra: Khi có một Dataset lớn, chúng ta nên sử dụng bao nhiêu Samples để tính Gradient cho mỗi lần cập nhật Parameters?

Có ba phương pháp chính:
    Batch Gradient Descent.
    Stochastic Gradient Descent (SGD).
    Mini-batch Gradient Descent.

4.1 Sample, Batch, Iteration và Epoch là gì?
Giả sử chúng ta có Dataset gồm 1.000 Samples.

Mỗi Sample là một đơn vị dữ liệu, ví dụ một bức ảnh, một dòng dữ liệu khách hàng hoặc một câu văn.

Các khái niệm:
    Sample: một mẫu dữ liệu
    Batch: một nhóm Sample được sử dụng trong 1 lần tính toán
    Iteration: 1 lần cập nhật Parameters (Weights)
    Epoch: 1 lần mô hình đi qua toàn bộ Dataset

Lưu ý: Epoch không phải 1 lần cập nhật Weight. Epoch là 1 lượt đi qua toàn bộ Dataset.

4.2 Batch Gradient Descent (Full Batch)
Đây là phương pháp sử dụng toàn bộ Dataset để tính Gradient trước khi cập nhật Parameters.

Giả sử Dataset có 1000 Samples.
Quy trình:
    1. Đưa cả 1000 Samples vào mô hình 
    2. Tính Prediction cho tất cả Samples
    3. tính Loss trung bình
    4. Tính Gradient dựa trên toàn bộ Dataset
    5. Cập nhật Parameters một lần

Ưu:
    Gradient được tính trên toàn bộ Dataset
    Hướng cập nhật tương đối ổn định
    Loss ít nhiễu do việc lấy mẫu ngẫu nhiên

Nhược:
    Tốn bộ nhớ khi Dataset lớn
    Mỗi lần cập nhật cần xử lý toàn bộ Dataset
    Số lần cập nhật trong 1 Epoch rất ít

Batch Gradient Descent thường không phù hợp với Dataset cực lớn khi tài nguyên tính toán hạn chế.

4.3 Stochastic Gradient Descent (SGD)
Stochstric có nghĩa là ngẫu nhiên.

Khác với Batch Gradient Descent, SGD sử dụng 1 Sample duy nhất để tính Gradent và cập nhật Parameters.

Giả sử Dataset có 1000 Samples.
Quy trình:
    Lấy 1 Sample
    Tính Prediction
    Tính Loss
    Tính Gradient
    Cập nhật Parameters ngay lập tức
    Tiếp tục với Sample tiếp theo

Nếu Dataset có 1000 Samples thì 1 Epoch sẽ có 1000 Iterations

Ưu điểm:
    Cập nhật Parameters thường xuyên
    Không cần xử lý toàn bộ Dataset cùng lúc
    có thể học từ dữ liệu lớn
    Gradient có nhiễu ngẫu nhiên, đôi khi giúp thoát khỏi 1 số vùng kém tối ưu

Nhược:
    Loss có thể dao động mạnh
    Gradient khong ổn định
    Khó tận dụng hiệu quả tính toán song song trên GPU so với Batch lớn hơn

Lưu ý: SGD theo nghĩa chính xác là cập nhật bằng 1 Sample. Tuy nhiên, trong nhiều thư viện DL, tên SGD được sử dụng cho Optimizer hõ trợ cả Mini-Batch.

4.4 Mini-batch Gradient Descent

Đây là phương pháp kết hợp ý tưởng của Batch Gradient Descent và SGD.

Thay vì sử dụng toàn bộ Dataset hoặc chỉ một Sample, chúng ta chia Dataset thành các nhóm nhỏ (Mini-batches).

Ví dụ:
- Dataset: 1.000 Samples.
- Batch Size: 100.
- Số Mini-batches: 10.

Quy trình:
    1. Lấy 100 Samples đầu tiên.
    2. Tính Loss trung bình trên 100 Samples.
    3. Tính Gradient.
    4. Cập nhật Parameters.
    5. Lấy 100 Samples tiếp theo.
    6. Tiếp tục cho đến hết Dataset.

Mỗi Mini-batch tạo ra một lần cập nhật Parameters.

Gradient được tính bằng trung bình Gradient của các Samples trong Batch.

Ưu:
    ít nhiễu hơn SGD 1 Sample
    cập nhật thường xuyên hơn Full Batch
    tận dung khả năng tính toán song song của GPU
    Cân bằng giữa tốc độ, bộ nhớ và độ ổn định

Nhược:
    Cần lựa chọn Batch Size phù hợp
    Vẫn có nhiễu trong Gradient
    Batch Size ảnh hưởng đến bộ nhớ GPU và hiệu quả Training

Đây là phương pháp được sử dụng phổ biến trong DL.

Một cách ghi nhớ:
- Batch GD: Dùng tất cả dữ liệu rồi mới cập nhật.
- SGD: Dùng từng Sample rồi cập nhật ngay.
- Mini-batch: Dùng từng nhóm Samples rồi cập nhật.

4.5 Ví dụ thực tế: Training Neural Network
Giả sử bạn xây dựng một Neural Network để phân loại hình ảnh mèo và chó.
Dataset có 10.000 hình ảnh.

Bạn thiết lập:
    dataset_size = 10000
    batch_size = 100
    epochs = 5

Số Batches trong một Epoch: 100

Số Iterations trong 5 Epochs: 100x5=500

Như vậy:
- Mỗi Batch chứa 100 hình ảnh.
- Mỗi Iteration cập nhật Parameters một lần.
- Mỗi Epoch xử lý 10.000 hình ảnh.
- Sau 5 Epochs, mô hình đã thực hiện 500 lần cập nhật.

Lưu ý: Dataset được chia thành các Batch và thường được Shuffle (xáo trộn) trước mỗi Epoch để tránh mô hình luôn học theo cùng một thứ tự dữ liệu.

4.6 Chọn Batch Size như thế nào?
Trong thực tế, một số Batch Size thường gặp:
Batch Size	Đặc điểm
8	        Nhỏ, tiết kiệm VRAM
16	        Nhỏ
32	        Khá phổ biến
64	        Trung bình
128	        Khá lớn
256	        Lớn
512+	    Cần nhiều tài nguyên hơn

Không có Batch Size tốt nhất cho tất cả mô hình.

Khi chọn Batch Size cần cân nhắc:
    GPU Memory
    BatchSize càng lớn thường càng cần nhiều VRAM để lưu trữ Activations và các dữ liệu trung gian trong quá trình Forwward và Backward Pass

    Training Speed
    Back Size lớn thường tận dụng GPU tốt hơn, nhưng không có nghĩa cứ tăng Batch Size là Training sẽ nhanh hơn

    Gradient Noise 
    Batch Size nhỏ: Graident có nhiều nhiễu hơn
    BatSize lớn: Gradient thường ổn định hơn

    Generalization
    Batchsize cũng có thể ảnh hưởng đến khả năng tổng quát hóa của mô hình. Tuy nhiên không nên kết luận Batch Size nhỏ luôn tốt hơn Basize lớn.


5. Momentum - giúp gradient descent di chuyển ổn định hơn

5.1 Vấn đề của Gradient Descent thông thường
Gradient Descent cập nhật tham số dựa trên gradient của bước hiện tại.

Tuy nhiên, cách này có một số hạn chế.

Ví dụ: Hãy tưởng tượng bạn đang lăn một quả bóng xuống thung lũng.

Nếu bề mặt Loss Function có dạng thung lũng hẹp:
- Theo một chiều, độ dốc rất lớn.
- Theo chiều còn lại, độ dốc rất nhỏ.
Gradient Descent có thể liên tục di chuyển qua lại giữa hai bên thung lũng thay vì tiến nhanh về điểm thấp nhất.

Hiện tượng này gọi là Zig-zagging.

Ngoài ra, khi gradient nhỏ, quá trình tối ưu có thể diễn ra rất chậm.

5.1 Momentum là gì?
Momentum có nghĩa là động lượng.
Thay vì chỉ quan tâm đến gradient tại bước hiện tại, Momentum còn ghi nhớ 1 phần hướng di chuyển từ những bước trước.
Hãy tưởng tượng:
    Gradient Descent thông thường giống như bạn điều khiển 1 quả bóng chỉ dựa vào độ dốc ngay tại vị trí hiện tại.
    Momentum giống như quả bóng đang lăn: nó có quán tính từ chuyển động trước đó

Nhờ vậy, Momentum có thể:
    Giảm hiện tượng Zig-zagging
    tăng tốc khi graident liên tục chỉ về cùng 1 hướng
    giúp quá trình tối ưu ổn định và nhanh hơn trong nhiều trường hợp

5.3 Công thức Momentum
Momentum thường được biểu diễn bằng 2 công thức:
Bước 1: Tính động lượng
    v(t)=Bv(t-1)+g(t)
Bước 2: Cập nhật tham số
    w(t+1)=w(t)-av(t)

Trong đó:   
    v(t): động lượng tại bước hiện tại
    v(t-1): động lượng ở bước trước đó
    g(t): Gradient hiện tại
    B: hệ số Momentum
    a: Learning rate

Thông thường, B có thể được đặt bằng 0.9
Điều này có nghĩa động lượng ở bước trước được giữ lại với trọng số 90%.


5.4 Vai trò của Beta (B)
Bạn có thể hiểu Beta là mức độ ghi nhớ động lượng cũ.

    0       Không ghi nhớ bước trước, gần giống Gradient Descent
    0.5     Ghi nhớ động lượng cũ ở mức vừa phải
    0.9     Ghi nhớ động lượng cũ khá nhiều
    0.99    Ghi nhớ động lượng cũ rất nhiều

Beta càng lớn thì ảnh hưởng của lịch sử Gradient càng kéo dài.


6. Adam Optimizer
Momentum cải thiện Gradient Descent bằng cách ghi nhớ hướng di chuyển trước đó.

Nhưng còn 1 vấn đề:
    Các tham số khác nhau có thể cần những mức cập nhật khác nhau.

Adam được tạo ra để giải quyết vấn đề này.

Adam -> learning rate riêng cho từng trọng số.
Adam không dùng 1 bước chân cố định giống nhau cho mọi trọng số (weight), mà tự co giãn bước cập nhập cho từng trọng số dựa trên lịch sử gradient của chính trọng số đó.
Bạn vẫn nhập 1 giá trị learning rate ban đầu nhưng Adam sẽ điều chỉnh độ lớn thực tế khi cập nhật cho từng tham số.

Cách hoạt động:
    Gradient dao động lớn/thất thường: Adam giảm bước cập nhật trọng số đó để đỡ bị lố hay nhãy qua lại quanh đáy.
    Gradient nhỏ hoặc ít gặp (thưa dữ liệu): Adam cho bước cập nhật lớn hơn để trọng số vẫn nhích được đều đặn
    Kết hợp đà (momentum): nó giữ hướng đi mượt hơn nhờ trung bình trượt của gradient, đồng thoowif chia cho độ lớn bình phương gradient để cân bằng tốc dộ từng tham số.

6.1 Adam là gì?
Adam - Adaptive Moment Estimation

Adam kết hợp ưu điểm của 2 thuật toán:
    Momentum: sử dụng trung bình trượt của gradient để xác định hướng cập nhật ổn định
    RMSProp: sử dụng trung bình trượt của bình phương radient để điều chỉnh learning rate cho từng parameter.


Nói đơn giản:
    Momentum giúp xác định hướng di chuyển
    RMSProp giúp điều chỉnh mức độ di chuyển
    Adam kết hợp cả hai để cập nhật Weight và Bias hiệu quả hơn.

6.2 Hai đại lượng quan trọng trong Adam
Adam duy trì 2 giá trị:

First Moment - Trung bình gradient
    m(t) = B(1) m(t-1) + (1-B(1)) g(t)
Đây là trung bình trượt của Gradient.
Nó giúp Adam ghi nhớ xu hướng gradient và xác định hướng cập nhật.

Đây là thành phần Momentum.
Ý nghĩa:
    Ghi nhớ hướng gradient từ các iteration trước
    Giúp giảm dao động khi cập nhật parameters
    tạo ra hướng cập nhật ổn định hơn


Second Moment - Trung bình bình phương gradient
    v(t) = B(2)v(t-1) + (1-B(2))g(t)^2

    g(t)^2 là bình phương từng phần tử (element-wise square), không phải bình phương ma trận.

Đây là trung bình trượt của bình phương gradient.
Nó giúp Adam ước lượng độ lớn graidnet để điều chỉnh bước cập nhật.

Đây là thành phần tương tự RMSProp.
Ý nghĩa:
    Ghi nhớ độ lớn gradient trong quá khứ
    Gradient có độ lớn lớn thì điều chỉnh bước cập nhật nhỏ lại
    Gradient có độ lớn nhỏ thì có thể cho phép bước cập nhật lớn hơn


Lưu ý: v(t) ở công thức Adam là trung bình bình phương gradient, khác với v(t) biễu diễn động lượng trong công thức Momentum.

6.3 Bias correction (hiệu chỉnh độ lệch)
Bias correction giúp khắc phục tình trạng m(t) và v(t) bị kéo về 0 ở những bước huấn luyện đầu tiên.

Vấn đề xảy ra iwr bước đầu, cả tử số và mẫu số đề bị lệch nặng về 0 trong gian đoạn đầu, làm bước cập nhật bị sai lệch nghiêm trọng (đặc beeitj v quá nhỏ khiến mẫu số cực nhỏ, dễ gây ước nhảy vọt bất ổn).

Công thức:
               m(t)
    m(t)^ = ------------
             1 - B(1)^t

               v(t)
    v(t)^ = ------------
             1 - B(2)^t

Tại t=1: giá trị được trả về đúng độ lớn thực tế ngay từ bước đầu.
Khi t lớn dần (VD: t=5000): vì B(1), B(2)<0 nên B(1)^t ~ 0 và B(2)^t ~ 0. Lúc này mẫu số (1-B^t) ~ 1 nên hiệu chỉnh tự động biến mất và không ảnh hưởng về sau.


6.4 So sánh Gradient Descent, Momentum và Adam
Gradient Descent        Cập nhật dựa trên gradient hiện tại
Momentum                Tích lũy gradient để tạo động lượng
Adam                    Kết hợp động lượng và điều chỉnh bước cập nhật thích ứng


7. Learning Rate Scheduling
7.1 Vấn đề khi giữ Learning rate cố định
Ở các phần trước, chúng ta thường giữ LR cố định:
    VD: a=0.1
Nhưng trong quá trình huấn luyện, nhu cầu cập nhật tham số thay đổi theo thời gian.

Gian đoạn đầu:
    Mô hình còn cách xa vùng Loss thấp
    Cần cập nhật tương đối lớn để học nhanh

Giai đoạn cuối:
    Mô hình đã gần vùng tối ưu
    Cần cập nhật nhỏ hơn để tinh chỉnh
    Nếu bước cập nhật quá lớn, mô hình có thể liên tục vượt qua điểm tối ưu

Vì vậy, thay vì giữ LR cố định, chúng ta có thể thay đổi nó trong quá trình Training.
Đó là ý tưởng của Learning Rate Scheduling.

7.2 Learning Rate Scheduler là gì?
LRS là cơ chế điều chỉnh LR theo thời gian hoặc theo tiến trình huấn luyện.

Lưu ý: LRS không thay thế Optimizer, nó chỉ điều chỉnh LR mà Optimizer sử dụng.

7.3 Các phương pháp LRS
Step Decay          Giảm theo từng mốc          Lịch training cố định
Exponential Decay   Giảm theo hàm mũ            Muốn giảm liên tục
Cosine Annealing    Giảm theo đường Cosine      Huấn luyện DL
ReduceLROnPlateau   Giảm khi không cải thiện    Khi theo dõi Validation Loss
Warmup              Tăng từ từ lúc đầu          Giúp ổn định giai đoạn đầu

Cần phân biệt 3 khái niệm:
    Opimizer: quyết định cách cập nhật Parameters, VD: SGD, Momentum, Adam
    LR: quyết định kích thước bước cập nhật
    Scheduler: quyết định LR thay đổi như thế nào trong quá trình Training