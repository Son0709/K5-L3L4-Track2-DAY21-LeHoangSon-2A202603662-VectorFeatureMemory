# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Lê Hoàng Sơn · MSSV: 2A202603662 · Mã học viên (`--team`): 2A202603662

Máy đo: CPU Intel Core i5-11400H @ 2,70 GHz, số lõi 12 (logic), RAM 15,7 GB (WSL2 được cấp khoảng 7,6 GB), hệ điều hành Windows 11 Home; `lab.py` chạy trong WSL2 Ubuntu với Python 3.14.4 (Python trên Windows bị Smart App Control chặn), compose dùng: `compose.yaml` (không cần `compose.small.yaml`). Các container Docker Desktop chạy ở phía Windows.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng: cổng thanh toán → hệ thống ngân hàng và chiều về | 20 | Hai chặng mạng nội địa (khoảng 10 ms mỗi chiều), không nén được bằng tối ưu phần mềm. |
| Giải mã bản tin, xác thực, kiểm số dư và hạn mức | 10 | Việc bắt buộc của mọi giao dịch thẻ, thuần CPU và tra cứu khoá chính. |
| Lấy feature khách và giao dịch (kho feature, velocity 24 giờ) | 10 | Đọc theo khoá từ bộ nhớ đệm hoặc kho feature; phải xong trước khi có vector truy vấn. |
| Tra vector | ≤ 25 (p99) | (a) Theo cấu trúc luồng: bài phân rã ngân sách [blog] trong `docs/GUIDE.md` mục 2.1 đặt bước tra feature trong 20–30 ms của luồng khoảng 100 ms; lab áp khoảng đó cho bước tra vector, còn dòng "Lấy feature" 10 ms ở trên là việc đọc feature đầu vào, nên không tính trùng. Chọn 25 vì 50 ms chỉ còn 50 ms cho mạng, feature, chấm điểm, log và dự phòng, còn 10 ms là quá chặt. (b) Kiểm bằng số đo, ở 16 client: `pg-hnsw` (`ef_search=40`) p99 = 18,16 ms và `qd-int8` (`ef=48`) p99 = 9,96 ms, chỉ đọc, không ghi/xoá (`results/ramp.csv`, dòng 6 và dòng 13); `qd-int8` (`ef=64`) khi vừa đọc vừa ghi vừa xoá p99 = 16,08 ms (`results/leaderboard.csv`, dòng 2). Cả ba dưới 25 ms; với tải thật thì `qd-int8` vượt 10 ms, nên mốc 10 ms không đạt. Lưu ý hai ramp dùng núm khác nhau, nên đây không phải so sánh cùng điều kiện. |
| Chấm điểm: nhãn hàng xóm và khoảng cách, rule engine, model | 15 | Trung bình có trọng số 1/(khoảng cách + 0,001) trên k = 10 hàng xóm là rất rẻ; phần lớn thời gian dành cho rule engine và model. |
| Quyết định cho phép hay từ chối, ghi log kiểm toán | 8 | Ghi log append-only, có thể đẩy sang hàng đợi bất đồng bộ nên không nằm trên đường găng. |
| Dự phòng cho đuôi chậm, retry, hàng đợi | 12 | Phần đệm cho biến động; không có phần này thì một lần retry hay một đợt chậm là vượt 100 ms. |
| **Tổng** | **100** | 20 + 10 + 10 + 25 + 15 + 8 + 12 = 100. Đây là ước lượng thực hành (không phải số bắt buộc), đã gán theo cấu trúc luồng; chỉ dòng "Tra vector" có số đo. |

