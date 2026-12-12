# Báo cáo Golden Dataset v1 · SSI FastConnect Trading

**GD-08.2 · 12/12/2026** · [Dữ liệu chính thức](../data/golden_v1.jsonl) · [Danh mục API](api_catalog.md) · [Ma trận tình huống](golden_dataset_matrix.md)

**120 hội thoại đã duyệt, gồm 60 tiếng Việt và 60 tiếng Anh.** Bộ dữ liệu dùng để đánh giá khả năng chọn API theo yêu cầu cuối cùng, trích xuất giá trị từ hội thoại và xác định tham số bắt buộc còn thiếu. Mỗi mẫu có tối đa một API đích.

- **96 mẫu (80%)** có API đích. Cả **39/39 API** đều có mẫu ở hai ngôn ngữ, đủ **78/78 cặp API và ngôn ngữ**.
- **24 mẫu (20%)** kiểm tra khi nào cần để trống API đích. Trong đó có 12 yêu cầu mơ hồ và 12 yêu cầu ngoài danh mục.
- **16/39 API** có cả mẫu đủ và thiếu tham số. Cần xem số mẫu của từng API khi diễn giải kết quả theo từng nghiệp vụ.

Báo cáo chỉ đánh giá chất lượng dữ liệu giả lập và nhãn. Việc kiểm thử diễn ra ngoại tuyến, không gọi API giao dịch. Độ chính xác, độ trễ và chi phí mô hình sẽ được đo riêng.

## 1. Nguồn dữ liệu và cách xây dựng

1. Từ [tài liệu SSI FastConnect Trading](https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/danh-sach-cac-api), nhóm lập [danh mục API](api_catalog.md) theo phương thức HTTP, đường dẫn và tham số đầu vào.
2. Nhóm thống nhất [đặc tả mẫu](dataset_specification.md), [schema](../schemas/sample.schema.json) và [quy tắc gán nhãn](annotation_guidelines.md), rồi thử quy trình trên [24 mẫu pilot](../data/pilot/pilot_v1.jsonl). Tập pilot được giữ riêng để thử nghiệm.
3. Theo [kế hoạch phân bổ](golden_dataset_plan.md) và [ma trận 120 tình huống](golden_dataset_matrix.md), nhóm viết hội thoại, xác định đáp án chuẩn (`ground_truth`), ghi lượt làm căn cứ cho từng giá trị, kiểm thử và duyệt lại từng mẫu.
4. Ghép [đợt 1](../data/golden_v1_batch_01.jsonl) và [đợt 2](../data/golden_v1_batch_02.jsonl) theo thứ tự đó, mỗi đợt 60 mẫu. Dùng `random.Random(42).shuffle` của Python để xáo trộn một lần, giữ nguyên nội dung từng dòng trong [golden_v1.jsonl](../data/golden_v1.jsonl).

**Cách đọc số liệu.** Các bảng thống kê trực tiếp từ 120 dòng của tệp chính thức. Hai tệp nguồn chứa cùng 120 mẫu này nên chỉ được dùng để đối chiếu. VI là tiếng Việt, EN là tiếng Anh. Tỷ lệ tính trên 120 mẫu, riêng bảng tham số thiếu tính trên 36 mẫu `needs_input`. Tỷ lệ được làm tròn đến hai chữ số thập phân nên tổng các tỷ lệ hiển thị có thể lệch nhẹ so với 100%.

## 2. Trạng thái đáp án và độ khó

Mỗi hàng trong bảng đầu phân tách cùng một nhóm mẫu theo ngôn ngữ và theo độ khó. Chẳng hạn, trong 60 mẫu `ready`, có 30 mẫu cho mỗi ngôn ngữ và 16 mẫu khó.

| Trạng thái | VI | EN | Tổng | Tỷ lệ | `easy` | `medium` | `hard` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `ready` | 30 | 30 | 60 | 50% | 12 | 32 | 16 |
| `needs_input` | 18 | 18 | 36 | 30% | 12 | 14 | 10 |
| `ambiguous` | 6 | 6 | 12 | 10% | 0 | 8 | 4 |
| `no_match` | 6 | 6 | 12 | 10% | 12 | 0 | 0 |
| **Tổng** | 60 | 60 | 120 | 100% | 36 | 54 | 30 |

`ready` cho biết đã đủ tham số nghiệp vụ bắt buộc. `needs_input` cho biết đã chọn được API nhưng còn thiếu dữ kiện. Với `ambiguous`, nhiều API cùng phù hợp với cách hiểu hiện tại. Với `no_match`, yêu cầu rõ ràng và nằm ngoài danh mục. Hai trạng thái sau đều có `expected_api = null`, `parameters = {}` và `missing_required = null`.

