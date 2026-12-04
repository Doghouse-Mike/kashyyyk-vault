# Kashyyyk Vault

An offline [Obsidian](https://obsidian.md/) vault of
[Wookieepedia](https://starwars.fandom.com), the Star Wars wiki: about 262,000
articles, built with [fandom2obsidian](https://github.com/Doghouse-Mike/fandom2obsidian).

## What's inside

- **`Canon/` and `Legends/`**: in-universe articles, split by continuity and
  sorted by kind: Planets, Characters, Species, Organizations, Battles & Events
  and so on. Ships, vehicles, weapons and equipment get sub-folders such as
  `Vehicles/Starships/Starfighters` and `Equipment/Weapons/Lightsabers`.
  Infobox fields (region, grid square, cost, hyperdrive class, crew...) are
  note properties.
- **`Non-canon/`**, **`Real world/`** (cast, crew, books, comics, games) and
  **`Disambiguation/`**.
- **`Cheatsheets/`**: a quick-reference sheet for 5,351 planets: location,
  world, people and power, trade, and for 1,630 of them a per-era breakdown
  summarised by a local language model. Those summaries are machine-made, so
  check the source article before relying on a detail.
- **`Bases/`**: Obsidian Bases tables for planets, ships, weapons and
  equipment, and species. Open `Planet lookup.base` in the sidebar and it lists
  the planets related to the note you're reading: a species, trade route,
  region or faction.
- **`Categories/`**: one note per wiki category.

## Updating

Run fandom2obsidian against this folder; `fandom2obsidian.profile.json` holds
the layout rules. It fetches only pages changed since the last run (the
download state isn't in this repo, so the first run fetches everything).

## Licence

Text from Wookieepedia, CC BY-SA 3.0. See [LICENSE](LICENSE). Unofficial fan
archive, not affiliated with Lucasfilm, Disney or Fandom.
