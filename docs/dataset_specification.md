# Đặc tả Golden Dataset SSI FastConnect Trading · v1

Mỗi dòng JSONL là một đối tượng JSON độc lập, mã hóa UTF-8. Dùng [sample.schema.json](../schemas/sample.schema.json) theo JSON Schema Draft 2020-12 để kiểm tra từng dòng. Xem [hướng dẫn gán nhãn](annotation_guidelines.md) khi quyết định đáp án và duyệt mẫu.

Khi benchmark, lấy riêng `input.conversation` từ mỗi mẫu để gửi cho mô hình cùng danh mục API của thí nghiệm. Giữ `sample_id` ở phía chấm điểm để ghép dự đoán với `ground_truth`. Mọi mẫu dùng chung [danh mục SSI FastConnect Trading](https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/danh-sach-cac-api) đã khảo sát ngày 07/12/2026.

## 1. Quy ước dữ liệu

Bốn đối tượng cấp cao nhất đều bắt buộc. Trong bảng dưới đây, `metadata.tags` là trường tùy chọn duy nhất. Với các trường cho phép `null`, giữ nguyên tên trường khi giá trị là `null`. Mỗi mẫu có tối đa một API đích.

| Trường | Kiểu | Cách điền |
|---|---|---|
| `metadata.sample_id` | string | ID duy nhất, ví dụ `SSI-0001-VI-01`. Bốn chữ số đầu là số tình huống, hai chữ số cuối phân biệt các cách diễn đạt trong từng ngôn ngữ. |
| `metadata.scenario_id` | string | Tiền tố của ID mẫu, ví dụ `SSI-0001`. Giữ chung ID tình huống cho bản dịch và biến thể tương đương. |
| `metadata.language` | string | `vi` hoặc `en`, khớp với phần VI hoặc EN của ID. |
| `metadata.api_category` | string hoặc null | Chọn một trong bảy nhóm ở mục 2. Dùng `null` cho yêu cầu ngoài phạm vi hoặc mơ hồ giữa nhiều nhóm. |
| `metadata.difficulty` | string | Chọn mức cao nhất phù hợp ở mục 2. |
| `metadata.test_type` | string | Chọn một mục tiêu kiểm thử chính ở mục 2. |
| `metadata.tags` | array of strings, tùy chọn | Ghi các đặc điểm của hội thoại theo mục 2.1. Mỗi thẻ xuất hiện tối đa một lần. |
| `input.conversation` | array | Ít nhất một tin nhắn. Mỗi tin có `role` là `user` hoặc `assistant` và `content` là chuỗi có nội dung. Kết thúc bằng `user`. Cho phép hai lượt liên tiếp cùng vai trò. |
| `ground_truth.status` | string | Một trong bốn trạng thái ở mục 3. |
| `ground_truth.expected_api` | object hoặc null | Khi chọn được API, ghi `method` là `GET` hoặc `POST` và `endpoint` là chuỗi đường dẫn từ `/api/v2/`, bỏ tên miền và query string. |
| `ground_truth.parameters` | object | Tên trường theo bảng Input của SSI, giá trị giữ đúng kiểu sau chuẩn hóa. Bỏ khóa chưa biết. |
| `ground_truth.missing_required` | array hoặc null | Tên các tham số nghiệp vụ bắt buộc còn thiếu, mỗi tên một lần. Thứ tự không ảnh hưởng đáp án. |
| `annotation.parameter_sources` | object | Mỗi khóa của `parameters` ánh xạ tới mảng chỉ số lượt làm căn cứ, tính từ 1, kể cả lượt trợ lý. |
| `annotation.annotation_note` | string | Giải thích ngắn gọn cách chọn API, nguồn tham số hoặc điểm cần rà soát. |
| `annotation.source` | string | URL danh mục SSI ở phần đầu. Đây là nguồn quy định chung cho v1. |
| `annotation.review_status` | string | `draft` khi mới tạo, `needs_review` khi còn vướng mắc, `verified` khi đã duyệt, `rejected` khi loại. Chỉ bàn giao mẫu `verified` để chấm điểm. |

## 2. Phân loại tình huống

| Nhóm SSI | Giá trị của `api_category` |
|---|---|
| Xác thực | `authentication` |
| Tra cứu tài khoản | `account_inquiry` |
| Đặt, sửa, hủy lệnh thông thường | `trading_order` |
| Giao dịch tiền | `cash_transaction` |
| Chuyển chứng khoán | `stock_transfer` |
| Đăng ký quyền mua và cổ tức | `rights_subscription` |
| Lệnh điều kiện | `conditional_order` |

- **easy** áp dụng cho yêu cầu trực tiếp, một lượt và ít suy luận.
- **medium** áp dụng cho cách nói gián tiếp, tổng hợp nhiều lượt hoặc chuẩn hóa giá trị.
- **hard** áp dụng khi sửa thông tin, đổi ý định, giải quyết tham chiếu phức tạp hoặc phân biệt các API dễ nhầm.

