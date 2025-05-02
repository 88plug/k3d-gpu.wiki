## Setting Up Docker with NVIDIA GPU Support

## Step 1: Install NVIDIA Drivers
Download and install the latest driver from [nvidia.com/drivers](https://www.nvidia.com/Download/index.aspx)

## Step 2: Install NVIDIA Container Toolkit
```bash
sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
```

## Step 3: Verify
```bash
docker run --rm --gpus all nvidia/cuda:12.0-base nvidia-smi
```


---

## 🧪 Verifying the NVIDIA Runtime in Docker

You can verify that the NVIDIA runtime is correctly installed by checking Docker's info:

```bash
docker info | grep -i runtime
```

You should see output including:

```
Runtimes: runc nvidia
Default Runtime: runc
```

To make NVIDIA the default, update `/etc/docker/daemon.json`:

```json
{
  "default-runtime": "nvidia",
  "runtimes": {
    "nvidia": {
      "path": "nvidia-container-runtime",
      "runtimeArgs": []
    }
  }
}
```

Then restart Docker:

```bash
sudo systemctl restart docker
```

## 🚧 Common Pitfalls and Fixes

Even with proper installation, GPU passthrough can fail due to:

- 🔒 Secure Boot: Disable secure boot in BIOS/UEFI if your driver fails to load.
- 🔁 Old Drivers: Your installed CUDA version must match or support the runtime used in your containers.
- 🧱 Missing Toolkit: If you forget to install `nvidia-container-toolkit`, the container will fallback to CPU silently.
- 🛠 Daemon Misconfig: Ensure your `daemon.json` does not override runtime in other conflicting ways.

## 🛠 Example: Full `daemon.json`

```json
{
  "default-runtime": "nvidia",
  "runtimes": {
    "nvidia": {
      "path": "nvidia-container-runtime",
      "runtimeArgs": []
    }
  },
  "features": {
    "buildkit": true
  }
}
```

Restart Docker:

```bash
sudo systemctl daemon-reexec
sudo systemctl restart docker
```

This configuration ensures full runtime integration for every container spawned, including those created by `k3d`.