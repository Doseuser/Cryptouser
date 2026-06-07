# 🔴 RedRansom – AES-256 File Encryption Demonstrator

> **⚠️ WARNING – EDUCATIONAL & RESEARCH USE ONLY**  
> This source code is provided **exclusively** for academic study, security research, and authorized red‑team training.  
> **Deploying ransomware on systems without explicit permission is a serious crime.**  
> The author assumes **no liability** for any misuse of this code.

---

## 📜 Overview

**RedRansom** is a Windows‑based file encryptor written in C++ that demonstrates modern ransomware techniques.  
It uses **AES‑256‑CBC** with per‑file random keys, multi‑threaded traversal, secure file overwriting (3 passes), and basic anti‑analysis features.

The project is intended for:
- **Malware analysis** and reverse engineering practice.
- **Red‑team simulations** in isolated, consent‑based environments.
- **Understanding cryptographic file encryption** patterns.

---

## 🧠 Key Features

| Feature                     | Description                                                                 |
|-----------------------------|-----------------------------------------------------------------------------|
| ✅ AES‑256‑CBC encryption   | Each file uses a unique random session key and IV – no master key stored.   |
| 🔁 Multi‑threaded workers   | Automatically scales to CPU cores for fast parallel encryption.            |
| 🗑️ Secure overwrite (3‑pass)| Overwrites original file content with zeros, ones, and random data before deletion. |
| 🚫 Targeted extensions      | Encrypts documents, images, source code, databases, archives (45+ types).  |
| 🛡️ System path exclusion    | Skips Windows, Program Files, boot, and recycle bin directories.           |
| 💾 Persistence mechanism    | Adds itself to HKCU Run registry and copies to `%APPDATA%\Microsoft\Windows\winupdate.exe`. |
| 🧹 Log clearing (admin)     | Clears System, Security, and Application event logs via `wevtutil`.        |
| 🧪 Windows Defender disable | Attempts to disable real‑time monitoring (requires admin rights).          |
| 📄 Ransom note creation     | Drops `README_RED.txt` on system drive and public folders.                 |

---

## 🧬 Technical Details

### Encryption Process
1. **Collect files** recursively from all fixed/remote/removable drives (skip protected system paths).
2. **For each file**:
   - Generate 32‑byte session key + 16‑byte IV using `CryptGenRandom`.
   - Derive AES‑256 key via SHA‑256 hash of the session key.
   - Encrypt file in 1 MB chunks with `CryptEncrypt` (CBC mode).
   - Save IV + original file size at the beginning of the encrypted output.
   - Overwrite original file (3 passes: zeros → ones → random).
   - Rename encrypted file with `.red` extension.
3. **Multi‑threading** – files are processed via a thread‑safe queue.

### Overwrite Routine
- **Pass 1**: `0x00`
- **Pass 2**: `0xFF`
- **Pass 3**: random bytes (using `CryptGenRandom`)
- Uses `FILE_FLAG_WRITE_THROUGH | FILE_FLAG_NO_BUFFERING` for direct disk I/O.

### Persistence & Evasion
- **Run key** entry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\WindowsDefenderUpdate`
- **Self‑copy** to `%APPDATA%\Microsoft\Windows\winupdate.exe` with hidden process creation.
- **Defender disable** (if admin): registry key + PowerShell commands.
- **Hide console window** – `ShowWindow(GetConsoleWindow(), SW_HIDE)`.

---

## 🛠️ Compilation & Usage

### Requirements
- **Windows OS** (tested on Windows 10/11)
- **Microsoft Visual Studio** (2019 or later) or **MinGW‑w64** with Windows SDK
- Linker flags: `advapi32.lib crypt32.lib`

### Build with Visual Studio (Developer Command Prompt)
```batch
cl /EHsc /O2 ransomware.cpp /Fe:RedRansom.exe advapi32.lib crypt32.lib

Build with MinGW
bash

g++ -O2 -std=c++17 ransomware.cpp -o RedRansom.exe -ladvapi32 -lcrypt32 -static

Run (⚠️ ONLY IN ISOLATED VM / CONSENTED ENVIRONMENT)
batch

RedRansom.exe

    DO NOT execute on any system where you do not have explicit written authorization.
    The encryption is irreversible – no recovery key is generated.

📁 Files & Artifacts
Artifact	Purpose
*.red	Encrypted output file (original renamed).
README_RED.txt	Ransom note dropped on C:, public, and temp.
winupdate.exe (in %APPDATA%)	Persistence copy of the payload.
Registry key (Run)	Auto‑start on user login.
🧪 Detection & Analysis Notes

    Static indicators:

        Imports: CryptAcquireContext, CryptEncrypt, GetLogicalDriveStrings, RegSetValueEx, CreateProcessW

        Strings: .red, README_RED.txt, DisableRealtimeMonitoring, WindowsDefenderUpdate

    Behavioral patterns:

        Enumerates all drives and file extensions.

        High disk I/O + CPU usage during encryption.

        Clears event logs (requires admin).

        Overwrites original files – file recovery tools will likely fail.

    Recommended response (for defenders):

        Isolate the machine immediately.

        Restore from offline backups.

        Look for *.red files and the ransom note.

        Check persistence registry keys and %APPDATA%.

📚 Purpose of Public Release

Sharing this code does not endorse malicious activity. The goals are:

    Raise awareness of how easily file‑encrypting malware can be developed.

    Provide a safe, self‑contained sample for security training and antivirus testing.

    Help blue teams understand TTPs (Tactics, Techniques, Procedures) of modern ransomware.

⚖️ Legal & Ethical Disclaimer

    By accessing, compiling, or executing this code, you agree that you are solely responsible for any consequences.
    The author and repository maintainers are not liable for any illegal or unauthorized use.
    Unauthorized encryption of data is a violation of the Computer Fraud and Abuse Act (CFAA) and similar laws worldwide.

📝 License

This project is licensed under the MIT License – see the LICENSE file for details.
However, the MIT License does not override legal restrictions against malware distribution. Use only where permitted by law.
✨ Final Words

RedRansom is a research tool – a mirror of real‑world threats.
Understanding how it works is the first step toward building effective defenses.

    “Know thy enemy and know yourself; in a hundred battles, you will never be defeated.” – Sun Tzu

🔒 Stay safe, stay legal, and always back up your data.
