# Báo cáo Day 16 · Buổi 1 Track 4 (1 trang)

**Mã số:** 2A202603903  
**Seed (in từ set_student):**  2091651373


## 0. Kết quả
Accuracy val của bản nộp 92.22% · Số lần chạy trong `runs.csv` 156  
Cấu hình nộp là thí nghiệm: X (xem mục 3)

## 1. Vì sao bản khởi điểm (thí nghiệm A) học kém?
- **Loss bước 0** = 3.77 so với ln 43 = 3.76 → khớp → loại trừ: lỗi về nhãn, số lớp và hàm loss
- **Overfit 16 ảnh (cấu hình A)**: loss 3.75 → 1.51 sau 200 bước; **có chuẩn hoá**: loss 3.83 → 0.01
  → nguyên nhân nằm ở: Thang đo đầu vào bị lệch giữa các cột
- **Thống kê đặc trưng**: mean mỗi cột 0.019…0.318, std mỗi cột 0.047…0.205 → điều đáng nghi: mean và std chưa đưa về 1 thang đo chuẩn
- **Trước/sau (B so với A)**: val 45.0% → 88.5% (tăng 44.5 điểm) → kết luận: Dữ liệu cần phải được chuẩn hóa trước khi mang vào train.
- **Điều hai phép kiểm đã loại trừ**: lỗi về nhãn, số lớp và hàm loss.

## 2. Bảng thí nghiệm (mỗi lần chỉ đổi một thứ)
Từ D trở đi, mốc so sánh là C1 (momentum 0.9) và mọi lượt chạy dùng `seed_offset = 0`.

