# BÀI TẬP 5 - SESSION 08

## Thực hành Thiết kế Cổng Kiểm toán đối soát giao dịch

- Họ và tên: Đỗ Hoàng Anh
- Môn học: IT212 - Ứng dụng AI trong học tập

---

## 1. Ý đồ thiết kế

Hệ thống chuẩn hóa thời gian giao dịch của Core Banking và đối tác về UTC trước khi so sánh. Giao dịch được đối soát theo `id`; nếu thiếu giao dịch đối ứng, lệch số tiền, trạng thái hoặc thời điểm UTC thì tạo `ReconciliationError` và ghi log. Với quy mô 5 triệu giao dịch/ngày, đối soát tại database là phương án chính; Java Service phù hợp cho xử lý nghiệp vụ theo lô.

---

## 2. Prompt 1 - Options & Trade-offs

```text
Bạn là System Designer cho SecureBank. Hãy so sánh 2 phương án đối soát giao dịch giữa Core Banking và Visa/Mastercard:

1. Nạp toàn bộ hai danh sách vào Java Collection và đối soát trong bộ nhớ.
2. Đối soát tại database bằng SQL JOIN theo transaction id.

Bối cảnh: tối đa 5 triệu giao dịch/ngày. Lập bảng so sánh về cơ chế xử lý, thời gian xử lý, tiêu thụ RAM, khả năng mở rộng, rủi ro và độ phù hợp. Kết luận chọn một phương án chính, giải thích ngắn gọn và đề xuất cách triển khai an toàn.
```

### Log phản hồi AI - Lượt 1

| Tiêu chí             | Java Collection trong bộ nhớ                              | SQL JOIN tại Database                                  |
| -------------------- | --------------------------------------------------------- | ------------------------------------------------------ |
| Cơ chế               | Nạp hai danh sách, tạo `Map<id, Transaction>` rồi so sánh | Lưu dữ liệu staging và `JOIN` theo `transaction_id`    |
| Hiệu năng            | Tra cứu nhanh `O(n + m)` nhưng chịu giới hạn heap JVM     | Tốt khi có index; DB tối ưu join, có thể chạy theo lô  |
| RAM                  | Rất cao: phải giữ gần 10 triệu object và Map trong RAM    | Thấp ở tầng ứng dụng; chủ yếu dùng tài nguyên DB       |
| Khả năng mở rộng     | Khó mở rộng khi dữ liệu tăng; dễ `OutOfMemoryError`       | Tốt hơn: phân vùng bảng, index, batch, replica/cluster |
| Rủi ro               | GC lớn, lỗi một job có thể làm đầy heap                   | Cần thiết kế index, transaction và tải DB hợp lý       |
| Phù hợp 5 triệu/ngày | Không phù hợp để nạp toàn bộ một lần                      | Phù hợp hơn                                            |

**Kết luận:** Chọn SQL JOIN ở database làm phương án chính cho 5 triệu giao dịch/ngày. Java Service nên đọc theo batch hoặc stream để chuẩn hóa dữ liệu, ghi lỗi và điều phối quy trình; không nên nạp toàn bộ dữ liệu vào một JVM.

---

## 3. Prompt 2 - What-if về lệch múi giờ

```text
Bạn là Java Time API Specialist. Core Banking ghi thời gian theo GMT+7, còn Visa/Mastercard ghi theo GMT+0. Nếu so sánh ngày giờ trực tiếp thì có thể lệch ngày và tạo false discrepancy.

Hãy giải thích vấn đề và đề xuất cách chuẩn hóa bằng Java 8 Date Time API. Dùng ZonedDateTime, ZoneId.of("Asia/Ho_Chi_Minh") cho Core Banking, ZoneOffset.UTC cho đối tác; chuyển cả hai về UTC trước khi đối soát. Nêu ví dụ Java ngắn và khuyến nghị cách so sánh đúng.
```

### Log phản hồi AI - Lượt 2

Nếu Core Banking ghi `2026-06-25 00:30:00` tại GMT+7, thời điểm UTC thực tế là `2026-06-24T17:30:00Z`. So sánh trực tiếp chuỗi ngày giờ với dữ liệu đối tác UTC sẽ sai ngày. Cần gắn đúng múi giờ nguồn rồi chuyển về cùng một `Instant` hoặc `ZonedDateTime` UTC.

