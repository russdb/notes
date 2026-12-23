---
tags:
  - ai
  - llm
  - llama
  - llama-swap
---
# What's going on here
- Native, zero-dependency on Windows 11 LTSC  
- two binaries (**`llama-swap.exe`** and **`llama-server.exe`**),  
- one YAML file
- a swap **matrix**
- lets an 8GB autocomplete model and a 16GB coding model run side-by-side while automatically clearing both whenever I call a 24GB split model
- Every model carries an idle **`ttl`** so VRAM releases cleanly on its own before I launch ComfyUI

Keeping the `llama-swap` and `llama-server` binaries and `config.yaml` on C: is completely fine, and usually the cleanest place for them, as long as the actual `.gguf` weights and download caches stay off `C:`

If a **portable, reinstall-proof AI folder** is preferred, dropping `bin` and `llama-swap` onto another drive performs identically. Just update the `server:` macro in `config.yaml` and your Task Scheduler path to match. _(Warning: Avoid putting them scratch/cache drives)_
## 1. Install llama-server (CUDA) and llama-swap
No full CUDA Toolkit install required - just a current NVIDIA driver

Create a clean folder for the binaries and config (add `C:\AI\llama-swap` to your Kopia backup targets later so your config is backed up without the models):

PowerShell

```powershell
New-Item -ItemType Directory -Force -Path "C:\AI\bin", "C:\AI\llama-swap"
```