Vì sao SLO đặt trên p99 chứ không phải trung bình: Ở 2 000 giao dịch/giây, p99 = 25 ms nghĩa là vẫn có 20 giao dịch mỗi giây chậm hơn 25 ms, nên p99 là ngưỡng mà 99% yêu cầu không vượt quá, còn 1% còn lại chậm hơn; trung bình thì không cho biết điều đó. Một giao dịch chậm đẩy cả luồng vượt 100 ms sẽ bị chuyển sang giám sát bất đồng bộ, và gian lận có thể lọt qua trước khi bị phát hiện (`docs/GUIDE.md` mục 2.1). Trung bình che đuôi: ở 64 client, `pg-hnsw` có mean = 29,66 ms trông còn xa 100 ms, nhưng p99 = 104,62 ms đã vượt cả ngân sách luồng, gấp 3,5 lần mean (`results/ramp.csv`, dòng 8). Cần nhớ thêm: `ramp` chạy closed loop nên đánh giá đuôi thấp hơn thực tế (coordinated omission, `docs/GUIDE.md` mục 2.6); luồng thẻ thật là open loop, nên p99 thật có thể cao hơn các số trên.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`, 70 119 dòng trong bộ nhớ, 1 client): p50 = 12,58 ms, p99 = 17,11 ms. Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: **Một truy vấn thì chưa cần ANN; với 2 000 TPS trên phần cứng này thì ANN là cần thiết, còn exact vẫn chạy được nếu chịu tốn nhiều lõi hơn.**
  - **Độ trễ một truy vấn:** p99 exact = 17,11 ms < 25 ms của A1 (`results/fraud.csv`, dòng 2), nên 1 client vẫn trong ngân sách.
  - **Thông lượng:** một lõi làm được 1000 / 12,58 ≈ 79,5 truy vấn/giây, nên 2 000 TPS cần khoảng 26 lõi (giả định mỗi truy vấn chiếm một lõi, chưa đo; Postgres chạy song song có thể đổi tỉ lệ này). Máy này (12 lõi logic) chỉ đạt khoảng 954 truy vấn/giây. Cùng bộ PaySim, HNSW `ef_search=10` (recall 0,95–0,96) có p50 = 0,393–0,452 ms (dòng 4, 8, 12), nhanh hơn exact 28–32 lần; IVFFlat `probes=8` (recall 1,0000) có p50 = 0,799 ms (dòng 30), nhanh hơn 15,7 lần. Ở `conc=4`, `pg-hnsw` đạt 1 963 QPS với khoảng 3,03 lõi (`results/ramp.csv`, dòng 4; Cohere 768 chiều nên chỉ là bậc độ lớn: cỡ 3 lõi so với 26 lõi).
  - **Ngưỡng quy mô** (kéo dãn tuyến tính từ 12,58 ms ở 70 119 dòng, khoảng 0,18 µs mỗi dòng; giả định 10 chiều, dữ liệu trong RAM, 1 client): p99 chạm 25 ms ở khoảng 70 119 × 25 / 17,11 ≈ 102 000 dòng, p50 ở khoảng 139 000 dòng; ở 10 triệu dòng một truy vấn mất khoảng 1,8 giây, ở 100 triệu dòng khoảng 18 giây. Vậy ràng buộc làm ANN cần thiết là độ trễ một truy vấn khi vượt khoảng 10^5 dòng, và chi phí phần cứng khi phải chạy 2 000 TPS (ở 70 119 dòng đã không đủ lõi trên máy này).
  - **Giới hạn:** ước lượng thô. Số chiều lớn hơn làm ngưỡng thấp hơn (768 chiều gấp 76,8 lần số phép nhân mỗi dòng nếu chỉ tính phép nhân; chưa chạy exact trên Cohere), và ở quy mô lớn băng thông bộ nhớ và RAM mới là nút thắt (`docs/GUIDE.md` mục 2.2).

**A3.** Số đo `ramp` (`results/ramp.csv`, `results/ramp.png`), `pg-hnsw` với `ef_search=40`:

| conc | QPS | p50 (ms) | p99 (ms) | L=X·R | srvCPU |
|---:|---:|---:|---:|---:|---:|
| 1 | 610,1 | 1,61 | 2,60 | 1,00 | 0,74 |
| 2 | 1064,6 | 1,84 | 2,94 | 2,00 | 1,55 |
| 4 | 1963,3 | 1,99 | 3,51 | 4,01 | 3,03 |
| 8 | 2177,7 | 3,54 | 7,63 | 7,99 | 3,89 |
| 16 | 2107,8 | 6,95 | 18,16 | 16,00 | 3,95 |
| 32 | 1970,0 | 14,59 | 44,23 | 32,03 | 3,89 |
| 64 | 2163,3 | 20,95 | 104,62 | 64,16 | 3,80 |

`ramp` với `qd-int8`, `ef=48`:

| conc | QPS | p50 (ms) | p99 (ms) | L=X·R | srvCPU |
|---:|---:|---:|---:|---:|---:|
| 1 | 755,5 | 1,26 | 2,21 | 1,00 | 0,51 |
| 2 | 1200,2 | 1,58 | 3,13 | 2,00 | 0,88 |
| 4 | 1839,7 | 2,08 | 3,65 | 3,99 | 1,47 |
| 8 | 2852,5 | 2,65 | 5,43 | 7,99 | 2,38 |
| 16 | 3328,3 | 4,47 | 9,96 | 16,01 | 2,82 |
| 32 | 3651,6 | 8,12 | 20,56 | 31,99 | 2,92 |
| 64 | 3364,4 | 16,81 | 53,79 | 64,02 | 2,86 |

- **Đầu gối** (tiêu chí: QPS ngừng tăng đáng kể, đối chiếu srvCPU và p99; `results/ramp.csv`, `results/ramp.png`):
  - `pg-hnsw` (`ef_search=40`): đầu gối ở `conc` 4–8. QPS tăng 1 963 → 2 178 từ 4 lên 8 client rồi đi ngang quanh 2 000–2 180 đến 64 client (dòng 4–8), trong khi srvCPU gần phẳng ở 3,80–3,95 lõi từ 8 client trở đi. Sau đó chỉ còn độ trễ tăng: p99 từ 7,63 ms (8 client) lên 44,23 ms (32) và 104,62 ms (64).
  - `qd-int8` (`ef=48`): đầu gối ở `conc` 16–32. QPS tăng 2 853 → 3 328 (+17%) từ 8 lên 16, rồi 3 652 (+9,7%) ở 32, đỉnh của cả hai engine, rồi giảm còn 3 364 ở 64 (dòng 12–15); srvCPU phẳng ở 2,82–2,92 lõi từ 16 client. p99 = 20,56 ms ở 32 client và 53,79 ms ở 64.
  - So với 25 ms của A1: ở cả hai engine đầu gối nằm trước chỗ p99 vượt 25 ms (`pg-hnsw` vượt giữa 16 và 32 client, `qd-int8` giữa 32 và 64 client).
- **Kiểm `L=X*R` so với `conc`:** khớp ở cả 14 hàng (`littles_L` trong `results/ramp.csv`, đã tự nhân lại QPS × mean). Lệch lớn nhất chỉ 0,25% (`pg-hnsw`, 64 client: 2 163,3 × 0,02966 = 64,16; và 4 client: 4,01). Vẫn khớp sau đầu gối vì `ramp` là closed loop: mỗi client luôn có đúng một yêu cầu đang chạy nên `L` bằng `conc` theo cách đo, nên định luật Little chỉ xác nhận phép đo nhất quán (0 lỗi), không cho biết hệ thống đã bão hoà. Dấu hiệu bão hoà là QPS phẳng, srvCPU phẳng và mean tăng theo `conc` (`pg-hnsw`: 3,67 ms ở 8 client lên 29,66 ms ở 64).
- **Số replica cho 2 000 TPS giờ cao điểm** (điểm vận hành: p99 ≤ 25 ms và chừa biên 30%; biên 30% là giả định của tôi, không đo):
  - `pg-hnsw`: chọn `conc=8`, 2 177,7 QPS, p99 = 7,63 ms (dòng 5); với biên: 2 177,7 × 0,7 ≈ 1 524 QPS, 2 000 / 1 524 ≈ 1,31, làm tròn lên **2 replica** (không biên thì 2 000 / 2 177,7 ≈ 0,92, tức 1 replica chạy ở 92% công suất).
  - `qd-int8` (`ramp`, đọc thuần): chọn `conc=16`, 3 328,3 QPS, p99 = 9,96 ms (dòng 13); 3 328,3 × 0,7 ≈ 2 330, 2 000 / 2 330 ≈ 0,86, làm tròn lên **1 replica**.
  - Dùng số có ghi/xoá đồng thời: `race` của `qd-int8` (`ef=64`, 16 client, p99 = 16,08 ms) chỉ đạt 2 237,3 QPS (`results/leaderboard.csv`, dòng 2); 2 237,3 × 0,7 ≈ 1 566, 2 000 / 1 566 ≈ 1,28, làm tròn lên **2 replica**. Số này sát thực tế hơn `ramp` (ramp không có ghi/xoá), nên kết luận cho `qd-int8` là 2 replica, trùng với `pg-hnsw`.
  - Độ công bằng: hai engine dùng `ef_search=40` và `ef=48` nên recall khác nhau. Ở cùng ngưỡng recall ≥ 0,90 (8 client, `results/sweep.csv`, dòng 3 và 16), `pg-hnsw` `ef_search=20` đạt 3 012,5 QPS còn `qd-int8` `ef=32` đạt 2 851,4 QPS, nên thứ hạng giữa hai engine có thể đảo khi so ở cùng recall; số replica ở trên chỉ nên đọc là bậc độ lớn.
  - So với A2: 1–2 replica ANN (mỗi replica dùng khoảng 2,8–3,9 lõi ở điểm vận hành, tức khoảng 3–8 lõi) so với khoảng 26 lõi của exact, ít hơn khoảng 3–9 lần. Hai số đo trên hai bộ dữ liệu khác nhau (Cohere 768 chiều so với PaySim 10 chiều), nên đây chỉ là bậc độ lớn. Chưa tính replica dự phòng chịu lỗi (N+1).

## Phần B: index và đánh đổi
 
**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.
 
| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | mặc định | 67,9 | 371,1 | 898,0 | `ef_search=20` | 0,9058 | 3012,5 |
| `pg-vchordrq` | mặc định | 10,4 | 394,4 | 894,7 | `probes=10` | 0,9050 | 1938,0 |
| `qd-int8` | mặc định | 10,0 | 755,0 (đĩa) | 928,1 | `ef=32` | 0,9037 | 2851,4 |
| `pg-halfvec` | mặc định | 75,5 | 185,6 | 982,0 | `ef_search=20` | 0,9036 | 2824,4 |
 
(Nguồn: `results/sweep.csv`; QPS đo ở 8 client.) Cột dung lượng không cùng loại: hai dòng Postgres là kích thước index, còn bảng dữ liệu gốc riêng 380,8 MB (`results/state.json`, `table_mb`). Cộng bảng vào thì `pg-hnsw` khoảng 751,9 MB và `pg-vchordrq` khoảng 775,2 MB, ngang với 755,0 MB đĩa của cả collection Qdrant (vector gốc, bản nén int8 và đồ thị); `pg-halfvec` là 566,4 MB (185,6 + 380,8), nhỏ hơn rõ. Điểm liền kề dưới ngưỡng ở cả bốn đường cong (`results/sweep.csv`): `pg-hnsw` `ef_search=10`: 0,8252; `pg-vchordrq` `probes=5`: 0,8204; `qd-int8` `ef=16`: 0,8552; `pg-halfvec` `ef_search=10`: 0,8285.
 
- **VectorChord so với HNSW:** build 10,4 s so với 67,9 s, nhanh hơn 67,9 / 10,4 ≈ 6,5 lần, vì IVF chỉ chia dữ liệu thành `lists` cụm rồi gán điểm vào cụm gần nhất, còn HNSW phải chèn từng điểm vào đồ thị và tìm hàng xóm cho nó (`docs/GUIDE.md` mục 2.2). Cái giá: ở recall ≈ 0,905, `pg-vchordrq` `probes=10` đạt 1 938,0 QPS (p99 = 9,67 ms) so với 3 012,5 QPS (p99 = 5,75 ms) của `pg-hnsw` `ef_search=20`, thấp hơn khoảng 36%, vì IVF phải quét mọi điểm trong các cụm được chọn còn HNSW chỉ đi theo cạnh đồ thị. Núm nhỏ cũng cho recall thấp hơn nhiều (`probes=1`: 0,4968 so với `ef_search=10`: 0,8252). IVF còn có thể bị trôi tâm cụm và phải train lại (`docs/GUIDE.md` mục 2.2); luồng insert của lab cùng phân phối nên lab không đo được rủi ro này. Dung lượng index chỉ chênh +6,3% (394,4 so với 371,1 MB) nên đánh đổi chính không nằm ở đó.
- **`halfvec`:** index 185,6 MB so với 371,1 MB, giảm đúng 50%, vì float16 dùng 2 byte mỗi chiều so với 4 byte (1 536 so với 3 072 byte mỗi vector 768 chiều); cộng bảng dữ liệu thì tổng Postgres chỉ giảm khoảng 25% (751,9 xuống 566,4 MB). QPS chưa tăng: ở `ef_search=20` đạt 2 824,4 so với 3 012,5 QPS (thấp hơn 6,3%, nằm trong nhiễu của B2), và ở `ef_search=10` thấp hơn khoảng 22% (3 297 so với 4 231,9). Ở `ef_search` ≥ 80 `halfvec` nhanh hơn 3–13%, nhưng mức này chưa vượt dao động đo (khoảng 20% ở B2) và mỗi điểm chỉ đo một lần, nên chỉ là gợi ý, không phải xu hướng chắc chắn. Cơ chế (giả thuyết, chưa kiểm): ít byte hơn chỉ làm QPS tăng khi bộ nhớ hoặc cache là nút thắt; ở đây dữ liệu đã nằm trong RAM, còn `halfvec` tốn thêm bước đổi float16 sang float32, nên lợi ích chính ở quy mô này là dung lượng.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `qd-int8`, `ef=64`, 8 client; cộng lần đầu trong sweep là 4 lần đo): QPS = 2637,5 (sweep), 3230,2, 2796,4, 2821,5; recall = 0,9487 ở cả bốn lần (`results/sweep.csv`). Khác biệt tối thiểu đáng tin giữa hai cấu hình: **khoảng 21% về QPS** (dưới mức này chưa kết luận được).
- **Dao động và thước đo** (từ bốn số QPS trên, `results/sweep.csv`): trung vị 2 809,0, độ lệch chuẩn 252,7 (hệ số biến thiên 8,8%). Tôi dùng khoảng min–max chia trung vị: (3 230,2 − 2 637,5) / 2 809,0 ≈ 21%, vì chỉ có bốn số nên độ lệch chuẩn nhạy với giá trị ngoại lai (3 230,2 cao hơn trung vị 15%; bỏ nó thì còn khoảng 6,6%). Recall giống hệt nhau (0,9487) vì ba lần chạy lại chỉ gọi `sweep`, không `build`, nên index và tập truy vấn không đổi; QPS vẫn đổi vì trạng thái máy (lập lịch CPU, WSL2, cache). Ở B3 mỗi lần build lại đồ thị thì recall đổi (0,9511, 0,9586, 0,9591, `results/fraud.csv`). Dao động cùng cỡ ở `churn` (`results/churn-qd-int8-*.json`): `ef=32` lệch 15,3%, `ef=48` lệch 17,0%, `ef=64` lệch 1,8% (khoảng chênh chia trung bình của hai lượt).
- **Quy tắc:** hai cấu hình chỉ coi là khác nhau về QPS khi chênh lệch lớn hơn 21% (hệ số an toàn 1, vì khoảng min–max của bốn lần đo đã bằng khoảng 2,3 độ lệch chuẩn); từ 10% đến 21% chỉ là gợi ý. Ngưỡng này đặt cho một lần đo so với một lần đo, nên với số trung bình hai lượt thì nhiễu thực tế thấp hơn và ngưỡng nghiêng về phía an toàn.
- **Áp thử:** VectorChord thấp hơn HNSW ở cùng recall −35,7% và −33,8%: vượt, đáng tin, khớp B1. `halfvec` ở `ef_search=20`: −6,3%, chưa vượt; ở `ef_search=10`: −22,1% tính trên `pg-hnsw` (tương đương +28% tính trên `halfvec`), mẫu số khác với mẫu số 21% và chỉ một lần đo, nên chỉ coi là gợi ý; +3–13% ở `ef_search` ≥ 80 nằm trong nhiễu. `qd-int8` `ef=32` so với `ef=64` ở `churn`: 2 348 so với 2 034 QPS (+15,4%), chưa vượt, nhưng hướng hợp lý vì `ef` nhỏ chạy nhanh hơn và recall thấp hơn (0,91 so với 0,95). `qd-int8` so với `pg-hnsw` ở recall ≥ 0,90: 2 851,4 so với 3 012,5 (−5,3%), coi là ngang nhau.
- **Giới hạn:** chỉ bốn lần đo, một cấu hình, một máy (WSL2, chung CPU với Windows); 21% là ước lượng thô. Đo mỗi điểm nhiều lần hơn (ví dụ 10 lần) và đo thêm vài cấu hình sẽ làm ngưỡng đáng tin hơn; `churn` có ghi/xoá đồng thời nên không cùng điều kiện với `sweep`.

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| exact (`none`) | | 1,0000 | 1,00 | 0,8915 | 0,9796 | 17,11 |
| HNSW m=16, ef_c=64 (build 1) | `ef_search=5` | 0,4788 | 0,50 | 0,8800 | 0,9643 | 0,54 |
| HNSW m=16 (build 2) | `ef_search=5` | 0,4831 | 0,50 | 0,8933 | 0,9667 | 0,63 |
| HNSW m=16 (build 3) | `ef_search=5` | 0,4837 | 0,50 | 0,8763 | 0,9652 | 0,62 |
| HNSW m=16 (build 1) | `ef_search=10` | 0,9511 | 1,00 | 0,8736 | 0,9762 | 1,14 |
| HNSW m=16 (build 2) | `ef_search=10` | 0,9586 | 1,00 | 0,8886 | 0,9779 | 1,06 |
| HNSW m=16 (build 3) | `ef_search=10` | 0,9591 | 1,00 | 0,8738 | 0,9773 | 1,11 |
| HNSW m=4, ef_c=16 (build 1) | `ef_search=10` | 0,8444 | 1,00 | 0,8500 | 0,9711 | 0,92 |
| HNSW m=4 (build 2) | `ef_search=10` | 0,8176 | 1,00 | 0,8738 | 0,9677 | 1,00 |
| HNSW m=4 (build 3) | `ef_search=10` | 0,8537 | 1,00 | 0,8944 | 0,9778 | 0,97 |
| IVFFlat `lists=265` | `probes=1` | 0,8774 | 1,00 | 0,8871 | 0,9781 | 0,85 |
| IVFFlat `lists=265` | `probes=8` | 1,0000 | 1,00 | 0,8915 | 0,9796 | 2,03 |

(Nguồn: `results/fraud.csv`. Còn các dòng `ef_search=20/40` và `probes=2/4/32` trong file, chưa đưa vào bảng.)

- **B3a.** Cấu hình `ef_search=5` (cả m=16 và m=4) có `fill` = 0,50 (0,5004–0,5007, `results/fraud.csv`, dòng 3, 7, 11, 15, 19, 23). Lý do: HNSW chỉ giữ danh sách ứng viên cỡ `ef_search` = 5, nhỏ hơn k = 10, nên một truy vấn chỉ có thể trả tối đa 5 dòng, tức 5/10 = 0,50 (`docs/GUIDE.md` mục 2.3); từ `ef_search` = 10 trở lên `fill` = 1,00. Không có exception: lệnh chạy xong và ghi `fill` = 0,50 mà không báo lỗi, nên lỗi không tự lộ ra. Metric production phát hiện: `fill` (số dòng trả về / k) theo từng truy vấn, cảnh báo khi trung bình hoặc phân vị thấp của `fill` dưới 1,00 (ngưỡng đề xuất: bất kỳ truy vấn nào trả ít hơn k dòng), kèm recall lấy mẫu so với exact.
- **B3b.** Trung bình ba lần build ở `ef_search=10` so với exact (recall 1,0000, catch@1% 0,8915; `results/fraud.csv`, dòng 4, 8, 12 và 16, 20, 24): (i) m=16: recall giảm 4,4 điểm (0,9563), catch giảm 1,3 điểm (0,8787); (ii) m=4: recall giảm 16,1 điểm (0,8386), catch giảm 1,9 điểm (0,8727). Dao động catch giữa ba lần build là 1,5 điểm (m=16) và 4,4 điểm (m=4), không nhỏ hơn mức giảm so với exact và lớn hơn chênh catch giữa hai cấu hình (0,6 điểm); m=4 build 3 còn cao hơn exact (0,8944). Ngược lại chênh recall giữa m=16 và m=4 là 11,8 điểm, hơn 3 lần dao động recall lớn nhất (3,6 điểm). Vậy recall giảm rõ còn catch chưa tách được khỏi nhiễu build. Cơ chế (giả thuyết dựa trên công thức điểm, chưa đo phân bố khoảng cách): điểm là trung bình nhãn có trọng số 1/(khoảng cách + 0,001), hàng xóm trùng hệt nặng gấp khoảng 1 000 lần hàng xóm ở khoảng cách 1 (`docs/GUIDE.md` mục 2.1), nên vài hàng xóm gần nhất quyết định điểm; bỏ sót hàng xóm xa làm recall giảm nhưng ít đổi điểm. Ngay cả m=16 `ef_search=5` (chỉ 5 hàng xóm, recall 0,48) vẫn giữ catch trung bình 0,8832. Kết luận cho hội đồng: đặt SLO trên cả hai; catch@1% là chỉ số nghiệp vụ chính, recall và `fill` = 1,00 là chốt chặn sớm để bắt hỏng index như m=4; chỉ dùng recall sẽ từ chối cấu hình ít hại nghiệp vụ, chỉ dùng catch thì quá nhiễu (1,5–4,4 điểm) để phát hiện suy giảm nhỏ.
- **B3c.** Ở quy mô PaySim exact đã nằm trong ngân sách (p99 17,11 ms, A2), nên ANN mua tốc độ mà gần như không mất chất lượng nghiệp vụ: HNSW m=16 `ef_search=10` có p50 = 0,393–0,452 ms (nhanh hơn exact 28–32 lần) và p99 = 1,06–1,14 ms (nhanh hơn khoảng 15–16 lần) với catch giảm 1,3 điểm (trong nhiễu build); IVFFlat `probes=8` có recall 1,0000, catch 0,8915 (bằng exact) và p99 = 2,03 ms (nhanh hơn 8,4 lần), `probes=2` có recall 0,9783, catch 0,8909, p99 = 1,07 ms (`results/fraud.csv`, dòng 2, 4, 8, 12, 28, 30). Giá trị thật của ANN nằm ở quy mô: exact tăng tuyến tính theo N (khoảng 18 giây mỗi truy vấn ở 100 triệu dòng, A2) và phải đọc toàn bộ khoảng 4 GB vector 10 chiều float32 cho mỗi truy vấn, còn HNSW và IVF chỉ chạm một phần nhỏ dữ liệu.
- **B3d.** Đây là lập luận dựa trên tỉ lệ gian lận theo tuần, không phải số đo của tôi (`results/fraud.csv` không đo độ trôi theo thời gian). Theo `data/paysim/paysim-stats.json` (`fraud_rate_by_week`): tuần 0–4 lần lượt 0,00225, 0,00149, 0,00335, 0,01881, 0,02815; tuần 4 gấp khoảng 12,5 lần tuần 0. Bộ nhớ gồm các giao dịch tới `step` ≤ 327 (lệnh `fraud` in `memory=70119 rows (step <= 327)`), và `week = step // 168` (`vlab/bank.py`, dòng 56) nên 327 // 168 = 1: bộ nhớ chỉ chứa tuần 0 và tuần 1 (tỉ lệ 0,00225 và 0,00149), còn các truy vấn là giao dịch sau đó, chủ yếu thuộc tuần 2–4 (tỉ lệ tới 0,02815). Hồ sơ gian lận trong bộ nhớ do đó chỉ phản ánh giai đoạn tỉ lệ thấp, nên với giao dịch mới (nơi tỉ lệ cao hơn nhiều và kiểu gian lận có thể đã đổi) hàng xóm cũ có thể không còn đại diện và catch có thể giảm. Lab chia thời gian ở phân vị 70 để không rò dữ liệu tương lai, nên catch 0,8915 ở trên đã gồm một phần hiệu ứng này nhưng không tách riêng được. Vì vậy luật độ tươi (insert lag p99 ≤ 2 s ở Phần D) quan trọng: ca gian lận vừa xác nhận phải vào bộ nhớ nhanh để các giao dịch tương tự ngay sau đó tìm thấy nó làm hàng xóm; ở kiểu IVF thì còn phải lo trôi tâm cụm và train lại (`docs/GUIDE.md` mục 2.2).

