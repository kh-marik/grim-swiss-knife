# Grim Swiss Knife

A pack of in-game tools for **Grim Dawn**: loot filter with auto pickup, buff and cooldown tracker, damage meter, resistance overlay, colored item tooltips and teleport points. Everything lives in one settings window opened with **F8**, works on Windows (Steam and GOG) and on the Steam Deck, and does not modify the game's own files.

**[Download the latest release](https://github.com/kh-marik/grim-swiss-knife/releases/latest)** · **[Watch demo](https://kh-marik.github.io/grim-swiss-knife/demo.html)** · [All releases](https://github.com/kh-marik/grim-swiss-knife/releases)

![Grim Swiss Knife in the game](docs/img/overview.jpg)

## Install

Needs the 64-bit game (Steam or GOG). Tested with Grim Dawn **v1.3.1.2 (x64)**.

### Windows

1. Download `GrimSwissKnife-x.y.z.zip` from the [latest release](https://github.com/kh-marik/grim-swiss-knife/releases/latest).
2. Close the game.
3. Unpack the archive into the game folder, so that `x64\dsound.dll` and `x64\plugins\GrimSwissKnife.asi` appear next to the game's `x64\Grim Dawn.exe`.
4. Start the game and press **F8**.

### Steam Deck / Linux (Proton)

1. Unpack the archive into the game folder the same way (usually `~/.local/share/Steam/steamapps/common/Grim Dawn`).
2. In Steam open the game properties and set the launch options:

```
WINEDLLOVERRIDES="dsound=n,b" %command%
```

3. Bind **F8** (and **F6**, **F7** if you use them) to buttons in the controller settings of the game.

### About dsound.dll

`x64\dsound.dll` in the archive is [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) (x64) under another name; it loads `GrimSwissKnife.asi`. You can take the file from its official page instead of the one in the archive.

## Updates

At game start the pack checks this repository for a new release and shows a notice. Nothing is installed by itself: press **Update** in the Mods tab, the files are downloaded, checked against a signature and applied at the next game start. Settings, filters and teleport points are never overwritten. The check can be switched off in the same tab.

- The notice and the settings window (**F8**, Mods tab only) also work in the main menu, so the pack can be updated before loading a character.
- Any of the last releases can be installed from the same tab: pick a version in the list and press **Install**. Going back to an older release works the same way (not older than 1.1.0); after that the notice stays quiet until a newer release appears.

## Settings and removal

- Settings, filters, teleport points and logs are in `x64\plugins\GrimSwissKnife\`.
- To remove the pack delete `x64\dsound.dll`, `x64\plugins\GrimSwissKnife.asi` and the folder `x64\plugins\GrimSwissKnife\`. On the Steam Deck also clear the launch options.

## Modules

Every module can be switched off or hidden in the **Mods** tab. Overlay windows are dragged with the mouse while the settings window is open.

### LootFilter

Named filters made of rules that are checked from top to bottom; the first rule that matches an item decides. A rule shows or hides the item, can recolor its label on the ground, play a sound and mark it for automatic pickup.

- Conditions: item type (the game's own type tree), rarity, level, a stat from a list with a threshold, affix, text, number of resistances, armor compared with the equipped piece, blueprint or lore note already known, set item owned or not, items for your masteries.
- Auto loot: radius, trigger, behavior in combat and delay after combat. Off by default.
- Filters are plain text files and can be exported and shared.

![Filter rules](docs/img/lootfilter-rules.png)

*Rules of a filter.*

<p><img src="docs/img/lootfilter-rule-editor.png" alt="Rule editor" width="48%"> <img src="docs/img/lootfilter-item-types.png" alt="Item type picker" width="48%"></p>

*Rule editor and the item type picker.*

<p><img src="docs/img/lootfilter-autoloot.png" alt="Auto loot settings" width="48%"></p>

*Auto loot.*

### BuffTracker

Four narrow windows: debuffs, buffs, cooldowns and auras, with skill icons from the game, remaining time and a tag of the source (skill, item, devotion, summon, enemy).

<p><img src="docs/img/bufftracker-debuffs.png" alt="Debuffs window" width="24%"> <img src="docs/img/bufftracker-buffs.png" alt="Buffs window" width="24%"> <img src="docs/img/bufftracker-cooldowns.png" alt="Cooldowns window" width="24%"> <img src="docs/img/bufftracker-auras.png" alt="Auras window" width="24%"></p>

*Debuffs, buffs, cooldowns and auras. Rows that just ended stay dimmed for a few seconds.*

- Tooltip with the stat lines of an effect, journal of what was applied and when.
- A list of effects to hide and a list of effects to remind about when they are missing.
- A warning with a sound when the character is under crowd control.
- Per window: direction, row limit, title, name color; scale and opacity for all windows.

![BuffTracker settings](docs/img/bufftracker-settings.png)

*Window settings.*

### DamageMeter

Damage by source with tabs Types, Skills, Pets and Taken: DPS, peak, total, best hit and share. Counts damage over time and retaliation, keeps the last fight on screen, has a compact view. **F7** switches to the next tab of the meter.

![DamageMeter window](docs/img/damagemeter-window.png)

*Skills tab after a fight.*

<p><img src="docs/img/damagemeter-settings.png" alt="DamageMeter settings" width="48%"></p>

*Settings.*

### ResistsTracker

Resistance overlay: current value and cap, overcap, a bar that shows how much overcap is left, sounds when a resistance drops below the cap or gets shredded, and a log of changes.

![ResistsTracker window](docs/img/resiststracker-window.png)

*Value / cap and overcap.*

<p><img src="docs/img/resiststracker-settings.png" alt="ResistsTracker settings" width="48%"></p>

*Settings.*

### Prism

Colors the game text without replacing game files: stat lines by the kind of stat, item names by rarity, the rolled number by how good the roll is (red, yellow, green). Every color can be changed.

![Prism stat colors](docs/img/prism-stats.png)

*Stat colors with a live sample for each kind.*

### Teleport

A list of saved points with search; **F6** opens the window. A new point is named after the current area. Points can be imported from the teleport list of Grim Internals.

![Teleport window](docs/img/teleport-window.png)

*Teleport window.*

<p><img src="docs/img/teleport-settings.png" alt="Teleport settings" width="48%"></p>

*Settings.*

### Settings window

The **Mods** tab: language (English, Russian), font and size, theme, game speed, updates and the list of modules. The **Colors** tab holds the damage type palette shared by the overlays.

![Mods tab](docs/img/host-mods.png)

*Mods tab.*

<p><img src="docs/img/host-colors.png" alt="Colors tab" width="48%"></p>

*Colors tab.*

## Roadmap

Planned features, in the order they are meant to be done. No dates.

1. **Death recap** - What killed you and with what. The game pauses when you respawn, every death is saved to a file.
2. **Illusion transfer** - Illusions stay on when you change equipment.
3. **Hit chance plate** - Your chance to hit and to crit the current target, and its chance against you.
4. **Ground hazard warning** - An alert when the character stands in a damaging pool.
5. **BuffTracker: your effects on bosses** - Effects you put on a boss are tracked like your own buffs. Bosses only.
6. **DamageMeter: damage over time by skill** - Periodic damage is counted for the skill that applied it.
7. **DamageMeter: top attackers** - Who hits you the hardest, in the Taken tab.
8. **Inventory highlight** - Items in the inventory are highlighted by your own conditions.

## Credits

Uses [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader), [MinHook](https://github.com/TsudaKageyu/minhook), [Dear ImGui](https://github.com/ocornut/imgui) and the fonts Fira Code, Inter, JetBrains Mono, IBM Plex Sans and PT Sans. Their license texts are in the `licenses` folder of the archive.

This is an unofficial fan project, not affiliated with Crate Entertainment. Use it at your own risk.
