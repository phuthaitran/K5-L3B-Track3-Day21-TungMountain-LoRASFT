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

Chỉ 37/1194 token (3.1%) của dòng mẫu có loss, đó là quyết định cuối `<tool_call>…</tool_call><|im_end|>`; trên toàn bộ 1407 row train, tỉ lệ này là 3.76%. System prompt, lượt user, các lượt assistant trước và toàn bộ `<tool_response>` bị loại vì đó là context, model chỉ được học phần nó tự viết ra. Tool result không mang loss vì nó là lời của thế giới: nếu bị phạt, model sẽ học cách tự bịa observation thay vì chờ tool trả về. Mode `everything` đưa 100% token vào loss (kể cả tool result và system prompt), nên sẽ dạy model viết cả những thứ nó không được quyết định. Chỉ 1/4 lượt của trajectory có prompt inference là prefix của text lúc train, vì vậy ta train từng quyết định (mode `decision`) thay vì cả trajectory một lần.
