# SecureUnblocker

A security-conscious CLI utility to remove the **Mark of the Web** (Zone.Identifier) from downloaded files on Windows.

## Features

- 🛡️ **Safety-first** - Dangerous files (`.exe`, `.bat`, `.ps1`, etc.) blocked by default
- 🔍 **Defender integration** - Scans files with Windows Defender before unblocking
- 📁 **Quarantine** - Automatically isolates detected threats
- 🔄 **Recursive mode** - Process entire directory trees
- 👀 **Dry-run mode** - Preview changes with `--whatif`

## Installation

```bash
pip install colorama
```

## Usage

```bash
# Unblock a single file
python safeunblock.py document.pdf

# Recursively unblock all files in a folder
python safeunblock.py ~/Downloads -r

# Force unblock an executable (triggers Defender scan)
python safeunblock.py installer.exe --force

# Preview what would happen without making changes
python safeunblock.py ~/Downloads -r --whatif

# Scan ALL files with Defender, not just executables
python safeunblock.py ~/Downloads -r --scan-all
```

## CLI Options

| Option | Description |
|--------|-------------|
| `path` | File or directory to process |
| `-r, --recurse` | Recursively process subdirectories |
| `-s, --scan-all` | Force malware scan on ALL files |
| `-f, --force` | Allow unblocking dangerous file types (requires clean scan) |
| `--whatif` | Simulate actions without making changes |
| `-v, --version` | Show version number |

## Dangerous Extensions (Blocked by Default)

```
.exe, .bat, .ps1, .vbs, .msi, .com, .scr, .js, .cmd, .hta
```

Use `--force` to unblock these files (triggers Windows Defender scan first).

## Build Standalone EXE

```bash
pip install pyinstaller
python -m PyInstaller --onefile --name SafeUnblock safeunblock.py
```

Output: `dist/SafeUnblock.exe`

## Using the EXE

After building, you can run `SafeUnblock.exe` from Command Prompt or PowerShell:

```powershell
# Unblock a downloaded PDF
.\SafeUnblock.exe "C:\Users\YourName\Downloads\report.pdf"

# Unblock everything in Downloads folder
.\SafeUnblock.exe "C:\Users\YourName\Downloads" -r

# Force unblock an installer (scans with Defender first)
.\SafeUnblock.exe "C:\Users\YourName\Downloads\setup.exe" --force

# Preview what would be unblocked without making changes
.\SafeUnblock.exe "C:\Users\YourName\Downloads" -r --whatif

# Scan and unblock all files in a project folder
.\SafeUnblock.exe "D:\Projects\NewRepo" -r --scan-all
```

**Tip:** Add `dist\` folder to your PATH or copy `SafeUnblock.exe` to a folder in PATH for easy access anywhere.

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Error occurred |
| 2 | Threats detected and quarantined |

## License

MIT
