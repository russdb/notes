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

Once that last line prints `D:\AI\cache\llama`, you're good to run the solo `llama-server` test or jump straight into `llama-swap`