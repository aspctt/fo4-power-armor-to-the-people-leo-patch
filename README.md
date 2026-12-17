# <p align=center style="text-align: center;"> Power Armor to the People - LEO Patch </p>

<p align="center" style="text-align: center;">
	<img alt="Version" src="https://img.shields.io/badge/Version-1.3.0-orange">
	<img alt="Available for" src="https://img.shields.io/badge/Available_for-Old--Gen_|_Next--Gen_|_Anniversary-blue">
	<img alt="License" src="https://img.shields.io/badge/License-Custom-red">
</p>

<p align="center" style="text-align: center;">
	<a href="https://www.nexusmods.com/fallout4/mods/91485"><img src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/compact-minimal/available/nexusmods_vector.svg" alt="Available on Nexus Mods"></a>
	<a href="https://github.com/aspctt/fo4-power-armor-to-the-people-leo-patch"><img src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/compact-minimal/available/github_vector.svg" alt="Available on GitHub"></a>
</p>

## Description

Power Armor to the People - LEO Patch makes the legendary effects from Power Armor to the People work with Legendary Effect Overhaul (LEO). LEO lets you take a legendary effect off one piece of armor and put it on another, and hands the effect back as a loose mod when you take it off. Power Armor to the People's legendaries have no loose mods, so taking one off with LEO deleted it for good. The patch gives each of them a loose mod and a recipe, and tags them `[PAttP]` so you can tell them apart from LEO's own.

This is the final update. Power Armor to the People's author, skiesbleed, has quit modding, so there is nothing new for the patch to follow. If they return and update Power Armor to the People, the patch will get updates again.

## Features

* **A loose mod for every Power Armor to the People legendary**, 53 records in all, so taking one off with LEO puts it in your inventory.
* **A recipe for each of them**, at 6 Legendary Microchips each with Armorer rank 3 and Legendary Specialist 3, the same as LEO's top tier. LEO's recipe settings switch them on and off along with its own. Hardening comes as one record per armor piece, and each shows only on matching pieces. Both arms share one list, as do both legs, so pick the side by name.
* **Power armor only**: they go on power armor and nothing else, as in Power Armor to the People itself.
* **LEO's slots and names**: each legendary gets the attach slots LEO gives its own, for scrapping and for extra legendary effects, and drops the unscrappable keyword as LEO's do. Names read `L1: Efficient [PAttP]`, and editor IDs follow LEO's scheme.
* **Low Weight and Almost Unbreakable**: both mods edit these two vanilla legendaries. The patch keeps LEO's versions, loose mods and recipes included, and adds the keyword Power Armor to the People looks for.
* **An optional Far Harbor patch**. LEO and Power Armor to the People both edit the six Far Harbor legendaries, and whichever loads last throws away the other's changes. The Far Harbor patch carries both.
* **Light plugins**: both are flagged as ESL, so neither takes a load order slot.

## Requirements

* Fallout 4 on old-gen (1.10.163), Next-Gen or Anniversary.
* [Legendary Effect Overhaul (LEO) - Crafting - Drops - Modifications - And More](https://www.nexusmods.com/fallout4/mods/66900)
* [Power Armor to the People (Power Armored Enemies - Legendary Power Armor)](https://www.nexusmods.com/fallout4/mods/50819)
* For the Far Harbor patch, Far Harbor and the Far Harbor plugin from Power Armor to the People's installer.

## Installation

Install the main file from [Nexus Mods](https://www.nexusmods.com/fallout4/mods/91485?tab=files) with a mod manager, and the Far Harbor file as well if you play with Far Harbor. Load the patches after LEO and Power Armor to the People:

```
Dank_LEO.esp
Power Armor to the People.esp
Power Armor to the People - Far Harbor.esp
Power Armor to the People - LEO Patch.esp
Power Armor to the People - LEO Patch - FH.esp
```

The Far Harbor patch has `Power Armor to the People - Far Harbor.esp` as a master, so mod managers sort it after that plugin.

## Working From Source

The `Mod` folder holds the two plugins, laid out like the game's `Data` folder. Copy them into `Data`, or link the folder into Mod Organizer 2 as a mod, to play the current state. A release zips each plugin on its own, as `Power Armor to the People - LEO Patch.zip` and `Power Armor to the People - LEO Patch - FH.zip`. There are no loose files, so there is no BA2 archive.

`Mod` is 1.3.0 plus the changes under Unreleased in the [changelog](./CHANGELOG.md), which lists every release since 1.0.0.

## Licensing

The plugins and the rest of my work here are under a custom license with the same permissions as LEO, which LEO's author asks of mods that use parts of it. The [Nexus page](https://www.nexusmods.com/fallout4/mods/91485) has the same terms. See [LICENSE](./LICENSE).

* You are free to:
	- Use : download the mod and play it in your own game.
	- Modify : release fixes and improvements to it.
	- Reuse : use its assets in your own work.
	- Convert : make it work on other games.
* Under the following terms:
	- Credit : name me as the original creator when you modify it, reuse its assets or convert it.
	- No uploads : do not upload it, or any part of it, to sites other than Nexus Mods.
	- Ask first : get my permission before making a fork or parallel version, modifying it with generative AI, or earning Donation Points for a mod that uses its assets.
	- No sales : do not use its assets in mods that are sold.

The records the plugins override come from Fallout 4, Far Harbor, Power Armor to the People and LEO, and they stay under their authors' own terms. Power Armor to the People, for one, does not allow its files to be converted to other games. See [NOTICE](./NOTICE).

## Credits

### Core Team

* aspctt: plugins, project lead

### Dependencies and tools

* skiesbleed: [Power Armor to the People (Power Armored Enemies - Legendary Power Armor)](https://www.nexusmods.com/fallout4/mods/50819), and the advice on keeping its legendaries on power armor
* DankRafft: [Legendary Effect Overhaul (LEO) - Crafting - Drops - Modifications - And More](https://www.nexusmods.com/fallout4/mods/66900)

### Acknowledgements

* millyrainbow: [Power Armor to the People LEO patch](https://www.nexusmods.com/fallout4/mods/85414), the first patch for these two mods. This one was made from scratch.
* Bethesda Game Studios: for Fallout 4 and the Creation Kit.