## Phần C: lọc theo chi nhánh và RLS
 
Bảng Phần C (`results/branch.csv`):
 
| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | `post-filter` | 0,385 | 0,3647 | 1,01 | 0 | HNSW index scan |
| 1 (9,78%) | `iterative-strict` | 1,000 | 0,9180 | 2,03 | 0 | HNSW index scan |
| 1 (9,78%) | `iterative-relaxed` | 1,000 | 0,9267 | 1,18 | 0 | HNSW index scan |
| 1 (9,78%) | `exact-btree` | 1,000 | 1,0000 | 15,21 | 0 | btree bitmap + sort |
| 1 (9,78%) | `rls` | 0,385 | 0,3647 | 1,87 | 0 | HNSW index scan |
| 1 (9,78%) | `rls-iterative` | 1,000 | 0,9180 | 2,37 | 0 | HNSW index scan |
| 1 (9,78%) | `qdrant` | 1,000 | 1,0000 | 3,71 | 0 | filtered HNSW, 17 605 điểm khớp |
| 18 (1,04%) | `post-filter` | 0,046 | 0,0450 | 1,99 | 0 | HNSW index scan |
| 18 (1,04%) | `iterative-strict` | 1,000 | 0,9087 | 8,21 | 0 | HNSW index scan |
| 18 (1,04%) | `iterative-relaxed` | 1,000 | 0,9420 | 7,81 | 0 | HNSW index scan |
| 18 (1,04%) | `exact-btree` | 1,000 | 1,0000 | 2,61 | 0 | btree bitmap + sort |
| 18 (1,04%) | `rls` | 0,046 | 0,0450 | 1,61 | 0 | HNSW index scan |
| 18 (1,04%) | `rls-iterative` | 1,000 | 0,9087 | 10,08 | 0 | HNSW index scan |
| 18 (1,04%) | `qdrant` | 1,000 | 1,0000 | 3,21 | 0 | payload-index scan (exact), 1 864 điểm khớp |
| 95 (0,20%) | `post-filter` | 1,000 | 1,0000 | 0,99 | 0 | btree bitmap + sort |
| 95 (0,20%) | `iterative-strict` | 1,000 | 1,0000 | 0,81 | 0 | btree bitmap + sort |
| 95 (0,20%) | `iterative-relaxed` | 1,000 | 1,0000 | 1,12 | 0 | btree bitmap + sort |
| 95 (0,20%) | `exact-btree` | 1,000 | 1,0000 | 0,89 | 0 | btree bitmap + sort |
| 95 (0,20%) | `rls` | 1,000 | 1,0000 | 3,67 | 0 | btree bitmap + sort |
| 95 (0,20%) | `rls-iterative` | 1,000 | 1,0000 | 2,52 | 0 | btree bitmap + sort |
| 95 (0,20%) | `qdrant` | 1,000 | 1,0000 | 2,36 | 0 | payload-index scan (exact), 358 điểm khớp |
 