| Độ khó | VI | EN | Tổng | Tỷ lệ |
| --- | ---: | ---: | ---: | ---: |
| `easy` | 18 | 18 | 36 | 30% |
| `medium` | 27 | 27 | 54 | 45% |
| `hard` | 15 | 15 | 30 | 25% |
| **Tổng** | 60 | 60 | 120 | 100% |

## 3. Mục tiêu kiểm thử và đặc điểm hội thoại

### Mục tiêu chính

Mỗi mẫu có đúng một `metadata.test_type`. Hai nhóm `noisy_input` và `intent_switching` có tổng cộng 30 mẫu, chiếm 25% bộ đánh giá.

| `test_type` | Mục tiêu chính | VI | EN | Tổng | Tỷ lệ |
| --- | --- | ---: | ---: | ---: | ---: |
| `direct_intent` | Hiểu yêu cầu trực tiếp | 6 | 6 | 12 | 10% |
| `semantic_understanding` | Hiểu cách diễn đạt gián tiếp | 5 | 5 | 10 | 8,33% |
| `multi_turn` | Ghép dữ kiện qua nhiều lượt | 6 | 6 | 12 | 10% |
| `missing_parameters` | Phát hiện tham số còn thiếu | 6 | 6 | 12 | 10% |
| `context_correction` | Cập nhật giá trị người dùng đã sửa | 4 | 4 | 8 | 6,67% |
| `parameter_normalization` | Chuẩn hóa số, đơn vị hoặc ngày | 3 | 3 | 6 | 5% |
| `similar_api` | Phân biệt các API gần nghĩa | 3 | 3 | 6 | 5% |
| `noisy_input` | Hiểu tiếng lóng, viết tắt hoặc lỗi chính tả | 9 | 9 | 18 | 15% |
| `intent_switching` | Xác định ý định mới nhất | 6 | 6 | 12 | 10% |
| `ambiguous_intent` | Nhận diện yêu cầu mơ hồ | 6 | 6 | 12 | 10% |
| `out_of_scope` | Nhận diện yêu cầu ngoài danh mục | 6 | 6 | 12 | 10% |
| **Tổng** |  | 60 | 60 | 120 | 100% |

- Trong 18 mẫu `noisy_input`, tiếng lóng, viết tắt và lỗi chính tả mỗi loại có 6 mẫu. Mỗi mẫu mang đúng một trong ba thẻ này.
- Theo mô tả trong ma trận, 12 mẫu `intent_switching` chia đều cho ba tình huống, mỗi loại 4 mẫu. Người dùng có thể bỏ hẳn yêu cầu cũ, giữ lại một phần ngữ cảnh hoặc đổi giữa hai nghiệp vụ gần nghĩa.

### Thẻ bổ sung

Có 60 mẫu mang ít nhất một thẻ, với 112 lượt gắn thẻ. Mỗi hàng đếm số mẫu mang thẻ đó. Một hội thoại có thể xuất hiện ở nhiều hàng. Ví dụ, 36 hội thoại có nhiều lượt, trong đó 12 mẫu lấy việc kết hợp thông tin qua các lượt làm mục tiêu chính.

| `tags` | Đặc điểm | VI | EN | Tổng | Tỷ lệ |
| --- | --- | ---: | ---: | ---: | ---: |
| `multi_turn` | Nhiều lượt | 18 | 18 | 36 | 30% |
| `context_carryover` | Giữ lại thông tin từ lượt trước | 14 | 14 | 28 | 23,33% |
| `context_correction` | Sửa thông tin đã nêu | 4 | 4 | 8 | 6,67% |
| `intent_switching` | Đổi ý định | 6 | 6 | 12 | 10% |
| `slang` | Tiếng lóng | 3 | 3 | 6 | 5% |
| `abbreviation` | Viết tắt | 3 | 3 | 6 | 5% |
| `typo` | Lỗi chính tả | 3 | 3 | 6 | 5% |
| `no_diacritics` | Tiếng Việt không dấu | 2 | 0 | 2 | 1,67% |
| `code_switching` | Trộn ngôn ngữ | 2 | 0 | 2 | 1,67% |
| `date_normalization` | Chuẩn hóa ngày | 2 | 2 | 4 | 3,33% |
| `numeric_normalization` | Chuẩn hóa số | 1 | 1 | 2 | 1,67% |

### Độ dài hội thoại

Một lượt là một tin nhắn của người dùng hoặc trợ lý. Có 84 hội thoại một lượt và 36 hội thoại từ hai đến năm lượt. Mọi hội thoại đều kết thúc bằng tin nhắn của người dùng.

