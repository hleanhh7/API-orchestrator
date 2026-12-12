# Danh mục API SSI FastConnect Trading cho người gán nhãn

**39 API REST · 24 GET · 15 POST · 7 nhóm · đối chiếu ngày 09/12/2026.** Mỗi mục ghi một cặp method và endpoint, sau đó liệt kê tham số đầu vào. Số thứ tự theo bảng tổng hợp SSI. Có thể tìm theo tên trường hoặc đường dẫn đầy đủ.

Nguồn chính là [Danh sách các API](https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/danh-sach-cac-api) và [bản Markdown của cùng tài liệu](https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/danh-sach-cac-api.md). Tài liệu liên quan gồm [kết nối và xác thực](https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/huong-dan-ket-noi) và [mã loại lệnh](https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/bang-ma-du-lieu/ordertype).

## Cách tra cứu

| Nhóm nghiệp vụ | `metadata.api_category` | Mục | GET | POST |
|---|---|---|---:|---:|
| Xác thực | `authentication` | 01–02 | 0 | 2 |
| Tra cứu tài khoản | `account_inquiry` | 03–13 | 11 | 0 |
| Giao dịch lệnh | `trading_order` | 14–19 | 0 | 6 |
| Giao dịch tiền | `cash_transaction` | 20–27 | 5 | 3 |
| Chuyển chứng khoán | `stock_transfer` | 28–30 | 2 | 1 |
| Quyền mua và cổ tức | `rights_subscription` | 31–34 | 3 | 1 |
| Lệnh điều kiện | `conditional_order` | 35–39 | 3 | 2 |

**Đọc cột “SSI” theo bảng Input.** “Có” tương ứng Yes hoặc Y, “Không” tương ứng No hoặc N. “Chưa rõ” đánh dấu ô bị bỏ trống. Các ghi chú theo nhóm bổ sung điều kiện trong phần mô tả. Kiểu `Number` được viết thống nhất là `number`. Kiểu `date` biểu diễn bằng chuỗi JSON theo định dạng của endpoint. GET dùng query, POST dùng JSON body. Header xác thực và chữ ký thuộc phần tích hợp.

**Cột “Nguồn” là quy ước gán nhãn của nhóm.** Một trường có thể có nhiều nguồn tiềm năng. Với v1, chỉ ghi giá trị có bằng chứng trong hội thoại vào `parameters`. Ghi chỉ số lượt ở `parameter_sources`, tính từ 1. Ví dụ, nếu thiếu `account` bắt buộc thì ghi vào `missing_required` dù ứng dụng có thể biết tài khoản từ phiên đăng nhập.

| Nguồn | Cách xử lý |
|---|---|
| Hội thoại | Trích xuất điều người dùng cung cấp hoặc xác nhận. Giữ số tài khoản dưới dạng chuỗi. |
| Suy ra | Ánh xạ ý định hoặc chuẩn hóa theo quy tắc rõ ràng. Ghi căn cứ trong ghi chú. |
| Phiên | Tài khoản hiện hành cần được nêu trong đầu vào để chấm giá trị. |
| Tra cứu | Có thể cần kết quả nghiệp vụ trước đó. Nếu chưa có bằng chứng, giữ thiếu trường bắt buộc. |
| Hệ thống | Thiết lập ứng dụng hoặc thiết bị, ngoài phạm vi chấm tham số nghiệp vụ. |
| Xác thực | Thuộc luồng bảo mật. Loại thông tin xác thực khỏi hội thoại, đáp án và danh sách trường thiếu. |

Khi đủ trường nghiệp vụ, `ready` có thể đi cùng `parameters = {}`. Khi còn thiếu trường nghiệp vụ bắt buộc, dùng `needs_input`. Nếu người dùng nói chưa rõ và có nhiều cách hiểu, dùng `ambiguous`. Nếu ý định rõ nhưng nằm ngoài 39 API, dùng `no_match`, ví dụ hỏi giá thị trường trực tiếp. Nếu tài liệu mâu thuẫn và ảnh hưởng đáp án, đặt `review_status = needs_review` và ghi lý do trước khi duyệt. Xem [hướng dẫn gán nhãn](annotation_guidelines.md) và [đặc tả từng trường](dataset_specification.md).

