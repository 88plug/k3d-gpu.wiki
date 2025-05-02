## Community FAQs

## Can I use this with PyTorch or TensorFlow?
Yes — any CUDA-capable container will work as long as the cluster is GPU-aware.

## How can I assign GPUs to agents only?
Use `--agents` with `--gpus all` and taint server nodes to avoid GPU scheduling.

## Does it work on Jetson or ARM?
Not officially — this project targets x86_64 + NVIDIA GPUs with standard CUDA images.

## Is this production-ready?
It’s ideal for development, CI, and ML experimentation. Production should use hardened K8s.


---

## 🔄 How do I update the CUDA or K3s version?

Rebuild your image with new tags:

```bash
docker build \
  --build-arg K3S_TAG="v1.29.3-k3s1" \
  --build-arg CUDA_TAG="12.2.0-base-ubuntu22.04" \
  -t yourorg/k3d-gpu:latest .
```

Use tags to version your builds clearly for reproducibility.

---

## 🧠 Why not use Minikube or kind?

- Minikube requires virtualization and VM tweaks.
- Kind is not GPU-friendly.
- k3d-gpu is the most container-native and fastest approach for GPU development and ML prototyping.

---

## 🔐 Can I restrict GPU access by namespace or RBAC?

Yes. Use Kubernetes RBAC to prevent unauthorized users from creating pods with `nvidia.com/gpu` in their resource limits. Also use ResourceQuotas to cap usage.

Example ResourceQuota:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: gpu-limit
  namespace: dev
spec:
  hard:
    limits.nvidia.com/gpu: "1"
```

This prevents the namespace `dev` from using more than 1 GPU at a time.

## 🧑‍🏫 Can I teach k3d-gpu in workshops or bootcamps?

Absolutely. It’s ideal for live demos, remote ML training sessions, or any scenario where fast provisioning of GPU infrastructure is needed without the cloud.