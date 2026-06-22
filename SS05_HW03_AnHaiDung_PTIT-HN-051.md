1. Phân tích các lỗ hổng của mã nguồn ban đầu
Thiếu Transaction: Không có @Transactional. Nếu hệ thống sập sau khi trừ tiền tài khoản from nhưng chưa kịp cộng tiền cho tài khoản to, tiền của khách hàng sẽ bị mất hoàn toàn (Vi phạm tính Atomicity).

Thiếu Validation: Sử dụng .orElse(null) dễ gây lỗi sập chương trình (NullPointerException). Chưa kiểm tra điều kiện tài khoản nguồn có đủ số dư không, hoặc số tiền chuyển có bị âm hay bằng 0 không.

Thiếu Exception Handling & Logging: Không có cơ chế bắt lỗi và hoàn toàn thiếu Log ghi vết khiến việc tra soát lỗi khi xảy ra sự cố giao dịch là bất khả thi.

2. Nội dung 3 lượt Prompt cải tiến tương ứng
Vòng 1 (Robustness)
Hãy đóng vai trò là một Java Backend Developer. Hãy cải tiến hàm transfer trong class AccountService ở trên bằng cách bổ sung kiểm tra dữ liệu đầu vào. Nếu tài khoản from hoặc to không tìm thấy, số tiền amount nhỏ hơn hoặc bằng 0, hoặc tài khoản gửi không đủ số dư, hãy ném các Custom Exception tương ứng như AccountNotFoundException, InvalidAmountException, InsufficientBalanceException.

Vòng 2 (Maintainability/Clean Code)
Giữ vai trò chuyên gia Refactor code. Tiếp tục cải tiến đoạn code ở Vòng 1 bằng cách tích hợp Framework Spring Boot và thư viện Lombok. Thêm annotation @Transactional để quản lý giao dịch an toàn và tích hợp @RequiredArgsConstructor kèm @Slf4j để thực hiện ghi log thông tin giao dịch chuyên nghiệp.

Vòng 3 (Context-specific Tuning)
Tiếp tục tối ưu mã nguồn ở Vòng 2: Thay đổi kiểu trả về của hàm transfer sang đối tượng TransactionResult chứa các thông tin (status, message, transactionId, timestamp). Sau đó, hãy viết một lớp kiểm thử JUnit 5 (AccountServiceTest) sử dụng Mockito để test cho kịch bản: Chuyển tiền thất bại do tài khoản không đủ số dư.

3. Mã nguồn Java và test case JUnit đã tối ưu do AI sinh ra
Java
// 1. TransactionResult.java
import lombok.AllArgsConstructor;
import lombok.Getter;
import java.time.LocalDateTime;

@Getter
@AllArgsConstructor
public class TransactionResult {
    private final String status;
    private final String message;
    private final String transactionId;
    private final LocalDateTime timestamp;
}

// 2. AccountService.java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.time.LocalDateTime;
import java.util.UUID;

@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, double amount) {
        String txId = UUID.randomUUID().toString();
        log.info("[TXID: {}] Bắt đầu chuyển tiền từ {} sang {} số tiền: {}", txId, fromAccountId, toAccountId, amount);

        if (amount <= 0) {
            throw new InvalidAmountException("Số tiền chuyển phải lớn hơn 0");
        }

        Account from = accountRepository.findById(fromAccountId)
                .orElseThrow(() -> new AccountNotFoundException("Không tìm thấy tài khoản nguồn"));

        Account to = accountRepository.findById(toAccountId)
                .orElseThrow(() -> new AccountNotFoundException("Không tìm thấy tài khoản đích"));

        if (from.getBalance() < amount) {
            log.error("[TXID: {}] Thất bại: Tài khoản không đủ số dư", txId);
            throw new InsufficientBalanceException("Số dư tài khoản không đủ");
        }

        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);
        accountRepository.save(to);

        log.info("[TXID: {}] Giao dịch thành công", txId);
        return new TransactionResult("SUCCESS", "Thành công", txId, LocalDateTime.now());
    }
}

// 3. AccountServiceTest.java (JUnit 5)
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import java.util.Optional;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
public class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    public void testTransfer_InsufficientBalance_ThrowsException() {
        Long fromId = 1L; Long toId = 2L;

        Account fromAccount = new Account();
        fromAccount.setId(fromId);
        fromAccount.setBalance(100.0); // Số dư thấp hơn số tiền cần chuyển

        Account toAccount = new Account();
        toAccount.setId(toId);
        toAccount.setBalance(100.0);

        when(accountRepository.findById(fromId)).thenReturn(Optional.of(fromAccount));
        when(accountRepository.findById(toId)).thenReturn(Optional.of(toAccount));

        assertThrows(InsufficientBalanceException.class, () -> {
            accountService.transfer(fromId, toId, 300.0);
        });
    }
}