### Download `llama.cpp`
grab windows CUDA binaries from `ggml-org/llama.cpp` GitHub Releases page
- main CUDA build (`llama-bXXXX-bin-win-cuda-13.x-x64.zip`, or `12.4` if you're on an older driver) 
- the matching runtime DLL pack (`cudart-llama-bin-win-cuda-13.x-x64.zip`).


Save this as **`C:\AI\update-llama.ps1`**. It: 
- queries the latest `ggml-org/llama.cpp` GitHub release, 
- dynamically matches the current **Windows x64 CUDA 13.x** build (required for Blackwell GPUs; currently CUDA 13.5), 
- skips re-downloading the large `cudart` DLL pack unless it is missing or the CUDA version bumps, and 
- safely stops any running `llama-swap` / `llama-server` processes before extracting into `C:\AI\bin`.

PowerShell
```powershell
#queries the latest `ggml-org/llama.cpp` GitHub release, 
#dynamically matches the current **Windows x64 CUDA 13.x** build (required for Blackwell GPUs; currently CUDA 13.5), 
#skips re-downloading the large `cudart` DLL pack unless it is missing or the CUDA version bumps, and 
#safely stops any running `llama-swap` / `llama-server` processes before extracting into `C:\AI\bin`.

param(
    [string]$Dest = "C:\AI\bin",
    [string]$CudaMajor = "13",
    [string]$Tag = "",
    [switch]$Force
)

$ErrorActionPreference = "Stop"
$ProgressPreference    = "SilentlyContinue"
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

New-Item -ItemType Directory -Force -Path $Dest | Out-Null

$headers       = @{ "User-Agent" = "llama-cpp-updater" }
$mainPattern   = "^llama-.*-bin-win-cuda-$CudaMajor\.\d+-x64\.zip$"
$cudartPattern = "^cudart-llama-bin-win-cuda-$CudaMajor\.\d+-x64\.zip$"

# 1. Resolve target release (specific -Tag or newest build with Windows CUDA binaries)
if ($Tag) {
    $release = Invoke-RestMethod -Uri "https://api.github.com/repos/ggml-org/llama.cpp/releases/tags/$Tag" -Headers $headers
} else {
    $releases = Invoke-RestMethod -Uri "https://api.github.com/repos/ggml-org/llama.cpp/releases?per_page=30" -Headers $headers
    $release = $releases | Where-Object {
        -not $_.draft -and ($_.assets | Where-Object { $_.name -match $mainPattern })
    } | Select-Object -First 1
}

if (-not $release) {
    throw "Could not find a release with a Windows x64 CUDA $CudaMajor.x asset."
}

$resolvedTag = $release.tag_name
$versionFile = Join-Path $Dest ".llama-version"
$cudartFile  = Join-Path $Dest ".cudart-asset"

if (-not $Force -and (Test-Path $versionFile) -and ((Get-Content $versionFile -Raw).Trim() -eq $resolvedTag)) {
    Write-Host "Already up to date ($resolvedTag)." -ForegroundColor Green
    exit 0
}

# 2. Match Windows x64 CUDA binary and matching cudart DLL archive
$mainAsset   = $release.assets | Where-Object { $_.name -match $mainPattern }   | Select-Object -First 1
$cudartAsset = $release.assets | Where-Object { $_.name -match $cudartPattern } | Select-Object -First 1

if (-not $mainAsset) {
    throw "Could not find a Windows x64 CUDA $CudaMajor.x asset in release $resolvedTag."
}

$needCudart = $Force -or
              (-not (Test-Path $cudartFile)) -or
              ((Get-Content $cudartFile -Raw).Trim() -ne $cudartAsset.name)

# 3. Download archives to TEMP first (before stopping any running server)
$downloads = @($mainAsset)
if ($needCudart -and $cudartAsset) { $downloads += $cudartAsset }

$tempFiles = @()
try {
    foreach ($asset in $downloads) {
        $zipPath = Join-Path $env:TEMP $asset.name
        Write-Host "Downloading $($asset.name) ($resolvedTag)..." -ForegroundColor Cyan
        Invoke-WebRequest -Uri $asset.browser_download_url -OutFile $zipPath -Headers $headers
        $tempFiles += $zipPath
    }

    # 4. Stop running processes so Windows does not lock llama-server.exe / DLLs
    $wasRunning = @(Get-Process -Name "llama-swap" -ErrorAction SilentlyContinue).Count -gt 0
    Get-Process -Name "llama-swap", "llama-server" -ErrorAction SilentlyContinue | Stop-Process -Force
    Start-Sleep -Milliseconds 500

    # 5. Extract flat into C:\AI\bin
    foreach ($zipPath in $tempFiles) {
        Write-Host "Extracting $(Split-Path $zipPath -Leaf) -> $Dest" -ForegroundColor Cyan
        Expand-Archive -Path $zipPath -DestinationPath $Dest -Force
    }

    # 6. Record installed build tag and cudart filename
    Set-Content -Path $versionFile -Value $resolvedTag -NoNewline
    if ($needCudart -and $cudartAsset) {
        Set-Content -Path $cudartFile -Value $cudartAsset.name -NoNewline
    }

    Write-Host "`nUpdated llama.cpp to $resolvedTag." -ForegroundColor Green
    & (Join-Path $Dest "llama-server.exe") --list-devices

    # 7. Restart llama-swap automatically if it was running via Task Scheduler
    if ($wasRunning) {
        if (Get-ScheduledTask -TaskName "llama-swap" -ErrorAction SilentlyContinue) {
            Start-ScheduledTask -TaskName "llama-swap"
            Write-Host "Restarted 'llama-swap' scheduled task." -ForegroundColor Green
        } else {
            Write-Host "llama-swap was stopped for the update - restart it manually." -ForegroundColor Yellow
        }
    }
}
finally {
    foreach ($f in $tempFiles) {
        Remove-Item -Path $f -Force -ErrorAction SilentlyContinue
    }
}
```
### Usage
 
 **First run** or a normal update:
```powershell
powershell -ExecutionPolicy Bypass -File C:\AI\update-llama.ps1
```

or **pin** to a stable build (ie `b13368`):
```powershell
powershell -ExecutionPolicy Bypass -File C:\AI\update-llama.ps1 -Tag b13368
```

**Force a fresh reinstall of both zips** (including the CUDA runtime DLLs):
```powershell
powershell -ExecutionPolicy Bypass -File C:\AI\update-llama.ps1 -Force
```

**Fallback to CUDA 12.x** (if you ever test on an older NVIDIA driver):
```powershell
powershell -ExecutionPolicy Bypass -File C:\AI\update-llama.ps1 -CudaMajor 12
```

📝 Note: `llama-swap.exe` lives safely inside `C:\AI\bin` alongside `llama-server.exe` and won't be touched by `Expand-Archive`.


### Install `llama-swap`
Download the latest `windows_amd64` release zip from `mostlygeek/llama-swap` on GitHub and drop `llama-swap.exe` into `C:\AI\bin`. Save this as **`C:\AI\update-llama-swap.ps1`**:
- grabs the latest `llama-swap_*_windows_amd64.zip` from the `mostlygeek/llama-swap` GitHub
- extracts only **`llama-swap.exe`** into **`C:\AI\bin`**
- restarts your scheduled task if it was already running
```powershell
param(
    [string]$Dest = "C:\AI\bin",
    [string]$Tag = "",
    [switch]$Force
)

