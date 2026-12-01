# CP3 · So sánh các cách thực thi trên laptop

Đo trên Windows 11, Python 3.13.17 với 16 CPU logic. Matrix dùng 8 worker theo dự đoán đã commit ở `34b3316`. Lượt đầu chạy được 8/12 ô. Ba ô processes vướng lỗi pickle của lambda cục bộ, còn W3 async báo `NotImplementedError`. Sau khi chuyển hàm gọi task lên cấp module và giới hạn concurrency của async bằng semaphore, cả 12 ô chạy được. Demo spawn cũng chạy thành công sau khi đưa phần tạo pool vào guard `__main__`.

## Dự đoán và số đo

Mỗi ô ghi **dự đoán → đo được**, theo hệ số tăng tốc `T_sequential / T_mode` của cùng workload. Thời gian mốc lấy từ lượt matrix cuối. [Dự đoán](predictions.yaml) · [Số đo matrix](../../results/s2/matrix.json)

| Workload | Tuần tự | Threads | Processes | Async |
|---|---:|---:|---:|---:|
| W1 · Tính tuyến Python | 2,09 s | 0,95 → 0,94× | 4,00 → 2,55× | 1,00 → 0,97× |
| W2 · SHA-256 | 1,39 s | 4,00 → 7,67× | 3,00 → 1,93× | 1,00 → 0,98× |
| W3 · Socket I/O | 7,11 s | 7,00 → 7,96× | 5,00 → 4,90× | 7,00 → 8,10× |

- **W1.** Threads gần dự đoán và chậm hơn tuần tự nhẹ vì các vòng lặp Python tranh GIL. Processes đạt mức tăng thấp hơn kỳ vọng. Matrix có 16 tác vụ và tính cả thời gian khởi động, điều phối và đóng pool. Async gần 1× vì mỗi coroutine thực hiện phép tính đồng bộ.
- **W2.** Threads đạt gần mức 8× vì `hashlib` nhả GIL khi băm khối lớn, cho phép nhiều luồng chạy mã C cùng lúc. Dự đoán 4× thấp hơn thực tế ở lần đo này. Processes mất khoảng 0,72 s, so với 0,18 s của threads. Thời gian tạo và điều phối pool là một giả thuyết cho chênh lệch, vì phép đo chưa tách từng thành phần. Async gần 1× do các lời gọi băm vẫn đồng bộ.
- **W3.** Threads và async đều cao hơn mức dự đoán 7× và gần 8× vì nhiều yêu cầu có thể chờ phản hồi socket đồng thời. Kết quả 8,10× đến từ tỷ số thời gian của hai lượt chạy. Sai khác nhỏ quanh 8× có thể do biến thiên thời gian I/O. Processes gần dự đoán 5×, với thời gian chạy bao gồm cả khởi động pool.

## Scaling W1 và fit Amdahl

Lấy thời gian chạy bằng **một process** làm mốc, tính `S(n) = T₁ / Tₙ` và hiệu suất `S(n)/n`. [Số đo scaling](../../results/s2/scale_w1_processes.json)

| Process | Thời gian (s) | S(n) | Hiệu suất |
|---:|---:|---:|---:|
| 1 | 2,406 | 1,00× | 100% |
| 2 | 1,441 | 1,67× | 83% |
| 4 | 1,087 | 2,21× | 55% |
| 8 | 0,650 | 3,70× | 46% |

Từ mô hình `Tₙ/T₁ = s + (1−s)/n`, đặt `x = 1−1/n` và `y = Tₙ/T₁−1/n`. Bình phương tối thiểu qua gốc với `n = 2, 4, 8` cho `s = Σ(xy)/Σ(x²) = 0,2078`. Mô hình quy khoảng **20,8%** thời gian chuẩn hóa cho phần tuần tự hiệu dụng. Giá trị này gộp ảnh hưởng của các chi phí trong phép đo, gồm khởi động, truyền tác vụ và thu kết quả. Hiệu suất giảm từ 83% ở 2 process xuống 46% ở 8 process. Fit dựa trên một lượt đo ở mỗi mức nên độ ổn định của `s` chưa được đánh giá.

## CP4 · Chia kiện theo ID

Mỗi worker nhận cùng danh sách kiện và dùng BLAKE2b trên toàn bộ ID để tính rank. Digest giống nhau giữa các process, còn ID đầy đủ phân tán kiện của mỗi kho lên nhiều worker. Cách cũ dùng `hash()` trên chuỗi có thể đổi kết quả giữa các process spawn, và khóa chỉ gồm mã kho có thể dồn phần lớn kiện vào một rank.

Bốn rank nhận 1.525, 1.447, 1.481 và 1.547 kiện. Cả 6.000 kiện được xử lý đúng một lần, với 0 kiện trùng và 0 kiện mất. Tỷ lệ lệch tải là `1547 / (6000/4) = 1,0313×`, dưới ngưỡng 1,25×. [Kết quả shard](../../results/s2/shard.json)

## CP4 · Autoscale theo CPU và hàng đợi

Hai policy chạy trên cùng seed 1666, cùng trace 90 giây, với công suất 8 tác vụ/giây cho mỗi worker Ready. Lượt chạy cuối dùng cold start 0,2589 s từ benchmark `infer_fp16` trên Tesla T4. Lượt fixture 20 s được lưu trong commit `d95e383`. Cả hai phục vụ đủ 1.908 tác vụ sau khi hàng đợi được xử lý hết. [Export S1](../../results/s1.json) · [CPU](../../results/s2/autoscale_cpu_sim.json) · [Queue](../../results/s2/autoscale_queue_sim.json) · [Bản export](../../results/s2.json)

| Chỉ số | CPU | Queue |
|---|---:|---:|
| p95 chờ trong hàng đợi | 157 s | 2 s |
| Tỷ lệ tác vụ chờ quá SLO 2 s | 93,34% | 0% |
| Worker-giây | 240 | 410 |
| Tổng giây chờ vượt SLO, cộng qua các tác vụ | 146.251 | 0 |
| Chi phí mô phỏng | 29.490,2 | 410,0 |
| Số lần đổi quy mô | 0 | 12 |

Trong mô phỏng, một worker I/O bận hết công suất chỉ dùng khoảng 15% CPU, thấp hơn mục tiêu 60% của policy CPU. Vì vậy policy này giữ một worker dù hàng đợi tăng. Policy queue dùng tốc độ thay đổi của backlog để ước lượng tải và lượng việc còn lại khi worker mới sẵn sàng. Worker đang khởi động được tính vào số worker đã yêu cầu, còn công suất xử lý hiện tại chỉ tính từ worker Ready. Khi hàng đợi rỗng, policy chờ ít nhất 15 giây hoặc một chu kỳ cold start, tùy mức nào dài hơn, rồi giảm dần mỗi lần một worker.

Queue dùng thêm 170 worker-giây và đưa p95 từ 157 xuống 2 s. Theo công thức `worker_seconds + 0,2 × late_task_seconds`, chi phí giảm khoảng 98,6%. Cả 1.908 tác vụ của policy queue được phục vụ trong ngưỡng chờ 2 s của replay này. Với cold start 20 s ở lượt fixture, p95 của queue là 9 s. Chênh lệch cho thấy kết quả mô phỏng nhạy với giả định cold start. Mô phỏng tiến theo bước 1 s nên con số 0,2589 s chỉ có tác dụng từ bước kế tiếp.
