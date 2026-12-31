matching config is at bottom

## PS Script for both servers

Here is the updated `start-dual-llama.ps1` with a **`-Status` switch** that queries `/health` on ports `9931` and `9932` (handling `200 ok`, `503 loading`, and unreachable states cleanly) and prints per-GPU VRAM usage via `nvidia-smi`\

emits a clean, structured JSON payload (health, `/v1/models` IDs, and `nvidia-smi` VRAM stats) when paired with `-Status`—without extra `Write-Host` banner lines breaking `ConvertFrom-Json` or `jq` pipelines.

exits with code **`1`** if either port `9931` or `9932` is not healthy (or **`0`** when both are healthy).

Usage  

- Check health & VRAM: 
```
.\start-dual-llama.ps1 -Status
```
- Start & wait: 
```
  .\start-dual-llama.ps1
```

- Stop both: 
```
.\start-dual-llama.ps1 -Stop
```
- Inspect health, `/v1/models` IDs, and VRAM: 
- ```
.\start-dual-llama.ps1 -Status
```

### Usage Examples

- **Pipe into PowerShell JSON parsing:**
    
    PowerShell
    
    ```powershell
    $snap = .\start-dual-llama.ps1 -Status -Json | ConvertFrom-Json
    $snap.endpoints | Select-Object role, port, healthy, models
    $snap.gpus | Select-Object index, role, memory_used_gib, memory_total_gib
    ```
    
- **Pipe into `jq` (if installed):**
    
    PowerShell
    
    ```powershell
    .\start-dual-llama.ps1 -Status -Json | jq '.gpus[] | {role, used_gib: .memory_used_gib}'
    ```
 **Note on startup timing:** During a `503` model load, `/v1/models` may return `(unavailable)` until the server finishes initializing.

## Script

