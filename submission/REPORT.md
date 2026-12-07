# LAB 21 · Báo cáo (1 trang)

Nhóm: Trần Thanh Tùng (2A202603418) · Máy: Colab T4 (Tesla T4 GPU) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-TranThanhTung-2A202603418-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1BymeyQQuBL3eDeM9BvDclPsp0uN99SuG?usp=sharing · Công cụ AI đã dùng: Antigravity (Gemini) hỗ trợ thiết lập script chạy Colab và rà soát cấu trúc báo cáo (toàn bộ số liệu trích xuất trực tiếp từ `results/`)

## 1 · Mask audit
Ở mode `decision`, loss chỉ được tính trên đúng quyết định cuối của mỗi dòng (`<tool_call>…</tool_call><|im_end|>`, chiếm `37 / 1194` token = `3.1%` ở mẫu `A-0002` bước `3/4` và `3.08%` trên toàn tập train), giúp model tập trung học cú pháp JSON gọi tool và token dừng `<|im_end|>`. Toàn bộ system prompt, yêu cầu người dùng, các lượt assistant trước đó, khối mở đầu `<think>\n\n</think>\n\n` và đặc biệt là `<tool_response>` đều bị loại khỏi loss (`label = -100`), vì `<tool_response>` là dữ liệu quan sát do môi trường SQLite trả về chứ không phải lời của model (nếu tính loss lên nó như mode `everything`, model sẽ học cách tự bịa observation). Việc tách mỗi quyết định thành một dòng riêng còn đảm bảo prompt lúc inference luôn là prefix khớp 100% với văn bản lúc train (`prompt_alignment_ok = True`), tránh lỗi lệch khối `<think>` rỗng ở các lượt giữa khi gộp cả trajectory (`1/4` lượt khớp).

## 2 · Train
Config: LoRA `r=16`, `α=32`, `dropout=0.05`, `target_modules=all-linear` (`10,092,544 / 606,142,464` tham số = `1.67%`), `lr=2e-4` (cosine, warmup 10 steps), `epochs=1.0`, `effective_batch=8` · rows: `1040` (lọc từ `1058` trajectory N19 → `782` verdict PASS → `727` sau khử trùng, tách nghiêm ngặt theo `task_id` không lẫn task dev) · thời gian: `11.1` phút (`664.0` giây, `130` steps ở `fp16` trên Tesla T4).
Loss huấn luyện giảm nhanh từ `0.6453` (step 5) xuống `0.0044` (step 130), phản ánh việc adapter khớp tốt phân phối token gọi tool trên tập train. Tuy nhiên loss thấp không cho biết model có tuân thủ chuỗi 5 luật vận hành nhiều bước và đưa database SQLite về đúng trạng thái cuối trên tác vụ mới hay không, nên không dùng loss để chọn model hay kết luận mà phải đo `pass^k` trên tập dev held-out.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4-shot; zero-shot đạt 0.13) | 0.37 (0.3667) | 10599 |
| adapted | zero | 0.97 (0.9667) | 3006 |
| regression: contract còn lại (`sql`) | base (few) → adapted (few) | 0.13 (0.1333) → 0.17 (0.1667) | 2271 → 2189 |

Kết luận: Trên cùng 30 dev task IDs (`k = 3`, `temperature = 0.7`, chấm `live`), LoRA fine-tuning thắng vượt trội prompt mạnh nhất của base model (`few`-shot) ở contract A (`tool`), kéo `pass^3` tăng từ `0.37` (`11/30` task qua cả 3 lượt) lên `0.97` (`29/30` task qua cả 3 lượt, `pass^1 = 0.99` với `89/90` lượt đúng) và giảm **3.53 lần** số token tiêu tốn cho mỗi task giải được (`10599` xuống `3006` nhờ bỏ được 4 ví dụ dài khỏi prompt ở mỗi bước gọi tool và gần như không tốn token cho lượt hỏng). Đổi lại là chi phí xây checker lọc dữ liệu sạch và `11.1` phút train GPU, nhưng kiểm tra regression trên contract B (`sql`, không train) cho thấy adapter không làm hỏng năng lực ngoài miền (`pass^3` nhích từ `0.13` lên `0.17`, `delta = +0.0334`, tỉ lệ đúng định dạng khối ```` ```sql ```` tăng từ `0.66` lên `0.96`).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.97 (0.9667) |
| n21-f16.gguf | 1198.2 | 0.97 (0.9667) |
| n21-Q8_0.gguf | 639.4 | 0.97 (0.9667) |
| n21-Q4_K_M.gguf | 396.7 | 0.93 (0.9333) |

Chat template của Qwen3 đã nằm sẵn bên trong file GGUF (`template_in_gguf = true`, `4168` ký tự) và được `llama-server --jinja` thực thi kèm `enable_thinking=false` trên đúng 30 dev task IDs của Bước 3. Quá trình merge và xuất sang `n21-f16.gguf` cũng như lượng tử hoá `n21-Q8_0.gguf` (nhẹ hơn gần một nửa) không làm mất điểm `pass^3` nào (`0.97`), còn bản nén 4-bit `n21-Q4_K_M.gguf` giảm ~3 lần dung lượng (`396.7 MB`) chỉ tụt nhẹ `pass^3` xuống `0.93` (thêm đúng 1/30 task trượt 1 lượt, trong khi `pass^1` vẫn giữ `0.98`).

## 5 · Điều chúng tôi chưa chắc
Phép đo hiện tại thực hiện trên lát cắt 30 dev task đầu tiên mỗi contract (`--limit 30`, `k = 3`, `temperature = 0.7`) để tránh tràn VRAM khi chấm `fp32` trên T4, nên mỗi task tương ứng bước nhảy `±0.0333` trên `pass^3` (các biến động nhỏ như `+0.0334` ở SQL hay `-0.0334` ở `Q4_K_M` chỉ chênh lệch đúng 1 task và chưa đủ kết luận có ý nghĩa thống kê). Ngoài ra, chúng tôi mới train 1 seed duy nhất (`seed = 21`), chưa thử baseline `--many` (many-shot), có sự khác biệt về chế độ số học giữa `HFBackend` (`fp32`) và `llama-server` (`f16`/`Q8_0`/`Q4_K_M`), và miền dữ liệu LogiX-VN là synthetic có luật tường minh nên mức `pass^3 = 0.97` có thể giảm khi gặp dữ liệu người dùng thực tế nhiễu hơn.
