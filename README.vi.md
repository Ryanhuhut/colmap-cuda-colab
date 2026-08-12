# COLMAP 3.13.0 có CUDA — gói dùng lại cho Google Colab

[English version → README.md](README.md)

Gói `.tar.gz` tự chứa, giải nén là chạy. Dựng ra để thay cho `apt install colmap`
trên Colab — bản `apt` **không kèm CUDA**, nên bước ghép ảnh chạy bằng CPU và
rất chậm (320 ảnh: hơn 3 giờ chưa xong, trong khi GPU T4 nằm không).

> ### Kho này chỉ là một mảnh
>
> Đây là **gói COLMAP** — nguyên liệu thô. Nếu bạn muốn cả quy trình đầy đủ đi từ
> thư mục ảnh tới mô hình 3D xem được, gồm notebook Colab và app máy tính có giao
> diện, thì sang đây:
>
> ## → **[img-3dpl](https://github.com/Ryanhuhut/img-3dpl)** — image to 3D pipeline
>
> *Quy trình đầy đủ, chạy được trên máy không có card đồ hoạ nào.*
> [English](https://github.com/Ryanhuhut/img-3dpl/blob/main/README.md) ·
> [Tiếng Việt](https://github.com/Ryanhuhut/img-3dpl/blob/main/README.vi.md)

## Tải trực tiếp

Bản mới nhất, luôn trỏ đúng bản cuối cùng:

```
https://github.com/Ryanhuhut/colmap-cuda-colab/releases/latest/download/colmap-3.13.0-cuda12.2-ubuntu2204-sm75.tar.gz
```

Bản ghim theo phiên bản, dùng khi cần chắc chắn lấy đúng bản này về sau:

```
https://github.com/Ryanhuhut/colmap-cuda-colab/releases/download/v3.13.0-cuda12.2-sm75/colmap-3.13.0-cuda12.2-ubuntu2204-sm75.tar.gz
```

Nặng 46MB (47.654.853 byte).

```
SHA256: 6c72e8535a780198ce5e56af01d9aac4447de32051cffa9a773733ebcd9ac317
```

## Dùng trên Colab

Dán vào một ô, chạy là xong:

```python
!wget -q https://github.com/Ryanhuhut/colmap-cuda-colab/releases/latest/download/colmap-3.13.0-cuda12.2-ubuntu2204-sm75.tar.gz -O /tmp/colmap.tar.gz
!tar -xzf /tmp/colmap.tar.gz -C /opt
import os; os.environ["PATH"] = "/opt/colmap-cuda/bin:" + os.environ["PATH"]
!nvidia-smi --query-gpu=name,driver_version --format=csv,noheader
!colmap -h | head -3
```

Dòng cuối phải in ra chữ **`with CUDA`**. Nếu không thấy, gói chưa nạp đúng.

Không cần `apt install` gì thêm, không cần `ldconfig`. Mọi thư viện đã nằm sẵn
trong gói, và file `colmap` được nhúng sẵn đường dẫn tìm chúng.

## Gói này là gì

| Thành phần | Phiên bản |
|---|---|
| COLMAP | 3.13.0 (commit `0b31f98`) |
| CUDA Toolkit | 12.2.140 |
| Kiến trúc GPU | `sm_75` — **chỉ NVIDIA T4** |
| Hệ nền build | Ubuntu 22.04.3 |
| Ceres Solver | 2.2.0 (tự build, liên kết tĩnh) |

### Toàn bộ thư viện có trong gói

Gói này nhét sẵn **79 thư viện** để Colab khỏi phải cài gì. Đây là những thứ
đáng kể, kèm phiên bản thật và giấy phép — bạn nên biết mình đang chạy cái gì:

| Thư viện | Phiên bản | Vai trò | Giấy phép |
|---|---|---|---|
| [COLMAP](https://github.com/colmap/colmap) | 3.13.0 | Dựng cấu trúc từ chuyển động | BSD |
| [CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit) | 12.2.140 | Chạy tính toán trên GPU | NVIDIA EULA |
| [Ceres Solver](https://github.com/ceres-solver/ceres-solver) | 2.2.0 | Tối ưu phi tuyến, tinh chỉnh mô hình | BSD |
| [Eigen](https://eigen.tuxfamily.org) | 3.4.0 | Đại số tuyến tính | MPL2 |
| [Boost](https://www.boost.org) | 1.74.0 | Đọc tham số dòng lệnh, đồ thị | Boost |
| [PoseLib](https://github.com/PoseLib/PoseLib) | `f119951` | Giải bài toán vị trí camera | BSD |
| [faiss](https://github.com/facebookresearch/faiss) | `36b7735` ([nhánh của ahojnnes](https://github.com/ahojnnes/faiss)) | Tìm hàng xóm gần nhất | MIT |
| [SuiteSparse](https://people.engr.tamu.edu/davis/suitesparse.html) | 5.10.1 | Giải hệ ma trận thưa | LGPL/GPL |
| [OpenBLAS](https://www.openblas.net) | 0.3.20 (bản `openmp`) | Đại số tuyến tính cơ bản | BSD |
| [LAPACK](https://www.netlib.org/lapack/) | 3.10.0 | Đại số tuyến tính bậc cao | BSD |
| [METIS](https://github.com/KarypisLab/METIS) | 5.1.0 | Chia nhỏ đồ thị | Apache 2.0 |
| [CGAL](https://www.cgal.org) | 5.4 | Hình học tính toán | GPL/LGPL |
| [FreeImage](https://freeimage.sourceforge.io) | 3.18.0 | Đọc ghi ảnh | FIPL/GPL |
| [glog](https://github.com/google/glog) | 0.4.0 | Ghi nhật ký | BSD |
| [gflags](https://github.com/gflags/gflags) | 2.2.2 | Xử lý cờ dòng lệnh | BSD |
| [SQLite](https://www.sqlite.org) | 3.37.2 | Lưu database đặc trưng và cặp ảnh | Phạm vi công cộng |

Kèm theo là các thư viện ảnh mà FreeImage kéo theo: libjpeg, libpng, libtiff,
libwebp, libraw, OpenEXR, JPEG-XR — cùng zlib, OpenSSL, libcurl và libgomp.

**Ba thứ cố ý KHÔNG nhét vào gói**, vì chúng phải đến từ chính máy đang chạy:
`libc`, `libstdc++`, và quan trọng nhất là **`libcuda.so.1`** — trình điều khiển
NVIDIA, bắt buộc lấy từ máy có GPU thật.

Danh sách đầy đủ cả 79 thư viện nằm trong `BUILD_INFO.txt` bên trong gói.

### Chạy được ở đâu

Đã thử thật trên container Ubuntu **22.04 và 24.04 sạch trơn**, không cài thêm gì:
cả hai đều chạy, không thiếu thư viện nào.

### Đo thật trên Colab

Bộ 320 ảnh JPEG 1200×1600, cùng một máy ảnh, chạy trên Colab bậc miễn phí
(Tesla T4, driver 580.82.07):

| Chạy ở đâu | Lệnh | Số cặp | Thời gian | Giây/cặp |
|---|---|---|---|---|
| Acer i3-1005G1, CPU | `sequential_matcher` | ~3.000 | 2.316 giây (38,6 phút) | 0,772 |
| **Colab T4, gói này** | `exhaustive_matcher` | **51.040** | **1.684 giây (28 phút)** | **0,033** |

Tính trên cùng một đơn vị công việc: **nhanh hơn khoảng 23 lần**.

Con số đó chưa nói hết. Điều đáng kể hơn là `exhaustive_matcher` chuyển từ
**bất khả thi** sang **làm được**:

```
Neu bat Acer chay exhaustive: 51.040 cap x 0,772 giay = ~10,9 gio
Colab T4 voi goi nay        :                            28 phut
```

Đừng so thẳng "38 phút so với 28 phút" rồi kết luận GPU chỉ hơn chút đỉnh — hai
bên làm khối lượng khác hẳn nhau. `sequential_matcher` mặc định chỉ so mỗi ảnh
với 10 ảnh lân cận (`--SequentialMatching.overlap 10`, `loop_detection` tắt),
còn `exhaustive_matcher` so tất cả 320 × 319 ÷ 2 = **51.040 cặp**, gấp 17 lần.

Ngoài chuyện nhanh hơn, `exhaustive` còn cho mô hình **tốt hơn**: `sequential`
giả định ảnh chụp theo thứ tự và chỉ ảnh gần nhau mới chồng lấn, nên với kiểu
quét vòng quanh vật thể nó bỏ sót chỗ khép vòng — lúc đi hết một vòng quay lại
điểm xuất phát. Bỏ sót chỗ đó thì mô hình bị trôi lệch.

### Gói này KHÔNG chữa được gì

Đo trên Acer i3-1005G1, toàn bộ quy trình 320 ảnh mất 2 giờ 34 phút:

| Chặng | Thời gian | GPU có giúp không |
|---|---|---|
| `feature_extractor` | 9,1 phút | Có |
| `sequential_matcher` | 38,6 phút | **Có, rất nhiều** |
| `mapper` | **105,1 phút** | **Không** |
| `image_undistorter` | 0,7 phút | — |

Nút thắt lớn nhất của cả quy trình là `mapper`, và **GPU không rút ngắn được nó**.
Dựng vị trí camera là bài toán tuần tự: thêm từng ảnh rồi tinh chỉnh lại toàn bộ,
không chia nhỏ cho hàng nghìn nhân GPU được.

Lưu ý: `--Mapper.ba_use_gpu` mặc định là `0` và **phải để nguyên như vậy** với gói
này — Ceres trong gói cố ý build không kèm CUDA.

Trên Colab bậc miễn phí (2 nhân) bước `mapper` còn có thể chậm hơn máy Acer 4 luồng.
Cách dùng hợp lý: ghép ảnh trên Colab để lấy tốc độ GPU, rồi cân nhắc chạy `mapper`
ở nơi có CPU khoẻ hơn.

Cài đặt gói trên Colab (tải + giải nén + sẵn sàng chạy): **7 giây**.

**Chỉ chạy trên GPU T4.** Nếu Colab cấp L4 hoặc A100 (bậc trả phí), gói này sẽ
báo lỗi kiến trúc. Khi đó build lại với `CUDA_ARCH="75;80;89"` trong
`02-build-colmap.sh`.

### Không có gì

- Không có giao diện đồ hoạ (`GUI_ENABLED=OFF`) — chỉ chạy dòng lệnh
- Không có OpenGL (`OPENGL_ENABLED=OFF`)
- Không có file `.a` và thư mục `include/` — không dùng để biên dịch phần mềm
  khác dựa trên COLMAP được

## Build lại thế nào

Cần: máy Linux có Docker, ~20GB đĩa trống. **Không cần GPU** — biên dịch chỉ cần
`nvcc`, thứ nằm sẵn trong image nền.

```bash
# 1. Image chứa công cụ biên dịch (~10 phút)
docker build -f Dockerfile.builder -t colmap-builder:cuda12.2-u2204 .
mkdir -p work

# 2. Tải sẵn PoseLib + faiss trên máy thật.
#    BẮT BUỘC làm bước này: nếu để CMake tự tải từ trong container thì rất dễ
#    timeout khi mạng tới GitHub chập chờn.
mkdir -p work/dl && cd work/dl
curl -L -o poselib.zip https://github.com/PoseLib/PoseLib/archive/f119951fca625133112acde48daffa5f20eba451.zip
curl -L -o faiss.zip   https://github.com/ahojnnes/faiss/archive/36b77353dc435383e0c23a709e7997a29d049041.zip
cd .. && unzip -q dl/poselib.zip && unzip -q dl/faiss.zip
mv PoseLib-* src-poselib && mv faiss-* src-faiss && cd ..

# 3. Ceres 2.2.0 (~7 phút)
docker run -i --rm -e JOBS=3 -v "$PWD/work:/work:z" \
    colmap-builder:cuda12.2-u2204 bash -s < 01-build-ceres.sh

# 4. COLMAP (~22 phút trên máy 4 luồng)
docker run -i --rm -e JOBS=3 -v "$PWD/work:/work:z" \
    colmap-builder:cuda12.2-u2204 bash -s < 02-build-colmap.sh

# 5. Đóng gói
docker run -i --rm -v "$PWD/work:/work:z" \
    colmap-builder:cuda12.2-u2204 bash -s < 03-package.sh

# 6. Trả quyền sở hữu file về mình (container tạo file bằng root)
docker run --rm -v "$PWD/work:/work:z" \
    colmap-builder:cuda12.2-u2204 chown -R "$(id -u):$(id -g)" /work
```

Kết quả nằm ở `work/dist/`.

Trên Fedora hoặc bất kỳ hệ nào bật SELinux, **hậu tố `:z` khi mount là bắt buộc**,
thiếu là `Permission denied`.

## Những cái bẫy đã gặp, ghi lại để khỏi vấp lại

**Ceres trong Ubuntu 22.04 quá cũ.** COLMAP 3.13 dùng `ceres::Manifold`, chỉ có
từ Ceres 2.1 trở lên. Ubuntu 22.04 chỉ có 2.0.0. Bắt buộc tự build Ceres. Build
kiểu **tĩnh** để Colab khỏi phải cài Ceres — nếu build kiểu động thì file `colmap`
sẽ đòi đúng `libceres.so.4`, thứ Colab không có.

**Đừng build trên Ubuntu 24.04.** Chương trình biên dịch trên hệ cũ chạy được
trên hệ mới, ngược lại thì không. Build trên 22.04 chạy được cả hai.

**Đừng dùng COLMAP 4.x.** Bản 4.x đổi tên tham số dòng lệnh, mọi hướng dẫn và
kịch bản viết theo cú pháp 3.x sẽ hỏng.

**Ngay cả 3.13 cũng đã đổi tên tham số GPU.** Hầu hết hướng dẫn trên mạng viết
theo cú pháp cũ và sẽ báo `unrecognised option`:

| Cú pháp cũ (hỏng) | Cú pháp 3.13 (đúng) |
|---|---|
| `--SiftExtraction.use_gpu` | `--FeatureExtraction.use_gpu` |
| `--SiftMatching.use_gpu` | `--FeatureMatching.use_gpu` |

Cả hai mặc định đã là `1`, nên thường không cần ghi. Nhóm `--SiftExtraction.` và
`--SiftMatching.` vẫn còn nhưng giờ chỉ chứa tham số thuật toán.

Cách chắc ăn nhất là hỏi thẳng file `colmap`, đừng tin hướng dẫn trên mạng:

```bash
colmap feature_extractor -h | grep use_gpu
```

**`libgomp` phải nhét vào gói.** Nó là thư viện đa luồng OpenMP, Ubuntu trần
không có sẵn. Bỏ sót nó thì gói chạy tốt trên máy build rồi sập trên Colab với
`error while loading shared libraries: libgomp.so.1`.

**`libcuda.so.1` tuyệt đối không được nhét vào gói.** Đó là trình điều khiển
card, phải lấy từ chính máy có GPU.

**Cần cờ `-Wl,--disable-new-dtags`.** Không có nó, đường dẫn nhúng chỉ áp dụng
cho thư viện `colmap` gọi trực tiếp, không áp dụng cho thư viện gọi lồng nhau
(ví dụ `libcholmod` cần `libamd`) → sập trên máy khác.

**Tắt `IPO_ENABLED`.** Tối ưu lúc liên kết ngốn RAM rất nặng; máy build 11GB
RAM dễ bị hệ điều hành giết tiến trình sau cả tiếng biên dịch.
