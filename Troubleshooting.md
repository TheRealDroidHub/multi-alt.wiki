# Troubleshooting

**"Windows protected your PC" or Defender warns about it**
The exe isn't code-signed. Click **More info → Run anyway**, or build it yourself from the source. Only trust copies from this repo.

**Opening Multi Alt again does nothing**
It's already running. It brings the open copy to the front, which may be hidden in the tray next to the clock.

**Warning that it's running as admin**
Close it and open it normally (not "Run as administrator"). Running as admin can create a second Roblox install.

**Roblox shows the blue update screen**
Since v1.2, Multi Alt starts the current Roblox client directly, so this shouldn't close your alts. If you use Bloxstrap or Fishstrap, launches go through that launcher, and it handles updates.

**A client won't launch or closes right away**
- Roblox may be updating. Close all Roblox, open Roblox once normally, then try again.
- The login may have expired. Remove the account and add it again with **Login via Roblox**.

**Follow/Join says it can't join**
The player isn't in a game, or their privacy settings don't allow joins.

**FPS cap isn't working**
Bloxstrap and similar launchers may overwrite Roblox's settings file. Set the cap in that launcher instead.

**I didn't press I agree, and Multi Alt closed**
That's expected. Multi Alt only opens after you agree to the Terms.

**Still stuck?**
Open an [issue](https://github.com/TheRealDroidHub/multi-alt/issues) and attach `crash.log` (Settings → Open data folder).