## Những yêu cầu dễ chọn nhầm

| Dấu hiệu trong hội thoại | Mục cần đối chiếu |
|---|---|
| Lệnh hôm nay, từng lần thay đổi lệnh, lịch sử một khoảng ngày | 03, 04, 12 tương ứng |
| Tiền cơ sở, tiền phái sinh, tổng quan tài sản, cổ phiếu đang nắm giữ, vị thế phái sinh | 05, 06, 07, 08, 09 |
| Hỏi mua hoặc bán tối đa bao nhiêu | 10 hoặc 11. Khối lượng là kết quả cần tìm. Yêu cầu đặt lệnh thuộc 14 hoặc 16. |
| Xem khả năng ứng, xem phí, yêu cầu ứng, xem lịch sử ứng | 20, 24, 27, 23 |
| “Lịch sử chuyển” | 22 nếu chuyển tiền, 29 nếu chuyển chứng khoán. Thiếu đối tượng và ngữ cảnh thì dùng `ambiguous`. |
| “Quyền mua” và “sức mua” | 32 cho quyền được đăng ký, 34 cho hành động đăng ký, 10 cho khả năng mua theo giá. |
| Hủy lệnh đã đặt hoặc hủy điều kiện kích hoạt | 15 hoặc 18 dùng `orderID`. Mục 36 dùng `fcoid`. |
| Danh sách điều kiện, lệnh được kích hoạt, diễn biến trạng thái | 39, 37, 38 tương ứng |

## I. Xác thực

Cả hai API thuộc luồng kỹ thuật. Chỉ dùng hội thoại giả lập thể hiện ý định. Với `AccessToken`, `code` chuyển thành bắt buộc khi `isSave = true`. Với các thao tác giao dịch có mô tả ngược lại, `isSave = false` đòi hỏi xác thực khi thực hiện. Dùng `GetOTP` cho SMS hoặc email theo phương thức đã đăng ký.

### 01. Tạo token truy cập dịch vụ

`POST /api/v2/Trading/AccessToken`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `consumerID` | `string` | Có | Xác thực |
| `consumerSecret` | `string` | Có | Xác thực |
| `code` | `string` | Không | Xác thực |
| `TwoFactorType` | `string` | Có | Xác thực |
| `isSave` | `boolean` | Có | Xác thực |

### 02. Yêu cầu OTP qua SMS hoặc email

`POST /api/v2/Trading/GetOTP`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `consumerID` | `string` | Có | Xác thực |
| `consumerSecret` | `string` | Có | Xác thực |

## II. Tra cứu tài khoản

- Mục 03 có hai cách viết. Bảng tổng hợp ghi `Trading/orderBook`, URL chi tiết ghi `Trading/OrderBook`. Catalog dùng URL chi tiết để đối chiếu và giữ mẫu phụ thuộc chữ hoa, chữ thường ở trạng thái `needs_review` cho đến khi nhóm chốt. Các tiêu đề như `cashAccountBalance`, `derivativeAccountBalance`, `derivativePosition` cũng khác tên trong URL.
- Mục 09 cần lựa chọn có gộp vị thế đối ứng hay không. `querySummary = false` là một giá trị hợp lệ. Mục 10 và 11 đều cần giá. Mục 12 dùng ngày dạng `dd/mm/yyyy`.
- Phân biệt nhóm nghiệp vụ và tiền tố URL. `rateLimit` nằm ở nhóm II trong bảng tổng hợp dù phần chi tiết xuất hiện sau nhóm lệnh.

### 03. Xem lệnh đã đặt trong ngày

`GET /api/v2/Trading/OrderBook`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |

### 04. Tra lại các lần cập nhật của lệnh

`GET /api/v2/Trading/auditOrderBook`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |

### 05. Xem tiền trên tài khoản cơ sở

`GET /api/v2/Trading/cashAcctBal`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |

### 06. Xem tiền trên tài khoản phái sinh

`GET /api/v2/Trading/derivAcctBal`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |

### 07. Tra cứu tài sản tài khoản

