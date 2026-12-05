# Single-player tools

Dune Pulse can back up your single-player save, show what's in it, and make a few changes to it. Its optional live tools can also act in the game while you play single player with BattlEye off.

> **Single player only.** Nothing here changes an online character or writes to a server. Save edits back up your save first, and **Restore** under Backups undoes them.

The tools are under **TOOLS › Single-Player**. In multiplayer, that page shows what the tools can do once you play single player.

## The tools

Each tool carries a tag. Hover it for what it means.

| Tag | Meaning |
| --- | --- |
| **READ** | Only reads your save. Works any time |
| **SAVE** | Changes your save, with a backup first, while the game is closed or at the main menu |
| **LIVE** | Works in the game while you play single player with BattlEye off |
| **SETTINGS** | Only settings: nothing changes until the tool runs |

| Tool | Tag | What it does |
| --- | --- | --- |
| **Backups** | SAVE | Copies of your save, and restoring one |
| **Inventory** | READ | Your backpack, gear, base storage and vehicle holds, from your save |
| **Base import / export** | READ · SAVE | Export a base, or add a blueprint to your save ([guide](BASES-AND-BLUEPRINTS.md)) |
| **Refill and repair** | SAVE | Repairs gear and vehicles, and tops up hydration, water containers, blood sacks, base water, generators and vehicle fuel, in one step |
| **Journeys and contracts** | SAVE | Complete or reset a journey, a step or a contract, with the rewards the game gives |
| **Teleport / Travel** | LIVE · SAVE | Move your character in the game, or in your save for the next time you load in |
| **Land claim** | SAVE | Expand or shrink a base's claim |
| **Give items** | LIVE · SAVE | Add items in the game while you play, or into your save |
| **Refill at launch** | SETTINGS | Choose Refill and repair's jobs, and whether it runs when Dune Pulse starts |
| **Queued edits** | SAVE | Edits waiting for the game to reach the main menu |

Tiles marked **Coming later** aren't built yet.

At the top of the page, a box shows your save's state: **Ready to edit**, **Edits wait**, **Can't edit now**, **Read only** or **Not available**, with when it was saved, whose it is and how many backups there are.

If you chose a different character under **LAST PLAYED**, the tools are locked until you choose the save's own character, or no one.

## When save edits can run

Save edits need one of:

- **the game closed**, or
- **the game at the main menu**, once it has finished saving.

While you're in a world, a tool says why it's waiting. Some edits can be queued instead (below).

**Every edit shows what will change first.** Nothing is written until you confirm. Then Dune Pulse backs up your save as it is, checks the change on a working copy, and replaces the save in one step.

## Backups

**TOOLS › Single-Player › Backups.**

- **Back up now** keeps a copy of your save. If nothing changed since the last backup, no new copy is made.
- A backup is also made before every edit and every restore.
- The newest 60 are kept, plus the very first.
- They live in `%LOCALAPPDATA%\DunePulse\Saves\Backups`. **Open folder** shows them.

**Restore** puts a backup back. It asks first, and backs up your save as it is now, so a restore can be undone too. It needs the game closed or at the main menu.

**Delete** moves a backup to the Recycle Bin. Your game save isn't touched.

Each edit, restore and refusal is also written to `Saves\write-log.jsonl`: when, what, the outcome and checksums, never paths or account details.

> Uninstalling Dune Pulse with **Also remove my Dune Pulse settings and saved bases** ticked deletes these backups. Copy any you want to keep first.

## Queued edits

While you're in a world, **Refill and repair**, **Teleport** in your save, and **Land claim** offer **Queue for the menu** instead. A queued edit runs by itself, with a backup first, once you're at the main menu and the game has finished saving, or when the game closes.

- The TOOLS tab shows how many are waiting: **TOOLS · 2**.
- **Queued edits** lists them, with **Cancel** for each and **Cancel all**.
- Up to 20 can wait. Game Pass and test-client saves can't queue.

## Refill and repair

Press **Refill and repair…**, check the list of changes, then confirm. Each line says what changes, for example "Hydration: 40% → 100%".

