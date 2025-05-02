## Debugging & Troubleshooting

## Pod Fails to Start
- Make sure the device plugin is installed.
- Check with `kubectl describe pod` for GPU resource errors.

## `nvidia-smi` shows no devices
- Run: `docker info | grep Runtimes` — should list `nvidia`
- Ensure GPU is not in use by the host (check via `nvidia-smi` on host)

## Cluster doesn’t see GPU
- Ensure `--gpus all` is set on both servers and agents.
- Restart containers and try again.


---

## 🧵 Advanced Debug Tips

- Use `kubectl get pods -o wide` to confirm which node the pod is scheduled on
- Run `kubectl describe node <nodename>` to ensure allocatable GPU resources are advertised
- Validate `kubelet` logs to confirm device plugin is working:
```bash
journalctl -u k3s-agent | grep nvidia
```

## 🔄 Clean Restart Instructions

If your cluster is stuck or misconfigured:

```bash
k3d cluster delete gpu-cluster
docker system prune -a
```

Then re-run build and setup.

## 🧰 Deep Dive: Diagnosing Kubernetes + GPU Issues

When `nvidia-smi` works on the host but not in the pod, the issue is typically with the device plugin not mapping the GPU to Kubernetes' scheduler. Check plugin status:

```bash
kubectl get pods -n kube-system | grep nvidia
kubectl logs -n kube-system <nvidia-device-plugin-pod-name>
```

If you see errors like `no devices found`, confirm:

- You passed `--gpus all` during cluster creation
- Your Docker version supports GPU passthrough
- The node container is running `nvidia-container-runtime`

## 🔎 Advanced Pod Debugging

```bash
kubectl get pod cuda-test -o yaml > pod.yaml
```

Review fields like:
- `resources.limits.nvidia.com/gpu`
- `nodeSelector`, `tolerations`, and `affinity` for placement logic