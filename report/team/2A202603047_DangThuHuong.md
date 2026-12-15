# Báo cáo cá nhân · Day 28

- MSSV: 2A202603047
- Họ và tên: Đặng Thu Hương
- Mã nhóm và vai trò: NHOM30 · P3 Trưởng sửa nhãn kiêm P5 Điều phối

## Việc đã thực hiện

### T5 · Sửa nhãn (90–110′) — Trưởng sửa nhãn

- Kết quả: [`ket-qua/fixes.csv`](../../ket-qua/fixes.csv), nộp một lần tại tag `fixes-d28`.
- Số thao tác đã nộp: … / 30 (`set_size` …, `set_yaw` …, `set_class` …, `delete_label` …, `merge` …, `split` …).
- Đầu vào: … episode gán LBL trong `ket-qua/triage.json` (trên tổng 40 episode của mẫu).
- Số episode LBL được sửa: … / …. Số episode LBL không sửa được bằng thao tác có sẵn, chuyển thành khuyến nghị trong [`group_report.md`](group_report.md): ….
- Căn cứ của từng thao tác ghi trong mục “Căn cứ sửa nhãn” của [`group_report.md`](group_report.md).

### T4 · Phân loại (45–90′) — phần được chia

- Số episode tự phân loại: … / 40. Số episode phản biện chéo của thành viên khác: … (yêu cầu tối thiểu 5).
- Số mục đổi mã sau phản biện: ….

### Cả buổi · Điều phối

- Giữ giờ theo các mốc trong [CHECKPOINTS.md](../../CHECKPOINTS.md). Mốc phút 110 (`fixes-d28`) đạt lúc …; mốc phút 135 (`nop-d28`) đạt lúc ….
- Kiểm danh sách tệp nộp với [SUBMISSION.md](../../SUBMISSION.md) bằng `git diff --cached --name-only` trước mỗi commit nộp.
- Bảo mật dữ liệu: kiểm `student_pack/` không bị stage; không có ảnh BEV hoặc bản đồ nhiệt trong slide hay báo cáo.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** …
  (Ví dụ cách ghi: “… / … thao tác `set_size` có số điểm LiDAR trong hộp sau sửa tăng từ trung vị … lên …”.)
- **Cách kiểm:** …
  (Ví dụ: kiểm bảng thao tác từ trên xuống trong thẻ 4 của `error_triage.html`, không còn dòng báo lỗi; so số điểm trong hộp trước và sau sửa ở cùng frame.)
- **Điểm chất lượng nhãn coach trả (tổng hợp):** trước …, sau …, phần khôi phục ….
- **Điều đã học:** …
