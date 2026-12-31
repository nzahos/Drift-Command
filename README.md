# Drift Command

![The Veilborn Night Oracle and its army on the battlefield](art/veilborn.png)

A Windows real-time strategy playtest with 11 factions. Build a base, command an army, or jump into first person and fight alongside your troops.

## Play on Windows x64

**[Download the launcher](https://github.com/nzahos/Drift-Command/releases/latest/download/Drift-Command-Launcher.exe)** · [Release notes and manual downloads](https://github.com/nzahos/Drift-Command/releases)

1. Save `Drift-Command-Launcher.exe` somewhere convenient and open it. The game installs automatically. Select **Play** when it’s ready.
2. Start **Single Player Skirmish**, try the **Unit browser**, or join a friend through **Co-op Skirmish**.
3. Keep opening the same file. It updates the launcher first, restarts if needed, then checks for game updates and shows the patch notes. Game updates are automatic by default. You can play an installed build offline.

Already using **launcher 1.0**? Download the launcher above once and use that copy from now on. Your existing launcher installation and settings carry over. Version 1.1.0 and later show the launcher version beside Settings.

No Git, GitHub account, Unity editor or separate .NET installation is needed. The first install needs internet access. Keep about 1 GB free for installing and updating. A graphics device with Direct3D 11 support is required.

The launcher verifies the publisher signature on both update lists, checks the new launcher file and verifies the game archive and its contents. The Windows executables do not have an Authenticode certificate. Download the launcher from this repository. If you prefer a manual install, extract the full Windows ZIP before starting `Drift Command.exe`.

## Play with friends

**Use the same build on every PC.** Sign in to the Steam desktop client. The host creates a fresh lobby and selects **Invite friends** or **Copy ID**. Guests can accept the invite or paste the complete lobby number. Pick matching teams for co-op or opposing teams for a versus game.

This is a development playtest using Steam's Spacewar App ID 480. Spacewar may appear as the game name. Testing tools are available to all players through **F8**, so play with people you trust. Solo and local network play do not need Steam.

## Playtest 12.9 · Kingfall

![The Ashen King holds Kingspike above the saddle as Gravewing faces a line of tanks.](art/kingfall-12-9.jpg)

Select a tier 3 **Black Keep** and press **G**, or hold **R** and choose **Kingfall**. Spend 2,600 ore and the charge shared with **King’s Road**. Clear interceptors first. Mark a landing site beyond an enemy column and drag in the direction of flight.

1. **Watch the spear.** Kingspike hits at 2.1 seconds and plows a furrow until 5.9 seconds. The path stretches 80, 120 or 160 m by strike grade.
2. **Wait for the roar.** Gravewing lands beside the spear at 7.4 seconds. The Ashen King pulls it free from the saddle and Gravewing roars. At 12.4 seconds, give orders or press **F** to ride. Hold left for fire and press **Q** for Tail Sweep. Only the summoner hears *The Last Standard*.
3. **Fight on foot.** When Gravewing falls, the King gets a fresh health bar. During his protected 21.7-second vigil, he drives Kingspike blade-first into the ground, walks to the dragon and kneels before retrieving it. Each heavy step dents the ground. Chain three swings for a slam. The King’s split crimson cloak catches the wind and trails his turns. He carries Kingspike with the crescent facing forward.
4. **Aim for a safe recovery.** On foot, **Q** starts a 3-second javelin windup. Kingspike flies for 1.6 seconds and slides for 2.3 seconds. The King walks to retrieve it before taking new orders.

**Watch the King’s corruption meter.** Hostile shadow can turn him while mounted or on foot. He still resists crowd control. Exposure carries over in seconds when the dragon dies. The King finishes his protected farewell before he can turn. If you hear whispers and a double pulse, retreat to clear ground. Exposure drains twice as fast there.

| Kingfall tier | Mounted | On foot |
| --- | ---: | ---: |
| I | 5:22 | 5:06 |
| II | 5:56 | 5:32 |
| III | 6:00 | 5:58 |

These are full exposure times at normal maximum health. Wounds do not shorten them. Dismounting changes the threshold, so the meter can jump.

All 11 armies can build **Behemoth Gates** with **T then P**. Heavy gates and walls keep their height through upgrades and can defend both faces. Black Banner Longbows and Arbalists get five times their usual range on parapets.

The Veilborn **Sun Eater** starts at 270 ore and 1,170 HP. Each upgrade expands both shadow and eclipse radii by 33%. Veilborn units and range dummies are immune to corruption.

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

Open **Shadow test** with a mobile unit to watch its last 15 seconds before conversion. Move into daylight to shed exposure, or watch the new guardian's patrol. Pan to stop following it.

## Feedback and support

[Report a playtest problem](https://github.com/nzahos/Drift-Command/issues) with the build number, mode, faction and steps to reproduce it. Please remove lobby numbers, account details and private messages from screenshots. For a multiplayer issue, include whether you were hosting or joining.

The game folder contains the full controls in `PLAY.txt`, build history in `WHATS-NEW.txt`, the sound credits and the third-party package notices.
