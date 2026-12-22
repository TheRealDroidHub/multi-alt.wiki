# Settings

Everything that changes Roblox files is **off by default**. The only program Multi Alt closes without a setting or asking you is the hidden background copy of Roblox (see [Features](Features#launching)).

## Performance

| Setting | Default | What it does |
|---|---|---|
| RAM cap (GB) | Off | Trims memory of background clients over the cap, at most every 30 seconds. Never touches the client you're playing. |
| Free memory now | Button | Trims every client's memory once. It grows back as they need it. |
| FPS cap | Off | Writes a frame rate limit into Roblox's own settings file. It's applied again before every launch and after a Roblox update. |
| Lower priority for background clients | **On** | Keeps the client you're playing smooth. |
| Anti-AFK | Off | Taps Space in idle clients every 15 minutes so Roblox doesn't kick them. It waits while you're using your mouse or keyboard. It's a normal key press, not code injected into Roblox. |

## Clients

| Setting | Default | What it does |
|---|---|---|
| Auto-rejoin | Off | Relaunches a client that closes by itself. Max 2 times per account in 8 minutes, then it stops for that account. |
| Mute Roblox | Off | Hard-mutes every client in the Windows volume mixer. Unmutes when you untick it or close Multi Alt. |

## Roblox updates

| Setting | Default | What it does |
|---|---|---|
| Keep Roblox updated | Off | When Roblox has an update and **no Roblox program is open**, runs Roblox's own installer before launching. It never installs the same version twice, and is skipped when Multi Alt runs as admin. |
| Remove old Roblox versions | Off | Needs the setting above. Deletes old player folders in `%LOCALAPPDATA%\Roblox\Versions`. Keeps the current version, Studio, and the folders Roblox's links and uninstaller use. |
| Clean up leftover crash handlers | Off | Closes RobloxCrashHandler programs whose client already closed, so they don't hold up an update. |

Want to try these safely? Follow the [Testing v1.2](Testing-v1.2) checklist.

## App

| Setting | Default | What it does |
|---|---|---|
| Close to tray | Off | ✕ hides Multi Alt next to the clock and keeps your clients running. |
| Show in Start Menu | Off | Adds Multi Alt to the Start Menu so Windows search finds it. Unticking removes it. |
| Check GitHub for updates | On | Only asks GitHub for the latest version number. Never downloads anything. |

## Remove Multi Alt
At the bottom of Settings:
- **Delete Multi Alt (keep my data)**
- **Delete Multi Alt + burn all data.** You type `BURN` to confirm. It can't be undone.
