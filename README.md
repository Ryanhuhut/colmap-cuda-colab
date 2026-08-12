# COLMAP 3.13.0 with CUDA — a reusable package for Google Colab

[Bản tiếng Việt → README.vi.md](README.vi.md)

A self-contained `.tar.gz`: unpack it and it runs. Built as a replacement for
`apt install colmap` on Colab, because the `apt` package is **compiled without
CUDA**. Without CUDA, matching runs on the CPU — 320 photos took over three
hours and still had not finished, while the T4 sat idle.

> ### This repository is only one piece
>
> What you get here is the **COLMAP binary** — the raw ingredient. If you want
> the whole pipeline, from a folder of photos to a 3D model you can look at,
> including Colab notebooks and a desktop app with a real interface:
>
> ## → **[img-3dpl](https://github.com/Ryanhuhut/img-3dpl)** — image to 3D pipeline
>
> *The full pipeline, running on a machine with no working graphics card.*
> [English](https://github.com/Ryanhuhut/img-3dpl/blob/main/README.md) ·
> [Tiếng Việt](https://github.com/Ryanhuhut/img-3dpl/blob/main/README.vi.md)

## Download

Always the newest build:

```
https://github.com/Ryanhuhut/colmap-cuda-colab/releases/latest/download/colmap-3.13.0-cuda12.2-ubuntu2204-sm75.tar.gz
```

Pinned to this exact version, for reproducing a result later:

```
https://github.com/Ryanhuhut/colmap-cuda-colab/releases/download/v3.13.0-cuda12.2-sm75/colmap-3.13.0-cuda12.2-ubuntu2204-sm75.tar.gz
```

46 MB (47,654,853 bytes).

```
SHA256: 6c72e8535a780198ce5e56af01d9aac4447de32051cffa9a773733ebcd9ac317
```

## Using it on Colab

Paste this into a cell and run it:

```python
!wget -q https://github.com/Ryanhuhut/colmap-cuda-colab/releases/latest/download/colmap-3.13.0-cuda12.2-ubuntu2204-sm75.tar.gz -O /tmp/colmap.tar.gz
!tar -xzf /tmp/colmap.tar.gz -C /opt
import os; os.environ["PATH"] = "/opt/colmap-cuda/bin:" + os.environ["PATH"]
!nvidia-smi --query-gpu=name,driver_version --format=csv,noheader
!colmap -h | head -3
```

The last line must print **`with CUDA`**. If it does not, the package did not
load correctly.

No `apt install`, no `ldconfig`. Every library is already inside the package, and
the `colmap` binary carries the path to find them. The whole cell takes about
**7 seconds**.

## What is in the package

| Component | Version |
|---|---|
| COLMAP | 3.13.0 (commit `0b31f98`) |
| CUDA Toolkit | 12.2.140 |
| GPU architecture | `sm_75` — **NVIDIA T4 only** |
| Build host | Ubuntu 22.04.3 |
| Ceres Solver | 2.2.0 (built from source, statically linked) |

### Every library inside

The package bundles **79 shared libraries** so that Colab needs to install
nothing. These are the ones that matter, with real versions and licenses — you
should be able to see what you are running:

| Library | Version | Role | License |
|---|---|---|---|
| [COLMAP](https://github.com/colmap/colmap) | 3.13.0 | Structure from motion | BSD |
| [CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit) | 12.2.140 | GPU compute | NVIDIA EULA |
| [Ceres Solver](https://github.com/ceres-solver/ceres-solver) | 2.2.0 | Non-linear optimisation, bundle adjustment | BSD |
| [Eigen](https://eigen.tuxfamily.org) | 3.4.0 | Linear algebra | MPL2 |
| [Boost](https://www.boost.org) | 1.74.0 | Command line parsing, graphs | Boost |
| [PoseLib](https://github.com/PoseLib/PoseLib) | `f119951` | Camera pose solvers | BSD |
| [faiss](https://github.com/facebookresearch/faiss) | `36b7735` ([ahojnnes fork](https://github.com/ahojnnes/faiss)) | Nearest-neighbour search | MIT |
| [SuiteSparse](https://people.engr.tamu.edu/davis/suitesparse.html) | 5.10.1 | Sparse matrix solvers | LGPL/GPL |
| [OpenBLAS](https://www.openblas.net) | 0.3.20 (`openmp` build) | Basic linear algebra | BSD |
| [LAPACK](https://www.netlib.org/lapack/) | 3.10.0 | Higher-level linear algebra | BSD |
| [METIS](https://github.com/KarypisLab/METIS) | 5.1.0 | Graph partitioning | Apache 2.0 |
| [CGAL](https://www.cgal.org) | 5.4 | Computational geometry | GPL/LGPL |
| [FreeImage](https://freeimage.sourceforge.io) | 3.18.0 | Image reading and writing | FIPL/GPL |
| [glog](https://github.com/google/glog) | 0.4.0 | Logging | BSD |
| [gflags](https://github.com/gflags/gflags) | 2.2.2 | Flag handling | BSD |
| [SQLite](https://www.sqlite.org) | 3.37.2 | The feature and match database | Public domain |

Plus the image codecs FreeImage pulls in: libjpeg, libpng, libtiff, libwebp,
libraw, OpenEXR, JPEG-XR — along with zlib, OpenSSL, libcurl and libgomp.

**Three things are deliberately NOT bundled**, because they have to come from the
machine actually running the code: `libc`, `libstdc++`, and most importantly
**`libcuda.so.1`** — the NVIDIA driver, which must come from a machine that owns
a real GPU.

The complete list of all 79 libraries is in `BUILD_INFO.txt` inside the package.

### Where it runs

Tested on clean Ubuntu **22.04 and 24.04** containers with nothing else
installed. Both work, with no missing libraries.

### Measured on Colab

320 JPEG photos at 1200x1600, one camera, on free-tier Colab (Tesla T4, driver
580.82.07):

| Machine | Command | Pairs | Time | Seconds per pair |
|---|---|---|---|---|
| Acer i3-1005G1, CPU | `sequential_matcher` | ~3,000 | 2,316 s (38.6 min) | 0.772 |
| **Colab T4, this package** | `exhaustive_matcher` | **51,040** | **1,684 s (28 min)** | **0.033** |

On equal work: about **23x faster**.

That number understates it. What actually changed is that `exhaustive_matcher`
went from **impossible** to **routine**:

```
Acer running exhaustive: 51,040 pairs x 0.772 s = ~10.9 hours
Colab T4 with this package:                        28 minutes
```

Do not read "38 minutes versus 28 minutes" as the GPU winning by a hair — the two
runs did wildly different amounts of work. `sequential_matcher` compares each
photo with only its 10 neighbours (`--SequentialMatching.overlap 10`, loop
detection off), while `exhaustive_matcher` compares all
320 x 319 / 2 = **51,040 pairs**, seventeen times more.

Beyond speed, `exhaustive` gives a **better** model. `sequential` assumes photos
come in order and that only nearby ones overlap, so when you orbit an object it
never notices the last photo overlapping the first. That missed loop closure lets
the reconstruction drift.

### What this package does NOT fix

Measured on the Acer i3-1005G1: the full pipeline over 320 photos took 2 hours
34 minutes.

| Stage | Time | Does a GPU help? |
|---|---|---|
| `feature_extractor` | 9.1 min | Yes |
| `sequential_matcher` | 38.6 min | **Yes, enormously** |
| `mapper` | **105.1 min** | **No** |
| `image_undistorter` | 0.7 min | — |

The largest single cost is `mapper`, and **a GPU does not shorten it**. Building
camera positions is sequential: add one image, re-optimise everything, repeat. It
does not split across thousands of GPU cores.

Note that `--Mapper.ba_use_gpu` defaults to `0` and **must stay that way** with
this package — the bundled Ceres is deliberately built without CUDA.

On free-tier Colab, with its two cores, `mapper` may well be *slower* than a
four-thread laptop. A sensible split: match on Colab for the GPU, then run
`mapper` wherever you have more CPU.

**T4 only.** If Colab hands you an L4 or A100 (paid tiers), this package fails
with a CUDA architecture error. Rebuild with `CUDA_ARCH="75;80;89"` in
`02-build-colmap.sh`.

### What is missing on purpose

- No graphical interface (`GUI_ENABLED=OFF`) — command line only
- No OpenGL (`OPENGL_ENABLED=OFF`)
- No `.a` files and no `include/` — you cannot compile other software against it

## Building it yourself

You need: a Linux machine with Docker and about 20 GB of free disk.
**No GPU required** — compiling only needs `nvcc`, which lives inside the base
image.

```bash
# 1. Image holding the build tools (about 10 minutes)
docker build -f Dockerfile.builder -t colmap-builder:cuda12.2-u2204 .
mkdir -p work

# 2. Download PoseLib and faiss on the host first.
#    Do not skip this: letting CMake fetch them from inside the container
#    times out easily when the connection to GitHub is unreliable.
mkdir -p work/dl && cd work/dl
curl -L -o poselib.zip https://github.com/PoseLib/PoseLib/archive/f119951fca625133112acde48daffa5f20eba451.zip
curl -L -o faiss.zip   https://github.com/ahojnnes/faiss/archive/36b77353dc435383e0c23a709e7997a29d049041.zip
cd .. && unzip -q dl/poselib.zip && unzip -q dl/faiss.zip
mv PoseLib-* src-poselib && mv faiss-* src-faiss && cd ..

# 3. Ceres 2.2.0 (about 7 minutes)
docker run -i --rm -e JOBS=3 -v "$PWD/work:/work:z" \
    colmap-builder:cuda12.2-u2204 bash -s < 01-build-ceres.sh

# 4. COLMAP (about 22 minutes on 4 threads)
docker run -i --rm -e JOBS=3 -v "$PWD/work:/work:z" \
    colmap-builder:cuda12.2-u2204 bash -s < 02-build-colmap.sh

# 5. Package it
docker run -i --rm -v "$PWD/work:/work:z" \
    colmap-builder:cuda12.2-u2204 bash -s < 03-package.sh

# 6. Take ownership back (the container writes as root)
docker run --rm -v "$PWD/work:/work:z" \
    colmap-builder:cuda12.2-u2204 chown -R "$(id -u):$(id -g)" /work
```

The result lands in `work/dist/`.

On Fedora, or any system with SELinux enabled, **the `:z` suffix on mounts is
mandatory**. Without it you get `Permission denied`.

## Traps hit along the way, written down so nobody repeats them

**Ceres in Ubuntu 22.04 is too old.** COLMAP 3.13 uses `ceres::Manifold`, which
arrived in Ceres 2.1. Ubuntu 22.04 ships 2.0.0, so Ceres has to be built from
source. Build it **statically** so Colab needs no Ceres at all — build it shared
and the binary demands `libceres.so.4`, which Colab does not have.

**Do not build on Ubuntu 24.04.** Binaries compiled on an older system run on
newer ones, not the reverse. Building on 22.04 produces something that runs on
both.

**Do not use COLMAP 4.x.** It renamed command line options; every tutorial and
script written for 3.x breaks.

**Even 3.13 renamed the GPU flags.** Most guides online use the old spelling and
will fail with `unrecognised option`:

| Old, broken | Correct for 3.13 |
|---|---|
| `--SiftExtraction.use_gpu` | `--FeatureExtraction.use_gpu` |
| `--SiftMatching.use_gpu` | `--FeatureMatching.use_gpu` |

Both already default to `1`, so you usually need neither. The
`--SiftExtraction.` and `--SiftMatching.` groups still exist, but now hold only
algorithm parameters.

The reliable move is to ask the binary rather than the internet:

```bash
colmap feature_extractor -h | grep use_gpu
```

**`libgomp` must be bundled.** It is the OpenMP threading runtime, and bare
Ubuntu images do not carry it. Miss it and the package runs perfectly on your
build machine, then dies on Colab with
`error while loading shared libraries: libgomp.so.1`.

**`libcuda.so.1` must never be bundled.** That is the driver; it has to come from
the machine with the actual GPU.

**The `-Wl,--disable-new-dtags` flag is required.** Without it, the embedded
library path applies only to libraries `colmap` loads directly, not to libraries
loaded by those libraries — `libcholmod` needs `libamd`, for instance. The result
works on the build machine and fails everywhere else.

**Turn `IPO_ENABLED` off.** Link-time optimisation is extremely memory hungry; on
an 11 GB build machine the kernel is likely to kill the linker after an hour of
compiling.