| Mã | Lượt tham chiếu | Tham số thay đổi | Dự đoán val (%) | Kết quả val (%) | Hiện tượng (underfit / overfit / phân kỳ / ổn) | Vì sao |
|---|---|---|---|---|---|---|
| A | Khởi điểm | (không đổi) | 85 | 45.0 | underfit | Đầu vào chưa chuẩn hoá (mean ≠ 0, std khác nhau giữa các cột) nên mạng học rất chậm. Loss chỉ giảm từ 3.76 xuống 1.51 sau 200 bước|
| B | A | normalize: False → True | 85 | 88.5 | ổn | Chuẩn hoá đưa các cột về cùng thang (mean 0, std 1, tính trên train) nên loss giảm nhanh từ 3.83 -> 0.01 |
| C0 | B | momentum: 0.0 → 0.5 | 85 | 90.5 | ổn | Momentum cộng dồn hướng cập nhật của các bước trước nên đi nhanh hơn B với cùng lr 0.01. Val tăng 88.5 → 90.5. |
| C1 | B | momentum: 0.0 → 0.9 | 90 | 91.3  | ổn | Momentum lớn hơn hội tụ nhanh nhất (train chạm 100%) nên được chọn làm mốc cho các chặng sau. Val chỉ hơn C0 khoảng 0.9 điểm. |
| C2 | B | momentum: 0.0 → 1.5 | 95 | 2.3 | phân kỳ | Momentum ≥ 1 làm vận tốc không còn bị giảm dần mà tích luỹ mãi nên loss bùng nổ. Dự đoán 95% lệch 92.7 điểm, là lần đoán sai nhiều nhất. |
| D0 | C1 | lr: 0.01 → 0.5 | 85 | 26.8  | phân kỳ  | Bước nhảy quá lớn nên loss thành vô cực và trọng số hỏng. Cần giảm lr từ 10 lần trở lên. |
| D1 | C1 | lr: 0.01 → 0.05 | 90 | 91.9 (train 100.0) | ổn | lr lớn hơn 5 lần vẫn ổn nhờ chuẩn hoá và hơn C1 khoảng 0.6 điểm. Mức chênh này gần với nhiễu seed nên chưa chắc là thật. |
| D2 | C1 | lr: 0.01 → 0.005 | 92.5 | 91.2 (train 100.0) | ổn | lr nhỏ hơn vẫn hội tụ trong 10 epoch vì momentum 0.9 đã tăng tốc. Val gần như bằng C1 nên lr không phải nút thắt ở vùng này. |
| E0 | C1 | optimizer: sgd → adam | 90 | 87.5 (train 99.6) | overfit  | Adam với lr 0.01 (chọn cho SGD) là quá lớn nên val_loss bùng lên dù accuracy vẫn gần 87%. Mạng đoán tự tin nhưng sai nên loss rất cao. |
| E1 | C1 | optimizer: sgd → adamw | 90 | 87.5 (train 99.6) | overfit | Kết quả trùng E0 từng chữ số vì weight_decay = 0 nên AdamW chính là Adam. Cần weight_decay > 0 thì hai optimizer mới khác nhau. |
| E2 | C1 | optimizer: sgd → rmsprop | 90 | 84.9 (train 99.0) | overfit  | RMSProp với lr 0.01 kém ổn định hơn cả Adam. Cần lr nhỏ hơn thì mới so sánh công bằng với SGD. |
| F0 | C1 | batch_size: 128 → 16 | 85 | 90.4 (train 100.0) | ổn | Batch nhỏ cho nhiều bước hơn nhưng gradient nhiễu hơn nên không tốt hơn C1 (91.3). Mỗi lượt chạy lâu gấp khoảng 4 lần. |
| F1 | C1 | batch_size: 128 → 128 (không đổi) | 90 | 91.3 (train 100.0) | ổn | Đây là lượt lặp lại C1 và cho kết quả y hệt, chứng tỏ cùng seed thì tái lập được. Lần sau nên đổi sang giá trị khác (64 hoặc 256) để có thông tin mới. |
| F2 | C1 | batch_size: 128 → 1024 | 90 | 89.5 (train 98.0) | ổn | Batch lớn chỉ có khoảng 22 bước mỗi epoch nên mạng cập nhật ít hơn C1. Nhờ momentum 0.9 nên vẫn đạt 89.5. |
| F-lr0 | F0 | lr: 0.01 → 0.1 (batch 16) | 85 | 2.3 (train 2.3) | phân kỳ  | Batch nhỏ có gradient nhiễu nên lr 0.1 kết hợp momentum 0.9 là quá lớn. Với batch 16 nên thử lr nhỏ hơn 0.01 thay vì tăng. |
| F-lr1 | F1 | lr: 0.01 → 0.01 (không đổi) | 90 | 91.3 (train 100.0) | ổn | lr không đổi nên đây lại là lượt lặp lại C1. Cần đổi lr (0.02 hoặc 0.05) để tìm lr phù hợp cho batch 128. |
| F-lr2 | F2 | lr: 0.01 → 0.001 (batch 1024) | 90 | 54.0 (train 62.1) | underfit nặng (train chỉ 62.1%, chưa khớp nổi tập train) | Batch 1024 đã ít bước, giảm lr xuống 0.001 làm mỗi bước quá nhỏ nên mạng học chưa đủ trong 10 epoch.  |
| G0 | C1 | hidden: (128,) → (64,) | 80 | 91.2 (train 100.0) | ổn (train − val = 8.8 điểm) | Mạng chỉ 64 nơ-ron vẫn gần bằng C1 (91.3) nên độ rộng 128 chưa phải nút thắt. |
| G1 | C1 | hidden: (128,) → (512, 256) | 80 | 91.9 (train 100.0) | ổn (train − val = 8.1 điểm) | Mạng rộng và sâu hơn cho val cao nhất nhóm G nhưng chỉ hơn C1 khoảng 0.6 điểm. Mỗi lượt chạy lâu gấp khoảng 2.5 lần. |
| G2 | C1 | hidden: (128,) → (1024, 512, 256) | 80 | 90.0 (train 100.0) | overfit (train − val = 10.0 điểm) | Mạng quá lớn so với 22 770 ảnh nên học thuộc train mà val thấp hơn C1. Chạy lâu gấp khoảng 6 lần mà không tốt hơn. |
| H0 | G0 | epochs: 10 → 64 (hidden 64) | 85 | 91.5 (train 100.0) | overfit nhẹ (train − val = 8.6 điểm) | Train đã chạm 100% từ sớm nên thêm epoch chỉ tăng val từ 91.2 lên 91.5. |
| H1 | G1 | epochs: 10 → 125 (hidden 512, 256) | 90 | 92.2 (train 100.0) | overfit (train − val = 7.8 điểm) | Val cao nhất nhóm H nhưng chạy mất khoảng 62 s, gấp 12 lần G1 mà chỉ hơn 0.3 điểm.  |
| H2 | G2 | epochs: 10 → 500 (hidden 1024, 512, 256) | 95 | 90.4 (train 100.0) | overfit nặng (train − val = 9.6 điểm) | 500 epoch mất khoảng 586 s (gần 10 phút) mà val vẫn thấp hơn H1. Đoán 95 lệch 4.6 điểm: thêm epoch không bù được một mạng quá lớn. |
| M-relu | C1 | hidden: (128,) → (256,)×6 (activation giữ relu) | 85 | 83.7 (train 98.5) | overfit (train − val = 14.7 điểm; gradient ổn, lớp đầu/cuối = 1.28) | ReLU giữ được gradient qua 6 lớp nên mạng học được, nhưng mạng quá lớn so với dữ liệu nên overfit. Val thấp hơn C1 (91.3) 7.6 điểm. |
| M-sigmoid | M-relu | activation: relu → sigmoid | 85 | 4.7 (train 5.6) | không học được (gradient biến mất, lớp đầu/cuối = 6.28e-05) | Đạo hàm sigmoid ≤ 0.25 nên gradient bị nhân nhỏ dần qua mỗi lớp và lớp đầu gần như không được cập nhật. Val gần mức đoán lớp đông nhất (5.4%). |
| M-tanh | M-relu | activation: relu → tanh | 85 | 86.1 (train 100.0) | overfit (train − val = 13.9 điểm; gradient ổn, lớp đầu/cuối = 3.84) | Đạo hàm tanh tối đa là 1 và đầu ra cân quanh 0 nên gradient đi qua 6 lớp tốt hơn sigmoid nhiều. Val vẫn thấp hơn C1 vì mạng sâu dễ overfit. |
| I0 | C1 | dropout: 0.0 → 0.2 | 85 | 91.8 (train 100.0) | ổn (train − val = 8.2 điểm) | Dropout 0.2 tắt ngẫu nhiên một phần nơ-ron nên giảm phụ thuộc vào từng nơ-ron. Val hơn C1 khoảng 0.4 điểm. |
| I1 | C1 | dropout: 0.0 → 0.4 | 8.5 (gõ nhầm, ý định 85) | 92.2 (train 100.0) | ổn (train − val = 7.8 điểm; gradient ổn, lớp đầu/cuối = 2.22) | Dropout 0.4 cho val cao nhất và khoảng cách train–val nhỏ nhất nhóm I nên được chọn làm cấu hình nộp. Hơn C1 khoảng 0.9 điểm, cần kiểm tra thêm bằng nhiều seed. |
| I2 | C1 | dropout: 0.0 → 0.75 | 90 | 91.1 (train 99.2) | ổn, hơi underfit (train − val = 8.2 điểm) | Tắt tới 75% nơ-ron làm mạng 128 nơ-ron học khó hơn nên train tụt dưới 100%. Val thấp hơn I1 và không hơn C1. |
| J0 | C1 | weight_decay: 0.0 → 1e-4 | 80 | 91.4 (train 100.0) | ổn | Với 10 epoch thì phạt L2 1e-4 quá nhẹ nên gần như không đổi so với C1 (91.3). |
| J1 | C1 | weight_decay: 0.0 → 5e-4 | 85 | 91.4 (train 100.0) | ổn (giống J0) | Kết quả trùng J0 đến hai chữ số thập phân nên mức phạt này chưa đủ lớn để tạo khác biệt. |
| J2 | C1 | weight_decay: 0.0 → 1e-3 | 90 | 91.4 (train 100.0) | ổn (giống J0, J1) | Cả ba mức đều cho cùng val nên weight decay không phải đòn bẩy ở thiết lập này. Cần thử mức lớn hơn hoặc nhiều epoch hơn mới thấy tác dụng. |
| K0 | C1 | scheduler: None → cosine | 80 | 91.1 (train 100.0) | ổn | Lịch cosine giảm lr dần nhưng 10 epoch quá ngắn để có lợi, val thấp hơn C1 một chút (91.3). Chênh lệch nằm trong nhiễu seed. |
| K1 | C1 | scheduler: None → onecycle | 90 | 90.9 (train 100.0) | ổn | One-cycle tăng rồi giảm lr nên phần đầu có lr lớn, không có lợi với lượt chạy ngắn 10 epoch. Val thấp hơn C1 khoảng 0.4 điểm. |
| L0 | C1 | input_noise: 0.0 → 2 | 75 | 90.7 (train 99.2) | ổn, hơi underfit (train − val = 8.6 điểm) | Đặc trưng đã chuẩn hoá (std 1) nên nhiễu 2 lấn át tín hiệu và làm train không còn 100%. Val thấp hơn C1. |
| L1 | C1 | input_noise: 0.0 → 1 | 80 | 92.1 (train 100.0) | ổn (train − val = 7.9 điểm) | Nhiễu bằng 1 std hoạt động như tăng cường dữ liệu và cho val cao thứ hai nhóm này. Hơn C1 khoảng 0.8 điểm nhưng vẫn kém I1. |
| L2 | C1 | input_noise: 0.0 → 0.5 | 90 | 91.6 (train 100.0) | ổn (train − val = 8.4 điểm) | Nhiễu nhẹ hơn nên hiệu quả điều chuẩn yếu hơn L1. Val nằm giữa C1 và L1. |
| X | I1 | (lặp lại I1 làm cấu hình nộp: dropout 0.4) | 95 | 92.2 (train 100.0) | ổn  | Chạy lại I1 với `seed_offset = 0` cho kết quả y hệt, đây là bản được đóng gói. Các lượt X trước đó (lr 0.05, weight_decay 1e-3, momentum 0.85–0.975) đạt tối đa 92.1. |