```powershell
[CmdletBinding()]
param(
    [switch]$Stop,
    [switch]$Status,
    [switch]$Json,
    [int]$TimeoutSeconds = 180,
    [int]$PollIntervalSeconds = 2
)

Set-StrictMode -Version Latest
$ErrorActionPreference = "Stop"

# Paths — adjust to match your 2 TB Samsung 990 Pro / llama.cpp install
$LlamaServer = "C:\llama.cpp\llama-server.exe"
$MainModel   = "D:\models\Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf"
$FimModel    = "D:\models\Qwen2.5-Coder-7B-Q4_K_M.gguf"

# GPU indices (verify with: nvidia-smi --query-gpu=index,name,memory.total --format=csv)
$MainGpuId = "0"   # Zotac RTX 5060 Ti 16 GB
$FimGpuId  = "1"   # Zotac RTX 5060 SOLO 8 GB

$MainPort = 9931
$FimPort  = 9932
$PidFile  = Join-Path $env:TEMP "dual-llama-pids.json"

function Get-LlamaHealthState {
    param([Parameter(Mandatory)][int]$Port)

    $url = "http://127.0.0.1:$Port/health"
    try {
        $resp = Invoke-WebRequest -Uri $url -UseBasicParsing -TimeoutSec 3 -ErrorAction Stop
        $statusText = "HTTP $($resp.StatusCode)"
        if ($resp.Content) {
            $json = $resp.Content | ConvertFrom-Json -ErrorAction SilentlyContinue
            if ($json -and $json.status) {
                $statusText = $json.status
            }
        }
        return [PSCustomObject]@{
            Port      = $Port
            Reachable = $true
            Healthy   = ($resp.StatusCode -eq 200 -and $statusText -eq "ok")
            State     = $statusText
        }
    }
    catch {
        $code = $null
        if ($_.Exception.Response -and $_.Exception.Response.StatusCode) {
            $code = [int]$_.Exception.Response.StatusCode
        }
        if ($code -eq 503) {
            return [PSCustomObject]@{ Port = $Port; Reachable = $true; Healthy = $false; State = "loading (503)" }
        }
        return [PSCustomObject]@{ Port = $Port; Reachable = $false; Healthy = $false; State = "offline" }
    }
}

function Get-LlamaModelIdList {
    param([Parameter(Mandatory)][int]$Port)

    $url = "http://127.0.0.1:$Port/v1/models"
    try {
        $resp = Invoke-RestMethod -Uri $url -TimeoutSec 3 -ErrorAction Stop
        if ($resp -and $resp.data) {
            return @($resp.data | ForEach-Object { $_.id } | Where-Object { $_ })
        }
        return @()
    }
    catch {
        return @()
    }
}

function Get-GpuTelemetry {
    $nvidiaSmi = Get-Command "nvidia-smi" -ErrorAction SilentlyContinue
    if (-not $nvidiaSmi) {
        return @()
    }

    $queryArgs = @(
        "--query-gpu=index,name,memory.used,memory.total,utilization.gpu",
        "--format=csv,noheader,nounits"
    )
    $lines = & $nvidiaSmi.Source @queryArgs 2>$null
    if (-not $lines) {
        return @()
    }

    $gpus = foreach ($line in $lines) {
        $parts = $line -split ",\s*"
        if ($parts.Count -ge 5) {
            $idx, $name, $usedMiB, $totalMiB, $utilPct = $parts
            $role = if ($idx -eq $MainGpuId) { "main" } elseif ($idx -eq $FimGpuId) { "fim" } else { "other" }
            [PSCustomObject]@{
                index            = [int]$idx
                role             = $role
                name             = $name
                memory_used_mib  = [int]$usedMiB
                memory_total_mib = [int]$totalMiB
                memory_used_gib  = [math]::Round(([double]$usedMiB / 1024), 2)
                memory_total_gib = [math]::Round(([double]$totalMiB / 1024), 2)
                utilization_pct  = [int]$utilPct
            }
        }
    }
    return @($gpus)
}

function Get-DualLlamaStatusObject {
    $endpoints = foreach ($item in @(
        @{ Name = "main"; Port = $MainPort; Gpu = $MainGpuId }
        @{ Name = "fim";  Port = $FimPort;  Gpu = $FimGpuId }
    )) {
        $h = Get-LlamaHealthState -Port $item.Port
        $modelIds = if ($h.Reachable) { Get-LlamaModelIdList -Port $item.Port } else { @() }
        [PSCustomObject]@{
            role      = $item.Name
            port      = $item.Port
            gpu_index = [int]$item.Gpu
            url       = "http://127.0.0.1:$($item.Port)"
            reachable = $h.Reachable
            healthy   = $h.Healthy
            state     = $h.State
            models    = @($modelIds)
        }
    }

    $allHealthy = (@($endpoints | Where-Object { -not $_.healthy }).Count -eq 0)

    return [PSCustomObject]@{
        timestamp   = (Get-Date).ToString("o")
        all_healthy = $allHealthy
        endpoints   = @($endpoints)
        gpus        = @(Get-GpuTelemetry)
    }
}

function Show-DualLlamaStatus {
    param([switch]$AsJson)

    $statusObj = Get-DualLlamaStatusObject

    if ($AsJson) {
        [Console]::Out.WriteLine(($statusObj | ConvertTo-Json -Depth 5))
    }
    else {
        Write-Host "Endpoint Health & Loaded Models:" -ForegroundColor Cyan
        foreach ($ep in $statusObj.endpoints) {
            $modelText = if ($ep.models.Count -gt 0) { ($ep.models -join ", ") } elseif ($ep.reachable) { "(none reported)" } else { "(offline)" }
            $color = if ($ep.healthy) { "Green" } elseif ($ep.reachable) { "Yellow" } else { "DarkGray" }
            Write-Host ("  {0,-12} port {1} (GPU {2}): {3,-14} | models: {4}" -f $ep.role, $ep.port, $ep.gpu_index, $ep.state, $modelText) -ForegroundColor $color
        }

        Write-Host "`nGPU VRAM (nvidia-smi):" -ForegroundColor Cyan
        if ($statusObj.gpus.Count -eq 0) {
            Write-Host "  No GPU telemetry returned (nvidia-smi missing or unavailable)." -ForegroundColor Yellow
        }
        else {
            foreach ($g in $statusObj.gpus) {
                Write-Host ("  GPU {0} [{1,-5}] {2}: {3} / {4} GiB ({5} / {6} MiB) | Util {7}%" -f $g.index, $g.role, $g.name, $g.memory_used_gib, $g.memory_total_gib, $g.memory_used_mib, $g.memory_total_mib, $g.utilization_pct)
            }
        }
    }

    return $statusObj.all_healthy
}