`GET /api/v2/Trading/ppmmraccount`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |

### 08. Xem danh mục chứng khoán cơ sở

`GET /api/v2/Trading/stockPosition`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |

### 09. Xem vị thế phái sinh

`GET /api/v2/Trading/derivPosition`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `querySummary` | `boolean` | Có | Hội thoại / Suy ra |

### 10. Tra cứu khối lượng mua tối đa

`GET /api/v2/Trading/maxBuyQty`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `instrumentID` | `string` | Có | Hội thoại |
| `price` | `number` | Có | Hội thoại |

### 11. Tra cứu khối lượng bán tối đa

`GET /api/v2/Trading/maxSellQty`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `instrumentID` | `string` | Có | Hội thoại |
| `price` | `number` | Có | Hội thoại |

### 12. Tra cứu lịch sử lệnh theo ngày

`GET /api/v2/Trading/orderHistory`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `startDate` | `date` | Có | Hội thoại |
| `endDate` | `date` | Có | Hội thoại |

### 13. Xem giới hạn tần suất gọi API

`GET /api/v2/Trading/rateLimit`

SSI chỉ liệt kê bảng Output. Chưa có tham số truy vấn nghiệp vụ được mô tả cho mục này.

## III. Đặt, sửa và hủy lệnh

- SSI mô tả các mục 14, 15, 17 dùng được cho cả cơ sở và phái sinh, đồng thời có các mục 16, 18, 19 riêng cho phái sinh. Nếu có hai endpoint cùng phù hợp và thiếu quy tắc ưu tiên, đánh dấu `needs_review`. Với sửa hoặc hủy, có thể cần thông tin lệnh từ mục 03. Chỉ dùng giá trị đã được xác định trong hội thoại.
- Chiều mua, bán lần lượt là `B`, `S`. Thị trường cơ sở là `VN`, phái sinh là `VNFE`. Trường thị trường của thao tác sửa viết là `marketID`, còn đặt và hủy dùng `market`. Kênh FC Trading dùng `TA`. SSI quy định giá dương cho LO và giá bằng 0 cho các loại khác trong bảng của nhóm này. Chỉ suy ra giá khi loại lệnh đã rõ.
- Mục 14 và 16 có các cờ bắt buộc cần đọc kèm mô tả. Khi `stopOrder` bật thì `stopPrice` phải dương. `stopStep` và `profitStep` dành cho BullBear. Điều kiện của `stopType` trong tài liệu tự tham chiếu. Chuyển mẫu có đáp án phụ thuộc vào các giá trị mặc định chưa rõ sang `needs_review`.
- Ví dụ mục 14 dùng boolean cho `stopOrder` trong khi bảng ghi string, có thêm `lossStep` ngoài bảng và có mã yêu cầu dài 7 chữ số dù mô tả yêu cầu 8. Mục 18 ghi kiểu `stri` và để trống cờ bắt buộc cho `account`. Đây là điểm cần xác minh tại nguồn.
- `code` có điều kiện theo thiết lập lưu xác thực. `channelID`, `requestID`, `deviceId`, `userAgent` do ứng dụng quản lý.

### 14. Đặt lệnh cơ sở hoặc phái sinh

`POST /api/v2/Trading/NewOrder`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `instrumentID` | `string` | Có | Hội thoại |
| `market` | `string` | Có | Hội thoại / Suy ra |
| `buySell` | `string` | Có | Hội thoại / Suy ra |
| `orderType` | `string` | Có | Hội thoại / Suy ra |
| `channelID` | `string` | Có | Hệ thống |
| `price` | `number` | Có | Hội thoại / Suy ra |
| `quantity` | `number` | Có | Hội thoại |
| `account` | `string` | Có | Hội thoại / Phiên |
| `requestID` | `string` | Có | Hệ thống |
| `stopOrder` | `string` | Có | Hội thoại / Suy ra |
| `stopPrice` | `number` | Có | Hội thoại |
| `stopType` | `string` | Có | Hội thoại / Suy ra |
| `stopStep` | `number` | Có | Hội thoại |
| `profitStep` | `number` | Có | Hội thoại |
| `code` | `number` | Không | Xác thực |
| `deviceId` | `string` | Có | Hệ thống |
| `userAgent` | `string` | Không | Hệ thống |