Cho riêng M: tỉ số gradient lớp đầu / lớp cuối của sigmoid = 6.28e-05; val sigmoid sâu = 4.7% so với mức "luôn đoán lớp đông nhất" 5.4%.

### 2b. Ba hình đã chọn để trình chiếu
1. **Underfit:** hình từ lần chạy F-lr2 — tôi thấy train chỉ 62.1% và val 54.0%, hai đường còn đang đi lên khi hết 10 epoch; vì batch 1024 đã ít bước mà lr 0.001 làm mỗi bước quá nhỏ; đổi lr tăng lại (0.01–0.05) hoặc thêm epoch để sửa.
2. **Overfit:** hình từ lần chạy E0 — tôi thấy train 99.6% nhưng val 87.5% và val_loss tăng vọt từ 1.60 lên 9.30; vì Adam với lr 0.01 (lr chọn cho SGD) quá lớn nên mạng đoán sai một cách tự tin; đổi lr xuống 1e-3 hoặc thêm dropout, weight decay để sửa.
3. **Phân kỳ:** hình từ lần chạy C2 — tôi thấy loss bùng nổ và val ≈ 2.3% (đoán ngẫu nhiên) dù dự đoán là 95%; vì momentum ≥ 1 làm vận tốc tích luỹ không giảm; đổi momentum trong khoảng [0, 1) để sửa.

