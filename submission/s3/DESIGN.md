# LogiX-VN Parcel Vision

Thiết kế CP5 dùng benchmark GPU `infer_fp16` và replay S2 chạy với cold start từ cùng lượt benchmark.

## 1. Ứng dụng và tải

Nhân viên quét ảnh kiện tại điểm nhập kho để nhận nhãn phân loại cho bước phân luồng. Mỗi request tải một ảnh, kiểm tra và chuẩn hóa ảnh, gọi model, rồi trả nhãn và độ tin cậy. Giả định trạm thử tạo 1 ảnh/s và mở rộng lên 100 trạm tạo tối đa 100 ảnh/s lúc giao ca. Tải trung bình giả định 25 ảnh/s, nên tỷ lệ peak/trung bình là 4. SLO p95 đầu cuối là 250 ms để trả kết quả trong lượt quét.

## 2. Nút thắt và nguồn số liệu

Tầng ingest có thể nghẽn CPU khi giải mã hoặc resize ảnh. Tầng suy luận dùng GPU, kết hợp chờ I/O và gom batch. Tag `infer_fp16` trên T4 đạt 2.327,23 ảnh/s với batch 32 và cold start benchmark 0,2589 s. Cấu hình phục vụ dự kiến còn có HTTP, xử lý ảnh, batch có thời hạn và tranh chấp tài nguyên. Vì vậy sizing tạm dùng 100 ảnh/s mỗi GPU và cần kiểm chứng bằng load test đầu cuối. CP4 cho thấy policy queue đạt p95 chờ 2 s so với 157 s của policy CPU trong mô phỏng I/O với cold start 0,2589 s. Ở lượt fixture 20 s (commit `d95e383`), p95 của queue là 9 s. Kết quả đó hỗ trợ việc quan sát hàng đợi và dùng lịch giao ca để scale sớm. [S1 export](../../results/s1.json) · [S2 export](../../results/s2.json)

## 3. Sizing

Mọi ảnh qua cả hai tầng. Tính replica theo `ceil(λ / (X × ρ))` và số request đang trong tầng theo Little `L = λW`. Thời gian W là giả định trung bình, còn 250 ms là mục tiêu p95 đầu cuối.

| Tầng | X mỗi replica | ρ | Replica min / peak | W | L tại peak | λ × cold start |
|---|---:|---:|---:|---:|---:|---:|
| Ingest CPU | 80 ảnh/s | 70% | 1 / 2 | 25 ms | 2,5 | 500 ảnh trong 5 s |
| Inference GPU | 100 ảnh/s | 70% | 1 / 2 | 40 ms | 4 | 2.000 ảnh trong 20 s |

`λ × cold start` biểu diễn lượng ảnh đến trong khi replica mới khởi động. Mức 20 s là giả định ngân sách startup của pod gồm tải image, model và warm-up. Một GPU giữ mục tiêu 70 ảnh/s, nên tại peak 100 ảnh/s phần vượt mục tiêu có thể lên tới 600 ảnh trong 20 s. Vì vậy cần đặt sẵn replica thứ hai trước giờ giao ca và giới hạn thời gian chờ thay vì cấp hàng đợi đủ chứa 600 ảnh. Nếu peak tăng lên 150 ảnh/s, sizing tăng thành 3 ingest và 3 GPU.

## 4. Kiến trúc

```mermaid
flowchart LR
  A[Trạm nhập kho] --> B[Deployment ingest CPU]
  B --> C[Hàng đợi có giới hạn]
  C --> D[Service inference]
  D --> E[Deployment inference T4]
  E --> B
  B --> A
  M[Chỉ số hàng đợi và lịch giao ca] -.-> E
```

Ingest scale theo số request đồng thời. Bộ điều khiển inference dùng độ sâu và tuổi yêu cầu già nhất để điều chỉnh replica. Lịch giao ca đặt trước mức replica peak đủ sớm để pod Ready. CPU ở tầng inference có thể thấp khi yêu cầu chờ GPU, nên tín hiệu scale lấy trực tiếp từ hàng đợi. Thiết kế dự trù ngân sách chờ 120 ms và cần load test ở 25, 100 và 150 ảnh/s để kiểm tra p95, lỗi và thời gian pod Ready.

## 5. GPU và chia sẻ

Dùng Tesla T4 vì benchmark baseline chạy trên T4. Mỗi pod yêu cầu một GPU riêng, với tối thiểu một GPU ngoài giờ và hai GPU giờ cao điểm. GPU riêng giúp tránh biến động do workload khác tranh thời gian GPU và bộ nhớ. Giả định cấp quota hai GPU cho namespace phục vụ, nâng tạm lên ba và có sẵn GPU thứ ba khi rollout dùng `maxSurge: 1`. Nếu dùng chung cụm với batch job, quota Kueue dành cho workload batch được quản lý riêng và giữ đủ GPU vật lý cho serving trong giờ cao điểm.

## 6. Manifest

Hai manifest đặt cấu hình peak cho tầng inference và Service nội bộ. Khi triển khai, cần image phục vụ thực, node T4 có nhãn `accelerator=tesla-t4` và NVIDIA device plugin. Endpoint `/readyz` chỉ trả HTTP 200 sau khi model được tải lên GPU và warm-up chạy xong. Startup probe dùng cùng điều kiện, với ngân sách khoảng 60 s. Bộ điều khiển scale và lịch giao ca là phần triển khai bổ sung. [Deployment](manifests/inference-deployment.yaml) · [Service](manifests/inference-service.yaml)

## 7. Khi hệ thống gặp lỗi

| Tình huống | Phát hiện | Phản ứng |
|---|---|---|
| Ảnh cực lớn hoặc hỏng làm ingest chậm | p95 giải mã và tỷ lệ ảnh lỗi theo trạm | Giới hạn byte và kích thước ảnh, trả lỗi 4xx cho ảnh không hợp lệ |
| Giao ca chồng nhau, hàng đợi tăng nhanh | Tuổi request già nhất vượt 120 ms | Scale sớm theo lịch, trả 429 khi hàng đợi đầy để trạm gửi lại có giãn cách |
| Model mới warm-up lỗi hoặc hết VRAM | Startup probe không đạt, rollout dừng tiến triển | Giữ pod Ready cũ và rollback image |

## 8. Chi phí và phương án rẻ hơn

Giả định chi phí GPU 0,50 USD/GPU-giờ. Ở mức min và peak suốt ngày, chi phí GPU lần lượt là 24 GPU-giờ (12 USD) và 48 GPU-giờ (24 USD). Tại peak 100 ảnh/s, hai GPU tốn `(2 × 0,50)/(100 × 3.600) × 1.000 ≈ 0,00278 USD` cho 1.000 request, tính riêng GPU.

Có thể cache kết quả theo hash ảnh, phiên bản model và cấu hình tiền xử lý. Nếu cache hit 40% lúc peak thì GPU còn nhận 60 ảnh/s, đủ chạy một GPU ở mục tiêu 70%. Chi phí GPU lúc peak còn khoảng 0,00139 USD/1.000 request. Mốc để giữ một GPU tại tải 100 ảnh/s là hit rate ít nhất 30%. Cache tốn bộ nhớ và có thể mất hiệu quả khi đổi model hoặc nguồn ảnh. Khi hit rate xuống thấp, cần giữ hoặc khởi động sớm GPU thứ hai để bảo vệ SLO.
