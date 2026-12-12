# Golden Dataset v1 · SSI FastConnect Trading

Bộ dữ liệu dùng để đánh giá **API Orchestrator**. Từ một hội thoại, mô hình cần xác định yêu cầu cuối cùng, chọn tối đa một API, trích xuất giá trị đã biết và liệt kê tham số bắt buộc còn thiếu. Dữ liệu được giả lập. Việc đánh giá chỉ cần dự đoán JSON, không cần tài khoản SSI hay gọi API giao dịch.

**Bản chính thức** gồm [120 hội thoại đã duyệt](data/golden_v1.jsonl), chia đều 60 tiếng Việt và 60 tiếng Anh. Cả 39 API đều có mẫu ở hai ngôn ngữ. Xem [báo cáo chất lượng và độ phủ](docs/golden_dataset_report.md) để biết số mẫu cho từng API.

## 1. Chọn đúng tệp

| Mục đích | Tệp | Cách dùng |
| --- | --- | --- |
| Chạy thử | [pilot_v1.jsonl](data/pilot/pilot_v1.jsonl) | Dùng 24 mẫu để thử cách gửi hội thoại, đọc dự đoán và ước tính chi phí. Tách kết quả này khỏi điểm chính thức. |
| Đánh giá chính thức | [golden_v1.jsonl](data/golden_v1.jsonl) | Dùng duy nhất tệp này sau khi đã chốt cấu hình thí nghiệm. Mỗi mô hình nhận cùng 120 hội thoại. |
| Đối chiếu nguồn | [Đợt 1](data/golden_v1_batch_01.jsonl) và [đợt 2](data/golden_v1_batch_02.jsonl) | Mỗi đợt có 60 mẫu. Toàn bộ các mẫu này đã có trong bản chính thức. |

Bản chính thức được ghép theo thứ tự đợt 1 rồi đợt 2 và xáo trộn một lần bằng `random.Random(42).shuffle` của Python. Nếu đọc tất cả tệp JSONL trong thư mục `data/`, bạn sẽ đếm trùng mẫu và đưa cả pilot vào kết quả.

## 2. Đọc dữ liệu và kiểm tra bản nhận được

Mỗi dòng JSONL là một đối tượng JSON độc lập, mã hóa UTF-8. Đặt thư mục làm việc tại `golden_dataset/`, nơi chứa README này. Chạy đoạn dưới trong một ô notebook hoặc phiên Python 3. Đoạn mã chỉ dùng thư viện chuẩn, đọc tệp và giữ dữ liệu trong bộ nhớ.

```python
from hashlib import sha256
import json
from pathlib import Path

path = Path("data/pilot/pilot_v1.jsonl")
raw = path.read_bytes()
conversations = {}
answers = {}
for line in raw.decode("utf-8").splitlines():
    row = json.loads(line)
    sid = row["metadata"]["sample_id"]
    if sid in conversations or row["annotation"]["review_status"] != "verified":
        raise ValueError(f"Mẫu {sid} bị trùng ID hoặc chưa được duyệt")
    conversations[sid] = row["input"]["conversation"]
    answers[sid] = row["ground_truth"]

print(len(conversations), len(answers))
print(sha256(raw).hexdigest())
```

Chạy lần đầu với pilot. Sau đó đổi dòng chọn tệp thành `path = Path("data/golden_v1.jsonl")` và chạy lại cả đoạn. Dòng kết quả đầu là số hội thoại và số đáp án. Dòng sau là mã SHA-256 của tệp.

| Tệp | Dòng đầu | SHA-256 |
| --- | --- | --- |
| `pilot_v1.jsonl` | `24 24` | `520062d652389d968dd77fe3dfe90f6fdce13b08e2e302e099a9b22c062b3282` |
| `golden_v1.jsonl` | `120 120` | `9ef130c234bed2d46eef599e0ccd685e23a80cf19b11f8265a4b7d25c916f4be` |

Nếu mã khác, hãy kiểm tra phiên bản tệp và kiểu xuống dòng. Bản chính thức dùng LF. Đoạn mã trên kiểm tra ID trùng và tình trạng duyệt. Khi kiểm tra cấu trúc, áp dụng [JSON Schema](schemas/sample.schema.json) cho từng mẫu đầy đủ. Dự đoán của mô hình chỉ cần theo cấu trúc `ground_truth` ở mục 4.

## 3. Tách đầu vào khỏi đáp án

> **Chỉ lấy `input.conversation` từ mỗi mẫu để gửi cho mô hình.** Giữ `sample_id` ở phía chấm điểm vì dải số trong ID có thể tiết lộ trạng thái. Không đưa cả dòng JSONL, ma trận, ghi chú hay đáp án vào lời nhắc.

| Trường | Nơi sử dụng |
| --- | --- |
| `input.conversation` | Gửi `conversations[sid]` cùng hướng dẫn và danh mục API cố định của thí nghiệm. Giữ nguyên thứ tự, vai trò và nội dung của mọi lượt, kể cả khi có hai lượt `user` liên tiếp. |
| `metadata` | Dùng `sample_id` để ghép kết quả và các nhãn như `language`, `difficulty`, `test_type`, `tags` để phân tích lỗi. Nếu thiếu `tags` như trong pilot, dùng `[]`. |
| `ground_truth` | Dùng `answers[sid]` làm đáp án chuẩn sau khi đã nhận dự đoán. |
| `annotation` | Tra cứu nguồn, ghi chú, trạng thái duyệt và các lượt làm căn cứ cho tham số. Chỉ số lượt bắt đầu từ 1, tính cả tin nhắn của trợ lý. |