$ErrorActionPreference = "Stop"
$ProgressPreference    = "SilentlyContinue"
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

New-Item -ItemType Directory -Force -Path $Dest | Out-Null

$headers = @{ "User-Agent" = "llama-swap-updater" }
$pattern = "^llama-swap_.*_windows_amd64\.zip$"

# 1. Resolve target release (specific -Tag, latest, or newest with a Windows amd64 zip)
if ($Tag) {
    $release = Invoke-RestMethod -Uri "https://api.github.com/repos/mostlygeek/llama-swap/releases/tags/$Tag" -Headers $headers
} else {
    $release = Invoke-RestMethod -Uri "https://api.github.com/repos/mostlygeek/llama-swap/releases/latest" -Headers $headers
    if (-not ($release.assets | Where-Object { $_.name -match $pattern })) {
        $releases = Invoke-RestMethod -Uri "https://api.github.com/repos/mostlygeek/llama-swap/releases?per_page=10" -Headers $headers
        $release = $releases | Where-Object {
            -not $_.draft -and ($_.assets | Where-Object { $_.name -match $pattern })
        } | Select-Object -First 1
    }
}

if (-not $release) {
    throw "Could not find a llama-swap release with a windows_amd64 zip."
}

$resolvedTag = $release.tag_name
$versionFile = Join-Path $Dest ".llama-swap-version"
$targetExe   = Join-Path $Dest "llama-swap.exe"

if (-not $Force -and (Test-Path $targetExe) -and (Test-Path $versionFile) -and ((Get-Content $versionFile -Raw).Trim() -eq $resolvedTag)) {
    Write-Host "llama-swap is already up to date ($resolvedTag)." -ForegroundColor Green
    exit 0
}

$asset = $release.assets | Where-Object { $_.name -match $pattern } | Select-Object -First 1
if (-not $asset) {
    throw "Could not find a windows_amd64 asset in release $resolvedTag."
}

# 2. Download and unpack into TEMP first (before stopping running services)
$zipPath    = Join-Path $env:TEMP $asset.name
$extractDir = Join-Path $env:TEMP ("llama-swap-extract-" + [Guid]::NewGuid().ToString("N"))

