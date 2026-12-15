# Báo cáo cá nhân · Day 28

- MSSV: 2A202603047
- Họ và tên: Đặng Thu Hương
- Mã nhóm và vai trò: NHOM30 · P3 Trưởng sửa nhãn kiêm P5 Điều phối

## Việc đã thực hiện

### T4 · Phân loại episode #21–30

- Gán nguyên nhân gốc và viết bằng chứng có số cho 10/10 episode trong mẫu #21–30, gửi Tùng để hợp nhất vào [`ket-qua/triage.json`](../../ket-qua/triage.json).
- Mã đã gán: MDL 5, LBL 2, SNS 2, PRC 1. Sau phản biện chéo, nhóm đổi `05-size-L1187-7` từ LBL sang MDL (nghi track gộp 2 vật, chưa đủ chứng cứ để sửa).
- Hai phát hiện từ phần này, đã đưa vào [`group_report.md`](group_report.md):
  - **Mất cung LiDAR phía sau xe (SNS)** ở seq 01 f40–f54, seq 04 f10–f12, seq 05 f42–f47. Mọi hộp nhãn 0 điểm trong các khoảng này nằm ở cung phía sau xe thu, trong khi cung đó không còn hộp nào có điểm.
  - **Nhãn lệch 1 frame sau khoảng đứt (PRC)** ở seq 03: mất 1 frame giữa f20–f21 (2000 ms so với 1000 ms). Từ f22, nhãn frame N trùng vị trí dự đoán frame N+1.
- Hai phát hiện này dẫn tới đề xuất đổi mã 4 episode LBL của nhóm (2 sang SNS, 1 sang PRC, 1 sang MDL). Tùng đã cập nhật cả 4 ở commit `4005348`.

### T5 · Sửa nhãn (Trưởng sửa nhãn)

- Nộp [`ket-qua/fixes.csv`](../../ket-qua/fixes.csv) tại tag `fixes-d28`: 5 thao tác `set_yaw` cho seq 05 track 1424, f31–f35, sửa hướng nhãn bị lật 180°.
- Rà cả 7 episode từng gán LBL. Chỉ 1 track có lỗi nhãn sửa được bằng các thao tác có sẵn. 4 episode thực ra không phải lỗi nhãn. 2 lỗi nhãn thật (thiếu nhãn, lệch frame) không có thao tác phù hợp, ghi thành khuyến nghị K2, K3 trong `group_report.md`.
- Viết mục "Căn cứ sửa nhãn" trong [`group_report.md`](group_report.md).

### Cả buổi · Điều phối

- Kiểm danh sách tệp nộp với [SUBMISSION.md](../../SUBMISSION.md) trước tag `fixes-d28` và trước tag `nop-d28`. Chỉ stage đúng tệp nộp và kiểm lại bằng `git diff --cached --name-only`.
- Giữ `student_pack/` ngoài Git (đã nằm trong `.gitignore`). Không đưa ảnh BEV hay bản đồ nhiệt vào báo cáo.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** 5 thao tác `set_yaw` của track 1424 đều xoay hướng nhãn đúng 180,0° so với nhãn gốc, và đưa f31–f35 về cùng hướng với f29–f30 (270°, 267°).
- **Cách kiểm:** đọc lại nhãn gốc trong gói bằng `evalkit`, so yaw cũ và mới ở từng frame. Đối chiếu với hướng di chuyển của chính track sau bù ego (266–267°), không dựa vào dự đoán v2.
- **Điểm chất lượng nhãn coach trả (tổng hợp):** trước …, sau …, phần khôi phục ….
- **Điều đã học:** một hộp nhãn có 0 điểm LiDAR không có nghĩa là nhãn thừa. Trong 7 episode nhóm gán LBL, 4 episode thực ra là mất cung cảm biến, lệch frame hoặc lỗi mô hình. Nếu xóa nhãn theo mã ban đầu, chất lượng nhãn sẽ tệ đi. Phải kiểm số điểm theo frame, theo góc quanh xe và quanh khoảng đứt trước khi sửa.

## Công cụ AI

Dùng Claude (Claude Code) để viết script `evalkit` đếm hộp nhãn rỗng theo frame và góc, đọc kích thước và yaw theo track, và soạn bằng chứng. Mọi gợi ý được kiểm lại bằng số đọc trực tiếp từ gói (`support.csv`, nhãn qua `evalkit`) và trên `error_triage.html` trước khi gán mã hoặc sửa nhãn. Ví dụ: gợi ý ban đầu sửa kích thước track 1187 đã bị bỏ sau khi kiểm v1, chiều cao nhãn và phản biện chéo.
