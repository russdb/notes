---
tags:
  - backup
  - pc-update
  - rclone
  - kopia
see also: "[[rclone client id]]"
aliases:
---
[[rclone client id]]
## Architecture Overview

| Purpose                         | Tool                        | Remote / Local Path                                 | Notes                                                        |
| :------------------------------ | :-------------------------- | :-------------------------------------------------- | :----------------------------------------------------------- |
| **Versioned Encrypted Backups** | KopiaUI (via Rclone Remote) | `drussell81@gdrive:backups/kopia`                   | Art/PSDs, Obsidian notes, ComfyUI workflows, app configs     |
| **AI Model Shuttle Vault**      | `rclone` / RClone Manager   | `drussell81@gdrive:AI`                              | Raw `.gguf` and `.safetensors` weights (excluded from Kopia) |
| **Kopia Local Cache**           | KopiaUI                     | `D:\KopiaCache`                                     | Offloaded from `C:` boot drive to Samsung 850 Evo            |
| **Rclone Config**               | `rclone` / RClone Manager   | `C:\Users\russd\AppData\Roaming\rclone\rclone.conf` | Must remain **unencrypted** for unattended KopiaUI runs      |

---

## 1. Google Cloud OAuth Prerequisites

Using your own Google Cloud OAuth credentials avoids the heavy throttling on `rclone`'s shared default client ID.

1. Create an **OAuth 2.0 Desktop App** credential in Google Cloud Console (`Client ID` ending in `.apps.googleusercontent.com` and `Client Secret` starting with `GOCSPX-`).
2. **Important:** Under **Google Auth Platform / OAuth consent screen -> Audience**, click **Publish App** to move it from **Testing** to **In Production** (Google verification is not required for personal use). Leaving it in Testing forces token expiration every 7 days and breaks scheduled Kopia backups.

---

## 2. Install & Configure Rclone + RClone Manager

Install the system `rclone` binary first so both **RClone Manager** and **KopiaUI** share the exact same executable and default config path.

```powershell
winget install Rclone.Rclone
winget install RClone-Manager.rclone-manager
```

Restart PowerShell after installing so `rclone` is available on your `PATH`.

### Option A: Configure via PowerShell (`rclone config`)

```powershell
rclone config
```

* `n` -> New remote
* `name>` `drussell81@gdrive`
* `Storage>` `drive`
* `client_id>` *(paste OAuth Client ID)*
* `client_secret>` *(paste OAuth Client Secret)*
* `scope>` `1` *(Full access)*
* `service_account_file>` *(leave blank)*
* `Edit advanced config?` `n`
* `Use web browser to automatically authenticate?` `y`
  * On Google's unverified app warning: **Advanced -> Go to <App Name> (unsafe) -> Allow**
* `Configure this as a Shared Drive (Team Drive)?` `n`
* `Keep this "drussell81@gdrive" remote?` `y`, then `q` to quit

### Option B: Configure Inside RClone Manager

1. Keep **Default** selected for both **Rclone Binary** and **Rclone Config** (leaving those fields empty in **Settings -> Core** auto-detects the system install and default `rclone.conf`).
2. Do **not** encrypt `rclone.conf` with a config password (KopiaUI background runs will stall waiting for a prompt).
3. Click **`+` -> Detailed Remote -> Google Drive**, name it `drussell81@gdrive`, enter `client_id` and `client_secret`, set `scope` to `drive`, and complete browser authentication.

### Verify Rclone & Create Remote Folders

> **Syntax Note:** Do not include the INI square brackets (`[...]`) in remote paths—use `drussell81@gdrive:folder`, never `[drussell81@gdrive]:folder`.

```powershell
rclone config file
rclone listremotes
rclone mkdir "drussell81@gdrive:backups/kopia"
rclone lsd "drussell81@gdrive:"
```

Expected config path: `C:\Users\russd\AppData\Roaming\rclone\rclone.conf`  
Expected remote output: `drussell81@gdrive:`

---

## 3. Model Shuttling (`drussell81@gdrive:AI`)

Use direct `rclone copy` commands or saved **Copy** profiles in RClone Manager to move large models on demand. Avoid mounting Google Drive for live inference (`mmap` stalls).

```powershell
# Inspect model vault (shallow listing)
rclone lsd "drussell81@gdrive:AI"
rclone ls "drussell81@gdrive:AI" --max-depth 2

# Upload a model to Google Drive
rclone copy "D:\AI\models\example.gguf" "drussell81@gdrive:AI/" --drive-chunk-size 64M --tpslimit 10 --progress

# Download a model locally
rclone copy "drussell81@gdrive:AI/example.gguf" "D:\AI\models\" --progress
```

---

## 4. KopiaUI Setup & Cache Offload

### Step 1: Relocate Kopia's Cache to `D:\KopiaCache`

Close KopiaUI completely before creating the repository, then run:

