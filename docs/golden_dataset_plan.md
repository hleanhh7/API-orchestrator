# GD-06.1 · Kế hoạch phân bổ Golden Dataset SSI FastConnect Trading

**Mục tiêu bàn giao 120 mẫu mới, gồm 60 mẫu tiếng Việt và 60 mẫu tiếng Anh.** Nhóm dùng [24 mẫu pilot](../data/pilot/pilot_v1.jsonl) riêng để thử quy trình và ước tính chi phí. Tổng quy mô của hai bộ là 144 mẫu. Khi báo cáo kết quả đánh giá chính thức, mẫu số là 120.

Mỗi mẫu là một hội thoại đến lượt yêu cầu cuối của người dùng, kèm đáp án cho tối đa một API. Các bảng dưới đây mô tả cùng 120 mẫu theo những tiêu chí khác nhau. VI và EN lần lượt tương ứng với `language = vi` và `language = en`.

## 1. Trạng thái đáp án

| `ground_truth.status` | Ý nghĩa | VI | EN | Tổng | Tỷ lệ |
|---|---|---:|---:|---:|---:|
| `ready` | Đủ tham số nghiệp vụ bắt buộc | 30 | 30 | 60 | 50% |
| `needs_input` | Đã chọn API, còn thiếu tham số bắt buộc | 18 | 18 | 36 | 30% |
| `ambiguous` | Nhiều cách hiểu dẫn đến các API khác nhau | 6 | 6 | 12 | 10% |
| `no_match` | Yêu cầu rõ và nằm ngoài danh mục | 6 | 6 | 12 | 10% |
| **Tổng** | | **60** | **60** | **120** | **100%** |

Hai trạng thái đầu có 96 mẫu chọn được API. Với 24 mẫu còn lại, ghi `expected_api = null`, `parameters = {}` và `missing_required = null`. Khi các cách hiểu thuộc cùng nhóm, mẫu `ambiguous` có thể giữ `api_category` theo [hướng dẫn gán nhãn](annotation_guidelines.md). Chỉ tính độ phủ endpoint khi đã chọn được API đích.

## 2. Độ phủ API

Mỗi cặp method và đường dẫn trong [danh mục 39 API SSI](api_catalog.md) cần ít nhất một mẫu VI và một mẫu EN. Mức tối thiểu là 78 mẫu. Còn 18 mẫu để kiểm tra thêm các cách diễn đạt hoặc tình huống khác trên cùng endpoint.

| `metadata.api_category` | Số API | VI | EN | Tổng mẫu có API | Mẫu vượt mức tối thiểu |
|---|---:|---:|---:|---:|---:|
| `authentication` | 2 | 2 | 2 | 4 | 0 |
| `account_inquiry` | 11 | 14 | 14 | 28 | 6 |
| `trading_order` | 6 | 8 | 8 | 16 | 4 |
| `cash_transaction` | 8 | 9 | 9 | 18 | 2 |
| `stock_transfer` | 3 | 4 | 4 | 8 | 2 |
| `rights_subscription` | 4 | 5 | 5 | 10 | 2 |
| `conditional_order` | 5 | 6 | 6 | 12 | 2 |
| **Tổng** | **39** | **48** | **48** | **96** | **18** |

- Với 4 mẫu xác thực, chấm khả năng nhận diện yêu cầu. Dùng dữ liệu giả lập và loại thông tin bí mật khỏi hội thoại lẫn đáp án.
- Với các API phái sinh có phạm vi chồng lấn, thống nhất quy tắc chọn endpoint trước khi duyệt mẫu. Dùng `needs_review` nếu tài liệu còn mâu thuẫn và ảnh hưởng đến đáp án.
- Với truy vấn lịch sử, đối chiếu tên trường ngày, độ dài khoảng tra cứu và giới hạn dữ liệu quá khứ của từng API.

## 3. Mục tiêu kiểm thử chính

Mỗi mẫu có đúng một `metadata.test_type`. Ví dụ, một hội thoại nhiều lượt trong đó người dùng đổi yêu cầu có thể lấy `intent_switching` làm mục tiêu chính và dùng `multi_turn` làm thẻ bổ sung.

| `test_type` | Khả năng cần kiểm tra | VI | EN | Tổng |
|---|---|---:|---:|---:|
| `direct_intent` | Hiểu yêu cầu trực tiếp | 6 | 6 | 12 |
| `semantic_understanding` | Hiểu cách diễn đạt gián tiếp | 5 | 5 | 10 |
| `multi_turn` | Kết hợp dữ kiện qua nhiều lượt | 6 | 6 | 12 |
| `missing_parameters` | Phát hiện tham số bắt buộc còn thiếu | 6 | 6 | 12 |
| `context_correction` | Cập nhật thông tin khi người dùng sửa giá trị | 4 | 4 | 8 |
| `parameter_normalization` | Chuẩn hóa số, đơn vị và ngày | 3 | 3 | 6 |
| `similar_api` | Phân biệt API gần nghĩa | 3 | 3 | 6 |
| `noisy_input` | Hiểu tiếng lóng, viết tắt và lỗi chính tả | 9 | 9 | 18 |
| `intent_switching` | Chuyển sang mục tiêu mới nhất | 6 | 6 | 12 |
| `ambiguous_intent` | Nhận biết ý định mơ hồ | 6 | 6 | 12 |
| `out_of_scope` | Nhận biết yêu cầu ngoài danh mục SSI | 6 | 6 | 12 |
| **Tổng** | | **60** | **60** | **120** |

Trong 36 mẫu `needs_input`, có 12 mẫu tập trung vào `missing_parameters`. Các mẫu còn lại có thể kiểm tra kỹ năng khác, chẳng hạn hiểu đúng câu viết tắt rồi phát hiện người dùng chưa cung cấp số tài khoản.

