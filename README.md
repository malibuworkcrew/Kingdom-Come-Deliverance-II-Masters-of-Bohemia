# Masters of Bohemia

**Kingdom Come Deliverance II** · v1.0.0-beta.1 · 1.4 • English

[**Download this release**](../../releases/tag/v1.0.0-beta.1) · [Latest downloads](../../releases) · [Change history](CHANGELOG.md) · [Report an issue](../../issues/new/choose)

**Experimental prerelease**

Unlock 200 selectable perks across 20 progression trees, every two levels from 32 through 50, with icons, effects and lore.

## First steps in the game

Open Strength and look for Porter’s Shoulders at level 32. It grants 15 pounds of capacity. The guide lists all 200 options. Save perk points in advance.

Open the included guides locally after extracting the ZIP. [Perk Guide](assets/Perk-Guide.html)

## Before installing

- **Target build** — 1.4 • English
- **Requirements** — [Skillcap50 v3](https://www.nexusmods.com/kingdomcomedeliverance2/mods/3578) must be installed separately. The installer checks its manifest. Setup uses [Python 3.10 or newer](https://www.python.org/downloads/). No Python packages are needed.
- **Saves** — Use a copy of an existing save. Keep learned perks enabled for its lifetime. Make a separate manual save before changing mods.
- **Multiplayer** — Single-player game.
- **Conflicts** — If using mod_order.txt, put mastersofbohemia after skill. Other cap or perk overhauls may interfere. Automatic checks cannot detect every gameplay conflict.

## Windows

1. Close the game. Under Releases → Assets download **Masters-of-Bohemia-v1.0.0-beta.1.zip** and choose Extract All. Keep the entire extracted folder together outside the game.
2. Double-click `Install.cmd`. If Python is missing, the launcher can offer a per-user installation through Windows Package Manager.
3. Check that setup reports success. If asked to choose an installation, select the game folder containing `Bin/Win64MasterMasterSteamPGO/KingdomCome.exe`. Drag that folder onto the installer to specify it directly.

To check the download in PowerShell use `Get-FileHash ".\Masters-of-Bohemia-v1.0.0-beta.1.zip" -Algorithm SHA256`. Compare the full digest with the accompanying .sha256 file.

### Linux and macOS

Linux via Proton is experimental. Use the Windows game build and supply the game directory from Steam → Manage → Browse local files. This distribution does not target native Linux or macOS.

From the extracted folder run `sh ./Install.sh "/full/path/to/target"`. Remove with `sh ./Uninstall.sh "/full/path/to/target"` or add `--purge-config` to delete personal settings. Use Python 3.10 or later and close the game first.

## Customize

Edit `config/settings.json` before the first installation. On subsequent runs the saved copy at `~/.game-mod-settings/masters/settings.json` takes priority. The tilde means your user folder. Edit that file while the game is closed and run setup again. To apply a new configuration explicitly, run `.\Install.cmd --config ".\config\settings.json"` from PowerShell. Use JSON values and double quotes for text. Invalid values cancel setup. Switch a feature off with `false` where offered. Guides show default values.

| Setting | Default | Allowed | Effect |
|---|---|---|---|
| `m` | `true` | true, false | Enable the Main Level tree. |
| `a0` | `true` | true, false | Enable the Strength tree. |
| `a1` | `true` | true, false | Enable the Agility tree. |
| `a2` | `true` | true, false | Enable the Vitality tree. |
| `a3` | `true` | true, false | Enable the Speech tree. |
| `s6` | `true` | true, false | Enable the Alchemy tree. |
| `s8` | `true` | true, false | Enable the Craftsmanship tree. |
| `s13` | `true` | true, false | Enable the Drinking tree. |
| `s1` | `true` | true, false | Enable the Horsemanship tree. |
| `s34` | `true` | true, false | Enable the Houndmaster tree. |
| `s26` | `true` | true, false | Enable the Scholarship tree. |
| `s0` | `true` | true, false | Enable the Stealth tree. |
| `s14` | `true` | true, false | Enable the Survival tree. |
| `s4` | `true` | true, false | Enable the Thievery tree. |
| `s2` | `true` | true, false | Enable the Warfare tree. |
| `s16` | `true` | true, false | Enable the Swordsmanship tree. |
| `s17` | `true` | true, false | Enable the Heavy Weapons tree. |
| `s23` | `true` | true, false | Enable the Polearms tree. |
| `s24` | `true` | true, false | Enable the Unarmed tree. |
| `s19` | `true` | true, false | Enable the Marksmanship tree. |
| `lastLevel` | `50` | 32–50 (integer) | Highest included unlock level. Odd values round down to an even level. Keep one tree enabled. |

## Upgrade or remove

Extract a new release to a fresh folder. Close the game and run the new installer. Backups of replaced versions go in `.mod-backups` under the selected folder. Removal moves the verified mod there. Existing untracked copies and edited files block replacement. If migrating from a personal build with no receipt, move that mod outside the game first and transfer settings manually. Keep unknown files and other mods intact.

Close the game and double-click `Uninstall.cmd` or run `.\Uninstall.cmd`. To remove personal settings too, run `.\Uninstall.cmd --purge-config`. Any separate loaders, backups and saved progress stay in place. Use a pre-mod save for rollback.

## Known issues and testing

No extra points are granted. The cap mod sets a maximum of 22 points. Stock icons may repeat.

Offline checks include source and configuration validation, ZIP verification, and installation and removal in an isolated Windows test folder. No live game or multiplayer test was performed for this repack.

**Next test** — Verify level gates, actual effects and persistence after reloading.

## Troubleshooting

- If setup cannot find the game, run it once and close it. Select the game folder containing `Bin/Win64MasterMasterSteamPGO/KingdomCome.exe`.
- If verification fails, extract a fresh matching release. Check for duplicates, competing mods and a changed game build.
- If the feature is missing, check that the game loaded the mod and its dependencies. Use a temporary save to isolate conflicts.
- [Submit a bug report](../../issues/new/choose) with version, load order, expected behavior and steps to reproduce. Redact personal paths and account details.

## Credits and source

Created with AI assistance. Original code is MIT licensed. The code license excludes artwork, audio, game content, trademarks and third-party tools. Included original media is supplied for use with this mod. Assets referenced by game ID come from the player’s installation. Skillcap50 is by Zyrianpollex and remains a separate download. [Game community](https://steamcommunity.com/app/1771300/discussions/) · [License](LICENSE)

From a source checkout run `python -B -m unittest discover -s tests` and `python scripts/pack.py v1.0.0-beta.1`. The ZIP and checksum appear in `dist`. Install from the player ZIP for generated content. See [maintenance notes](MAINTAINING.md).