```powershell
New-Item -ItemType Directory -Force -Path "D:\KopiaCache"
[Environment]::SetEnvironmentVariable("KOPIA_CACHE_DIRECTORY", "D:\KopiaCache", "User")
```

### Step 2: Connect KopiaUI to the Rclone Remote

Open **KopiaUI -> Repository -> Connect to Repository -> Rclone Remote**:

* **Rclone Remote Path:** `drussell81@gdrive:backups/kopia`
* **Rclone Executable Path:** `rclone` *(or paste full path from `(Get-Command rclone).Source`)*
* **Rclone Arguments** *(optional, if exposed)*: `--tpslimit 10 --drive-chunk-size 64M`
* **Repository Password:** Set a strong password and store it in your password manager (unrecoverable if lost).

### Step 3: Set Global Policy (**Policies -> Global Policy -> Edit**)

* **Compression:** `zstd`
* **Never Compress Extensions:**
  `.jpg`, `.jpeg`, `.png`, `.webp`, `.mp4`, `.zip`, `.7z`, `.gguf`, `.safetensors`, `.ckpt`, `.bin`
* **Files -> Ignore Rules** *(forward slashes `/` required on Windows)*:

```text
*.gguf
*.safetensors
*.ckpt
*.pt
*.bin
*.tmp
Thumbs.db
desktop.ini
node_modules/
.venv/
venv/
__pycache__/
```

* **Snapshot Retention:** Keep Kopia defaults (hourly/daily/weekly/monthly/annual).

### Step 4: Add Snapshot Targets & Enable Startup

Add separate targets under **Snapshots -> New Snapshot** instead of backing up entire drive roots:

| Target | Suggested Schedule | Notes |
| :--- | :--- | :--- |
| Art / Portfolio (990 Pro) | Daily (24h) | Rolling-hash chunking uploads only changed `.psd` blocks |
| Notes / Obsidian Vault | Every 6–12h | Small and fast |
| ComfyUI `user/` & `workflows/` | Daily (24h) | Exclude model weights and temp folders |
| `%APPDATA%\VSCodium\User` & `%APPDATA%\rclone` | Daily (24h) | Fast environment recovery |

Right-click the **KopiaUI system tray icon** and enable **Launch at startup** so scheduled snapshots and repository maintenance run automatically.

---

## 5. Tune & Verify Kopia Cache Limits

KopiaUI does not expose cache limits in the GUI. **Quit KopiaUI completely from the system tray**, then lock the cache directory and limits into `repository.config`:

```powershell
$kopia = "$env:LOCALAPPDATA\Programs\KopiaUI\resources\server\kopia.exe"
$cfg   = (Get-ChildItem "$env:APPDATA\kopia\repository*.config" | Select-Object -First 1).FullName

& $kopia --config-file="$cfg" cache set `
  --cache-directory="D:\KopiaCache" `
  --content-cache-size-mb=2000 `
  --content-cache-size-limit-mb=3000 `
  --metadata-cache-size-mb=5000 `
  --metadata-cache-size-limit-mb=6000
```

* **Content cache (2 GB soft / 3 GB hard):** File data chunks; safe to shrink if space gets tight.
* **Metadata cache (5 GB soft / 6 GB hard):** Directory indexes/manifests; keep generous so Google Drive scans stay fast.

### Verification Commands

Reopen KopiaUI, then run:

```powershell
$kopia = "$env:LOCALAPPDATA\Programs\KopiaUI\resources\server\kopia.exe"
$cfg   = (Get-ChildItem "$env:APPDATA\kopia\repository*.config" | Select-Object -First 1).FullName

# Confirm active cache directory and limits
& $kopia --config-file="$cfg" cache info

# Confirm cache subfolders on D: and total size
Get-ChildItem "D:\KopiaCache"
"{0:N2} MB" -f ((Get-ChildItem "D:\KopiaCache" -Recurse -File | Measure-Object Length -Sum).Sum / 1MB)
```

*(Note: `%LOCALAPPDATA%\kopia` will still exist on `C:` with tiny `cli-logs` and `content-logs` folders—this is normal and auto-pruned after 30 days.)*

---

## 6. Maintenance & Troubleshooting

* **Clear local Kopia cache safely** *(does not affect Google Drive backups; quit KopiaUI first)*:
  ```powershell
  & $kopia --config-file="$cfg" cache clear
  ```
* **Re-authenticate Google Drive token if it ever expires:**
  ```powershell
  rclone config reconnect drussell81@gdrive:
  ```
* **Find exact `rclone.exe` running under RClone Manager:**
  ```powershell
  $rclone = (Get-Process rclone \vert{} Select-Object -First 1).Path$rclone; & $rclone config file; &$rclone listremotes
  ```
* **Verify restores periodically:** Pick a single file from a snapshot in KopiaUI and restore it to a temp folder to verify both repository integrity and your saved password.
* **Google Drive upload limit:** Standard Google Drive accounts cap daily uploads at **750 GiB per 24 hours**; large initial art snapshots may span more than one day.