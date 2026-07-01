# BÀI 5: BÀI TẬP SÁNG TẠO - KHỞI TẠO WORKFLOW SRS HOÀN CHỈNH

---

### 1. Phân tích & Thiết kế Luồng Nghiệp vụ
Tính năng **"Gợi ý sản phẩm thông minh" (AI Product Recommendation)** hoạt động bằng cách kết hợp thông tin sản phẩm người dùng đang xem với lịch sử mua hàng trước đó của họ (nếu có) để đưa ra các gợi ý có tính cá nhân hóa cao.

#### A. Xác định Input/Output
* **Đầu vào (Input):**
  * `productId` (Long, bắt buộc): ID của sản phẩm hiện tại mà người dùng đang xem.
  * `userId` (Long, tùy chọn): ID của người dùng đã đăng nhập. Nếu người dùng là khách vãng lai (Guest), giá trị này sẽ là `null`.
* **Đầu ra (Output):**
  * Danh sách chứa tối đa **5 sản phẩm gợi ý** (`List<ProductDTO>`) kèm theo thông tin cơ bản (ID, tên, giá, ảnh, đánh giá trung bình) và được sắp xếp theo mức độ liên quan giảm dần.

#### B. Sơ đồ luồng nghiệp vụ (ASCII Flowchart)
```text
  +---------------------------------------------------------+
  |               Người dùng xem sản phẩm X                 |
  +---------------------------------------------------------+
                               |
                               v
             Gửi API Request(productId, userId)
                               |
                               v
                  +--------------------------+
                  |  Hệ thống check userId?  |
                  +--------------------------+
                     /                    \
             Có userId                     Không (Guest/Null)
               /                            \
              v                              v
+----------------------------+  +----------------------------+
| Tải lịch sử mua hàng và    |  | Tải các sản phẩm cùng danh |
| hành vi xem của userId     |  | mục với sản phẩm X         |
+----------------------------+  +----------------------------+
              |                              |
              v                              v
+----------------------------+  +----------------------------+
| Thuật toán lọc cộng tác    |  | Sắp xếp theo lượng bán và  |
| tìm sản phẩm có độ liên    |  | số lượt xem (Popularity)   |
| quan (relevance_score) cao |  |                            |
+----------------------------+  +----------------------------+
              \                              /
               \                            /
                v                          v
             +--------------------------------+
             | Hợp nhất danh sách sản phẩm    |
             +--------------------------------+
                               |
                               v
             +--------------------------------+
             | Lọc bỏ sản phẩm X (trùng)      |
             | Lọc bỏ sản phẩm hết hàng       |
             | Lọc bỏ sản phẩm ngưng bán      |
             +--------------------------------+
                               |
                               v
             +--------------------------------+
             | Trả về top 5 sản phẩm gợi ý    |
             +--------------------------------+
```

---

### 2. Thiết kế Workflow Prompts & Nhật ký thực nghiệm chạy thực tế (Text Log)

Dưới đây là chuỗi 3 prompt liên tiếp được sử dụng để xây dựng tài liệu SRS hoàn chỉnh cho module gợi ý sản phẩm thông minh và phản hồi tương ứng từ AI:

#### [HỘI THOẠI THỰC NGHIỆM AI - KHÔNG SỬ DỤNG HÌNH ẢNH CHỤP MÀN HÌNH]

##### **BƯỚC 1: PHÂN TÍCH NGHIỆP VỤ & PHÁC THẢO USE CASE**

* **Nội dung Prompt 1:**
```markdown
[Vai trò] 
Act as a System Analyst.

[Ngữ cảnh]
Dự án Shop AI chuẩn bị xây dựng module "Gợi ý sản phẩm thông minh" (AI Product Recommendation) dựa trên yêu cầu thô: "Hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

[Mục tiêu]
Hãy phân tích nghiệp vụ trên và thiết kế tài liệu mô tả Use Case (Use Case Description) cho tính năng này.

[Ràng buộc]
Tài liệu Use Case phải bao gồm: Tên Use Case, Actor, Pre-conditions, Post-conditions, Luồng xử lý chính (Main Flow), và các Luồng thay thế/ngoại lệ (Alternative/Exception Flows). Chú ý xử lý trường hợp khách vãng lai chưa đăng nhập.

[Định dạng]
Trình bày rõ ràng bằng Tiếng Việt dưới dạng Markdown.
```

