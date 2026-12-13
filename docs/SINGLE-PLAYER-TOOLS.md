# Single-player tools

Dune Pulse can back up your single-player save, show what's in it, and make a few changes to it. Its optional live tools can also act in the game while you play single player with BattlEye off.

> **Single player only.** Nothing here changes an online character or writes to a server, except the [Admin panel on a Dune Docker server](#on-a-dune-docker-server). Save edits back up your save first, and **Restore** under Backups undoes them.

The tools are under **TOOLS › Single-Player**. In multiplayer, that page shows what the tools can do once you play single player.

## The tools

Each tool carries a tag. Hover it for what it means.

| Tag | Meaning |
| --- | --- |
| **READ** | Only reads your save. Works any time |
| **SAVE** | Changes your save, with a backup first, while the game is closed or at the main menu (Game Pass: closed only) |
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
| **Map reveal** | LIVE · SAVE | Survey the whole map in game, or clear the fog of chosen areas in game or in your save |
| **Land claim** | SAVE | Expand or shrink a base's claim |
| **Give items** | LIVE · SAVE | Add items in the game while you play, or into your save |
| **Vehicles** | LIVE · SAVE | Spawn a whole vehicle in game, or get every part a vehicle needs, in game or into your save |
| **Admin** | LIVE | The [Admin panel](#admin-panel)'s switches: god mode, flight, no thirst, frozen time and more |
| **Refill at launch** | SETTINGS | Choose Refill and repair's jobs, and whether it runs when Dune Pulse starts |
| **Queued edits** | SAVE | Edits waiting for the game to reach the main menu |

Tiles marked **Coming later** aren't built yet.

At the top of the page, a box shows your save's state: **Ready to edit**, **Edits wait**, **Can't edit now**, **Read only** or **Not available**, with when it was saved, whose it is and how many backups there are.

If you chose a different character under **LAST PLAYED**, the tools are locked until you choose the save's own character, or no one.

## When save edits can run

Save edits need one of:

- **the game closed**, or
- **the game at the main menu**, once it has finished saving (Steam only).

While you're in a world, a tool says why it's waiting. Some edits can be queued instead (below).

**One copy of the game.** If two copies of Dune: Awakening are running (Steam and Game Pass, or two of the same), save edits, the live tools and live readings wait until you close one. Your save stays readable.

**Game Pass: close the game first.** The Game Pass version keeps two copies of your save. While the game runs, even at the main menu, it works in its own copy, and only when it closes does it hand that copy to Xbox, which is the copy it loads next time. An edit made with the game open would be overwritten by that hand-over, so Dune Pulse changes the Game Pass save only with the game closed, and waits a moment after it closes for the hand-over to finish. Queued edits don't run for Game Pass for the same reason.

**Every edit shows what will change first.** Nothing is written until you confirm. Then Dune Pulse backs up your save as it is, checks the change on a working copy, and replaces the save in one step.

## Backups

**TOOLS › Single-Player › Backups.**

- **Back up now** keeps a copy of your save. If nothing changed since the last backup, no new copy is made.
- A backup is also made before every edit and every restore.
- The newest 60 are kept, plus the very first.
- They live in `%LOCALAPPDATA%\DunePulse\Saves\Backups`. **Open folder** shows them.
- With the Game Pass version, **Back up now** works while the game runs too.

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
- If the game's data doesn't match your installed game, edits are locked, and **Report this…** lets you tell us. After a game update you can choose **Continue anyway…** to unlock them at your own risk, for that game version only; **Lock again** undoes it. If Dune Pulse couldn't check your game version at all, edits stay locked.
- With the live tools loaded, the buttons become **Complete in game…** and **Reset in game…**: journeys change in the game itself, without a backup, and a live reset doesn't take back rewards. Contracts still change in your save at the main menu.

## Teleport and travel

**TOOLS › Single-Player › Teleport / Travel** has two parts.

**In your save** moves your character for the next time you load in. Choose one of your bases or a discovered place, or type X, Y and height in metres, then **Teleport…** and confirm. *Not yet checked in game through Dune Pulse.*

**In the game** needs the [live tools](#live-tools):

- Open the game's map, hold **Shift** and left-click a spot: your character goes there. Long moves show the game's loading screen.
- **Return** goes back to where you were before the last teleport.
- **Go to a point** lists dungeons, points of interest, ecolabs, story and seasonal places on each map. Its button says **Teleport**, **Travel** or **Travel, then teleport**. Travel to another map uses the game's own confirmation, like the ornithopter. Polar Sink is on the list with its arrival points, and so are The Facility, Ecolab 195 and Sandfly Fortress. Few destinations have been travelled to so far (Polar Sink only from The Facility, and not yet Ecolab 195 or Sandfly Fortress), so report any that fail.

## Land claim

Choose a base. A grid shows its claim. **Expand one ring…** or **Shrink one ring…**, then **Change the claim**. Cells with building pieces are never removed, and a claim goes up to 5 rings around the Sub-Fief. The change shows the next time you load in. *Not yet checked in game.*

## Give items

Type part of an item's name in **ITEM**, or click the box to browse; a category list narrows it. Then set the amount, quality and durability.

- **Give in game** (live tools) adds it while you play; what doesn't fit drops at your feet.
- **Add to save…** puts it in your backpack while the game is closed or at the menu.

**Augments.** Weapons, armor, power packs, shields and Mk6 power units that take augments get an **AUGMENTS** section: up to 3 for weapons, 2 for armor and Mk6 power units, 1 for power packs and shields. Pick from the augments that fit the item, each with its quality (from its lowest grade to 5) and its roll, from **Best (100%)** to **Lowest (0%)**, or **Random** to let the game roll. Augments are fitted in game only, on one item at a time: set the amount to 1, and choose **No augment** to add the item to your save.

*Give items has been tried in game with only a few items, and augments on one weapon and one armor piece. Report anything that doesn't arrive as chosen.*

## Vehicles

Under **Single-Player › Vehicles**: a vehicle's parts to put together yourself, or a whole vehicle spawned in front of you.

**Vehicle kit** gives every part a vehicle needs at one tier (chassis, power supply, engine, hull, and its wheels, treads or wings) in one step, in game or into your save. Put the vehicle together at a vehicle station in game. Seats, storage, scanners, boosts and weapons are extras you add one by one in Give items. Adding a kit to your save needs a free backpack slot for every part. The list also has Dune Pulse's own Mk6 loadouts (Sandbike racer, Buggy miner and combat, Sandcrawler harvester, Scout Ornithopter explorer and combat, Assault Ornithopter combat, Carrier Ornithopter hauler): every slot filled, extras included, with the game's unique parts where they fit.

**Spawn a vehicle** puts a whole vehicle in front of you, already put together and with the parts of the loadout you pick (for example *Sandbike · Mk1, extra seat*, *Scout Ornithopter · Mk6, combat* or *Buggy · Mk6, Polar Sink*), and the Carrier Ornithopter's Cargo Container and Water Container, ready to lift. It's the game's own spawn, so the game saves the vehicle like one you built, and it becomes yours when you get in. Ornithopters appear about 30 m ahead and a little up; give big vehicles room. It works in game only, in single player with BattlEye off, like Give in game.

*Neither has been tried from Dune Pulse yet. The game's own spawn has been tried with a Sandbike and a Scout Ornithopter; the other vehicles, the Polar Sink loadouts and the containers haven't. Please report a kit that leaves a vehicle short of a part.*

## Map reveal

**TOOLS › Single-Player › Map reveal** reveals a map the way the game's survey probe does. Choose **Hagga Basin**, **Polar Sink** or the **Deep Desert**; it opens on the map you're on and shows how many areas are surveyed and free of fog.

- **Survey the whole map:** **Survey in game…** surveys every area at once, with the game's own reports, survey points and places. It also completes that map's survey journey and contract steps, and can unlock an exploration achievement and Dunipedia entries. It needs the [live tools](#live-tools), and you must be on that map. Your save is backed up first; **Restore** under Backups undoes it with the game closed.
- **Clear the fog of areas:** tick the areas you want (**Choose all with fog** picks them all), then **Clear in game**, or **Clear in save…** with the game closed or at the menu (with a backup first). Clearing fog alone leaves the area's survey to do. The Deep Desert can't be cleared area by area yet; surveying the whole map works there.

*The whole-map survey has been tried in game on Polar Sink and in the Deep Desert. Clearing chosen areas hasn't been tried from Dune Pulse yet.*

## Admin panel

In game, with Live Link loaded, the Admin panel key (**F8** by default) opens an Admin panel over the game, laid out like the GM Menu mod. Its switches include God mode, Fly, No thirst, Freeze time, Infinite durability, No cold, Invisible to NPCs, Speed boost, No spice addiction, Full stamina, Full power and Infinite ammo. Sliders set speed, hydration, health, the time of day and how fast time passes, and presets turn a set of switches on (**Reset All Flags** turns them off). Its Items, gear set, vehicle, teleport and water tabs use Dune Pulse's own live tools, and the item list filters and sorts by tier. Controls that don't work are greyed with the reason. The Fly key (**F9** by default) turns Fly on or off.

*Tried in game on one PC: Infinite ammo, Full Health, the speed slider and the time controls. The other switches, the presets and the tier filter haven't been tried yet. Invisible to NPCs shows as unknown after a restart until you switch it.*

### On a Dune Docker server

On a self-hosted Dune Docker server with BattlEye off, the panel opens with **Request admin** at the top. Once the server's owner has added you to its admin list in the Dune Docker Console, the panel's commands are sent to the server, which decides whether each one runs; the switches show what Dune Pulse last sent, not what the server has. It never works on official servers.

*Only Fly, with up and down, has been tried on a server.*

## Inventory

A read-only view of your backpack, worn gear, loadout, unique schematics, each base's storage and your vehicles' holds, as the game last saved them. Hover an item for its details.

## Live tools

The live tools use **Live Link**, a small part of Dune Pulse signed by FerreTech Interactive LLC, that Dune Pulse loads into the game for **Teleport / Travel** in the game, **Give in game**, journeys in game, **Map reveal**, the in-game parts of **Vehicles**, and the **Admin panel**.

- **Installing:** tick **Also install the live tools (Live teleport)** in setup. To add them later, open **Windows Settings › Apps › Dune Pulse › Modify** and tick it there.
- **When they work:** only in a single-player world, with BattlEye off (the Admin panel can also work on a [Dune Docker server](#on-a-dune-docker-server)). On the Game Pass version, start the game with **Start without BattlEye** on the dashboard. Dune Pulse checks BattlEye isn't running before loading Live Link, and Live Link refuses to run if BattlEye is there.
- **No button needed:** Dune Pulse loads Live Link by itself when you're eligible, and unloads it when you leave the world or close Dune Pulse.
- **The LIVE LINK light** in the footer: grey when off, amber while loading, green when loaded, red when it gave up (click it to try again).

If you don't want live features while you play single player, leave the live tools uninstalled.

## Game Pass and the test client

The Steam PTC save is **read only** in Dune Pulse: you can view it (inventory, exports, blueprints) but it isn't backed up or edited. The Game Pass save works with the save tools, but only with the game closed, not at the main menu: close the game, wait a moment for it to hand its save to Xbox, then make your change ([why](#when-save-edits-can-run)). Edits can't be queued for it. The live tools work with Game Pass when you start the game with **Start without BattlEye** on the dashboard (single player only; start from the Xbox app to play online).

## Not yet tried in game

These are built and checked, but haven't been tried for real yet: save teleport, land claim, most items and augments in Give items, vehicle kits and spawning from Dune Pulse, clearing chosen areas with Map reveal, placing an imported blueprint, live journeys from the page, most travel destinations, two copies of the game at once, save edits and live tools on game version 1.6.0, most of the Admin panel, and changing keys. Game Pass save edits have been tried with one teleport on one PC. Keep a backup and please report anything that looks wrong.
