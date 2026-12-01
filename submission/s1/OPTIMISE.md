# Tối ưu pipeline GPU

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

## So sánh từng lượt

| Tag | Train (ảnh/s) | Loss cuối lượt | Inference (ảnh/s) | Agreement |
|---|---:|---:|---:|---:|
| `baseline` | 719,75 | 1,8560 | 1.773,83 | 100% |
| `amp_train` | 799,92 | 1,9533 | 1.658,49 | 100% |
| `infer_batch32` | 829,49 | 1,9533 | 2.156,24 | 100% |
| `infer_fp16` | 816,08 | 1,9533 | 2.327,23 | 100% |

- **AMP train** (`3f8317f`) tăng train throughput khoảng 11,1%. Loss cuối lượt tăng 5,2%, trong giới hạn 15% của bộ tự kiểm. Inference giảm 6,5% trong lần đo này. AMP ở tag này chỉ đổi đường train, nên chênh lệch inference chưa cho biết nguyên nhân. [Benchmark AMP train](../../results/s1/bench_amp_train.json)
- **Batch inference 32** (`14c7a13`) tăng batch từ 16 lên 32 để xử lý nhiều ảnh hơn mỗi lượt gọi model. Throughput tăng khoảng 30,0% so với tag liền trước. [Benchmark batch 32](../../results/s1/bench_infer_batch32.json)
- **FP16 inference** (`5e501c5`) bật autocast cho inference với batch 32 để thử tăng throughput GPU. Kết quả cao hơn tag liền trước khoảng 7,9% và đạt **1,31×** baseline, với p95 **4,05 ms** và agreement **100%**. Đây là tag được export để làm đầu vào S2/S3, với cold start **0,2589 s**. [Benchmark FP16 inference](../../results/s1/bench_infer_fp16.json) · [Export S1](../../results/s1.json)