* **Phản hồi từ AI (Response 1):**
```markdown
Chào bạn, dưới đây là bản mô tả Use Case chi tiết cho tính năng "Gợi ý sản phẩm thông minh" dựa trên phân tích nghiệp vụ:

### ĐẶC TẢ USE CASE: GỢI Ý SẢN PHẨM THÔNG MINH (UC-RECOMMEND-001)

* **Tên Use Case:** Gợi ý sản phẩm thông minh (Smart Product Recommendation)
* **Tác nhân (Actor):** Khách hàng (Customer - đã đăng nhập), Khách vãng lai (Guest - chưa đăng nhập)
* **Mô tả tóm tắt:** Khi người dùng truy cập vào trang chi tiết của một sản phẩm, hệ thống tự động tính toán và hiển thị danh sách 5 sản phẩm liên quan nhất dựa trên danh mục sản phẩm đang xem và lịch sử mua sắm của người dùng để kích thích nhu cầu mua sắm.
* **Tiền điều kiện (Pre-conditions):** Người dùng đang truy cập thành công vào trang chi tiết của một sản phẩm hợp lệ (`productId` tồn tại và đang hoạt động).
* **Hậu điều kiện (Post-conditions):** Danh sách gợi ý được hiển thị trên giao diện trang chi tiết sản phẩm.
* **Luồng xử lý chính (Main Flow):**
  1. Người dùng click xem chi tiết sản phẩm X.
  2. Giao diện gửi request lấy thông tin gợi ý kèm theo `productId` của sản phẩm X và `userId` của người dùng hiện tại lên hệ thống.
  3. Hệ thống xác nhận `userId` hợp lệ và tiến hành tải lịch sử đơn hàng đã hoàn thành của người dùng này trong vòng 90 ngày gần nhất.
  4. Hệ thống áp dụng thuật toán gợi ý để tìm ra các sản phẩm thuộc nhóm danh mục liên quan mà người dùng thường mua nhưng chưa có trong đơn hàng gần đây nhất, đồng thời tương đồng với sản phẩm X đang xem.
  5. Hệ thống lọc bỏ các sản phẩm đã hết hàng (`stock = 0`) hoặc ngừng bán.
  6. Hệ thống chọn ra 5 sản phẩm có điểm liên quan cao nhất và trả về cho client.
  7. Client hiển thị danh sách 5 sản phẩm này tại mục "Sản phẩm liên quan dành cho bạn" trên UI.

* **Luồng thay thế / Ngoại lệ (Alternative & Exception Flows):**
  * **Alt-Flow 1: Người dùng là Khách vãng lai (Guest - `userId` là null):**
    * Tại bước 3, hệ thống phát hiện không có `userId`.
    * Hệ thống chuyển sang luồng gợi ý dựa trên mức độ phổ biến (Popularity-based): Lấy các sản phẩm cùng danh mục với sản phẩm X có lượt xem và số lượng bán ra cao nhất trong tuần. Chuyển đến bước 5.
  * **Alt-Flow 2: Khách hàng mới chưa từng mua hàng (`userId` có tồn tại nhưng lịch sử mua hàng trống):**
    * Tại bước 3, hệ thống kiểm tra thấy lịch sử mua hàng trống.
    * Hệ thống chuyển sang luồng gợi ý kết hợp (Hybrid): Gợi ý các sản phẩm cùng danh mục và cùng thương hiệu với sản phẩm X. Chuyển đến bước 5.
  * **Exception-Flow 1: Không đủ sản phẩm gợi ý (Số lượng sản phẩm liên quan thỏa mãn điều kiện ít hơn 5):**
    * Hệ thống tự động bù đắp (fall-back) bằng cách lấy thêm các sản phẩm bán chạy nhất toàn hệ thống (Best Sellers) cho đến khi đủ 5 sản phẩm để hiển thị trên UI.
```

---

##### **BƯỚC 2: THIẾT LẬP YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)**