(`ef_search=40`, k=10, 300 truy vấn, 1 client; p99 chỉ chạy một lần nên dao động chưa được đo.)
 
- **C1.** `post-filter` và `rls` lấy tối đa `ef_search` = 40 ứng viên từ HNSW rồi lọc theo chi nhánh, nên fill kỳ vọng = 40 × tỉ lệ / k: chi nhánh 1 là 40 × 0,0978 = 3,9 dòng, tức 0,391 (đo 0,385); chi nhánh 18 là 40 × 0,0104 = 0,42 dòng, tức 0,042 (đo 0,046) (`results/branch.csv`). Hai số đo sát công thức; chi nhánh 18 nhỉnh hơn một chút, có thể vì điểm của một chi nhánh không rải đều trong đồ thị (chưa kiểm). Ở chi nhánh 95 công thức cho 0,008 nhưng đo được 1,000, vì planner bỏ HNSW và dùng btree (C2), nên công thức chỉ đúng khi plan là `HNSW index scan`. Giao dịch viên chi nhánh 1% sẽ thấy trung bình 0,046 × 10 ≈ 0,5 giao dịch tương tự thay vì 10, thường là màn hình trống và không có lỗi nào. Kiểm thử chỉ đếm dòng lạ vẫn đạt (`foreign_rows` = 0 ở cả hai chế độ), nên cần thêm kiểm tra số dòng trả về bằng k khi chi nhánh có đủ dòng (fill = 1,00) và recall lấy mẫu so với `exact-btree`.
- **C2.** Ở chi nhánh 95 (0,2%, khoảng 360 dòng) planner chọn `btree bitmap + sort` cho mọi chế độ Postgres, tức không dùng HNSW mà đọc hết dòng của chi nhánh rồi tính khoảng cách chính xác, nên recall 1,0000 và fill 1,0 (`results/branch.csv`). Chi phí `exact-btree` tăng theo số dòng khớp nhưng chậm hơn tỉ lệ, vì có chi phí cố định: p99 = 15,21 ms ở chi nhánh 1 (17 605 dòng), 2,61 ms ở chi nhánh 18 (1 864 dòng), 0,89 ms ở chi nhánh 95 (358 dòng); 5,8 lần ứng với 9,4 lần số dòng giữa hai chi nhánh đầu. Luật đề xuất, tính theo số dòng khớp chứ không theo phần trăm: quét btree chính xác khi số dòng khớp nhỏ (chi nhánh 18: 2,61 ms so với 7,81–8,21 ms của iterative, recall 1,0 so với 0,91–0,94); HNSW cộng `iterative_scan` khi lớn (chi nhánh 1: 1,18–2,03 ms, recall 0,92–0,93, so với 15,21 ms); không dùng `post-filter` hoặc `rls` trần ở cỡ này (fill 0,385 và 0,046). Ngưỡng cụ thể chỉ biết nằm giữa 1 864 và 17 605 dòng, tôi chọn khoảng 2 500 theo cỡ ngưỡng của Qdrant (C5); số đo chưa xác định điểm chuyển, chỉ xác nhận hai phía của nó, và tất cả đến từ một lần đo.
- **C3.** `iterative-relaxed` đổi thứ tự kết quả chặt chẽ lấy tốc độ và recall: ở chi nhánh 1, recall 0,9267 so với 0,9180 và p99 1,18 so với 2,03 ms (nhanh 1,7 lần); ở chi nhánh 18, recall 0,9420 so với 0,9087 và p99 7,81 so với 8,21 ms (`results/branch.csv`). Chênh p99 đều dưới 2 lần và `branch` chỉ chạy một lần (không có dao động đo, cùng cỡ nhiễu 21% ở B2), nên chưa kết luận được; chênh recall 0,9–3,3 điểm cũng chỉ là một lần đo. `strict_order` trả đúng thứ tự khoảng cách, còn `relaxed_order` có thể trả lệch thứ tự nhẹ, nên truy vấn phải sắp xếp lại bên ngoài bằng CTE `MATERIALIZED` rồi `ORDER BY` và `LIMIT k` (`docs/GUIDE.md` mục 2.3). Nếu quên, kết quả ra sai thứ tự và `LIMIT` có thể cắt mất hàng xóm gần hơn (cơ chế theo tài liệu, chưa thử).
- **C4.** Kết quả `leak` (`results/leak-*.json`):
 
| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | thấy đúng 1 864 dòng của chi nhánh 18 (đã đặt ngữ cảnh), đây là mẫu chuẩn để so sánh |
| analyst, quên đặt branch | 0 | 0 | không đặt branch thì policy không khớp dòng nào, nên lỗi quên cấu hình hiện ra là trống chứ không lộ dữ liệu |
| pool: request trước `SET` (session), request sau quên | 17 605 | 17 605 | `SET` ở mức session còn trên connection được pool tái dùng, nên request sau thấy toàn bộ 17 605 dòng của chi nhánh trước |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | view chạy bằng quyền chủ view (superuser) nên RLS không được áp, lộ gần như cả bảng |
| view `security_invoker=true` | 1 864 | 0 | bật `security_invoker` thì RLS áp theo người gọi, chỉ còn 1 864 dòng của chi nhánh |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | hàm chạy bằng quyền chủ hàm nên top-10 lấy trên cả ngân hàng, 8 trong 10 dòng là của chi nhánh khác |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | hàm chạy bằng quyền người gọi hết rò, nhưng chỉ còn 2 trong 10 dòng vì lọc sau top-k (lỗi fill của C1 xuất hiện lại) |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | role này bỏ qua RLS có chủ đích cho ETL, nên thấy toàn bộ bảng; chỉ chấp nhận khi nằm trong danh sách audit |
 
  (Nguồn: `results/leak-20261207-192724.json`; cột "ý nghĩa" tôi diễn đạt lại.)
 
  Cách sửa và kiểm thử CI cho bốn đường lách (`docs/GUIDE.md` mục 2.4); mọi kiểm thử còn phải kiểm số dòng bằng k, không chỉ đếm dòng lạ:
  1. **Connection pool:** dùng `SET LOCAL` hoặc `set_config(..., true)` trong transaction (như chế độ `rls`), không dùng `SET` mức session, và `DISCARD ALL` khi trả connection. CI: hai request nối tiếp trên cùng một connection, request A đặt chi nhánh 1, request B không đặt gì; kỳ vọng B thấy 0 dòng, và nếu B thấy dòng của chi nhánh 1 thì hỏng; thêm kiểm tra mã nguồn cấm `SET app.branch_id` không có `LOCAL`.
  2. **View thường:** tạo view với `security_invoker=true` và không để superuser hay `BYPASSRLS` làm chủ view. CI: truy vấn `pg_class.reloptions` của mọi view trên bảng có RLS phải có `security_invoker=true`; kiểm chức năng bằng `analyst` đặt chi nhánh 18, kỳ vọng 1 864 dòng và 0 dòng lạ.
  3. **`SECURITY DEFINER`:** mặc định `SECURITY INVOKER`; nếu bắt buộc dùng DEFINER thì chủ hàm không bypass RLS, cố định `search_path`, và hàm tự kiểm chi nhánh. CI: liệt kê hàm có `pg_proc.prosecdef = true` và so với danh sách được duyệt (rỗng là tốt nhất); gọi hàm top-k bằng `analyst` chi nhánh 18, kỳ vọng 0 dòng lạ và đủ k dòng (hàm INVOKER hiện chỉ trả 2 trong 10, nên hàm cần dùng iterative scan).
  4. **Role `BYPASSRLS`:** chỉ cấp cho tài khoản ETL, không dùng cho ứng dụng, ghi vào danh sách audit. CI: truy vấn `pg_roles` lấy mọi role có `rolbypassrls` hoặc `rolsuper`, so với danh sách cho phép cố định (ví dụ `etl_job` và quản trị); kiểm role ứng dụng `NOBYPASSRLS`, và các bảng có `relrowsecurity` và `relforcerowsecurity`.