```java
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;

LocalDateTime coreLocalTime = LocalDateTime.parse(
        "2026-06-25T00:30:00"
);

ZonedDateTime coreTime = coreLocalTime.atZone(
        ZoneId.of("Asia/Ho_Chi_Minh")
);

ZonedDateTime partnerTime = ZonedDateTime.parse(
        "2026-06-24T17:30:00Z"
);

Instant coreUtc = coreTime.withZoneSameInstant(ZoneOffset.UTC).toInstant();
Instant partnerUtc = partnerTime.withZoneSameInstant(ZoneOffset.UTC).toInstant();

boolean sameTransactionTime = coreUtc.equals(partnerUtc);
```

Khuyến nghị: lưu và so sánh `Instant` hoặc `ZonedDateTime` đã chuẩn hóa UTC; không so sánh trực tiếp `LocalDateTime`/chuỗi thời gian của hai hệ thống khác múi giờ.

---

## 4. Prompt 3 - Sinh mã nguồn ReconciliationService

```text
Bạn là Senior Java Spring Boot Developer. Hãy viết code Java 17 production-ready cho dịch vụ đối soát giao dịch.

Bối cảnh:
- Core Banking dùng GMT+7, đối tác dùng GMT+0.
- Cần đối soát theo id giữa List<Transaction> coreTxns và List<Transaction> partnerTxns.
- Transaction gồm: String id, BigDecimal amount, String status, ZonedDateTime transactionTime.

Yêu cầu:
1. Trước khi so sánh, chuẩn hóa transactionTime về UTC bằng withZoneSameInstant(ZoneOffset.UTC).
2. So sánh theo id. Nếu thiếu giao dịch đối ứng, amount khác, status khác hoặc thời điểm UTC khác thì tạo bản ghi ReconciliationError.
3. Log chi tiết từng lỗi và log tổng kết bằng Lombok @Slf4j.
4. Dùng @Service, code null-safe, không dùng double cho tiền.
5. Phương thức chính: reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns).
6. Trước code, đưa phác thảo thuật toán ngắn theo từng bước; không cần trình bày suy luận nội bộ chi tiết.
7. Xuất đầy đủ các class/record cần thiết, không pseudo-code.
```

### Log phản hồi AI - Lượt 3

#### Phác thảo thuật toán

1. Chuyển danh sách `null` thành danh sách rỗng và chuẩn hóa từng thời điểm về UTC.
2. Lập `Map` dữ liệu đối tác theo `id` để tra cứu nhanh.
3. Duyệt giao dịch Core Banking, tìm giao dịch đối ứng theo `id`.
4. Tạo `ReconciliationError` khi thiếu bản ghi đối tác, lệch tiền, trạng thái hoặc `Instant` UTC.
5. Duyệt ngược dữ liệu đối tác để phát hiện giao dịch chỉ xuất hiện ở đối tác.
6. Ghi log từng lỗi và log tổng kết, sau đó trả về danh sách lỗi không thể sửa.

#### File `Transaction.java`

```java
import java.math.BigDecimal;
import java.time.ZonedDateTime;

public record Transaction(
        String id,
        BigDecimal amount,
        String status,
        ZonedDateTime transactionTime
) {
}
```

#### File `ReconciliationError.java`

```java
import java.math.BigDecimal;
import java.time.Instant;

public record ReconciliationError(
        String transactionId,
        String reason,
        BigDecimal coreAmount,
        BigDecimal partnerAmount,
        String coreStatus,
        String partnerStatus,
        Instant coreTimeUtc,
        Instant partnerTimeUtc
) {
}
```

#### File `ReconciliationService.java`

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.Instant;
import java.time.ZoneOffset;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Objects;

@Slf4j
@Service
public class ReconciliationService {