* **Nội dung Prompt 2:**
```markdown
[Ngữ cảnh]
Tiếp tục phát triển module "Gợi ý sản phẩm thông minh" (AI Product Recommendation) dựa trên Use Case vừa xây dựng ở Bước 1.

[Mục tiêu]
Hãy thiết kế tài liệu Yêu cầu Chức năng (Functional Requirements - FR) cho module này.

[Ràng buộc]
- Cần chia nhỏ các yêu cầu chức năng cho từng thành phần (Client-side, Backend API Service, Recommendation Algorithm Engine).
- Đặc tả rõ ràng các nghiệp vụ biên (Edge Cases) bao gồm:
  1. Khi sản phẩm đang xem là sản phẩm duy nhất trong danh mục đó (không có sản phẩm cùng danh mục khác).
  2. Cách xử lý khi một sản phẩm trong danh sách gợi ý đột ngột hết hàng trong kho trong khi người dùng đang xem trang.
- Định mã hóa rõ ràng cho các yêu cầu (ví dụ: FR-REC-001, FR-REC-002,...).

[Định dạng]
Trình bày bằng Tiếng Việt dưới dạng Markdown.
```

* **Phản hồi từ AI (Response 2):**
```markdown
Chào bạn, dưới đây là tài liệu Yêu cầu Chức năng (Functional Requirements - FR) cho module "Gợi ý sản phẩm thông minh":

### YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS - FR)

#### 1. Yêu cầu phía Client-side (Giao diện người dùng)
* **FR-REC-001 (Hiển thị danh sách gợi ý):** Giao diện chi tiết sản phẩm bắt buộc phải có một block hiển thị mang tên "Sản phẩm liên quan dành cho bạn" đặt phía dưới thông tin chi tiết sản phẩm chính.
* **FR-REC-002 (Cấu trúc thẻ sản phẩm):** Mỗi sản phẩm gợi ý phải hiển thị đầy đủ: Ảnh đại diện, Tên sản phẩm, Giá bán hiện tại (sau giảm giá nếu có), Số sao đánh giá trung bình.
* **FR-REC-003 (Tương tác chuyển hướng):** Khi người dùng click vào một sản phẩm gợi ý, hệ thống phải thực hiện chuyển hướng người dùng sang trang chi tiết của sản phẩm đó và tự động tải lại danh sách gợi ý mới tương ứng.

#### 2. Yêu cầu phía Backend API Service
* **FR-REC-004 (Endpoint gợi ý):** Backend cung cấp endpoint `GET /api/v1/products/{id}/recommendations?limit=5` nhận tham số `userId` trên header (nếu đã đăng nhập).
* **FR-REC-005 (Hiệu suất phản hồi):** Thời gian phản hồi của API gợi ý không được vượt quá 300ms nhằm đảm bảo không ảnh hưởng đến tốc độ tải trang chi tiết sản phẩm.
* **FR-REC-006 (Kiểm tra trạng thái sản phẩm):** API chỉ được phép trả về các sản phẩm có trạng thái `ACTIVE` và tồn kho `stock_quantity > 0`.

#### 3. Yêu cầu xử lý Edge Cases (Nghiệp vụ biên)
* **FR-REC-007 (Sản phẩm độc nhất trong danh mục):**
  * *Tình huống:* Sản phẩm đang xem là sản phẩm duy nhất thuộc danh mục đó.
  * *Nghiệp vụ:* Hệ thống sẽ tự động truy vấn mở rộng sang danh mục cha (Parent Category) hoặc lấy các sản phẩm thuộc danh mục có liên kết gần nhất (Cross-category) dựa trên bảng cấu hình quan hệ danh mục của hệ thống để đảm bảo luôn trả về đủ 5 gợi ý.
* **FR-REC-008 (Sản phẩm hết hàng thời gian thực):**
  * *Tình huống:* Một sản phẩm trong danh sách gợi ý bị hết hàng (hoặc bị ẩn bởi Admin) ngay sau khi API trả về nhưng trước khi người dùng click mua hàng.
  * *Nghiệp vụ:* Khi người dùng click nút "Thêm vào giỏ" từ thẻ sản phẩm gợi ý, hệ thống Backend thực hiện kiểm tra tồn kho tại thời điểm đó. Nếu không đủ hàng, Backend trả về lỗi `STOCK_DEPLETED`, Client sẽ ẩn nút "Thêm vào giỏ" của thẻ sản phẩm đó trên UI và hiển thị nhãn "Hết hàng".

#### 4. Yêu cầu phía Engine gợi ý (Recommendation Engine)
* **FR-REC-009 (Điểm liên quan - Relevance Score):** Engine phải tính toán điểm liên quan giữa sản phẩm X và sản phẩm gợi ý Y dựa trên:
  * Trùng danh mục: cộng 50 điểm.
  * Trùng thương hiệu: cộng 20 điểm.
  * Xuất hiện chung trong các đơn hàng lịch sử của những người dùng khác (Collaborative Filtering): cộng thêm điểm dựa trên tần suất xuất hiện chung.
```

