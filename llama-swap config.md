 keeps everything native and zero-dependency on Windows 11 LTSC  
 - two binaries (**`llama-swap.exe`** and **`llama-server.exe`**),  
 - one YAML file
 - swap **matrix**
	 - lets an 8GB autocomplete model and a 16GB coding model run side-by-side while automatically clearing both whenever I call a 24GB split model
	 - Every model also carries an idle **`ttl`** so VRAM releases cleanly on its own before I launch ComfyUI

## Install llama-server (CUDA) and llama-swap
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