# Voice chat

Talk to the players near you on a self-hosted Dune: Awakening server. Dune Pulse sets it up for one play session at a time and puts the game back the way it was when you close it.

> **Only for self-hosted servers.** Voice chat replaces one game file and starts the game without BattlEye. Never join an official server while that file is replaced: a modified game file there risks a ban.

Voice chat is in Dune Pulse's **development builds**, which have no public download yet. It is new, and some of it has had little testing; see [What hasn't been tried much](#what-hasnt-been-tried-much).

## What you need

- The **Steam** version of Dune: Awakening. The Microsoft Store and Game Pass versions don't work.
- A self-hosted server whose owner runs a **voice relay** ([dune-voice-relay](https://github.com/DuneDocker-app/dune-voice-relay)). Without one there is simply no voice. In a future version, [Dune Docker](https://dunedocker.app/) servers will have it built in.
- A confirmed Dune Docker membership ([sign in](GETTING-STARTED.md#sign-in)). The voice client is a members-only download, and voice is off while Dune Pulse is locked or in limited use.
- Other players who use voice chat too, through Dune Pulse or the [GME Voice Shim](https://github.com/DuneDocker-app/gme-voice-shim) by hand.

## Play with voice

1. Close the game.
2. On Dune Pulse's dashboard, press **Play with voice…** in the Voice chat row. You can also open **TOOLS › Multiplayer › Voice chat**. The dashboard row appears if you have used voice chat before or have a character on a custom server.
3. Read the warning and press **Play with voice**. Dune Pulse downloads the voice client if it needs to, replaces one game file and starts the game without BattlEye.
4. Join your server and **hold V** to talk. Voice comes from the other player's character and fades with distance.
5. **Keep Dune Pulse open** while you play.
6. Close the game. Dune Pulse puts the original file back.

Start the game from Dune Pulse each time you want voice. Started from Steam, it is the unchanged game.

## Is it working?

While you play, the Voice chat page shows **This session**:

| It shows | Meaning |
| --- | --- |
| Voice relay: **Connected** | The server's voice works for you |
| You sent: **Audio sent** | Your microphone reached the relay |
| You heard: **Another player** | Someone's voice reached you |
| Original file: **Back when you close the game** | As it should be |

What you sent and heard is updated once a minute. **VOICE** in Dune Pulse's footer is green, amber or red, and its tooltip says why:

| Footer | Meaning |
| --- | --- |
| Green | Voice is on; the tooltip says whether the relay is connected |
| Amber | Something needs you: no relay, a refused connection, a microphone that isn't sent, reconnecting for more than 30 seconds, or the voice client still installed outside a session |
| Red | BattlEye is on with the file replaced (quit the game now), the server's relay isn't the one it was before, or the voice client's own check failed |

## When something is wrong

| You see | What to do |
| --- | --- |
| **No relay found** | The server may not run a voice relay, or a firewall blocks it. Ask its owner |
| **Off on this server** | The owner turned voice off |
| **Needs an update** | Close the game and press Play with voice again to get the newest voice client. If it stays, the newest isn't published yet |
| **Refused** | Change map or log in to the server again. A full relay also refuses |
| **Not trusted** | The server's relay isn't the one it was before. Ask the owner. If they replaced it, close the game, then use Delete voice logs… and tick the box to forget the relays |
| **Microphone not sent** | Check the microphone in Windows' sound settings and in the game, then close the game and play with voice again |
| **Not found** | Choose the game's folder in its Steam library |
| **Needs Steam's Verify** | In Steam: right-click the game, Properties, Installed Files, Verify integrity of game files. Do this before playing on official servers |
| **BattlEye is on** | Quit the game now. Dune Pulse puts the original file back when it closes |
| **Installed** (without a session) | Press **Put the original file back** before you start the game with BattlEye or play on official servers |

The game's folder and the voice log are under **Troubleshooting** on the page. The log's details show server addresses, so they stay hidden until you press **Show details**; look before you share a screenshot.

## If Dune Pulse closes while you play

The game keeps running with the voice client. Dune Pulse puts the original file back the next time it starts, or when you next sign in to Windows. **Until then, don't start the game with BattlEye or play on official servers.**

If you are ever unsure, use Steam's **Verify integrity of game files**. It always restores the original.

## What it changes on your PC

- **While you play with voice:** the game's `gmesdk.dll` is replaced, with the original kept beside it, and two small files are added in the same folder. All of it is undone when the game closes.
- **In `%LOCALAPPDATA%\DunePulse\Voice`:** the downloaded voice client and its signed description.
- **In `%LOCALAPPDATA%\GmeProxy`:** the voice client's own logs and the relays it has connected to. Dune Pulse keeps the newest 10 logs, up to 25 MB in all, and deletes older ones. You can delete them all on the page.
- **Uninstalling Dune Pulse** puts the original file back first, and stops if it can't.

Dune Pulse installs only a voice client whose fingerprint is in a list signed for Dune Pulse, and only over a game file it recognizes. If a game update only re-signs the game's voice file without changing it, Dune Pulse still recognizes it by its contents and its publisher's signature. After a game update that changes it, voice may be unavailable until that update has been checked.

## Privacy

- Your microphone is sent **only while you hold V**, encrypted, to the voice relay of the server you joined. Windows may show the microphone as in use the whole time.
- Dune Pulse itself never handles your voice and uploads nothing. The voice client is a members-only download from Dune Docker's CDN: it carries your Dune Docker sign-in, and no character or server details ([privacy](PRIVACY.md#what-it-downloads)).
- The voice client remembers each relay it meets and refuses one that changed, so another machine can't quietly take its place.

## Turning it off

Don't press Play with voice, and nothing is changed. To hide it from the dashboard, untick **Show voice on the dashboard** in Settings.

## What hasn't been tried much

Voice through Dune Pulse has been tested by one player so far. These are built and checked, but not yet tried for real: two players hearing each other on this version, putting the file back at Windows sign-in, uninstalling Dune Pulse in the middle of a session, and the footer's warnings. Please report anything that looks wrong.

Dune Pulse and the voice client are unofficial community tools, not affiliated with or endorsed by Funcom or BattlEye.
