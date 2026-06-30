
---

# BÀI 5: Thực hành Thiết kế Cổng Kiểm toán đối soát giao dịch (Creative/Advanced)

### 1. Ý đồ thiết kế quy trình đối soát giao dịch
Quy trình 3 bước này áp dụng phương pháp thiết kế từ tổng quan đến chi tiết (Top-Down Design), phù hợp với quy trình phát triển phần mềm chuẩn:
* **Bước 1 (Quyết định kiến trúc):** Đối soát (Reconciliation) là bài toán xử lý dữ liệu lớn. Việc ép AI so sánh giữa xử lý trên RAM (Application layer) và xử lý dưới DB (Data layer) giúp xác định giới hạn vật lý của hệ thống (Bottleneck) khi tải lên tới 5 triệu dòng/ngày, từ đó chọn ra hướng đi an toàn nhất.
* **Bước 2 (Giải quyết bài toán Domain cụ thể):** Lệch múi giờ là bài toán kinh điển trong tích hợp tài chính quốc tế. Đưa ra kịch bản What-if ép AI phải áp dụng đúng công cụ của Java 8 (ZonedDateTime) để tạo ra một "chuẩn chung" (UTC) trước khi xử lý logic, tránh các lỗi sai lệch dữ liệu ngớ ngẩn (false positives).
* **Bước 3 (Thực thi mã nguồn):** Kết hợp kết quả từ 2 bước trên, cộng với kỹ thuật Chain-of-Thought (CoT) để AI suy luận tuần tự, đảm bảo mã nguồn Java sinh ra xử lý tốt các cấu trúc dữ liệu tra cứu nhanh (HashMap) và ghi log kiểm toán đầy đủ, sẵn sàng cho môi trường Production.

---

### 2. Nội dung 3 Prompt được thiết kế

**Prompt Bước 1 (Tư vấn giải pháp đối soát):**
> **[Role & Context]** Hãy đóng vai trò là một System Architect. Tôi đang thiết kế Cổng Kiểm toán đối soát giao dịch cho SecureBank. Mỗi ngày cần đối soát dữ liệu giữa Core Banking và Visa/Mastercard.
> **[Options & Trade-offs]** Hãy đề xuất và lập bảng so sánh chi tiết giữa 2 phương án đối soát:
> - Phương án 1: Đối soát trực tiếp trong bộ nhớ (Nạp toàn bộ 2 danh sách vào Java Collection để duyệt).
> - Phương án 2: Thực hiện đối soát ở tầng database bằng câu lệnh SQL Join.
> Tiêu chí so sánh: Hiệu năng, Mức tiêu thụ RAM, và Khả năng mở rộng (Scalability) khi số lượng giao dịch lên tới 5 triệu giao dịch/ngày.

**Prompt Bước 2 (Phân tích kịch bản What-if):**
> **[Role & Context]** Tiếp tục với vai trò System Architect. Khi đối soát, chúng ta gặp một vấn đề về thời gian.
> **[What-if Scenario]** Chuyện gì xảy ra nếu múi giờ giao dịch của Core Banking lưu là (GMT+7) còn đối tác Visa gửi file với múi giờ (GMT+0) dẫn đến việc so sánh ngày tháng bị sai lệch? 
> **[Problem Solving]** Hãy đề xuất cách giải quyết bằng Java 8 Date Time API (cụ thể là `ZonedDateTime`) để chuẩn hóa thời gian về cùng một múi giờ UTC trước khi đối soát.

**Prompt Bước 3 (Sinh mã nguồn với CoT):**
> **[Role & Context]** Bây giờ, hãy chuyển sang vai trò Senior Java Developer. 
> **[Tasks - CoT & Implementation]** Hãy áp dụng cấu trúc suy nghĩ từng bước (Chain-of-Thought) để viết mã nguồn Java Spring Boot cho dịch vụ `ReconciliationService` với phương thức `reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns)`. 
> **[Constraints]**:
> 1. Trình bày các bước suy luận trước khi viết code (Cách tối ưu vòng lặp so sánh thay vì O(N^2)).
> 2. Chuẩn hóa thời gian về UTC bằng `ZonedDateTime` như đã phân tích.
> 3. So sánh khớp theo ID. Nếu lệch số tiền hoặc trạng thái thì tạo bản ghi lỗi (ví dụ đối tượng `DiscrepancyRecord`) đưa vào danh sách trả về.
> 4. Ghi log chi tiết toàn bộ quá trình bằng `@Slf4j`.

---

### 3. Minh chứng thực tế (Log chat Iterative Prompting)

Dưới đây là mô phỏng quá trình tương tác thực tế với AI qua 3 lượt chat:

#### [LƯỢT CHAT 1 - BƯỚC 1]

**USER:** *(Gửi nội dung Prompt Bước 1)*

**AI:** Chào bạn, với khối lượng 5 triệu giao dịch/ngày, việc lựa chọn nơi thực hiện đối soát (Application Memory hay Database) quyết định sự sống còn của hệ thống. Dưới đây là bảng phân tích Trade-offs:

| Tiêu chí | P.A 1: In-Memory (Java Collections) | P.A 2: Database SQL Join |
| :--- | :--- | :--- |
| **Cơ chế hoạt động** | Parse file CSV/JSON, nạp vào `HashMap` trên RAM của Java, duyệt để tìm điểm khác biệt. | Import dữ liệu thô vào các bảng tạm (Temp tables), dùng lệnh `SELECT ... JOIN ... WHERE a.amount <> b.amount`. |
| **Mức tiêu thụ RAM** | **Cực kỳ cao (Thảm họa).** 5 triệu object x 2 danh sách = 10 triệu objects. Cộng thêm Java Overhead, hệ thống có thể tốn 5GB - 10GB RAM chỉ để lưu biến. Rất dễ bị `OutOfMemoryError`. | **Rất thấp.** RAM của ứng dụng Java gần như không bị ảnh hưởng vì DB Engine xử lý việc map dữ liệu trên đĩa (Disk) và Cache nội bộ của DB. |
| **Hiệu năng (Performance)** | Rất nhanh nếu đủ RAM, do thao tác so sánh trên bộ nhớ là O(1) với HashMap. Tuy nhiên, thời gian Garbage Collection (GC) dọn dẹp hàng triệu object sẽ làm ứng dụng bị treo (Stop-the-world). | Nhanh và ổn định nếu đánh Index đúng trên cột `Transaction_ID`. Tận dụng sức mạnh tối ưu Query của Engine SQL. |
| **Khả năng mở rộng (Scale)** | Kém. Không thể scale ra nhiều node dễ dàng vì dữ liệu đối soát phải nằm nguyên trên 1 cục RAM để so sánh. | Rất tốt. CSDL được sinh ra để JOIN dữ liệu lớn. Có thể dùng Partitioning hoặc Batch processing chia nhỏ để đối soát. |

**Kết luận:** Với 5 triệu giao dịch/ngày, **Phương án 2 (SQL Join hoặc Batch Processing trong DB)** là giải pháp khôn ngoan nhất. Phương án 1 chỉ nên dùng nếu áp dụng kỹ thuật chia lô nhỏ (Chunking/Batching) khoảng 10,000 dòng/lần đọc.

---

#### [LƯỢT CHAT 2 - BƯỚC 2]

**USER:** *(Gửi nội dung Prompt Bước 2)*

**AI:** Một kịch bản rất nguy hiểm! 
**Chuyện gì xảy ra nếu không xử lý lệch múi giờ?**
Nếu giao dịch xảy ra lúc `07:00 sáng` tại Việt Nam (GMT+7). Khi Visa ghi nhận, họ sẽ lưu là `00:00 sáng` (GMT+0). Nếu ta dùng `LocalDateTime` hoặc chuỗi String để so sánh trực tiếp: `"2026-06-25T07:00:00" != "2026-06-25T00:00:00"`, hệ thống sẽ báo cáo đây là một giao dịch bị sai lệch thời gian (False Discrepancy), làm đội ngũ vận hành phải kiểm tra tay hàng triệu giao dịch mỗi ngày.

**Cách giải quyết bằng Java 8 Date Time API:**
Sử dụng `ZonedDateTime` để gắn đúng múi giờ cho từng luồng dữ liệu, sau đó ép tất cả về chung một chuẩn là **UTC (Zulu time)** trước khi gọi hàm `.isEqual()`.
1. Core Txn (GMT+7): `ZonedDateTime.parse("2026-06-25T07:00:00+07:00")`
2. Visa Txn (GMT+0): `ZonedDateTime.parse("2026-06-25T00:00:00Z")`
3. Chuẩn hóa: Dùng `.withZoneSameInstant(ZoneOffset.UTC)` cho cả 2 biến. Lúc này giá trị của chúng sẽ bằng nhau tuyệt đối.

---

#### [LƯỢT CHAT 3 - BƯỚC 3]

**USER:** *(Gửi nội dung Prompt Bước 3)*