---

##### **BƯỚC 3: XÂY DỰNG TỪ ĐIỂN DỮ LIỆU SƠ BỘ (DATA DICTIONARY)**

* **Nội dung Prompt 3:**
```markdown
[Ngữ cảnh]
Hoàn thiện tài liệu SRS cho module "Gợi ý sản phẩm thông minh" (AI Product Recommendation) dựa trên các yêu cầu FR đã xác định ở Bước 2.

[Mục tiêu]
Hãy xây dựng tài liệu Từ điển dữ liệu sơ bộ (Data Dictionary) cho API Request/Response và các trường dữ liệu cần thiết phục vụ lưu trữ nghiệp vụ gợi ý.

[Ràng buộc]
- Cần mô tả rõ cấu trúc JSON của API Response trả về danh sách sản phẩm gợi ý.
- Đặc tả cấu trúc bảng lưu trữ ánh xạ điểm liên quan giữa các sản phẩm (`product_recommendation_matrix`) trong Database.

[Định dạng]
Trình bày bằng Tiếng Việt, định dạng bảng Markdown cho các trường dữ liệu.
```

* **Phản hồi từ AI (Response 3):**
```markdown
Chào bạn, dưới đây là tài liệu Từ điển dữ liệu sơ bộ (Data Dictionary) cho module "Gợi ý sản phẩm thông minh":

### TỪ ĐIỂN DỮ LIỆU SƠ BỘ (DATA DICTIONARY)

#### 1. Cấu trúc API Response JSON (GET /api/v1/products/{id}/recommendations)
Mô tả cấu trúc dữ liệu JSON trả về client hiển thị trên giao diện:

```json
{
  "status": "success",
  "data": [
    {
      "productId": 1024,
      "productName": "Chuột Gaming Logitech G502",
      "price": 1250000.00,
      "imageUrl": "/images/products/logitech-g502.jpg",
      "rating": 4.8,
      "relevanceScore": 85.5
    },
    {
      "productId": 2048,
      "productName": "Bàn phím cơ cơ học Keychron K2",
      "price": 1850000.00,
      "imageUrl": "/images/products/keychron-k2.jpg",
      "rating": 4.6,
      "relevanceScore": 72.0
    }
  ]
}
```

#### 2. Đặc tả dữ liệu các bảng Database liên quan

##### Bảng: `product_recommendation_matrix`
Bảng này lưu trữ điểm số liên quan giữa các cặp sản phẩm, được cập nhật định kỳ hàng ngày bởi Recommendation Engine.

| Tên Trường | Kiểu Dữ Liệu | Khóa | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- | :--- |
| `id` | BigInt | PK | Auto-increment | Khóa chính tự tăng |
| `source_product_id` | BigInt | FK | Not Null | ID sản phẩm gốc (người dùng đang xem) - Liên kết tới bảng `products` |
| `target_product_id` | BigInt | FK | Not Null | ID sản phẩm gợi ý liên quan - Liên kết tới bảng `products` |
| `relevance_score` | Decimal(5,2) | | Not Null | Điểm liên quan tính toán được (Từ 0.00 đến 100.00) |
| `updated_at` | Timestamp | | Default: Now | Thời điểm cập nhật điểm số liên quan gần nhất |

##### Bảng: `user_behavior_log`
Bảng lưu trữ vết hành vi xem sản phẩm của người dùng để làm đầu vào cho thuật toán gợi ý cá nhân hóa.

| Tên Trường | Kiểu Dữ Liệu | Khóa | Ràng buộc | Mô tả |
| :--- | :--- | :--- | :--- | :--- |
| `log_id` | BigInt | PK | Auto-increment | Khóa chính tự tăng |
| `user_id` | BigInt | FK | Nullable | ID người dùng (Nếu là Guest thì lưu Null) - Liên kết bảng `users` |
| `product_id` | BigInt | FK | Not Null | ID sản phẩm đã xem - Liên kết bảng `products` |
| `action_type` | VarChar(20) | | Not Null | Loại hành vi (Ví dụ: `VIEW`, `ADD_TO_CART`, `BUY`) |
| `action_time` | Timestamp | | Default: Now | Thời điểm hành vi xảy ra |
```