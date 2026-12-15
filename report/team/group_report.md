# Báo cáo gửi đội mô hình — Nhóm NHOM30

Một trang. Chỉ số tổng hợp; không ảnh/bản đồ nhiệt/nhãn chi tiết VinFast.

## Kết luận ngắn (2 câu)

Tái lập bằng evalkit (BEV IoU>=0.3, greedy, class-agnostic, cộng tử/mẫu 5 sequence) khớp 100% số công bố: recall v2 giảm 83,4% (5683/6816) xuống 79,8% (5438/6816) (-3,6 điểm, -245 TP), IDSW 49→94 (+45), precision 96,8%→95,9%. 245 hộp v2 mất đều được v1 khớp (0 hộp chỉ v2 khớp) và 210/245 (86%) là class 5 trong 0–40 m, nên mức giảm v2 nghiêng MDL (bỏ sót class 5/IDSW), không phải do nhãn; đồng thời có lỗi SNS/PRC/LBL cục bộ làm giảm chất lượng đánh giá ở cả hai bản.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (TP 5683 / 6816 hộp nhãn), v2 = 79,8% (TP 5438 / 6816). Chênh lệch = -3,6 điểm phần trăm (-245 TP). 1133/6816 hộp bị cả hai bản bỏ sót (không giải thích delta).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | 27 (67,5%) | 40 |
| SNS | 9 (22,5%) | 40 |
| LBL | 2 (5,0%) | 40 |
| PRC | 2 (5,0%) | 40 |

Mẫu 40/1009 episode v2 (NHOM30, cố định, sau phản biện). Phân bố theo loại: MDL áp đảo ở `size` 4/4, `id` 11/15, `cls` 2/2, `miss` 6/11, `yaw` 2/3, `fp` 2/5; SNS ở `miss` 5/11 và `id` 4/15; PRC ở `fp` 2/5; LBL ở `yaw` 1/3 và `fp` 1/5. Chưa đủ chứng cứ để quy tỷ lệ delta recall toàn bộ theo nguyên nhân từ mẫu này (mẫu ưu tiên cấu trúc); quy chi tiết chỉ dùng khi so cùng hộp/frame (như class 5: 210/245 hộp v2 mất).

## Căn cứ sửa nhãn

`fixes.csv` (tag `fixes-d28`) có 5 thao tác, cùng một lỗi: hướng nhãn bị lật.

| Thao tác | Track | Lý do | Phép đo đã kiểm |
| --- | --- | --- | --- |
| 1–5 · `set_yaw` f31–f35 | seq 05, track 1424 (ô tô, class 1) | Hướng nhãn lật 180° ở 5 frame liên tiếp | Yaw nhãn f29–f30 là 270° và 267°, khớp hướng di chuyển của track sau bù ego (266–267°, dịch 10,0 m trong f29–f35); f31–f35 lật sang 77–88°. Sửa mỗi frame bằng yaw gốc + π, giữ dao động nhỏ của người gán nhãn. Hộp có 62–2596 điểm LiDAR, cách 22 m. Căn cứ là hướng di chuyển của chính track, không dựa vào dự đoán v2. |

Trong 7 episode từng gán LBL, nhóm chỉ sửa 1 track. Các episode còn lại không sửa vì:

- **Không phải lỗi nhãn** (đã đổi mã sau phản biện chéo): 2 episode mất cung LiDAR phía sau (SNS), 1 episode nhãn lệch 1 frame sau khoảng đứt (PRC), 1 episode người đi bộ có yaw dao động nhưng hộp gần vuông nên yaw không giải thích được miss (MDL). Không dùng `delete_label` vì các vật này có thật.
- **Chưa đủ chứng cứ:** seq 05 track 1187 đổi từ 7,0 m / cao 2,72 m / class 3 (f7) sang 4,5 m / cao 1,61 m / class 1 (f8–f11). Có thể là gộp nhầm 2 vật (`split` ở f8), nhưng vị trí liền mạch và số điểm ổn định (17–26) cho thấy cũng có thể là 1 vật. Không sửa để tránh làm nhãn f7 sai thêm. Cần kiểm ảnh camera f7–f8.
- **Không có thao tác phù hợp:** thiếu nhãn (không có thao tác thêm nhãn) và nhãn lệch frame (không có thao tác dời frame). Ghi thành khuyến nghị dưới đây.

Khuyến nghị về nhãn:

| # | Vấn đề | Bằng chứng | Khuyến nghị |
| --- | --- | --- | --- |
| K1 | Hướng nhãn người đi bộ (class 5) dao động | seq 01 track 1256: yaw nhảy tới 166° giữa 2 frame; hộp khoảng 0,7 × 0,6 m | Quy ước gán hướng cho class 5 (theo hướng di chuyển, cố định khi gần đứng yên); kiểm tra tự động nhảy yaw > 90° |
| K2 | Thiếu nhãn xe đi ngược chiều | seq 01 f33–f38: dự đoán v2 bám quỹ đạo đều, điểm đỉnh 1946 ở 15 m, không hộp nhãn nào trong 12 m | Bổ sung track nhãn; rà làn ngược chiều seq 01 |
| K3 | Nhãn lệch 1 frame sau khoảng đứt | seq 03: mất 1 frame giữa f20–f21 (2000 ms so với 1000 ms); từ f22, nhãn frame N trùng vị trí dự đoán frame N+1; hộp nhãn gần rỗng (27 / 0 / 0 điểm) trong khi hộp dự đoán có 792 / 164 / 57 điểm | Đồng bộ lại nhãn seq 03 theo timestamp; kiểm tra tự động sau mỗi khoảng đứt |

Chất lượng nhãn khôi phục (coach trả sau khi chấm): trước …, sau …, phần khôi phục ….

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | **MDL** (mô hình v2 bỏ sót class 5 & tăng IDSW) | 27/40 (67,5%) episode mẫu là MDL (11/15 `id`, 6/11 `miss`, 4/4 `size`, 2/2 `cls`, 2/3 `yaw`, 2/5 `fp`). Class 5 trong 0–40 m chiếm 210/245 (86%) hộp v2 mất (recall v1 84,5% 441/522 → v2 44,3% 231/522; 0–20 m 91,7% 121/132 → 26,5% 35/132); IDSW tăng 49 → 94 (+45). | **Rework mô hình v2**: rà lại ngưỡng phát hiện/huấn luyện class 5 ở 0–40 m và bộ liên kết tracker gây IDSW ở class 1 (+27) và class 4 (+9). | Cao (P0) |
| 2 | **SNS** (LiDAR mất cung phía sau xe) | 9/40 (22,5%) episode mẫu là SNS (5 `miss`, 4 `id`). Hộp 0 điểm tập trung ở cung phía sau: `seq 01` f40–54 (60–180°), `seq 04` f10–12 (0–120°) và `seq 05` f42–47 (62 hộp rỗng, 60–180°); ảnh hưởng cả v1 và v2 (649/6816 hộp nhãn 0 điểm, 603/649 cả hai bản bỏ sót). | Không xóa nhãn ở vùng mất cung LiDAR; kiểm tra che khuất/đồng bộ LiDAR phía sau và tách riêng lát này khi đánh giá. | Trung bình (P1) |
| 3 | **PRC** (nhãn lệch 1 frame sau khoảng đứt `seq 03`) | 2/40 (5,0%) episode mẫu là PRC (`03-fp-P20124-22`, `03-fp-P20169-24`). Giữa f20–f21 mất 1 frame (2000 ms thay vì 1000 ms); từ f22 nhãn lệch 1 frame so với điểm LiDAR/dự đoán, kéo theo 93 episode `fp`/`miss` đồng thời quanh đoạn này. | Căn lại timestamp/frame nhãn của `seq 03` từ f22 trở đi trong pipeline tiền xử lý trước khi đánh giá lại. | Cao (P1) |
| 4 | **LBL** (lỗi nhãn cục bộ) | 2/40 (5,0%) episode mẫu là LBL (`05-yaw-L1424-31` yaw, `01-fp-P20206-33` fp thiếu nhãn). Nghi vấn bổ sung (ngoài mẫu): gộp track `L1187` seq05 f7→f8 và dao động yaw class 5. Nhãn không đổi giữa v1 và v2 nên không giải thích mức giảm recall 3,6 điểm. | Đã sửa yaw track 1424 seq05 (5 ops). Bổ sung QC cho nhãn thiếu (`fp` dài), tách track sai và kiểm yaw class 5. | Trung bình (P2) |

## Recall có trọng số theo class

Trọng số (w) theo class nhãn: class 4 (xe hai bánh) và class 5 (người đi bộ) = **2**, class 1–3 = **1**. Lý do: VRU (class 4/5) có rủi ro an toàn cao hơn và class 5 là nơi v2 suy giảm lớn nhất; dùng cùng bộ trọng số và cùng giao thức khớp cho v1/v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 3808*1 + 202*1 + 125*1 + 1107*2 + 441*2 = 7231 | 4597*1 + 222*1 + 155*1 + 1320*2 + 522*2 = 8658 | 83,52% (7231/8658) |
| v2 | 3787*1 + 202*1 + 125*1 + 1093*2 + 231*2 = 6762 | 8658 | 78,10% (6762/8658) |

So với recall thường (83,4%→79,8%, -3,6 điểm), recall có trọng số giảm mạnh hơn (83,52%→78,10%, -5,42 điểm) vì v2 bỏ sót class 5 (441/522→231/522) vốn được trọng số 2. IDSW báo riêng (số lần đổi ID, không gộp vào recall): v1 = 49, v2 = 94 (+45).

## Quyết định: Hold / Rework v2 — điều kiện: đạt lại recall/IDSW sau khi sửa MDL class 5 và xử lý PRC/LBL/SNS

Chi tiết trong `ket-qua/decision.md`.