**Refill at launch** chooses which jobs it runs: base water, base power (generator fuel, windtrap filters), vehicle repair, gear repair, water containers, hydration, blood sacks and vehicle fuel. You can also tick **Run automatically when Pulse starts with the game closed**. It's off unless you turn it on. Then a 15-second countdown appears at the bottom when Dune Pulse starts, with **Run now**, **Skip this time** and **Turn off**. It's skipped if the game starts during the countdown.

## Journeys and contracts

Search for a journey, a step or a contract as the game names it, then **Complete…** or **Reset…**. Completing gives what the game would: XP (with your world's XP setting), the skill points and intel of the levels it brings, tags, recipes and items. Resetting takes them back.

- Completing something that unlocks a Steam achievement warns you first and asks you to confirm again.
- If the game's data doesn't match your installed game, edits are locked, and **Report this…** lets you tell us.
- With the live tools loaded, the buttons become **Complete in game…** and **Reset in game…**: journeys change in the game itself, without a backup, and a live reset doesn't take back rewards. Contracts still change in your save at the main menu.

## Teleport and travel

**TOOLS › Single-Player › Teleport / Travel** has two parts.

**In your save** moves your character for the next time you load in. Choose one of your bases or a discovered place, or type X, Y and height in metres, then **Teleport…** and confirm. *Not yet checked in game through Dune Pulse.*

**In the game** needs the [live tools](#live-tools):

- Open the game's map, hold **Shift** and left-click a spot: your character goes there. Long moves show the game's loading screen.
- **Return** goes back to where you were before the last teleport.
- **Go to a point** lists dungeons, points of interest, ecolabs, story and seasonal places on each map. Its button says **Teleport**, **Travel** or **Travel, then teleport**. Travel to another map uses the game's own confirmation, like the ornithopter. Few destinations have been travelled to so far, so report any that fail.

## Land claim

Choose a base. A grid shows its claim. **Expand one ring…** or **Shrink one ring…**, then **Change the claim**. Cells with building pieces are never removed, and a claim goes up to 5 rings around the Sub-Fief. The change shows the next time you load in. *Not yet checked in game.*

## Give items

Search for an item and set the amount, quality and durability.

- **Give in game** (live tools) adds it while you play; what doesn't fit drops at your feet.
- **Add to save…** puts it in your backpack while the game is closed or at the menu.

*Built, not yet tried in game.*

## Inventory

A read-only view of your backpack, worn gear, loadout, unique schematics, each base's storage and your vehicles' holds, as the game last saved them. Hover an item for its details.

## Live tools

The live tools are a small helper, signed by FerreTech Interactive LLC, that Dune Pulse loads into the game for **Teleport / Travel** in the game, **Give in game**, and journeys in game.

- **Installing:** tick **Also install the live tools (Live teleport)** in setup. To add them later, open **Windows Settings › Apps › Dune Pulse › Modify** and tick it there.
- **When they work:** only in a single-player world, with BattlEye off, on the Steam version. Dune Pulse checks BattlEye isn't running before loading the helper, and the helper refuses to run if BattlEye is there.
- **No button needed:** Dune Pulse loads the helper by itself when you're eligible, and unloads it when you leave the world or close Dune Pulse.
- **The HELPER light** in the footer: grey when off, amber while loading, green when loaded, red when it gave up (click it to try again).

If you don't want live features while you play single player, leave the live tools uninstalled.

## Game Pass and the test client

The Steam PTC save is **read only** in Dune Pulse: you can view it (inventory, exports, blueprints) but it isn't backed up or edited. The Game Pass save works with the save tools, but only with the game closed: close the game, wait a moment for it to hand its save to Xbox, then make your change. Edits can't be queued for it, and the live tools don't work with Game Pass.

## Not yet tried in game

These are built and checked, but haven't been tried for real yet: save teleport, land claim, give items, placing an imported blueprint, live journeys from the page, most travel destinations, and save edits and live tools on game version 1.6.0. Keep a backup and please report anything that looks wrong.
