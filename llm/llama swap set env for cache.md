---
tags:
  - ai
  - llm
  - llama
  - llama-swap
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



