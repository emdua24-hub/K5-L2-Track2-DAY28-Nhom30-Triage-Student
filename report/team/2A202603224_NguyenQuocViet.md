# Báo cáo cá nhân · Day 28

- MSSV: 2A202603224
- Họ và tên: Nguyễn Quốc Việt
- Mã nhóm và vai trò: NHOM30 · P4 Trưởng báo cáo

## Việc đã thực hiện

### T4 · Phân loại (45–90′) — phần được chia

- Số episode tự phân loại: 10 / 40 (#31–#40 theo phân công NHOM30: `01-miss-L1237-21` đến `04-miss-L1393-52`).
- Số episode phản biện chéo của thành viên khác: 5 (#1–#5 của Đỗ Quang Tùng). Kết quả: #1 nghiêng LBL size (label 10.38x2.75x3.2 vs pred 6.36x2.75x3.18, pts_med 431), #2 MDL ID switch, #3 cần xác nhận BEV (yaw), #4 nghiêng LBL yaw (yaw_jump 173°), #5 MDL ID switch cùng frame/cặp ID với #2.
- Số mục đổi mã sau phản biện: 0 do mình đổi trực tiếp; Tùng chốt bản cuối sau phản biện nhóm (4/5 mục liên quan phần mình/đối chiếu đổi so với đề xuất ban đầu: #32 LBL→SNS, #33 LBL→SNS, #38 LBL→PRC, #34 LBL→MDL; #4 đổi LBL→MDL theo phản biện Huỳnh).
- Kết quả phân loại #31–#40 (đề xuất của mình): MDL 5 (#31,#36,#37,#39,#40), LBL 4 (#32,#33,#34,#38; #38 FP nghi thiếu nhãn), SNS 1 (#35). Bản cuối nhóm (Tùng): #32 SNS, #33 SNS, #34 MDL, #38 PRC, còn lại giữ logic MDL/SNS tương ứng. File bàn giao: `ket-qua/triage_NguyenQuocViet_31-40.json`, `ket-qua/review_NguyenQuocViet.md`.

### T6 · Báo cáo và quyết định (110–135′) — Trưởng báo cáo

- Cập nhật `report/team/group_report.md`: kết luận ngắn, bảng suy giảm recall (v1 83,4% 5683/6816 → v2 79,8% 5438/6816, -245 TP), bảng phân loại nguyên nhân bản cuối sau phản biện (MDL 27/40, SNS 9/40, LBL 2/40, PRC 2/40), 4 phát hiện có bằng chứng số, mục recall có trọng số theo class + IDSW riêng, quyết định Hold/Rework.
- Lập `ket-qua/decision.md`: quyết định cho mô hình v2, nhãn seq03 sau frame 22 (PRC), seq01/seq05 cung 60–180° 0 điểm (SNS/Hold), LBL cục bộ, và giới hạn suy luận mẫu.
- Lập `ket-qua/present.pdf` (5 slide): phụ trách slide 1 (giả thuyết/phương pháp) và slide 5 (quyết định & điều kiện); ghép slide 2/3 từ Huỳnh (`slide2-3_huynh.md`/metrics_repro/slices) và slide 4 từ Tùng (feedback v2).

### Phối hợp

- Gửi cho Tùng: `triage_NguyenQuocViet_31-40.json` + review #1–#5 để hợp nhất trước phút 80.
- Gửi cho Hương (T5): ứng viên LBL #32 L1192 seq04 f10-12, #33 L1503 seq05 f43-45, #34 L1242 seq01 f22-27; #38 FP thiếu nhãn (chỉ khuyến nghị); báo #1/#4 có dấu hiệu LBL. Bản cuối: fixes.csv có 5 thao tác `set_yaw` track 1424 seq05 (LBL `05-yaw-L1424-31`).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Số liệu report khớp `ket-qua/metrics_repro.md`/`slices.md` và evalkit (v1 5683/6816, v2 5438/6816, IDSW 49→94). Recall có trọng số tự tính lại bằng evalkit (w class4/5=2, class1-3=1): v1 7231/8658=83,52%; v2 6762/8658=78,10% (-5,42 điểm). Phân loại bản cuối khớp `ket-qua/triage.json` (27/9/2/2).
- **Cách kiểm:** Chạy `python -m evalkit --metrics all --v1/--v2 --pack student_pack`; script tính recall có trọng số từ `labels.csv` + `match_all()`; đối chiếu phân loại với `triage.json`/`sample40.json`.
- **Điều đã học:** Cần tách "lỗi làm giảm v2 so với v1" (245 hộp v2 mất, chủ yếu class 5/MDL) khỏi "lỗi nền cả hai bản" (1133 hộp cùng sót, 649 hộp 0 điểm/SNS-LBL-PRC); evidence phải có số và không gán nguyên nhân hàng loạt theo loại episode.
