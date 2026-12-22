# Troubleshooting

**"Windows protected your PC" or Defender warns about it**
The exe isn't code-signed. Click **More info → Run anyway**, or build it yourself from the source. Only trust copies from this repo.

**Opening Multi Alt again does nothing**
It's already running. It brings the open copy to the front, which may be hidden in the tray next to the clock.

**Warning that it's running as admin**
Close it and open it normally (not "Run as administrator"). Running as admin can create a second Roblox install.

**Only one Roblox stays open, or a new one closes the last one**
Update to [v1.3 or newer](https://github.com/TheRealDroidHub/multi-alt/releases/latest). Roblox can keep a hidden copy of itself running, and older versions of Multi Alt didn't close it. If it still happens on v1.3, please open an [issue](https://github.com/TheRealDroidHub/multi-alt/issues).

**Multi Alt asks to close a Roblox that was already open**
That Roblox was opened before Multi Alt, and only one client can run while it's open. Press **Yes** to close it and launch your accounts. Anything not saved in-game is lost. To avoid this, open Multi Alt first.

**Home shows the wrong account, or the Accounts page flickers**
Both are fixed in v1.3. Check that you're not still running the old exe.

**Roblox shows the blue update screen**
Since v1.2, Multi Alt starts the current Roblox client directly, so this shouldn't close your alts. If you use Bloxstrap or Fishstrap, launches go through that launcher, and it handles updates.

**A client won't launch or closes right away**
- Roblox may be updating. Close all Roblox, open Roblox once normally, then try again.
- The login may have expired. Press **Login via Roblox** and log in to that account again. You don't need to remove it first.

**Follow/Join says it can't join**
The player isn't in a game, or their privacy settings don't allow joins.

**FPS cap isn't working**
Bloxstrap and similar launchers may overwrite Roblox's settings file. Set the cap in that launcher instead.

**I didn't press I agree, and Multi Alt closed**
That's expected. Multi Alt only opens after you agree to the Terms.

**Still stuck?**
Open an [issue](https://github.com/TheRealDroidHub/multi-alt/issues) and attach `crash.log` (Settings → Open data folder).
