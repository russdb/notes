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