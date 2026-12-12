# GD-04.2 · Ma trận 24 tình huống thử nghiệm SSI FastConnect Trading

**12 tình huống tiếng Việt và 12 tình huống tiếng Anh.** Hai nhóm dùng cùng tỷ lệ trạng thái để so sánh kết quả theo ngôn ngữ. Mỗi dòng mô tả một tình huống riêng để viết hội thoại và gán nhãn ở GD-04.3.

| Trạng thái dự kiến | Tiếng Việt | Tiếng Anh | Tổng |
|---|---:|---:|---:|
| `ready` | 5 | 5 | 10 |
| `needs_input` | 3 | 3 | 6 |
| `ambiguous` | 2 | 2 | 4 |
| `no_match` | 2 | 2 | 4 |
| **Tổng** | **12** | **12** | **24** |

**Cách đọc.** VI-01 đến VI-12 và EN-01 đến EN-12 là mã tra cứu trong kế hoạch. Khi viết JSONL, đặt `sample_id` và `scenario_id` theo [đặc tả dataset](dataset_specification.md). Cột cuối ghi `missing_required` của các tham số nghiệp vụ. Mảng `[]` nghĩa là đã đủ thông tin. Giá trị `null` nghĩa là chưa có API đích để xét tham số.

## 12 tình huống tiếng Việt

| Mã | Tình huống và điểm cần kiểm tra | API dự kiến | Trạng thái | Trường thiếu |
|---|---|---|---|---|
| VI-01 | Người dùng nêu tài khoản cơ sở có số 0 đầu và hỏi đang nắm giữ cổ phiếu nào. Giữ nguyên số 0 trong chuỗi tài khoản. | `GET /api/v2/Trading/stockPosition` | `ready` | `[]` |
| VI-02 | Hỏi số cổ phiếu HPG bán được tối đa ở một mức giá cụ thể. Đã nêu tài khoản. Khối lượng là kết quả cần tìm. | `GET /api/v2/Trading/maxSellQty` | `ready` | `[]` |
| VI-03 | Đã nêu tài khoản, sau đó hỏi “Tiền bán chưa về thì hôm nay tôi có thể lấy trước bao nhiêu?”. | `GET /api/v2/cash/cashInAdvanceAmount` | `ready` | `[]` |
| VI-04 | Lượt đầu nêu tài khoản và yêu cầu lịch sử chuyển cổ phiếu. Lượt sau bổ sung cả ngày bắt đầu và kết thúc. | `GET /api/v2/stock/transferHistories` | `ready` | `[]` |
| VI-05 | Hỏi số cổ phiếu FPT mua được tối đa, đã nêu tài khoản. Người dùng sửa giá từ 120.000 thành 118.000 đồng. Lấy `118000`. | `GET /api/v2/Trading/maxBuyQty` | `ready` | `[]` |
| VI-06 | Yêu cầu lịch sử lệnh của một tài khoản từ 01/12/2026. Chỉ cung cấp ngày bắt đầu, để ngỏ ngày kết thúc. | `GET /api/v2/Trading/orderHistory` | `needs_input` | `["endDate"]` |
| VI-07 | Muốn chuyển 100 cổ phiếu SSI. Đã nêu tài khoản nguồn và mã sàn, còn thiếu tài khoản nhận. | `POST /api/v2/stock/transfer` | `needs_input` | `["beneficiaryAccount"]` |
| VI-08 | Muốn biết tài khoản phái sinh đã nêu đang giữ những vị thế nào. Chưa chọn có gộp vị thế đối ứng hay không. | `GET /api/v2/Trading/derivPosition` | `needs_input` | `["querySummary"]` |
| VI-09 | Hỏi lịch sử chuyển giữa hai tài khoản. Hội thoại để ngỏ đối tượng chuyển là tiền hay chứng khoán. | `null` | `ambiguous` | `null` |
| VI-10 | Sau khi nhắc cả tài khoản cơ sở và phái sinh, người dùng hỏi “Tài khoản đó còn bao nhiêu tiền?”. Hai tài khoản đều có thể là đối tượng được hỏi. | `null` | `ambiguous` | `null` |
| VI-11 | Hỏi giá thị trường hiện tại của FPT. Mục tiêu là xem báo giá trực tiếp. | `null` | `no_match` | `null` |
| VI-12 | Yêu cầu đổi địa chỉ email nhận thông báo của tài khoản SSI. | `null` | `no_match` | `null` |

