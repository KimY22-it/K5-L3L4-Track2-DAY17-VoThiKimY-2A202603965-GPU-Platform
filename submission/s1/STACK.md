# Stack GPU · Lab 17

```text
NVIDIA Tesla T4 · 15.360 MiB · compute capability 7.5 (sm_75)
  → Driver NVIDIA 580.178.04 trên Linux
  → CUDA 13.0 và cuDNN 9.27.0
  → PyTorch 2.11.0+cu130 trên Python 3.13.16
  → Pipeline phân loại ảnh của S1
```

PyTorch báo `cuda_available: true`. Thông tin stack lấy từ lần kiểm tra môi trường GPU. [env.json](../../results/env.json)

1. Nếu CUDA runtime của wheel yêu cầu driver mới hơn driver đang chạy, CUDA có thể lỗi khi khởi tạo với thông báo như `CUDA driver version is insufficient for CUDA runtime version`. Đây là vấn đề tương thích giữa CUDA runtime và driver NVIDIA.
2. Tesla T4 chạy mã cho kiến trúc `sm_75`. Nếu image chỉ có kernel biên dịch cho `sm_90`, và không có mã tương thích với T4, kernel có thể lỗi `no kernel image is available for execution on the device` khi được gọi.
