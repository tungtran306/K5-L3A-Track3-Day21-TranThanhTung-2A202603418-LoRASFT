# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở mode `decision`, toàn bộ system prompt (5 luật vận hành và 6 tool schema), câu yêu cầu của người dùng, các lượt gọi tool trước đó (`get_shipment`, `find_vehicles`), các khối `<tool_response>` và phần mở đầu `<think>\n\n</think>\n\n` đều bị gán nhãn `-100` để loại khỏi loss; chỉ duy nhất quyết định cuối `<tool_call>...assign_vehicle...</tool_call><|im_end|>` (`37 / 1194` token, chiếm `3.1%`) mang loss để model học đúng cú pháp gọi tool lẫn điểm dừng `<|im_end|>`. Phần `<tool_response>` tuyệt đối không được tính loss vì đây là kết quả quan sát do môi trường SQLite trả về chứ không phải đầu ra của model; nếu tính loss lên nó, model sẽ bị dạy thói quen tự bịa ra dữ liệu trả về thay vì dừng lại chờ hệ thống thực thi tool. Nếu dùng mode `everything` (`1194 / 1194` token mang loss), tới `96.9%` tín hiệu gradient bị loãng vào việc học vẹt system prompt, lặp lại câu người dùng và bịa `<tool_response>` thay vì tập trung vào hành động cần chọn. Ngoài ra, việc tách mỗi quyết định thành một dòng huấn luyện độc lập giúp prompt lúc inference luôn là prefix khớp 100% với văn bản lúc train (trong khi nếu gộp cả trajectory 4 bước vào một dòng như `all-assistant` thì chỉ `1/4` lượt có khối `<think>` rỗng khớp với điều kiện chạy thật).