### 15. Hủy lệnh cơ sở hoặc phái sinh

`POST /api/v2/Trading/CancelOrder`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `orderID` | `string` | Có | Hội thoại / Tra cứu |
| `instrumentID` | `string` | Có | Hội thoại / Tra cứu |
| `market` | `string` | Có | Hội thoại / Tra cứu |
| `buySell` | `string` | Có | Hội thoại / Tra cứu |
| `orderType` | `string` | Có | Hội thoại / Tra cứu |
| `channelID` | `string` | Có | Hệ thống |
| `price` | `number` | Có | Hội thoại / Tra cứu |
| `quantity` | `number` | Có | Hội thoại / Tra cứu |
| `account` | `string` | Có | Hội thoại / Phiên |
| `requestID` | `string` | Có | Hệ thống |
| `code` | `number` | Không | Xác thực |
| `deviceId` | `string` | Có | Hệ thống |
| `userAgent` | `string` | Không | Hệ thống |

### 16. Đặt lệnh phái sinh

`POST /api/v2/Trading/derNewOrder`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `instrumentID` | `string` | Có | Hội thoại |
| `market` | `string` | Có | Hội thoại / Suy ra |
| `buySell` | `string` | Có | Hội thoại / Suy ra |
| `orderType` | `string` | Có | Hội thoại / Suy ra |
| `channelID` | `string` | Có | Hệ thống |
| `price` | `number` | Có | Hội thoại / Suy ra |
| `quantity` | `number` | Có | Hội thoại |
| `account` | `string` | Có | Hội thoại / Phiên |
| `requestID` | `string` | Có | Hệ thống |
| `stopOrder` | `string` | Có | Hội thoại / Suy ra |
| `stopPrice` | `number` | Có | Hội thoại |
| `stopType` | `string` | Có | Hội thoại / Suy ra |
| `stopStep` | `number` | Có | Hội thoại |
| `profitStep` | `number` | Có | Hội thoại |
| `code` | `number` | Không | Xác thực |
| `deviceId` | `string` | Có | Hệ thống |
| `userAgent` | `string` | Không | Hệ thống |

### 17. Sửa lệnh cơ sở hoặc phái sinh

`POST /api/v2/Trading/ModifyOrder`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `orderID` | `string` | Có | Hội thoại / Tra cứu |
| `instrumentID` | `string` | Có | Hội thoại / Tra cứu |
| `marketID` | `string` | Có | Hội thoại / Tra cứu |
| `buySell` | `string` | Có | Hội thoại / Tra cứu |
| `orderType` | `string` | Có | Hội thoại / Tra cứu |
| `channelID` | `string` | Có | Hệ thống |
| `price` | `number` | Có | Hội thoại / Tra cứu |
| `quantity` | `number` | Có | Hội thoại / Tra cứu |
| `account` | `string` | Có | Hội thoại / Phiên |
| `requestID` | `string` | Có | Hệ thống |
| `code` | `number` | Không | Xác thực |
| `deviceId` | `string` | Có | Hệ thống |
| `userAgent` | `string` | Không | Hệ thống |

### 18. Hủy lệnh phái sinh

`POST /api/v2/Trading/derCancelOrder`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `orderID` | `string` | Có | Hội thoại / Tra cứu |
| `instrumentID` | `string` | Có | Hội thoại / Tra cứu |
| `market` | `string` | Có | Hội thoại / Tra cứu |
| `buySell` | `string` | Có | Hội thoại / Tra cứu |
| `orderType` | `string` | Có | Hội thoại / Tra cứu |
| `channelID` | `string` | Có | Hệ thống |
| `price` | `number` | Có | Hội thoại / Tra cứu |
| `quantity` | `number` | Có | Hội thoại / Tra cứu |
| `account` | `stri` | Chưa rõ | Hội thoại / Phiên |
| `requestID` | `string` | Có | Hệ thống |
| `code` | `number` | Không | Xác thực |
| `deviceId` | `string` | Có | Hệ thống |
| `userAgent` | `string` | Không | Hệ thống |

