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

## 4. Validate the config and run a local test
Validate syntax first (if `LLAMA_SWAP_KEY` is missing or any macro/matrix rule is invalid, `llama-swap` will fail loudly and state  exact line):

PowerShell
```powershell
C:\AI\bin\llama-swap.exe --config C:\AI\llama-swap\config.yaml --validate
```

Launch the server bound to your LAN interface with live config reloading:

PowerShell
```powershell
C:\AI\bin\llama-swap.exe --config C:\AI\llama-swap\config.yaml --listen 0.0.0.0:8080 --watch-config
```

Open `http://localhost:8080/ui/` in Firefox, sign in with your `LLAMA_SWAP_KEY`, and check that your models appear. Test model listing from PowerShell:

PowerShell
```powershell
Invoke-RestMethod -Uri "http://localhost:8080/v1/models" -Headers @{ Authorization = "Bearer $env:LLAMA_SWAP_KEY" }
```

## 5 Allow port 8080 on private LAN and enable auto restart
Restricts port 8080 to your home Private network only - never expose to the internet

In an **Administrator PowerShell** window, open port `8080` strictly on the **Private** Windows Firewall profile:

PowerShell
```powershell
New-NetFirewallRule -DisplayName "llama-swap LAN API" -Direction Inbound -Protocol TCP -LocalPort 8080 -Profile Private -Action Allow
```

Grab your workstation's LAN IP 

```ps
(Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -notlike "*Loopback*" -and $_.PrefixOrigin -ne "WellKnown" }).IPAddress
```
- 💡 ideally give this PC a DHCP reservation in your router so VSCodium's URL never changes.

To start `llama-swap` automatically at login without keeping a terminal window open, register a lightweight Windows Task Scheduler entry under your user account so it inherits `LLAMA_SWAP_KEY`:

PowerShell
```powershell
$action  = New-ScheduledTaskAction -Execute "C:\AI\bin\llama-swap.exe" -Argument "--config C:\AI\llama-swap\config.yaml --listen 0.0.0.0:8080 --watch-config" -WorkingDirectory "C:\AI\llama-swap"
$trigger = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -ExecutionTimeLimit (New-TimeSpan -Days 0)
Register-ScheduledTask -TaskName "llama-swap" -Action $action -Trigger $trigger -Settings $settings
```

## 6. Point VSCodium (on laptop or lan client) at the server

Use your workstation's LAN IP (`http://YOUR_WORKSTATION_IP:8080/v1`) and your `LLAMA_SWAP_KEY` in whichever VSCodium extension you run (Continue, Roo Code, Cline, or `llama.vscode`):

- **Autocomplete / FIM:** Model ID `fim-8gb` _(supports both `/v1/completions` and `llama-server`'s native `/infill` endpoint through `llama-swap`)_
    
- **Daily Coding / Chat:** Model ID `coder-16gb` _(runs concurrently with `fim-8gb` on the 16GB card)_
    
- **Heavy Refactor / Architecture:** Model ID `coder-24gb` _(automatically unloads both smaller models to claim all 24GB)_