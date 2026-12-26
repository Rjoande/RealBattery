RealBattery Recharged v3.4.7
=============================

A complete overhaul of the stock electric system in Kerbal Space Program,
originally designed by Blackliner. Batteries store energy (StoredCharge) and
supply power (ElectricCharge) up to their rated capacity, with realistic
discharge/recharge, chemistry-specific behavior, thermal effects, wear, and
tech-tree progression.

Full documentation, screenshots, and the changelog:
https://github.com/Rjoande/RealBattery

REQUIRED DEPENDENCIES
----------------------
- Module Manager
- B9PartSwitch
- Community Resource Pack

SUGGESTED / RECOMMENDED
-------------------------
- SystemHeat
- Community Tech Tree
- System Monitor (Dynamic Battery Storage)
- DangIt! Continued
- Bon Voyage
- Conformal Decals
- LoadingTipsPlus (shows RealBattery's loading-screen tips; not bundled,
  installed automatically by CKAN)
- HarmonyKSP (only needed for the optional Bon Voyage fallback bridge)
- MFD Extended (https://github.com/Rjoande/MFD-Extension) - adds an in-IVA
  battery management display (BMS bay: EPS Summary, Battery Management, and
  Fleet Overview screens); RealBattery works identically without it.

INSTALLATION
-------------
1. Remove any previous RealBattery install.
2. Make sure this GameData/RealBattery folder is merged into your own
   GameData folder (do not nest it one level too deep).
3. Ensure the required dependencies above are installed.
4. (Optional) Install any of the Extras from the release package as desired.

Starting a new save is recommended to enjoy the full tech progression.
Installing mid-career is possible, but may affect in-flight vessels' power
balance.

SUPPORT
--------
Bug reports, feature requests, and translations are welcome on GitHub:
https://github.com/Rjoande/RealBattery/issues

SENDING LOGS AND SCREENSHOTS
-----------------------------
If a bug is hard to describe, files help more than words. Zip them and
upload the archive here (no account needed):
https://www.dropbox.com/request/3yix5g4b6kxagxwebn10

Name the zip RealBattery_<issue number or forum nick>.zip (for example
RealBattery_issue12.zip or RealBattery_forum-Jebediah.zip) and mention it
in your issue or forum post.

Useful files, in order of importance:
- KSP.log, in the KSP folder;
- Player.log:
    Windows: %USERPROFILE%\AppData\LocalLow\Squad\Kerbal Space Program\Player.log
    Linux:   ~/.config/unity3d/Squad/Kerbal Space Program/Player.log
    macOS:   ~/Library/Logs/Unity/Player.log
- GameData/ModuleManager.ConfigCache, when the problem involves parts,
  chemistries or patches;
- the save (saves/<name>/persistent.sfs): it holds RealBattery's difficulty
  settings and the state of vessels in the background, so include it for
  anything that happens in flight or while time passes; the .craft file is
  enough for editor-only problems;
- any .cfg you added to tweak RealBattery (for example a REALBATTERY_TUNING
  node or edited chemistries);
- screenshots (F1, saved in Screenshots/), ideally with the battery's part
  menu open.

Please reproduce the problem in a fresh game session first, then quit KSP
before zipping, so the logs are complete. If asked, turn on "Enable runtime
logs" (difficulty settings, RealBattery > Logs & Debug) before reproducing:
it makes the log much more detailed.

Privacy: logs contain the paths of your KSP install, which on Windows
usually include your user name. Edit them out if you prefer; it does not
affect the diagnosis. Dropbox asks for a name and an email before
uploading: a nickname is fine. Files are deleted once the issue is closed.

LICENSE
--------
Original mod by Blackliner, expanded and maintained by Rjoande.
- Code, configs and localization: MIT License - see LICENSE.txt in this
  folder.
- Battery decals: CC BY-SA 4.0 - see assets/decals/LICENSE.txt, and
  LICENSE-decals.txt in RealBatteryExpansion.
- Tech tree icons (models and repainted textures) come from Kerbal Space
  Program and are not covered by these licenses - see assets/NOTICE.txt, and
  NOTICE.txt in RealBatteryExpansion.