**AI:** **[Suy luận từng bước - CoT]**
1. **Tránh độ phức tạp O(N^2):** Thay vì dùng 2 vòng lặp lồng nhau để tìm giao dịch đối tác khớp với giao dịch Core, tôi sẽ chuyển `partnerTxns` thành một cấu trúc `HashMap<String, Transaction>` với Key là `transactionId`. Tra cứu lúc này chỉ mất thời gian O(1).
2. **Duyệt qua danh sách Core:** Vòng lặp chính sẽ chạy trên danh sách giao dịch nội bộ. Lấy ra giao dịch đối tác tương ứng từ Map.
3. **Chuẩn hóa thời gian:** Nếu tìm thấy, thực hiện parse và chuyển đổi `ZonedDateTime` của cả 2 về UTC.
4. **Đối chiếu (Reconciliation):** So sánh `amount`, `status`, và thời gian. Nếu có bất kỳ sai lệch nào, khởi tạo một đối tượng `DiscrepancyRecord` và thêm vào danh sách kết quả.
5. **Logging:** Ghi nhận số lượng đối soát, số lượng bị lệch, và các trường hợp không tìm thấy (Missing in Partner).

**[Mã nguồn Java Spring Boot]**

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.function.Function;
import java.util.stream.Collectors;

@Slf4j
@Service
public class ReconciliationService {

    /**
     * Hàm đối soát giao dịch (Lưu ý: Trong thực tế với 5M records, nên chia Chunk/Batch)
     */
    public List<DiscrepancyRecord> reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns) {
        log.info("Bắt đầu đối soát. Giao dịch Core: {}, Giao dịch Đối tác: {}", coreTxns.size(), partnerTxns.size());
        List<DiscrepancyRecord> discrepancies = new ArrayList<>();

        // Bước 1: Chuyển danh sách Partner thành HashMap để tra cứu nhanh O(1)
        Map<String, Transaction> partnerMap = partnerTxns.stream()
                .collect(Collectors.toMap(Transaction::getId, Function.identity(), (t1, t2) -> t1));

        // Bước 2: Duyệt từng giao dịch của Core để đối chiếu
        for (Transaction coreTxn : coreTxns) {
            Transaction partnerTxn = partnerMap.get(coreTxn.getId());

            if (partnerTxn == null) {
                log.warn("Giao dịch [{}] có trong Core nhưng không tìm thấy ở Đối tác!", coreTxn.getId());
                discrepancies.add(new DiscrepancyRecord(coreTxn.getId(), "MISSING_IN_PARTNER", "Không có dữ liệu đối tác"));
                continue;
            }

            // Bước 3: Chuẩn hóa thời gian về UTC
            ZonedDateTime coreUtcTime = coreTxn.getTimestamp().withZoneSameInstant(ZoneOffset.UTC);
            ZonedDateTime partnerUtcTime = partnerTxn.getTimestamp().withZoneSameInstant(ZoneOffset.UTC);

            boolean hasDiscrepancy = false;
            StringBuilder reason = new StringBuilder();

            // Bước 4: So sánh logic nghiệp vụ
            if (Double.compare(coreTxn.getAmount(), partnerTxn.getAmount()) != 0) {
                hasDiscrepancy = true;
                reason.append(String.format("Lệch số tiền (Core: %s, Partner: %s). ", coreTxn.getAmount(), partnerTxn.getAmount()));
            }

            if (!coreTxn.getStatus().equalsIgnoreCase(partnerTxn.getStatus())) {
                hasDiscrepancy = true;
                reason.append(String.format("Lệch trạng thái (Core: %s, Partner: %s). ", coreTxn.getStatus(), partnerTxn.getStatus()));
            }

            if (!coreUtcTime.isEqual(partnerUtcTime)) {
                hasDiscrepancy = true;
                reason.append("Lệch thời gian giao dịch thực tế. ");
            }

            // Bước 5: Đóng gói bản ghi lỗi
            if (hasDiscrepancy) {
                log.error("Phát hiện sai lệch tại giao dịch [{}]: {}", coreTxn.getId(), reason.toString().trim());
                discrecrepancies.add(new DiscrepancyRecord(coreTxn.getId(), "DATA_MISMATCH", reason.toString().trim()));
            }
        }

        log.info("Quá trình đối soát hoàn tất. Phát hiện {} giao dịch sai lệch.", discrepancies.size());
        return discrepancies;
    }
}

// --- DTO mô phỏng ---
@lombok.Data
@lombok.AllArgsConstructor
class Transaction {
    private String id;
    private double amount;
    private String status;
    private ZonedDateTime timestamp; // Đã tích hợp sẵn múi giờ gốc
}

@lombok.Data
@lombok.AllArgsConstructor
class DiscrepancyRecord {
    private String transactionId;
    private String errorType;
    private String description;
}