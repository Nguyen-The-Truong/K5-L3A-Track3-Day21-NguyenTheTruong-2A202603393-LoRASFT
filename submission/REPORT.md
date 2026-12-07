# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyen The Truong (cá nhân) · Máy: laptop Windows 11, RTX 3050 Laptop 4 GB · Adapter: live, tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenTheTruong-2A202603393-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1paaUaPBoJ6NODTK6lMEMcGKDlMHi_O3Q?usp=sharing · Công cụ AI đã dùng: Claude Code (cài môi trường, chạy các bước, phân tích kết quả, soạn nháp nhận xét và báo cáo)

## 1 · Mask audit
Loss chỉ rơi vào quyết định cuối của mỗi dòng (`<tool_call>…<|im_end|>`, 37/1194 token ở row mẫu). System prompt, câu người dùng, các lượt trước và tool result chỉ là context. Tool result là lời của môi trường; train lên nó là dạy model tự bịa observation.

## 2 · Train
Config: r=16, α=32, all-linear, dropout 0.05, lr 2e-4, 1 epoch, seed 21 · rows: 1040 (1058 lượt → 782 PASS → 727 sau khử trùng, chỉ contract tool; tách theo `task_id`) · supervised 3.1% token · 130 step · thời gian: 28.5 phút.
Khác mặc định vì GPU 4 GB trên Windows: `--batch 1` (batch hiệu dụng vẫn 8), batch sinh ở bước 3 là 8, đặt `USE_HUB_KERNELS=NO` (kernel Liger cần `triton`).
Loss giảm từ 0.68 (step 5) xuống 0.006 (step 130). Loss chỉ đo việc đoán lại token của expert, không cho biết state cuối của database có đúng không, nên kết luận dựa trên bước 3.

## 3 · Base vs adapted trên cùng 60 dev task IDs (k = 3, temperature 0.7)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base zero | zero | 0.10 | 14419 |
| base (prompt tốt nhất) | few | 0.27 | 13744 |
| adapted | zero | 0.97 | 3408 |
| regression: SQL (không train) | few: base → adapted | 0.10 → 0.40 | 2265 → 1188 |

Kết luận: trên contract tool, adapter thắng rõ prompt mạnh nhất đã thử (0.27 → 0.97) và tốn khoảng 1/4 token cho mỗi lượt giải được. Lỗi chính của base few là thiếu hành động (không đổi trạng thái xe, không tạo ticket, không gửi tin nhắn). Trên SQL không thấy regression. Điểm SQL tăng chủ yếu đi cùng việc đúng format hơn (format 0.64 → 0.97, lỗi "cần đúng một khối sql" từ 64 xuống 5 lượt); SQL vẫn sai nhiều (0.40), nên không kết luận là adapter giỏi SQL hơn. Cái giá: phải train 28.5 phút và duy trì thêm một model.

## 4 · Export (30 dev task đầu, k = 3)

| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng task) | — | 0.97 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 1.00 |

Không thấy mất điểm sau export, kể cả Q4_K_M; chênh 0.97 → 1.00 chỉ là 1 task trên 30, và backend sinh khác nhau, nên không coi là cải thiện. Chat template nằm trong GGUF.

**Thí nghiệm `--no-template-kwargs`** (`results/bonus_no_template_kwargs/`): pass^k còn 0.30 (f16), 0.23 (Q8_0), 0.20 (Q4_K_M). Không gửi `enable_thinking=false` thì template không chèn khối `<think></think>` rỗng như lúc train; model viết phần suy luận (server trả về ở `reasoning_content`) rồi mới trả lời, và ở nhiều lượt hết giới hạn 160 token trước khi có câu trả lời cuối (lỗi nhiều nhất: "không có câu trả lời cuối", 39/90 lượt với f16).

## 5 · Điều chúng tôi chưa chắc
- Split theo `task_id` nhưng 56/60 câu dev tool trùng mẫu câu với train sau khi che mã và số (`results/template_overlap.json`). Con số 0.97 đo khả năng làm đúng trên các mẫu câu quen, chưa chứng minh tổng quát hoá sang cách hỏi mới.
- Base chỉ thử `zero` và `few`, chưa thử `many`; prompt tốt hơn có thể thu hẹp khoảng cách.
- Một seed train, 60 task, k = 3; export chỉ đo trên 30 task. Dữ liệu synthetic, một công ty hư cấu.