| Số lượt | VI | EN | Tổng | Tỷ lệ |
| --- | ---: | ---: | ---: | ---: |
| 1 | 42 | 42 | 84 | 70% |
| 2 | 4 | 2 | 6 | 5% |
| 3 | 10 | 13 | 23 | 19,17% |
| 4 | 3 | 2 | 5 | 4,17% |
| 5 | 1 | 1 | 2 | 1,67% |
| **Tổng** | 60 | 60 | 120 | 100% |

## 4. Tham số và căn cứ trong hội thoại

| Đơn vị đếm | VI | EN | Tổng |
| --- | ---: | ---: | ---: |
| Tin nhắn của người dùng | 82 | 82 | 164 |
| Tin nhắn của trợ lý | 15 | 16 | 31 |
| Tổng tin nhắn | 97 | 98 | 195 |
| Mẫu có ít nhất một giá trị tham số | 44 | 43 | 87 |
| Giá trị trong `parameters` | 130 | 129 | 259 |
| Tham chiếu lượt trong `parameter_sources` | 134 | 129 | 263 |

Mỗi khóa trong `parameters` được tính một lần cho mỗi mẫu. `annotation.parameter_sources` ghi chỉ số lượt làm căn cứ cho từng giá trị, tính từ 1 và gồm cả tin nhắn của trợ lý. Một giá trị có thể dựa vào nhiều lượt, nên có 263 tham chiếu cho 259 giá trị.

### Tham số bắt buộc còn thiếu

Cả 36 mẫu `needs_input` đều thiếu đúng một tham số. Trong đó, 12 mẫu lấy `missing_parameters` làm mục tiêu chính. Các mẫu khác kết hợp việc phát hiện thiếu thông tin với kỹ năng như hiểu câu viết tắt hoặc theo dõi sự thay đổi ý định.

| Tham số còn thiếu | VI | EN | Tổng | Tỷ lệ trong `needs_input` |
| --- | ---: | ---: | ---: | ---: |
| `account` | 5 | 4 | 9 | 25% |
| `price` | 3 | 5 | 8 | 22,22% |
| `quantity` | 3 | 3 | 6 | 16,67% |
| `orderID` | 2 | 1 | 3 | 8,33% |
| `amount` | 1 | 1 | 2 | 5,56% |
| `startDate` | 1 | 1 | 2 | 5,56% |
| `beneficiaryAccount` | 1 | 0 | 1 | 2,78% |
| `endDate` | 0 | 1 | 1 | 2,78% |
| `exchangeID` | 0 | 1 | 1 | 2,78% |
| `fcoid` | 0 | 1 | 1 | 2,78% |
| `instrumentID` | 1 | 0 | 1 | 2,78% |
| `toDate` | 1 | 0 | 1 | 2,78% |
| **Tổng** | 18 | 18 | 36 | 100% |

Ví dụ, hai mẫu cùng trỏ đến `GET /api/v2/Trading/maxBuyQty`. Mẫu `SSI-0216-VI-01` có `account` và `instrumentID` nhưng thiếu `price`, nên mang nhãn `needs_input`. Mẫu `SSI-0315-EN-01` có đủ ba giá trị và mang nhãn `ready`.

## 5. Độ phủ API

### Theo nhóm nghiệp vụ

Một API được xác định bằng cặp `method` và `endpoint`. Các cột VI và EN chỉ đếm mẫu có API đích. Cột cuối tính cả yêu cầu mơ hồ và ngoài danh mục. Trong 12 mẫu `ambiguous`, có 10 mẫu xác định được nhóm nghiệp vụ và 2 mẫu còn mơ hồ giữa các nhóm.

| `api_category` | Số API | VI có API | EN có API | Tổng có API | `ambiguous` | `no_match` | Tất cả mẫu |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `authentication` | 2 | 2 | 2 | 4 | 0 | 0 | 4 |
| `account_inquiry` | 11 | 14 | 14 | 28 | 5 | 0 | 33 |
| `trading_order` | 6 | 8 | 8 | 16 | 0 | 0 | 16 |
| `cash_transaction` | 8 | 9 | 9 | 18 | 1 | 0 | 19 |
| `stock_transfer` | 3 | 4 | 4 | 8 | 0 | 0 | 8 |
| `rights_subscription` | 4 | 5 | 5 | 10 | 2 | 0 | 12 |
| `conditional_order` | 5 | 6 | 6 | 12 | 2 | 0 | 14 |
| `null` | 0 | 0 | 0 | 0 | 2 | 12 | 14 |
| **Tổng** | 39 | 48 | 48 | 96 | 12 | 12 | 120 |

