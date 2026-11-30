# Báo cáo Day 16 · Buổi 1 Track 4 (1 trang)

**Mã số:** 2A202603903  
**Seed (in từ set_student):**  2091651373

<!-- Cách dùng: các dòng <!-- 📓 ... --> là chú thích mục này lấy số / bằng chứng từ ô nào trong starter.ipynb.
     Điền xong thì xoá chú thích để báo cáo gọn 1 trang. -->

## 0. Kết quả
<!-- 📓 starter.ipynb › "Đóng gói và nộp": ô `rFinal = L.run(BEST, "final", seed_offset=0)` + `L.save_submission(rFinal)`.
     Accuracy val lấy từ `L.viz.diagnose(rFinal)`; số lần chạy = đếm dòng trong runs.csv (không tính 3 run "seed+k", vì đã tắt log). -->
Accuracy val của bản nộp __,__% · Số lần chạy trong `runs.csv` __  
Cấu hình nộp là thí nghiệm: __ (xem mục 3)

## 1. Vì sao bản khởi điểm (thí nghiệm A) học kém?
<!-- 📓 starter.ipynb › "Chặng 0" (nhận xét về A, đường cong train/val) + "Chặng 1 · Khám bệnh":
     - Loss bước 0, overfit một batch (A và bản normalize), feature_stats → ô `L.check_step0 / overfit_one_batch / feature_stats`
     - Lập luận → bốn ô "Trả lời 1–4" ngay dưới đó (chép ý chính, không cần chép nguyên văn)
     - So sánh trước/sau → thí nghiệm B (`rB`, `L.viz.diagnose(rB)`) -->
- **Loss bước 0** = 3.77 so với ln 43 = 3.76 → khớp → loại trừ: lỗi về nhãn, số lớp và hàm loss
- **Overfit 16 ảnh (cấu hình A)**: loss 3.75 → 1.51 sau 200 bước; **có chuẩn hoá**: loss 3.83 → 0.01
  → nguyên nhân nằm ở: Thang đo đầu vào bị lệch
- **Thống kê đặc trưng**: mean mỗi cột 0.019…0.318, std mỗi cột 0.047…0.205 → điều đáng nghi: mean và std chưa đưa về 1 thang đo chuẩn
- **Trước/sau (B so với A)**: val 45.0% → 88.5% (tăng 44.5 điểm) → kết luận: Dữ liệu cần phải được chuẩn hóa trước khi mang vào train.
- **Điều hai phép kiểm đã loại trừ**: lỗi về nhãn, số lớp và hàm loss.

## 2. Bảng thí nghiệm (mỗi lần chỉ đổi một thứ)
<!-- 📓 Mỗi dòng ứng với một ô thí nghiệm trong starter.ipynb:
     A → "Chặng 0" · B → ô "Thí nghiệm B" (Chặng 1) · C–H → "Chặng 2" · M (+ sigmoid/tanh) → "Chặng 2b" ·
     I–L, X → "Chặng 3" (X là ô "khu thử nghiệm tự do").
     Cột "Dự đoán val" = số `GUESS` bạn đã đưa vào `L.predict(GUESS, ...)` trước khi chạy;
     "Kết quả val" = `rX.val_acc` / dòng cuối `L.viz.diagnose(rX)`, hoặc cột val_acc trong runs.csv;
     "Hiện tượng" = kết luận chữ của `L.viz.diagnose`; "Vì sao" = lời giải thích của bạn.
     Thêm/bớt dòng cho khớp số lần bạn thật sự đã chạy (nhân bản ô thì nhân bản dòng). -->
