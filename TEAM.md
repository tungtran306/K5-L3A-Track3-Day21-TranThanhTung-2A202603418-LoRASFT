# LAB 21 · Nhóm

Tên nhóm: Cá nhân (TranThanhTung-2A202603418) · Lớp: L3A · Repo: K5-L3A-Track3-Day21-TranThanhTung-2A202603418-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Trần Thanh Tùng (trưởng nhóm) | 2A202603418 | Thực hiện toàn bộ bài lab (CP1–CP4), phân tích kết quả và viết báo cáo | có |

# Cá nhân

## TranThanhTung-2A202603418

- Checkpoint đã làm: CP1, CP2, CP3, CP4
- Đã làm gì: Thực hiện mask audit trước khi train (CP1), lọc dữ liệu theo verdict và huấn luyện live LoRA adapter `r=16, α=32` trên `Qwen/Qwen3-0.6B` bằng GPU Tesla T4 (CP2). Đánh giá công bằng base (zero-shot, few-shot) đối chiếu với adapted cùng kiểm tra regression trên contract SQL (CP3), sau đó merge, convert và quantize sang GGUF (`f16`, `Q8_0`, `Q4_K_M`) để chấm round-trip qua `llama-server` và tổng hợp báo cáo (CP4).
- Đóng góp: 100%
