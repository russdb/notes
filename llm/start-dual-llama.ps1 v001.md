Archive for debugging

For normal day-to-day running, **no**—you won't need to keep `start-dual-llama.ps1` or `watch-dual-llama.ps1` in your active loop once `llama-swap` is running, because `llama-swap` already spawns, health-checks, swaps, and manages `llama-server` processes from `config.yaml`.

### When Those Scripts Are Still Worth Keeping
- **Ad-hoc manual bypass:** Quick debugging if you want to pin a single GGUF to one GPU outside `llama-swap`'s routing/matrix rules.

- **External/CI-style JSON snapshots:** Reusing the `-Status -Json` check logic in a one-off diagnostic script.

- **Host-level recovery outside the proxy:** Only if you hit a hung driver or orphaned process that `llama-swap` itself isn't clearing cleanly.

## `config.psd1`

save as config.psd1

```powershell
@{
    LlamaServer         = "C:\llama.cpp\llama-server.exe"
    MainModel           = "D:\models\Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf" # Swap if VRAM spills past 16 GB
    FimModel            = "D:\models\Qwen2.5-Coder-7B-Q4_K_M.gguf"
    MainGpuId           = "0"
    FimGpuId            = "1"
    MainPort            = 9931
    FimPort             = 9932
    MainContext         = 16384
    FimContext          = 8192
    TimeoutSeconds      = 180
    PollIntervalSeconds = 30
    CooldownSeconds     = 120
    MaxRetries          = 3
    MaxLogSizeMB        = 10
    MaxLogFiles         = 3
    LogPath             = "C:\scripts\logs\watch-dual-llama.log"
    StatePath           = "$env:TEMP\watch-dual-llama-state.json"
}
```

## `start-dual-llama.ps1`

### Usage

```powershell
.\start-dual-llama.ps1               # Launch both servers from config.psd1 and wait for /health
.\start-dual-llama.ps1 -Status       # Print human-readable health, loaded model IDs, and GPU VRAM
.\start-dual-llama.ps1 -Status -Json # Output machine-readable JSON (exit 0 if healthy, 1 otherwise)
.\start-dual-llama.ps1 -Stop         # Stop tracked and stray llama-server instances on 9931/9932
```

### Script

