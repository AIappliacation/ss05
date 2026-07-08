# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Quy trình Cải tiến đầu ra - Robustness & Maintainability)

## 1. Phân tích các lỗ hổng của mã nguồn ban đầu

Đoạn mã trên tuy có thể chạy nhưng chưa đáp ứng yêu cầu của một hệ thống ngân hàng thực tế. Các lỗ hổng chính gồm:

### 1. Thiếu Transaction Management

Hai tài khoản được cập nhật bằng hai lần `save()` độc lập. Nếu lưu tài khoản nguồn thành công nhưng lưu tài khoản đích thất bại thì dữ liệu sẽ bị mất tính nhất quán.

### 2. Thiếu Validation dữ liệu

Chương trình chưa kiểm tra:

- `fromAccountId` hoặc `toAccountId` có tồn tại hay không.
- Hai tài khoản có được phép giống nhau không.
- `amount` có lớn hơn 0 hay không.
- Số dư tài khoản nguồn có đủ để chuyển tiền hay không.

Điều này có thể gây `NullPointerException` hoặc cho phép chuyển số tiền không hợp lệ.

### 3. Không xử lý Exception

Đoạn mã không ném ra các `Custom Exception` phù hợp như:

- AccountNotFoundException
- InsufficientBalanceException
- InvalidAmountException

Việc này khiến việc xác định nguyên nhân lỗi trở nên khó khăn.

### 4. Không có Logging

Không ghi log khi bắt đầu, thành công hoặc thất bại của giao dịch, gây khó khăn cho việc theo dõi và kiểm toán.

---

# Vòng 1 - Prompt cải tiến (Robustness)

```text
Hãy đóng vai Java Backend Developer.

Phân tích đoạn mã sau và cải tiến tính Robustness.

Yêu cầu:

- Kiểm tra tài khoản nguồn và đích có tồn tại.
- Kiểm tra amount > 0.
- Kiểm tra số dư đủ để chuyển tiền.
- Nếu có lỗi hãy ném các Custom Exception:
  - AccountNotFoundException
  - InvalidAmountException
  - InsufficientBalanceException

Giữ nguyên cấu trúc Spring Boot và trả về mã Java hoàn chỉnh.
```

---

# Vòng 2 - Prompt cải tiến (Maintainability)

```text
Tiếp tục cải tiến đoạn mã ở bước trước.

Yêu cầu:

- Thêm @Transactional để đảm bảo tính ACID.
- Sử dụng Lombok (@RequiredArgsConstructor và @Slf4j).
- Ghi log khi:
  - Bắt đầu giao dịch.
  - Thành công.
  - Thất bại.
- Tuân thủ Clean Code và Spring Boot Best Practices.
```

---

# Vòng 3 - Prompt cải tiến (Context-specific Tuning)

```text
Tiếp tục cải tiến đoạn mã.

Yêu cầu:

- Phương thức transfer trả về TransactionResult.
- TransactionResult gồm:
  - success
  - message
  - remainingBalance
- Viết JUnit 5 test cho trường hợp:
  - Không đủ số dư.
- Trả về toàn bộ mã nguồn Java và test case.
```

---

# Mã nguồn Java sau khi tối ưu

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(
            Long fromId,
            Long toId,
            double amount) {

        if (amount <= 0) {
            throw new InvalidAmountException("Amount must be greater than 0");
        }

        Account from = accountRepository.findById(fromId)
                .orElseThrow(() ->
                        new AccountNotFoundException("Source account not found"));

        Account to = accountRepository.findById(toId)
                .orElseThrow(() ->
                        new AccountNotFoundException("Destination account not found"));

        if (from.getBalance() < amount) {
            throw new InsufficientBalanceException("Insufficient balance");
        }

        log.info("Transfer {} from {} to {}", amount, fromId, toId);

        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);
        accountRepository.save(to);

        log.info("Transfer completed");

        return new TransactionResult(
                true,
                "Transfer successful",
                from.getBalance()
        );
    }
}
```

---

# JUnit 5 Test

```java
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertThrows;

class AccountServiceTest {

    @Test
    void shouldThrowExceptionWhenBalanceNotEnough() {

        AccountRepository repository = new FakeAccountRepository();

        AccountService service =
                new AccountService(repository);

        assertThrows(
                InsufficientBalanceException.class,
                () -> service.transfer(1L, 2L, 1_000_000)
        );
    }
}
```