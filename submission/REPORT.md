# LAB 21 · Báo cáo (1 trang)

Nhóm: TungMountain · Máy: Colab T4 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: https://github.com/phuthaitran/K5-L3B-Track3-Day21-TungMountain-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1kZkiSeGBICwAr7Iq2Cvgma3qoyjV0rY0?usp=sharing · Công cụ AI đã dùng: ChatGPT hỗ trợ đọc repo và soạn báo cáo; không tạo số liệu. Claude code hỗ trợ tìm và sửa lỗi khi chạy.

## 1 · Mask audit
Loss chỉ áp dụng cho quyết định cuối của assistant: 37/1194 token (3,1%) ở dòng mẫu; system prompt, user, các lượt assistant trước và tool result đều được mask. Tool result là quan sát do môi trường trả về, nên tính loss lên phần này có thể dạy model tự tạo observation; prompt inference cũng phải là prefix của chuỗi train, điều chỉ đúng ở lượt cuối trong 1/4 lượt của trajectory mẫu.

## 2 · Train
Config: r=16 α=32 lr=0.0002 epochs=1.0 → adapters/n21-lora · rows: 1040 · thời gian: 12,1 phút.

**Loss nói gì, và vì sao không dùng nó để kết luận?**

Khi train model, loss chỉ thể hiện mức độ khớp (fit) của model trên tập dữ liệu huấn luyện hiện tại (training set). Nó không phản ánh chính xác khả năng tổng quát hóa (generalization) của model trên dữ liệu mới thực tế (dev/test set), do đó không thể dùng nó làm cơ sở duy nhất để kết luận model có hoạt động tốt hay không vì có nguy cơ bị overfitting

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 10898 |
| adapted | zero | 0.90 | 3121 |
| regression: contract còn lại (SQL) | few | 0.15 → 0.25 | — |

Kết luận: trên 20 task tool dev, adapter live đạt pass^3 0.90 so với 0.35 của base dùng few-shot; token/task giải được giảm từ 10898 xuống 3121. Điểm SQL regression tăng từ 0.15 lên 0.25 trong lần đo này; đây là kết quả trên một dev slice nhỏ, không chứng minh tổng quát hóa rộng.

## 4 · Export
| file | MB | pass^k | pass@1 | tokens / solved |
|---|---|---|---|---|
| trước export (HF) | — | 0.90 | 0.950 | 3121 |
| n21-f16.gguf | 1198.2 | 0.95 | 0.983 | 3060 |
| n21-Q8_0.gguf | 639.4 | 0.95 | 0.983 | 3060 |
| n21-Q4_K_M.gguf | 396.7 | 0.90 | 0.950 | 3146 |

Cả bốn dòng chạy trên cùng 20 task dev (`same_task_ids: true`) với k = 3 và temperature 0.7, có gửi `enable_thinking=false`. Format của cả bốn đạt 1.0. Chat template có nằm trong GGUF (`template_in_gguf: true`). Export không làm mất điểm: f16 và Q8_0 đạt pass^3 0.95, còn Q4_K_M (nhỏ hơn f16 khoảng 3 lần) đạt 0.90, bằng bản HF. Mỗi chênh lệch 0.05 chỉ là 1 task trong 20. Các task hỏng cũng khác nhau giữa các lần chạy: HF hỏng A-0044 và A-0049, f16 và Q8_0 chỉ hỏng A-0044, Q4_K_M hỏng A-0036 và A-0084. Vì vậy chúng tôi xem các chênh lệch này là nhiễu do sampling, không phải dấu hiệu export làm tốt lên hay tệ đi.

## 5 · Điều chúng tôi chưa chắc
So sánh tool dùng 20 task và k=3; SQL regression cũng chạy trên dev slice giới hạn. Kết quả có sampling (temperature 0.7), nên có thể biến động theo lượt chạy; chưa có nhiều seed hay đánh giá trên máy/backend khác. Phần train và export được thực hiện ở 2 máy khác nhau, bản HF được đo trên Colab, còn các file GGUF được đo bằng llama-server trên WSL.
