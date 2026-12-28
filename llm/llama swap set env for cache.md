---
tags:
  - ai
  - llm
  - llama
  - llama-swap
  - local-ai
---
```powershell
[Environment]::GetEnvironmentVariables("User").GetEnumerator() | Where-Object { $_.Key -match "LLAMA|HF" }
[Environment]::GetEnvironmentVariables("Machine").GetEnumerator() | Where-Object { $_.Key -match "LLAMA|HF" }
```
If `LLAMA_CACHE` came back missing, paste this once—adjust `D:` if your cache/scratch SSD uses a different letter:
```powershell
New-Item -ItemType Directory -Force -Path "D:\AI\cache\llama", "D:\AI\cache\hf" | Out-Null
[Environment]::SetEnvironmentVariable("LLAMA_CACHE", "D:\AI\cache\llama", "User")
[Environment]::SetEnvironmentVariable("HF_HOME", "D:\AI\cache\hf", "User")

$env:LLAMA_CACHE = "D:\AI\cache\llama"
$env:HF_HOME     = "D:\AI\cache\hf"
$env:LLAMA_CACHE
```



Check whether `LLAMA_CACHE` is already saved, or create and load it into your current window in one block (swap `D:` if your cache/scratch drive uses a different letter):
```powershell
$savedCache = [Environment]::GetEnvironmentVariable("LLAMA_CACHE", "User") if (-not $savedCache) { $savedCache = "D:\AI\cache\llama" New-Item -ItemType Directory -Force -Path $savedCache, "D:\AI\cache\hf" | Out-Null [Environment]::SetEnvironmentVariable("LLAMA_CACHE", $savedCache, "User") [Environment]::SetEnvironmentVariable("HF_HOME", "D:\AI\cache\hf", "User") } $env:LLAMA_CACHE = $savedCache $env:HF_HOME = [Environment]::GetEnvironmentVariable("HF_HOME", "User") "LLAMA_CACHE = $env:LLAMA_CACHE" "HF_HOME = $env:HF_HOME"
```

proper response:
```sh
LLAMA_CACHE = D:\AI\cache\llama
HF_HOME     = D:\AI\cache\hf
```

## 2. Run a solo llama-server sanity check
:Optional - also pre-caches the 397 MB model so llama-swap starts instantly.

Launch `llama-server.exe` by itself on your RTX 5060 Ti (`CUDA0`) to verify CUDA 13 works before adding `llama-swap`:

```powershell
C:\AI\bin\llama-server.exe -hf unsloth/Qwen3-0.6B-GGUF:Q4_K_M -dev CUDA0 -ngl 99 --port 8081
```

- Wait for the ~397 MB download to finish into `D:\AI\cache\llama` and the log to show the server is listening.

- Open **`[http://127.0.0.1:8081](http://127.0.0.1:8081)`** in Firefox and send `"hello"` in the built-in web UI to confirm it replies.
![[{F6B6857B-9B9A-4FE3-90FC-52FAE26FF364}.png]]
- Press **`Ctrl+C`** in PowerShell to stop the solo server and free VRAM before starting `llama-swap`.

## 3. Save the updated config.test.yaml

To C:\AI\llama-swap\config.test.yaml

then save this updated `config.test.yaml`. 
- points all three slots at `-hf unsloth/Qwen3-0.6B-GGUF:Q4_K_M` (reusing your `LLAMA_CACHE` copy), 
- excludes `CUDA2` (RTX 2060) for display-only, 
- sets 60-second idle `ttl`:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/mostlygeek/llama-swap/main/config-schema.json

healthCheckTimeout: 120

apiKeys:
  - "${env.LLAMA_SWAP_KEY}"

macros:
  server: "C:/AI/bin/llama-server.exe"
  test_hf: "unsloth/Qwen3-0.6B-GGUF:Q4_K_M"
  gpu_16gb: "CUDA0"
  gpu_8gb: "CUDA1"
  base_flags: >-
    --host 127.0.0.1
    --port ${PORT}
    -ngl 99
    --fit off
    -fa on
    -ctk q8_0
    -ctv q8_0
    -c 4096
    -np 1

models:
  "test-8gb":
    ttl: 60
    cmd: "${server} ${base_flags} -dev ${gpu_8gb} -hf ${test_hf} --jinja"

  "test-16gb":
    ttl: 60
    cmd: "${server} ${base_flags} -dev ${gpu_16gb} -hf ${test_hf} --jinja"

  "test-split":
    ttl: 60
    cmd: "${server} ${base_flags} -dev ${gpu_16gb},${gpu_8gb} -sm layer -ts 15,7 -hf ${test_hf} --jinja"

