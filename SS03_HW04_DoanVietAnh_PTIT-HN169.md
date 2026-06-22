### Đáp án chính xác: Phương án C

Phương án C là lựa chọn chính xác và phản ánh đúng nhất tư duy cốt lõi của kỹ thuật Iterative Prompting.

### Phân tích chi tiết

1\. Tại sao Phương án C thể hiện đúng tư duy Iterative Prompting?

Kỹ thuật Iterative Prompting (Prompt lặp) không đòi hỏi bạn phải có một prompt hoàn hảo ngay từ lần đầu tiên. Thay vào đó, nó dựa trên một vòng lặp phản hồi liên tục: *Đánh giá \-\> Nhận diện lỗi \-\> Tinh chỉnh*. Phương án C thực thi hoàn hảo vòng lặp này:

* Đánh giá (Evaluate): Bạn đã đọc mã nguồn AI trả về và đánh giá được rằng thuật toán chạy từ $2$ đến $n-1$ tuy đúng về mặt logic toán học nhưng lại rất tệ về mặt hiệu năng đối với các số nguyên lớn.  
* Nhận diện lỗi (Identify): Bạn xác định chính xác "nút thắt cổ chai" (bottleneck) nằm ở điều kiện dừng của vòng lặp, khiến độ phức tạp thời gian lên tới $O(n)$.  
* Tinh chỉnh (Refine): Thay vì bắt đầu lại, bạn duy trì ngữ cảnh (context) của phiên chat hiện tại. Bạn đóng vai trò là người dẫn dắt (Navigator), chỉ ra điểm yếu của đoạn code cũ và cung cấp cho AI một hướng dẫn kỹ thuật cụ thể: yêu cầu đổi giới hạn vòng lặp thành Math.sqrt(n). Việc này giúp AI nhận ra mục tiêu tối ưu hóa và sinh ra đoạn mã mới với độ phức tạp $O(\\sqrt{n})$ chính xác như bạn mong đợi.

2\. Tại sao các phương án khác không mang lại hiệu quả thực tế?

* Phương án A (Bỏ cuộc và tự làm): Đây là tư duy từ chối công cụ. Khi làm việc với AI (hay bất kỳ công cụ Copilot nào), bản nháp đầu tiên thường đưa ra giải pháp ngây thơ (naive solution) hoặc cơ bản nhất. Nếu bỏ cuộc ngay ở bước này, bạn đã lãng phí tiềm năng của AI. Bản chất của AI là một trợ lý cần được định hướng, không phải một cỗ máy đọc tâm trí.  
* Phương án B (Mở chat mới và viết hoa prompt cũ): Đây là một lỗi phổ biến của người mới sử dụng AI.  
  * Thứ nhất, việc tạo một phiên chat mới sẽ xóa sạch bộ nhớ ngữ cảnh của các lượt trao đổi trước đó.  
  * Thứ hai, việc "Viết hoa" (ALL CAPS) không làm thay đổi bản chất thông tin đầu vào. Mô hình ngôn ngữ lớn (LLM) phân tích ngữ nghĩa, không bị "dọa" bởi chữ viết hoa. Bạn truyền vào thông tin thiếu cụ thể, AI vẫn sẽ dự đoán và trả về thuật toán cơ bản nhất. Việc lặp lại đúng một hành động và mong chờ kết quả tốt hơn là một sự lãng phí thời gian.

