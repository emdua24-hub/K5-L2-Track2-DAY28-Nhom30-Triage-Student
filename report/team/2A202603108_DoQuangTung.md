# Báo cáo cá nhân · Day 28

- MSSV: 2A202603108
- Họ và tên: Đỗ Quang Tùng
- Mã nhóm và vai trò: NHOM30 · P2 Trưởng phân loại

## Việc đã thực hiện

### T4 · Phân loại mẫu 40 episode (45–90′) — Trưởng phân loại

- Kết quả: [`ket-qua/triage.json`](../../ket-qua/triage.json) và [`ket-qua/sample40.json`](../../ket-qua/sample40.json) (mã nhóm `NHOM30`, 40/1009 episode v2 ở ngưỡng BEV IoU ≥ 0,3).
- Tổ chức chia 40 episode cho 4 thành viên (mỗi người 10 mục): Đỗ Quang Tùng (`#1–10`), Phạm Huỳnh (`#11–20`), Đặng Thu Hương (`#21–30`), Nguyễn Quốc Việt (`#31–40`), kèm phản biện chéo tối thiểu 5 mục/người.
- Trực tiếp phân loại 10 episode (`#1–10`, gồm 6 `id`, 2 `yaw`, 1 `size`, 1 `cls`: kết quả 8 `MDL`, 2 `SNS`), hợp nhất 4 tệp thành bản duy nhất đủ 40/40 mục có mã nguyên nhân gốc hợp lệ và 40/40 bằng chứng có số liệu.
- Kết quả tổng hợp mẫu 40 episode v2: **MDL 25/40 (62,5%)**, **LBL 7/40 (17,5%)**, **SNS 7/40 (17,5%)**, **PRC 1/40 (2,5%)**.
- Bàn giao danh sách 7 mục gán `LBL` sang Trưởng sửa nhãn (P3) làm đầu vào cho `ket-qua/fixes.csv` ở T5.

### T6 · Báo cáo và trình bày (110–135′)

- Chuẩn bị bảng phân bố nguyên nhân gốc và **Bảng Phát hiện** (kèm 2 phát hiện diện rộng của nhóm: mất cung LiDAR phía sau 60–180° ở seq 01 f40–54, seq 05 f42–47 và lệch 1 frame sau khoảng đứt seq 03 f22) để đưa vào [`group_report.md`](group_report.md).
- Soạn nội dung **Slide 4** (*Kết quả phân loại 40 episode và bằng chứng*) cho `ket-qua/present.pdf`, chỉ dùng số liệu tổng hợp, không đưa ảnh BEV hay bản đồ nhiệt.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Kiểm tra tự động toàn bộ 40 mục trong [`ket-qua/triage.json`](../../ket-qua/triage.json) đối chiếu với [`ket-qua/sample40.json`](../../ket-qua/sample40.json).
- **Cách kiểm:** Xác nhận mã nhóm `NHOM30` trên `error_triage.html` khớp 100% với `python -m evalkit --sample NHOM30`; kiểm tra đủ 40/40 episode không trùng lặp/xung đột, mọi `root_cause` thuộc `{LBL, MDL, SNS, PRC}`, mọi `evidence` chứa ít nhất một con số; đối chiếu chéo phân bố nguyên nhân với kết quả tái lập và cắt lát ở [`ket-qua/metrics_repro.md`](../../ket-qua/metrics_repro.md) và [`ket-qua/slices.md`](../../ket-qua/slices.md).
- **Điều đã học:** Không thể gán nguyên nhân gốc theo loại episode hay dựa trên một chỉ số recall gộp duy nhất. Cùng loại `miss` hoặc `id` có thể xuất phát từ mô hình (`MDL`: 11/15 `id`, 5/11 `miss`), cảm biến (`SNS`: 4/15 `id`, 3/11 `miss`, đặc biệt mất cung LiDAR 60–180° phía sau xe), hoặc nhãn (`LBL`: 3/11 `miss`). Việc gom lỗi theo episode và kiểm tra bằng chứng số liệu (số điểm LiDAR, khoảng cách, khoảng đứt dữ liệu) cho thấy phần lớn lỗi trong mẫu v2 đến từ mô hình (25/40 = 62,5%), không ủng hộ kết luận quy lỗi cho nhãn của đội mô hình.