Mỗi mẫu bắt đầu một phiên độc lập. Dùng cùng mô tả API và tham số từ [danh mục SSI của dự án](docs/api_catalog.md) cho mọi mô hình. Lưu dự đoán cùng ID ở phía chấm điểm để ghép đúng mẫu ngay cả khi các yêu cầu hoàn tất khác thứ tự.

## 4. Đọc và đối chiếu dự đoán

Yêu cầu mô hình trả về một đối tượng JSON gồm bốn trường như `ground_truth`. Bảng dưới thống kê số mẫu trong bản chính thức.

| `status` | Số mẫu | Ý nghĩa | `expected_api` | `parameters` | `missing_required` |
| --- | ---: | --- | --- | --- | --- |
| `ready` | 60 | Đã đủ tham số nghiệp vụ bắt buộc | `method` và `endpoint` | Các giá trị đã biết | `[]` |
| `needs_input` | 36 | Đã rõ API, còn thiếu tham số bắt buộc | `method` và `endpoint` | Các giá trị đã biết hoặc `{}` | Mảng tên trường còn thiếu |
| `ambiguous` | 12 | Còn nhiều cách hiểu dẫn đến các API khác nhau | `null` | `{}` | `null` |
| `no_match` | 12 | Yêu cầu rõ và nằm ngoài danh mục | `null` | `{}` | `null` |

Trong `missing_required`, `[]` nghĩa là đã kiểm tra và đủ thông tin nghiệp vụ. `null` nghĩa là chưa có API đích để xét tham số. Trạng thái `ready` không xác nhận đã đủ thông tin kỹ thuật để thực hiện giao dịch.

### Ví dụ từ pilot khi người dùng sửa giá

Sau khi đọc tệp pilot, đặt `sid = "SSI-0105-VI-01"`. Khi đó `conversations[sid]` gồm hai lượt liên tiếp của người dùng.

```json
[
  {"role":"user","content":"Với tài khoản 0065131, nếu giá FPT là 120.000 đồng một cổ thì mình mua được nhiều nhất bao nhiêu cổ?"},
  {"role":"user","content":"À, mình nhìn nhầm giá. Tính lại với 118.000 đồng một cổ nhé."}
]
```

Đáp án `answers[sid]` giữ tài khoản và mã chứng khoán ở lượt đầu, dùng giá đã sửa ở lượt sau.

```json
{
  "status": "ready",
  "expected_api": {
    "method": "GET",
    "endpoint": "/api/v2/Trading/maxBuyQty"
  },
  "parameters": {
    "account": "0065131",
    "instrumentID": "FPT",
    "price": 118000
  },
  "missing_required": []
}
```

Khi đối chiếu, giữ số tài khoản ở dạng chuỗi để bảo toàn số 0 đầu. So sánh `method` và `endpoint` theo đúng chữ hoa, chữ thường. Đường dẫn bắt đầu bằng `/api/v2/`, bỏ tên miền và chuỗi truy vấn. So sánh `parameters` theo tên, kiểu JSON và giá trị. Với `missing_required`, thứ tự các tên trường không ảnh hưởng đáp án.

## 5. Bàn giao cho nhóm đánh giá

- [ ] Chuyển nguyên thư mục `golden_dataset/` để giữ các đường dẫn tương đối. Đối chiếu số mẫu và SHA-256 ở mục 2.
- [ ] Thử trên pilot trước. Kiểm tra đầu vào gửi đi chỉ chứa hội thoại của mẫu cùng hướng dẫn và danh mục API chung. Chỉ tinh chỉnh lời nhắc trên tập pilot.
- [ ] Ghi lại phiên bản dữ liệu, mô hình, cấu hình, lời nhắc và danh mục API cho từng lần chạy. Lưu dự đoán riêng để giữ nguyên bản v1.
- [ ] Đối chiếu đủ 120 ID. Ghi nhận riêng trường hợp thiếu phản hồi, trùng ID hoặc JSON lỗi để tránh bỏ sót khi tính điểm.
- [ ] Báo cáo trạng thái trên 120 mẫu. Tách kết quả chọn API trên 96 mẫu có đích và khả năng tránh chọn nhầm trên 24 mẫu còn lại. Phân biệt `ambiguous` với `no_match` ngay cả khi cả hai đều có `expected_api = null`.

**Giới hạn cần ghi nhớ.** Mỗi API chỉ có 2 hoặc 4 mẫu. Cả 36 mẫu `needs_input` đều thiếu đúng một trường. Cả 12 mẫu `no_match` đều là hội thoại một lượt ở mức dễ. Hãy ghi số mẫu kèm theo khi báo cáo kết quả từng nhóm.

## 6. Tài liệu tra cứu và mở rộng

- [Đặc tả dữ liệu](docs/dataset_specification.md) mô tả từng trường, kiểu dữ liệu, mục tiêu kiểm thử và thẻ.
- [Hướng dẫn gán nhãn](docs/annotation_guidelines.md) giải thích cách chọn API, xử lý thông tin bị sửa và duyệt mẫu.
- [Kế hoạch phân bổ](docs/golden_dataset_plan.md), [ma trận pilot](docs/pilot_matrix.md) và [ma trận chính thức](docs/golden_dataset_matrix.md) giúp truy lại tình huống theo ID và các quy ước nghiệp vụ.
- [Tài liệu SSI FastConnect Trading](https://guide.ssi.com.vn/ssi-products/tieng-viet/fastconnect-trading/danh-sach-cac-api) là nguồn đối chiếu API của dự án.

Khi mở rộng, tạo phiên bản mới, dùng dữ liệu giả lập và cấp `sample_id` duy nhất. Giữ bản dịch và biến thể tương đương cùng `scenario_id` trong cùng một tập. Kiểm tra schema, rà soát tham số cùng lượt làm căn cứ và chỉ đưa mẫu `verified` vào bộ đánh giá.