function Stop-TrackedLlamaServers {
    $stoppedAny = $false

    if (Test-Path $PidFile) {
        try {
            $tracked = Get-Content -Raw -Path $PidFile | ConvertFrom-Json
            foreach ($entry in @($tracked.servers)) {
                if ($null -ne $entry.pid) {
                    $proc = Get-Process -Id ([int]$entry.pid) -ErrorAction SilentlyContinue
                    if ($proc) {
                        Write-Host "Stopping $($entry.name) (PID $($entry.pid), port $($entry.port))..." -ForegroundColor Yellow
                        Stop-Process -Id $proc.Id -Force -ErrorAction SilentlyContinue
                        $stoppedAny = $true
                    }
                }
            }
        }
        finally {
            Remove-Item -Path $PidFile -Force -ErrorAction SilentlyContinue
        }
    }

    # Fallback: stop any remaining llama-server.exe bound to $MainPort (9931) or $FimPort (9932) via CIM
    $portRegex = "(--port\s+($([regex]::Escape("$MainPort"))|$([regex]::Escape("$FimPort")))\b)"
    $targets = Get-CimInstance Win32_Process -Filter "Name = 'llama-server.exe'" -ErrorAction SilentlyContinue |
        Where-Object { $_.CommandLine -match $portRegex }

    foreach ($t in $targets) {
        Write-Host "Stopping stray llama-server.exe (PID $($t.ProcessId))..." -ForegroundColor Yellow
        Stop-Process -Id $t.ProcessId -Force -ErrorAction SilentlyContinue
        $stoppedAny = $true
    }

    if (-not $stoppedAny) {
        Write-Host "No running dual-llama instances found." -ForegroundColor DarkGray
    }
}

function Wait-ForLlamaHealth {
    param(
        [Parameter(Mandatory)][string]$Name,
        [Parameter(Mandatory)][int]$Port,
        [Parameter(Mandatory)][int]$ProcessId,
        [int]$TimeoutSec = 180,
        [int]$IntervalSec = 2
    )

    $url = "http://127.0.0.1:$Port/health"
    $deadline = (Get-Date).AddSeconds($TimeoutSec)

    Write-Host "Waiting for $Name ($url)..." -ForegroundColor Cyan

    while ((Get-Date) -lt $deadline) {
        $proc = Get-Process -Id $ProcessId -ErrorAction SilentlyContinue
        if (-not $proc) {
            throw "$Name (PID $ProcessId) exited before /health reported ok."
        }

        $h = Get-LlamaHealthState -Port $Port
        if ($h.Healthy) {
            Write-Host "  [OK] $Name is ready on port $Port (PID $ProcessId)." -ForegroundColor Green
            return
        }

        Start-Sleep -Seconds $IntervalSec
    }

    throw "Timed out after ${TimeoutSec}s waiting for $Name at $url."
}

function Start-PinnedLlamaServer {
    param(
        [Parameter(Mandatory)][string]$Name,
        [Parameter(Mandatory)][string]$GpuId,
        [Parameter(Mandatory)][int]$Port,
        [Parameter(Mandatory)][string[]]$ServerArgs
    )

    $quotedArgs = ($ServerArgs | ForEach-Object {
        if ($_ -match '\s') { '"' + $_ + '"' } else { $_ }
    }) -join ' '

    $cmdLine = "set `"CUDA_VISIBLE_DEVICES=$GpuId`" && `"$LlamaServer`" $quotedArgs"
    $proc = Start-Process -FilePath "cmd.exe" -ArgumentList @("/d", "/c", $cmdLine) -WindowStyle Normal -PassThru
    return $proc
}

