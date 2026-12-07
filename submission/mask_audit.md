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

- **Cái được tính loss** chỉ là quyết định cuối của dòng: một khối `<tool_call>…</tool_call>` cộng token dừng `<|im_end|>`, tức 37 / 1194 token (3.1%) ở dòng A-0002 bước 3/4. System prompt, luật vận hành, schema tool, câu hỏi của user, các lượt gọi tool trước đó và cả hai `<tool_response>` đều là context xám: model chỉ đọc, không bị chấm.
- **Tool result không mang loss** vì đó là lời của thế giới (kết quả SQLite), không phải lựa chọn của model. Nếu đặt loss lên đó, model sẽ học cách tự viết ra observation, tức là bịa kết quả tool thay vì gọi tool và chờ kết quả thật. Ở inference, `call_tool` mới là nơi sinh observation nên model không bao giờ được phép sinh ra nó.
- **Mode `everything` cho 1194 / 1194 token (100%)**: loss bị chia cho toàn bộ system prompt và observation vốn giống nhau ở mọi dòng, nên gradient dành cho một quyết định duy nhất (37 token) bị pha loãng khoảng 32 lần, và model còn bị dạy chép lại prompt và bịa tool result. Mode `all-assistant` cho 106 token, nhưng các lượt assistant giữa trajectory được render không có khối `<think></think>` rỗng, trong khi lúc inference lượt nào cũng được sinh sau generation prompt có khối đó.
- **Điều bất ngờ nhất:** `position_check` cho thấy khi render cả trajectory một lần thì chỉ 1/4 lượt assistant có prompt inference là prefix của text train (chỉ lượt cuối đúng, vì template của Qwen3 chỉ thêm `<think>` rỗng cho lượt assistant cuối). Đó là lý do lab dùng **mỗi quyết định một dòng**: mỗi dòng kết thúc ở quyết định đang học nên prefix khớp 100% với prompt inference, và script `assert` điều này trước khi train.
