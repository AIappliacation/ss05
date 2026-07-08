# BÀI 4: Phân tích & Lựa chọn (Prompt học kiến thức kỹ thuật nâng cao)

## Đáp án lựa chọn

**Phương án B**

## Phân tích

Phương án **B** là lựa chọn tối ưu nhất vì đáp ứng đầy đủ các nguyên tắc học kiến thức kỹ thuật nâng cao, giúp người học không chỉ biết cách sử dụng Spring AOP mà còn hiểu bản chất và biết vận dụng vào dự án thực tế.

### 1. Level-based Explanation (Giải thích đa cấp độ)

Prompt yêu cầu AI giải thích theo **hai cấp độ**:

- **Cấp độ người mới:** sử dụng phép ẩn dụ trong thực tế (ví dụ bộ lọc camera hoặc trạm kiểm soát giao thông), giúp người học dễ hình dung khái niệm AOP.
- **Cấp độ nâng cao:** giải thích các thuật ngữ chuyên môn như **Aspect**, **JoinPoint**, **Pointcut** và **Advice**, phù hợp với lập trình viên đã có kinh nghiệm.

Cách giải thích nhiều cấp độ giúp người học tiếp cận từ dễ đến khó.

### 2. Comparative Analysis (So sánh)

Prompt yêu cầu AI lập bảng so sánh giữa **AOP** và **OOP**, chỉ rõ:

- Mục đích sử dụng.
- Khả năng xử lý các Cross-cutting Concerns.
- Điểm khác biệt trong thiết kế hệ thống.

Việc so sánh giúp người học hiểu khi nào nên sử dụng AOP thay vì OOP.

### 3. Practical Examples (Ví dụ thực tiễn)

Prompt yêu cầu AI tạo ví dụ Spring Boot sử dụng:

- `@Aspect`
- `@Before`
- `@After`

để ghi log tự động cho các phương thức Service, đồng thời có chú thích bằng tiếng Việt. Điều này giúp người học dễ liên hệ giữa lý thuyết và thực hành.

Nhờ kết hợp ba nguyên tắc trên, phương án B mang lại hiệu quả học tập cao hơn hẳn.

## Phân tích các phương án còn lại

### Phương án A

Prompt A chỉ yêu cầu giải thích khái niệm và viết ví dụ. Nội dung còn chung chung, không có hướng dẫn học theo nhiều cấp độ, không có so sánh với OOP và thiếu tính hệ thống. AI có thể trả lời ngắn gọn nhưng chưa giúp người học hiểu sâu bản chất.

### Phương án C

Prompt C tập trung ngay vào việc viết mã và cấu hình `pom.xml`, trong khi chưa giúp người học hiểu các khái niệm nền tảng của Spring AOP. Người học có thể sao chép mã nguồn nhưng vẫn chưa nắm được cách hoạt động và lý do sử dụng AOP.

## Mã nguồn Java ví dụ Aspect ghi log

```java
package com.example.demo.aop;

import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class LoggingAspect {

    @Before("execution(* com.example.demo.service.*.*(..))")
    public void beforeMethod(JoinPoint joinPoint) {
        System.out.println("[START] " + joinPoint.getSignature().getName());
    }

    @After("execution(* com.example.demo.service.*.*(..))")
    public void afterMethod(JoinPoint joinPoint) {
        System.out.println("[END] " + joinPoint.getSignature().getName());
    }
}
```

### Giải thích

- `@Aspect`: Đánh dấu đây là một Aspect dùng để xử lý các chức năng cắt ngang.
- `@Component`: Đăng ký Aspect vào Spring Container.
- `@Before`: Thực thi trước khi phương thức trong lớp Service được gọi.
- `@After`: Thực thi sau khi phương thức kết thúc.
- `JoinPoint`: Cung cấp thông tin về phương thức đang được thực thi, chẳng hạn tên phương thức hoặc tham số.

Nhờ sử dụng Spring AOP, lập trình viên không cần viết mã ghi log trong từng lớp Service mà vẫn có thể tự động ghi log cho toàn bộ hệ thống.