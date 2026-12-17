# Dead by Daylight Survivor for Archipelago

<p align="center"><img src="assets/ui/app.png" width="128" height="128" alt="Dead by Daylight Survivor logo"></p>

Unofficial community playtest (10.3.2 Alpha) for **Dead by Daylight** survivors. The Windows Quest Manager tracks match results manually, submits checks to Archipelago, and shows the perks, item tiers and equipment slots your slot has unlocked.

## Join a playtest

1. Download **DBDQuestManager-Windows-x64.zip** from [Releases](https://github.com/TechnoRedMax/dead-by-daylight-survivor/releases) and extract it. Run **DBDQuestManager.exe**. The build includes Python and its dependencies. The executable is unsigned.
2. Ask your host for the Archipelago server address and port, your exact slot name, and the room password if one is set. In **Archipelago**, enter those details and click **Connect**. Use **Items / checks** to confirm your slot and unlocks.
3. Review your active quests under **Quests & Progress** and your allowed equipment under **Progression & Loadout**. Click **Start match** before entering a trial. Track the relevant counters and manual objectives during or after the game, then select the result and click **End match**.
4. Check that completed objectives appear in Archipelago. Unlocks received from the server appear in the client's loadout view. Equip them manually in DBD according to your group's playtest rules.

The companion communicates with Archipelago and saves progress locally under `%APPDATA%\DBDQuestManager`. It does not read or modify the game process or game files. The Quest Manager is the recommended client for playtesting. This APWorld is built on Archipelago Manual, so you can also use **Manual Client** to submit checks yourself. If you use Manual Client, track match results, loadout restrictions, and goal requirements yourself.

## Host a new multiworld

1. Download **dead_by_daylight_survivor.apworld** and **DBD Survivor.yaml** from the same release. Install the APWorld in Archipelago's `custom_worlds` folder, or open it with Archipelago Launcher. If you have an older DBD APWorld installed, move it out of that folder before restarting Launcher.
2. Create or edit one YAML for each DBD player. Set the player name to the exact slot name they will use to connect. The game identifier is **Dead by Daylight Survivor**.
3. Generate a fresh multiworld with the DBD YAMLs and the other players' YAMLs. Install the APWorld on the Archipelago installation that generates the seed. Share the server address, port, slot names, and room password if one is set.

### Create a YAML in Options Creator

After installing the APWorld, open **Archipelago Launcher → Options Creator** and select **Dead by Daylight Survivor**. Set your slot name, choose a goal, configure the options below, and export your YAML. Give the YAML to your host before they generate the seed. You can also edit the supplied **DBD Survivor.yaml** directly.

## Goals and options

### Goal

| Goal | How to finish |
| --- | --- |
| Final Trial | **Final Trial Access** is placed in the randomized item pool. A check anywhere in the multiworld can send it to your slot. Once you have received it and completed the configured share of your own checks, start a trial and escape with at least three iridescent emblems. |
| Grade Rush | Reach **Iridescent I** and escape a trial ending at that grade with at least three iridescent emblems. |
| Survivor Adepts | Complete the configured share of enabled survivor builds. For each build, equip the survivor's three unique perks, leave the fourth perk slot empty, and escape. You can choose which enabled builds to complete. |

### Seed options

| Option | What it controls |
| --- | --- |
| Bloodweb Shop Price | The amount of Bloodpoints you must spend in DBD to fund one purchase. Earn and spend Bloodpoints in the game as usual, then manually record the amount spent in Quest Manager. For example, with the default price of **1,000,000**, recording that amount funds one purchase. |
| Minimum Check Percentage for Final Trial | The share of your slot's enabled checks you must complete before starting Final Trial. The default is **50%**. Set it to **0%** to remove the check requirement. You still need **Final Trial Access**. |
| Survivor Adepts Percentage | The share of enabled survivor builds required for the **Survivor Adepts** goal. The default is **100%**. At **80%** with 40 enabled builds, you can complete any 32. The required count rounds up. |
| DeathLink | Sets whether DeathLink starts enabled for the slot. You can also toggle it in Quest Manager under **Archipelago**. |
| Survivor Builds | Adds checks for escaping with each enabled survivor's three-perk build. Keep this enabled when choosing **Survivor Adepts**. |
| Bloodweb Shop | Enables shop checks. Find the shop in Quest Manager under **Progression & Loadout → Bloodweb Shop**. Each purchase completes one Archipelago check, and there are up to **20 purchases** per slot. |
| Dynamic Item and Check Balance | Adds bonus checks for finishing matches if the seed would otherwise have more items than checks. This gives the generator enough locations to place the item pool. |
| Survivor Perks [survivor name] | Each survivor has a separate toggle. It controls whether their three unique perks enter the item pool and, when **Survivor Builds** is enabled, whether their build check is included. Only enabled builds count toward the **Survivor Adepts** goal. |

### Quest Manager settings

Under **Archipelago**, you can configure DeathLink, the overlay, and **Quest Progression**. **Auto-refill after match** replaces finished quests after a match. **Fixed 3 until all complete** keeps the current set until you finish all three. **Mobile Controller** is optional for manual match input on a trusted local network. Keep its private link within that network.

## Playtest feedback

Please report issues in [GitHub Issues](https://github.com/TechnoRedMax/dead-by-daylight-survivor/issues). Include the release version, your Windows version, selected goal, steps to reproduce, and what you expected versus what happened. Screenshots of the affected screen help. Remove room passwords and private mobile-controller links before posting.

Suggested multiplayer checks include sent and received items, reconnecting to the same seed, perk and slot unlocks, shop purchases, and whether goal completion and release reach the room.

## Source and build

The Python client is in the repository root. APWorld source is in `apworld/dead_by_daylight_survivor`. On Windows, run:

```powershell
python -m pip install -r requirements.txt pyinstaller==6.16.0
python -m PyInstaller --noconfirm --onefile --windowed --name DBDQuestManager --icon assets/ui/app.ico --add-data 'assets;assets' --add-data 'mobile_ui.html;.' quest_manager.py
```

This produces `dist/DBDQuestManager.exe`. To run directly from source, install the runtime dependencies and run `python quest_manager.py`.

Dead by Daylight and its game artwork belong to their respective rights holders. This community project is unaffiliated with Behaviour Interactive. Roboto's license is bundled alongside the font files.