```powershell
[CmdletBinding()]
param(
    [string]$ConfigPath = (Join-Path $PSScriptRoot "config.psd1"),
    [switch]$Stop,
    [switch]$Status,
    [switch]$Json,
    [int]$TimeoutSeconds = 0,
    [int]$PollIntervalSeconds = 0
)

Set-StrictMode -Version Latest
$ErrorActionPreference = "Stop"

if (-not (Test-Path -LiteralPath $ConfigPath)) { throw "Config file not found at $ConfigPath" }
$cfg = Import-PowerShellDataFile -LiteralPath $ConfigPath

$LlamaServer = [string]$cfg.LlamaServer
$MainModel   = [string]$cfg.MainModel
$FimModel    = [string]$cfg.FimModel
$MainGpuId   = [string]$cfg.MainGpuId
$FimGpuId    = [string]$cfg.FimGpuId
$MainPort    = [int]$cfg.MainPort
$FimPort     = [int]$cfg.FimPort
$MainContext = if ($cfg.ContainsKey("MainContext")) { [int]$cfg.MainContext } else { 16384 }
$FimContext  = if ($cfg.ContainsKey("FimContext"))  { [int]$cfg.FimContext }  else { 8192 }
$PidFile     = Join-Path $env:TEMP "dual-llama-pids.json"

if ($TimeoutSeconds -le 0)      { $TimeoutSeconds = if ($cfg.ContainsKey("TimeoutSeconds")) { [int]$cfg.TimeoutSeconds } else { 180 } }
if ($PollIntervalSeconds -le 0) { $PollIntervalSeconds = 2 }

function Get-LlamaHealthState {
    param([Parameter(Mandatory)][int]$Port)

    $url = "http://127.0.0.1:$Port/health"
    try {
        $resp = Invoke-WebRequest -Uri $url -UseBasicParsing -TimeoutSec 3 -ErrorAction Stop
        $statusText = "HTTP $($resp.StatusCode)"
        if ($resp.Content) {
            $json = $resp.Content | ConvertFrom-Json -ErrorAction SilentlyContinue
            if ($json -and $json.status) { $statusText = $json.status }
        }
        return [PSCustomObject]@{ Port = $Port; Reachable = $true; Healthy = ($resp.StatusCode -eq 200 -and $statusText -eq "ok"); State = $statusText }
    }
    catch {
        $code = if ($_.Exception.Response -and $_.Exception.Response.StatusCode) { [int]$_.Exception.Response.StatusCode } else { $null }
        if ($code -eq 503) { return [PSCustomObject]@{ Port = $Port; Reachable = $true; Healthy = $false; State = "loading (503)" } }
        return [PSCustomObject]@{ Port = $Port; Reachable = $false; Healthy = $false; State = "offline" }
    }
}

function Get-LlamaModelIdList {
    param([Parameter(Mandatory)][int]$Port)

    try {
        $resp = Invoke-RestMethod -Uri "http://127.0.0.1:$Port/v1/models" -TimeoutSec 3 -ErrorAction Stop
        if ($resp -and $resp.data) { return @($resp.data | ForEach-Object { $_.id } | Where-Object { $_ }) }
    }
    catch {}
    return @()
}

function Get-GpuTelemetry {
    $nvidiaSmi = Get-Command "nvidia-smi" -ErrorAction SilentlyContinue
    if (-not $nvidiaSmi) { return @() }
    $lines = & $nvidiaSmi.Source "--query-gpu=index,name,memory.used,memory.total,utilization.gpu" "--format=csv,noheader,nounits" 2>$null
    if (-not $lines) { return @() }

    $gpus = foreach ($line in $lines) {
        $parts = $line -split ",\s*"
        if ($parts.Count -ge 5) {
            $idx, $name, $usedMiB, $totalMiB, $utilPct = $parts
            $role = if ($idx -eq $MainGpuId) { "main" } elseif ($idx -eq $FimGpuId) { "fim" } else { "other" }
            [PSCustomObject]@{
                index = [int]$idx; role = $role; name = $name
                memory_used_mib = [int]$usedMiB; memory_total_mib = [int]$totalMiB
                memory_used_gib = [math]::Round(([double]$usedMiB / 1024), 2)
                memory_total_gib = [math]::Round(([double]$totalMiB / 1024), 2)
                utilization_pct = [int]$utilPct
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
            role = $item.Name; port = $item.Port; gpu_index = [int]$item.Gpu
            url = "http://127.0.0.1:$($item.Port)"; reachable = $h.Reachable
            healthy = $h.Healthy; state = $h.State; models = @($modelIds)
        }
    }
    $allHealthy = (@($endpoints | Where-Object { -not $_.healthy }).Count -eq 0)
    return [PSCustomObject]@{ timestamp = (Get-Date).ToString("o"); all_healthy = $allHealthy; endpoints = @($endpoints); gpus = @(Get-GpuTelemetry) }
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
        foreach ($g in $statusObj.gpus) {
            Write-Host ("  GPU {0} [{1,-5}] {2}: {3} / {4} GiB | Util {5}%" -f $g.index, $g.role, $g.name, $g.memory_used_gib, $g.memory_total_gib, $g.utilization_pct)
        }
    }
    return $statusObj.all_healthy
}

function Stop-TrackedLlamaServers {
    $stoppedAny = $false
    if (Test-Path -LiteralPath $PidFile) {
        try {
            $tracked = Get-Content -Raw -LiteralPath $PidFile | ConvertFrom-Json
            foreach ($entry in @($tracked.servers)) {
                if ($null -ne $entry.pid) {
                    $proc = Get-Process -Id ([int]$entry.pid) -ErrorAction SilentlyContinue
                    if ($proc) { Stop-Process -Id $proc.Id -Force -ErrorAction SilentlyContinue; $stoppedAny = $true }
                }
            }
        }
        finally { Remove-Item -LiteralPath $PidFile -Force -ErrorAction SilentlyContinue }
    }
    $portRegex = "(--port\s+($([regex]::Escape("$MainPort"))|$([regex]::Escape("$FimPort")))\b)"
    Get-CimInstance Win32_Process -Filter "Name = 'llama-server.exe'" -ErrorAction SilentlyContinue |
        Where-Object { $_.CommandLine -match $portRegex } |
        ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue; $stoppedAny = $true }
    if (-not $stoppedAny) { Write-Host "No running dual-llama instances found." -ForegroundColor DarkGray }
}

function Wait-ForLlamaHealth {
    param([string]$Name, [int]$Port, [int]$ProcessId, [int]$TimeoutSec, [int]$IntervalSec)
    $url = "http://127.0.0.1:$Port/health"
    $deadline = (Get-Date).AddSeconds($TimeoutSec)
    Write-Host "Waiting for $Name ($url)..." -ForegroundColor Cyan
    while ((Get-Date) -lt $deadline) {
        if (-not (Get-Process -Id $ProcessId -ErrorAction SilentlyContinue)) { throw "$Name (PID $ProcessId) exited before /health reported ok." }
        if ((Get-LlamaHealthState -Port $Port).Healthy) { Write-Host "  [OK] $Name is ready on port $Port." -ForegroundColor Green; return }
        Start-Sleep -Seconds $IntervalSec
    }
    throw "Timed out after ${TimeoutSec}s waiting for $Name at $url."
}

function Start-PinnedLlamaServer {
    param([string]$GpuId, [string[]]$ServerArgs)
    $quotedArgs = ($ServerArgs | ForEach-Object { if ($_ -match '\s') { '"' + $_ + '"' } else { $_ } }) -join ' '
    $cmdLine = "set `"CUDA_VISIBLE_DEVICES=$GpuId`" && `"$LlamaServer`" $quotedArgs"
    return Start-Process -FilePath "cmd.exe" -ArgumentList @("/d", "/c", $cmdLine) -WindowStyle Normal -PassThru
}

