# TimeSplitters 2 for Archipelago

An [Archipelago](https://archipelago.gg) world and Dolphin client for TimeSplitters 2 (GameCube,
North American version, game ID `GTSE4F`), created by CaptPurpleHeart.

No game files are included; you need your own copy of the game. The PAL, PlayStation 2 and Xbox
versions are not supported.

## Download and setup

1. Download `timesplitters_2.apworld` from the
   [latest release](https://github.com/captpurpleheart/ts2-archipelago/releases/latest).
2. Double-click it (or copy it into Archipelago's `custom_worlds` folder) and restart the
   Archipelago Launcher.
3. Follow the [setup guide](timesplitters_2/docs/en_Setup.md).

The [game page](timesplitters_2/docs/en_TimeSplitters%202.md) describes every item, check and
option.

## Support

For help, discussion and bug reports, join the TimeSplitters Archipelago Discord:
https://discord.gg/M9cbCqc8sF

## What the randomizer does

* **Items:** the 10 story levels (or Progressive Story Levels), all 45 Arcade League missions and 21
  Challenges, all 126 characters, 9 cheats, the 5 Silly Hats, 16 arcade maps, 16 game modes, 26
  arcade weapons and the three Temporal Uplink cartridges, optional bonus items (Progressive
  Starting Armour, Progressive Behead The Undead Score Multiplier), and Progressive Damage
  Resistances (Bullet, Explosive, Fire, Plasma, Melee), weapon buffs and Trophy point items filling
  the leftover locations.
* **Locations:** Bronze/Silver/Gold/Platinum trophies on every mission, story level completions per
  difficulty, 69 story objectives, the Temporal Uplink cartridges, optional Anaconda, RetroRacer and
  AstroLander checks, optional Charactersanity (a check for killing each of the 70 characters that
  are enemies in Arcade League missions), optional group/league/all-Challenges milestones, and 13-65
  Archipelago Shop locations.
* **Goals:** complete 2401 Space Station (optionally needing a number of story levels and trophies
  first), or a Trophy Hunt: a chosen grade of trophy on every Arcade League mission, every Challenge,
  or all 66.
* **Archipelago Shop:** Options > View Cutscenes becomes a shop ("Options & Shop" > "Archipelago
  Shop") where you buy items with points earned from kills, trophies, story levels and Trophy
  items. Progressive Shop Restocks bring in more items. Items show in their Archipelago item type's
  colour, with their prices on the right and your points in a header.
* **Award screen and announcements:** Archipelago items appear on the after-mission award screen,
  and items sent and received are announced in game.
* **Cheat traps (optional):** Big Heads, Small Heads, Fat Characters and other cheats switched on
  for a while during play.
* **Easier Top Shot:** a 2:00 Platinum time instead of 1:10 (on by default).
* **Weapons Start with Full Reserve Ammo:** every weapon you start with or pick up comes with full
  reserve ammo (on by default).
* **Preferences:** set the game's control preferences (Auto Aim, Inverse Look, Auto Lookahead and
  more) in your YAML; the client applies them once.
* **Death Link:** failing a mission sends a death (in Arcade League, after a chosen number of
  deaths); a death received kills you (in Story, it fails the level).
* **Universal Tracker** is supported when installed (optional).
* **Client:** an Inventory tab shows the shop's points and items, and your resistances, weapon
  buffs, score multipliers and starting armour.

## Building from source

Run `py build_apworld.py` to make `timesplitters_2.apworld` from the `timesplitters_2/` folder.

## License

MIT. See `LICENSE`.
