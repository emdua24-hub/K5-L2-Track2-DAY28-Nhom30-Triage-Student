# Cắt lát — Nhóm 30

Mỗi ô recall ghi tỉ lệ và tử số / mẫu số. Lát có mẫu số dưới 30 được đánh dấu "ít mẫu". v1 và v2 dùng **cùng tập hộp nhãn** (6816 hộp) và cùng giao thức khớp (BEV IoU ≥ 0,3, tham lam, không xét class). Một hộp được tính vào tử số khi `lab_match >= 0`.

- **"v2 mất"** = số hộp nhãn khớp ở v1 nhưng không khớp ở v2. Tổng là 245, đúng bằng toàn bộ mức giảm 3,6 điểm, vì không có hộp nào chỉ v2 khớp.
- **"Cả hai sót"** = hộp mà cả v1 lẫn v2 đều bỏ sót. Phần này không giải thích được mức giảm v1 → v2.
- **Class:** đề không cho tên class. Nhóm suy từ kích thước trung vị (l × w × h) của hộp nhãn: class 1 khoảng 4,4 × 1,8 × 1,6 m (ô tô); class 2 khoảng 6,0 × 2,4 × 2,4 m (xe tải nhỏ / van); class 3 khoảng 12 × 2,9 × 3,2 m (xe buýt / xe tải lớn); class 4 khoảng 2,3 × 0,8 × 1,4 m (xe hai bánh); class 5 khoảng 0,8 × 0,8 × 1,7 m (người đi bộ). Cách gọi tên này là suy luận, cần đối chiếu với hướng dẫn cuboid Ngày 24.

## Bảng lát chính

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Δ điểm | v2 mất | Cả hai sót | Nhận xét |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tất cả | mọi hộp nhãn | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 | 245 | 1133 | |
| Khoảng cách 0–10 m | khoảng cách BEV từ tâm hộp nhãn tới xe ego, `hypot(x, y)` | 92,3% (492/533) | 91,2% (486/533) | −1,1 | 6 | 41 | |
| Khoảng cách 10–20 m | như trên | 89,2% (1044/1171) | 80,8% (946/1171) | **−8,4** | 98 | 127 | Giảm mạnh nhất theo khoảng cách |
| Khoảng cách 20–30 m | như trên | 84,8% (1077/1270) | 79,1% (1004/1270) | −5,7 | 73 | 193 | |
| Khoảng cách 30–50 m | như trên | 83,2% (1985/2386) | 80,4% (1919/2386) | −2,8 | 66 | 401 | |
| Khoảng cách ≥ 50 m | như trên | 74,5% (1085/1456) | 74,4% (1083/1456) | −0,1 | 2 | 371 | Thấp ở cả hai bản, không do v2 |
| Class 1 (ô tô) | `cls` của hộp nhãn | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 | 21 | 789 | |
| Class 2 (xe tải nhỏ) | như trên | 91,0% (202/222) | 91,0% (202/222) | 0,0 | 0 | 20 | Không đổi |
| Class 3 (xe lớn) | như trên | 80,6% (125/155) | 80,6% (125/155) | 0,0 | 0 | 30 | Không đổi |
| Class 4 (xe hai bánh) | như trên | 83,9% (1107/1320) | 82,8% (1093/1320) | −1,1 | 14 | 213 | |
| **Class 5 (người đi bộ)** | như trên | 84,5% (441/522) | **44,3% (231/522)** | **−40,2** | **210** | 81 | **210/245 = 86% số hộp v2 mất** |
| < 8 điểm LiDAR trong hộp | `n_points` của dòng `src=label` trong `support.csv` | 8,2% (73/888) | 8,0% (71/888) | −0,2 | 2 | 815 | Thấp ở cả hai bản, không do v2 |
| trong đó 0 điểm | `n_points = 0` | 7,1% (46/649) | 6,9% (45/649) | −0,2 | 1 | 603 | 649 hộp nhãn không có điểm nào |
| 8–29 điểm | như trên | 92,8% (1637/1764) | 89,3% (1576/1764) | −3,5 | 61 | 127 | |
| ≥ 30 điểm | như trên | 95,4% (3973/4164) | 91,0% (3791/4164) | −4,4 | 182 | 191 | v2 mất cả vật có nhiều điểm |
| Vật dễ thấy | ≥ 30 điểm và < 20 m | 97,4% (1510/1550) | 91,2% (1413/1550) | −6,3 | 97 | 40 | |
| Đầu sequence | frame 0–19 | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 | 117 | 331 | |
| Giữa sequence | frame 20–39 | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 | 86 | 366 | |
| Cuối sequence | frame 40–59 | 76,9% (1448/1884) | 74,6% (1406/1884) | −2,2 | 42 | 436 | Recall thấp nhất, chủ yếu do cả hai sót |
| Gần khoảng đứt | seq 02–05; khoảng đứt ở frame g (ego null) thì gần là frame g−2 … g+1 | 89,9% (968/1077) | 85,7% (923/1077) | −4,2 | 45 | 109 | Xem phần kiểm PRC: do class 5 |
| Xa khoảng đứt | seq 02–05, các frame còn lại | 80,5% (3284/4077) | 77,6% (3165/4077) | −2,9 | 119 | 793 | |