if ($Stop)   { Stop-TrackedLlamaServers; exit 0 }
if ($Status) { if (Show-DualLlamaStatus -AsJson:$Json) { exit 0 } else { exit 1 } }

foreach ($p in @($LlamaServer, $MainModel, $FimModel)) { if (-not (Test-Path -LiteralPath $p)) { throw "Missing file: $p" } }

$mainArgs = @("-m", $MainModel, "--host", "127.0.0.1", "--port", "$MainPort", "-sm", "none", "-ngl", "99", "-c", "$MainContext", "-fa", "on", "--cache-type-k", "q8_0", "--cache-type-v", "q8_0", "--jinja")
$fimArgs  = @("-m", $FimModel,  "--host", "127.0.0.1", "--port", "$FimPort",  "-sm", "none", "-ngl", "99", "-c", "$FimContext",  "-ub", "1024", "-b", "1024", "--cache-reuse", "256", "-fa", "on", "-n", "128", "--parallel", "1")

$mainProc = Start-PinnedLlamaServer -GpuId $MainGpuId -ServerArgs $mainArgs
Start-Sleep -Seconds 2
$fimProc  = Start-PinnedLlamaServer -GpuId $FimGpuId  -ServerArgs $fimArgs

@{ startedAt = (Get-Date).ToString("o"); servers = @(
    @{ name = "Main Coding"; port = $MainPort; pid = $mainProc.Id; gpu = $MainGpuId }
    @{ name = "FIM Helper";  port = $FimPort;  pid = $fimProc.Id;  gpu = $FimGpuId }
) } | ConvertTo-Json -Depth 3 | Set-Content -Path $PidFile -Encoding UTF8

try {
    Wait-ForLlamaHealth -Name "Main Coding" -Port $MainPort -ProcessId $mainProc.Id -TimeoutSec $TimeoutSeconds -IntervalSec $PollIntervalSeconds
    Wait-ForLlamaHealth -Name "FIM Helper"  -Port $FimPort  -ProcessId $fimProc.Id  -TimeoutSec $TimeoutSeconds -IntervalSec $PollIntervalSeconds
}
catch {
    Write-Warning $_.Exception.Message
    Stop-TrackedLlamaServers
    throw
}
```

## `watch-dual-llama.ps1`

### Usage
 
```powershell
.\watch-dual-llama.ps1
.\watch-dual-llama.ps1 -ShowState
.\watch-dual-llama.ps1 -ResetTripped
.\watch-dual-llama.ps1 -ResetTripped -Ports 9932
```

### Script

```powershell
[CmdletBinding()]
param(
    [string]$ConfigPath = (Join-Path $PSScriptRoot "config.psd1"),
    [string]$ScriptPath = (Join-Path $PSScriptRoot "start-dual-llama.ps1"),
    [switch]$ResetTripped,
    [switch]$ShowState,
    [int[]]$Ports
)

Set-StrictMode -Version Latest
$ErrorActionPreference = "Stop"

if (-not (Test-Path -LiteralPath $ConfigPath)) { throw "Config file not found at $ConfigPath" }
$cfg = Import-PowerShellDataFile -LiteralPath $ConfigPath

