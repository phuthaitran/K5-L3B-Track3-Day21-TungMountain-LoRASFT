# LAB 21 · Nhóm

Tên nhóm: TungMountain · Lớp: L3B · Repo: K5-L3B-Track3-Day21-TungMountain-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Trần Phú Thái (trưởng nhóm) | 2A202604001 | Train + export | có |
| 2 | Quách Ngọc Huy | 2A202603956 | Mask audit + đánh giá (CP1, đọc kết quả CP3/CP4 khi có) | có |
| 3 | Đặng Khắc Hoàng Minh | 2A202604082 | Báo cáo + nộp bài (C) | có |

Nhóm 1 người chỉ cần điền dòng 1. Xoá các dòng không dùng.

# Cá nhân

Mỗi thành viên có một mục, đặt tên theo mẫu `## HoVaTen-MSSV` (không dấu).

## TranPhuThai-2A202604001
- Checkpoint đã làm: CP2, CP4
- Đã làm gì: Train model trong Google Colab (GPU T4), tạo adpater, gộp adapter vào weight rồi export GGUF, điền kết quả so sánh trước và sau export, upload adapter và GGUF lên Google Drive.
- Đóng góp: 40%

## QuachNgocHuy-2A202603956

- Checkpoint đã làm: CP1
- Đã làm gì: Chạy mask audit trên dòng mẫu A-0002 (`steps/1_mask_audit.py`, mode decision và everything), kiểm tra 37/1194 token có loss và tool result không có loss. Thống kê toàn bộ train (3.76%) và đọc 10 trajectory PASS ngẫu nhiên để kiểm tra verdict. Nhận xét mask audit: bản nháp, nhóm cần viết lại bằng lời của mình.
- Đóng góp: 30%

## DangKhacHoangMinh-2A202604082

- Checkpoint đã làm: CP1, CP3, phần báo cáo
- Đã làm gì: Tổng hợp số liệu mask audit vào REPORT; đọc `results/compare.json` và `results/summary.md`, điền kết quả so sánh base/adapted, regression SQL và giới hạn phép đo. Hoàn thiện các mục báo cáo dựa trên artifact đã có trong repo.
- Đóng góp: 30%
