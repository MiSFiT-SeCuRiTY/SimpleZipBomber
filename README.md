<div align="center">
<img width="900" height="400" alt="zzzzzzp-0" src="https://github.com/user-attachments/assets/2efe0cb6-098a-41fa-9f65-40dc053af1a6" />
  
# 📦 SimpleZipBomber

### ⚡ The tiny, fast Windows ZIP archive test-data generator

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/)
[![Version](https://img.shields.io/badge/Version-1.0.0-FF8C00?style=for-the-badge)](https://github.com/)
[![Portable](https://img.shields.io/badge/Portable-No%20Install-2ea44f?style=for-the-badge&logo=windows-terminal&logoColor=white)](https://github.com/)
[![Built with .NET](https://img.shields.io/badge/.NET-10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)

**Compact UI · Bytes → Yottabytes · Zeros / ASCII / Pattern / Random · Stored / Deflate / BZIP2 / LZMA · Multi-threaded**

</div>

---

## 📥 Download & Run

1. Go to the **[Releases](../../releases)** tab on the right side of this page.
2. Download **`SimpleZipBomber.exe`** from the latest release.
3. Double-click it — **no installation, no .NET runtime required**.
4. Works on **Windows 10 / 11 (64-bit)**.

> 💡 Single portable `.exe`. Copy it anywhere and run.

---

## 🎥 Tutorial (Click to Watch on YouTube)

<p align="center">
  <a href="https://www.youtube.com/watch?v=3kt5lWaDxk0">
    <img src="https://img.youtube.com/vi/3kt5lWaDxk0/maxresdefault.jpg" width="800" alt="SaveSweep Tutorial">
  </a>
</p>


---

## 📸 Screenshots

<details>
<summary><b>🖥️ Click to view — Main Window</b></summary>
<br/>

![SimpleZipBomber Main Window](images/main-window.png)

</details>

<details>
<summary><b>⚙️ Click to view — Configuration Window</b></summary>
<br/>

![SimpleZipBomber Configuration](images/configuration-window.png)

</details>

<details>
<summary><b>📐 Click to view — Target Size & Units (Bytes → Yottabytes)</b></summary>
<br/>

![Target Size and Units](images/target-size.png)

</details>

<details>
<summary><b>👤 Click to view — Profile Management</b></summary>
<br/>

![Profile Management](images/profile-management.png)

</details>

---


---

## 🖥️ Main Window

| Element | What it does |
|---|---|
| **File Name** | The name of the output `.zip` file. Type a name (without `.zip`) — the app adds `.zip` automatically. |
| **Profile: (default)** *(top-right)* | Shows which saved profile is currently active. |
| **GENERATE** | Starts creating the `.zip` archive with the active configuration. |
| **PAUSE / RESUME** | Temporarily pauses generation and resumes from the same spot without losing progress. |
| **STOP** | Safely cancels generation and deletes any incomplete `.part` file. |
| **Progress bar** | Live visual progress (0–100%). |
| **Status / % / Size / Elapsed** | Shows current operation, percentage, generated data size, and elapsed time. |
| **CONFIGURATION** | Opens the settings window to configure size, data pattern, compression, output folder, and profiles. |

---

## ⚙️ Configuration Window — Every Option Explained

Click **CONFIGURATION** to open the settings window.

### 📐 Archive Size

| Field | What it means |
|---|---|
| **Target Size** | The **uncompressed** size of the test data *inside* the ZIP. Example: `500 MB (1024)` means the file inside the ZIP will unpack to 500 MB. |
| **Target Compressed Size** | The **approximate size** of the final `.zip` file on disk. Useful as a reference target — the actual `.zip` size depends on the data pattern and compression method. |

**Units** (dropdown next to each size):

`Bytes` · `KB (1024)` · `MB (1024)` · `GB (1024)` · `TB (1024)` · `PB (1024)` · `EB (1024)` · `ZB (1024)` · `YB (1024)`

> 🧮 All units are binary (1024-based). A live preview next to the dropdown shows the exact byte equivalent in human-readable form.

---

### 🧱 Inside ZIP (Data Pattern)

Choose what kind of bytes are written into `testdata.bin` inside the archive:

| Pattern | Description | Compression Behavior |
|---|---|---|
| **Zeros** | All `0x00` bytes | 🟢 Compresses to almost nothing with Deflate / BZIP2 / LZMA |
| **ASCII** | Repeating readable ASCII text | 🟢 Highly compressible |
| **Pattern** | Repeating `0x00 → 0xFF` byte sequence | 🟢 Compressible |
| **Random** | Pseudo-random incompressible bytes | 🔴 `.zip` size ≈ raw size |

---

### 🗜️ Compression

| Setting | What it does |
|---|---|
| **Method** | Selects the ZIP compression algorithm (see table below). |
| **Level** | Compression effort from `0` to `9`. `0` = no compression, `9` = maximum. Ignored by `ZIP Stored`. |
| **Threads** | Number of CPU workers (`1–16`) running in parallel during generation. **Higher = faster on large files**, uses more CPU. Does not affect file size. |

#### Available Methods

| Method | Constant | Ratio | Speed | Notes |
|---|---|---|---|---|
| **ZIP Stored** | `ZIP_STORED (0)` | 1:1 | ⚡ Fastest | Just packs files. Level is ignored. |
| **ZIP Deflate** | `ZIP_DEFLATED (8)` | Good | ⚡ Fast | Most universal — every ZIP tool supports it. |
| **ZIP BZIP2** | `ZIP_BZIP2 (12)` | Better than Deflate | 🐢 Slower | Good on text, better than Deflate. |
| **ZIP LZMA** | `ZIP_LZMA (14)` | Best | 🐢🐢 Slowest | Same engine as 7-Zip. Best for zeroes / high compression. |

> ✅ The selected method is displayed with its constant, ratio, and speed right below the dropdown.

---

### 📁 Output Folder

| Button | What it does |
|---|---|
| **Text box** | Shows the folder where the `.zip` will be saved. Default: `C:\Users\<YourUsername>\SimpleZipBomber_Output`. |
| **Browse** | Opens a folder picker to choose any destination folder. |
| **Open Folder** | Opens the selected output folder in Windows Explorer (creates it if it doesn't exist). |

---

### 👤 Profile

Save your entire configuration (sizes, units, data pattern, compression, threads, output folder) as a reusable profile.

| Button | What it does |
|---|---|
| **Dropdown** | Lists all profiles saved inside `%APPDATA%\SimpleZipBomber`. |
| **Name box** | Type a new profile name or pick one from the dropdown. |
| **Save** | Opens a save dialog to store the current configuration as a `.profile.json` file. |
| **Load** | Opens a file picker to load any `.profile.json` from any folder. |
| **Delete** | Deletes the profile currently selected in the dropdown. |
| **Active profile** | Shows which profile is currently active. The active profile is restored automatically next time you open the app. |

> 📂 Profiles are saved in:  
> `C:\Users\<YourUsername>\AppData\Roaming\SimpleZipBomber\`

---

### ✅ OK / Cancel

- **OK** — Validates all settings, creates the output folder if needed, and applies the configuration to the main window.
- **Cancel** — Discards any changes.

---

## 🚀 Quick Start

1. Launch **`SimpleZipBomber.exe`**.
2. Click **CONFIGURATION**.
3. Set **Target Size** = `50 MB (1024)`.
4. Set **Content Type** = `Zeros`.
5. Set **Method** = `ZIP Deflate`, **Level** = `9`, **Threads** = `4`.
6. Set **Output Folder** (or keep the default).
7. Type a profile name (e.g. `my-test`) and click **Save**, then **OK**.
8. Back on the main window, click **GENERATE**.
9. Your `.zip` appears in `C:\Users\<YourUsername>\SimpleZipBomber_Output\SimpleZipBomber.zip`.

---

## 🛡️ Safety & Reliability

- 🧹 **Safe temp files** — writes to `.part` first, only renames when finished.
- ⏹️ **Safe cancel** — clicking STOP cleans up incomplete files.
- 💽 **Disk space check** — warns before starting if there isn't enough free space.
- 🔁 **Overwrite protection** — asks before replacing an existing `.zip` with the same name.
- 🧵 **Bounded threads** — `1–16` so it won't freeze your PC.
- 📦 **No extraction, no execution** — the app only creates test archives.

---

## ❓ FAQ

**Do I need to install anything?**  
No. Just download `SimpleZipBomber.exe` and run it. Everything is inside the single file.

**Why is my `.zip` file the same size as the target when I pick `Random`?**  
Random bytes are incompressible. Use `Zeros`, `ASCII`, or `Pattern` if you want a smaller `.zip`.

**How do I make a really small `.zip` from a large target?**  
Pick `Zeros` + `ZIP LZMA` at Level `9`. A 500 MB zero-filled file compresses to a tiny fraction of its size.

**Where are my saved profiles?**  
In `C:\Users\<YourUsername>\AppData\Roaming\SimpleZipBomber\`.

**Does `ZIP BZIP2` / `ZIP LZMA` work in WinRAR and 7-Zip?**  
Yes. Both WinRAR and 7-Zip extract archives created with all four methods without errors.

**Can I change the output folder?**  
Yes — via **CONFIGURATION → Output Folder → Browse**.

**What does Threads actually do?**  
It controls how many CPU workers generate data in parallel. More threads = faster generation on large files, using more CPU. It does not change the file size.

---

## 📌 Version

**v1.0.0**

- ✅ First public release
- ✅ WinRAR-inspired compact grey UI
- ✅ Bytes → Yottabytes unit selector
- ✅ Zeros / ASCII / Pattern / Random data patterns
- ✅ Stored / Deflate / BZIP2 / LZMA compression
- ✅ Multi-threaded generation (1–16 threads)
- ✅ Pause / Resume / Stop
- ✅ JSON profile save / load / delete
- ✅ Custom application icon
- ✅ Single portable `.exe` — no install required

---

<div align="center">

### ⚡ Download from **[Releases](../../releases)** and start testing.

*Made for archive testing, benchmarking, and controlled storage validation.*

</div>
