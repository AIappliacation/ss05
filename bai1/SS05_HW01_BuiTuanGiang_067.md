# BÀI 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

## Đáp án lựa chọn

**Phương án B**

## Phân tích

Phương án **B** là lựa chọn tối ưu nhất vì áp dụng đầy đủ kỹ thuật **Chain-of-thought Prompting (CoT)** kết hợp với **5 thành phần của Prompt** (Role, Goal, Context, Constraint, Format). Prompt không yêu cầu AI viết mã ngay mà hướng dẫn AI phân tích từng bước, từ việc xác định thu nhập tính thuế, tính toán theo từng bậc thuế, chạy thử bằng ví dụ cụ thể (dry-run), rồi mới sinh mã nguồn. Cách tiếp cận này giúp giảm đáng kể nguy cơ sai công thức, sai ranh giới các bậc thuế và lỗi làm tròn số.

### 1. Role (Vai trò)

AI được yêu cầu đóng vai **Java Developer chuyên nghiệp kiêm chuyên gia tài chính**, giúp AI kết hợp cả kiến thức lập trình và nghiệp vụ thuế.

### 2. Goal (Mục tiêu)

Viết một lớp Java tính **thuế thu nhập cá nhân lũy tiến** chính xác theo các bậc thuế được cung cấp.

### 3. Context (Ngữ cảnh)

Prompt cung cấp đầy đủ:

- Java 17.
- Thu nhập chịu thuế.
- Các khoản giảm trừ.
- Bảo hiểm.
- Toàn bộ biểu thuế lũy tiến.

Điều này giúp AI không phải tự suy diễn.

### 4. Constraint (Ràng buộc)

Prompt quy định:

- Sử dụng **BigDecimal** để tránh sai số.
- Phân tích từng bước trước khi viết mã.
- Dry-run với ví dụ cụ thể.
- Cuối cùng mới sinh mã nguồn.

Đây chính là tinh thần của **Chain-of-thought Prompting**.

### 5. Format (Định dạng)

Prompt yêu cầu đầu ra rõ ràng:

- Phân tích.
- Công thức.
- Dry-run.
- Cuối cùng mới sinh code Java hoàn chỉnh.

Nhờ đó kết quả có tính kiểm chứng và dễ đối chiếu.

## Phân tích các phương án còn lại

### Phương án A

Prompt A quá ngắn và thiếu hầu hết các thành phần quan trọng. Không có vai trò, không có ràng buộc kỹ thuật, không yêu cầu AI suy luận từng bước và cũng không quy định cách xử lý sai số tiền tệ. AI dễ sinh mã nguồn chưa chính xác hoặc hiểu sai yêu cầu.

### Phương án C

Prompt C tập trung vào tối ưu hiệu năng bằng Java Stream API song song. Tuy nhiên, bài toán tính thuế TNCN chủ yếu là bài toán nghiệp vụ, không phải bài toán xử lý dữ liệu lớn. Việc sử dụng Stream song song không làm tăng độ chính xác mà còn có thể khiến thuật toán phức tạp hơn, trong khi không giải quyết được nguy cơ sai logic tính thuế.

## Mã nguồn Java

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    private static final BigDecimal PERSONAL_DEDUCTION =
            new BigDecimal("11000000");

    private static final BigDecimal DEPENDENT_DEDUCTION =
            new BigDecimal("4400000");

    private static final BigDecimal INSURANCE_RATE =
            new BigDecimal("0.105");

    public static BigDecimal calculateTax(
            BigDecimal totalIncome,
            int dependents,
            boolean hasInsurance) {

        BigDecimal insurance = BigDecimal.ZERO;

        if (hasInsurance) {
            insurance = totalIncome.multiply(INSURANCE_RATE);
        }

        BigDecimal taxableIncome = totalIncome
                .subtract(PERSONAL_DEDUCTION)
                .subtract(DEPENDENT_DEDUCTION.multiply(BigDecimal.valueOf(dependents)))
                .subtract(insurance);

        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        BigDecimal tax = BigDecimal.ZERO;

        BigDecimal[] limits = {
                new BigDecimal("5000000"),
                new BigDecimal("10000000"),
                new BigDecimal("18000000"),
                new BigDecimal("32000000"),
                new BigDecimal("52000000"),
                new BigDecimal("80000000")
        };

        BigDecimal[] rates = {
                new BigDecimal("0.05"),
                new BigDecimal("0.10"),
                new BigDecimal("0.15"),
                new BigDecimal("0.20"),
                new BigDecimal("0.25"),
                new BigDecimal("0.30"),
                new BigDecimal("0.35")
        };

        BigDecimal previous = BigDecimal.ZERO;
        BigDecimal remaining = taxableIncome;

        for (int i = 0; i < limits.length; i++) {

            BigDecimal range = limits[i].subtract(previous);

            if (remaining.compareTo(range) <= 0) {
                tax = tax.add(remaining.multiply(rates[i]));
                return tax.setScale(2, RoundingMode.HALF_UP);
            }

            tax = tax.add(range.multiply(rates[i]));
            remaining = remaining.subtract(range);
            previous = limits[i];
        }

        tax = tax.add(remaining.multiply(rates[6]));

        return tax.setScale(2, RoundingMode.HALF_UP);
    }
}
```