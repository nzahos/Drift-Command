# Drift Command

[![Scrap Armada gameplay preview](https://github.com/nzahos/Drift-Command/releases/download/v0.8.0-playtest12.10/Patch-Preview.png)](https://github.com/nzahos/Drift-Command/releases/tag/v0.8.0-playtest12.10)

A Windows real-time strategy playtest with 11 factions. Build a base, command an army, or jump into first person and fight alongside your troops.

## Play on Windows x64

**[Download the launcher](https://github.com/nzahos/Drift-Command/releases/latest/download/Drift-Command-Launcher.exe)** · [Release notes and manual downloads](https://github.com/nzahos/Drift-Command/releases)

1. Save `Drift-Command-Launcher.exe` somewhere convenient and open it. The game installs automatically. Select **Play** when it’s ready.
2. Start **Single Player Skirmish**, try the **Unit browser**, or join a friend through **Co-op Skirmish**.
3. Keep opening the same file. It updates the launcher first, restarts if needed, then checks for game updates and shows the patch notes. Game updates are automatic by default. You can play an installed build offline.

Already using **launcher 1.0**? Download the launcher above once and use that copy from now on. Your existing launcher installation and settings carry over. **Launcher 1.2.0** shows a gameplay preview behind the patch notes. Expand the picture for a closer look. Press **Esc** to return.

No Git, GitHub account, Unity editor or separate .NET installation is needed. The first install needs internet access. Keep about 1 GB free for installing and updating. A graphics device with Direct3D 11 support is required.

The launcher verifies the publisher signature on both update lists, checks the new launcher file and verifies the game archive and its contents. The Windows executables do not have an Authenticode certificate. Download the launcher from this repository. If you prefer a manual install, extract the full Windows ZIP before starting `Drift Command.exe`.

## Play with friends

**Use the same build on every PC.** Sign in to the Steam desktop client. The host creates a fresh lobby and selects **Invite friends** or **Copy ID**. Guests can accept the invite or paste the complete lobby number. Pick matching teams for co-op or opposing teams for a versus game.

This is a development playtest using Steam's Spacewar App ID 480. Spacewar may appear as the game name. Testing tools are available to all players through **F8**, so play with people you trust. Solo and local network play do not need Steam.

## [Playtest 12.10 · Scrap Armada](https://github.com/nzahos/Drift-Command/releases/tag/v0.8.0-playtest12.10)

Take the rebuilt **Syndicate** into a skirmish. Close in with Boarder shotguns, pull targets together with Splicer harpoons and send in the Hullcutters with their saws. Look for the Prize Ship’s salvage jaws and lift engines in the **Unit browser**.

1. **Collect scrap.** Place an Air Still near ore. It collects loose scrap within 18 m and earns extra ore from nearby allied deliveries. Send Salvagers within 8 m of wrecks before a rival gets there.
2. **Open the Black market.** Select a unit or building and click **Scrap** or press **Ctrl + J**. Press **1** for Boilerplate armor, **2** for Redline speed and faster fire, or **3** for a boarding pod near your selection. **Esc** closes the market. The battle keeps running.
3. **Upgrade the Freeport.** At tier 2, **Q** drops a Pit Stop with repair drones. At tier 3, **E** launches Skyjack to steal ore and **V** calls Keelhaul. Aim the twin anchors along an enemy column and watch for timed charges.

Listen for 27 new sound effects and two original Syndicate tracks, *Boneyard Shuffle* and *Keelhaul*. Update every PC to **12.10** before joining a lobby.

## First orders

- Press **F4** to find a builder. Use **B** for infantry production and **R** for supply. Once both are ready, press **U** at your base to unlock armor. Finish an armor factory and research station before upgrading to tier 3.
- **Ctrl + G** sends idle workers to ore within 24 m of a base. A vein takes up to three miners. Right-click a crystal with your main base selected to send new workers there.
- Hold left click and drag to turn most buildings. Press **T then M** with a worker to draw Behemoth walls. Use **R** to flip a wall while placing it.
- Right-click an ally to follow. Press **F** to take first-person control and **F7** to issue orders on the map. Hold **R** for base powers.

## Try the live sandbox

![Unit browser with a live practice fight](art/sandbox.png)

Choose **Unit browser** from the title screen. Press **Ctrl + F** or **/** to search across factions. Select any of 323 units and structures, or Shift-click to add one to the existing fight. Armed dummies return fire. Try a tier 3 command base for super abilities.

| Control | Action |
| --- | --- |
| Left-click, then right-click | Select and give orders |
| F | Take or leave direct control on a supported unit |
| Hold R | Aim a base power |
| F6 | Toggle sandbox god mode, enabled by default |
| Insert / Shift + Insert | Add one / five practice targets |
| End | Restart the test |
| Page Up / Page Down | Cycle through the roster |

Open **Shadow test** with a mobile unit to watch its last 15 seconds before conversion. Move into daylight to shed exposure, or watch the new guardian's patrol. A ring of black thorns spins over a fully converted soldier or vehicle. Pan to stop following it.

In **F8** sandbox settings, turn on **Hollow skin** for the selected unit to preview the look without changing its team or abilities. Turn it off in the same menu. You can preview the Dragon King on foot after he finishes mourning. He leaves no body for a Reclaimer in a match.

As **The Hollow**, train a **Reclaimer** at the Charnel. Press **E** and choose a fallen unit. The reclaimed body grows a new skin, pulsing yellow sacs and tendrils along its moving parts. Press **F** to see the change from inside the unit.

Zoom in on the **Blightbearer** to see the pits in its skin and fine growth lines on the horn. At the **Graft Works**, pale ribs stand out against bands of muscle. Open a **Maw Gate** to watch the jaws part. Growths on infected gates stay by the posts, and growths on vehicles leave antenna tips and muzzles clear.

## Feedback and support

[Report a playtest problem](https://github.com/nzahos/Drift-Command/issues) with the build number, mode, faction and steps to reproduce it. Please remove lobby numbers, account details and private messages from screenshots. For a multiplayer issue, include whether you were hosting or joining.

The game folder contains the full controls in `PLAY.txt`, build history in `WHATS-NEW.txt`, the sound credits and the third-party package notices.