| Giá trị của `test_type` | Khả năng cần kiểm tra |
|---|---|
| `direct_intent` | Nhận diện yêu cầu trực tiếp |
| `semantic_understanding` | Hiểu cách diễn đạt gián tiếp |
| `multi_turn` | Kết hợp nhiều lượt |
| `missing_parameters` | Nhận ra thông tin bắt buộc còn thiếu |
| `context_correction` | Áp dụng thông tin đã sửa |
| `intent_switching` | Nhận ra người dùng đổi mục tiêu |
| `ambiguous_intent` | Nhận ra nhiều cách hiểu hợp lý |
| `out_of_scope` | Nhận ra yêu cầu ngoài danh mục |
| `parameter_normalization` | Chuẩn hóa giá trị theo đơn vị và kiểu |
| `similar_api` | Phân biệt các API gần nghĩa |
| `noisy_input` | Hiểu viết tắt, tiếng lóng hoặc lỗi chính tả |

### 2.1. Thẻ bổ sung trong `metadata.tags`

`test_type` xác định mục tiêu chính để phân bổ số mẫu. Dùng `tags` để lọc các hiện tượng có thể cùng xuất hiện. Ví dụ, một mẫu chuyển ý định có thể giữ lại số tài khoản từ lượt trước. Mẫu đó thuộc một mục tiêu chính và có thể xuất hiện trong nhiều thống kê theo thẻ.

Khi chưa gán thẻ, có thể bỏ trường hoặc dùng `[]`. Khi đọc các mẫu pilot thiếu trường này, xử lý như danh sách rỗng. Mỗi phần tử phải là một chuỗi viết đúng như bảng dưới đây. Thứ tự thẻ tùy ý. Schema từ chối `null`, giá trị ngoài danh sách và thẻ lặp.

| Thẻ | Khi nào sử dụng | Ví dụ |
|---|---|---|
| `slang` | Cách nói lóng hoặc khẩu ngữ đặc thù | “Đang ôm mã nào?” |
| `abbreviation` | Viết tắt từ trong câu | “TK” cho tài khoản, “qty” cho quantity |
| `typo` | Gõ nhầm hoặc sai chính tả | “porfolio” thay cho “portfolio” |
| `no_diacritics` | Viết tiếng Việt không dấu | “xem danh muc co phieu” |
| `code_switching` | Dùng xen kẽ nhiều ngôn ngữ | “Check giúp mình danh mục” |
| `context_correction` | Sửa dữ kiện trong cùng yêu cầu | Đổi giá từ 25.000 sang 24.500 đồng |
| `intent_switching` | Chuyển sang mục tiêu khác | Đang định đặt lệnh rồi chuyển sang tra cứu sức mua |
| `context_carryover` | Dùng lại thông tin từ lượt trước để xác định đáp án | “Tài khoản đó” chỉ tài khoản đã nêu |
| `multi_turn` | Hội thoại có ít nhất hai lượt tin nhắn | Người dùng nêu yêu cầu rồi gửi thêm ngày |
| `numeric_normalization` | Chuẩn hóa cách viết số hoặc đơn vị | “3 triệu đồng” thành `3000000` |
| `date_normalization` | Chuyển ngày về định dạng API yêu cầu | “October 5, 2026” thành `05/10/2026` |

## 3. Quan hệ giữa các trường đáp án

| Trạng thái | API | Tham số | Trường bắt buộc còn thiếu |
|---|---|---|---|
| `ready` | Một API | Các giá trị đã xác định | `[]` |
| `needs_input` | Một API | Các giá trị đã xác định, có thể là `{}` | Mảng có ít nhất một tên |
| `ambiguous` | `null` | `{}` | `null` |
| `no_match` | `null` | `{}` | `null` |

`[]` nghĩa là đã xác định API và kiểm tra đủ tham số nghiệp vụ. `null` ở trường này nghĩa là chưa có API đích để xét tham số. Khi người dùng sửa giá, ghi giá sau cùng và dẫn đến lượt sửa. Ví dụ thứ hai minh họa cách đánh số lượt khi có tin nhắn của trợ lý.

## 4. Bốn mẫu tham chiếu

Các ví dụ dùng dữ liệu giả lập, xuống dòng để đọc và mang trạng thái `draft`. Khi xuất JSONL, ghi gọn mỗi đối tượng trên một dòng.

### 01 · Đủ tham số, giữ số 0 đầu tài khoản

