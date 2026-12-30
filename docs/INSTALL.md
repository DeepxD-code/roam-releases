# Installing Roam

## Requirements
- Windows 10 or 11 (x64)
- At least one supported agent: OpenCode, Claude Code, Codex, Cursor, Gemini CLI, Antigravity, Crush or Aider
- Only for a backup, or a second computer (part of Pro): [Git for Windows](https://git-scm.com/download/win) and an empty **private** git repo you own

## 1. Install
1. Download `roam-setup-x64-2.5.2.exe` from the [latest release](https://github.com/DeepxD-code/roam-releases/releases/latest).
2. Optional: check the file against the published SHA-256:
   ```powershell
   (Get-FileHash .\roam-setup-x64-2.5.2.exe -Algorithm SHA256).Hash.ToLower()
   ```
3. Run it. SmartScreen will say "Windows protected your PC" because the installer isn't
   code-signed yet: choose **More info → Run anyway**.
4. The setup wizard finds the agents on your machine and asks which to capture.

Roam imports the chats those agents still have on disk. After a minute or two, try:
```powershell
roam search <words you remember>
```
Your notes stay on this computer, in `$HOME\roam-relay`.

## 2. Add a backup, or a second computer (Pro)
Create an **empty private** repo (on GitHub: **New repository → Private**), then run this on each computer:
```powershell
roam connect https://github.com/you/roam-notes.git
```
Roam pushes with your existing git credentials. Notes already saved on either computer are kept.
In a project folder, `roam resume` then loads the latest session from either one.

To let the machines message each other (Pro), pair them:
`roam pair-request` on the new machine, `roam pair-approve --code XXXX-XXXX` on the old one.

## Everyday commands
| Command | What it does |
|---|---|
| `roam resume` | Latest session for this project, from any machine |
| `roam search <words>` | Search every captured session |
| `roam search --fresh <words>` | Pull from your repo first, then search |
| `roam inbox` | Messages from your other machines and agents |
| `roam ui` | Control page (turn capture on or off) |
| `roam --help` | Everything else |

Inside agents, the same things are tools: `roam_resume`, `roam_search`, `roam_inbox`, `roam_send`.

## First search after installing or updating
Roam builds a local search index once. On a very large history (several GB) this takes about
a minute and up to ~1.2 GB of RAM; after that, searches take seconds.

## Uninstall
`roam uninstall`, or **Settings → Apps → Roam → Uninstall**. Your private repo is not touched.
