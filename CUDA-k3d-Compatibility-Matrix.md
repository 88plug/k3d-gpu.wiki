## CUDA + k3d Compatibility Matrix

| CUDA Version | Compatible Ubuntu Base | Notes               |
|--------------|------------------------|---------------------|
| 12.8.1       | ubuntu24.04            | Used by default     |
| 12.4.1       | ubuntu22.04            | Tested stable       |
| 11.8         | ubuntu20.04            | Older but supported |

Use `--build-arg CUDA_TAG=...` to override.


---

## 🛠 Example: Specifying Custom CUDA Version and Base Image

To use a different CUDA version and base OS:

```bash
docker build \
  --build-arg CUDA_TAG="11.8.0-cudnn8-runtime-ubuntu20.04" \
  --build-arg K3S_TAG="v1.26.4-k3s1" \
  -t myuser/k3d-gpu:cuda11.8 .
```

Keep your runtime images aligned with the software libraries you use (e.g. TensorRT, PyTorch Lightning, RAPIDS).

## 🔬 Understanding CUDA Compatibility in k3d-gpu

The CUDA Toolkit is versioned tightly with both the underlying OS image and driver on the host. This means that selecting an incompatible version of CUDA or building your container on an untested base (like Alpine or Fedora) can break shared library resolution, especially when linking with cuDNN, NCCL, or TensorRT.

k3d-gpu uses Ubuntu-based CUDA images for maximum compatibility and security. These images are maintained directly by NVIDIA and include:
- Validated GCC toolchains
- Preinstalled CUDA binaries and libraries
- Compatible glibc versions for PyTorch, TensorFlow, etc.

We strongly recommend using one of the validated versions listed above. Changing versions without confirming upstream support may lead to broken builds or runtime crashes.