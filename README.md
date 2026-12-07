<div align="center">

# TaskFlow

**Your personal planner for Windows: tasks, calendar and reminders, all stored locally on your PC.**

<br>

<a href="https://github.com/MantisSec/TaskFlow-Releases/releases/latest/download/TaskFlow.exe">
  <img src="https://img.shields.io/badge/⬇%20Download%20TaskFlow-Windows%20x64-6E56CF?style=for-the-badge&logo=windows&logoColor=white" alt="Download TaskFlow for Windows" height="56">
</a>

<br><br>

[![Latest release](https://img.shields.io/github/v/release/MantisSec/TaskFlow-Releases?style=flat-square&label=version&color=B9C2F0)](https://github.com/MantisSec/TaskFlow-Releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/MantisSec/TaskFlow-Releases/total?style=flat-square&label=downloads&color=A9D8B8)](https://github.com/MantisSec/TaskFlow-Releases/releases)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-CDB8F0?style=flat-square)
![Signed updates](https://img.shields.io/badge/updates-Ed25519%20signed-F0C2A8?style=flat-square)

</div>

---

## ✨ Features

| | |
|---|---|
| 📅 **Today & Upcoming** | See what's on today and what's coming next |
| 📆 **Calendar** | Your tasks laid out on a calendar |
| 📊 **Board** | Kanban board to move tasks between stages |
| 🏷️ **Categories** | Organize with colors and categories |
| ⚡ **Quick Add** | Type a task in plain language and it's saved instantly |
| 🔔 **Reminders** | Windows notifications, even when the window is closed |
| 🌐 **English & Greek** | The whole app in both languages |
| 🔄 **Automatic updates** | Updates itself, only with your approval |

## 📥 Installation

1. Click the **Download** button above.
2. Run `TaskFlow.exe` and follow the setup wizard.
3. Done. No administrator rights needed.

> New versions arrive automatically via **Settings → Updates**.

## 🔒 Security & privacy

- **Your data stays on your PC:** no account, no cloud, no tracking.
- **Signed updates:** every update is verified with an **Ed25519** signature before it installs. A forged file is rejected, even if it gets uploaded here.
- **No admin rights:** installs for your user only.
- **Automatic database backup** before every upgrade.

<details>
<summary>🛡️ How to verify the download is genuine</summary>

<br>

Every release ships `TaskFlow.exe.sig` next to `TaskFlow.exe`. The app checks the signature automatically on every update.

To check manually, compare the file's SHA-256 with the one GitHub shows next to the release asset:

```powershell
Get-FileHash .\TaskFlow.exe -Algorithm SHA256
```

</details>

---

<div align="center">

[📋 All releases](https://github.com/MantisSec/TaskFlow-Releases/releases) · Made by **MantisSec**

</div>
