<!-- export-addons-octowow -->
# Lueur — OctoWoW Forever

Lueur makes ore veins, herbs, quest objects, chests and fishing bobbers glow as you get close, so you can spot and pick them up easily.

Target client: OctoWoW Forever (interface 16001).

## How it works

The addon relies on Blizzard's **soft targeting**: the game selects the interactable object near you, and Lueur draws a light effect on it.

1. It adjusts the soft-target game settings (range, arc, icons, nameplates) while enabled, and `/lueur off` restores yours.
2. The game does not say what a scenery object is, so Lueur deduces its **category** from the cursor the game would show, the object number, your current quest objectives and its name.
3. It draws the chosen effect, the object's name and interaction icon at its nameplate, optionally behind your character.

The game drops the interaction target beyond about **15 yards**, which is the maximum range.

### Categories
`ore`, `herb`, `quest`, `chest`, `bobber`, `other` (off by default). Each can have its own effect, colours, size, brightness, sound and more. Categories are chosen per character.

### Options
- 15 effects: aura, subtle, sigil, brackets, vortex, rift, flame, storm, beam, geyser, beacon, orbit, spirit, ripple, sparkle.
- Hide in combat, in instances, on unusable objects, or on herbs and ore without the profession.
- With both gathering professions, alternate Find Herbs and Find Minerals as you move.
- Ignore objects by name, settings profiles, a key to pick up the highlighted object, minimap button, several languages.

## Commands

`/lueur` opens the settings window.

| Command | Effect |
|---|---|
| `/lueur on`, `off` | Enable or disable (off restores your game settings) |
| `/lueur preview`, `minimap` | Preview the effect / show the minimap button |
| `/lueur effect [category] <name>` | Choose the effect |
| `/lueur color <category> <rrggbb> [<rrggbb>]` | Colours; also `swap`, `default` |
| `/lueur size`, `intensity`, `offset`, `text`, `font` | Appearance |
| `/lueur fade`, `name`, `icon`, `glowonly`, `silhouette` | Display toggles |
| `/lueur range <5-15>`, `arc <0-2>` | Detection |
| `/lueur ore` / `herb` / `quest` / `chest` / `bobber` / `other` | Show or hide a category |
| `/lueur combat`, `instance`, `unavailable`, `profession` | When to hide |
| `/lueur ignore`, `ignore list`, `ignore clear` | Ignored objects |
| `/lueur switch [yards]`, `switch rest` | Tracking alternation |
| `/lueur sound [category] <name>`, `books` | Sound / only readable objects |
| `/lueur profile`, `key`, `language`, `shared` | Profiles, key binding, language |
| `/lueur status`, `objectives`, `debug`, `help` | Information from the author |

## Installation

1. On GitHub, use **Code → Download ZIP** and unzip it.
2. Copy `Lueur` into `_forever_\Interface\AddOns` inside your game folder.
3. Restart the game completely (a `/reload` is not enough for new files).

## Credits

Lueur version 2.2.1.

## Licence

No licence file ships with the addon.

See [CHANGELOG.md](CHANGELOG.md) for the history of this repository.
