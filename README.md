<div align="center">

English | [فارسی](README.FA.md)

# Directory-Tree-Exporter

**A full tree, sizes and dates of any folder — in one UTF-8 text report.**

Drop the batch file into a folder and run it: it recursively scans everything around it and writes `Directory-Tree-List-Log.txt` — an aligned tree with each file's size, modified date and creation date, plus folder/file counts and total size. Read-only: nothing in the folder is changed except the report itself.

[![offline 100%](https://img.shields.io/badge/offline-100%25-0b7d72)](#safety)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)](#requirements)
[![no telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#safety)
[![Persian and English](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#features)
[![Apache 2.0 license](https://img.shields.io/badge/license-Apache--2.0-blue)](#license)

**Direct download (V6):** [Directory-Tree-Exporter.bat](https://github.com/Polaris-Void/Directory-Tree-Exporter/releases/download/V6/Directory-Tree-Exporter.bat)

</div>

---

## Features

- **Recursive tree** with proper branch glyphs (├── └── │), folders first, alphabetical
- **Per-file metadata** — human-readable size (B/KB/MB/GB), date modified, date created
- **Hidden and system items included** (`-Force`)
- **Summary block** — total folders, total files, total size in bytes, scan time (the console shows the total time including writing the report)
- **UTF-8 with BOM** report, so Persian and other non-ASCII names display correctly
- The report file excludes itself from the scan; re-running overwrites the previous report

## Requirements

Windows 10/11 (PowerShell built in). No administrator rights needed unless the folder contains protected locations.

## Usage

1. Copy `Directory-Tree-Exporter.bat` into the folder you want to audit.
2. Double-click it. It scans its own folder and every subfolder.
3. Open `Directory-Tree-List-Log.txt` next to the script — that is the report.
4. Move the `.bat` elsewhere and run again for another folder.

## What it changes

<table width="100%">
<thead><tr><th align="left">Action</th><th align="left">Effect</th><th align="left">Undo</th></tr></thead>
<tbody>
<tr><td align="left">Scan</td><td align="left">Read-only listing of the script's folder tree</td><td align="left">—</td></tr>
<tr><td align="left">Report</td><td align="left">Creates/overwrites `Directory-Tree-List-Log.txt` beside the script</td><td align="left">Delete the log file</td></tr>
</tbody></table>


## Safety

- The scan is **read-only**; the only file written is the report, and a previous report of the same name is overwritten without asking.
- Very large trees (a whole drive) produce very large reports and take a while; there is no depth limit.
- Scan errors (folders you cannot read and any other scan error) are counted as **Scan Errors** in the summary and console, and the final banner says **COMPLETED WITH WARNINGS** instead of claiming full success, so an incomplete report is never presented as complete. One unreadable item does not drop the rest of its folder. Exit codes: `0` complete, `2` report written but incomplete (including when the target folder itself cannot be read), `1` scan failed.
- If the report path itself is a symlink/junction/hardlink, the scan refuses to overwrite its target and stops with an error — remove the link first.
- The report is written to a temporary file beside it and replaces the previous report only after it is complete, so a failed scan never truncates the previous report. If the PowerShell scan itself fails, the batch file reports the failure with its exit code instead of claiming success, and any previous report is left unchanged.
- ⚠️ The report lists every file name — treat it as sensitive before sharing it.
- Interrupting with Ctrl+C mid-scan can leave the console code page at 65001; run `chcp` with your usual code page to restore it.

## FAQ

**Can I scan a different folder without moving the script?**
The target is always the script's own folder (`%~dp0`). Copy the `.bat` where you need it — it is a single portable file.

**Why is the report missing some folders?**
They were not readable with your permissions. Run as administrator only if you truly need protected locations included.

**Does it follow junctions/symlinks?**
No. A junction or symlink (folder or file) is listed once, marked
`<LINK>`, counted separately under **Links Listed** (not as a folder or
file), and never entered or hashed, so a junction loop cannot make the
scan run forever or count the same tree twice. The contents behind the
link are not scanned.

## License

Released under the [Apache License 2.0](LICENSE). See [SECURITY.md](SECURITY.md) for the security policy and disclaimer.