$LlamaServer         = [string]$cfg.LlamaServer
$MainModel           = [string]$cfg.MainModel
$FimModel            = [string]$cfg.FimModel
$MainPort            = [int]$cfg.MainPort
$FimPort             = [int]$cfg.FimPort
$MainContext         = if ($cfg.ContainsKey("MainContext")) { [int]$cfg.MainContext } else { 16384 }
$FimContext          = if ($cfg.ContainsKey("FimContext"))  { [int]$cfg.FimContext }  else { 8192 }
$LogPath             = [ExecutionContext]::SessionState.InvokeCommand.ExpandString([string]$cfg.LogPath)
$StatePath           = [ExecutionContext]::SessionState.InvokeCommand.ExpandString([string]$cfg.StatePath)
$MaxLogSizeMB        = [double]$cfg.MaxLogSizeMB
$MaxLogFiles         = [int]$cfg.MaxLogFiles
$PollIntervalSeconds = [int]$cfg.PollIntervalSeconds
$CooldownSeconds     = [int]$cfg.CooldownSeconds
$MaxRetries          = [int]$cfg.MaxRetries
if (-not $Ports -or $Ports.Count -eq 0) { $Ports = @($MainPort, $FimPort) }
$PortKeys = @("$MainPort", "$FimPort")

function Invoke-LogRotation {
    param([string]$TargetLogPath, [int]$IncomingBytes)
    if ($MaxLogSizeMB -le 0 -or -not (Test-Path -LiteralPath $TargetLogPath)) { return }
    $maxBytes = [int64][math]::Round($MaxLogSizeMB * 1MB)
    if (((Get-Item -LiteralPath $TargetLogPath).Length + $IncomingBytes) -le $maxBytes) { return }
    $dir = Split-Path -Parent $TargetLogPath
    $base = [System.IO.Path]::GetFileNameWithoutExtension($TargetLogPath)
    $ext = [System.IO.Path]::GetExtension($TargetLogPath)
    if ($MaxLogFiles -le 0) { Remove-Item -LiteralPath $TargetLogPath -Force -ErrorAction SilentlyContinue; return }
    $oldest = Join-Path $dir "$base.$MaxLogFiles$ext"
    if (Test-Path -LiteralPath $oldest) { Remove-Item -LiteralPath $oldest -Force -ErrorAction SilentlyContinue }
    for ($i = $MaxLogFiles - 1; $i -ge 1; $i--) {
        $src = Join-Path $dir "$base.$i$ext"; $dst = Join-Path $dir "$base.$($i + 1)$ext"
        if (Test-Path -LiteralPath $src) { Move-Item -LiteralPath $src -Destination $dst -Force -ErrorAction SilentlyContinue }
    }
    Move-Item -LiteralPath $TargetLogPath -Destination (Join-Path $dir "$base.1$ext") -Force -ErrorAction SilentlyContinue
}

function Write-WatchLog {
    param([ValidateSet("INFO","COOLDOWN","RESTART","TRIPPED","RECOVERED","RESET")][string]$Level, [string]$Message)
    $line = "[$(Get-Date -Format 'yyyy-MM-ddTHH:mm:ss.fffK')] [$Level] $Message"
    switch ($Level) {
        "COOLDOWN"  { Write-Host $line -ForegroundColor DarkYellow }
        "RESTART"   { Write-Warning $line }
        "TRIPPED"   { Write-Warning $line }
        "RECOVERED" { Write-Host $line -ForegroundColor Green }
        "RESET"     { Write-Host $line -ForegroundColor Magenta }
        default      { Write-Host $line -ForegroundColor Cyan }
    }
    if ([string]::IsNullOrWhiteSpace($LogPath)) { return }
    $dir = Split-Path -Parent $LogPath
    if ($dir -and -not (Test-Path -LiteralPath $dir)) { New-Item -ItemType Directory -Path $dir -Force | Out-Null }
    $enc = [System.Text.UTF8Encoding]::new($false)
    $payload = $line + [Environment]::NewLine
    for ($attempt = 1; $attempt -le 5; $attempt++) {
        try {
            Invoke-LogRotation -TargetLogPath $LogPath -IncomingBytes $enc.GetByteCount($payload)
            [System.IO.File]::AppendAllText($LogPath, $payload, $enc)
            break
        }
        catch { if ($attempt -eq 5) { throw } else { Start-Sleep -Milliseconds (50 * $attempt) } }
    }
}

