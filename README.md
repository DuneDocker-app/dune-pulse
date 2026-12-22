<p align="center">
  <img src="assets/dune-pulse-banner.webp" alt="Dune Pulse, DuneDocker.app" width="800">
</p>

<p align="center">
  A local telemetry companion for <em>Dune: Awakening</em>: read-only with BattlEye on, with optional single-player tools and voice chat for self-hosted servers.<br>
  A tool in the <a href="https://dunedocker.app">DuneDocker.app</a> family.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%2011%20x64-0078D4" alt="Platform: Windows 11 x64">
  <a href="#requirements"><img src="https://img.shields.io/badge/Requires-Dune%20Docker%20Discord-5865F2" alt="Requires: Dune Docker Discord"></a>
  <a href="#requirements"><img src="https://img.shields.io/badge/Requires-.NET%20Desktop%20Runtime%2010-512BD4" alt="Requires: .NET Desktop Runtime 10"></a>
  <img src="https://img.shields.io/badge/Driver-Attestation--signed-2EA043" alt="Driver: attestation-signed">
  <img src="https://img.shields.io/badge/HVCI-Compatible-2EA043" alt="HVCI: compatible">
  <img src="https://img.shields.io/badge/Telemetry-Local%20only-2EA043" alt="Telemetry: local only">
  <img src="https://img.shields.io/badge/Status-Beta-E05D44" alt="Status: beta">
</p>

---

Dune Pulse shows your expedition at a glance while you play: your vitals, the vehicle you're in, your bases and their power, the Coriolis storm, and what you last did with each character. An optional overlay can show them over the game. It reads values from the running game, and in single player from your save, on your own PC. Online, with BattlEye running, it only reads and doesn't change the game. It sends no input, and the only thing it sends about you is your Dune Docker sign-in, to confirm you're a member. In single player, its optional tools can edit your save, after backing it up, and load Live Link, a small signed part of it, into the game with BattlEye off ([single-player tools](#single-player-tools)). On self-hosted servers, its optional [voice chat](#voice-chat) replaces one game file for a play session, and sends your microphone to the server's voice relay while you hold V.

## What it does

**Dashboard.** Your character at a glance while you play: health, water, stamina, energy, heat, armor and radiation, your position, map and zone (PvE or PvP), the vehicle you're in, what you're carrying, and storm and sandstorm timers. A strip above the cards warns when one of your bases is about to power down. With the game closed, it shows your last place, your play time today and this week, time in the Deep Desert, and time per character.

**Overlay.** Optional widgets drawn over the game: vitals as bars or rings, compass and coordinates, speed, vehicle health, fuel, temperature and modules, your inventory, status effects, the storm and sandstorm countdowns, the time of day, your zone, base power, and a minimap centred on you. Arrange them from the **OVERLAY** page or over the game with the Edit layout key, and show or hide them with the Hide overlay key (Ctrl+Shift+F10 and Ctrl+Shift+F11 by default; change keys in **Settings › KEYS**).

