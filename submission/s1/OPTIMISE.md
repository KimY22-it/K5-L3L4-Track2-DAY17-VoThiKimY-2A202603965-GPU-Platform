# Tối ưu pipeline GPU · Đang đo

## Baseline

| Chỉ số | Tag `baseline` |
|---|---:|
| Train throughput | 719,75 ảnh/s |
| Loss trung bình cuối lượt train | 1,8560 |
| Inference throughput | 1.773,83 ảnh/s |
| p95 inference theo benchmark | 4,27 ms |
| Cold start trong benchmark | 0,178 s |

Profile ghi trung bình 6,18 ms chờ dữ liệu và 16,51 ms compute. Compute chiếm khoảng 73% tổng hai hạng mục đã ghi, vì vậy phép thử đầu tiên tập trung vào phần tính toán train. Vẫn còn chi phí chờ đầu vào đáng kể để kiểm tra ở một lượt riêng. [Benchmark baseline](../../results/s1/bench_baseline.json) · [Profile baseline](../../results/s1/profile_baseline_summary.json)

## AMP cho train

Giả thuyết là autocast FP16 có thể giảm thời gian tính toán train trên T4. `train_one_epoch` dùng autocast và GradScaler trên CUDA. Khi có kết quả, so sánh train ảnh/s và loss cuối lượt với baseline, đồng thời kiểm tra trạng thái hợp lệ và agreement theo benchmark. Batch và loader cần giữ cùng cấu hình để đọc tác động của AMP.

Kết quả AMP đang chờ đo. Mục này sẽ bổ sung số trước/sau cho từng tag và giải thích một thay đổi không mang lại cải thiện dựa trên số đo.
