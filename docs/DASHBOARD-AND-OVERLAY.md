# Dashboard and overlay

Your character at a glance while you play, in Dune Pulse's window or drawn over the game.

## Dashboard

### While you play

**PLAYER**
- Bars for health, water, stamina and energy. A bar turns amber below 40% and red below 20%.
- Tiles for heat, cold, spice and sun exposure once they build up.
- Armor and radiation protection.
- Your backpack's slots and volume.
- Chips for your vehicle or **On foot**, shelter, **Build mode**, your shield and radiation.

**WORLD**
- Server, sietch and region, and the game version.
- The map, and your Deep Desert sector.
- The security zone (PvE in green, PvP in red).
- Your position and heading, and the sun dial (server time).
- The **sandstorm** chip: how far and which way a sandstorm is, and when to get to shelter.
- The **Coriolis storm** chip: a countdown to the next storm, and the storm's stage while it's on. In multiplayer the countdown is an estimate of the Deep Desert's weekly storm. In single player it comes from your save, and runs later if the game is paused or closed.

**VEHICLE** (while you're in one)
- Temperature, fuel, speed and altitude.
- Each module's condition. Worn modules always show; the rest fold away.

**BASE** (your base, or the one you're in)
- The power-down countdown, power, water and storage, shields and the circuit.
- Its readings refresh while the Sub-Fief console is open in game.
- **Export…** saves the base as a blueprint ([guide](BASES-AND-BLUEPRINTS.md)).

**SAVED BASES** (single player)
- Every base in your save: its pieces, worn pieces, placeables, claim, generator fuel and water.

### With the game closed

- **LAST PLAYED:** up to three characters, with type, world, level, last place and when. Click one to show what Dune Pulse remembers of it ([characters](GETTING-STARTED.md#characters)).
- **PLAY TIME:** today, the last 7 days, time in the Deep Desert and time per character.
- **At the game's main menu,** the PLAYER card becomes **CHARACTER SELECT**. It shows that character's last place and vitals, last vehicle, bases and sessions.

### Base power-down warnings

A strip at the top of the dashboard warns when a base you've seen is about to power down. It lists up to three, soonest first, from 10 days before until 7 days after. It's amber, and turns red when any base has less than 3 days left. It shows with the game closed too, so you know before you log in.

### Empty values

A value Dune Pulse can't read on your game version, or in this mode, shows **—**. It never makes one up.

## Overlay

The overlay draws widgets over the game: a see-through window of Dune Pulse's own. Nothing is added to the game, and clicks pass through it.

**It's off until you turn it on.** Choose **SHOW OVERLAY** at the top of Dune Pulse, or **Show overlay** on the OVERLAY page.

> **Set the game to Borderless or Windowed** in its video settings. Exclusive fullscreen draws over the overlay, and Dune Pulse warns you if it's set.

The overlay hides itself over game menus, cutscenes and loading screens, at the main menu, and while the game is minimized.

### Shortcuts

| Keys | What they do |
| --- | --- |
| **Ctrl+Shift+F10** | Edit the layout, and finish editing |
| **Ctrl+Shift+F11** | Show or hide the overlay |
| **Ctrl+Shift+Plus / Minus** | Zoom the minimap |

They work with the game in front. If another program holds them, use the buttons on the OVERLAY page.

### Widgets

Choose them on the OVERLAY page.

- **Vitals:** health, water, stamina and energy. Each is a bar, or a curved ring gauge like the game's (left or right, outer or inner). **All rings** and **All bars** set them all at once.
- **Status effects:** radiation, heat, cold and spice while they build up.
- **Inventory:** your backpack's slots and volume.
- **Navigation and world:** compass, coordinates, minimap, radiation, zone (PvE/PvP), sandstorm warning, next storm, base power, sun dial, and shelter and sun.
- **Vehicle:** status and modules, fuel, temperature and speed.

**When shown** sets, for each widget, whether it shows on foot, in a vehicle or in build mode. By default widgets hide in build mode. Further options:

- **Hide a widget when it has no value.**
- **Show numbers instead of percentages** (current / maximum, where the game gives them).
- **Opacity.**
- **Let OBS window capture list the overlay,** for streaming.

### Arranging it

Press **Ctrl+Shift+F10**, or **Edit layout** on the OVERLAY page. While editing, the game doesn't get your clicks.

- **Drag** a widget to move it. It docks to the screen's edges and centre and to other widgets; hold **Alt** to move it freely.
- **Drag the grip** on its right edge to resize it.
- Rings on one side move together; hold **Shift** to move one alone.
- **Right-click** a widget to put it back where it started.
- **Ctrl+Shift+F10** again finishes. **Reset layout** on the page resets everything.

You can edit the layout without the game running. The layout is kept on this PC only.

### Minimap

North is up, and a gold arrow shows you. It has maps for Hagga Basin, Arrakeen (upper and lower), Harko Village and Polar Sink, but none for the Deep Desert yet. It zooms from 2 km across down to 100 m. In single player on Hagga Basin, it adds your save's markers and bases, using the MAP page's filters. It also draws an approaching sandstorm's front.

The maps need Microsoft's free **WebP Image Extension**; Dune Pulse tells you if it's missing.

### Known limits

- The overlay's numbers haven't all been compared with the game's own display yet. **Health (unconfirmed)** for vehicles is off by default for that reason.
- **Try the new minimap drawing (prototype)** is an experiment, off by default.
- The overlay may pause for about half a second the first time it appears in a session.
