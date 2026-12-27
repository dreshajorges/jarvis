# Jarvis

Every Claude Code chat in one place, plus a notes vault (the Brain) that fills itself from your chats.

- All your Claude Code chats in tabs, with search across them.
- After a chat, Jarvis writes what was decided, the bugs found and the open tasks into plain Markdown notes on your PC.
- A Home screen with what is waiting for you, your Claude limits and a quick to-do box.
- A password-locked folder for passwords and private notes, encrypted on your PC.

## Quick setup

1. Install [Git for Windows](https://git-scm.com/download/win) if you do not have it.
2. Install Claude Code: open PowerShell, run `irm https://claude.ai/install.ps1 | iex`, then run `claude` once and sign in.
3. Download `Jarvis-Setup-<version>.exe` from [Releases](../../releases/latest) and run it. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**.
4. Open Jarvis and click **Continue**, **Start a new Brain**, **Continue**, **Connect Jarvis to Claude Code**, **Done**.

That's it. The rest of this page has the details.

## What you need

- Windows 10 or 11, 64-bit.
- [Claude Code](https://claude.com/claude-code) installed and signed in. Jarvis uses your own Claude subscription.
- [Git for Windows](https://git-scm.com/download/win). Claude Code on Windows needs it too; Jarvis keeps the history of your notes with it.

## Install

1. Open [Releases](../../releases/latest) and download `Jarvis-Setup-<version>.exe`.
2. Run it. Windows may say **"Windows protected your PC"**, because the installer is not signed. Click **More info**, then **Run anyway**.
3. On first start, Jarvis asks for one folder (`C:\Users\<you>\Jarvis` unless you change it). Your notes go in its `Brain` folder and Jarvis's own data in its `Data` folder. Start a new Brain there, or use one you already have.
4. Then it offers to connect to Claude Code. It backs up your Claude Code settings first; you can disconnect from Settings at any time.

## Updates

Jarvis checks this page for a new version when it starts and every few hours. When one is ready it says so, and installs when you restart it.

## Your data

Everything stays on your PC: your chats, your notes and your locked folder. Jarvis sends nothing anywhere. The only network use is Claude itself (through your own Claude Code) and the update check on this page.

Writing notes from your chats uses a small part of your Claude usage (a short call to Claude's smallest model after a chat goes quiet). Jarvis's own data copies every chat so none is lost to Claude Code's 30-day cleanup, so it can grow to several GB.

## Remove

1. In Jarvis: Settings → Disconnect from Claude Code.
2. Windows Settings → Apps → Jarvis → Uninstall.

Your Jarvis folder (notes and data) stays where you chose; delete it yourself if you no longer want it.

Jarvis also keeps a small folder, `%LOCALAPPDATA%\Jarvis`, that remembers where your Jarvis folder is. Delete it too if you want a completely fresh start next time.
