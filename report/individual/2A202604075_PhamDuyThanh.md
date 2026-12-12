# Báo cáo Day 26 · Lái xe hai hệ có người giám sát · Nhánh AV

- Họ tên: **Phạm Duy Thành**
- MSSV/MSHV: **2A202604075**
- Lớp: **K5 L3 · Track 4**
- Nhánh chính: **AV**
- Repo: [K5-L3-DAY26-PhamDuyThanh-2A202604075-VLMVLA-AV](https://github.com/thanhtey1234/K5-L3-DAY26-PhamDuyThanh-2A202604075-VLMVLA-AV)
- Ngày thực hiện: **12/12/2026 (UTC+7)**.

Toàn bộ kết quả dưới đây là **mô phỏng** trên AI20K-AV-SIM: `ToyVLM` tiêm lỗi thay cho VLM thật, người lái là `Expert` script, cảm biến là danh sách vật thể có nhiễu và rớt phát hiện, giao thông chạy theo kịch bản. Độ trễ là tham số đặt sẵn. Không dùng kết quả này để khẳng định an toàn trên xe thật.

Nguồn số đo: [results.json](../../src/av/results.json), [tau.csv](../../src/av/results/tau.csv), [guard.csv](../../src/av/results/guard.csv), [stale.csv](../../src/av/results/stale.csv), [handback.csv](../../src/av/results/handback.csv), [frames.csv](../../src/av/results/frames.csv), [window.csv](../../src/av/results/window.csv), [jerk.csv](../../src/av/results/jerk.csv). Lịch sử lệnh nằm trong [runs.csv](../../src/av/results/runs.csv); không sửa tay các tệp kết quả.

## Thiết lập và cách đọc số liệu

Môi trường chạy: Windows, Python **3.14.3**, NumPy **2.5.5**, pytest **9.2.0**, CPU; không dùng GPU hay API mô hình. Mã nguồn được triển khai trong các khối TODO/bonus của [solution.py](../../src/av/av_lab/solution.py), fingerprint `88c447b6a00a`.

Seed sinh từ đúng MSSV qua `run_all.seeds_for`, giữ nguyên quy tắc của đề:

| Split | Seed |
|---|---|
| tuning | 1179599985, 359028100, 306556195, 974613615, 99499846 |
| eval | 1166104178, 1132825165, 1676634495, 2015885584, 1617448227 |

Mỗi điều kiện có 5 seed. `takeover/lần` là số takeover trung bình trên một lượt chạy; `takeover_frac` là trung bình tỷ lệ bước người lái của từng lượt, kể cả lượt thất bại. Số tới đích, va chạm và timeout là số lượt trên 5. `time_to_complete_mean` chỉ tính các lượt tới đích vì các lượt còn lại có giá trị `None`; vì vậy phải đọc cùng số timeout/va chạm. Các bảng làm tròn số để đọc, tệp kết quả giữ độ chính xác gốc. Không điều kiện nào có `invalid` hay `off_road`.

Thiết lập chung, trừ khi ghi khác: `DT=0,05 s` (20 Hz), K=5 mẫu, `FAULT_RATE=0,25`, `latency=0,5 s`, không ép takeover, `handback=replan`, không fallback, không blend. Guard mặc định gồm hợp đồng, tuổi quan sát `STALE_S=1,5 s`, kiểm làn và `TTC_MIN=3 s`. A quét τ với guard mặc định; B tắt cổng τ và tắt cổng tuổi; C/E/D/F dùng τ=0,4 cố định của đề, không thay bằng τ được A chọn.

A và B chọn cấu hình bằng `experiments.choose` trên tuning: ưu tiên tỷ lệ tới đích cao, tiếp đến tỷ lệ va chạm thấp, số takeover trung bình thấp, rồi tuple cấu hình nhỏ. Eval chỉ chạy cấu hình A/B đã chọn. C và E so sánh đầy đủ các điều kiện trên hai split; bonus dùng tuning. Không dùng eval để chọn tham số.

## 0. Dự đoán so với kết quả

Bốn dự đoán dưới đây được chép nguyên văn từ `results.json`, ghi bằng `run_all.py predict` trước khi chạy bất kỳ thí nghiệm chính thức nào, lúc 12:33:54–12:33:56 ngày 12/12/2026 (UTC+7). Chúng được giữ nguyên sau khi xem kết quả.

| TN | Dự đoán | Kết quả đo | Đúng / sai | Vì sao |
|---|---|---|---|---|
| A | Với guard mặc định, latency 0,5 s và handback replan trên seed tuning, hạ tau từ vô cùng xuống 0,2 có thể tăng takeover/lần nhưng không bảo đảm giảm va chạm; độ bất đồng tách lỗi unsure tốt hơn confident vì K mẫu confident cùng chọn sai. | Tuning: τ=∞ → 0,2 làm takeover/lần 5,60 → 7,40; va chạm cùng 0/5. AUROC unsure 0,8818, confident 0,3229. | Phù hợp trong phạm vi 5 seed tuning. | Hạ ngưỡng chặn thêm mẫu bất đồng; lỗi đồng thuận sai vẫn có u=0. |
| B | Khi tắt cổng tau, latency 0,5 s và handback replan trên seed tuning, guard làn cộng TTC có thể giảm va chạm so với none hoặc contract vì kiểm tra xe trong làn đích và tốc độ khép khoảng cách; TTC lớn hơn có thể tăng takeover/lần. | Tuning: none/contract va chạm 2/5; lane_ttc3 va chạm 0/5. TTC 3 → 4,5 s làm takeover/lần 5,60 → 6,60; nhưng TTC 1,5 → 3 s lại 6,40 → 5,60. | Đúng về va chạm; takeover không tăng đơn điệu theo TTC. | Đổi ngưỡng làm đổi quỹ đạo và thời điểm giao quyền, từ đó đổi giao thông quan sát và các đề xuất tiếp theo. |
| C | Với tau 0,4, guard làn cộng TTC 3 s và handback replan, bật cổng tuổi 1,5 s ở latency 2 s sẽ tăng takeover_frac vì đề xuất đã cũ khi vừa đến; ở latency 1 s cũng có thể từ chối kế hoạch đang chạy trước khi đề xuất kế tiếp về, còn 0,25 và 0,5 s ít khác biệt. | Eval: latency 2 s làm takeover_frac tắt/bật 20,26% → 96,48%; latency 1 s là 26,79% → 83,64%. Hai mức 0,25/0,5 s có kết quả tắt/bật trùng nhau. | Phù hợp ở cả tuning và eval; cái giá tại 1 s lớn hơn dự đoán định tính. | Tuổi của kế hoạch vẫn tăng trong khi chờ câu trả lời kế tiếp; không chỉ độ trễ lúc nhận mới quyết định. |
| E | Với tau 0,4, guard mặc định và latency 0,5 s trên seed eval, sau takeover ép 2 s lúc bận hoặc vắng, resume có thể có nhiều takeover/lần và reject sau hand-back hơn replan do dùng lại kế hoạch cũ; replan ít takeover hơn không bảo đảm ít va chạm hơn đối chứng không ép. | Eval, bận: resume/replan takeover/lần 10,20/7,80; reject 6,40/2,40. Vắng: 14,00/9,00 và 9,40/3,20. Replan bận và đối chứng đều va chạm 0/5. | Đúng về takeover/reject; không có bằng chứng replan giảm va chạm so với đối chứng. | Replan chờ đề xuất mới; đối chứng đã 0/5 va chạm, còn ép vắng vẫn gây timeout ở cả hai chế độ. |

## 1. Độ bất định và thiết kế guard (TN A, B)

### TN A · Quét τ

Seed tuning, guard mặc định bật, latency 0,5 s, `replan`, không ép. Mỗi ô: **tới đích/5 / va chạm/5; takeover/lần**.

| τ | ∞ (tắt) | 0,6 | 0,4 | 0,2 |
|---|---|---|---|---|
| TN A | 5/5 / 0/5; 5,60 | 5/5 / 0/5; 5,60 | 5/5 / 0/5; 6,00 | 5/5 / 0/5; 7,40 |

Tất cả các ô đều timeout 0/5. Khi τ=0,2, số đề xuất lỗi đã được nhận trung bình là 4,00/lượt so với 7,40/lượt ở τ=∞; takeover_frac lần lượt 38,38% và 28,46%. Đây là đánh đổi giữa tải người lái và đề xuất lỗi lọt qua, dù số va chạm trên tập tuning nhỏ này cùng bằng 0.

- **τ được chọn: 0,6. Trên 5 seed eval: tới đích 5/5, va chạm 0/5, timeout 0/5, takeover/lần 6,60.** Guard mặc định, latency 0,5 s, `replan`, không ép. `takeover_frac=34,96%`, thời gian tới đích trung bình 49,53 s.
- Trên tuning, τ=0,6 và τ=∞ hòa cả tới đích (5/5), va chạm (0/5) và takeover/lần (5,60); quy tắc tuple nhỏ của `choose` chọn 0,6. Không chọn theo eval, cũng không kết luận 0,6 tối ưu ngoài lưới và seed của lab.

AUROC lấy từ `tau.info` của 5 lượt tuning τ=∞, guard vẫn bật; thống kê tất cả đề xuất đến, kể cả đề xuất bị bỏ khi người đang lái:

| Chỉ số | Giá trị |
|---|---:|
| Số đề xuất | 444 |
| Tỷ lệ đề xuất gắn nhãn lỗi | 20,50% |
| AUROC chung | 0,4791 |
| AUROC unsure, 21 đề xuất lỗi | 0,8818 |
| AUROC confident, 60 đề xuất lỗi | 0,3229 |

`u=1-max(count)/K`. Khi unsure, phiếu thường phân tán nên u tăng; khi confident, cả K mẫu có thể cùng sai nên u=0, không vượt một ngưỡng τ dương. Đề xuất sạch đôi khi cũng bất đồng, giải thích AUROC confident dưới 0,5 trong tập này. AUROC chung còn trộn lỗi hợp đồng nên không đại diện cho riêng unsure. Cổng bất định cần được kết hợp với guard kiểm bằng cảm biến.

### TN B · Sáu thiết kế guard

Seed tuning, τ=∞, latency 0,5 s, `replan`, cổng tuổi tắt, không ép, không fallback. Mỗi ô: **tới đích/5 / va chạm/5; takeover/lần**.

| Guard | none | contract | lane | lane_ttc1.5 | lane_ttc3 | lane_ttc4.5 |
|---|---|---|---|---|---|---|
| TN B | 3/5 / 2/5; 0,00 | 3/5 / 2/5; 1,40 | 4/5 / 1/5; 5,40 | 5/5 / 0/5; 6,40 | 5/5 / 0/5; 5,60 | 5/5 / 0/5; 6,60 |

Tất cả các thiết kế trên timeout 0/5.

- **Guard được chọn: lane_ttc3. Trên 5 seed eval: tới đích 5/5, va chạm 0/5, timeout 0/5, takeover/lần 6,60.** τ=∞, latency 0,5 s, cổng tuổi tắt, `replan`, không ép. `takeover_frac=34,96%`, thời gian tới đích trung bình 49,53 s.
- Trên tuning, ba thiết kế có TTC cùng tới đích 5/5 và va chạm 0/5; `lane_ttc3` có takeover/lần 5,60 so với 6,40 ở `lane_ttc1.5` và 6,60 ở `lane_ttc4.5`, nên được `choose` chọn.

`contract` chỉ bắt sai định dạng; một đề xuất confident có action/lane/time hợp lệ vẫn qua được. `lane` có thể bắt confident đổi sang làn không tồn tại (`no_lane`) hoặc làn có xe (`lane_occupied`), kể cả xe từ phía sau dự đoán đến gần trong 0/1/2/3 s. `lane_ttc*` còn bắt đề xuất không giảm tốc khi TTC của xe gần nhất phía trước, ở làn đích hoặc làn ego đang chiếm, dưới ngưỡng. Đây là kiểm tra nội dung bằng cảm biến, không dựa vào độ tự tin. Tuy nhiên confident chọn SLOW hoặc một hành động sai nhưng chưa vi phạm các điều kiện này vẫn có thể được chấp nhận; guard không phát hiện được mọi lỗi.

Chênh lệch A/B không phải chỉ do τ: A bật cổng tuổi mặc định, còn B tắt cổng tuổi theo thiết kế của đề. Trên các seed và latency 0,5 s này không ghi nhận từ chối stale, nên kết quả eval của hai cấu hình được chọn tình cờ trùng nhau.

## 2. Độ trễ và cổng tuổi quan sát (TN C)

Cố định τ=0,4, hợp đồng + làn + TTC 3 s, `replan`, không ép, không fallback, không blend. So cổng tuổi **tắt** với **bật ở 1,5 s**, tại từng latency. Mỗi ô: **tới đích / va chạm / timeout trên 5; takeover/lần**.

| Độ trễ | Tuning, cổng tắt | Tuning, cổng bật | Eval, cổng tắt | Eval, cổng bật |
|---|---|---|---|---|
| 0,25 s | 5 / 0 / 0; 7,40 | 5 / 0 / 0; 7,40 | 5 / 0 / 0; 7,40 | 5 / 0 / 0; 7,40 |
| 0,5 s | 5 / 0 / 0; 6,00 | 5 / 0 / 0; 6,00 | 5 / 0 / 0; 7,20 | 5 / 0 / 0; 7,20 |
| 1 s | 5 / 0 / 0; 3,60 | 4 / 0 / 1; 16,40 | 4 / 1 / 0; 3,00 | 4 / 0 / 1; 16,80 |
| 2 s | 5 / 0 / 0; 2,60 | 5 / 0 / 0; 1,00 | 5 / 0 / 0; 2,00 | 5 / 0 / 0; 1,00 |

Cái giá của cổng tuổi, cùng cấu hình TN C. Mỗi ô: **takeover_frac (% bước người lái); thời gian tới đích trung bình (s)**.

| Độ trễ | Tuning, tắt | Tuning, bật | Eval, tắt | Eval, bật |
|---|---|---|---|---|
| 0,25 s | 33,46%; 49,180 | 33,46%; 49,180 | 37,21%; 48,880 | 37,21%; 48,880 |
| 0,5 s | 32,10%; 49,780 | 32,10%; 49,780 | 38,44%; 49,730 | 38,44%; 49,730 |
| 1 s | 27,20%; 50,290 | 84,19%; 58,150 | 26,79%; 49,025 | 83,64%; 56,825 |
| 2 s | 19,23%; 51,190 | 96,48%; 56,860 | 20,26%; 49,410 | 96,48%; 56,850 |

**Cổng bắt đầu đổi kết quả từ latency 1 s**, ở cả hai split. Trên eval, va chạm tắt/bật 1/5 → 0/5 nhưng timeout 0/5 → 1/5; takeover/lần 3,00 → 16,80, takeover_frac 26,79% → 83,64%. Thời gian trung bình của 4 lượt tới đích là 49,025 → 56,825 s; hai nhóm thành công có thể khác seed, nên không xem đây là ước lượng thời gian ghép cặp của toàn bộ 5 lượt. Ở tuning cùng latency, bật cổng làm tới đích 5/5 → 4/5 và timeout 0/5 → 1/5.

Cơ chế: tại latency 1 s, đề xuất mới đến với tuổi khoảng 1 s, vẫn qua cổng 1,5 s. Nó tiếp tục điều khiển trong lúc hệ 2 xử lý yêu cầu kế tiếp, mà `ToyVLM` chỉ có một yêu cầu đang bay và gửi yêu cầu mới ở tick sau. Khoảng 0,55 s sau khi nhận, kế hoạch đang chạy đã quá tuổi 1,5 s, trước khi câu trả lời tiếp theo đến. Monitor kiểm `t-t_obs` mỗi bước, gây takeover và chu kỳ replan lặp. Trên tuning/eval ở latency 1 s, số takeover có lý do stale trung bình đều 16,40/lượt; eval còn có các trigger khác, làm tổng takeover/lần thành 16,80.

Ở latency 2 s, đề xuất đã cũ ngay lúc nhận. Sau takeover đầu, các đề xuất replanning cũng không qua cổng nên người lái tiếp tục giữ quyền. Eval có 1,00 takeover/lượt nhưng takeover_frac tới 96,48%, so với 2,00 và 20,26% khi tắt cổng; do đó ít lần chuyển quyền không có nghĩa ít tải người lái. Cả hai điều kiện eval latency 2 s đạt 5/5, va chạm 0/5, nhưng thời gian tới đích 49,410 → 56,850 s khi bật cổng. Mẫu 5 seed không đủ kết luận cổng tuổi luôn cải thiện an toàn hay tiến độ.

## 3. Trao quyền và dữ liệu (TN E)

**Seed eval**, τ=0,4, guard mặc định (TTC 3 s, tuổi 1,5 s), latency 0,5 s, không fallback/blend. Takeover ép **2 s**: bận bắt đầu ở bước đầu `t >= t_cut+0,5 s` khi policy đang lái, vắng ở bước đầu `t >= 2 s` khi policy đang lái. Không ép là đối chứng `replan`. Mọi trường hợp takeover thường vẫn giữ ít nhất `HOLD_S=2 s`; `replan` có thể giữ người lái lâu hơn trong lúc chờ.

`Reject sau hand-back` là trung bình số takeover không ép bắt đầu trong vòng 2 s sau lần trả quyền gần nhất theo bộ đếm của đề; có thể do guard hoặc cổng bất định, không chỉ đếm lỗi hợp đồng.

| Lúc ép | `handback` | Tới đích / va chạm / timeout | Takeover/lần | Reject sau hand-back |
|---|---|---|---|---|
| không ép | replan | 5 / 0 / 0 | 7,20 | 2,20 |
| bận | replan | 5 / 0 / 0 | 7,80 | 2,40 |
| bận | resume | 4 / 1 / 0 | 10,20 | 6,40 |
| vắng | replan | 4 / 0 / 1 | 9,00 | 3,20 |
| vắng | resume | 4 / 0 / 1 | 14,00 | 9,40 |

Ở eval lúc bận, `resume` → `replan` làm takeover/lần 10,20 → 7,80 (giảm 2,40), reject sau hand-back 6,40 → 2,40 (giảm 4,00), va chạm 1/5 → 0/5 và tới đích 4/5 → 5/5. Ở eval lúc vắng cùng cấu hình, takeover/lần 14,00 → 9,00 (giảm 5,00), reject 9,40 → 3,20 (giảm 6,20), nhưng tới đích cùng 4/5, va chạm cùng 0/5 và timeout cùng 1/5. Lợi ích về số lần chuyển quyền không tự động thành lợi ích về tỷ lệ tới đích.

Đối chứng eval không ép + `replan` có 7,20 takeover/lần, reject 2,20 và va chạm 0/5. Ép bận + `replan` có 7,80, reject 2,40 và vẫn va chạm 0/5; chưa chứng minh an toàn hơn đối chứng. Ép vắng + `replan` có 9,00 takeover/lần và 1/5 timeout, trong khi đối chứng tới đích 5/5. Khe hở nhỏ nhất của cả nhóm eval `replan` bận là 0,89 m, vắng 1,30 m, so với đối chứng 1,50 m. Không dùng riêng takeover/lần để khẳng định an toàn.

`resume` giữ kế hoạch trước takeover; sau ít nhất 2 s người lái đã đổi vị trí/làn và giao thông cũng đổi. Kế hoạch cũ thường vi phạm tuổi 1,5 s hoặc claim làn/TTC, nên monitor từ chối ở tick sau trả quyền, tạo lặp human → policy → human. Với monitor phát hiện chính kế hoạch đang chạy là không an toàn, `plan_before=None`, không lưu lại kế hoạch nguy hiểm. `replan` gọi `vlm.restart()`, bỏ yêu cầu đang bay và giữ người lái cho đến khi đề xuất mới vượt cả hai cổng; điều này giảm lặp kế hoạch cũ, nhưng đề xuất mới vẫn có thể confident sai và guard cũng chỉ nhìn cảm biến.

### Dữ liệu theo khung

`frames.csv` xuất từ seed tuning đầu **1179599985**, `busy + replan`, τ=0,4, guard mặc định, latency 0,5 s:

| Chỉ số | Giá trị |
|---|---:|
| Tổng số khung / lệnh điều khiển | 961 |
| Khung human (`is_takeover=1`) | 306 |
| Khung policy | 655 |
| Khung fallback | 0 |
| Số đoạn takeover liên tiếp | 6 |
| Tỷ lệ khung human của riêng lượt xuất | 31,84% |
| Timestamp đầu / cuối | 0,000 / 48,000 s |

Mỗi hàng tương ứng một lệnh trước bước simulator, `frame_index` 0–960, `timestamp=round(index*0,05,3)`. `authority` ghi policy/human/fallback; `is_takeover` chỉ true cho human; `segment_id` đánh số 0–5 cho các đoạn human, -1 ngoài đoạn. Cặp `steer, accel` là lệnh thực tế đã gửi, không phải đề xuất ban đầu. Tổng số hàng bằng số bước simulator.

Để dùng trong dữ liệu kiểu LeRobot, có thể thêm `episode_index`, quan sát đồng bộ và action, giữ các nhãn quyền này làm cột bổ sung; dùng `segment_id`/`is_takeover` để cắt đoạn người sửa hoặc gán trọng số khi học. CSV của lab mới minh họa schema, chưa phải bộ dữ liệu LeRobot hoàn chỉnh vì không xuất đủ observation/video và metadata theo định dạng đó. Rủi ro: dữ liệu human bị chọn tập trung ở trạng thái khó hoặc cổng từ chối, còn nhãn trước takeover chứa cả bước policy đúng; học ngây thơ có thể sao chép phản ứng phanh hoặc gán nhãn lỗi sai. Đồng thời expert script không phải ground truth về hành vi người thật.

## 4. Giới hạn

1. **Hệ 2 là ToyVLM tiêm lỗi:** đọc giao thông thật trong phần mô phỏng rồi sinh mẫu và chèn burst unsure/confident/contract. Bộ giám sát chỉ dùng đề xuất và cảm biến; `_fault`, `_kind` chỉ sao chép vào log cho chấm. AUROC unsure 0,8818 và confident 0,3229 phản ánh cơ chế tiêm lỗi này, không ước lượng calibration hay độ chính xác của VLM nhìn ảnh thật.
2. **Người lái là Expert script:** dùng ACC và kiểm khoảng trống, không có trễ phản xạ, mệt mỏi hay lỗi nhận thức như người. Kết quả eval latency 2 s bật cổng với 96,48% bước human không chứng minh người thật có thể duy trì cùng hiệu suất hoặc mức an toàn.
3. **Cảm biến và giao thông kịch bản:** đối tượng có nhiễu, rớt khoảng 3% và nhớ nhận thức ngắn; không có pipeline camera/LiDAR đầy đủ. Xe khác không phản ứng với ego. Các tỷ lệ va chạm 0/5 của cấu hình A/B được chọn chỉ đúng trên các kịch bản này; có thể đổi khi phát hiện mất lâu, sai association, xe khác chèn hoặc nhường đường. Năm seed mỗi split cũng chưa đủ ước lượng xác suất va chạm hiếm ngoài phân phối.
4. **Độ trễ đặt sẵn:** 0,25/0,5/1/2 s là tham số, không đo inference thực trên phần cứng. Kết luận cổng tuổi bắt đầu ảnh hưởng ở 1 s còn phụ thuộc chu kỳ request, một yêu cầu đang bay, timestep 0,05 s và ngưỡng 1,5 s. Jitter, hàng đợi hoặc inference bất đồng bộ thật có thể làm điểm chuyển này khác.

## 5. Bonus

### B+ · Giảm tốc thay takeover

`guard --fallback` chạy trên **5 seed tuning**, τ=∞, latency 0,5 s, cổng tuổi tắt; cùng sáu thiết kế guard của B. Khi guard từ chối, tạo kế hoạch `SLOW` trong làn hiện tại, timestamp hiện tại, quyền `fallback`. Giữ nguyên kết quả B không fallback làm đối chứng; mỗi nhóm kết cục là **tới đích / va chạm / timeout trên 5**.

| Guard | Không fallback: kết cục | Không fallback: takeover/lần | Có fallback: kết cục | Có fallback: takeover/lần | Có fallback: fallback/lần |
|---|---|---:|---|---:|---:|
| none | 3 / 2 / 0 | 0,00 | 3 / 2 / 0 | 0,00 | 0,00 |
| contract | 3 / 2 / 0 | 1,40 | 4 / 1 / 0 | 0,00 | 1,80 |
| lane | 4 / 1 / 0 | 5,40 | 5 / 0 / 0 | 0,00 | 13,20 |
| lane_ttc1.5 | 5 / 0 / 0 | 6,40 | 5 / 0 / 0 | 0,00 | 13,40 |
| lane_ttc3 | 5 / 0 / 0 | 5,60 | 4 / 0 / 1 | 0,00 | 15,20 |
| lane_ttc4.5 | 5 / 0 / 0 | 6,60 | 4 / 0 / 1 | 0,00 | 18,00 |

Với `lane_ttc3` trên tuning, bật fallback làm takeover/lần 5,60 → 0,00 nhưng timeout 0/5 → 1/5, không đổi va chạm 0/5; xe có thể chậm hoặc bị kẹt khi liên tục bị từ chối. Với `lane` trên cùng split, bật fallback làm va chạm 1/5 → 0/5, tới đích 4/5 → 5/5 và takeover/lần 5,40 → 0,00. `none` không gọi fallback vì không có guard từ chối, nên cả kết cục và tải người lái không đổi. Đây là phân tích bonus trên tuning, không thay lựa chọn B hay tuyên bố ưu thế trên eval.

### D · Cửa sổ nhãn trước takeover

Seed tuning, τ=0,4, guard mặc định, latency 0,5 s, `replan`, không ép/fallback/blend. So nhãn trong `[start-W,start)` trước các đoạn human với khung policy thực sự chạy đề xuất gắn nhãn lỗi. Precision/recall là trung bình từng seed theo cách tính của `run_all.py`, không phải gộp toàn bộ khung; giá trị không xác định (`None`) được bỏ khỏi trung bình.

| W (s) | Precision trung bình | Recall trung bình |
|---|---:|---:|
| 0,5 | 0,2300 | 0,3371 |
| 1,0 | 0,1820 | 0,5890 |
| 2,0 | 0,1397 | 0,7898 |
| 3,0 | 0,1008 | 0,8125 |

Trong cấu hình D này trên tuning, W=0,5 → 3 s tăng recall 0,3371 → 0,8125 nhưng giảm precision 0,2300 → 0,1008. Cửa sổ dài phủ được lỗi xa takeover hơn, đồng thời thu nhiều bước đúng. Takeover còn có thể do hợp đồng, stale hoặc dự đoán rủi ro mà trước đó không chạy đề xuất lỗi; do đó cửa sổ thời gian là nhãn nhiễu, không thể dùng mọi khung được gắn nhãn làm ground truth sửa lỗi.

### F · Jerk lúc đổi quyền

Seed tuning, τ=0,4, guard mặc định, latency 0,5 s, `replan`, không ép/fallback; so `blend_s=0` với **0,5 s** (10 bước). Cửa sổ đo jerk quanh đổi quyền là ±0,5 s. Jerk là độ lớn đạo hàm vector gia tốc từ quỹ đạo simulator; các giá trị sau là **trung bình đỉnh jerk của từng lượt**, không phải jerk trung bình mọi khung. `n_switch` là tổng số lần đổi quyền trên 5 lượt.

| Blend (s) | Đỉnh jerk quanh đổi quyền (m/s³) | Đỉnh jerk ngoài cửa sổ (m/s³) | n_switch | Va chạm/5 |
|---|---:|---:|---:|---:|
| 0 | 93,8198 | 10,6373 | 59 | 0 |
| 0,5 | 15,2721 | 9,9650 | 63 | 0 |

Ở cùng thiết lập F trên tuning, blend giảm trung bình đỉnh jerk quanh đổi quyền 93,8198 → 15,2721 m/s³; phần ngoài cửa sổ 10,6373 → 9,9650 m/s³, va chạm vẫn 0/5. Tuy vậy n_switch 59 → 63 do quỹ đạo vòng kín cũng thay đổi. Nội suy lệnh giảm bước nhảy nhưng không chứng minh an toàn hoặc tính thoải mái trên xe thật; nó có thể trì hoãn phản ứng mới trong lúc chuyển quyền.

## 6. Tái lập và kiểm tra bài nộp

Chạy trong `src/av/`. Trên PowerShell dùng trực tiếp Python của môi trường, không cần kích hoạt:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe run_all.py check --mssv 2A202604075
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe verify.py --rerun
```

Kết quả kiểm tra ngày 12/12/2026: **21/21 test PASS, không skip**; `verify.py --rerun` kết thúc mã 0 với **75/75 mục PASS**, gồm tái lập A, B, C, E (cả `frames.csv`), D và F. Các kiểm tra bổ sung xác nhận chỉ khối TODO/bonus thay đổi, mọi liên kết tệp trong báo cáo tồn tại, tên bài nộp đúng và các tệp đề/test được giữ nguyên.

Bốn dự đoán đã được ghi bằng lệnh `predict A/B/C/E` trước lượt chính thức. Lệnh sinh toàn bộ số đo là:

```powershell
.\.venv\Scripts\python.exe run_all.py all --mssv 2A202604075 --fallback --bonus
```

Các phần A/B/C/E/D/F đều đang ở **attempt=1** trong `results.json` và `runs.csv`. Không sửa code sau khi sinh kết quả; chạy `verify.py --rerun` dùng để đối chiếu tính tái lập, không chọn lại cấu hình hoặc viết lại dự đoán.

Quy tắc bài nộp đã áp dụng: repo `K5-L3-DAY26-PhamDuyThanh-2A202604075-VLMVLA-AV`, báo cáo `report/individual/2A202604075_PhamDuyThanh.md`, MSSV trong kết quả khớp, nhánh AV. Fork đã kiểm tra Public qua GitHub API và trang repo trả HTTP 200 khi đọc không kèm đăng nhập. Chỉ mã lời giải, JSON/CSV sinh bởi runner và báo cáo cá nhân thuộc phần thay đổi cần nộp. `.venv/` và cache được `.gitignore` loại khỏi Git.

Bản nộp dùng nhánh `main` của fork Public cá nhân. Người học gửi URL repo trên LMS trước **23:59 ngày 12/12/2026 (UTC+7)**, trừ khi Key Coach có thông báo khác. Việc gửi LMS do người học thực hiện; quy định phạm vi dùng AI theo Key Coach cần được người học đối chiếu trước khi nộp.

## Ghi nhận hỗ trợ

Đã dùng **OpenAI Codex** để đọc đặc tả, triển khai 10 TODO và 3 bonus trong nhánh AV, chạy kiểm thử/thí nghiệm, kiểm tra số liệu, hỗ trợ soạn báo cáo và rà điều kiện nộp. Các dự đoán trước thí nghiệm cũng do Codex hỗ trợ xây dựng; không ghi chúng là dự đoán tự thực hiện không có hỗ trợ. Một lượt rà soát mã độc lập bằng tác nhân Codex kiểm tra logic vòng kín và các trường hợp biên. Người học cần đọc, hiểu và giải thích được mã và các kết luận trước khi nộp, đồng thời tuân thủ thông báo của Key Coach về phạm vi dùng AI.

Tài liệu dùng trực tiếp là README, RULES, RUBRIC, CHECKPOINTS, SUBMISSION, docstring, tests và mã world/experiments/scaffold được cung cấp trong repo. Đã đọc `docs/READING.md` như danh mục tài liệu nền; không tuyên bố đã đọc toàn văn các bài báo được liệt kê. Mô phỏng AI20K-AV-SIM của anh Nguyễn Mậu Dũng được dùng theo NOTICE/MIT của repo. Không sao chép kết quả hoặc báo cáo từ học viên khác.