## Lát chéo làm thay đổi kết luận

**Class 5 × khoảng cách.** Toàn bộ mức giảm của người đi bộ nằm trong 40 m:

| Lát | Recall v1 | Recall v2 | Δ điểm | v2 mất |
| --- | --- | --- | --- | --- |
| Class 5, 0–20 m | 91,7% (121/132) | 26,5% (35/132) | −65,2 | 86 |
| Class 5, 20–40 m | 89,7% (217/242) | 38,4% (93/242) | −51,2 | 124 |
| Class 5, ≥ 40 m | 69,6% (103/148) | 69,6% (103/148) | 0,0 | 0 |
| Class 1, 0–20 m | 90,0% (1096/1218) | 89,0% (1084/1218) | −1,0 | 12 |
| Class 4, 0–20 m | 88,5% (254/287) | 86,4% (248/287) | −2,1 | 6 |

**Khoảng đứt khi tách class 5** (seq 02–05):

| Lát | Recall v1 | Recall v2 | v2 mất |
| --- | --- | --- | --- |
| Gần khoảng đứt, không class 5 | 90,8% (884/974) | 90,8% (884/974) | 0 |
| Xa khoảng đứt, không class 5 | 80,3% (3059/3809) | 79,6% (3032/3809) | 27 |
| Gần khoảng đứt, class 5 | 81,6% (84/103) | 37,9% (39/103) | 45 |
| Xa khoảng đứt, class 5 | 84,0% (225/268) | 49,6% (133/268) | 92 |

Lát "gần khoảng đứt" giảm 4,2 điểm, nhưng khi bỏ class 5 thì v1 và v2 bằng nhau (884/974). Như vậy khoảng đứt **không** giải thích mức giảm recall. Lát này chỉ trông như giảm vì có người đi bộ trong đó.

**Theo sequence**, class 5 v2 mất: seq01 73/151, seq02 51/108, seq03 36/94, seq04 31/73, seq05 19/96. Cả 5 sequence đều có, không dồn vào một sequence.

**Nhận định "v2 ổn định hơn ở xe lớn"** của đội mô hình. Số theo class, IDSW và Frag đếm theo class đa số của track nhãn:

| Class | Số track | Recall v1 → v2 | IDSW v1 → v2 | Frag v1 → v2 |
| --- | --- | --- | --- | --- |
| 1 | 1004 | 82,8% → 82,4% | 39 → 66 | 144 → 150 |
| 2 | 58 | 91,0% → 91,0% | 8 → 10 | 6 → 6 |
| 3 | 30 | 80,6% → 80,6% | 0 → 0 | 4 → 4 |
| 4 | 481 | 83,9% → 82,8% | 2 → 11 | 33 → 37 |
| 5 | 190 | 84,5% → 44,3% | 0 → 7 | 20 → 28 |

Với xe lớn (class 2–3), v2 **không tốt hơn**: recall giữ nguyên, IDSW tăng 8 → 10. Số liệu không ủng hộ nhận định này. Phần IDSW tăng thêm (+45) chủ yếu nằm ở class 1 (+27) và class 4 (+9).

## Phân tích theo thời gian

Mỗi ô là số hộp nhãn bị v2 bỏ sót / số hộp v2 mất so với v1, theo khối 10 frame:

| Sequence | 0–9 | 10–19 | 20–29 | 30–39 | 40–49 | 50–59 | Khoảng đứt (frame) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 39 / 15 | 25 / 8 | 47 / 28 | 19 / 3 | **102** / 15 | 80 / 12 | không có |
| sequence_02 | 39 / 10 | 45 / 23 | 25 / 10 | 13 / 4 | 20 / 9 | 6 / 0 | 28, 49, 52 |
| sequence_03 | 15 / 5 | 44 / 22 | **112** / 9 | 27 / 6 | **102** / 0 | 30 / 2 | 5, 21 |
| sequence_04 | 45 / 22 | **117** / 0 | **133** / 12 | 25 / 2 | 14 / 0 | 17 / 3 | 4, 7 |
| sequence_05 | 39 / 5 | 40 / 7 | 35 / 12 | 16 / 0 | **92** / 0 | 15 / 1 | 3, 20, 26, 29, 36 |

Có hai kiểu lỗi theo thời gian khác nhau:

