# Troubleshooting and FAQ

What to do when Dune Pulse doesn't show what you expect, and how to send a useful bug report.

## Start here

1. **Hover the pill at the top** (LIVE, WAITING, OFFLINE…) and the **footer lights** (BRIDGE, DRIVER). Their tooltips say what's wrong.
2. **Look at the LOGS page.** Its session log says what Dune Pulse has been doing since it opened.
3. **Restart Dune Pulse.** It reconnects to the game by itself.

## Common problems

| You see | What to do |
| --- | --- |
| **NOT CONNECTED** on the dashboard, **OFFLINE** at the top | Dune Pulse can't reach its background service. Wait a few seconds: it reconnects by itself. If it stays, restart your PC. If it still stays, run the newest setup again and choose **Repair**, then send a bug report with diagnostics |
| **This copy of Dune Pulse is not authorized…** | The app doesn't match the installed service. Install the newest Dune Pulse with its setup, then start it from the Start menu |
| **DUNE: AWAKENING IS NOT RUNNING** while the game runs | Make sure you started the game as the same Windows user who installed Dune Pulse. Only one copy of the game can be running |
| **Only one copy of the game can run for Dune Pulse to work; close one** | Steam and Game Pass, or two copies of the same version, are running together. Close one. Your save stays readable meanwhile |
| The game was just installed but Dune Pulse doesn't see it | Use **Settings › Game installs › Scan for new Dune: Awakening installations** |
| **FINDING YOUR GAME'S DATA** | This can take up to a minute after the game starts. Your vitals appear once you're in the world |
| **SETTING UP FOR THIS GAME VERSION** | Normal after a game update: it happens once per version and can take up to a minute |
| **CAN'T READ THE GAME RIGHT NOW**, or an unsupported build on LOGS | Usually a game update Dune Pulse couldn't set itself up for. It reads nothing until it can. Report it with the **Game update** form; a Dune Pulse update usually follows |
| Some values show **—** | Not every value is read on every game version or in every mode. Dune Pulse never makes up a value; it leaves it empty |
| Maps are blank, or the banner **Maps need Microsoft's WebP Image Extension** | Install the free WebP Image Extension from the Microsoft Store (**Open Microsoft Store**), then restart Dune Pulse |
| The overlay doesn't show over the game | Set the game's window mode to **Borderless** or **Windowed** in its video settings. Exclusive fullscreen draws over the overlay. See [Overlay](DASHBOARD-AND-OVERLAY.md#overlay) |
| The Edit layout or Hide overlay key (Ctrl+Shift+F10 / F11 by default) does nothing | Another program holds it. Choose another key in **Settings › KEYS**, or use **Edit layout** and **Show overlay** on the OVERLAY page |
| F8 does nothing, or the Admin panel is greyed | It needs Live Link loaded: single player with BattlEye off, or a Dune Docker server with BattlEye off. On a server, press **Request admin**; the server's owner must add you to its admin list in the Dune Docker Console |
| A save tool says **Not allowed** | Hover it for why: usually the game is in a world (edits wait for the main menu or for the game to close) or still saving. With the Game Pass version, the game must be closed, not at the menu. See [Single-player tools](SINGLE-PLAYER-TOOLS.md#when-save-edits-can-run) |
| **Live tools are off…** | The live tools need single player with BattlEye off, in a world. The message says which part is missing. With the Game Pass version, start the game with **Start without BattlEye** on the dashboard |
| The **LIVE LINK** light is red | Live Link couldn't load into the game. Click the light to try again, or restart the game |
| The 3D view of a base is blank | Use **⋯ › Reload the 3D view** on the Blueprints page |
| Update says **CLOSE THE GAME TO UPDATE** | Close Dune: Awakening, then choose **Update now** again |
| **UPDATE FAILED** | Choose the red pill: it says what setup reported and what to do. Nothing was changed |

## Sign-in

| You see | What to do |
| --- | --- |
| **Sign in to use Dune Pulse** | Choose **Sign in with Dune Docker** and follow [Sign in](GETTING-STARTED.md#sign-in). It shows on first use, after signing out, and when a sign-in reaches its 7 days |
| Your Discord account **isn't a member** of the Dune Docker server | Choose **Join the Dune Docker Discord** and join, then **I've joined, pair again** |
| Your Discord account **hasn't finished its rules screening** | Finish the server's rules screening in Discord, then **I've finished the rules, pair again** |
| The code expired before you approved it | Choose **Sign in with Dune Docker** again for a new code |
| Dune Pulse **couldn't start connecting this PC to dunedocker.app** | Check your internet connection, then try again |
| Dune Pulse stays locked and says it couldn't check | Usually your connection, or dunedocker.app asked it to wait. It tries again by itself; **Settings › ACCOUNT › Check now** tries sooner |
| **LIMITED** at the top | Discord can't confirm memberships right now. The local parts keep working for the time shown; voice, the Deep Desert map files, the 3D view, the library and development-build updates come back with Discord. **Retry now** checks again |
| Development builds aren't offered any more | They need the **QA Tester** role on the Dune Docker Discord server. Without it, Dune Pulse offers public releases only |

## FAQ

**Will Dune Pulse get me banned?**
Online, with BattlEye running, Dune Pulse only reads and doesn't change the game. It sends no keyboard or mouse input. The single-player tools that change things only work in single player, and the live tools only with BattlEye off. The Admin panel on a server works only on a self-hosted Dune Docker server with BattlEye off, where the owner has made you an admin; it doesn't work on official servers. Dune Pulse is an unofficial community tool: neither Funcom nor BattlEye has an official position on it, so use it at your own discretion.

**Does it slow the game down?**
Reading is limited and spread out so it doesn't affect the game's performance. If you notice a difference, report it with diagnostics.

**Does it upload anything about me?**
No. There's no telemetry or analytics. The one thing it sends about you is your Dune Docker sign-in, to dunedocker.app, to confirm your membership. See [Privacy and how it works](PRIVACY.md).

**Why do I need to sign in?**
Dune Pulse is made for the Dune Docker community. The sign-in confirms you're a member of its Discord server. Dune Pulse never sees your Discord password, and nothing about your game, characters or saves goes with it.

**Why is a page empty in multiplayer?**
Research, dungeons, the Codex and most of the Landsraad come from your single-player save, so they show only for single-player characters. Skills, achievements and the Landsraad's top contributors work in multiplayer too.

**It worked yesterday and the game updated today.**
Dune Pulse tries to set itself up for each new game version by itself. When it can't, it says so and reads nothing until an update of Dune Pulse catches up. Please report it with the **Game update** form.

**Does it work with the Game Pass version?**
Mostly. Dune Pulse shows the Game Pass single-player save, and the dashboard and overlay read the game live. The save tools work on the Game Pass save with the game closed (not at the main menu, because the game hands its save to Xbox only when it closes). The live tools work when you start the game with **Start without BattlEye** on the dashboard. Voice chat needs the Steam version.

## Sending a bug report

1. Open the **LOGS** page and choose **Save diagnostics…** (also in **About**, and on the NOT CONNECTED card).
2. Choose **Save zip…** and pick where it goes. The zip holds Dune Pulse's own logs and a summary. Account IDs, your profile path, addresses, host names, character, base and server names are replaced before saving. The game's own log is never included.
3. Open the zip and look before sharing it.
4. Choose **Report a problem**. It opens a pre-filled bug report in your browser with the summary (never your save). Attach the zip and submit it with your own GitHub account.

Leave **Include my single-player save** unticked unless a developer asks for it. Your save holds your whole world and character: never attach it to a public issue.

In the report, please leave out character and account names, private server names, IP addresses and personal file paths.

**Security problems** don't go in a public issue: report them privately as described in this repository's `SECURITY.md`.

## Where things are on your PC

| Folder | What's in it |
| --- | --- |
| `%LOCALAPPDATA%\DunePulse` | Your settings (`settings.json`), remembered characters, and the app's logs (`crash.log`, `live.log`, `overlay.log`, `voice.log`) |
| `%LOCALAPPDATA%\DunePulse\Saves\Backups` | Backups of your single-player save |
| `%LOCALAPPDATA%\DunePulse\Blueprints` | Base exports and blueprints you've opened |
| `%ProgramData%\DunePulse\Setup` | Setup and update logs |

**LOGS › Open crash log folder** opens the first one. The level of logging is in **Settings › Logging**: Quiet, Normal (the default) or Detailed. Turn it to Detailed before reproducing a problem if a developer asks.
