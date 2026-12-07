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

Chỉ quyết định cuối của dòng được tính loss: 37/1194 token (3.1%), gồm khối `<tool_call>` gọi `assign_vehicle` và `<|im_end|>`; system prompt, câu của người dùng, các lượt gọi tool trước và tool result chỉ là context. Tool result là dữ liệu do môi trường trả về, không phải lời của model, nên nếu tính loss lên nó thì ta đang dạy model tự viết ra observation (bịa xe, bịa trạng thái) thay vì dừng lại chờ tool. Với mode `everything`, cả 1194 token đều mang loss (kiểm tra của script lúc đó báo tool result cũng bị tính: True), phần quyết định chỉ còn khoảng 3% tín hiệu và phần lớn gradient dành cho việc chép lại system prompt lặp đi lặp lại. Mode `all-assistant` tính 106 token, nhưng khi render cả trajectory chỉ 1/4 lượt có prompt lúc inference là prefix đúng, vì template của Qwen3 bỏ khối `<think>` rỗng ở các lượt cũ; tách mỗi quyết định thành một dòng tránh được độ lệch này.