try {
    Write-Host "Downloading $($asset.name) ($resolvedTag)..." -ForegroundColor Cyan
    Invoke-WebRequest -Uri $asset.browser_download_url -OutFile $zipPath -Headers $headers

    Expand-Archive -Path $zipPath -DestinationPath $extractDir -Force
    $exe = Get-ChildItem -Path $extractDir -Filter "llama-swap.exe" -Recurse | Select-Object -First 1
    if (-not $exe) {
        throw "llama-swap.exe was not found inside $($asset.name)."
    }

    # 3. Stop llama-swap (and any child llama-server processes) so the binary is unlocked
    $wasRunning = @(Get-Process -Name "llama-swap" -ErrorAction SilentlyContinue).Count -gt 0
    Get-Process -Name "llama-swap", "llama-server" -ErrorAction SilentlyContinue | Stop-Process -Force
    Start-Sleep -Milliseconds 500

    # 4. Copy llama-swap.exe into C:\AI\bin and record installed tag
    Copy-Item -Path $exe.FullName -Destination $targetExe -Force
    Set-Content -Path $versionFile -Value $resolvedTag -NoNewline

    Write-Host "`nUpdated llama-swap to $resolvedTag." -ForegroundColor Green
    & $targetExe --version

    # 5. Restart scheduled task if it was running before the update
    if ($wasRunning) {
        if (Get-ScheduledTask -TaskName "llama-swap" -ErrorAction SilentlyContinue) {
            Start-ScheduledTask -TaskName "llama-swap"
            Write-Host "Restarted 'llama-swap' scheduled task." -ForegroundColor Green
        } else {
            Write-Host "llama-swap was stopped for the update - restart it manually." -ForegroundColor Yellow
        }
    }
}
finally {
    Remove-Item -Path $zipPath -Force -ErrorAction SilentlyContinue
    Remove-Item -Path $extractDir -Recurse -Force -ErrorAction SilentlyContinue
}
```

or run `winget install llama-swap` if you dont care about it sitting in the `bin` folder on C.
### Usage
Install or update:
```ps
powershell -ExecutionPolicy Bypass -File C:\AI\update-llama-swap.ps1
```

Pin specific version:
```ps
powershell -ExecutionPolicy Bypass -File C:\AI\update-llama-swap.ps1 -Tag v285
```
## 2. Verify CUDA0 and CUDA1 GPU
📝 Note: Do not skip - CUDA index order often differs from Task Manager

Run `llama-server` with `--list-devices` to see which card is `CUDA0` and which is `CUDA1`:

PowerShell
```powershell
C:\AI\bin\llama-server.exe --list-devices
```

- Note exact order printed (for example, `CUDA0: NVIDIA GeForce RTX 5060 Ti` and `CUDA1: NVIDIA GeForce RTX 5060`).  
- If cards show up in reverse order, swap `CUDA0` and `CUDA1` in the `macros:` section of `config.yaml` below.  

Current
```sh
  CUDA0: NVIDIA GeForce RTX 5060 Ti (16283 MiB, 15172 MiB free)
  CUDA1: NVIDIA GeForce RTX 5060 (8123 MiB, 7031 MiB free)
  CUDA2: NVIDIA GeForce RTX 2060 (6143 MiB, 5103 MiB free)
```

## 3. Generate a LAN API key  
Keeps bearer token out of `config.yaml` and backups

generate a random key and store it in a Windows environment variable `LLAMA_SWAP_KEY` rather than hardcoding it in YAML, never hardcode secrets

PowerShell

```powershell
$bytes = New-Object byte[] 32
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$key = "sk-local-" + ([BitConverter]::ToString($bytes) -replace '-', '').ToLower()
[Environment]::SetEnvironmentVariable("LLAMA_SWAP_KEY", $key, "User")
$env:LLAMA_SWAP_KEY = $key
"Save this key for VSCodium: $key"
```

Save to environment variable:
```powershell
$myKey = "YOUR_EXISTING_KEY"
[Environment]::SetEnvironmentVariable("LLAMA_SWAP_KEY", $myKey, "User")
$env:LLAMA_SWAP_KEY = $myKey
"Saved and loaded: $env:LLAMA_SWAP_KEY"
```


See here for more variable set up and testing with a small model (preferred):
[[llama swap set env for cache]]


## 4. Validate the config and run a local test
Save the **Starter `config.yaml`** block below to `C:\AI\llama-swap\config.yaml`, updating the drive paths and `.gguf` filenames to match the models I have on hand 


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

## 5. Allow port 8080 on private LAN and enable auto restart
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

Use workstation's LAN IP (`http://YOUR_WORKSTATION_IP:8080/v1`) and your `LLAMA_SWAP_KEY` in whichever VSCodium extension I run (Continue, Roo Code, Cline, or `llama.vscode`):

