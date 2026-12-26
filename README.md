![RealBattery Recharged](https://rjoande.github.io/headers/realbattery.jpg)

[![CKAN](https://img.shields.io/badge/CKAN-indexed-3fa34d?labelColor=1b2130)](https://github.com/KSP-CKAN/CKAN-meta/tree/master/RealBattery)
[![Version](https://img.shields.io/github/v/release/Rjoande/RealBattery?include_prereleases&label=version&labelColor=1b2130&color=f2a541)](https://github.com/Rjoande/RealBattery/releases)

**RealBattery Recharged** is a complete overhaul of the stock electric system in Kerbal Space Program, originally designed by Blackliner. 
It brings a more realistic and engaging battery simulation, adding depth to spacecraft design and power management without overcomplicating gameplay.

## Features

*RealBattery Recharged* replaces the simplistic stock EC storage system with a more nuanced model: batteries **store energy** (StoredCharge) and **supply power** (ElectricCharge) up to their rated capacity.  
Discharge and recharge occur dynamically based on system demand, charge level, and efficiency.

Each battery reports its energy/power density, charge/discharge efficiency, current state (Idle / Charging / Discharging), and more.  
The new system rewards thoughtful planning, buffering for peak loads, and progressive tech improvements.

### This mod includes:
- A dynamic battery module applied to all parts containing ElectricCharge
- Realistic simulation of power (kW) and energy (kWh), based on internal capacity and output limits
- Discharge and recharge mechanics with efficiency losses and power buffering
- A range of battery chemistries inspired by real-world technologies
- Tech-tree progression with unlockable battery upgrades per part
- Seamless integration with B9PartSwitch and localization support
- Optional language files to rename ElectricCharge and StoredCharge

> See also the [Changelog](https://github.com/Rjoande/RealBattery/blob/master/CHANGELOG.md) for a list of newly-released features, and the [Roadmap](https://github.com/Rjoande/RealBattery/blob/master/ROADMAP.md) for what is planned next.

### Extras
Optional patches are included in the release to enhance immersion and realism. Extra patches are modular and can be removed or disabled if undesired:

- **Alternator Fix**: disables alternators on most rocket engines (for realism), but enables them on multi-mode engines like the *RAPIER*.
- **EC-to-current** and **EC-to-kW** localization packs: rename *Electric Charge* to *Electric Current*, or alternatively to *kW/kWh* (replacing EC/SC with power units). **Only install one at a time!** See the [wiki](https://github.com/Rjoande/RealBattery/wiki/Understanding-EC-and-SC-Units) for details.
- **Electric-pump-fed Engines**: the *Goldfish* and *Angora* engines from [Near Future Launch Vehicles](https://github.com/post-kerbin-mining-corporation/NearFutureLaunchVehicles/releases) now require electric charge to operate.
- **Fuel Cell Output**: fuel cells internal buffer aligns with actual electrical output.
- **Remove toasted decals**: removes the burnt-looking "toasted" variants from the battery label decals, leaving only the clean ones.

To install an extra, simply place the corresponding patch into your `GameData` folder. See the `Extras/` folder in the release package for details.

## Dependencies

### Required:
- [Module Manager](https://github.com/sarbian/ModuleManager/releases)
- [B9PartSwitch](https://github.com/blowfishpro/B9PartSwitch/releases)
- [Community Resource Pack](https://github.com/UmbraSpaceIndustries/CommunityResourcePack/releases)

### Suggested/Recommended:
- [SystemHeat](https://github.com/post-kerbin-mining-corporation/SystemHeat/releases)
- [Community Tech Tree](https://github.com/post-kerbin-mining-corporation/CommunityTechTree/releases)
- [System Monitor (Dynamic Battery Storage)](https://github.com/post-kerbin-mining-corporation/DynamicBatteryStorage/releases)
- [DangIt! Continued](https://github.com/linuxgurugamer/DangIt/releases)
- [Bon Voyage](https://github.com/jarosm/KSP-BonVoyage) (requires [Harmony](https://github.com/KSPModdingLibs/HarmonyKSP))
- [Kerbalism](https://github.com/Kerbalism/Kerbalism) *(fully supported, see below)*
- [Conformal Decals](https://git.offworldcolonies.nexus/drewcassidy/KSP-Conformal-Decals/releases)
- [LoadingTipsPlus](https://forum.kerbalspaceprogram.com/topic/142840-110x-loadingtipsplus-v198-17th-oct-2020/) (shows RealBattery's loading-screen tips; no longer bundled — installed automatically by CKAN, otherwise install it manually)
- [MFD Extended](https://github.com/Rjoande/MFD-Extension) *(adds an in-IVA battery management screen — see below; RealBattery works identically without it)*

## Installation

**Via [CKAN](https://github.com/KSP-CKAN/CKAN)** (recommended): search for `RealBattery` and install it; dependencies will be installed automatically. The `Extras/` patches are not installed by CKAN; copy them manually from the release zip if you want them.

**Manually:**

1. Remove any previous `RealBattery` install.
2. Download the latest release from the [Releases](https://github.com/Rjoande/RealBattery/releases/latest) page.
3. Extract into your `GameData` folder.
4. Ensure [dependencies](#dependencies) are installed.
5. (Optional) Install the [extras](#extras) as you like.

> Starting a new save is recommended to enjoy the full tech progression. Installing mid-career is possible, but may affect in-flight vessels' power balance.

## External Mod Compatibility

RealBattery Recharged dynamically applies to any part with ElectricCharge, including most modded parts.  
Known compatibility or special support includes:

- Bon Voyage
- Kerbalism
- Airplane Plus
- Planetside Exploration Technologies
- Artemis Construction Kit
- Shuttle Orbiter Construction Kit
- Buran Orbiter Construction Kit
- Bluedog Design Bureau
- Grounded - Modular Vehicles
- HabTech 2
- Knes
- Mk22 Cockpits
- Mk3 Expansion
- Near Future Technologies
- OPT Spaceplane Continued
- reDIRECT
- Restock+
- Starship Expansion Project 
- Stockalike Station Parts Redux
- Tantares
- Tundra Exploration 
- Universal Storage II

> Parts from mods not listed above still benefit from RealBattery's automatic patching system. These will receive a default, generic set of subtypes. A number of third-party modules is also supported for background simulation. This includes *SystemHeat, CryoTanks, Near Future Tech, SpaceDust, SCANsat, Snacks*.

### Bon Voyage compatibility

Bon Voyage's rover autopilot needs to know how much battery capacity a vessel has and drain it as the rover travels. Because RealBattery replaces stock `ElectricCharge` storage with its own `StoredCharge` resource, Bon Voyage can't see that capacity without a small integration. There are two ways this is provided, and you don't need to do anything for either of them:

- **Native support** (preferred): a pull request to [Bon Voyage /L](https://github.com/net-lisias-ksp/BonVoyage) teaches it to read RealBattery's `StoredCharge` directly. If you're running a Bon Voyage build that already includes it, that's what you're using — nothing else is involved.
- **Fallback bridge**: for players on a Bon Voyage build that predates native support, RealBattery ships an optional companion plugin, `RealBatteryBVBridge.dll`, that applies the same integration at runtime via [HarmonyKSP](https://github.com/KSPModdingLibs/HarmonyKSP). It only activates if both Bon Voyage and HarmonyKSP are installed, and automatically detects and steps aside if it finds native support already present — so upgrading Bon Voyage never causes the two to conflict. If HarmonyKSP isn't installed, RealBattery itself is entirely unaffected; only this optional bridge is inactive.

### Kerbalism compatibility

Kerbalism runs its own resource simulation (deferred, vessel-wide, and continuing on unloaded vessels) and warns about any producer that bypasses it on a loaded vessel above 1000x warp. When Kerbalism is installed RealBattery adapts automatically:

- all ElectricCharge the batteries deliver or absorb goes through Kerbalism's resource system, so no *"incoherent behavior"* warning and no forced warp drop; a **RealBattery** entry shows up among the ElectricCharge producers/consumers in Kerbalism's UI;
- batteries on **unloaded vessels** are simulated by Kerbalism through RealBattery's background hook: they keep powering life support, comms and processes while the vessel is away, with wear and self-discharge applied, and no spurious "life support off" while StoredCharge is still available;
- RealBattery's own background estimate, depletion alarms and low-power toast are switched off (Kerbalism's low/empty battery messages take over), and the related difficulty options are greyed out with a note. `RESOURCE_EXTRA` flows are not simulated on unloaded vessels in this configuration.

Everything else (chemistries, charge/discharge thresholds, wear, thermal effects, EVA service, staging, MFD pages) behaves exactly as without Kerbalism. You don't need to change Kerbalism's `EnforceCoherency` setting.

### MFD Extended integration

If [MFD Extended](https://github.com/Rjoande/MFD-Extension) is installed, RealBattery ships its own **BMS** bay on the shared IVA multi-function display — no configuration needed, it's detected automatically. It has three screens, cycled with the BMS button or the NEXT/PREV softkeys (EPS → BATT → FLEET → EPS):

- **EPS Summary** (the entry page): a vessel-wide power dashboard — a bidirectional LOAD gauge (draw or charge vs. the batteries' rated capacity), RESERVE, an EC LEVEL indicator, expected time to depletion (EXP TIME), and battery/fault counts.
- **Battery Management**: the active vessel's overall charge, net power, and time to depletion, plus a per-battery table with chemistry, charge, health, and any fault state (overheating, thermal runaway, disabled, etc.).
- **Fleet Overview**: every RealBattery-equipped vessel in the save at a glance — charge, net rate, and time-to-empty, marked as live data or an estimate depending on whether that vessel is currently loaded — sorted alphabetically with your own ship pinned at the top.

Longer lists scroll with the monitor's UP/DOWN/HOME keys. With [System Monitor (Dynamic Battery Storage)](https://github.com/post-kerbin-mining-corporation/DynamicBatteryStorage/releases) installed, the EPS Summary leaves EC LEVEL to that mod's own ELEC page. Without MFD Extended installed, RealBattery behaves identically in every other respect.

## Contributing

Pull requests, translations, and feedback are welcome!  
Please fork the repository and submit a PR against the `master` branch.  
To report bugs or suggest features, open an issue or post in the [KSP Forum Thread](https://forum.kerbalspaceprogram.com/topic/227955-112x-realbattery-recharged-v3-realistic-battery-simulation/).

## Sending logs and screenshots

If a bug is hard to describe, files help more than words. Zip them and upload
the archive here — no account needed:

**https://www.dropbox.com/request/3yix5g4b6kxagxwebn10**

Name the zip `RealBattery_<issue number or forum nick>.zip` (for example
`RealBattery_issue12.zip` or `RealBattery_forum-Jebediah.zip`) and mention it in your issue or forum post.

Useful files, in order of importance:

- `KSP.log`, in the KSP folder;
- `Player.log`:
  - Windows: `%USERPROFILE%\AppData\LocalLow\Squad\Kerbal Space Program\Player.log`
  - Linux: `~/.config/unity3d/Squad/Kerbal Space Program/Player.log`
  - macOS: `~/Library/Logs/Unity/Player.log`
- `GameData/ModuleManager.ConfigCache`, when the problem involves parts, chemistries or patches;
- the save (`saves/<name>/persistent.sfs`): it holds RealBattery's difficulty settings and the
  state of vessels in the background, so include it for anything that happens in flight or
  while time passes; the `.craft` file is enough for editor-only problems;
- any `.cfg` you added to tweak RealBattery (for example a `REALBATTERY_TUNING` node or edited
  chemistries);
- screenshots (F1, saved in `Screenshots/`), ideally with the battery's part menu open.

Please reproduce the problem in a fresh game session first, then quit KSP
before zipping, so the logs are complete. If asked, turn on **Enable runtime logs**
(difficulty settings, RealBattery → Logs & Debug) before reproducing: it makes the log much
more detailed.

**Privacy.** Logs contain the paths of your KSP install, which on Windows
usually include your user name. Edit them out if you prefer; it does not
affect the diagnosis. Dropbox asks for a name and an email before uploading:
a nickname is fine. Files are deleted once the issue is closed.

## Translations

Localization is supported. If you'd like to help translate RealBattery into your language, check out the `/Localization` folder and submit a pull request.

Current languages:
- English (`en-us`)
- Italian (`it-it`)
- Spanish (`es-es`)
- French (`fr-fr`)
- Simplified Chinese (`zh-cn`) by **Aebestach**
- Russian (`ru`) by **ostrkrs**

## Licensing

Original mod by **Blackliner**, expanded and maintained by **Rjoande**.

| Material | License | Author |
|---|---|---|
| Code, configs, localization | [MIT](LICENSE) | Blackliner, Rjoande and the translators listed above |
| Battery decals, logos | [CC BY-SA 4.0](GameData/RealBattery/assets/decals/LICENSE.txt) | Rjoande |
| Tech tree icons (models and repainted textures) | Not ours to license: they come from Kerbal Space Program, see [NOTICE](GameData/RealBattery/assets/NOTICE.txt) | Textures repainted by Rjoande |

Kerbal Space Program, the Kerbals and all related characters, names, marks and settings belong to their respective owners. They appear here as fan content and are not covered by this license. This project is not affiliated with or endorsed by the owners of Kerbal Space Program.