### 19. Sửa lệnh phái sinh

`POST /api/v2/Trading/derModifyOrder`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `orderID` | `string` | Có | Hội thoại / Tra cứu |
| `instrumentID` | `string` | Có | Hội thoại / Tra cứu |
| `marketID` | `string` | Có | Hội thoại / Tra cứu |
| `buySell` | `string` | Có | Hội thoại / Tra cứu |
| `orderType` | `string` | Có | Hội thoại / Tra cứu |
| `channelID` | `string` | Có | Hệ thống |
| `price` | `number` | Có | Hội thoại / Tra cứu |
| `quantity` | `number` | Có | Hội thoại / Tra cứu |
| `account` | `string` | Có | Hội thoại / Phiên |
| `requestID` | `string` | Có | Hệ thống |
| `code` | `number` | Không | Xác thực |
| `deviceId` | `string` | Có | Hệ thống |
| `userAgent` | `string` | Không | Hệ thống |

## IV. Giao dịch tiền

- Mục 21 lọc theo ngày tất toán. Mục 22 và 23 lọc theo khoảng `fromDate`–`toDate`. Các ngày ở đây dùng `dd/mm/yyyy`.
- Với mục 24 và 27, `ciaAmount` chỉ số tiền muốn ứng, `receiveAmount` chỉ số tiền thực nhận. Bảng ghi cả hai là chuỗi tùy chọn, trong khi ví dụ có giá trị số. Chưa có căn cứ để tự chọn một trường khi câu nói không phân biệt hai khoản. Rà soát mẫu phụ thuộc vào kiểu dữ liệu hoặc yêu cầu chọn một trong hai trường.
- Mục 25 dùng `D` cho nộp và `W` cho rút. Mục 26 dùng tài khoản nguồn và tài khoản nhận. Mục 25, 26 yêu cầu `code` khi `isSave = false`. Mục 27 đánh dấu `code` bắt buộc trong bảng.

### 20. Tra cứu số tiền có thể ứng trước

`GET /api/v2/cash/cashInAdvanceAmount`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |

### 21. Xem giao dịch bán chưa thanh toán

`GET /api/v2/cash/unsettleSoldTransaction`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `settleDate` | `string` | Không | Hội thoại |

### 22. Xem lịch sử chuyển tiền nội bộ và nộp, rút ký quỹ

`GET /api/v2/cash/transferHistories`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `fromDate` | `string` | Có | Hội thoại |
| `toDate` | `string` | Có | Hội thoại |

### 23. Xem lịch sử ứng trước tiền bán

`GET /api/v2/cash/cashInAdvanceHistories`

**Giới hạn thời gian.** Mỗi truy vấn từ `fromDate` đến `toDate` kéo dài tối đa 1 tháng. SSI cho phép tra cứu dữ liệu trong 6 tháng gần nhất.

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `fromDate` | `string` | Có | Hội thoại |
| `toDate` | `string` | Có | Hội thoại |

### 24. Ước tính phí ứng trước

`GET /api/v2/cash/estCashInAdvanceFee`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `ciaAmount` | `string` | Không | Hội thoại |
| `receiveAmount` | `string` | Không | Hội thoại |

### 25. Nộp hoặc rút ký quỹ phái sinh

`POST /api/v2/cash/vsdCashDW`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `amount` | `number` | Có | Hội thoại |
| `type` | `string` | Có | Hội thoại / Suy ra |
| `remark` | `string` | Không | Hội thoại |
| `code` | `string` | Không | Xác thực |

### 26. Chuyển tiền nội bộ giữa các tài khoản

`POST /api/v2/cash/transferInternal`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `beneficiaryAccount` | `string` | Có | Hội thoại |
| `amount` | `number` | Có | Hội thoại |
| `remark` | `string` | Không | Hội thoại |
| `code` | `string` | Không | Xác thực |

### 27. Yêu cầu ứng trước tiền bán

`POST /api/v2/cash/createCashInAdvance`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `ciaAmount` | `string` | Không | Hội thoại |
| `receiveAmount` | `string` | Không | Hội thoại |
| `code` | `string` | Có | Xác thực |

