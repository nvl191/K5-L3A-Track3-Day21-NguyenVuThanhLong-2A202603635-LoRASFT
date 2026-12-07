# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Vũ Thành Long (nhóm 1 người) · Máy: Mac M1 Max 64 GB, Apple MPS, fp32 · Adapter: live do nhóm train
Đường: LogiX (dữ liệu và benchmark có sẵn) · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenVuThanhLong-2A202603635-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1O1_HUoNQUkXll0i5a3lXJ3nTyt0BZ1Jl?usp=sharing (adapter LoRA 39 MB, GGUF Q8_0 và Q4_K_M; không commit vào repo) · Công cụ AI đã dùng: Claude Code (Claude Sonnet 5.5) để chạy lệnh, sửa lỗi bộ nhớ khi train và soạn bản nháp báo cáo; mọi con số lấy từ `results/`.

## 1 · Mask audit
Chỉ quyết định cuối của mỗi dòng mang loss: một khối `<tool_call>…</tool_call>` cùng `<|im_end|>`, 37 / 1194 token (3.1%) ở dòng A-0002 bước 3/4. System prompt, câu hỏi, các lượt trước và mọi `<tool_response>` là context xám, vì tool result là lời của thế giới và nếu đặt loss lên đó model sẽ học tự bịa observation. Mode `everything` cho 100% token nên gradient của một quyết định bị pha loãng bởi prompt lặp lại; mỗi quyết định một dòng đảm bảo prompt inference là prefix của text train (render cả trajectory một lần thì chỉ 1/4 lượt đúng).

## 2 · Train
Config: r = 16, α = 32, target all-linear, dropout 0.05, lr 2e-4 (cosine, warmup 10), 1 epoch, effective batch 8, seed 21 · rows: 1040 (3.1% token mang loss, 10,092,544 tham số train, 1.67%) · thời gian: 34.9 phút (130 bước, MPS).
Loss giảm từ 0.64 (bước 5) xuống 0.002–0.004 (bước 120–130), nhưng loss thấp chỉ nói model thuộc các dòng train; kết luận chỉ dựa vào pass^k trên dev ở §3. Lưu ý trung thực: lần train đầu bị dừng ở bước 49 vì allocator của MPS phình tới 64 GB RAM (swap, 6 phút/bước). Tôi thêm callback giải phóng cache MPS sau mỗi micro-batch vào `labkit/train.py`, giữ nguyên cấu hình, rồi train lại từ đầu; số liệu ở đây là của lần train lại.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3, 60 task, nhiệt độ 0.7, live)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ) | 0.25 | 13883 |
| adapted | zero | 0.97 | 3420 |
| regression: contract còn lại (SQL, prompt few cho cả hai) | base → adapted | 0.17 → 0.20 | 2018 → 1679 |

Phụ: base zero đạt pass^k 0.08 (15707 token/lời giải); pass^1 base-few 0.28, adapted 0.99. Base-few hỏng chủ yếu vì không đổi trạng thái xe (22 lượt) và huỷ mà không `get_shipment` trước (9 lượt); adapted chỉ sai 2 lượt trên 180.
Kết luận: trên contract tool-call, LoRA thắng rõ prompt mạnh nhất của chính model (0.97 so với 0.25), và tốn ít token hơn khoảng 4 lần cho mỗi task giải được (3420 so với 13883): prompt mỗi call ngắn hơn vì không cần 4 ví dụ (1055 so với 1916 token), và gần như không có lượt hỏng bị tính vào tử số. Contract SQL, thứ không được train, không tụt (0.17 → 0.20); chênh 2 task trên 60 nằm trong nhiễu, nên chỉ kết luận được là "không thấy hỏng", không phải "SQL tốt lên". Cái phải trả: một adapter 39 MB cho từng contract và một lần train 35 phút; luật và schema vẫn phải nằm trong prompt.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.97 |
| n21-f16.gguf | 1198.2 | 0.98 |
| n21-Q8_0.gguf | 639.4 | 0.98 |
| n21-Q4_K_M.gguf | 396.7 | 0.85 |

Cùng 60 task, k = 3, chạy bằng llama-server `--jinja` (build 12977). Template nằm trong GGUF (4168 ký tự). f16 và Q8_0 giữ nguyên điểm (0.98 so với 0.97 trước export là nhiễu lấy mẫu, không phải cải thiện); Q4_K_M mất 13 điểm pass^k (0.85), chủ yếu do không đổi trạng thái xe (9 lượt) và chọn sai loại xe (3 lượt), tức quantize 4 bit làm hỏng những quyết định cần chính xác nhất. Thí nghiệm `--no-template-kwargs` (không gửi `enable_thinking=false`): Q8_0 rơi từ 0.98 xuống 0.12 và f16 xuống 0.15, 110 lượt lỗi "không có câu trả lời cuối"; model lúc đó sinh khối `<think>` mà adapter chưa từng thấy lúc train, và giới hạn 160 token bị tiêu hết trước khi tới tool call. Kết quả ở `results/export-no-template-kwargs.json` và `results/no_template_kwargs/`.

## 5 · Điều chúng tôi chưa chắc
- Chỉ 60 dev task, một seed train và một lần chạy mỗi cấu hình: khoảng chênh vài task (đặc biệt regression SQL, và f16 so với trước export) nằm trong nhiễu. Chênh 0.25 so với 0.97 thì quá lớn để là nhiễu.
- Base chỉ thử `zero` và `few`; không chạy `--many`, nên "prompt tốt nhất" là tốt nhất trong hai mode, chưa phải many-shot.
- Dev và train cùng sinh từ một generator tổng hợp (task LogiX có mẫu câu cố định), nên 0.97 là độ tin cậy trên phân phối này, không phải trên yêu cầu thật của người dùng.
- Đánh giá HF chạy trên MPS fp32, còn GGUF chạy trên Metal bằng llama.cpp, nên khác kernel và khác bộ lấy mẫu; chênh nhỏ giữa hai phía không nhất thiết do export.
- Chưa làm sweep rank × lr, `q_proj,v_proj`, hay train hai contract (bonus); chỉ làm thí nghiệm `--no-template-kwargs`.