function New-DefaultWatchState {
    $h = @{}
    foreach ($k in $PortKeys) {
        $h[$k] = @{ retries = 0; lastRestart = [datetime]::MinValue.ToString("o"); tripped = $false; trippedLogged = $false; wasUnhealthy = $false; resetAt = "" }
    }
    return $h
}

function Read-WatchState {
    $state = New-DefaultWatchState
    if (-not (Test-Path -LiteralPath $StatePath)) { return $state }
    try {
        $raw = Get-Content -Raw -LiteralPath $StatePath -ErrorAction Stop | ConvertFrom-Json
        foreach ($k in $PortKeys) {
            if ($raw.PSObject.Properties.Name -contains $k) {
                $src = $raw.$k
                $state[$k] = @{
                    retries = [int]$src.retries; lastRestart = [string]$src.lastRestart
                    tripped = [bool]$src.tripped; trippedLogged = [bool]$src.trippedLogged
                    wasUnhealthy = [bool]$src.wasUnhealthy; resetAt = [string]$src.resetAt
                }
            }
        }
    }
    catch {}
    return $state
}

function Save-WatchState {
    param([hashtable]$State)
    $dir = Split-Path -Parent $StatePath
    if ($dir -and -not (Test-Path -LiteralPath $dir)) { New-Item -ItemType Directory -Path $dir -Force | Out-Null }
    $tmp = "$StatePath.tmp"
    [System.IO.File]::WriteAllText($tmp, ($State | ConvertTo-Json -Depth 4), [System.Text.UTF8Encoding]::new($false))
    Move-Item -LiteralPath $tmp -Destination $StatePath -Force
}

if ($ShowState) {
    $state = Read-WatchState; $now = Get-Date
    foreach ($p in $PortKeys) {
        $e = $state[$p]; $dt = [datetime]::MinValue; $rem = 0
        if ([datetime]::TryParse($e.lastRestart, [ref]$dt) -and $dt -gt [datetime]::MinValue) {
            $el = ($now - $dt).TotalSeconds; if ($el -lt $CooldownSeconds) { $rem = [int][math]::Ceiling($CooldownSeconds - $el) }
        }
        Write-Host ("Port {0}: retries={1}/{2} cooldown_left={3}s tripped={4} reset_at={5}" -f $p, $e.retries, $MaxRetries, $rem, $e.tripped, $e.resetAt)
    }
    exit 0
}

if ($ResetTripped) {
    $state = Read-WatchState
    foreach ($p in $Ports) {
        $k = "$p"
        if ($state.ContainsKey($k)) {
            $state[$k] = @{ retries = 0; lastRestart = [datetime]::MinValue.ToString("o"); tripped = $false; trippedLogged = $false; wasUnhealthy = $false; resetAt = (Get-Date).ToString("o") }
        }
    }
    Save-WatchState -State $state
    Write-WatchLog -Level "RESET" -Message "Reset tripped state for port(s): $($Ports -join ', ')."
    exit 0
}

Save-WatchState -State (Read-WatchState)
Write-WatchLog -Level "INFO" -Message "Watchdog started using $ConfigPath."