## V. Chuyển chứng khoán

Mục 28 cung cấp khả năng chuyển. Mục 29 dùng `startDate` và `endDate` dạng `dd/mm/yyyy`, khác tên tham số ngày của mục 22. Mục 30 cần mã sàn `exchangeID` cùng mã chứng khoán và hai số tài khoản. Nếu thiếu bằng chứng về sàn, ghi nhận trường còn thiếu. `code` phụ thuộc cấu hình lưu xác thực.

### 28. Xem lượng chứng khoán có thể chuyển

`GET /api/v2/stock/transferable`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |

### 29. Xem lịch sử chuyển chứng khoán

`GET /api/v2/stock/transferHistories`

**Giới hạn thời gian.** Mỗi truy vấn từ `startDate` đến `endDate` kéo dài tối đa 1 tháng. SSI cho phép tra cứu dữ liệu trong 6 tháng gần nhất.

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `startDate` | `string` | Có | Hội thoại |
| `endDate` | `string` | Có | Hội thoại |

### 30. Chuyển chứng khoán giữa các tài khoản

`POST /api/v2/stock/transfer`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `beneficiaryAccount` | `string` | Có | Hội thoại |
| `exchangeID` | `string` | Có | Hội thoại / Tra cứu |
| `instrumentID` | `string` | Có | Hội thoại |
| `quantity` | `number` | Có | Hội thoại |
| `code` | `string` | Không | Xác thực |

## VI. Quyền mua và cổ tức

Mục 33 dùng `startDate`, `endDate` dạng `dd/mm/yyyy`. Mục 32 có thể cung cấp mã quyền `entitlementID` dùng ở mục 34. Phân biệt mã quyền với mã chứng khoán. Nếu người dùng chỉ nói mã chứng khoán thì không tự điền mã quyền hay số tiền.

### 31. Tra cứu thông tin cổ tức

`GET /api/v2/ors/dividend`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |

### 32. Tra cứu quyền mua và khối lượng có thể đăng ký

`GET /api/v2/ors/exercisableQuantity`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |

### 33. Xem lịch sử đăng ký quyền mua

`GET /api/v2/ors/histories`

**Giới hạn thời gian.** Mỗi truy vấn từ `startDate` đến `endDate` kéo dài tối đa 1 tháng. SSI cho phép tra cứu dữ liệu trong 1 năm gần nhất. Ví dụ, từ 05/10/2026 đến 20/10/2026 là khoảng 15 ngày.

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `startDate` | `string` | Có | Hội thoại |
| `endDate` | `string` | Có | Hội thoại |

### 34. Đăng ký thực hiện quyền mua

`POST /api/v2/ors/create`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `account` | `string` | Có | Hội thoại / Phiên |
| `instrumentID` | `string` | Có | Hội thoại |
| `entitlementID` | `string` | Có | Hội thoại / Tra cứu |
| `quantity` | `number` | Có | Hội thoại |
| `amount` | `number` | Có | Hội thoại |
| `code` | `string` | Không | Xác thực |

## VII. Lệnh điều kiện

- Mục 35 dùng `side` cho chiều mua bán. `type` có các giá trị `stop_limit`, `stop`, `gtd`, `bullbear`, `oco`, `trailing_stop`, `trailing_stop_limit`. Các trường giá kích hoạt, khoảng trượt và điều kiện so sánh phụ thuộc từng loại. SSI đánh dấu `price` tùy chọn nhưng có ví dụ lỗi thiếu giá. Rà soát điều kiện áp dụng trước khi chốt nhãn.
- Với `POST /api/v2/fco/neworder`, [schema GD-03](../schemas/sample.schema.json) kiểm tra `price` theo kiểu chuỗi khi có giá trị, ví dụ `"25900"` hoặc `"MP"`. Các API khác có trường `price` dùng kiểu số. Vẫn cần đối chiếu `priceSlip` và `type` khi gán nhãn vì ví dụ SSI ghi `priceSlip` dạng chuỗi và `type` là `Stop`, khác cách viết trong bảng.
- Mục 35 và 39 dùng thời gian `dd/MM/yyyy HH:mm:ss`. Mục 35 giới hạn khoảng thời gian tối đa 31 ngày. Khi bỏ mốc, SSI mô tả thời điểm tạo và 24 giờ sau đó làm mặc định. Không tự sinh thời điểm tuyệt đối trong nhãn.
- Mục 39 có thể cung cấp `fcoid` cho 36–38. Mục 37–39 mặc định trang 1, kích thước 20. Mục 39 cho phép nhiều trạng thái lọc qua `processStatus` cách nhau bằng dấu phẩy. Khi yêu cầu liệt kê toàn bộ điều kiện, có thể gán `ready` với `{}`.
- Mục 38 có ví dụ viết `statushistory`, `fcoId` và dòng phân trang dẫn sang `orderbook`. Dùng URL chính và tên trường của bảng Input làm mốc rà soát. Dòng “Tham số lệnh điều kiện” ở mục 35 là tiêu đề nhóm.

