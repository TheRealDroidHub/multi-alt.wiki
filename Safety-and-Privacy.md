# Safety and Privacy

## Your data stays on your PC
- Account logins (and saved passwords, if you add any) are encrypted with Windows DPAPI in `%APPDATA%\MultiAlt`. Only your Windows user on your PC can read them.
- Logins are only ever sent to **roblox.com**.
- `crash.log` blanks out logins, so it's safe to attach to a bug report.
- Copied combos and logins are kept out of Windows clipboard history and cloud clipboard sync.

## What Multi Alt connects to

| Where | Why | Login sent? |
|---|---|---|
| roblox.com | Logging in, launching, account info | Yes, only here |
| rbxcdn.com | Profile pictures | No |
| clientsettingscdn.roblox.com | Asking for the current Roblox version number | No |
| api.github.com | The update check (can be turned off) | No |

Nothing is uploaded anywhere else.

## What it doesn't do
- It doesn't inject code into Roblox or read or change Roblox's memory.
- It starts the official Roblox client, the same way the Roblox website does.
- Anti-AFK is a normal key press sent by Windows. It doesn't touch Roblox itself.

## Don't share
- Never share an account's combo or login. Anyone who has it can get into that account.
- Only download Multi Alt from this repo's [Releases](https://github.com/TheRealDroidHub/multi-alt/releases). Each release lists the file's SHA-256 so you can check it.

## Use at your own risk
Multi Alt isn't affiliated with Roblox. The developer isn't responsible for bans or any other action taken on your accounts, or for problems with your files or Roblox install. The full Terms are in the app under **Terms of Service**.