while ($true) {
    $state = Read-WatchState; $dirty = $false
    $raw = & $ScriptPath -ConfigPath $ConfigPath -Status -Json 2>$null
    $exitCode = $LASTEXITCODE

    if ($exitCode -eq 0) {
        foreach ($k in $PortKeys) {
            $e = $state[$k]
            if ($e.wasUnhealthy -or $e.tripped -or $e.retries -gt 0) {
                Write-WatchLog -Level "RECOVERED" -Message "Port $k healthy again; resetting counters."
                $dirty = $true
            }
            $e.retries = 0; $e.tripped = $false; $e.trippedLogged = $false; $e.wasUnhealthy = $false
        }
    }
    elseif ($raw) {
        $snap = $raw | ConvertFrom-Json; $now = Get-Date
        foreach ($ep in @($snap.endpoints | Where-Object { -not $_.healthy })) {
            $k = "$([int]$ep.port)"; if (-not $state.ContainsKey($k)) { continue }
            $e = $state[$k]; if (-not $e.wasUnhealthy) { $dirty = $true }; $e.wasUnhealthy = $true
            if ($e.tripped) { if (-not $e.trippedLogged) { Write-WatchLog -Level "TRIPPED" -Message "Port $k remains tripped."; $e.trippedLogged = $true; $dirty = $true }; continue }
            $dt = [datetime]::MinValue; [void][datetime]::TryParse($e.lastRestart, [ref]$dt)
            if ($dt -gt [datetime]::MinValue -and ($now - $dt).TotalSeconds -lt $CooldownSeconds) {
                $rem = [int][math]::Ceiling($CooldownSeconds - ($now - $dt).TotalSeconds)
                Write-WatchLog -Level "COOLDOWN" -Message "Port $k ${rem}s cooldown remaining."; continue
            }
            if ($e.retries -ge $MaxRetries) { $e.tripped = $true; $e.trippedLogged = $true; $dirty = $true; Write-WatchLog -Level "TRIPPED" -Message "Port $k hit MaxRetries ($MaxRetries)."; continue }
            $e.retries++; $e.lastRestart = $now.ToString("o"); $dirty = $true
            $model = if ($ep.role -eq "main") { $MainModel } else { $FimModel }
            Write-WatchLog -Level "RESTART" -Message "Port $k ($($ep.role)) attempt $($e.retries)/$MaxRetries."
            Get-CimInstance Win32_Process -Filter "Name = 'llama-server.exe'" -ErrorAction SilentlyContinue |
                Where-Object { $_.CommandLine -match "--port\s+$k\b" } | ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }
            $argsList = if ($ep.role -eq "main") {
                "-m `"$model`" --host 127.0.0.1 --port $k -sm none -ngl 99 -c $MainContext -fa on --cache-type-k q8_0 --cache-type-v q8_0 --jinja"
            } else {
                "-m `"$model`" --host 127.0.0.1 --port $k -sm none -ngl 99 -c $FimContext -ub 1024 -b 1024 --cache-reuse 256 -fa on -n 128 --parallel 1"
            }
            Start-Process -FilePath "cmd.exe" -ArgumentList @("/d", "/c", "set `"CUDA_VISIBLE_DEVICES=$($ep.gpu_index)`" && `"$LlamaServer`" $argsList") -WindowStyle Normal | Out-Null
        }
    }
    if ($dirty) { Save-WatchState -State $state }
    Start-Sleep -Seconds $PollIntervalSeconds
}
```


## register `watch-dual-llama.ps1` 

... with `-ConfigPath C:\scripts\config.psd1` as a hidden Windows Scheduled Task at logon:
```powershell
$taskName = 'WatchDualLlama'; $scriptPath = 'C:\scripts\watch-dual-llama.ps1'; $configPath = 'C:\scripts\config.psd1'; $psExe = (Get-Command pwsh.exe -ErrorAction SilentlyContinue)?.Source ?? "$env:SystemRoot\System32\WindowsPowerShell\v1.0\powershell.exe"; $action = New-ScheduledTaskAction -Execute $psExe -Argument "-NoProfile -NonInteractive -WindowStyle Hidden -ExecutionPolicy Bypass -File `"$scriptPath`" -ConfigPath `"$configPath`"" -WorkingDirectory (Split-Path -Parent $scriptPath); $trigger = New-ScheduledTaskTrigger -AtLogOn -User "$env:USERDOMAIN\$env:USERNAME"; $settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -ExecutionTimeLimit ([TimeSpan]::Zero) -RestartCount 3 -RestartInterval (New-TimeSpan -Minutes 1); $principal = New-ScheduledTaskPrincipal -UserId "$env:USERDOMAIN\$env:USERNAME" -LogonType Interactive -RunLevel Limited; Register-ScheduledTask -TaskName $taskName -Action $action -Trigger $trigger -Settings $settings -Principal $principal -Force
```

### Key Details

- **Interactive logon + GPU access:** `-LogonType Interactive` keeps the watchdog inside your desktop session so `nvidia-smi` and dual-GPU `CUDA_VISIBLE_DEVICES` work consistently.

- **Unbounded runtime:** `-ExecutionTimeLimit ([TimeSpan]::Zero)` prevents Task Scheduler from killing the loop after its default 72-hour cap.

- **Quick checks:** Run `Start-ScheduledTask -TaskName WatchDualLlama` to test immediately, or `Get-ScheduledTask -TaskName WatchDualLlama | Get-ScheduledTaskInfo` to verify the last exit code.  

### Managing the `WatchDualLlama` scheduled task

```powershell
# Check task state, last run time, and exit code
Get-ScheduledTask -TaskName WatchDualLlama | Get-ScheduledTaskInfo

