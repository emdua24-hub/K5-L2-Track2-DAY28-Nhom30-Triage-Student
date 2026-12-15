# Tái lập số liệu — Nhóm 30

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
python -m evalkit --metrics all [--v1] --iou 0.1
python -m evalkit --metrics all [--v1] --iou 0.5
python -m evalkit --metrics all [--v1] --iou 0.7
python -m evalkit --metrics all [--v1] --consecutive-idsw
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0 | 5683 / 6816 | Khớp; cùng giao thức IoU ≥ 0,3, tham lam, không xét class, cộng tử/mẫu số |
| Recall | v2 | 79,8% | 79,8% | 0 | 5438 / 6816 | Khớp |
| Precision | v1 | 96,8% | 96,8% | 0 | 5683 / 5869 | Khớp |
| Precision | v2 | 95,9% | 95,9% | 0 | 5438 / 5673 | Khớp |
| IDSW | v1 | 49 | 49 | 0 | 49 sự kiện | Đếm mọi lần pred ID đổi so với lần khớp trước trên cùng track nhãn, kể cả khi cách nhiều frame |
| IDSW | v2 | 94 | 94 | 0 | 94 sự kiện | Như trên |
| Frag | v1 | 207 | 207 | 0 | 207 | Cộng (số đoạn khớp liên tiếp − 1) trên mỗi track nhãn |
| Frag | v2 | 225 | 225 | 0 | 225 | Như trên |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. Hai bản dùng **cùng tập nhãn** (6816 hộp), chỉ khác tệp dự đoán.

Chênh lệch v1 → v2: recall −3,6 điểm phần trăm (−245 TP), precision −0,9 điểm, IDSW +45, Frag +18.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |

## So cùng hộp nhãn giữa hai bản

Vì nhãn giống nhau, có thể so từng hộp nhãn: khớp ở v1 hay v2 (cùng IoU ≥ 0,3).

| Sequence | Khớp cả hai | Chỉ v1 khớp (v2 mất) | Chỉ v2 khớp | Không bản nào khớp | Khoảng đứt (frame) |
| --- | --- | --- | --- | --- | --- |
| sequence_01 | 1350 | 81 | 0 | 231 | không có |
| sequence_02 | 931 | 56 | 0 | 92 | 28, 49, 52 |
| sequence_03 | 825 | 44 | 0 | 286 | 5, 21 |
| sequence_04 | 1071 | 39 | 0 | 312 | 4, 7 |
| sequence_05 | 1261 | 25 | 0 | 212 | 3, 20, 26, 29, 36 |
| **Tổng** | **5438** | **245** | **0** | **1133** | |

- Toàn bộ mức giảm recall (245 / 6816 = 3,6 điểm) là các hộp v1 bắt được mà v2 bỏ sót. Không có hộp nào v2 bắt được mà v1 bỏ sót.
- 1133 hộp (16,6%) bị cả hai bản bỏ sót. Phần này kéo recall của **cả hai** bản xuống, nên không giải thích được mức giảm v1 → v2.
- Nhãn không đổi giữa hai bản. Vì vậy kết luận "nguyên nhân giảm recall là nhãn" của đội mô hình cần thêm bằng chứng: 245 hộp v2 mất vẫn khớp được với v1 trên cùng nhãn. Phân loại episode ở T4 sẽ kiểm tra từng trường hợp.

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0,3 (theo `model_report.json`).
- Cách khớp: tham lam theo IoU giảm dần trong từng frame, mỗi hộp khớp tối đa một lần.
- Có xét class không: không (class-agnostic).
- Cách gộp sequence: cộng tử số và mẫu số của 5 sequence rồi mới chia.
- Mọi số đều khớp số công bố, không có chênh lệch cần giải thích. Các phép thử độ nhạy, mỗi lần đổi đúng một yếu tố:

| Phép thử | Recall v1 | Recall v2 | Δ recall | IDSW v1 → v2 | Frag v1 → v2 |
| --- | --- | --- | --- | --- | --- |
| IoU 0,3 (công bố) | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 | 49 → 94 | 207 → 225 |
| IoU 0,1 | 83,7% (5704/6816) | 80,1% (5459/6816) | −3,6 | 51 → 96 | 204 → 222 |
| IoU 0,5 | 82,1% (5598/6816) | 78,6% (5359/6816) | −3,5 | 48 → 92 | 221 → 233 |
| IoU 0,7 | 70,3% (4792/6816) | 66,2% (4509/6816) | −4,1 | 47 → 87 | 345 → 329 |
| IoU 0,3 + `--consecutive-idsw` | 83,4% | 79,8% | −3,6 | 27 → 51 | 207 → 225 |

- Mức giảm recall ổn định khoảng 3,5–4,1 điểm ở mọi ngưỡng, nên kết luận "v2 giảm recall" **không nhạy** với ngưỡng IoU.
- Khi chỉ đếm ID switch giữa hai frame liền kề, IDSW giảm còn 27 → 51. Như vậy 22 (v1) và 43 (v2) lần đổi ID xảy ra sau một quãng không khớp, ví dụ qua khoảng đứt dữ liệu hoặc sau khi vật bị che. Đáng chú ý là sequence_04: v1 có 10 IDSW nhưng chỉ 1 lần ở frame liền kề, v2 có 20 nhưng chỉ 7. Đây là ứng viên PRC hoặc nối track qua khoảng đứt (frame 4, 7), cần xem ở T4.
- sequence_03 có precision thấp ở cả hai bản (86,4% và 85,1%, khoảng 137–144 FP), và recall thấp nhất (75,2% và 71,4%). FP nhiều ở cả hai bản có thể là dấu hiệu nhãn thiếu (LBL). Cần kiểm các episode `fp` dài của sequence_03 ở T4.
- Đội mô hình nói v2 "ổn định hơn ở xe lớn". Nhận định này cần kiểm bằng lát theo class ở `slices.md`.

## Recall có trọng số theo class (dùng cho `group_report.md`)

Trọng số chính (A): 2 cho class 4 (xe hai bánh) và class 5 (người đi bộ), 1 cho class 1–3. Lý do: đây là người tham gia giao thông dễ bị tổn thương, bỏ sót họ gây hậu quả nặng hơn. v1 và v2 dùng cùng bộ trọng số và cùng cách khớp (BEV IoU ≥ 0,3, tham lam, không xét class).

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số | Recall thường |
| --- | --- | --- | --- | --- |
| v1 | 7231 | 8658 | 83,5% | 83,4% (5683/6816) |
| v2 | 6762 | 8658 | 78,1% | 79,8% (5438/6816) |
| Δ v1 → v2 | | | −5,4 điểm | −3,6 điểm |

- Tử số v2 = (3787 + 202 + 125) × 1 + (1093 + 231) × 2 = 6762. Mẫu số = (4597 + 222 + 155) × 1 + (1320 + 522) × 2 = 8658.
- Mức giảm tăng từ 3,6 lên 5,4 điểm khi tính nặng hơn cho class 4–5, vì 210/245 hộp v2 mất là class 5. Recall thường che bớt mức nghiêm trọng của v2.
- Kiểm độ nhạy (B: 3 cho class 5, 2 cho class 4, 1 cho class 1–3): v1 83,6% (7672/9180), v2 76,2% (6993/9180), Δ −7,4 điểm. Kết luận không đổi chiều.
- IDSW báo riêng: v1 49 → v2 94 (+45); chỉ đếm frame liền kề: 27 → 51. Theo class nhãn: class 1 39 → 66, class 2 8 → 10, class 3 0 → 0, class 4 2 → 11, class 5 0 → 7.
