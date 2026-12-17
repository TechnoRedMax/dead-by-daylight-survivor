# Dead by Daylight Survivor for Archipelago

Unofficial community playtest for the Dead by Daylight survivor randomizer. The Windows Quest Manager tracks match results manually, submits checks, and shows your Archipelago unlocks.

## Join a playtest

1. Download **DBDQuestManager-Windows-x64.zip** from [Releases](https://github.com/TechnoRedMax/dead-by-daylight-survivor/releases), extract it, and run **DBDQuestManager.exe**. Python is bundled. This Windows build is unsigned.
2. In **Archipelago**, enter the host’s room address and port, your exact slot name, and the room password if required. Click **Connect**. The companion handles the connection directly.
3. Review **Quests & Progress** and **Progression & Loadout**. Click **Start match** before a trial, record progress manually, select the outcome, and click **End match**. Use **Items / checks** to check what arrived or was submitted.

The companion communicates with Archipelago and stores local progress in \%APPDATA%\DBDQuestManager. It does not read or modify the game process or game files.

## Host a new multiworld

1. Download **dead_by_daylight_survivor.apworld** and **DBD.Survivor.yaml** from the [10.3.2 Alpha release](https://github.com/TechnoRedMax/dead-by-daylight-survivor/releases/tag/v10.3.2-alpha). Install the APWorld in the generator’s `custom_worlds` folder. Move any older DBD APWorld out of that folder and restart Launcher.
2. Edit the YAML slot name or export a new YAML in **Options Creator**. Select **Dead by Daylight Survivor**. Generate a fresh multiworld with the host's other player YAMLs and share the room details.

## Goals and options

- **Final Trial** requires Final Trial Access, the configured slot-check percentage before the trial, then an escape with at least three iridescent emblems.
- **Grade Rush** requires Iridescent I and an escape with at least three iridescent emblems at that grade.
- **Survivor Adepts** requires the configured share of enabled survivor builds. Each build requires its three perks, an empty fourth slot, and an escape.
- **Archipelago** contains DeathLink, the overlay, and Quest Progression settings. **Progression & Loadout** shows unlocks and the Bloodweb Shop when enabled. **Mobile Controller** is optional on a trusted local network.

## Report a bug

Use [GitHub Issues](https://github.com/TechnoRedMax/dead-by-daylight-survivor/issues). Include the release version, your Windows version, selected goal, steps to reproduce, and what you expected versus what happened. Remove room passwords and private mobile-controller links before posting.

The release includes the Python and APWorld source. Dead by Daylight and its artwork belong to the respective rights holders. This project is unaffiliated with Behaviour Interactive.
