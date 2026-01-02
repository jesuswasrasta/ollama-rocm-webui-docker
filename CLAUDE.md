# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a Docker Compose setup for running **Ollama** (with AMD ROCm GPU support) and **Open WebUI** in containers. The project provides a turnkey solution for running local LLMs on AMD GPUs using ROCm drivers.

### Key Components

- **Ollama Service**: Runs the ROCm-enabled Ollama container (`ollama/ollama:rocm`)
- **Open WebUI Service**: Provides a web interface for interacting with Ollama models
- **GPU Passthrough**: Configured to expose AMD GPU devices (`/dev/kfd`, `/dev/dri`) to the Ollama container

## Common Commands

### Service Management

```bash
# Start both services in detached mode
docker compose up -d

# Stop services
docker compose down

# Restart services
docker compose restart

# Rebuild and restart (after docker-compose.yml changes)
docker compose up -d --build
```

### Viewing Logs

```bash
# Follow logs for all services
docker compose logs -f

# Follow logs for specific service
docker compose logs -f ollama
docker compose logs -f open-webui

# View last 100 lines
docker compose logs --tail=100
```

### Accessing Services

- **Open WebUI**: http://localhost:3000
- **Ollama API** (from host): http://localhost:11434 (not exposed by default)

### Ollama Management

```bash
# Execute commands in the Ollama container
docker compose exec ollama ollama list        # List installed models
docker compose exec ollama ollama pull llama2 # Pull a model
docker compose exec ollama ollama rm llama2   # Remove a model
docker compose exec ollama ollama run llama2  # Interactive chat with model
```

## Architecture and Configuration

### AMD ROCm GPU Integration

The Ollama container requires specific configuration for AMD GPU access:

1. **Device Passthrough** (docker-compose.yml:8-10):
   - `/dev/kfd`: Kernel Fusion Driver for ROCm
   - `/dev/dri`: Direct Rendering Infrastructure

2. **Group Permissions** (docker-compose.yml:11-13):
   - Group 39 (`video`): Standard video group
   - Group 105 (`render`): GPU rendering permissions
   - **Important**: These GIDs must match your host system. Verify with `getent group video` and `getent group render`

3. **HSA Override** (docker-compose.yml:7):
   - `HSA_OVERRIDE_GFX_VERSION=10.3.0`: Forces specific GPU architecture version
   - May need adjustment for different AMD GPU models

4. **ROCm Library Mount** (docker-compose.yml:16):
   - Mounts host's `/opt/rocm` into container at `/usr/lib/ollama/rocm`
   - Ensures Ollama uses the correct ROCm version installed on host
   - **Critical**: Host must have ROCm drivers installed (`rocm-hip`, `rocm-opencl`, `rocm-smi-lib`)

### Data Persistence

Both services persist data to local directories (docker-compose.yml:15,27):
- `./ollama` → Ollama models and configuration (can be several GB per model)
- `./open-webui` → Open WebUI user data and settings

These directories are:
- Created automatically on first run with root ownership
- Excluded from git via `.gitignore`
- Safe to delete if you want to reset state (services must be stopped first)

### Network Communication

The services communicate via Docker's internal network:
- Open WebUI connects to Ollama at `http://ollama:11434` (docker-compose.yml:25)
- Port 3000 is exposed to host, mapping to container's port 8080 (docker-compose.yml:23)
- Ollama's API port (11434) is NOT exposed to host by default

## Platform-Specific Notes

### Tested Environment
- **OS**: Fedora 43
- **Required packages**: `rocm-hip`, `rocm-opencl`, `rocm-smi-lib`
- **GPU**: AMD graphics card with ROCm support

### Adapting for Other Systems

If running on a different Linux distribution:

1. **Verify group IDs**: Check your system's `video` and `render` group IDs
   ```bash
   getent group video render
   ```
   Update docker-compose.yml:11-13 if they differ from 39/105

2. **ROCm installation path**: Confirm ROCm is at `/opt/rocm`
   ```bash
   ls /opt/rocm
   ```
   Update docker-compose.yml:16 if different

3. **GPU architecture**: Find your GPU's GFX version
   ```bash
   rocminfo | grep gfx
   ```
   Update `HSA_OVERRIDE_GFX_VERSION` in docker-compose.yml:7 if needed

## Troubleshooting

### GPU Not Detected

Check if Ollama can see the GPU:
```bash
docker compose exec ollama rocm-smi
```

If this fails, verify:
- ROCm drivers installed on host
- Device permissions correct (`/dev/kfd`, `/dev/dri`)
- Group IDs match host system

### Permission Issues with Volumes

If you need to access/modify files in `./ollama` or `./open-webui`:
```bash
# These directories are owned by root
sudo ls -la ./ollama
sudo ls -la ./open-webui
```

### Reset to Clean State

```bash
docker compose down
sudo rm -rf ollama/ open-webui/
docker compose up -d
```