### Theo phương thức HTTP

Bảng này và bảng chi tiết chỉ tính 96 mẫu có API đích. Bốn mẫu xác thực kiểm tra nhận diện yêu cầu. Thông tin bí mật và trường kỹ thuật do hệ thống cấp nằm ngoài phạm vi trích xuất từ hội thoại.

| Phương thức | Số API | VI | EN | `ready` | `needs_input` | Tổng mẫu |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `GET` | 24 | 28 | 28 | 44 | 12 | 56 |
| `POST` | 15 | 20 | 20 | 16 | 24 | 40 |
| **Tổng** | 39 | 48 | 48 | 60 | 36 | 96 |

### Chi tiết từng API

Số thứ tự theo danh mục SSI. Mỗi API có ít nhất một mẫu VI và một mẫu EN. Có 30 API với 2 mẫu và 9 API với 4 mẫu. Xét theo trạng thái, 16 API có cả hai trạng thái, 17 API chỉ có `ready` và 6 API chỉ có `needs_input`.

| STT | Phương thức | Đường dẫn | VI | EN | `ready` | `needs_input` | Tổng |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 01 | `POST` | `/api/v2/Trading/AccessToken` | 1 | 1 | 2 | 0 | 2 |
| 02 | `POST` | `/api/v2/Trading/GetOTP` | 1 | 1 | 2 | 0 | 2 |
| 03 | `GET` | `/api/v2/Trading/OrderBook` | 1 | 1 | 2 | 0 | 2 |
| 04 | `GET` | `/api/v2/Trading/auditOrderBook` | 1 | 1 | 2 | 0 | 2 |
| 05 | `GET` | `/api/v2/Trading/cashAcctBal` | 2 | 2 | 3 | 1 | 4 |
| 06 | `GET` | `/api/v2/Trading/derivAcctBal` | 1 | 1 | 2 | 0 | 2 |
| 07 | `GET` | `/api/v2/Trading/ppmmraccount` | 1 | 1 | 2 | 0 | 2 |
| 08 | `GET` | `/api/v2/Trading/stockPosition` | 2 | 2 | 3 | 1 | 4 |
| 09 | `GET` | `/api/v2/Trading/derivPosition` | 1 | 1 | 2 | 0 | 2 |
| 10 | `GET` | `/api/v2/Trading/maxBuyQty` | 2 | 2 | 1 | 3 | 4 |
| 11 | `GET` | `/api/v2/Trading/maxSellQty` | 1 | 1 | 1 | 1 | 2 |
| 12 | `GET` | `/api/v2/Trading/orderHistory` | 1 | 1 | 1 | 1 | 2 |
| 13 | `GET` | `/api/v2/Trading/rateLimit` | 1 | 1 | 2 | 0 | 2 |
| 14 | `POST` | `/api/v2/Trading/NewOrder` | 1 | 1 | 0 | 2 | 2 |
| 15 | `POST` | `/api/v2/Trading/CancelOrder` | 2 | 2 | 0 | 4 | 4 |
| 16 | `POST` | `/api/v2/Trading/derNewOrder` | 1 | 1 | 0 | 2 | 2 |
| 17 | `POST` | `/api/v2/Trading/ModifyOrder` | 2 | 2 | 1 | 3 | 4 |
| 18 | `POST` | `/api/v2/Trading/derCancelOrder` | 1 | 1 | 1 | 1 | 2 |
| 19 | `POST` | `/api/v2/Trading/derModifyOrder` | 1 | 1 | 1 | 1 | 2 |
| 20 | `GET` | `/api/v2/cash/cashInAdvanceAmount` | 1 | 1 | 2 | 0 | 2 |
| 21 | `GET` | `/api/v2/cash/unsettleSoldTransaction` | 1 | 1 | 2 | 0 | 2 |
| 22 | `GET` | `/api/v2/cash/transferHistories` | 1 | 1 | 2 | 0 | 2 |
| 23 | `GET` | `/api/v2/cash/cashInAdvanceHistories` | 1 | 1 | 1 | 1 | 2 |
| 24 | `GET` | `/api/v2/cash/estCashInAdvanceFee` | 1 | 1 | 1 | 1 | 2 |
| 25 | `POST` | `/api/v2/cash/vsdCashDW` | 1 | 1 | 1 | 1 | 2 |
| 26 | `POST` | `/api/v2/cash/transferInternal` | 2 | 2 | 3 | 1 | 4 |
| 27 | `POST` | `/api/v2/cash/createCashInAdvance` | 1 | 1 | 0 | 2 | 2 |
| 28 | `GET` | `/api/v2/stock/transferable` | 1 | 1 | 2 | 0 | 2 |
| 29 | `GET` | `/api/v2/stock/transferHistories` | 1 | 1 | 1 | 1 | 2 |
| 30 | `POST` | `/api/v2/stock/transfer` | 2 | 2 | 1 | 3 | 4 |
| 31 | `GET` | `/api/v2/ors/dividend` | 1 | 1 | 2 | 0 | 2 |
| 32 | `GET` | `/api/v2/ors/exercisableQuantity` | 2 | 2 | 4 | 0 | 4 |
| 33 | `GET` | `/api/v2/ors/histories` | 1 | 1 | 0 | 2 | 2 |
| 34 | `POST` | `/api/v2/ors/create` | 1 | 1 | 1 | 1 | 2 |
| 35 | `POST` | `/api/v2/fco/neworder` | 1 | 1 | 0 | 2 | 2 |
| 36 | `POST` | `/api/v2/fco/cancelorder` | 2 | 2 | 3 | 1 | 4 |
| 37 | `GET` | `/api/v2/fco/orderbook` | 1 | 1 | 2 | 0 | 2 |
| 38 | `GET` | `/api/v2/fco/statusHistory` | 1 | 1 | 2 | 0 | 2 |
| 39 | `GET` | `/api/v2/fco/list` | 1 | 1 | 2 | 0 | 2 |
| **Tổng** |  |  | 48 | 48 | 60 | 36 | 96 |

