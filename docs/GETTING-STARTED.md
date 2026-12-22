# Getting started

How to install Dune Pulse, connect it to the game, keep it up to date and remove it.

> Dune Pulse is in **development builds** for now: there is no public download yet. This guide describes those builds, and some details may change before the first public beta.

## Before you install

- **Windows 11, 64-bit.**
- **Membership of the [Dune Docker Discord](https://discord.gg/duneawakeningdocker).** Dune Pulse is for its members. You [sign in](#sign-in) once on each PC after installing.
- **Administrator approval once,** while installing. Dune Pulse itself runs as you, without administrator rights.
- **Close Dune: Awakening.** Setup won't install or update while the game is running, because it restarts Dune Pulse's driver.
- **Microsoft .NET Desktop Runtime 10.** You don't need to get it first: if it's missing, setup offers to download it from Microsoft (about 60 MB) and install it.
- **Memory Integrity (HVCI) and Secure Boot can stay on.** The driver is signed by Microsoft.

**Check the download is genuine.** Official setups are signed by **FerreTech Interactive LLC**. Right-click the file, choose **Properties**, then **Digital Signatures**: the signer must be *FerreTech Interactive LLC* and the signature must be OK. Or, in PowerShell:

```powershell
Get-AuthenticodeSignature .\DunePulseSetup-<version>.exe | Format-List Status, SignerCertificate
```

`Status` must be `Valid`. Don't run a Dune Pulse setup from anywhere else.

## Install

1. Run `DunePulseSetup-<version>.exe` and approve the administrator prompt.
2. If Microsoft .NET is missing, choose **Download and install**. Setup continues by itself when it's done.
3. Tick **I accept the Dune Pulse license terms** (**Read the terms** opens them). You're asked again only if the terms change.
4. Setup checks a short list before it starts. Each row turns green, amber or red:
   - **Dune: Awakening**: close the game, then choose **Check again**.
   - **Dune Pulse**: if the app is open, choose **Close Dune Pulse**.
   - **Existing install**: whether this is a new install, an update or a repair.
5. **Also install the live tools (Live teleport)** is offered by setups that carry them, and is unticked on a first install. They work only in single player with BattlEye off (and the Admin panel on Dune Docker servers with BattlEye off); leave the box empty if you don't want live features while you play single player. See [Single-player tools](SINGLE-PLAYER-TOOLS.md#live-tools).
6. Choose **Install**. When it says **Dune Pulse is ready**, leave **Open Dune Pulse now** ticked and choose **Finish**.

Setup installs the app, a background service that reads the game and a small read-only driver. If anything fails, it puts everything back as it was, and **Open setup log** shows what happened.

## Sign in

Dune Pulse is for members of the Dune Docker Discord server. Each time it starts, it stays locked until dunedocker.app confirms your membership. Once you're signed in, that takes a moment and needs nothing from you.

1. Choose **Sign in with Dune Docker**. Not a member yet? Choose **Join the Dune Docker Discord** first, and finish the server's rules screening.
2. dunedocker.app opens in your browser. Sign in there with Discord if asked, enter the code Dune Pulse shows, and choose **Authorize Dune Pulse**. The code lasts a few minutes. Dune Pulse never sees your Discord password.
3. Dune Pulse unlocks by itself.

A sign-in lasts up to 7 days; then you sign in again with a new code. **Settings › ACCOUNT** shows when it ends and when your membership was last confirmed, with **Check now** and **Sign out**. Signing out on the website ends it too.

**While it's locked,** a cover sits over Dune Pulse's pages. Updates, Settings and About still work, and your settings, logs and saved files are never touched.

**If Discord is down,** dunedocker.app can't confirm memberships, and Dune Pulse can keep working in limited use for up to 4 hours. A **LIMITED** badge at the top counts down. The dashboard, the map, the overlay and the single-player tools work; voice chat, the Deep Desert map files, the 3D view, the community library and development-build updates wait until your membership is confirmed again. Limited use follows only a sign-in that already worked: a new sign-in waits for Discord.

## First run

Start **Dune Pulse** from the Start menu, then start the game. Dune Pulse finds it by itself and reconnects after a drop. Its pages show **Loading…** for a moment while it looks for your Dune installs.

Until you're in the world, the dashboard lists what Dune Pulse is doing, one step at a time: connecting to its service, finding the game, checking the game version, finding the game's data, and entering the world. A step that needs you turns amber and says why.

**Only one copy of the game can run** for Dune Pulse to work. If Steam and Game Pass, or two copies of the same version, are running together, close one.

The pill at the top tells you where things stand:

| Pill | Meaning |
| --- | --- |
| **LIVE** | Reading the game |
| **LOADING** | The game is loading, or Dune Pulse is setting up for a new game version |
| **GAME FOUND** | The game is running and Dune Pulse is getting ready to read it |
| **WAITING** | At the menu, or the game can't be read right now (hover for why) |
| **NO GAME** | Dune: Awakening isn't running |
| **OFFLINE** | Not connected to Dune Pulse's background service |

Beside it, a shield shows whether BattlEye is on (gold) or off (green, struck through), and a second pill shows the session: **SINGLE PLAYER**, **STANDARD MP** (official server), **CUSTOM MP** (private or community server) or **MENU**.

**The first time on a new game version,** the dashboard says **SETTING UP FOR THIS GAME VERSION**. This happens once for each game version and can take up to a minute; nothing is shown until it finishes.

## Pages

| Page | What's there |
| --- | --- |
| **DASHBOARD** | Your character, world, vehicle and base; with the game closed, your last-played characters and play time ([guide](DASHBOARD-AND-OVERLAY.md)) |
| **PROGRESSION** | Skills, research, journeys, achievements, dungeons, the Codex and the Landsraad ([guide](MAP-AND-PROGRESSION.md#progression)) |
| **MAP** | A tab for each map, with you on it ([guide](MAP-AND-PROGRESSION.md#map)) |
| **TOOLS** | Single-player save tools, live tools, vehicles, map reveal, blueprints and voice chat ([single-player tools](SINGLE-PLAYER-TOOLS.md), [bases and blueprints](BASES-AND-BLUEPRINTS.md), [voice chat](VOICE-CHAT.md)) |
| **OVERLAY** | Widgets drawn over the game ([guide](DASHBOARD-AND-OVERLAY.md#overlay)) |
| **LOGS** | What Dune Pulse has been doing, and **Save diagnostics…** for a bug report ([troubleshooting](TROUBLESHOOTING.md)) |

The footer's lights show the background service (**BRIDGE**), the driver (**DRIVER**) and, when installed, Live Link (**LIVE LINK**) and voice client (**VOICE**). Hover one for its status. The gear opens **Settings**; the info icon opens **About**.

## Characters

Dune Pulse remembers each of your characters on this PC: level, world, last place, bases, skills and recent sessions. With the game closed, the dashboard's **LAST PLAYED** card shows up to three. Click one to see what Dune Pulse remembers of it across the dashboard, PROGRESSION and MAP; click again to stop. The character you play takes over as soon as the game shows one. Your single-player save's character is added on its own, with its level and faction as of when the game last saved, even if you played it with Dune Pulse closed.

To turn this off, untick **Remember my characters on this PC** in **Settings › GENERAL › Characters**. That deletes what was remembered. **Session history** there lists your sessions and can delete them.

If you play more than one version of the game (Steam, Steam PTC or Game Pass), a **GAME** switch appears on the dashboard. While the game runs, Dune Pulse follows the one you play. If you install the game while Dune Pulse is open, use **Settings › Game installs › Scan for new Dune: Awakening installations**.

**Game Pass:** with the Game Pass version shown and the game closed, the dashboard has a **Start without BattlEye** button. It starts the game for single player, so the [live tools](SINGLE-PLAYER-TOOLS.md#live-tools) can work. To play online, start the game from the Xbox app instead.

## Updates

Dune Pulse checks for updates a few seconds after it starts, then once a day. When one is ready, a gold **UPDATE** pill appears at the top. Choose it, then **Update now**. Windows asks for approval once, and Dune Pulse closes while it installs and opens again afterwards. Your settings and saved bases are kept. Close the game first.

After an update, **What's new** shows the changes. You can open it any time from **About**.

In **Settings › Updates**:

- **Release types:** normal releases, release candidates, betas or development builds. Each choice also gets the more stable ones. Development builds are untested work in progress, for testers, and need the **QA Tester** role on the Dune Docker Discord server.
- **Automatic check:** off, every hour, every 6 hours, once a day or once a week.

If an update fails, the pill turns red (**UPDATE FAILED**). Choose it for what setup said and what to do. A failed update puts everything back as it was.

## Remove it

Open **Windows Settings › Apps › Dune Pulse › Uninstall**. Setup removes the app, the background service, the driver, the Start menu shortcut, the renewal task and your Dune Docker sign-in on this PC. Dune: Awakening and its files aren't touched.

**Also remove my Dune Pulse settings and saved bases** is unticked unless you tick it. Ticking it deletes the whole `%LOCALAPPDATA%\DunePulse` folder, **including your single-player save backups**. Copy any backup you want to keep first.

If voice chat's game file couldn't be put back, uninstall stops and tells you to use Steam's **Verify integrity of game files** first.

Microsoft .NET stays installed; remove it separately if nothing else uses it.