### 35. Tạo và kích hoạt lệnh điều kiện

`POST /api/v2/fco/neworder`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `instrumentID` | `string` | Có | Hội thoại |
| `quantity` | `number` | Có | Hội thoại |
| `price` | `string` | Không | Hội thoại |
| `priceSlip` | `number` | Không | Hội thoại |
| `account` | `string` | Có | Hội thoại / Phiên |
| `fromDate` | `string` | Không | Hội thoại |
| `toDate` | `string` | Không | Hội thoại |
| `code` | `string` | Không | Xác thực |
| `userAgent` | `string` | Có | Hệ thống |
| `deviceId` | `string` | Có | Hệ thống |
| `type` | `string` | Có | Hội thoại / Suy ra |
| `stopPrice` | `number` | Không | Hội thoại |
| `side` | `string` | Có | Hội thoại / Suy ra |
| `activePrice` | `number` | Không | Hội thoại |
| `trailingAmount` | `number` | Không | Hội thoại |
| `tpActivePrice` | `number` | Không | Hội thoại |
| `slActivePrice` | `number` | Không | Hội thoại |
| `tpPrice` | `string` | Không | Hội thoại |
| `slPrice` | `string` | Không | Hội thoại |
| `tpSlip` | `number` | Không | Hội thoại |
| `slSlip` | `number` | Không | Hội thoại |
| `operator` | `string` | Không | Hội thoại / Suy ra |

### 36. Hủy kích hoạt lệnh điều kiện

`POST /api/v2/fco/cancelorder`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `fcoid` | `string` | Có | Hội thoại / Tra cứu |
| `code` | `string` | Có | Xác thực |
| `userAgent` | `string` | Có | Hệ thống |
| `deviceId` | `string` | Có | Hệ thống |

### 37. Xem các lệnh phát sinh từ một lệnh điều kiện

`GET /api/v2/fco/orderbook`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `fcoid` | `string` | Có | Hội thoại / Tra cứu |
| `pageIndex` | `number` | Không | Hội thoại |
| `pageSize` | `number` | Không | Hội thoại |

### 38. Xem diễn biến trạng thái của một lệnh điều kiện

`GET /api/v2/fco/statusHistory`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `fcoid` | `string` | Có | Hội thoại / Tra cứu |
| `pageIndex` | `number` | Không | Hội thoại |
| `pageSize` | `number` | Không | Hội thoại |

### 39. Liệt kê và lọc lệnh điều kiện đã tạo

`GET /api/v2/fco/list`

| Tham số | Kiểu | Bắt buộc theo SSI | Nguồn |
|---|---|---|---|
| `fcoid` | `string` | Không | Hội thoại / Tra cứu |
| `account` | `string` | Không | Hội thoại / Phiên |
| `type` | `string` | Không | Hội thoại / Suy ra |
| `processStatus` | `string` | Không | Hội thoại / Suy ra |
| `instrumentID` | `string` | Không | Hội thoại |
| `side` | `string` | Không | Hội thoại / Suy ra |
| `fromDate` | `string` | Không | Hội thoại |
| `toDate` | `string` | Không | Hội thoại |
| `pageIndex` | `number` | Không | Hội thoại |
| `pageSize` | `number` | Không | Hội thoại |
