# Bases and blueprints

Export a base, look inside blueprints and base backups, browse the Dune Docker community library, and add a blueprint or a base backup to your single-player save.

## Export a base

**TOOLS › Single-Player › Base import / export**, on **Export**.

Choose a base from your save, then one of two kinds:

| Kind | What it holds | For |
| --- | --- | --- |
| **Backup** (**Export backup**) | The whole base as the game stores it: pieces, placeables, storage and the claim | Keeping a base, or moving it to a [Dune Docker](https://dunedocker.app) server. On the Dune Docker console, use **Base Backups › Import**. It asks you to confirm, because a single-player save doesn't record the game build |
| **Blueprint** (**Export blueprint**) | The layout only: piece types, positions, rotations and placeables, without storage or claim | The Dune Docker blueprint importer, or adding to a save |

Exporting only reads your save, so it works with the game open or closed. Bases you've picked up can't be exported.

**From the live game:** **Export from the game…** (also **Export…** on the dashboard's BASE card) exports the base you're standing in, read from the running game. Stand inside the base's claim. It doesn't need the live tools. Exporting large bases on servers hasn't been proven yet.

Exports are saved where you choose. The dialog starts in `%LOCALAPPDATA%\DunePulse\Blueprints`, so they also show up in the Blueprints viewer. **View it in Blueprints** opens one after exporting.

## Look inside blueprints and backups

**TOOLS › Blueprints** is read only: it never changes a file or your save.

The list on the left has:

- **YOUR FILES:** your exports and anything you opened with **Open…** (a copy is kept in your Blueprints folder);
- **IN YOUR SAVE:** blueprint items and picked-up bases;
- **BLUEPRINT INSTALLER BACKUPS:** listed only; restore them with that installer;
- **COMMUNITY LIBRARY.**

Pick one and choose a view:

- **Plan:** a top-down plan, level by level, with a key for foundations, walls, windows, doors, columns and placeables.
- **3D view:** see below.
- **Build list:** the pieces it uses.

**Expand** fills the window; **Esc** or **Restore** returns.

### The 3D view

The 3D view draws a base as Blueprint Studio does, with Studio's models. It's off until you choose **Turn on the 3D view**, because it downloads each piece's model from `blueprints.dunedocker.app`. Those requests tell the site which pieces the base uses; nothing about you, your save or your files is sent. Models are kept on your PC once downloaded. **⋯ › Turn off the 3D view** turns it off again. The 3D view and the community library need a confirmed Dune Docker membership ([sign in](GETTING-STARTED.md#sign-in)), so they close while Dune Pulse is locked or in limited use.

- It draws with your graphics card (Direct3D 11). On a PC without a usable one it falls back to Windows' software drawing, which works but turns large bases slowly.
- Very large bases show only partly in 3D, and can use a lot of memory; the plan always shows all of it.
- If it shows blank, use **⋯ › Reload the 3D view**.

### Community library

**Browse the community library** opens public bases shared on `blueprints.dunedocker.app`. Search by title. For each base: **View** it in 3D, **Save** a copy to your Blueprints folder, or **Open on the site**. Dune Pulse asks the site only for the list, the pictures and a base you view or save. The pictures need Microsoft's WebP Image Extension.

## Add a blueprint to your save

**TOOLS › Single-Player › Base import / export**, on **Import**. Single player only.

1. Pick a blueprint from your Blueprints folder, or **Choose a file…**. It takes Dune Docker blueprint files, such as Dune Pulse's own blueprint exports and the Dune Docker console's downloads.
2. Dune Pulse says what's in it and what it leaves out (such as a claim console).
3. **Add to save…** shows where it goes: a Solido Replicator in your backpack. **Add it** writes it, with a backup first. It needs the game closed or at the main menu.
4. Start the game, take the Solido Replicator from your backpack and place it with the game's blueprint tool, wherever you like.

You can also choose **Add to save…** from a blueprint in the Blueprints viewer.

Placing an imported blueprint has worked in game. Older versions could leave some deployables, such as Fuel-Powered Generators, on their side: if yours are, import the blueprint again. Keep the backup, and please report anything that looks wrong.

## Add a base backup to your save

The same **Import** takes a whole base backup: one made with **Export backup**, or a Dune Docker console download.

1. Pick it from your Blueprints folder (marked "base backup"), or **Choose a file…**. Dune Pulse checks it with the Dune Docker console's own rules first.
2. **Add to save…** shows what it adds: the whole base, with its storage and items, as a picked-up base. **Add it** writes it, with a backup first. It needs the game closed or at the main menu.
3. Start the game and place it with the game's base backup tool, wherever you like. Nothing in the world changes until you do.

Importing the same file twice gives you two backups. A base with a Solido or a sinkchart in a storage can't be imported yet. A server's tax invoices are left out, as a single-player save has no taxes.

*Placing an imported base hasn't been tried in game yet.* Keep the backup, and please report how it goes.
