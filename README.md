# PhoneSync

**Back up iPhone and Android photos and videos to your Windows PC, and check that every copy is correct.**

PhoneSync is a small Windows tray app. Connect and unlock your phone, then click **Back up now**. PhoneSync copies your photos and videos into dated folders on your PC or an external drive. It records a SHA-256 fingerprint of each file so you can check later that nothing went missing or got corrupted.

No iTunes. No cloud account. Your files never leave your computer.

> ⚠️ **Public beta.** PhoneSync is still in testing. Keep the originals on your phone until you've checked a backup with **Verify backup**.

**[⬇ Download the latest release](../../releases)**

---

## Features

- **iPhone and Android over USB.** Works with phones that show up in File Explorer (MTP), plus USB drives and memory cards.
- **Verified backups.** Each copied file's SHA-256 digest is saved. **Verify backup** compares the backup against those digests.
- **Resume where it stopped.** **Continue backup** skips files that were already copied and verified. **Retry failed files** re-copies only the files that failed.
- **Fast repeat backups.** Files that are already in your backup are skipped instead of downloaded again.
- **Choose what and where.** Pick the phone, date range, photos or videos, and destination folder. Files are organised by capture date.
- **Preview first.** **Preview** estimates the transfer, and **Largest first** finds big videos.
- **Copy to another drive.** Copies a backup to a second disk and checks every file. **Verify relocated backup** confirms a moved backup is complete.
- **Several phones.** Give each phone in the household its own profile and folder.
- **Live Photo aware.** **Compare with archive** flags possible photo + MOV pairs when you check against an older archive (for example, one made with CopyTrans).
- **Backup drive protection.** PhoneSync remembers your backup drive. If a different disk takes the same drive letter, it asks you to connect the right one instead of writing to the wrong disk.

## Requirements

- Windows 10 or 11, 64-bit
- Administrator rights to install (PhoneSync runs a background Windows service)
- A USB cable. Unlock the phone and tap **Allow / Trust this computer** when asked.
- No .NET installation needed. The download includes everything.

## Install

1. Download `PhoneSync-win-x64-<version>.zip` and its `.sha256` file from [Releases](../../releases).
2. Open **PowerShell as administrator** and go to the folder you downloaded to:
   ```powershell
   cd "$env:USERPROFILE\Downloads"
   Get-FileHash .\PhoneSync-win-x64-<version>.zip -Algorithm SHA256
   ```
   The hash must match the `.sha256` file. If it doesn't, don't install.
3. Extract the **whole** ZIP (right-click → **Extract All**), then go into the extracted folder:
   ```powershell
   cd .\PhoneSync-win-x64-<version>
   ```
4. Allow the downloaded setup script to run (run this line on its own first):
   ```powershell
   Unblock-File -LiteralPath .\Install-PhoneSync.ps1
   ```
5. Install:
   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy RemoteSigned -File .\Install-PhoneSync.ps1
   ```
   To back up to another drive, add `-BackupRoot "E:\PhoneBackup"`.
6. Open **PhoneSync** from the Start menu as your normal user.
7. Connect and unlock your phone. When the tray shows the device, click **Back up now**.

**If setup fails:**
- *"The argument … does not exist"*: PowerShell isn't in the extracted folder. Repeat the `cd` in step 3.
- *"… is not digitally signed"*: step 4 hasn't run. Run it, then step 5 again.

Backups go to `C:\ProgramData\PhoneSyncBackup` unless you choose another folder. You can change the folder per phone later under **Options → Choose folder…**.

### "Windows protected your PC" / SmartScreen warning

The beta isn't code-signed yet, so Windows may warn you about an unknown publisher. If the SHA-256 hash matches, click **More info → Run anyway**. Signed builds are planned.

## Upgrade

Choose **Exit** from the PhoneSync tray menu. Then run the setup command from the new release's folder. Your settings are kept, and the previous version is kept for rollback.

## Uninstall

Exit the tray, then run the setup command with `-Uninstall` from an extracted release folder (steps 2–4 above):

```powershell
powershell.exe -NoProfile -ExecutionPolicy RemoteSigned -File .\Install-PhoneSync.ps1 -Uninstall
```

Uninstalling doesn't delete your backed-up files or backup reports.

## Privacy

PhoneSync works entirely on your computer. It doesn't upload your photos, require an account or send analytics. Optional AI features use [Ollama](https://ollama.com), which runs locally. They're used only if you install Ollama on your own PC. Backups work fully without it.

## Feedback and bug reports

This is a beta, so reports really help. [Open an issue](../../issues/new) and include:

- your Windows version and phone model (iPhone or Android)
- what you did and what happened
- the log files from the `Logs` folder inside your backup folder (by default `C:\ProgramData\PhoneSyncBackup\Logs`)

## License

PhoneSync is free to use during the beta. The source code is not public. You may not redistribute or resell the binaries. The software is provided "as is", without warranty of any kind. Always keep your original files until you've verified a backup.

© 2026 [deepbohra40](https://github.com/deepbohra40)