1. **Hộp v2 mất (cột phải mỗi ô) rải đều** trên các khối và sequence. Không có đoạn nào dồn nhiều hộp mất. Frame có nhiều hộp mất nhất chỉ có 8 hộp (sequence_01, frame 2). Đây là hình dạng của lỗi mô hình theo class, không phải lỗi quy trình.
2. **Đợt bỏ sót lớn mà v2 gần như không mất hộp nào** (các ô in đậm), tức cả hai bản cùng sót. Trong các đợt này, phần lớn hộp bị sót có **0 điểm LiDAR**:
   - sequence_03 frame 22–26, ngay sau khoảng đứt ở frame 21: mỗi frame sót 5–33 hộp, trong đó 4–21 hộp có 0 điểm. Số hộp nhãn mỗi frame cũng giảm từ 53 xuống 5–6. Nhiều track cùng lỗi ngay sau khoảng đứt là hình dạng PRC, hoặc nhãn lệch frame so với dữ liệu.
   - sequence_03 frame 40–49: 106/165 hộp nhãn có 0 điểm. Gần như mọi hộp bị sót đều có 0 điểm.
   - sequence_04 frame 10–24: 221/674 hộp nhãn có 0 điểm, mỗi frame sót 8–31 hộp. Từ frame 25 trở đi chỉ còn sót 1–5 hộp mỗi frame.
   - sequence_05 frame 42–47: mỗi frame sót 9–22 hộp, phần lớn có 0 điểm.
   - sequence_01 frame 40–54: mỗi frame sót 7–16 hộp, 4–7 hộp trong đó có 0 điểm.

   Tổng cộng có 649 hộp nhãn không có điểm LiDAR nào: seq01 91, seq02 1, seq03 211, seq04 232, seq05 114. Hai giả thuyết cạnh tranh là **LBL** (nhãn thừa hoặc lệch vị trí) và **SNS** (mất điểm theo vùng). Phép đo phân biệt ở T4: trong cùng frame, các hộp khác ở cùng vùng góc hoặc khoảng cách có điểm không? Nếu có thì nghiêng LBL. Nếu cả cung góc đều mất điểm thì nghiêng SNS. Riêng sequence_03 frame 22–26 cần kiểm thêm PRC (lệch frame sau khoảng đứt).

**Kiểm giả thuyết PRC** (seq 02–05, trung bình mỗi frame): gần khoảng đứt v2 sót 154/1077 hộp trong 45 frame = 3,4 hộp/frame; xa khoảng đứt sót 912/4077 hộp trong 195 frame = 4,7 hộp/frame. Lỗi **không** dồn quanh khoảng đứt trên toàn bộ dữ liệu. Ngoại lệ cục bộ là sequence_03 sau frame 21 (xem trên).

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

**Class 5 (người đi bộ) trong vòng 40 m**: 0–20 m giảm từ 91,7% (121/132) xuống 26,5% (35/132); 20–40 m giảm từ 89,7% (217/242) xuống 38,4% (93/242). Class 5 chiếm 210/245 hộp v2 mất (86%), trong khi chỉ chiếm 522/6816 hộp nhãn (7,7%). Các hộp này có nhiều điểm LiDAR và ở gần, và v1 bắt được trên **cùng nhãn**. Vì vậy đây là lỗi **mô hình** (MDL: bỏ sót theo class), không phải lỗi nhãn.

Bỏ class 5 ra, v2 chỉ mất 35 hộp (0,6% của 6294 hộp còn lại; 26 hộp trong số đó có ≥ 30 điểm). Mức giảm 8,4 điểm ở dải 10–20 m và 6,3 điểm ở lát "vật dễ thấy" cũng chủ yếu do class 5.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- **< 8 điểm LiDAR**: 8,2% (73/888) ở v1 và 8,0% (71/888) ở v2. Trong đó 649 hộp có 0 điểm, và 603 hộp bị cả hai bản bỏ sót. Đây là ứng viên LBL hoặc SNS, xem phần thời gian.
- **≥ 50 m**: 74,5% (1085/1456) ở v1 và 74,4% (1083/1456) ở v2. Vật xa, ứng viên SNS.
- **Cuối sequence (frame 40–59)**: 76,9% và 74,6%, chủ yếu do các đợt hộp 0 điểm ở seq01, seq03 và seq05.
- Tổng 1133 hộp (16,6%) bị cả hai bản bỏ sót. Các hộp này kéo recall tuyệt đối của cả hai bản xuống, nhưng không góp vào mức giảm 3,6 điểm.

**Kết luận cho báo cáo:** mức giảm recall v1 → v2 là lỗi mô hình tập trung ở người đi bộ trong 40 m. Lỗi nhãn, cảm biến và quy trình (hộp 0 điểm, sequence_03 sau khoảng đứt) có thật và cần sửa, nhưng chúng ảnh hưởng **cả hai bản**, nên không phải nguyên nhân của mức giảm. Kết luận "nguyên nhân là nhãn" của đội mô hình không được số liệu ủng hộ.