routing:
  router:
    use: matrix
    settings:
      matrix:
        vars:
          g8: "test-8gb"
          g16: "test-16gb"
          split: "test-split"
        evict_costs:
          g8: 10
        sets:
          dual_solo: "g8 & g16"
          full_blackwell: "split"
```

## 4. Validate and Start llama-swap

check whether windows has key
```
$savedKey = [Environment]::GetEnvironmentVariable("LLAMA_SWAP_KEY", "User")
if ($savedKey) {
    $env:LLAMA_SWAP_KEY = $savedKey
    "Found saved key: $env:LLAMA_SWAP_KEY"
} else {
    "LLAMA_SWAP_KEY is not saved in User env vars yet."
}
```

- **If it prints your key:** You're all set—`$env:LLAMA_SWAP_KEY` is now loaded into this window, and you can skip straight to **Step 3** below.
    
- **If it says not saved yet** (for example, if you generated your own key in a password manager or notepad): Run **Step 2** to bind your existing key to `LLAMA_SWAP_KEY`
### Only If Needed: Save Your Existing Key to `LLAMA_SWAP_KEY`

Replace `YOUR_EXISTING_KEY` with the key you already generated:

PowerShell

```powershell
$myKey = "YOUR_EXISTING_KEY"
[Environment]::SetEnvironmentVariable("LLAMA_SWAP_KEY", $myKey, "User")
$env:LLAMA_SWAP_KEY = $myKey
"Saved and loaded: $env:LLAMA_SWAP_KEY"
```

### Validate and Start `llama-swap` (No Key Generation Block Needed)

With both `LLAMA_CACHE` and `LLAMA_SWAP_KEY` loaded in your current window, run just these two lines:

PowerShell

```powershell
C:\AI\bin\llama-swap.exe --config C:\AI\llama-swap\config.test.yaml --validate
C:\AI\bin\llama-swap.exe --config C:\AI\llama-swap\config.test.yaml --listen 0.0.0.0:8080
```
Passing `--validate` confirms `llama-swap` successfully resolved `${env.LLAMA_SWAP_KEY}` from your environment (it errors out if the variable is empty or unset).

Press `ctrl+c` to close the server

### Prove Your Key Actually Works

In a second PowerShell window, test both an authenticated request and an unauthenticated one (`llama-swap` accepts your key via `Authorization: Bearer`, `x-api-key`, HTTP Basic auth, or the `/ui/` login screen):

PowerShell

```powershell
$key = [Environment]::GetEnvironmentVariable("LLAMA_SWAP_KEY", "User")

# Should succeed and return test-8gb, test-16gb, test-split
Invoke-RestMethod -Uri "http://localhost:8080/v1/models" -Headers @{ Authorization = "Bearer $key" }