if ($Stop) {
    Stop-TrackedLlamaServers
    exit 0
}

if ($Status) {
    $healthy = Show-DualLlamaStatus -AsJson:$Json
    if ($healthy) {
        exit 0
    }
    exit 1
}

if (-not (Test-Path $LlamaServer)) { throw "llama-server.exe not found at $LlamaServer" }
if (-not (Test-Path $MainModel))   { throw "Main model not found at $MainModel" }
if (-not (Test-Path $FimModel))    { throw "FIM model not found at $FimModel" }

$mainArgs = @(
    "-m", $MainModel,
    "--host", "127.0.0.1",
    "--port", "$MainPort",
    "-sm", "none",
    "-ngl", "99",
    "-c", "16384",
    "-fa", "on",
    "--cache-type-k", "q8_0",
    "--cache-type-v", "q8_0",
    "--jinja"
)

$fimArgs = @(
    "-m", $FimModel,
    "--host", "127.0.0.1",
    "--port", "$FimPort",
    "-sm", "none",
    "-ngl", "99",
    "-c", "8192",
    "-ub", "1024",
    "-b", "1024",
    "--cache-reuse", "256",
    "-fa", "on",
    "-n", "128",
    "--parallel", "1"
)

$mainProc = Start-PinnedLlamaServer -Name "Main Coding (16 GB)" -GpuId $MainGpuId -Port $MainPort -ServerArgs $mainArgs
Start-Sleep -Seconds 2
$fimProc  = Start-PinnedLlamaServer -Name "FIM Helper (8 GB)"   -GpuId $FimGpuId  -Port $FimPort  -ServerArgs $fimArgs

@{
    startedAt = (Get-Date).ToString("o")
    servers   = @(
        @{ name = "Main Coding"; port = $MainPort; pid = $mainProc.Id; gpu = $MainGpuId }
        @{ name = "FIM Helper";  port = $FimPort;  pid = $fimProc.Id;  gpu = $FimGpuId }
    )
} | ConvertTo-Json -Depth 3 | Set-Content -Path $PidFile -Encoding UTF8

try {
    Wait-ForLlamaHealth -Name "Main Coding (16 GB)" -Port $MainPort -ProcessId $mainProc.Id -TimeoutSec $TimeoutSeconds -IntervalSec $PollIntervalSeconds
    Wait-ForLlamaHealth -Name "FIM Helper (8 GB)"   -Port $FimPort  -ProcessId $fimProc.Id  -TimeoutSec $TimeoutSeconds -IntervalSec $PollIntervalSeconds
}
catch {
    Write-Warning $_.Exception.Message
    Write-Host "Cleaning up partially started servers..." -ForegroundColor Yellow
    Stop-TrackedLlamaServers
    throw
}

Write-Host "`nBoth servers are healthy:" -ForegroundColor Yellow
Write-Host "  Main (Chat/Edit): http://127.0.0.1:$MainPort/v1"
Write-Host "  FIM (Continue):   http://127.0.0.1:$FimPort"
```


## Config
```yaml
name: Dual-GPU Local Config
version: 1.0.0
schema: v1

models:
  - name: Main Coding (16GB - 9931)
    provider: openai
    model: local-main
    apiBase: http://127.0.0.1:9931/v1
    apiKey: not-needed
    roles:
      - chat
      - edit
      - apply
    capabilities:
      - tool_use
    defaultCompletionOptions:
      contextLength: 16384
      maxTokens: 4096

  - name: Local FIM (8GB - 9932)
    provider: llama.cpp
    model: Qwen2.5-Coder-7B-Q4_K_M
    apiBase: http://127.0.0.1:9932
    roles:
      - autocomplete
    autocompleteOptions:
      debounceDelay: 250
      maxPromptTokens: 1024
      onlyMyCode: true
