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

(Nguồn: `results/sweep.csv`; QPS đo ở 8 client. Chưa đo `pg-halfvec`.)

VectorChord so với HNSW (thời gian build và cái giá phải trả): _(điền)_. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `qd-int8`, `ef=64`, 8 client; cộng lần đầu trong sweep là 4 lần đo): QPS = 2637,5 (sweep), 3230,2, 2796,4, 2821,5; recall = 0,9487 ở cả bốn lần (`results/sweep.csv`). Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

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

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: _(điền)_
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: _(điền)_
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: _(điền)_
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: _(điền)_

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

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | đường an toàn |
| analyst, quên đặt branch | 0 | 0 | fail-closed: không có ngữ cảnh thì 0 dòng |
| pool: request trước `SET` (session), request sau quên | 17 605 | 17 605 | rò chéo: ngữ cảnh của request trước còn trên connection |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | view chạy bằng quyền owner nên bỏ qua RLS |
| view `security_invoker=true` | 1 864 | 0 | sửa: view chạy bằng quyền người gọi |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | hàm chạy bằng quyền owner nên trả top-k toàn ngân hàng |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | sửa: mặc định INVOKER |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit |

  (Nguồn: `results/leak-20261207-192724.json`; cột "ý nghĩa" chép từ ghi chú của chính phép thử.)

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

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
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_
