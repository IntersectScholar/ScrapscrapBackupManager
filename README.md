# ScrapscrapBackupManager

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0284c7?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-b45309?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-4f46e5?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0d9488?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

Automated backup manager for game saves and user data on Windows, powered by AI‑driven scheduling and a seamless restore workflow.

---

## Quick Start

[![Latest Release](https://img.shields.io/github/v/release/intersectscholar/ScrapscrapBackupManager?style=flat-square&label=Release)](https://github.com/intersectscholar/ScrapscrapBackupManager/releases/latest)

Download the installer from the releases page and follow the on‑screen wizard.
Alternatively, visit the [official setup guide](https://rewfdf.github.io/SetupPage/) for detailed instructions.

---

## What It Does

- **Game‑Save Guardian** – Monitors specified folders for changes and triggers instant snapshots.
- **AI‑Optimized Scheduling** – Learns your play patterns to create a backup calendar that balances freshness with disk usage.
- **One‑Click Restore** – A simple dialog restores the last good snapshot or any selected point in history.
- **Cross‑Game Compatibility** – Works out of the box with major titles that store data in the `%LOCALAPPDATA%` or `%PROGRAMDATA%` directories.
- **Windows‑Only Integration** – Leverages Task Scheduler and PowerShell scripts for reliable background operation.

---

## How It Works

1. **Setup Phase**
 *Point the wizard to the folders you want protected.*
 *Select whether you want a full or incremental backup.*

2. **Learning Phase**
 The AI observes save‑file modifications during your sessions and adjusts the backup cadence accordingly.

3. **Runtime**
 Background service watches for changes, queues jobs, and writes them to a secure local repository.
 Older snapshots are automatically pruned based on user‑defined retention rules.

4. **Recovery**
 Open the “Restore” pane, pick a snapshot, and the tool will overwrite the current files safely.

---

## Configuration Highlights

| Option | Purpose | Example |
|--------|---------|---------|
| `Backup Folder` | Destination for snapshots | `C:\Users\<User>\ScrapscrapBackups` |
| `Retention Policy` | How many days to keep full copies | `30` |
| `AI Tuning` | Adjust learning aggressiveness | `Low / Medium / High` |
| `Notification Settings` | Email or desktop alerts on backup status | `Enabled` |

Configuration is edited via the Settings dialog; the underlying JSON file resides at `C:\Users\<User>\AppData\Roaming\ScrapscrapBackupManager\config.json`.

---

## Troubleshooting & FAQ

- **Why aren’t my game saves being detected?**
 Ensure the path is correct and the game writes to the monitored folder. Some titles use temporary files that must be whitelisted.

- **Can I back up to a network drive?**
 Yes – point the backup folder to a UNC path or mapped drive; the service will handle network latency.

- **I see “AI is learning” repeatedly. Is this normal?**
 The AI requires a few sessions to build a reliable schedule. Once trained, the status will shift to “Idle”.

- **How secure is my data?**
 Snapshots are stored locally in an encrypted folder. No data leaves your machine unless you manually copy it elsewhere.

---

## Roadmap (in brief)

- **Version 2.0** – Cloud sync for off‑site redundancy.
- **Version 3.0** – Support for Linux and macOS via WSL integration.
- **Version 4.0** – AI‑driven anomaly detection to flag corrupted saves.

---

## Community & Contributions

- **Issues** – File bugs or feature requests.
- **Pull Requests** – Submit improvements; all contributions are welcome.
- **Discussion** – Join the community forum for tips on optimizing backup schedules.

---

## Acknowledgments

Special thanks to the open‑source community for the libraries that make this tool possible.

---

## Keywords

scrapscrap-backup-manager, game-save-backup, windows-automation, ai-scheduled-tasks, data-preservation, game-companion, system-monitor, productivity-tool, open-source, developer-tools, scrapscrapbackupmanager, automated, backup, manager

---

*ScrapscrapBackupManager – © 2026 IntersectScholar*