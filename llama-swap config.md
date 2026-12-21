 keeps everything native and zero-dependency on Windows 11 LTSC  
 - two binaries (**`llama-swap.exe`** and **`llama-server.exe`**),  
 - one YAML file
 - swap **matrix**
	 - lets an 8GB autocomplete model and a 16GB coding model run side-by-side while automatically clearing both whenever I call a 24GB split model
	 - Every model also carries an idle **`ttl`** so VRAM releases cleanly on its own before I launch ComfyUI

## 1. Install llama-server (CUDA) and llama-swap
No full CUDA Toolkit install required - just a current NVIDIA driver

Create a clean folder for the binaries and config (add `C:\AI\llama-swap` to your Kopia backup targets later so your config is backed up without the models):

PowerShell

```powershell
New-Item -ItemType Directory -Force -Path "C:\AI\bin", "C:\AI\llama-swap"
```

## Download `llama.cpp`
grab windows CUDA binaries from `ggml-org/llama.cpp` GitHub Releases page
- grab **both** the main CUDA build (`llama-bXXXX-bin-win-cuda-13.x-x64.zip`, or `12.4` if you're on an older driver) 
- **and** the matching runtime DLL pack (`cudart-llama-bin-win-cuda-13.x-x64.zip`).

## Install `llama-swap`
Download the latest `windows_amd64` release zip from `mostlygeek/llama-swap` on GitHub and drop `llama-swap.exe` into `C:\AI\bin` 

(or run `winget install llama-swap`).



## 2. Verify CUDA0 and CUDA1 GPU
📝 Note: Do not skip - CUDA index order often differs from Task Manager

Run `llama-server` with `--list-devices` to see which card is `CUDA0` and which is `CUDA1`:

PowerShell
```powershell
C:\AI\bin\llama-server.exe --list-devices
```

- Note exact order printed (for example, `CUDA0: NVIDIA GeForce RTX 5060 Ti` and `CUDA1: NVIDIA GeForce RTX 5060`).  
- If cards show up in reverse order, swap `CUDA0` and `CUDA1` in the `macros:` section of `config.yaml` below.  

## 3. Generate a LAN API key  
Keeps bearer token out of `config.yaml` and backups


generate a random key and store it in a Windows environment variable rather than hardcoding it in YAML

PowerShell

```powershell
$bytes = New-Object byte[] 32
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$key = "sk-local-" + ([BitConverter]::ToString($bytes) -replace '-', '').ToLower()
[Environment]::SetEnvironmentVariable("LLAMA_SWAP_KEY", $key, "User")
$env:LLAMA_SWAP_KEY = $key
"Save this key for VSCodium: $key"
```

Save the **Starter `config.yaml`** block below to `C:\AI\llama-swap\config.yaml`, updating the drive paths and `.gguf` filenames to match the models I have on hand 