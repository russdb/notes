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