- **Autocomplete / FIM:** Model ID `fim-8gb` _(supports both `/v1/completions` and `llama-server`'s native `/infill` endpoint through `llama-swap`)_
- **Daily Coding / Chat:** Model ID `coder-16gb` _(runs concurrently with `fim-8gb` on the 16GB card)_
- **Heavy Refactor / Architecture:** Model ID `coder-24gb` _(automatically unloads both smaller models to claim all 24GB)_

Make sure `llama-swap` is running with `--listen 0.0.0.0:8080`, then grab the workstation's IPv4 address and confirm its network profile is **Private**:

PowerShell

```powershell
# Start llama-swap (keep open during the test)
C:\AI\bin\llama-swap.exe --config C:\AI\llama-swap\config.test.yaml --listen 0.0.0.0:8080
```

In a second PowerShell window, check your IP and network profile:

PowerShell

```powershell
Get-NetIPConfiguration |
  Where-Object { $_.IPv4DefaultGateway } |
  Select-Object InterfaceAlias, @{N="IPv4";E={$_.IPv4Address.IPAddress}}

Get-NetConnectionProfile | Select-Object Name, InterfaceAlias, NetworkCategory
```


**Option A — Browser (fastest, no key typing in shell):** Open **`http://WORKSTATION_IP:8080/ui/`** in Firefox on your laptop and enter your `LLAMA_SWAP_KEY` at the sign-in prompt. If the dashboard loads and you can send a quick message to `test-8gb` in the Playground, Wi-Fi routing, the Windows firewall rule, and inference are all verified.

## 7. redirect both caches off `C:` permanently in **PowerShell**
`llama.cpp` [defaults](https://github.com/ggml-org/llama.cpp/issues/7252) to downloading multi-gigabyte files onto `C:`—either into `%LOCALAPPDATA%\llama.cpp` or `C:\Users\russd\.cache\huggingface\hub`. 
```ps
New-Item -ItemType Directory -Force -Path "D:\AI\cache\llama", "D:\AI\cache\hf"
[Environment]::SetEnvironmentVariable("LLAMA_CACHE", "D:\AI\cache\llama", "User")
[Environment]::SetEnvironmentVariable("HF_HOME", "D:\AI\cache\hf", "User")
```

`C:\AI` stays permanently tiny while other drives handle all heavy storage and cache writes.

### Starter `C:\AI\llama-swap\config.yaml`

This uses `llama-swap`'s **`macros`** (so paths and common Blackwell flags live in one place) and the **`matrix`** router so `fim-8gb` stays resident on the 8GB card while `coder-16gb` or `chat-16gb` swaps on the 16GB card—and requesting `coder-24gb` automatically clears both cards.

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/mostlygeek/llama-swap/main/config-schema.json

healthCheckTimeout: 180

# Requires clients (and /ui/) to present your LLAMA_SWAP_KEY environment variable
apiKeys:
  - "${env.LLAMA_SWAP_KEY}"

macros:
  # Adjust bin/model paths to match your drive letters (990 Pro for daily, E: ADATA for overflow)
  server: "C:/AI/bin/llama-server.exe"
  fast_models: "D:/AI/models"
  overflow_models: "E:/AI/models"

  # Swap CUDA0 / CUDA1 here if --list-devices showed your 8GB card as CUDA0
  gpu_16gb: "CUDA0"
  gpu_8gb: "CUDA1"

  # Base flags: loopback-only child server, Flash Attention, Q8 KV cache, single-user slot
  # Note: Never add --tools all on a LAN-accessible server
  base_flags: >-
    --host 127.0.0.1
    --port ${PORT}
    -ngl 99
    -fa on
    -ctk q8_0
    -ctv q8_0
    -np 1

models:
  # 1) Fast FIM / Autocomplete pinned strictly to the RTX 5060 8GB
  "fim-8gb":
    ttl: 900
    cmd: >-
      ${server} ${base_flags}
      -dev ${gpu_8gb}
      -m "${fast_models}/qwen2.5-coder-7b-q4_k_m.gguf"
      -c 16384
      --cache-reuse 256

  # 2) Daily Coding / Agent model pinned strictly to the RTX 5060 Ti 16GB
  "coder-16gb":
    ttl: 600
    aliases:
      - "coder"
    cmd: >-
      ${server} ${base_flags}
      -dev ${gpu_16gb}
      -m "${fast_models}/qwen3-coder-14b-ud-q4_k_xl.gguf"
      -c 32768
      --jinja

  # 3) Overflow / Secondary 16GB model loaded directly from the ADATA E: drive
  "chat-16gb":
    ttl: 600
    aliases:
      - "chat"
    cmd: >-
      ${server} ${base_flags}
      -dev ${gpu_16gb}
      -m "${overflow_models}/gemma-3-12b-it-q6_k.gguf"
      -c 32768
      --jinja

  # 4) Heavy 24GB model split across BOTH GPUs (layer mode, ~68% / 32% ratio)
  # If your 16GB card drives your monitor, try -ts 14,7 to leave ~1-2 GB headroom for Windows
  "coder-24gb":
    ttl: 600
    aliases:
      - "big"
    cmd: >-
      ${server} ${base_flags}
      -dev ${gpu_16gb},${gpu_8gb}
      -sm layer
      -ts 15,7
      -m "${fast_models}/qwen3-32b-ud-q4_k_xl.gguf"
      -c 24576
      --jinja

# Swap Matrix: defines which models are allowed to share VRAM simultaneously
routing:
  router:
    use: matrix
    settings:
      matrix:
        vars:
          fim: "fim-8gb"
          c16: "coder-16gb"
          ch16: "chat-16gb"
          big24: "coder-24gb"
        evict_costs:
          fim: 10 # Prefer keeping FIM loaded on the 8GB card when swapping 16GB models
        sets:
          dual_gpu: "fim & (c16 | ch16)"
          full_rig: "big24"
```


## Quick Validation Checklist

Validate syntax before launching:
PowerShell

```powershell
C:\AI\bin\llama-swap.exe --config C:\AI\llama-swap\config.yaml --validate
```

Confirm zero spill onto the RTX 2060: 
1. Load `coder-24gb` from http://localhost:8080/ui/ 
2. run `nvidia-smi`—you should see `llama-server.exe` only on GPU 0 and GPU 1, while GPU 2 (RTX 2060) stays dedicated to Windows display processes.

If `coder-16gb` or `coder-24gb` hits an OOM on a long prompt: With `--fit off`, you have direct control—either lower `-c` by 8192 or drop `-ctk/-ctv` from `q8_0` to `q4_0` on that single entry (`Qwen3.8-27B` handles `q4_0` KV cache cleanly because only 16 of its 64 layers hold KV cache).
## Tuning Notes for Your Rig

- **Forward slashes in YAML paths:** Always use forward slashes (`C:/AI/bin/...`) inside `config.yaml` on Windows so YAML doesn't misread backslashes as escape sequences.
    
- **Fine-tuning `-ts` on `coder-24gb`:** `llama-server` splits both model layers and KV cache across devices in `-sm layer` mode. If you hit an OOM on whichever card drives your display, nudge its number down slightly (for example, `-ts 14,7` if `CUDA0` is your display card, or `-ts 15,6` if `CUDA1` drives the display) or drop `-c` from `24576` to `16384`.
    
- **Instant VRAM clear for ComfyUI:** Beyond the 10-minute `ttl` auto-unloads, you can bookmark `http://YOUR_WORKSTATION_IP:8080/ui/` (or send a quick `POST /unload` request) to dump every loaded LLM out of VRAM in a couple of seconds before kicking off a heavy Flux workflow.
    
- **Safety on LAN:** Keep `--tools all` off on `llama-server` whenever it is reachable over the network, and leave port `8080` unforwarded on your router so only devices on your home LAN can reach it.