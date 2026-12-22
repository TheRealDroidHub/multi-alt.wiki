# Testing v1.3

v1.3 fixes launching and the Accounts page. This quick checklist shows whether it works on your PC. Use 2 or 3 accounts, and don't have any game progress you care about open.

## Before you start
- [ ] Exit the old Multi Alt (tray icon → **Exit**), then open v1.3.
- [ ] Open it normally, **not** as admin.

## 1. Launch all
- [ ] Tick 2 or 3 accounts and press **Launch all**. Every one should open and stay open.
- [ ] No account should open twice.
- [ ] On **Home**, each tile should show the right @username, also while the others are still launching.

## 2. Close and relaunch
- [ ] Close one client, then press **Play** on that account right away. It should open again, and the others should stay open.

## 3. Accounts page
- [ ] Watch the page for 20 seconds with your clients running. It should not flicker.
- [ ] Scroll so the bottom card is cut off, then press **Play** on it. That account should open, not the one below.
- [ ] Press **Open in browser** on two accounts. Each window should be logged in to the right one.
- [ ] Press **Open in browser** again on an account whose window is still open. It should work right away.

## If something goes wrong
Open an [issue](https://github.com/TheRealDroidHub/multi-alt/issues) saying which step failed, which launcher you use (normal Roblox, Bloxstrap, Fishstrap...) and what happened. If Multi Alt crashed, attach `crash.log` from Settings → **Open data folder**.
