# LAB 21 · Báo cáo (1 trang)

Nhóm: TungMountain · Máy: Colab T4 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: https://github.com/phuthaitran/K5-L3B-Track3-Day21-TungMountain-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1kZkiSeGBICwAr7Iq2Cvgma3qoyjV0rY0?usp=sharing · Công cụ AI đã dùng: ChatGPT hỗ trợ đọc repo và soạn báo cáo; không tạo số liệu.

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
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.90 |
| GGUF | chưa có artifact | chưa đo |

CP4 chưa chạy được trong môi trường repo hiện tại: không có adapter trong `adapters/` (chỉ có `.gitkeep`) và chưa có `results/export.json`. Vì vậy nhóm chưa thể kết luận export có làm giảm điểm hay xác nhận chat template trong GGUF; cần chạy lại CP4 trên máy có adapter đã train rồi cập nhật bảng này.

## 5 · Điều chúng tôi chưa chắc
So sánh tool dùng 20 task và k=3; SQL regression cũng chạy trên dev slice giới hạn. Kết quả có sampling (temperature 0.7), nên có thể biến động theo lượt chạy; chưa có nhiều seed hay đánh giá trên máy/backend khác. CP4 chưa chạy vì adapter không có trong repo, nên chưa có kết quả round-trip.