- **C5.** Theo cột `plan` (`results/branch.csv`), Qdrant tính exact bằng quét payload index ở chi nhánh 18 (1 864 điểm khớp) và 95 (358 điểm), vì dưới `full_scan_threshold` ≈ 2 560; ở chi nhánh 1 (17 605 điểm) nó duyệt HNSW có lọc (xấp xỉ, dù recall đo được là 1,0000 trong một lần chạy). Đây cùng ý với luật ở C2: ít điểm khớp thì quét chính xác, nhiều thì dùng ANN; số đo chỉ xác nhận hai phía của ngưỡng (1 864 và 17 605 điểm), còn con số 2 500 ở C2 là tôi lấy theo cỡ ngưỡng của Qdrant, không phải suy ra từ số đo. Qdrant không có RLS nên cần một lớp bắt buộc: API gateway hoặc service riêng lấy `branch_id` từ JWT đã ký của người dùng và luôn chèn filter, chặn truy cập thẳng vào Qdrant (hoặc collection riêng mỗi chi nhánh, hoặc JWT có ràng buộc ở phía Qdrant nếu phiên bản hỗ trợ, chưa kiểm). Cái giá: cô lập nằm ở mã ứng dụng chứ không ở cơ sở dữ liệu, một lỗi gateway là rò chéo và cần bộ kiểm thử CI riêng cho lớp này; collection riêng cho 100 chi nhánh nhân số collection, index, bản sao lưu và giám sát lên 100 lần và làm truy vấn liên chi nhánh phải gom nhiều collection.