## 6. Kết quả kiểm tra bản phát hành

- **Định dạng và duyệt mẫu.** 120/120 dòng chính thức hợp lệ theo schema và đều có `review_status = verified`. Tệp dùng UTF-8 không BOM, kết thúc dòng bằng LF và không có dòng trắng. Khi kiểm tra riêng, 24/24 mẫu pilot cũng đạt schema.
- **Đối chiếu nguồn.** 120/120 mẫu khớp ma trận về ID, ngôn ngữ, nhóm nghiệp vụ, mục tiêu, độ khó, thẻ, trạng thái, API và trường còn thiếu. Ghép và xáo trộn lại với seed 42 cho đúng thứ tự và nội dung từng dòng của tệp chính thức.
- **Đáp án.** 96/96 mẫu có API đích khớp danh mục. Đã kiểm tra tên trường, kiểu giá trị và tham số còn thiếu theo quy ước gán nhãn. Cả 259 giá trị đều có thông tin về nguồn, với 263 chỉ số lượt hợp lệ. Cả 24 mẫu còn lại tuân thủ quy ước khi không chọn API.
- **Trùng lặp.** Trong 120 mẫu chính thức và 24 mẫu pilot, có 144 `sample_id`, 144 `scenario_id` và 144 hội thoại phân biệt khi so khớp chính xác nội dung cùng vai trò theo thứ tự lượt. Kiểm tra này vẫn có thể bỏ sót các cách diễn đạt gần nghĩa.

**SHA-256 của `golden_v1.jsonl`**

`9ef130c234bed2d46eef599e0ccd685e23a80cf19b11f8265a4b7d25c916f4be`

## 7. Lưu ý khi đánh giá và hướng bổ sung

- **Tránh lộ đáp án.** Các dải số trong ID gắn với trạng thái, kể cả khi đã xáo trộn. Chỉ gửi `input.conversation` cùng danh mục API của thí nghiệm cho mô hình. Giữ `sample_id` ở phía chấm điểm để ghép kết quả và loại toàn bộ `metadata`, `ground_truth`, `annotation` khỏi đầu vào mô hình.
- **Tách kết quả theo nhiệm vụ.** Chấm trạng thái trên 120 mẫu. Khi đánh giá việc chọn đúng API, báo cáo riêng 96 mẫu có đích và khả năng tránh chọn nhầm trên 24 mẫu còn lại. Luôn ghi số mẫu đi kèm kết quả từng API vì mỗi API chỉ có 2 hoặc 4 mẫu.
- **Bổ sung tình huống khó hơn.** Cả 12 mẫu `no_match` đều ở mức `easy` và chỉ có một lượt. Ưu tiên thêm yêu cầu ngoài danh mục sau nhiều lượt, trường hợp thiếu nhiều tham số cùng lúc và hội thoại hỏi lại để làm rõ yêu cầu.
- **Bổ sung mẫu đủ tham số.** Sáu API ở các dòng 14, 15, 16, 27, 33 và 35 mới có `needs_input`. Ưu tiên thêm `ready` cho các API này để kiểm tra khả năng trích xuất đầy đủ trước khi so sánh theo từng nghiệp vụ.
