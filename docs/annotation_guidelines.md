# Hướng dẫn gán nhãn hội thoại SSI FastConnect Trading

Mỗi mẫu ghi lại một hội thoại đến lượt cuối của người dùng. Người gán nhãn xác định yêu cầu còn hiệu lực ở lượt đó, chọn tối đa một API và ghi giá trị tham số có bằng chứng trong hội thoại. Dùng [danh sách API SSI FastConnect Trading](https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/danh-sach-cac-api) để đối chiếu nghiệp vụ, đường dẫn và bảng Input.

## 1. Chuẩn bị hội thoại

- Ghi từng tin nhắn theo đúng thứ tự trong `input.conversation`. Mỗi tin nhắn có `role` là `user` hoặc `assistant` và `content` là nội dung gốc. Lượt cuối phải là `user`.
- Dùng dữ liệu giả lập. Loại bỏ thông tin xác thực như PIN, OTP, token và khóa bí mật trước khi đưa mẫu vào bộ dữ liệu.
- Dùng chung `scenario_id` cho các bản dịch và biến thể của cùng tình huống. Ví dụ, `SSI-0001-VI-01` và `SSI-0001-EN-01` có chung `scenario_id` là `SSI-0001`. Mỗi `sample_id` phải duy nhất. Ghi `metadata.language` là `vi` hoặc `en`.
- Khi chia tập, giữ các mẫu cùng `scenario_id` trong cùng một tập. Khi chạy benchmark, chỉ chuyển phần hội thoại của mẫu cho mô hình. Giữ nhãn, ghi chú và thông tin phân loại ở phía chấm điểm.

### Chọn mục tiêu chính và thẻ bổ sung

1. Chọn một `metadata.test_type` theo kỹ năng chính cần kiểm tra. Dùng [kế hoạch phân bổ](golden_dataset_plan.md) để đếm mỗi mẫu một lần theo mục tiêu chính.
2. Khi cần phân tích thêm, chọn các thẻ có căn cứ trong hội thoại từ [bảng 11 thẻ ở mục 2.1](dataset_specification.md). Ghi vào `metadata.tags` dưới dạng mảng chuỗi, ví dụ `["slang", "abbreviation"]`. Có thể bỏ trường này hoặc dùng `[]` khi chưa gán thẻ.
3. Với mẫu `noisy_input` có nhiều hiện tượng, ghi rõ hiện tượng chính trong `annotation_note` để đối chiếu chỉ tiêu tiếng lóng, viết tắt hoặc lỗi chính tả. Thứ tự thẻ không quyết định hiện tượng chính.

| Tình huống | `test_type` | `tags` gợi ý |
|---|---|---|
| “TK 0014721 đang ôm những mã nào?” | `noisy_input` | `["slang", "abbreviation"]` |
| “check giup minh danh muc cp” | `noisy_input` | `["abbreviation", "no_diacritics", "code_switching"]` |
| “Show me my stock porfolio.” | `noisy_input` | `["typo"]` |
| Người dùng báo giá 25 nghìn đồng rồi sửa thành 24.500 đồng cho cùng mã | `context_correction` | `["context_correction", "multi_turn", "context_carryover", "numeric_normalization"]` |
| Người dùng đang định mua, sau đó hỏi có thể mua tối đa bao nhiêu với giá và tài khoản vừa nêu | `intent_switching` | `["intent_switching", "multi_turn", "context_carryover"]` |
| Người dùng cung cấp ngày “October 5, 2026” để truy vấn lịch sử | `parameter_normalization` | `["date_normalization"]` |

Ví dụ, nếu mẫu đầu tiên dùng để kiểm tra tiếng lóng, ghi “Hiện tượng chính là tiếng lóng ‘ôm’. TK viết tắt cho tài khoản.” vào `annotation_note`. Tính mẫu này một lần vào chỉ tiêu tiếng lóng. Khi phân tích theo thẻ, mẫu xuất hiện ở cả `slang` và `abbreviation`.

Khi gán `no_diacritics`, chỉ thêm `typo` nếu còn có lỗi gõ riêng. Mã chứng khoán như FPT hoặc HPG đứng trong câu tiếng Việt chưa đủ căn cứ để gán `code_switching`. Nếu lỗi gõ làm mã, số tài khoản, giá hoặc khối lượng có nhiều cách hiểu, chuyển mẫu sang `needs_review` và ghi lại điểm cần xác minh.