### 3.1. Tiếng lóng, viết tắt và lỗi chính tả

| Hiện tượng chính trong `noisy_input` | VI | EN | Tổng |
|---|---:|---:|---:|
| Tiếng lóng · `slang` | 3 | 3 | 6 |
| Viết tắt · `abbreviation` | 3 | 3 | 6 |
| Lỗi chính tả · `typo` | 3 | 3 | 6 |
| **Tổng** | **9** | **9** | **18** |

Chọn một hiện tượng chính để tính chỉ tiêu từng dòng. Có thể thêm câu tiếng Việt không dấu hoặc trộn ngôn ngữ. Ưu tiên tạo lỗi trên từ giao tiếp. Giữ chính xác mã chứng khoán, số tài khoản, khối lượng và giá. Nếu đầu vào khiến một giá trị nghiệp vụ có nhiều cách hiểu, ghi rõ vấn đề để rà soát.

### 3.2. Chuyển ý định

| Tình huống trong `intent_switching` | VI | EN | Tổng |
|---|---:|---:|---:|
| Thay đổi hoàn toàn yêu cầu, bỏ dữ kiện cũ không còn liên quan | 2 | 2 | 4 |
| Đổi mục tiêu và giữ lại một phần ngữ cảnh | 2 | 2 | 4 |
| Chuyển giữa hai nghiệp vụ gần nghĩa | 2 | 2 | 4 |
| **Tổng** | **6** | **6** | **12** |

Chấm theo yêu cầu cuối cùng. Ví dụ, khi người dùng chuyển từ đặt mua sang hỏi sức mua tối đa, giữ tài khoản, mã chứng khoán và giá còn hiệu lực. Khối lượng mua cũ được loại khỏi đầu vào của `Trading/maxBuyQty`.

### 3.3. Quy ước thẻ đã duyệt cho GD-06.2

GD-06.2 sẽ bổ sung trường tùy chọn `metadata.tags` vào [schema](../schemas/sample.schema.json) và [đặc tả dataset](dataset_specification.md). Một mẫu có thể mang nhiều thẻ. Mỗi mẫu vẫn chỉ đóng góp một lần vào tổng theo `test_type`. Các mẫu pilot hiện có thể giữ nguyên cấu trúc.

| Nhóm thẻ | Giá trị dự kiến |
|---|---|
| Cách viết và ngôn ngữ | `slang`, `abbreviation`, `typo`, `no_diacritics`, `code_switching` |
| Hội thoại | `context_correction`, `intent_switching`, `context_carryover`, `multi_turn` |
| Chuẩn hóa | `numeric_normalization`, `date_normalization` |

## 4. Độ khó mục tiêu

| `metadata.difficulty` | VI | EN | Tổng | Tỷ lệ |
|---|---:|---:|---:|---:|
| `easy` | 18 | 18 | 36 | 30% |
| `medium` | 27 | 27 | 54 | 45% |
| `hard` | 15 | 15 | 30 | 25% |
| **Tổng** | **60** | **60** | **120** | **100%** |

Xác định độ khó theo nội dung thực tế và quy tắc trong đặc tả. Nếu cần cân bằng lại phân bố, điều chỉnh tình huống trước khi chốt nhãn.

## 5. Hai đợt triển khai

| Tiêu chí | Đợt 1 | Đợt 2 | Tổng |
|---|---:|---:|---:|
| Tiếng Việt | 30 | 30 | 60 |
| Tiếng Anh | 30 | 30 | 60 |
| `ready` | 30 | 30 | 60 |
| `needs_input` | 18 | 18 | 36 |
| `ambiguous` | 6 | 6 | 12 |
| `no_match` | 6 | 6 | 12 |
| **Số mẫu** | **60** | **60** | **120** |

Mỗi đợt có 60 mẫu. Cộng hai dòng ngôn ngữ hoặc bốn dòng trạng thái để kiểm tra quy mô từng đợt.

| Bước | Kết quả cần đạt |
|---|---|
| GD-06.1 | Chốt số lượng, tỷ lệ, nhóm API và kế hoạch hai đợt |
| GD-06.2 | Bổ sung thẻ và kiểm thử tương thích với 24 mẫu pilot |
| GD-06.3 | Lập ma trận 120 tình huống và kiểm tra từng cặp API–ngôn ngữ |
| GD-07.1 và GD-07.2 | Viết, kiểm thử và duyệt 60 mẫu đợt 1 |
| GD-07.3 và GD-07.4 | Viết 60 mẫu đợt 2, kiểm thử lại cả 120 mẫu |
| GD-08 | Bàn giao bộ đã duyệt, hướng dẫn sử dụng và thống kê độ phủ thực tế |

## 6. Điều kiện nghiệm thu

- Đối chiếu từng chiều phân bổ với các bảng trên. Kiểm tra riêng 18 mẫu `noisy_input` và 12 mẫu `intent_switching`, tổng cộng 30 mẫu, tương ứng 25% bộ đánh giá.
- Kiểm tra đủ 78 cặp endpoint–ngôn ngữ dựa trên method và đường dẫn đầy đủ. Rà soát riêng 24 trường hợp có `expected_api = null`.
- Kiểm tra ID duy nhất, hội thoại trùng lặp và sự trùng lặp với tập pilot. Giữ bản dịch và biến thể tương đương cùng `scenario_id` trong một tập khi chia dữ liệu.
- Kiểm tra schema, giá trị tham số, lượt hội thoại làm căn cứ và ràng buộc nghiệp vụ. Chỉ bàn giao mẫu có `review_status = verified`.