# Optional: confirm requests WITHOUT the key are rejected with 401 Unauthorized
try { Invoke-RestMethod -Uri "http://localhost:8080/v1/models" } catch { $_.Exception.Message }
```

Once the first call lists your three test models with:

```powershell
{@{id=test-16gb; object=model; created=1797984195; owned_by=llama-swap; meta=; status=}, @{id=test-8gb; object=model...
```
- confirms `llama-swap` is up, `config.test.yaml` parsed cleanly, and your `LLAMA_SWAP_KEY` Bearer auth worked. PowerShell only truncated the display because `.data` is a nested array—`test-split` is right behind `test-8gb`

-  the second returns `401 (Unauthorized)`, your key is wired in properly—and you can paste that exact same key into `http://localhost:8080/ui/` in Firefox or your VSCodium extension later.


Now run the live dual-GPU check in that same second PowerShell window. This exercises all three matrix states—solo concurrency on both Blackwell cards, automatic eviction into a 2-GPU layer split, and a full VRAM clear via `POST /api/models/unload`:

PowerShell
```powershell
$key = [Environment]::GetEnvironmentVariable("LLAMA_SWAP_KEY", "User")
$hdr = @{ Authorization = "Bearer $key" }

function Test-Slot($model) {
    $body = @{
        model      = $model
        max_tokens = 32
        messages   = @(@{ role = "user"; content = "/no_think Reply with just: OK from $model" })
    } | ConvertTo-Json -Depth 4
    $r = Invoke-RestMethod -Uri "http://localhost:8080/v1/chat/completions" -Method Post -Headers $hdr -ContentType "application/json" -Body $body
    Write-Host "$model -> $($r.choices[0].message.content)" -ForegroundColor Green
}

# 1) Load RTX 5060 (CUDA1) + RTX 5060 Ti (CUDA0) concurrently
Test-Slot "test-8gb"
Test-Slot "test-16gb"
Write-Host "`n--- Check 1: Expect TWO llama-server PIDs (5060 Ti + 5060), ZERO on 2060 ---" -ForegroundColor Cyan
nvidia-smi --query-compute-apps=gpu_name,pid,process_name,used_memory --format=csv

# 2) Trigger 2-GPU split (evicts both solo processes and splits layers across CUDA0 + CUDA1)
Test-Slot "test-split"
Write-Host "`n--- Check 2: Expect ONE PID spanning BOTH 5060 Ti + 5060, ZERO on 2060 ---" -ForegroundColor Cyan
nvidia-smi --query-compute-apps=gpu_name,pid,process_name,used_memory --format=csv

# 3) Unload all running models (use POST /api/models/unload/<model_id> later to drop just one)
Invoke-RestMethod -Uri "http://localhost:8080/api/models/unload" -Method Post -Headers $hdr | Out-Null
Start-Sleep -Seconds 2
Write-Host "`n--- Check 3: Expect ZERO llama-server processes ---" -ForegroundColor Cyan
nvidia-smi --query-compute-apps=gpu_name,pid,process_name,used_memory --format=csv
```
### Usage
```powershell
powershell -ExecutionPolicy Bypass -File C:\AI\test-swap.ps1
```
### What to Look For

- **First call delay:** If you skipped the solo sanity check, `test-8gb` will pause for a few seconds while `llama-server` downloads the ~397 MB model into your `LLAMA_CACHE` folder on `D:`. After that, `test-16gb` and `test-split` reuse the cached file immediately.
    
- **Check 1:** Two separate `llama-server.exe` PIDs—one on the **RTX 5060 Ti** and one on the **RTX 5060**, with nothing on the **RTX 2060**.
    
- **Check 2:** Both old PIDs drop out and a single `llama-server.exe` PID appears on both the **5060 Ti** and **5060** simultaneously.
    
- **Check 3:** No `llama-server.exe` compute processes remain on any GPU.

good test
```powershell
test-8gb -> OK from test-8gb
test-16gb -> OK from test-16gb
```

in terminal 2:

```sh
--- Check 1: Expect TWO llama-server PIDs (5060 Ti + 5060), ZERO on 2060 ---
gpu_name, pid, process_name, used_gpu_memory [MiB]
NVIDIA GeForce RTX 5060, 10100, C:\AI\bin\llama-server.exe, [N/A]
NVIDIA GeForce RTX 2060, 7892, C:\Windows\SystemApps\MicrosoftWindows.Client.CBS_cw5n1h2txyewy\CrossDeviceResume.exe, [N/A]
NVIDIA GeForce RTX 2060, 7560, C:\Windows\explorer.exe, [N/A]
NVIDIA GeForce RTX 2060, 8728, C:\Windows\SystemApps\MicrosoftWindows.Client.CBS_cw5n1h2txyewy\SearchHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 8752, C:\Windows\SystemApps\Microsoft.Windows.StartMenuExperienceHost_cw5n1h2txyewy\StartMenuExperienceHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 9296, C:\Windows\SystemApps\ShellExperienceHost_cw5n1h2txyewy\ShellExperienceHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 7416, C:\Program Files (x86)\Microsoft\EdgeWebView\Application\159.0.4402.55\msedgewebview2.exe, [N/A]
NVIDIA GeForce RTX 2060, 11980, C:\Users\russd\AppData\Local\Programs\UniGetUI\UniGetUI.exe, [N/A]
NVIDIA GeForce RTX 2060, 12872, C:\Windows\SystemApps\MicrosoftWindows.Client.CBS_cw5n1h2txyewy\TextInputHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 13852, C:\Program Files\Mozilla Firefox\firefox.exe, [N/A]
NVIDIA GeForce RTX 2060, 12780, C:\Program Files\Mozilla Firefox\firefox.exe, [N/A]
NVIDIA GeForce RTX 2060, 3640, C:\Program Files (x86)\Steam\bin\cef\cef.win64\steamwebhelper.exe, [N/A]
NVIDIA GeForce RTX 2060, 4360, C:\Users\russd\AppData\Roaming\64Gram\64Gram.exe, [N/A]
NVIDIA GeForce RTX 2060, 12568, C:\Windows\System32\ApplicationFrameHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 6464, C:\Windows\ImmersiveControlPanel\SystemSettings.exe, [N/A]
NVIDIA GeForce RTX 2060, 15916, C:\Program Files (x86)\Microsoft\EdgeWebView\Application\159.0.4402.55\msedgewebview2.exe, [N/A]
NVIDIA GeForce RTX 2060, 11792, C:\Users\russd\AppData\Local\Programs\Obsidian\Obsidian.exe, [N/A]
NVIDIA GeForce RTX 2060, 18452, C:\Users\russd\AppData\Local\Programs\KopiaUI\KopiaUI.exe, [N/A]
NVIDIA GeForce RTX 2060, 3884, C:\Windows\SystemApps\Microsoft.Windows.AppRep.ChxApp_cw5n1h2txyewy\CHXSmartScreen.exe, [N/A]
NVIDIA GeForce RTX 2060, 9064, C:\Users\russd\AppData\Local\Programs\VSCodium\VSCodium.exe, [N/A]
NVIDIA GeForce RTX 2060, 3696, C:\Windows\System32\ShellHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 20048, C:\Program Files\WindowsApps\Microsoft.WindowsTerminal_1.25.3551.0_x64__8wekyb3d8bbwe\WindowsTerminal.exe, [N/A]
NVIDIA GeForce RTX 5060 Ti, 14088, C:\Program Files (x86)\Steam\steam.exe, [N/A]
NVIDIA GeForce RTX 5060 Ti, 22284, C:\AI\bin\llama-server.exe, [N/A]
test-split -> OK from test-split

--- Check 2: Expect ONE PID spanning BOTH 5060 Ti + 5060, ZERO on 2060 ---
gpu_name, pid, process_name, used_gpu_memory [MiB]
NVIDIA GeForce RTX 5060, 22456, C:\AI\bin\llama-server.exe, [N/A]
NVIDIA GeForce RTX 2060, 7892, C:\Windows\SystemApps\MicrosoftWindows.Client.CBS_cw5n1h2txyewy\CrossDeviceResume.exe, [N/A]
NVIDIA GeForce RTX 2060, 7560, C:\Windows\explorer.exe, [N/A]
NVIDIA GeForce RTX 2060, 8728, C:\Windows\SystemApps\MicrosoftWindows.Client.CBS_cw5n1h2txyewy\SearchHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 8752, C:\Windows\SystemApps\Microsoft.Windows.StartMenuExperienceHost_cw5n1h2txyewy\StartMenuExperienceHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 9296, C:\Windows\SystemApps\ShellExperienceHost_cw5n1h2txyewy\ShellExperienceHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 7416, C:\Program Files (x86)\Microsoft\EdgeWebView\Application\159.0.4402.55\msedgewebview2.exe, [N/A]
NVIDIA GeForce RTX 2060, 11980, C:\Users\russd\AppData\Local\Programs\UniGetUI\UniGetUI.exe, [N/A]
NVIDIA GeForce RTX 2060, 12872, C:\Windows\SystemApps\MicrosoftWindows.Client.CBS_cw5n1h2txyewy\TextInputHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 13852, C:\Program Files\Mozilla Firefox\firefox.exe, [N/A]
NVIDIA GeForce RTX 2060, 12780, C:\Program Files\Mozilla Firefox\firefox.exe, [N/A]
NVIDIA GeForce RTX 2060, 3640, C:\Program Files (x86)\Steam\bin\cef\cef.win64\steamwebhelper.exe, [N/A]
NVIDIA GeForce RTX 2060, 4360, C:\Users\russd\AppData\Roaming\64Gram\64Gram.exe, [N/A]
NVIDIA GeForce RTX 2060, 12568, C:\Windows\System32\ApplicationFrameHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 6464, C:\Windows\ImmersiveControlPanel\SystemSettings.exe, [N/A]
NVIDIA GeForce RTX 2060, 15916, C:\Program Files (x86)\Microsoft\EdgeWebView\Application\159.0.4402.55\msedgewebview2.exe, [N/A]
NVIDIA GeForce RTX 2060, 11792, C:\Users\russd\AppData\Local\Programs\Obsidian\Obsidian.exe, [N/A]
NVIDIA GeForce RTX 2060, 18452, C:\Users\russd\AppData\Local\Programs\KopiaUI\KopiaUI.exe, [N/A]
NVIDIA GeForce RTX 2060, 3884, C:\Windows\SystemApps\Microsoft.Windows.AppRep.ChxApp_cw5n1h2txyewy\CHXSmartScreen.exe, [N/A]
NVIDIA GeForce RTX 2060, 9064, C:\Users\russd\AppData\Local\Programs\VSCodium\VSCodium.exe, [N/A]
NVIDIA GeForce RTX 2060, 3696, C:\Windows\System32\ShellHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 20048, C:\Program Files\WindowsApps\Microsoft.WindowsTerminal_1.25.3551.0_x64__8wekyb3d8bbwe\WindowsTerminal.exe, [N/A]
NVIDIA GeForce RTX 5060 Ti, 14088, C:\Program Files (x86)\Steam\steam.exe, [N/A]
NVIDIA GeForce RTX 5060 Ti, 22456, C:\AI\bin\llama-server.exe, [N/A]

--- Check 3: Expect ZERO llama-server processes ---
gpu_name, pid, process_name, used_gpu_memory [MiB]
NVIDIA GeForce RTX 2060, 7892, C:\Windows\SystemApps\MicrosoftWindows.Client.CBS_cw5n1h2txyewy\CrossDeviceResume.exe, [N/A]
NVIDIA GeForce RTX 2060, 7560, C:\Windows\explorer.exe, [N/A]
NVIDIA GeForce RTX 2060, 8728, C:\Windows\SystemApps\MicrosoftWindows.Client.CBS_cw5n1h2txyewy\SearchHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 8752, C:\Windows\SystemApps\Microsoft.Windows.StartMenuExperienceHost_cw5n1h2txyewy\StartMenuExperienceHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 9296, C:\Windows\SystemApps\ShellExperienceHost_cw5n1h2txyewy\ShellExperienceHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 7416, C:\Program Files (x86)\Microsoft\EdgeWebView\Application\159.0.4402.55\msedgewebview2.exe, [N/A]
NVIDIA GeForce RTX 2060, 11980, C:\Users\russd\AppData\Local\Programs\UniGetUI\UniGetUI.exe, [N/A]
NVIDIA GeForce RTX 2060, 12872, C:\Windows\SystemApps\MicrosoftWindows.Client.CBS_cw5n1h2txyewy\TextInputHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 13852, C:\Program Files\Mozilla Firefox\firefox.exe, [N/A]
NVIDIA GeForce RTX 2060, 12780, C:\Program Files\Mozilla Firefox\firefox.exe, [N/A]
NVIDIA GeForce RTX 2060, 3640, C:\Program Files (x86)\Steam\bin\cef\cef.win64\steamwebhelper.exe, [N/A]
NVIDIA GeForce RTX 2060, 4360, C:\Users\russd\AppData\Roaming\64Gram\64Gram.exe, [N/A]
NVIDIA GeForce RTX 2060, 12568, C:\Windows\System32\ApplicationFrameHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 6464, C:\Windows\ImmersiveControlPanel\SystemSettings.exe, [N/A]
NVIDIA GeForce RTX 2060, 15916, C:\Program Files (x86)\Microsoft\EdgeWebView\Application\159.0.4402.55\msedgewebview2.exe, [N/A]
NVIDIA GeForce RTX 2060, 11792, C:\Users\russd\AppData\Local\Programs\Obsidian\Obsidian.exe, [N/A]
NVIDIA GeForce RTX 2060, 18452, C:\Users\russd\AppData\Local\Programs\KopiaUI\KopiaUI.exe, [N/A]
NVIDIA GeForce RTX 2060, 3884, C:\Windows\SystemApps\Microsoft.Windows.AppRep.ChxApp_cw5n1h2txyewy\CHXSmartScreen.exe, [N/A]
NVIDIA GeForce RTX 2060, 9064, C:\Users\russd\AppData\Local\Programs\VSCodium\VSCodium.exe, [N/A]
NVIDIA GeForce RTX 2060, 3696, C:\Windows\System32\ShellHost.exe, [N/A]
NVIDIA GeForce RTX 2060, 20048, C:\Program Files\WindowsApps\Microsoft.WindowsTerminal_1.25.3551.0_x64__8wekyb3d8bbwe\WindowsTerminal.exe, [N/A]
NVIDIA GeForce RTX 5060 Ti, 14088, C:\Program Files (x86)\Steam\steam.exe, [N/A]
```

In terminal one:

```sh
[INFO] performance: auto detected monitors: sysmon, nvidia-smi, d3dkmt
[INFO] llama-swap is reachable by all hosts on the network, use -listen localhost:8080 to restrict to loopback only
[INFO] llama-swap listening on http://0.0.0.0:8080
[INFO] unauthorized: GET /v1/models from [::1]:53011
[INFO] matrix: model=test-8gb starting (no models running)
[INFO] performance: pruned d3dkmt: everything it reports comes from nvidia-smi
[INFO] performance: running monitors: sysmon, nvidia-smi
[INFO] <test-8gb> Health check passed on http://localhost:5801/health
[INFO] <test-16gb> Health check passed on http://localhost:5800/health
[INFO] matrix: model=test-split set=full_blackwell dsl="split" evict=[test-16gb test-8gb] target=[test-split] cost=11
[INFO] <test-split> Health check passed on http://localhost:5802/health
```