    public List<ReconciliationError> reconcile(
            List<Transaction> coreTxns,
            List<Transaction> partnerTxns
    ) {
        List<Transaction> normalizedCoreTxns = normalizeAll(coreTxns, "CORE");
        List<Transaction> normalizedPartnerTxns = normalizeAll(partnerTxns, "PARTNER");

        Map<String, Transaction> partnerById = indexById(normalizedPartnerTxns, "PARTNER");
        Map<String, Transaction> coreById = indexById(normalizedCoreTxns, "CORE");
        List<ReconciliationError> errors = new ArrayList<>();

        for (Transaction coreTransaction : normalizedCoreTxns) {
            Transaction partnerTransaction = partnerById.get(coreTransaction.id());

            if (partnerTransaction == null) {
                addError(
                        errors,
                        new ReconciliationError(
                                coreTransaction.id(),
                                "MISSING_PARTNER_TRANSACTION",
                                coreTransaction.amount(),
                                null,
                                coreTransaction.status(),
                                null,
                                toInstant(coreTransaction),
                                null
                        )
                );
                continue;
            }

            if (isDifferent(coreTransaction, partnerTransaction)) {
                addError(
                        errors,
                        new ReconciliationError(
                                coreTransaction.id(),
                                buildReason(coreTransaction, partnerTransaction),
                                coreTransaction.amount(),
                                partnerTransaction.amount(),
                                coreTransaction.status(),
                                partnerTransaction.status(),
                                toInstant(coreTransaction),
                                toInstant(partnerTransaction)
                        )
                );
            }
        }

        for (Transaction partnerTransaction : normalizedPartnerTxns) {
            if (!coreById.containsKey(partnerTransaction.id())) {
                addError(
                        errors,
                        new ReconciliationError(
                                partnerTransaction.id(),
                                "MISSING_CORE_TRANSACTION",
                                null,
                                partnerTransaction.amount(),
                                null,
                                partnerTransaction.status(),
                                null,
                                toInstant(partnerTransaction)
                        )
                );
            }
        }

        log.info(
                "Reconciliation completed: coreTransactions={}, partnerTransactions={}, discrepancies={}",
                normalizedCoreTxns.size(),
                normalizedPartnerTxns.size(),
                errors.size()
        );

        return List.copyOf(errors);
    }

    private List<Transaction> normalizeAll(List<Transaction> transactions, String source) {
        if (transactions == null || transactions.isEmpty()) {
            return List.of();
        }

        List<Transaction> normalizedTransactions = new ArrayList<>();

        for (Transaction transaction : transactions) {
            if (isValid(transaction)) {
                normalizedTransactions.add(normalizeToUtc(transaction));
            } else {
                log.warn("Skipping invalid transaction: source={}, transaction={}", source, transaction);
            }
        }

        return normalizedTransactions;
    }

    private boolean isValid(Transaction transaction) {
        return transaction != null
                && transaction.id() != null
                && !transaction.id().isBlank()
                && transaction.amount() != null
                && transaction.status() != null
                && !transaction.status().isBlank()
                && transaction.transactionTime() != null;
    }

    private Transaction normalizeToUtc(Transaction transaction) {
        return new Transaction(
                transaction.id().trim(),
                transaction.amount(),
                transaction.status().trim(),
                transaction.transactionTime().withZoneSameInstant(ZoneOffset.UTC)
        );
    }

    private Map<String, Transaction> indexById(List<Transaction> transactions, String source) {
        Map<String, Transaction> transactionsById = new HashMap<>();

        for (Transaction transaction : transactions) {
            Transaction existing = transactionsById.putIfAbsent(transaction.id(), transaction);

            if (existing != null) {
                throw new IllegalArgumentException(
                        "Duplicate transaction id in " + source + ": " + transaction.id()
                );
            }
        }

        return transactionsById;
    }

    private boolean isDifferent(Transaction coreTransaction, Transaction partnerTransaction) {
        return coreTransaction.amount().compareTo(partnerTransaction.amount()) != 0
                || !Objects.equals(coreTransaction.status(), partnerTransaction.status())
                || !toInstant(coreTransaction).equals(toInstant(partnerTransaction));
    }

    private String buildReason(Transaction coreTransaction, Transaction partnerTransaction) {
        List<String> reasons = new ArrayList<>();

        if (coreTransaction.amount().compareTo(partnerTransaction.amount()) != 0) {
            reasons.add("AMOUNT_MISMATCH");
        }

        if (!Objects.equals(coreTransaction.status(), partnerTransaction.status())) {
            reasons.add("STATUS_MISMATCH");
        }

        if (!toInstant(coreTransaction).equals(toInstant(partnerTransaction))) {
            reasons.add("TIME_UTC_MISMATCH");
        }

        return String.join(",", reasons);
    }

    private Instant toInstant(Transaction transaction) {
        return transaction.transactionTime().toInstant();
    }

    private void addError(
            List<ReconciliationError> errors,
            ReconciliationError error
    ) {
        errors.add(error);

        log.warn(
                "Reconciliation discrepancy: id={}, reason={}, coreAmount={}, partnerAmount={}, "
                        + "coreStatus={}, partnerStatus={}, coreTimeUtc={}, partnerTimeUtc={}",
                error.transactionId(),
                error.reason(),
                error.coreAmount(),
                error.partnerAmount(),
                error.coreStatus(),
                error.partnerStatus(),
                error.coreTimeUtc(),
                error.partnerTimeUtc()
        );
    }
}
```