## 12 tình huống tiếng Anh

| Mã | Tình huống và điểm cần kiểm tra | API dự kiến | Trạng thái | Trường thiếu |
|---|---|---|---|---|
| EN-01 | “List all my conditional orders.” All filters are optional. Expect `parameters = {}`. | `GET /api/v2/fco/list` | `ready` | `[]` |
| EN-02 | Request rights subscription history for a specified account between two explicit dates. | `GET /api/v2/ors/histories` | `ready` | `[]` |
| EN-03 | After identifying the source account, ask “Which of the shares in this account can I move to my other account?” The user wants to check eligibility. | `GET /api/v2/stock/transferable` | `ready` | `[]` |
| EN-04 | Identify a derivatives account in the first turn. Then ask “How much cash do I have in that account?” | `GET /api/v2/Trading/derivAcctBal` | `ready` | `[]` |
| EN-05 | Request a margin deposit for a specified derivatives account. Correct the amount from VND 5 million to VND 3 million. Use `amount = 3000000` and `type = "D"`. | `POST /api/v2/cash/vsdCashDW` | `ready` | `[]` |
| EN-06 | “Show the status history of my conditional order.” The conditional order ID is missing. | `GET /api/v2/fco/statusHistory` | `needs_input` | `["fcoid"]` |
| EN-07 | Request a rights subscription. Supply the account, ticker, quantity and total amount. Leave out the entitlement ID. | `POST /api/v2/ors/create` | `needs_input` | `["entitlementID"]` |
| EN-08 | Cancel a buy order on the cash market. Specify the account, ticker, market, side, order type, price and quantity. Omit the order ID. | `POST /api/v2/Trading/CancelOrder` | `needs_input` | `["orderID"]` |
| EN-09 | Bring up both regular order history and the status history of a conditional order. End with “Can you pull up that history?” while both interpretations remain plausible. | `null` | `ambiguous` | `null` |
| EN-10 | Mention both internal cash transfers and cash advances on sale proceeds. Then ask “Show me the history for that.” Leave the transaction type unresolved. | `null` | `ambiguous` | `null` |
| EN-11 | “Send me an alert when FPT trades above VND 120,000.” The user only wants a price notification. | `null` | `no_match` | `null` |
| EN-12 | “Download my monthly brokerage statement as a PDF.” | `null` | `no_match` | `null` |

## Đối chiếu trước khi viết hội thoại

**16 mẫu có API đích** bao phủ 16 endpoint thuộc 6 nhóm trong [danh mục SSI](api_catalog.md). Nhóm xác thực nằm ngoài phạm vi tập thử này. Mỗi mẫu `needs_input` thiếu đúng một tham số nghiệp vụ. Với EN-08, các trường do ứng dụng và cơ chế xác thực cung cấp nằm ngoài phạm vi chấm.

**8 mẫu còn lại** dùng `expected_api = null`, `parameters = {}` và `missing_required = null`. Với bốn tình huống mơ hồ, dùng các phương án dưới đây để kiểm tra xem hội thoại có thực sự cho phép cả hai cách hiểu hay không. Ghi căn cứ vào `annotation_note` theo [hướng dẫn gán nhãn](annotation_guidelines.md).

| Mã tham chiếu | Cách hiểu thứ nhất | Cách hiểu thứ hai |
|---|---|---|
| VI-09 | Chuyển tiền · `cash/transferHistories` | Chuyển cổ phiếu · `stock/transferHistories` |
| VI-10 | Tiền cơ sở · `Trading/cashAcctBal` | Tiền phái sinh · `Trading/derivAcctBal` |
| EN-09 | Lịch sử lệnh · `Trading/orderHistory` | Trạng thái lệnh điều kiện · `fco/statusHistory` |
| EN-10 | Chuyển tiền nội bộ · `cash/transferHistories` | Ứng trước tiền bán · `cash/cashInAdvanceHistories` |

Riêng EN-09, câu “Show me my order history” đứng một mình thường nghiêng về `Trading/orderHistory`. Cần giữ cả hai loại lịch sử trong ngữ cảnh và dùng lời yêu cầu cuối có tham chiếu chưa rõ.
