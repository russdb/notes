```powershell
[Environment]::GetEnvironmentVariables("User").GetEnumerator() | Where-Object { $_.Key -match "LLAMA|HF" }
[Environment]::GetEnvironmentVariables("Machine").GetEnumerator() | Where-Object { $_.Key -match "LLAMA|HF" }
```