```


## Monitoring script
Here is a compact `watch-dual-llama.ps1` script that polls `start-dual-llama.ps1 -Status -Json`, restarts only the unhealthy endpoint (`9931` or `9932`), enforces a **per-port cooldown** so it doesn't thrash during model loads, and tracks **max retries** (with an automatic window reset once a server stays healthy).

### Script
```powershell
[CmdletBinding()]
param(
    [string]$ScriptPath = (Join-Path $PSScriptRoot "start-dual-llama.ps1"),
    [string]$LlamaServer = "C:\llama.cpp\llama-server.exe",
    [string]$MainModel = "D:\models\Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf",
    [string]$FimModel = "D:\models\Qwen2.5-Coder-7B-Q4_K_M.gguf",
    [int]$PollIntervalSeconds = 30,
    [int]$CooldownSeconds = 120,
    [int]$MaxRetries = 3
)

Set-StrictMode -Version Latest
$ErrorActionPreference = "Stop"

$state = @{
    9931 = @{ retries = 0; lastRestart = [datetime]::MinValue; tripped = $false }
    9932 = @{ retries = 0; lastRestart = [datetime]::MinValue; tripped = $false }
}

while ($true) {
    $raw = & $ScriptPath -Status -Json 2>$null
    $exitCode = $LASTEXITCODE

    if ($exitCode -eq 0) {
        foreach ($port in @(9931, 9932)) {
            $state[$port].retries = 0
            $state[$port].tripped = $false
        }
    }
    elseif ($raw) {
        $snap = $raw | ConvertFrom-Json
        $now = Get-Date

        foreach ($ep in @($snap.endpoints | Where-Object { -not $_.healthy })) {
            $port = [int]$ep.port
            if (-not $state.ContainsKey($port)) { continue }

            $entry = $state[$port]
            if ($entry.tripped) { continue }

            $elapsed = ($now - $entry.lastRestart).TotalSeconds
            if ($elapsed -lt $CooldownSeconds) {
                Write-Host "[cooldown] Port $port still cooling down ($([int]($CooldownSeconds - $elapsed))s left)." -ForegroundColor DarkYellow
                continue
            }

            if ($entry.retries -ge $MaxRetries) {
                $entry.tripped = $true
                Write-Warning "[tripped] Port $port ($($ep.role)) hit MaxRetries ($MaxRetries); skipping further restarts."
                continue
            }

            $entry.retries++
            $entry.lastRestart = $now
            $model = if ($ep.role -eq "main") { $MainModel } else { $FimModel }

            Write-Warning "[restart] Port $port ($($ep.role)) unhealthy ($($ep.state)); attempt $($entry.retries)/$MaxRetries."

            Get-CimInstance Win32_Process -Filter "Name = 'llama-server.exe'" -ErrorAction SilentlyContinue |
                Where-Object { $_.CommandLine -match "--port\s+$port\b" } |
                ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }

            $argsList = if ($ep.role -eq "main") {
                "-m `"$model`" --host 127.0.0.1 --port $port -sm none -ngl 99 -c 16384 -fa on --cache-type-k q8_0 --cache-type-v q8_0 --jinja"
            }
            else {
                "-m `"$model`" --host 127.0.0.1 --port $port -sm none -ngl 99 -c 8192 -ub 1024 -b 1024 --cache-reuse 256 -fa on -n 128 --parallel 1"
            }

            $cmdLine = "set `"CUDA_VISIBLE_DEVICES=$($ep.gpu_index)`" && `"$LlamaServer`" $argsList"
            Start-Process -FilePath "cmd.exe" -ArgumentList @("/d", "/c", $cmdLine) -WindowStyle Normal | Out-Null
        }
    }

    Start-Sleep -Seconds $PollIntervalSeconds
}
```

### Operational Notes

- **Cooldown vs. cold load time:** Set `-CooldownSeconds` to at least your worst-case model load time (e.g., `120`–`240`s for a 30B GGUF) so a `503` loading state isn't counted as a crash.

- **Resetting a tripped port:** Once the underlying GPU/VRAM fault is fixed, restart the watchdog (or add a small check that clears `tripped` if `state` flips from `offline` to `loading (503)` via a manual start).