Khi ý định thay đổi, xác định lại API theo yêu cầu cuối rồi kiểm tra dữ kiện nào còn phù hợp. Chỉ gán `context_carryover` khi đáp án dùng lại thông tin từ lượt trước. Ghi số lượt làm căn cứ trong `annotation.parameter_sources` cho từng giá trị được giữ lại.

## 2. Xác định yêu cầu và chọn trạng thái

Đọc từ đầu đến cuối để xác định người dùng đang hỏi gì. Nếu họ đổi ý, dùng yêu cầu mới nhất và chỉ giữ thông tin trước đó còn liên quan. Phân biệt hành động người dùng muốn thực hiện với đối tượng được nhắc đến. Ví dụ, “Tôi mua tối đa được bao nhiêu cổ HPG?” là yêu cầu tra cứu sức mua.

Ghi đủ bốn trường trong `ground_truth` theo bảng sau.

| `status` | Khi nào chọn | `expected_api` | `parameters` | `missing_required` |
|---|---|---|---|---|
| `ready` | Đã chọn được API và đủ tham số nghiệp vụ bắt buộc | Đối tượng có `method` và `endpoint` | Giá trị đã biết | `[]` |
| `needs_input` | Đã chọn được API và còn thiếu tham số nghiệp vụ bắt buộc | Đối tượng có `method` và `endpoint` | Giá trị đã biết hoặc `{}` | Danh sách tên trường còn thiếu, có ít nhất một phần tử |
| `ambiguous` | Hội thoại còn nhiều cách hiểu dẫn đến các API khác nhau | `null` | `{}` | `null` |
| `no_match` | Ý định đã rõ và nằm ngoài danh mục SSI FastConnect Trading | `null` | `{}` | `null` |

Với API đã chọn, ghi phương thức HTTP viết hoa và đường dẫn đầy đủ bắt đầu bằng `/api/v2/`. Giữ đúng chữ hoa, chữ thường theo đường dẫn đã đối chiếu. Ghi `metadata.api_category` theo nhóm nghiệp vụ SSI. Dùng `null` cho `no_match` và cho `ambiguous` khi các cách hiểu thuộc nhiều nhóm. Nếu tất cả lựa chọn thuộc cùng một nhóm, giữ nhóm đó.

### Các trường hợp dễ nhầm

- **Thiếu tham số.** “Cho tôi xem danh mục cổ phiếu cơ sở” xác định được `GET /api/v2/Trading/stockPosition`. Nếu hội thoại thiếu số tài khoản, gán `needs_input` và ghi `["account"]`.
- **Mơ hồ về nghiệp vụ.** “Cho tôi xem lịch sử chuyển giữa hai tài khoản” có thể chỉ chuyển tiền hoặc chuyển chứng khoán. Nếu các lượt trước cũng chưa làm rõ, gán `ambiguous`. Ghi hai khả năng trong `annotation.annotation_note`.
- **Ngoài phạm vi.** “Giá khớp lệnh hiện tại của FPT là bao nhiêu?” yêu cầu dữ liệu giá thị trường trực tiếp. Với danh mục FastConnect Trading đã khảo sát, gán `no_match`.
- **Khó chốt đáp án.** Khi ý định đã rõ nhưng tài liệu có đường dẫn mâu thuẫn hoặc nhiều endpoint cùng đáp ứng, đặt `annotation.review_status` thành `needs_review`. Ghi các mục cần đối chiếu. Cũng chuyển sang bước này khi người dùng yêu cầu đồng thời nhiều hành động độc lập và chưa thể chọn một API duy nhất.

## 3. Điền tham số và dẫn chứng

