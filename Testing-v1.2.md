# Testing v1.2

These settings came in v1.2 and work the same in later versions. They're the riskiest part of it, so here's a safe way to try them. Use **one throwaway account**, and don't have any game progress you care about open.

## Before you start
- [ ] Close all Roblox windows, including Roblox Studio.
- [ ] Optional: copy `%LOCALAPPDATA%\Roblox\Versions` somewhere safe as a backup.
- [ ] Open Multi Alt normally, **not** as admin.

## 1. Normal launch (all new settings off)
- [ ] Press **Play** on the throwaway account. It should get into the game.
- [ ] Launch a second account while the first is in game. The first one should **not** close or show the blue update screen.

## 2. Keep Roblox updated
- [ ] Tick **Keep Roblox updated** and close all Roblox.
- [ ] Press **Play**. If Roblox has an update, its own installer should run first, then the game opens.
- [ ] Press **Play** again. The installer should **not** run a second time.
- [ ] With a client already open, launch another one. Multi Alt should **not** try to update while Roblox is open.

## 3. Remove old Roblox versions
- [ ] Tick **Remove old Roblox versions** and close all Roblox.
- [ ] Press **Play**.
- [ ] Check `%LOCALAPPDATA%\Roblox\Versions`. The current version and Studio should still be there.
- [ ] Open Roblox from the website normally. It should still work.

## 4. Crash handler cleanup
- [ ] Tick **Clean up leftover crash handlers**.
- [ ] Open and close a client, then check Task Manager. No leftover `RobloxCrashHandler` should be running for it.

## If something goes wrong
- Untick the setting and reinstall Roblox from roblox.com if needed.
- Open an [issue](https://github.com/TheRealDroidHub/multi-alt/issues) saying which step failed, and attach `crash.log`.
