# Privacy and how it works

What Dune Pulse reads, what it never does, what stays on your PC, what it downloads, and how the part that reads the game is protected.

## What it reads

Only what its pages and the overlay show, and only about **you**, unless noted:

- **Your character:** vitals (health, water, stamina, energy), heat, cold, spice and sun exposure, armor and radiation protection, your shield, radiation, position, map, heading and speed, your security zone, what you're holding (to tell build mode), how full your backpack is, whether a game menu is open, your skills, and at the main menu your name, level, world, sietch and faction.
- **Your vehicle:** hull, temperature, fuel, modules and speed.
- **Your world:** time of day, Coriolis storm timing, nearby sandstorms, the server and region.
- **Your session:** menu, single player, or official or custom server; when the game last saved; and whether BattlEye is running.
- **Your bases:** power, water, shields, claim, power-down timer and generators.
- **Other bases near you:** only where each stands and when you saw it, never whose it is.
- **The Landsraad's Top Contributors:** guild names and their influence, while the board is open in game, or from your save in single player.
- **In single player, your save,** from your own Windows user's game folder, at the menu or with the game closed. Never the save's platform account identifiers.
- **The game's window setting,** from its settings file, so Dune Pulse can warn you about exclusive fullscreen.
- **The game's log,** for the session details above, whether BattlEye was off when it started, and the Deep Desert layout it last loaded. Server addresses in it are never kept.
- **Steam's achievement files** for the game on this PC, while the Achievements tab is open. Your Steam account number only picks the file; it's never shown or kept.

## What it never does

- Show or store **other players'** names, positions, health or equipment. Other bases are kept as locations only, and the Landsraad's top guilds by name. The background service filters this out before the app sees anything.
- **Change the game online.** With BattlEye running it only reads. The exceptions are the [single-player tools](SINGLE-PLAYER-TOOLS.md), in single player only, [voice chat](VOICE-CHAT.md), only when you start it for a self-hosted server, and the [Admin panel](SINGLE-PLAYER-TOOLS.md#admin-panel) on a self-hosted Dune Docker server, only with BattlEye off and after its owner has made you an admin.
- Send keyboard or mouse input, or play for you.
- Read your **accounts**, passwords, chat or Steam login. The one sign-in it asks for is Dune Docker's, below.
- **Upload** anything about your game, characters, saves or PC. There's no telemetry or analytics, and the crash log stays on your PC. The one thing it sends about you is your Dune Docker sign-in, below.

## Dune Docker sign-in

Dune Pulse is for members of the Dune Docker Discord server. It starts locked until dunedocker.app confirms your membership. You sign in once on dunedocker.app's own page in your browser, with Discord; Dune Pulse never sees your Discord password. It keeps only the sign-in it gets back, in Windows Credential Manager for your Windows user, for at most 7 days.

While Dune Pulse runs, it asks dunedocker.app every few minutes whether that sign-in is still a member. The members-only downloads below carry the sign-in too. Nothing about your game, character, save or PC goes with them. Signing out in **Settings › ACCOUNT**, or on the website, ends it. Uninstalling Dune Pulse removes it from this PC. Development builds also need the **QA Tester** role on the Discord server, which the same check reads.

## What stays on your PC

All in `%LOCALAPPDATA%\DunePulse`, for your Windows user only:

- **`settings.json`:** your settings and choices, including the overlay's layout.
- **`characters.json`:** what Dune Pulse remembers of each character (level, world, last place and vitals, last vehicle, bases, sessions). It's on by default; turning it off in **Settings › Characters** deletes it.
- **`Saves\Backups`:** your single-player save backups, and a write log of each edit (no paths or account details).
- **Logs** (among them `crash.log`, `live.log`, `overlay.log`, `voice.log`, and `access.log` for the sign-in, which never holds the sign-in itself). They leave your PC only if you share a diagnostics zip yourself, and that zip replaces names, addresses and account IDs first.

Setup and update logs are in `%ProgramData%\DunePulse\Setup`.

## What it downloads

None of these requests carries your character, server or PC details. Only the members-only ones carry your Dune Docker sign-in.

| What | When | From |
| --- | --- | --- |
| The membership check | At start, then every few minutes while Dune Pulse runs | `dunedocker.app` |
| Update check and release notes | A few seconds after start, then daily (change or turn off in Settings) | `cdn.dunedocker.app` |
| The new setup | Only after you choose **Update now** | `cdn.dunedocker.app` (Dev builds: members-only) |
| The signed list of approved Dune Pulse builds | At startup and daily, by a task setup installs | `cdn.dunedocker.app` |
| The voice client | Only when you press **Play with voice** and confirm | `cdn.dunedocker.app`, members-only |
| Deep Desert map pictures | When the MAP tab shows a Deep Desert layout it doesn't have yet | `cdn.dunedocker.app`, members-only |
| 3D models of a base's pieces | Only after you turn the 3D view on | `blueprints.dunedocker.app`, members-only |
| The community library's bases and pictures, matching your search | Only while its window is open | `blueprints.dunedocker.app` |
| Microsoft .NET Desktop Runtime | While installing, only if it's missing and you agree | Microsoft |

## How it's protected

Dune Pulse has three parts:

- the **app** you see, which runs as you;
- a **background service** that does the reading;
- a small **driver** that copies values out of the game for the service.

A driver runs with the most privileges on a PC, so it's the most tightly controlled part:

- **Signed by Microsoft.** It works with Memory Integrity (HVCI) on.
- **It only reads.** It has no way to write to the game.
- **Only Dune Pulse's own programs can use it.** They're listed by exact file fingerprint in a list signed by FerreTech Interactive LLC. A changed or unknown program is refused, even one running as administrator.
- **Approval runs out.** That list expires within 30 days and is renewed automatically. A build found to be bad stops being approved.
- **One user, one game.** The service talks only to the Windows user who installed Dune Pulse, and reads only the Dune: Awakening process in that user's session, only for game versions it recognises or has set itself up for.
- **Gentle.** Reading is limited and spread out so it doesn't affect the game's performance.
- **Updates are checked.** The app accepts a download only if it matches the release list's fingerprint and size and is newer than what you have, and setup only installs a file signed by FerreTech Interactive LLC.

The optional **Live Link** is signed by FerreTech Interactive LLC too. Setup checks its fingerprint and signer and installs it where only administrators can change it. Dune Pulse loads it only in single player with BattlEye off, or on a self-hosted server with BattlEye off after you press **Request admin**. Request admin and each command you send go to that server over the game's own connection, so its owner can see them.

**What this doesn't cover.** These checks prove which Dune Pulse programs are running. They don't make a PC that's already compromised safe.

## Things to know

Dune Pulse is an **unofficial community tool**, not affiliated with or endorsed by Funcom or Legendary. Neither Funcom nor BattlEye has an official position on it, so use it at your own discretion.

To remove everything, see [Remove it](GETTING-STARTED.md#remove-it).