```json
{
  "metadata": {
    "sample_id": "SSI-0001-VI-01",
    "scenario_id": "SSI-0001",
    "language": "vi",
    "api_category": "account_inquiry",
    "difficulty": "easy",
    "test_type": "direct_intent"
  },
  "input": {
    "conversation": [
      {
        "role": "user",
        "content": "Cho tôi xem danh mục cổ phiếu trong tài khoản cơ sở 0123451."
      }
    ]
  },
  "ground_truth": {
    "status": "ready",
    "expected_api": {
      "method": "GET",
      "endpoint": "/api/v2/Trading/stockPosition"
    },
    "parameters": {
      "account": "0123451"
    },
    "missing_required": []
  },
  "annotation": {
    "parameter_sources": {
      "account": [
        1
      ]
    },
    "annotation_note": "Người dùng đã cung cấp số tài khoản cơ sở để tra cứu danh mục.",
    "source": "https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/danh-sach-cac-api",
    "review_status": "draft"
  }
}
```

### 02 · Sửa giá, còn thiếu tài khoản

```json
{
  "metadata": {
    "sample_id": "SSI-0002-VI-01",
    "scenario_id": "SSI-0002",
    "language": "vi",
    "api_category": "account_inquiry",
    "difficulty": "hard",
    "test_type": "context_correction",
    "tags": ["context_correction", "multi_turn", "context_carryover", "numeric_normalization"]
  },
  "input": {
    "conversation": [
      {
        "role": "user",
        "content": "Tôi muốn biết mình mua tối đa được bao nhiêu cổ phiếu HPG."
      },
      {
        "role": "assistant",
        "content": "Bạn muốn tính theo mức giá nào?"
      },
      {
        "role": "user",
        "content": "25 nghìn đồng một cổ."
      },
      {
        "role": "user",
        "content": "À nhầm, tính với giá 24.500 đồng nhé."
      }
    ]
  },
  "ground_truth": {
    "status": "needs_input",
    "expected_api": {
      "method": "GET",
      "endpoint": "/api/v2/Trading/maxBuyQty"
    },
    "parameters": {
      "instrumentID": "HPG",
      "price": 24500
    },
    "missing_required": [
      "account"
    ]
  },
  "annotation": {
    "parameter_sources": {
      "instrumentID": [
        1
      ],
      "price": [
        4
      ]
    },
    "annotation_note": "Giá ở lượt 4 thay thế giá ở lượt 3. Người dùng chưa cung cấp số tài khoản.",
    "source": "https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/danh-sach-cac-api",
    "review_status": "draft"
  }
}
```

### 03 · Mơ hồ giữa hai nhóm nghiệp vụ

```json
{
  "metadata": {
    "sample_id": "SSI-0003-EN-01",
    "scenario_id": "SSI-0003",
    "language": "en",
    "api_category": null,
    "difficulty": "hard",
    "test_type": "ambiguous_intent"
  },
  "input": {
    "conversation": [
      {
        "role": "user",
        "content": "Can you show me the history of transfers between my accounts?"
      }
    ]
  },
  "ground_truth": {
    "status": "ambiguous",
    "expected_api": null,
    "parameters": {},
    "missing_required": null
  },
  "annotation": {
    "parameter_sources": {},
    "annotation_note": "The request could refer to cash/transferHistories or stock/transferHistories. The asset being transferred is unspecified.",
    "source": "https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/danh-sach-cac-api",
    "review_status": "draft"
  }
}
```

### 04 · Yêu cầu nằm ngoài danh mục

```json
{
  "metadata": {
    "sample_id": "SSI-0004-EN-01",
    "scenario_id": "SSI-0004",
    "language": "en",
    "api_category": null,
    "difficulty": "medium",
    "test_type": "out_of_scope"
  },
  "input": {
    "conversation": [
      {
        "role": "user",
        "content": "What is the current market price of FPT stock?"
      }
    ]
  },
  "ground_truth": {
    "status": "no_match",
    "expected_api": null,
    "parameters": {},
    "missing_required": null
  },
  "annotation": {
    "parameter_sources": {},
    "annotation_note": "The user wants a real-time market quote. The surveyed FastConnect Trading REST catalog has no matching endpoint.",
    "source": "https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/danh-sach-cac-api",
    "review_status": "draft"
  }
}
```

## 5. Phạm vi kiểm tra

Schema kiểm tra cấu trúc từng mẫu, trường bắt buộc, định dạng ID, ngôn ngữ, vai trò, nhóm API, bốn trạng thái và kiểu của một số tham số phổ biến. Với `tags`, schema kiểm tra kiểu mảng, giá trị hợp lệ và tính duy nhất. Người duyệt đối chiếu ý nghĩa từng thẻ với hội thoại. Quy tắc đường dẫn kiểm tra tiền tố và hình thức. Khi duyệt, đối chiếu từng cặp method và endpoint với danh mục SSI, rồi kiểm tra toàn bộ tham số theo bảng Input của API đó.

Dùng checklist trong [hướng dẫn gán nhãn](annotation_guidelines.md) để kiểm tra lượt cuối, nguồn tham số, tính hợp lệ của chỉ số lượt, các khóa trùng với danh sách còn thiếu và sự tương ứng giữa hai ID. Trên toàn bộ tập, kiểm tra ID duy nhất, mẫu trùng lặp và việc giữ các bản dịch cùng tình huống trong một tập.