1. Đọc bảng Input của đúng endpoint. Giữ tên và kiểu dữ liệu của từng tham số. Xét điều kiện bắt buộc trong phần mô tả, kể cả khi cột bắt buộc chỉ ghi Yes hoặc No.
2. Chỉ ghi giá trị có căn cứ trong hội thoại. Một lựa chọn do trợ lý gợi ý cần được người dùng xác nhận trước khi dùng làm đáp án. Khi người dùng sửa thông tin, giữ giá trị mới nhất cho đúng đối tượng.
3. Giữ số tài khoản dưới dạng chuỗi để bảo toàn số 0 đầu. Có thể chuẩn hóa “24.500 đồng” trong tiếng Việt và “VND 24,500” trong tiếng Anh thành số `24500`. Giữ nguyên các giá trị hợp lệ như `0` và `false`. Nếu đơn vị giá, mốc thời gian hoặc quy tắc quy đổi chưa rõ, ghi lý do để rà soát.
4. Bỏ qua tham số tùy chọn chưa có giá trị. Với tham số nghiệp vụ bắt buộc chưa biết, chỉ ghi tên trường vào `missing_required`. Ví dụ, thiếu `account` khi hỏi sức mua hoặc thiếu `orderID` khi đề cập đến một lệnh cụ thể. Không tự điền tài khoản mặc định hay kết quả tra cứu chưa xuất hiện trong hội thoại.
5. Các trường kỹ thuật do hệ thống cấp như `requestID`, `deviceId` và thông tin xác thực nằm ngoài phạm vi chấm trích xuất từ hội thoại. Ghi rõ phụ thuộc kỹ thuật trong `annotation.annotation_note` khi cần. Trạng thái `ready` chỉ đánh giá mức độ đầy đủ của tham số nghiệp vụ trong mẫu.
6. Với mỗi khóa trong `parameters`, ghi cùng khóa trong `annotation.parameter_sources` và liệt kê các lượt hỗ trợ giá trị cuối cùng. Đếm từ **1**, tính cả tin nhắn của trợ lý. Ghi các chỉ số theo thứ tự tăng dần, mỗi chỉ số một lần. Khi `parameters` là `{}`, dùng `{}` cho `parameter_sources`.

### Ví dụ đối chiếu khi người dùng sửa giá

| Lượt | Vai trò | Nội dung |
|---|---|---|
| 1 | user | Tôi muốn kiểm tra sức mua HPG ở giá 25.000 đồng. |
| 2 | assistant | Bạn muốn tính số cổ phiếu mua tối đa ở mức giá đó? |
| 3 | user | Đúng rồi. |
| 4 | user | À, tính lại ở giá 24.500 đồng nhé. |

Đáp án là `GET /api/v2/Trading/maxBuyQty` với trạng thái `needs_input`. Ghi `parameters` là `{"instrumentID":"HPG","price":24500}`, `missing_required` là `["account"]` và `parameter_sources` là `{"instrumentID":[1],"price":[4]}`. Giá ở lượt 1 đã được thay thế. Khối lượng mua tối đa là kết quả người dùng muốn biết.

## 4. Kiểm duyệt và bàn giao

Ghi `annotation.source` là `https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/danh-sach-cac-api`. Dùng `annotation.annotation_note` để giải thích ngắn gọn điểm quyết định đáp án, quy tắc chuẩn hóa hoặc vấn đề cần rà soát.

Mẫu mới mang `review_status` là `draft`. Dùng `needs_review` khi còn vướng mắc và `rejected` khi quyết định loại mẫu. Chỉ chuyển sang `verified` sau khi kiểm tra đầy đủ các mục bên dưới. Chỉ bàn giao mẫu `verified` để tính điểm.

- [ ] ID duy nhất, ngôn ngữ và nhóm tình huống khớp với hội thoại. Các bản dịch tương đương có cùng đáp án sau chuẩn hóa.
- [ ] Mẫu có một `test_type` chính. Nếu đã gán thẻ, mỗi thẻ có bằng chứng trong hội thoại, đúng chính tả và chỉ xuất hiện một lần.
- [ ] Lượt cuối thuộc người dùng. Hội thoại đã dùng dữ liệu giả lập và không chứa thông tin xác thực.
- [ ] Nhãn phản ánh yêu cầu cuối cùng. Method, đường dẫn và nhóm nghiệp vụ đã được đối chiếu với SSI.
- [ ] Bốn trường đáp án tuân thủ bảng trạng thái, kể cả sự khác nhau giữa `[]` và `null`.
- [ ] Tên, kiểu và giá trị tham số khớp với bảng Input. Các trường còn thiếu là bắt buộc, không trùng nhau và không xuất hiện trong `parameters`.
- [ ] Mỗi giá trị có chỉ số lượt hợp lệ, bắt đầu từ 1. Các lượt được dẫn chứng hỗ trợ giá trị sau cùng.
- [ ] Người rà soát có đủ căn cứ để tái lập đáp án từ hội thoại và tài liệu SSI. Mọi điểm mâu thuẫn đã được xử lý trước khi duyệt.