| Mã | Lượt tham chiếu | Tham số thay đổi | Dự đoán val (%) | Kết quả val (%) | Hiện tượng (underfit / overfit / phân kỳ / ổn) | Vì sao |
|---|---|---|---|---|---|---|
| A | Khởi điểm |  | 85 | 45.0  | underfit (train − val = 6.4 điểm; gradient ổn, lớp đầu/cuối = 0.84) | Đầu vào chưa chuẩn hoá (mean ≠ 0, std khác nhau giữa các cột) nên mạng học rất chậm: loss chỉ giảm từ 3.76 -> 1.51|
| B | A | normalize: False → True | 85 | 88.5 (train 97.7) | ổn (train − val = 9.2 điểm; gradient ổn, lớp đầu/cuối = 1.55) | Chuẩn hoá đưa các cột về cùng thang (mean 0, std 1, tính trên train) nên loss giảm nhanh (3.83 -> 0.01 sau 200 bước), train tăng 51.4 → 97.7 và val tăng 45.0 → 88.5 (+43.5 điểm). |
| C0 | B | momentum: 0.0 → 0.5 | 85 | 90.5 (train 99.1) | ổn (train − val = 8.6 điểm; val_loss 1.46 → 0.34) | Momentum cộng dồn hướng cập nhật của các bước trước nên đi nhanh hơn B: val tăng 88.5 → 90.5 (+2.0 điểm) với cùng lr 0.01 và 10 epoch. Khoảng cách train–val vẫn ở mức vừa phải |
| C1 | B | momentum: 0.0 → 0.9 | 90 | 91.3 (train 100.0) | overfit (train − val = 8.7 điểm;  | Momentum lớn hơn đẩy mạng hội tụ nhanh nhất: epoch 1 đã đạt val 88.4 (C0 chỉ 63.2). Mạng học thuộc tập train rất nhanh nên val không tăng thêm|
| C2 | B | momentum: 0.0 → 1.5 | 95 | 2.3 (train 2.3) | phân kỳ (diverged = 1; val = train = 2.3% ≈ 1/43, tức đoán ngẫu nhiên) | Momentum ≥ 1 làm vận tốc cập nhật không còn bị giảm dần mà tích luỹ ngày càng lớn nên loss bùng nổ, trọng số hỏng. Dự đoán 95% lệch 92.7 điểm, đây là lượt đoán sai nhiều nhất của nhóm C |
| D0 | C0 | lr: 0.01 → 0.5 | 85 | 83.6 (train 96.1) | overfit(train − val = 12.5 điểm) | lr quá lớn nên mỗi bước nhảy qua đáy, val_loss tăng dần dù train acc vẫn cao. |
| D1 | C0 | lr: 0.01 → 0.05 | 90 | 91.0 (train 100.0) | ổn (train − val = 9.0 điểm) | lr gấp 5 lần giúp hội tụ nhanh hơn C0 (val 90.5 → 91.0). Train chạm 100% sớm nên val không tăng thêm. |
| D2 | C0 | lr: 0.01 → 0.005 | 92.5 | 88.4 (train 97.6) | ổn (train − val = 9.2 điểm) | lr nhỏ nên 10 epoch chưa đủ để hội tụ, kết quả gần như bản B (88.5). Đoán 92.5 cao hơn thực tế 4.1 điểm. |
| E0 | C0 | optimizer: sgd → adam | 90 | 87.5 (train 99.6) | không ổn định (train − val = 12.1 điểm; val_loss 1.60 ở epoch 1 rồi tăng lên 9.30) | Adam với lr 0.01 (chọn cho SGD) là quá lớn nên val_loss bùng lên dù accuracy vẫn ~87%. Mạng đoán tự tin nhưng sai nên loss rất cao. |
| E1 | C0 | optimizer: sgd → adamw | 90 | 87.5 (train 99.6) | không ổn định (giống E0) | Kết quả giống hệt E0 từng chữ số vì weight_decay = 0 nên AdamW chính là Adam. Cần đặt weight_decay > 0 thì hai optimizer mới khác nhau. |
| E2 | C0 | optimizer: sgd → rmsprop | 90 | 86.9 (train 99.5) | không ổn định (train − val = 12.6 điểm; val_loss 9.5 → 33.3) | RMSProp với lr 0.01 còn kém ổn định hơn Adam. Cần lr nhỏ hơn thì mới so sánh công bằng. |
| F0 | C0 | batch_size: 128 → 16 | 85 | 91.1 (train 100.0) | overfit nhẹ (train − val = 8.9 điểm; val_loss thấp nhất 0.295 ở epoch 4 rồi nhích lên 0.303) | Batch nhỏ cho nhiều bước cập nhật hơn trong mỗi epoch (~1 400 so với ~178) nên học nhanh hơn C0 (90.5 → 91.1). Đổi lại mỗi lượt chạy lâu gấp 4 lần (8.4 s so với 2 s). |
| F1 | C0 | batch_size: 128 → 128 (không đổi) | 90 | 90.5 (train 99.1) | ổn (giống C0) | Giá trị batch_size trùng với C0 nên đây là lượt lặp lại, kết quả giống hệt C0, cho thấy cùng seed thì tái lập được. Có thể thay bằng giá trị khác như 64 hoặc 256 để có thông tin mới. |
| F2 | C0 | batch_size: 128 → 1024 | 90 | 69.1 (train 79.9) | underfit (train − val = 10.7 điểm; val_loss còn 1.22 ở epoch 10) | Batch lớn chỉ có ~22 bước mỗi epoch, nên sau 10 epoch mạng cập nhật quá ít và chưa hội tụ. Đoán 90 lệch 20.9 điểm. |
| F-lr0 | F0 | lr: 0.01 → 0.1 (batch 16) | 85 | 66.5 (train 78.1) | phân kỳ (val_loss 285 → 1.3×10²⁹) | Batch nhỏ có gradient nhiễu hơn nên lr 0.1 là quá lớn, loss bùng nổ dù cờ `diverged` chưa bật. Với batch 16 nên thử lr nhỏ hơn 0.01 thay vì tăng. |
| F-lr1 | F1 | lr: 0.01 → 0.01 (không đổi) | 90 | 90.5 (train 99.1) | ổn (giống C0, F1) | lr không đổi nên đây cũng là lượt lặp lại của C0. Cần đổi lr (ví dụ 0.02 hoặc 0.05) để tìm lr phù hợp cho batch 128. |
| F-lr2 | F2 | lr: 0.01 → 0.001 (batch 1024) | 90 | 29.4 (train 36.3) | underfit nặng (val_loss 3.76 → 3.23, còn gần mức 3.76 = ln 43) | Batch 1024 đã ít bước, giảm lr xuống 0.001 làm mạng gần như không học. |
| G0 | C0 | hidden: (128,) → (64,) | 80 | 90.8 (train 99.2) | ổn (train − val = 8.5 điểm) | Mạng chỉ 64 nơ-ron vẫn đạt 90.8 (hơn C0 là 90.5), cho thấy dung lượng 128 chưa phải là nút thắt. Đoán 80 thấp hơn thực tế 10.8 điểm. |
| G1 | C0 | hidden: (128,) → (512, 256) | 80 | 91.3 (train 99.0) | ổn (train − val = 7.7 điểm, nhỏ nhất nhóm G) | Mạng rộng và sâu hơn cho val cao nhất nhóm G (91.3) với khoảng cách train–val nhỏ nhất. Mất ~5 s thay vì ~2 s. |
| G2 | C0 | hidden: (128,) → (1024, 512, 256) | 80 | 88.9 (train 98.5) | overfit/khó tối ưu (train − val = 9.6 điểm; val_loss 3.02 → 0.39) | Mạng quá lớn cần nhiều epoch hơn nên sau 10 epoch val thấp hơn C0 (88.9 so với 90.5). Mất 11.5 s, tức lớn gấp 5 lần mà không tốt hơn. |
| H0 | G0 | epochs: 10 → 64 (hidden 64) | 85 | 91.5 (train 100.0) | overfit nhẹ (train − val = 8.5 điểm; val_loss thấp nhất 0.292 ở epoch 37/64) | Thêm epoch chỉ tăng val từ 90.8 lên 91.5 (+0.7 điểm) |
| H1 | G1 | epochs: 10 → 125 (hidden 512,256) | 90 | 92.0 (train 100.0) | overfit (train − val = 8.0 điểm; val_loss thấp nhất 0.285 ở epoch 20/125 rồi tăng lên 0.312) | Val cao nhất toàn bộ các lượt (92.0) nhưng chạy mất 61 s, nên dùng dropout hoặc weight decay thay vì chỉ thêm epoch. |
| H2 | G2 | epochs: 10 → 500 (hidden 1024,512,256) | 95 | 89.8 (train 100.0) | overfit nặng (train − val = 10.2 điểm; val_loss thấp nhất 0.364 ở epoch 20/500 rồi tăng lên 0.512) | 500 epoch mất 559 s (~9 phút) mà val chỉ 89.8, thấp hơn H1. Đoán 95 lệch 5.2 điểm, đây là ví dụ cho thấy thêm epoch không bù được một mạng quá lớn. |
| M-relu | C1 | hidden: (128,) → (256,)×6 (activation giữ relu) | | | | |
| M-sigmoid | M-relu | activation: relu → sigmoid | | | | |
| M-tanh | M-relu | activation: relu → tanh | | | | |
| I0 | C1 | dropout: 0.0 → 0.2 | 85 | | | |
| I1 | C1 | dropout: 0.0 → __ | | | | |
| I2 | C1 | dropout: 0.0 → __ | | | | |
| J0 | C1 | weight_decay: 0.0 → __ | | | | |
| J1 | C1 | weight_decay: 0.0 → __ | | | | |
| J2 | C1 | weight_decay: 0.0 → __ | | | | |
| K0 | C1 | scheduler: None → __ | | | | |
| K1 | C1 | scheduler: None → __ | | | | |
| K2 | C1 | scheduler: None → __ | | | | |
| L0 | C1 | input_noise: 0.0 → __ | | | | |
| L1 | C1 | input_noise: 0.0 → __ | | | | |
| L2 | C1 | input_noise: 0.0 → __ | | | | |
| X | __ | __: __ → __ | | | | |

<!-- Cho riêng M: điền thêm dưới bảng 1–2 dòng theo "Trả lời M" trong starter.ipynb:
     tỉ số gradient lớp đầu / lớp cuối (sigmoid) = __ ; val sigmoid sâu = __% so với mức "luôn đoán lớp đông nhất" 5,4%. -->

### 2b. Ba hình đã chọn để trình chiếu
<!-- 📓 starter.ipynb › "Trình chiếu: chọn 3 hình cho 3 hiện tượng".
     Hình lấy từ `L.viz.report(r)` / `L.viz.compare(tags=[...])` / `L.viz.gradients(rM)`.
     Mỗi hình đúng 3 ý: tôi thấy gì · vì sao · đổi gì để sửa. -->
1. **Underfit / hiện tượng:** hình từ lần chạy __ — tôi thấy __; vì __; đổi __ để sửa.
2. **Overfit / hiện tượng:** hình từ lần chạy __ — tôi thấy __; vì __; đổi __ để sửa.
3. **Phân kỳ / hiện tượng khác:** hình từ lần chạy C2 — tôi thấy giá trị lệch xa nhất so với dự đoán; vì momentum >= 1 dẫn đến vận tốc bị tích tụ, khiến cho loss bùng nổ; đổi momentum trong khoảng [0; 1) để sửa.

## 3. Cấu hình cuối
<!-- 📓 starter.ipynb › "Đóng gói và nộp": biến `BEST` (in `print(rFinal.config)` để lấy từng khoá).
     "3 tốt nhất / 3 tệ nhất": sắp theo val_acc trong runs.csv hoặc nhìn `L.viz.compare(title="Chặng 2")`.
     Có thể thêm 1–2 câu từ ô "Accuracy chưa nói hết" (macro-F1, lớp yếu nhất, cặp bị nhầm trong `L.viz.confusions`). -->
| Thành phần | Giá trị | Lý do chọn (dựa vào thí nghiệm nào) |
|---|---|---|
| normalize | | |
| hidden | | |
| activation | | |
| optimizer | | |
| lr / scheduler | | |
| momentum | | |
| batch_size | | |
| epochs | | |
| dropout / weight_decay | | |
| khác (input_noise, label_smoothing…) | | |

**3 lần chạy tốt nhất (val):** __ (__%), __ (__%), __ (__%)  
**3 lần chạy tệ nhất (val):** __ (__%), __ (__%), __ (__%)  
**Lớp yếu nhất:** __, hay bị nhầm sang __; macro-F1 = __%; nguyên nhân (ít dữ liệu / hai biển giống nhau / ảnh xấu): __

## 4. Điều tôi KHÔNG chắc
<!-- 📓 starter.ipynb › "Xổ số seed: cùng cấu hình, khác seed thì sao?" (3 seed → khoảng dao động `lo → hi`);
     và nhận xét về val (val chỉ là một tập, điểm chấm thật nằm trên test). -->
- **Nhiễu theo seed:** cùng cấu hình __ cho val từ __% đến __% (chênh __ điểm) → những chênh lệch nhỏ hơn __ điểm trong bảng mục 2 chưa chắc là thật.
- **Giới hạn của val:** __
- **Điều chưa thử:** __

## 5. Nếu có thêm 30 phút, tôi sẽ thử gì và dự đoán kết quả
<!-- 📓 starter.ipynb › "🔮 Bạn đoán giỏi đến đâu?" cho biết bạn hay đoán cao hay thấp (sai lệch trung bình, thí nghiệm bất ngờ nhất);
     dùng nó để căn dự đoán ở đây. Thử ở "Khu thử nghiệm tự do" (ô X). -->
- **Thử:** đổi một thứ duy nhất: __ (từ __ sang __), giữ nguyên __
- **Dự đoán val:** __% (vì __)
- **Tôi sẽ biết dự đoán sai nếu:** __