# Start the task immediately
Start-ScheduledTask -TaskName WatchDualLlama

# Stop a currently running task instance
Stop-ScheduledTask -TaskName WatchDualLlama

# Remove the scheduled task (no prompt)
Unregister-ScheduledTask -TaskName WatchDualLlama -Confirm:$false
```

#### Quick Notes

- **Verify the background process stopped:** `Stop-ScheduledTask` ends the scheduled task trigger, but if `pwsh.exe` or `powershell.exe` is still running `watch-dual-llama.ps1`, inspect it with `Get-CimInstance Win32_Process -Filter "Name LIKE 'pwsh%' OR Name = 'powershell.exe'" | Where-Object CommandLine -like '*watch-dual-llama.ps1*'`.
    
- **Clean up leftover servers if needed:** Removing the task won't stop already-running `llama-server.exe` instances on ports `9931` or `9932`; run `.\start-dual-llama.ps1 -Stop` for that.

### Stop `WatchDualLlama` and remove its state JSON and rotated log files.

```powershell
$taskName = 'WatchDualLlama'
$logDir   = 'C:\scripts\logs'
$stateFile = Join-Path $env:TEMP 'watch-dual-llama-state.json'

# 1. Stop the scheduled task and any lingering watchdog process
Stop-ScheduledTask -TaskName $taskName -ErrorAction SilentlyContinue
Get-CimInstance Win32_Process -Filter "Name LIKE 'pwsh%' OR Name = 'powershell.exe'" -ErrorAction SilentlyContinue |
    Where-Object { $_.CommandLine -like '*watch-dual-llama.ps1*' } |
    ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }

# 2. Remove state JSON (and any temp write file)
Remove-Item -LiteralPath $stateFile, "$stateFile.tmp" -Force -ErrorAction SilentlyContinue

# 3. Remove active and rotated watchdog logs
Get-ChildItem -LiteralPath $logDir -Filter 'watch-dual-llama*.log' -ErrorAction SilentlyContinue |
    Remove-Item -Force -ErrorAction SilentlyContinue
```

### Notes

- **Verify before deleting if customized:** If you overrode `LogPath` or `StatePath` inside `config.psd1`, point `$logDir` and `$stateFile` to those paths first.

- **Servers stay up:** This leaves `llama-server.exe` on ports `9931` and `9932` running; run `.\start-dual-llama.ps1 -Stop` as well if you want a full teardown.  

## `config.test.yaml` (Test Baseline)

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

## `config.yaml` (Production Models)

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/mostlygeek/llama-swap/main/config-schema.json

healthCheckTimeout: 120

apiKeys:
  - "${env.LLAMA_SWAP_KEY}"

macros:
  server: "C:/AI/bin/llama-server.exe"
  main_model: "D:/models/Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf"
  fim_model: "D:/models/Qwen2.5-Coder-7B-Q4_K_M.gguf"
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
  "fim-8gb":
    ttl: 60
    cmd: "${server} ${base_flags} -dev ${gpu_8gb} -m ${fim_model} --cache-reuse 256"

  "main-16gb":
    ttl: 60
    cmd: "${server} ${base_flags} -dev ${gpu_16gb} -m ${main_model} --jinja"

  "main-split":
    ttl: 60
    cmd: "${server} ${base_flags} -dev ${gpu_16gb},${gpu_8gb} -sm layer -ts 15,7 -m ${main_model} --jinja"

routing:
  router:
    use: matrix
    settings:
      matrix:
        vars:
          g8: "fim-8gb"
          g16: "main-16gb"
          split: "main-split"
        evict_costs:
          g8: 10
        sets:
          dual_solo: "g8 & g16"
          full_blackwell: "split"
```

### Parity Notes

- **Model source flags:** `config.test.yaml` keeps `-hf ${test_hf}` while `config.yaml` switches to `-m ${fim_model}` and `-m ${main_model}` for local GGUF files [1.1.2, 1.2.3].

- **Shared flags & KV cache:** Both keep `base_flags` identical (`-c 4096`, `-fa on`, `-ctk q8_0`, `-ctv q8_0`, `-np 1`), since aggressive KV quantization can hurt tool-calling reliability on coding models [1.1.2, 1.2.2].

- **Routing keys:** `dual_solo` and `full_blackwell` map cleanly to the renamed `fim-8gb`, `main-16gb`, and `main-split` entries [1.1.2].