## Phần D: cuộc đua giờ cao điểm
 
Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-2A202603662-qd-int8-20261207-204054.json`: `qd-int8`, `--opt` mặc định, `--set ef=64`, QPS = 2237,3, p99 = 16,08 ms, recall@10 = 0,9526, ghost = 0, lỗi = 0, `slo_met = True`, 16 client, đây là lượt `race` 1/3 (`results/race-attempts.csv`). Cấu hình trong `submission/race-config.json` khớp dòng này.
 
Các lượt dượt `churn` trước đó (`results/churn-qd-int8-*.json`, 8 client):
 
| `ef` | QPS | p99 (ms) | recall | insert lag p99 (s) | erasure lag p99 (s) |
|---:|---:|---:|---:|---:|---:|
| 32 | 2528,0 | 7,35 | 0,9101 | 0,095 | 0,081 |
| 32 | 2167,9 | 8,31 | 0,9082 | 0,094 | 0,079 |
| 48 | 1735,6 | 15,01 | 0,9375 | 0,315 | 0,315 |
| 48 | 2057,3 | 8,26 | 0,9345 | 0,134 | 0,184 |
| 64 | 2052,8 | 7,75 | 0,9513 | 0,095 | 0,081 |
| 64 | 2015,8 | 8,06 | 0,9519 | 0,093 | 0,073 |
 
`insert_lag_p99_s`: 0,104 · `erasure_lag_p99_s`: 0,094 · `write_ratio`: 0,996 (insert 2 995/3 000, xoá 239/240 khách, 656 dòng)
 
Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. **Engine `qd-int8`, nhờ độ trễ ở tải đồng thời, ở cùng recall.** Ở recall ≥ 0,90 thấp nhất `qd-int8` 2 851,4 QPS so với 3 012,5 của `pg-hnsw` (−5,3%, trong nhiễu 21% của B2), nên chênh đó không đáng dựa vào (`results/sweep.csv`). Ở cùng recall khoảng 0,95 (8 client): `qd-int8` `ef=64` (recall 0,9487) đạt 2 637,5–3 230,2 QPS và p99 = 4,54–5,44 ms qua bốn lần đo, so với `pg-hnsw` `ef_search=40` (recall 0,9549) 2 163,1 QPS và p99 = 7,45 ms (một lần đo): QPS cao hơn 22–49% (mức thấp nhất sát ngưỡng nhiễu) và p99 thấp hơn khoảng 27–39%. `ramp` 16 client cùng hướng (3 328,3 so với 2 107,8 QPS, p99 = 9,96 so với 18,16 ms; `results/ramp.csv`, dòng 13 và 6), nhưng hai bên dùng núm khác nhau (`ef=48` so với `ef_search=40`, recall không bằng nhau) nên mức +58% bị phóng đại. Cơ chế: `pg-hnsw` bão hoà CPU từ 8 client (srvCPU 3,89), còn `qd-int8` đầu gối ở 16–32 client (A3). `pg-vchordrq` thấp hơn khoảng 36% ở cùng recall và `pg-halfvec` không nhanh hơn (B1, B2).
2. **`ef=64`, vì cùng độ trễ nhưng có biên recall.** Ở `churn` 8 client (`results/churn-qd-int8-*.json`), `ef=32` cho recall 0,9101 và 0,9082 (chỉ hơn ngưỡng 0,90 khoảng 0,8 điểm), `ef=48` cho 0,9375 và 0,9345, `ef=64` cho 0,9513 và 0,9519 (race: 0,9526). QPS trung bình hai lượt là 2 348 (`ef=32`) so với 2 034 (`ef=64`), thấp hơn 13%, chưa vượt nhiễu 21% của B2, và p99 không có xu hướng rõ (7,35–8,31 ms ở cả `ef=32` và `ef=64`), nên tôi nhận thêm khoảng 4 điểm recall gần như không mất gì đo được. Biên này có ích vì giảng viên chạy lại trên máy khác, nơi recall sát ngưỡng có thể trượt (`docs/LAB.md` mục 8); chưa chạy `race` ở `ef=48` để kiểm.
3. **Biên với SLO nhỏ nhất là p99, và đã gần gấp đôi khi lên 16 client.** `race` cho p99 = 16,08 ms so với 25 ms (dùng 64% ngân sách), recall 0,9526 so với 0,90, nhưng p99 ở `churn` 8 client chỉ 8,06 ms (gấp 2,0 lần), khớp với `ramp` (5,43 ms ở 8 client lên 9,96 ms ở 16, gấp 1,8 lần) vì 16 client nằm đầu vùng đầu gối (A3); thêm client thì biên mất nhanh (ở 32 client `ramp` thuần đọc đã 20,56 ms, suy luận là có ghi/xoá sẽ sát hoặc vượt 25 ms). Giới hạn: QPS trong lượt race giảm từ 2 827,6 (giây 0) xuống 1 723,2 (giây 55), thấp hơn 39% (`results/race-2A202603662-qd-int8-20261207-204054.json`, `timeline_p99`), nên 2 237,3 là trung bình của một xu hướng giảm, và cuối lượt có 2 339 điểm mới chưa vào index (`live_rows` 97 339, `indexed` 95 000; giả thuyết là chúng làm chậm tìm kiếm, chưa kiểm); thêm vào đó closed loop đánh giá thấp đuôi (A1, A3) và chỉ có một lượt đo.
4. **Độ tươi và xoá không phải nút thắt.** Insert lag p99 = 0,104 s (so với 2 s, khoảng 5%), erasure lag p99 = 0,094 s, 0 ghost, ghi 2 995 trong 3 000 hồ sơ và xoá 239 trong 240 khách (656 dòng), `write_ratio` = 0,996 (`results/race-*.json`, `results/leaderboard.csv`); số dòng sống sau lượt khớp phép tính 95 000 + 2 995 − 656 = 97 339, nên không mất ghi hay xoá. Luật độ tươi 2 s tồn tại vì hồ sơ gian lận trong bộ nhớ già đi (B3d: tỉ lệ gian lận từ 0,00225 ở tuần 0 lên 0,02815 ở tuần 4, gấp khoảng 12,5 lần), và lag 0,1 s cho thấy ca gian lận mới vào bộ nhớ gần như tức thì. Cùng độ trễ cỡ 0,1 s so với thời hạn xoá 20 ngày (`docs/LAB.md` mục 9) thì nút thắt của yêu cầu xoá nằm ở quy trình chứ không ở kỹ thuật, nên tôi dồn biên cho recall và p99 (câu 2, 3). Qdrant dọn dữ liệu đã xoá bằng optimizer nền (`maintenance: optimizer (auto vacuum/merge)` trong `churn-*.json`); ghost bằng 0 cho thấy kết quả đã loại điểm xoá, còn việc dữ liệu biến mất vật lý khỏi đĩa tôi chưa đo.
5. **Lọc theo chi nhánh ủng hộ `qd-int8` về chất lượng ở chi nhánh nhỏ, nhưng chuyển rủi ro sang lớp ứng dụng.** `race` không đo lọc chi nhánh hay rò chéo (`docs/LAB.md` mục 8), nên bằng chứng nằm ở Phần C (`results/branch.csv`). So với đối thủ công bằng `rls-iterative` (fill 1,00 như Qdrant): ở chi nhánh 18 Qdrant có recall 1,0000 so với 0,9087 và p99 = 3,21 ms so với 10,08 ms (gần 3 lần); ở chi nhánh 1 recall 1,0000 so với 0,9180 nhưng p99 = 3,71 ms so với 2,37 ms (Qdrant chậm hơn, chênh dưới 2 lần nên chưa kết luận); ở chi nhánh 95 hai bên ngang nhau (2,36 so với 2,52 ms). Lợi thế của Qdrant vì thế là recall cao hơn 8–9 điểm và p99 thấp hơn ở chi nhánh cỡ 1%, do nó lọc ngay trong lúc duyệt đồ thị hoặc quét payload index (C5); so với `post-filter` và `rls` trần (fill 0,385 và 0,046) thì khác biệt lớn hơn nhiều nhưng đó là chế độ hỏng đã biết. Đổi lại Qdrant không có RLS, nên cô lập chi nhánh phụ thuộc gateway bắt buộc chèn filter (C5), một rủi ro mà tám phép thử `leak` của Postgres (C4) không bao phủ.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)
 
**Khuyến nghị:** Qdrant tách riêng cho bước tra vector, Postgres hiện có giữ dữ liệu gốc; chỉ lên production sau khi gateway cô lập chi nhánh qua kiểm thử và catch@1% được đo trên Qdrant. Dự phòng: pgvector với RLS (chưa chạy `churn`, `race`).
 
1. **Số đo:** p99 16,08 ms (ngân sách 25), 2 237,3 QPS, recall 0,9526: `qd-int8` `ef=64`, 16 client, ghi 50 hồ sơ/s, xoá 4 khách/s (`results/race-2A202603662-qd-int8-20261207-204054.json`). 2 851,4 QPS ở recall ≥ 0,90: `qd-int8` `ef=32`, 8 client (`results/sweep.csv`). catch@1% 0,8787 (exact 0,8915): HNSW m=16 `ef_search=10` trên Postgres và PaySim (`results/fraud.csv`), chưa đo trên Qdrant. Fill chi nhánh 1%: 1,00 (`results/branch.csv`).
2. **Cô lập chi nhánh:** gateway lấy `branch_id` từ JWT đã ký, luôn chèn filter, không mở Qdrant trực tiếp. Tám phép thử `leak` trên Postgres cho thấy bốn đường lách làm lộ 8/10 đến 178 136 dòng chi nhánh khác, và 0 sau khi sửa (`results/leak-20261207-192724.json`); gateway chưa có kiểm thử tương đương. Rủi ro còn lại: lỗi gateway là rò chéo; ở Postgres, lọc sau chỉ cho fill 0,046 (màn hình gần trống, không báo lỗi).
3. **Dữ liệu nhạy cảm và quyền xoá:** NĐ 13/2023 hết hiệu lực từ 01/01/2026; áp dụng Luật 91/2025/QH15 và NĐ 356/2025/NĐ-CP. Lịch sử giao dịch và thông tin thẻ là dữ liệu nhạy cảm (NĐ 356 Điều 4 khoản 1 điểm k, khoản 2). Tôi coi vector là dữ liệu cá nhân: dữ liệu mã hoá vẫn là dữ liệu cá nhân (Luật 91 Điều 12 khoản 1) và vector gắn `customer_id` nên không phải khử nhận dạng (Điều 2 khoản 1); cần pháp chế xác nhận. Xoá theo `customer_id` (Luật 91 Điều 14 khoản 1) phải thực hiện trong 20 ngày (NĐ 356 Điều 5 khoản 4), còn `erasure_lag_p99_s` = 0,094 s, nên nút thắt là quy trình. Ngoại lệ giữ hồ sơ: Điều 14 khoản 2 (Điều 19 khoản 1 điểm b; thời hạn lưu do luật chuyên ngành, chưa đọc); khi đó vector nằm ở kho hạn chế quyền, tách khỏi chỉ mục tra cứu, và thông báo chủ thể (khoản 5). 0 ghost chưa chứng minh xoá an toàn (khoản 3): việc optimizer dọn đĩa và hết hạn bản sao lưu chưa đo.
4. **Vận hành theo TT 09/2020/TT-NHNN**: cấp tối thiểu 3 vì phục vụ khách hàng 24/7 (Điều 5 khoản 4 điểm c), cấp 4 nếu từ 10 triệu khách (khoản 5 điểm b). Giao dịch gốc là thông tin cá nhân (Điều 4 khoản 3); tôi xếp vector là thông tin bí mật vì ngân hàng quy định hạn chế tiếp cận bộ nhớ này (khoản 4), nên mã hoá khi lưu (Điều 8 khoản 3). Sao lưu tự động 24 giờ, thử khôi phục hằng năm (Điều 22); log 3 tháng trực tuyến, 1 năm sao lưu (Điều 26); tài khoản dịch vụ và quản trị có người chịu trách nhiệm (Điều 28). Thêm Qdrant phải làm thêm: tài liệu thiết kế và báo cáo kiểm thử (Điều 37), phương án khôi phục (Điều 41), kiểm tra an toàn (Điều 42), và lặp lại các mục trên.
5. **Rollback:** giữ collection cũ song song, gateway trỏ bằng alias; quay lại là đổi alias (chưa thử, ước vài giây). Dựng lại thì build 10,0 s và nạp 12,4 s cho 95 000 vector (`results/state.json`), quy mô thật lớn hơn nhiều. Kích hoạt khi catch@1% giảm vượt dao động giữa các lần build, 1,5–4,4 điểm (B3b); đây là phương án khôi phục theo Điều 41.
6. **Giới hạn của bằng chứng:** PaySim mô phỏng, Cohere chỉ là proxy độ khó; 100 000 vector nằm gọn trong RAM; closed loop đánh giá thấp đuôi; QPS giảm 39% trong lượt đua (2 827,6 xuống 1 723,2) nên 2 237,3 chưa bền; một máy WSL2, nhiễu QPS khoảng 21%; pháp lý lấy từ tóm tắt của lab, chưa qua pháp chế.

## Ghi chú dùng AI

Công cụ: Claude Code (mô hình Claude Sonnet 5.5, Anthropic) trong VS Code.

- **Dùng vào việc:** (1) dựng môi trường: xử lý lỗi cổng 55433 do Windows giữ chỗ, Smart App Control chặn pandas trên Windows nên chạy `lab.py` trong WSL2 (cài gói offline); (2) chạy các lệnh `lab.py` theo yêu cầu của tôi (`prepare`, `fraud`, `build`, `ramp`, `sweep`, `plot`, `branch`, `leak`, `churn`, một lượt `race`); (3) chép số đo từ `results/` vào các bảng trong báo cáo; (4) gợi ý hướng suy nghĩ cho từng câu và rà soát nháp của tôi: tính lại số từ `results/*.csv` và `*.json`, đối chiếu điều khoản với `docs/LEGAL_NOTES.md`.
- **Không dùng AI để:** viết lập luận, câu trả lời A1–E, memo Phần E hay chọn cấu hình đua; các phần này do tôi viết. Cấu hình `qd-int8`, `ef=64` do tôi chọn sau các lượt `churn`.
- **Cách kiểm lại:** mọi con số trong báo cáo có đường dẫn đến `results/`; số được tính lại từ tệp gốc trong các lượt rà soát; điều khoản pháp lý chỉ dẫn trong phạm vi `docs/LEGAL_NOTES.md`, chưa qua pháp chế và chưa đối chiếu văn bản sửa đổi của TT 09/2020. Không đưa dữ liệu khách hàng thật, key hay token vào prompt.
