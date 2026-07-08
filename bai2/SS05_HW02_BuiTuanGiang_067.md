# BÀI 2: Tối ưu Prompt (Kỹ thuật Multiple Options, Trade-offs và Phân tích Giả định)

## Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một Solution Architect và Java Spring Boot Senior Developer có kinh nghiệm thiết kế hệ thống chịu tải lớn.

Bối cảnh:
Tôi đang xây dựng Notification Service gửi Email và SMS cho khoảng 1.000.000 người dùng khi có chương trình khuyến mãi. Nếu gửi đồng bộ trong lúc người dùng gọi API thì hệ thống có nguy cơ bị timeout và quá tải.

Đừng viết code ngay.

Hãy thực hiện theo các bước sau:

1. Đề xuất ít nhất 3 phương án triển khai gửi thông báo bất đồng bộ (Asynchronous Processing), ví dụ:
   - Spring @Async
   - Message Queue (RabbitMQ hoặc Apache Kafka)
   - Scheduled Job/Batch Processing

2. Lập bảng so sánh (Trade-offs) giữa các phương án theo các tiêu chí:
   - Độ phức tạp triển khai
   - Khả năng mở rộng
   - Hiệu năng
   - Khả năng chịu tải
   - Độ tin cậy
   - Trường hợp sử dụng phù hợp

3. Thực hiện phân tích What-if Scenario:
   - Nếu phải gửi cho 1 triệu người dùng trong vòng 5 phút thì phương án nào phù hợp?
   - Nếu Message Queue bị lỗi thì hệ thống nên xử lý như thế nào?
   - Nếu cần mở rộng lên 10 triệu người dùng thì kiến trúc cần thay đổi ra sao?

4. Sau khi phân tích xong, hãy đề xuất phương án tối ưu nhất và sinh ví dụ mã nguồn Java Spring Boot minh họa.
```

## Phản hồi của AI

````text
### Bảng so sánh các phương án

| Giải pháp | Ưu điểm | Nhược điểm | Phù hợp |
|-----------|---------|------------|----------|
| Spring @Async | Dễ triển khai, ít cấu hình | Không phù hợp tải rất lớn, phụ thuộc tài nguyên của ứng dụng | Hệ thống nhỏ hoặc trung bình |
| RabbitMQ | Xử lý bất đồng bộ tốt, hỗ trợ retry và hàng đợi | Cần triển khai Message Broker | Hệ thống doanh nghiệp |
| Apache Kafka | Thông lượng rất cao, mở rộng tốt, xử lý hàng triệu bản tin | Cấu hình và vận hành phức tạp | Hệ thống phân tán quy mô lớn |

### What-if Scenario

**Nếu cần gửi thông báo cho 1 triệu người dùng trong 5 phút**

Không nên sử dụng Spring @Async vì toàn bộ luồng xử lý vẫn nằm trong cùng ứng dụng và dễ làm cạn tài nguyên.

RabbitMQ hoặc Kafka là lựa chọn phù hợp hơn. Ứng dụng chỉ cần đưa yêu cầu gửi thông báo vào hàng đợi, nhiều Consumer sẽ xử lý song song giúp tăng thông lượng.

**Nếu Message Queue gặp sự cố**

- Lưu yêu cầu gửi vào cơ sở dữ liệu.
- Áp dụng Retry.
- Thiết lập Dead Letter Queue (DLQ).
- Theo dõi bằng Monitoring và Alert.

**Nếu mở rộng lên 10 triệu người dùng**

- Tăng số lượng Consumer.
- Triển khai nhiều instance Notification Service.
- Sử dụng Kafka Cluster hoặc RabbitMQ Cluster.
- Tách riêng Email Service và SMS Service để mở rộng độc lập.

### Kết luận

Đối với hệ thống gửi thông báo cho hàng triệu người dùng, phương án sử dụng Message Queue (RabbitMQ hoặc Apache Kafka) kết hợp nhiều Consumer là giải pháp tối ưu nhất vì có khả năng mở rộng, chịu tải cao và đảm bảo hệ thống không bị timeout khi API tiếp nhận yêu cầu.