## 3. Cấu hình cuối
| Thành phần | Giá trị | Lý do chọn (dựa vào thí nghiệm nào) |
|---|---|---|
| normalize | True | B: val tăng từ 45.0 lên 88.5 nên bắt buộc. |
| hidden | (128,) | G0, G1, G2: rộng hoặc sâu hơn không tăng đáng kể (±0.6 điểm), mạng nhỏ chạy nhanh nhất. |
| activation | relu | M: sigmoid gradient biến mất (4.7%), tanh và relu đều overfit ở mạng sâu nên chọn relu đơn giản nhất. |
| optimizer | sgd | E0–E2: Adam, AdamW, RMSProp với lr 0.01 đều thấp hơn SGD (84.9–87.5 so với 91.3). |
| lr | 0.01 | D1, D2: lr 0.05 và 0.005 chênh dưới 0.7 điểm, giữ 0.01 vì ở giữa vùng ổn định. |
| scheduler | None | K0, K1: cosine và onecycle không hơn C1 trong 10 epoch. |
| momentum | 0.9 | C1: hội tụ nhanh nhất; C2 (1.5) phân kỳ nên không vượt 1. |
| batch_size | 128 | F0, F2: batch 16 và 1024 đều không hơn 128. |
| epochs | 10 | H: thêm epoch chỉ tăng ≤ 0.3 điểm mà chạy lâu gấp 6–60 lần. |
| dropout | 0.4 | I1: val cao nhất (92.2) và khoảng cách train–val nhỏ nhất nhóm I. |
| weight_decay | 0 | J0–J2: ba mức đều cho cùng val 91.4 nên không cần. |
| khác (input_noise, label_smoothing…) | 0 | L1 (noise 1) đạt 92.1, kém I1 nên không dùng; label_smoothing chưa thử. |

**3 lần chạy tốt nhất (val):** 92.22 (train 100.0%, I1/final), 92.20 (train 100.0%, H1), 92.12 (train 100.0%, X: lr 0.05, momentum 0.875, weight_decay 1e-3)  
**3 lần chạy tệ nhất (val):** 2.33 (train 2.33%, C2 và F-lr0), 4.65 (train 5.63%, M-sigmoid), 5.43 (train 5.87%, M-sigmoid với momentum 0.5)  
**Lớp yếu nhất:** lớp 40 (Roundabout mandatory) với recall 0.03, hay bị nhầm sang Speed limit 120 (11/30 ảnh val); macro-F1 = 90.32%; nguyên nhân: ít dữ liệu (210 ảnh train so với trung vị 360 ảnh mỗi lớp) và ảnh 32×32 nhỏ nên HOG khó phân biệt các biển tròn.

## 4. Điều tôi KHÔNG chắc
- **Nhiễu theo seed:** cùng cấu hình C1 cho val từ 91.01% đến 91.68% (chênh 0.67 điểm) → những chênh lệch nhỏ hơn 0.5 điểm trong bảng mục 2 chưa chắc là thật.
- **Giới hạn của val:** 92.2%, nhưng sẽ chỉnh thêm
- **Điều chưa thử:** Tăng giá trị của `weight_decay` để có cái nhìn rõ hơn để phân biệt Adam và AdamW

## 5. Nếu có thêm 30 phút, tôi sẽ thử gì và dự đoán kết quả
- **Thử:** đổi một thứ duy nhất: `momentum` (từ 1.5 sang 0.99), giữ nguyên phương án triển khai C2
- **Dự đoán val:** 92%