**MAP.** A tab for each map (Hagga Basin, Arrakeen, Harko Village, Polar Sink and the Deep Desert's sectors), opening on the one you're on, with you on it. In single player it adds the markers from your save, and it can show bases you've seen, as locations only.

**PROGRESSION.** Your skill trees as the game draws them (read live, multiplayer included), and, in single player from your save: research, your journeys and contracts (**JOURNEYS**), dungeons you've cleared, the Codex, and the Landsraad board. **ACHIEVEMENTS** lists the game's Steam achievements with when you unlocked each.

**TOOLS.** Backups and restores of your single-player save, your inventory with real item names, and the [single-player tools](#single-player-tools): refill and repair, giving items (with augments), journeys and contracts, edits to your character, inventory and bases, teleport and travel, vehicle kits and spawning a vehicle, Map reveal to survey a map or clear its fog, and an Admin panel over the game (F8 by default) with switches such as god mode, flight and frozen time. For advanced users, **Save database** browses your save's tables and can change them with SQL. You can also export a base as a backup for the Dune Docker console or as a blueprint, add either kind to your single-player save, look inside blueprints and backups, and browse bases in 3D. [Voice chat](#voice-chat) for self-hosted servers is here too.

**Characters.** Dune Pulse remembers each character on this PC (level, world, last place, bases and skills), so its pages stay filled in when the game is closed. Choose one in **LAST PLAYED**, or turn this off in **Settings**.

**Updates and help.** **Update now** in About, release notes in the app, and **What's new** after each update. **Save diagnostics** puts Dune Pulse's logs in one zip with names and account details replaced, ready to attach to a [bug report](#reporting-a-problem-or-an-idea).

All of this is in development builds; there's no public release yet. After a game update, some values may be missing until Dune Pulse catches up. What's coming next, and what we're considering: the [roadmap](docs/ROADMAP.md).

## Guides

How to use each part of Dune Pulse, step by step: [all guides](docs/README.md).

- [Getting started](docs/GETTING-STARTED.md): install, connect to the game, update and remove
- [Dashboard and overlay](docs/DASHBOARD-AND-OVERLAY.md)
- [Map and progression](docs/MAP-AND-PROGRESSION.md)
- [Single-player tools](docs/SINGLE-PLAYER-TOOLS.md): backups, save edits, vehicles, map reveal and the live tools
- [Bases and blueprints](docs/BASES-AND-BLUEPRINTS.md)
- [Voice chat](docs/VOICE-CHAT.md)
- [Troubleshooting and FAQ](docs/TROUBLESHOOTING.md)
- [Privacy and how it works](docs/PRIVACY.md)

This repository is where Dune Pulse is **downloaded** and where you **report problems and ideas**. The source code is kept in a separate repository.

## Download

**There is no public release yet.** When there is, `DunePulseSetup-<version>.exe` will be in [**Releases**](../../releases); versions marked **Pre-release** are betas. Some of what this page describes is in development builds only.

**Check that the file is genuine before running it.** Official releases are signed by **FerreTech Interactive LLC**:

- In Explorer: right-click the file → **Properties** → **Digital Signatures**. The signer must be *FerreTech Interactive LLC* and the signature must be OK.
- Or in PowerShell:

  ```powershell
  Get-AuthenticodeSignature .\DunePulseSetup-<version>.exe | Format-List Status, SignerCertificate
  Get-FileHash .\DunePulseSetup-<version>.exe -Algorithm SHA256
  ```

  `Status` must be `Valid`, and the SHA-256 must match the one in the release notes.

Don't run a Dune Pulse setup from anywhere else, and don't run one whose signature isn't valid.

## Requirements

- **Membership of the [Dune Docker Discord](https://discord.gg/duneawakeningdocker).** Dune Pulse is for its members. You sign in once on each PC through dunedocker.app in your browser.
- Windows 11, 64-bit (x64).
- Administrator approval once, while installing. Dune Pulse itself runs as you, without administrator rights.
- Microsoft's .NET Desktop Runtime 10. You don't need to install it first: if it's missing, setup offers to download it from Microsoft and installs it for you.
- Memory Integrity (HVCI) and Secure Boot can stay on: the driver is signed by Microsoft.

## Install, use and remove

1. Run the setup and approve the administrator prompt.
2. **Sign in.** Start **Dune Pulse** and choose **Sign in with Dune Docker**. dunedocker.app opens in your browser: sign in with Discord there, enter the short code Dune Pulse shows and choose **Authorize Dune Pulse**. Dune Pulse never sees your Discord password. A sign-in lasts up to 7 days, then you sign in again with a new code; **Settings › ACCOUNT** shows it and signs out. If Discord itself is down, Dune Pulse keeps working locally for up to 4 hours (the dashboard, the map, the overlay and the single-player tools); voice chat, the Deep Desert map files, development builds, the 3D view and the community library wait until your membership is confirmed again. Step by step: [Sign in](docs/GETTING-STARTED.md#sign-in).
3. Dune Pulse connects to the game by itself when Dune: Awakening is running, and reconnects after a drop.
4. To remove it: **Settings → Apps → Dune Pulse → Uninstall**. This removes the app, its background service, the driver, the renewal task, its files and your Dune Docker sign-in on this PC. You can keep or delete your settings and remembered characters.

Dune Pulse checks for new versions shortly after it starts and then daily. You can change how often, or turn it off, in **Settings**.

## What it reads, and what it never does

**It reads only what its pages and the overlay show, about you unless noted:**

- your character: health, water, stamina, energy, heat, cold, spice, armor, radiation protection, whether your shield is on, your radiation zone and meter, what you're holding (to tell when you're in build mode), position, map, heading and speed, the security zone you're in (PvE or PvP), your skills, how full your backpack is, and whether a game menu is open; on the main menu, your character's name, level, world, sietch and faction;
- the vehicle you're in: hull, temperature, fuel, modules and speed;
- your world: time of day, Coriolis storm timing, sandstorms near you, the server and region;
- your session: whether you're on the menu, in single player, or on an official or custom server, when the game last saved, and whether it was started with BattlEye off, from the game's own log file (server addresses in it are never kept); and whether BattlEye is running, from the names of running programs;
- your bases: power, water, shields, claim size, power-down timer and generators;
- other bases the game has loaded near you: only where each stands and when you saw it, never whose it is;
- the Landsraad's Top Contributors: guild names and their influence, while the game's Landsraad board is open or, in single player, from your save;
- a base's blueprint or backup, only when you export it, saved where you choose;
- in single player, your save (`game.db`) from your own Windows user's game folder, at the menu or with the game closed, for the progression, map and single-player tools pages. It never reads the save's platform account identifiers;
- the game's window setting, from its settings file, and, while the Achievements page is open, Steam's achievement files for the game on your PC. Steam's account number only picks the file; it is never shown or kept.

**The overlay** is off until you turn it on. It's a see-through window of Dune Pulse's own, drawn over the game: nothing is added to the game, clicks pass through it, and it shows only values Dune Pulse already has. While it's on, the Edit layout key (Ctrl+Shift+F10 by default) edits its layout and the Hide overlay key (Ctrl+Shift+F11) shows or hides it, even with the game in front. Change keys in **Settings › KEYS**.

**It never:**

- shows or stores **other players'** names, positions, health or equipment. Other bases are kept on your PC as locations only (untick **Other bases** in the MAP tab's key to hide them), and the Landsraad's top guilds by name;
- **changes the game online**: with BattlEye running it only reads. The exceptions are the [single-player tools](#single-player-tools), only in single player, [voice chat](#voice-chat), only when you start it for a self-hosted server without BattlEye, and the Admin panel on a self-hosted Dune Docker server with BattlEye off, only after its owner has made you an admin;
- sends keyboard or mouse input, or plays for you;
- reads your **accounts**, passwords, chat or Steam login;
- **uploads** anything about your game, characters, saves or PC: there's no telemetry or analytics. dunedocker.app sees which Discord account signed in, and Dune Pulse asks it every few minutes while open whether that account is still a member. The 3D view asks for the models a base uses, and the community library sends your search. The voice client sends your microphone to the server's voice relay, only while you hold V in a voice session.

**What stays on your PC:** your settings, the overlay's layout and, unless you turn it off in **Settings › GENERAL › Characters**, a memory of your characters (level, world, last place, bases, other bases seen, skills, Landsraad contributors and recent sessions) in `%LOCALAPPDATA%\DunePulse`. Setup logs are in `%ProgramData%\DunePulse\Setup`.

**What it downloads:** update checks and the signed list of approved Dune Pulse builds from `cdn.dunedocker.app`, with nothing about you. The voice client (only when you press **Play with voice** and confirm), the Deep Desert map files and development builds come from `cdn.dunedocker.app` too, and 3D models from `blueprints.dunedocker.app` (only once you turn the 3D view on): these are members-only and carry your Dune Pulse sign-in, so Dune Docker knows which member fetched them. The community library's bases and pictures come from `blueprints.dunedocker.app` while you browse it, and, only if you agree while installing, Microsoft's .NET runtime from Microsoft. None of these carries your character, server or PC details. More: [privacy](docs/PRIVACY.md).

**How it's protected:** a small Microsoft-signed driver copies values out of the game for Dune Pulse's background service, and serves nothing else. It accepts only Dune Pulse's own signed programs, listed by exact file fingerprint in a list signed by FerreTech that expires every 30 days. The service talks only to the Windows user who installed Dune Pulse, reads only the Dune: Awakening process in your own session, and only for game versions it recognizes. The optional Live Link, the part of the live tools that loads into the game, is signed by FerreTech Interactive LLC; setup checks its fingerprint and signer like the programs and installs it in a folder only administrators can change, and Dune Pulse checks that BattlEye isn't running before loading it.

### Single-player tools

These change something only in single player, and only when you use them or have set them to run:

- **Save edits and restores** (such as Refill and repair, save teleport, character, inventory and base edits, journeys, giving items, adding a blueprint or base backup, SQL you type in Save database, or putting a backup back) write to your single-player save (`game.db`). They run only with the game closed, or at the menu once the game has finished saving (the Game Pass version: only with the game closed). Dune Pulse first backs up your save as it is, checks the change on a working copy, then replaces the save in one step. Backups stay in `%LOCALAPPDATA%\DunePulse\Saves\Backups`. An edit you queue while in a world runs by itself once the game has saved at the menu or closed. Refill and repair can also run when Dune Pulse starts with the game closed, only if you turn that on, after a countdown you can skip.
- **The live tools** (teleport and travel, giving items, vehicle kits and spawning a vehicle, Map reveal, completing or resetting journeys and starting contract steps in game, and the Admin panel) are offered by setups that carry them, unticked on a first install. When installed, Dune Pulse loads **Live Link** (`PulseLive.dll`), a small signed part of it, into the game by itself, only in eligible single-player sessions with BattlEye off (or, on a self-hosted Dune Docker server with BattlEye off, only after you press **Request admin** in the Admin panel and the server's owner has made you an admin), and it refuses to run if BattlEye is there. With the Game Pass version, start the game with **Start without BattlEye** on the dashboard. Leave the live tools off if you don't want live features while you play single player.

### Voice chat

In development builds only, for now. On a self-hosted server that runs a voice relay, **Play with voice** lets you talk to players near you. Only when you press it and confirm, Dune Pulse replaces one game file (`gmesdk.dll`) in the Steam version of the game and starts it without BattlEye; when you close the game, it puts the original back. **Never join official servers while the file is replaced: a modified game file there risks a ban.** How to use it, what it changes and its limits: [voice chat guide](docs/VOICE-CHAT.md).

## Reporting a problem or an idea

[Open an issue](../../issues/new/choose) and pick the form that fits:

- **Bug report:** something doesn't work.
- **Game update:** a Dune: Awakening patch stopped or changed what Dune Pulse shows. After a patch Dune Pulse tries to find its way around the new version by itself; when it can't, it says the build is unsupported and reads nothing. That's expected, but tell us.
- **Feature request:** something you'd like it to do. The [roadmap](docs/ROADMAP.md) lists what's already planned.

Please leave out personal details: character and account names, server names you'd rather keep private, IP addresses and personal file paths.

**Security problems:** don't open an issue. Report them privately, as described in [SECURITY.md](SECURITY.md).

## Things to know

- **Unofficial.** Dune Pulse is a community tool. It isn't affiliated with or endorsed by Funcom or Legendary.
- **Use it at your own discretion.** Neither Funcom nor BattlEye, the game's anti-cheat, has an official position on it.
- **Beta.** Expect rough edges, and some values may be missing for a while after a game patch.
- **Read-only online.** With BattlEye running, Dune Pulse only reads and doesn't change the game.

These optional features do change something:

| Feature | Where it works | What it does |
| --- | --- | --- |
| **Save edits** | Single player | Writes to your save, after backing it up |
| **Live Link** (`PulseLive.dll`, unticked on a first install) | Eligible single-player sessions with BattlEye off | Loads into the game |
| **Admin panel on a server** | A self-hosted Dune Docker server with BattlEye off, where the owner has made you an admin | Loads Live Link into the game, only after you press **Request admin** |
| **Voice chat** | A self-hosted server with BattlEye off, only when you start it | Replaces one game file for that session |

The Admin panel doesn't work on official servers: Dune Pulse won't load Live Link there.

## Credits and names

Copyright © 2026 Red-Blink and FerreTech Interactive LLC, with contributors. The driver and the background service are by FerreTech Interactive LLC. Published by FerreTech Interactive LLC.

Built in partnership with [Red-Blink](https://github.com/Red-Blink), originator of the [DuneDocker.app](https://dunedocker.app) community project. "FerreTech Interactive" is a name of FerreTech Interactive LLC. Licensing and third-party notices are in [LICENSE.md](LICENSE.md).

**Game data and images:** Game data compiled by the [dunedocker.app](https://dunedocker.app) team. Reuse of our compilation with a link to us is welcome; bulk scraping or redistribution of it, including with automated tools or AI agents, needs our permission.

All intellectual property and assets related to the *Dune: Awakening* game are reserved by [Funcom](https://www.funcom.com/) and [Legendary](https://www.legendary.com/). Dune Pulse is fan-made and not affiliated with the *Dune: Awakening* game, Funcom or Legendary. Game content © [Funcom Oslo AS](https://www.funcom.com/). The MIT License applies only to the software code.
