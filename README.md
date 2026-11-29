# Resource Calculator

**Live:** https://icehades.github.io/resource-calculator/ · [All tools](https://icehades.github.io/)

A lightweight web tool for Warframe players to plan their crafting.
Add the Warframes and weapons you want to build, tick off the parts you already own and enter the resources you have. The page adds everything up and shows where to farm what is still missing.

> **Disclaimer:** This is an unofficial fan project. It is not affiliated with, endorsed, sponsored or approved by Digital Extremes Ltd.
> Warframe and all related names, content and materials are trademarks and/or copyrights of Digital Extremes Ltd.
> No official logos or game assets are used.

## Features

- **Item search**: Warframes, Archwings, primary, secondary and melee weapons, Arch-Guns and Arch-Melee
- **Build queue**: plan several items at once and set a quantity for each
- **Parts checklist**: every part (Blueprint, Chassis, Barrel, …) with its best drop locations and chances
- **Totals**: total credits, missing parts and a resource table with needed, owned and missing amounts
- **Where to farm**: top drop locations for each resource
- **Multilingual**: English by default, German available via the language switch (your choice is remembered)
- **Backup**: export your data as a file and import it on another device or browser

## How it works

The whole site is a single static `index.html`. There is no build step, no backend and no dependencies.

### Data sources

| Data                                           | Source                                                                                     | Endpoint                                                                                         |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| Item list                                      | [WFCD](https://github.com/WFCD)                                                            | `https://api.warframestat.us/warframes/` and `https://api.warframestat.us/weapons/`              |
| Main recipe, parts and drop locations          | [WFCD](https://github.com/WFCD)                                                            | `https://api.warframestat.us/items/<name>/`                                                      |
| Part recipes (Chassis, Neuroptics, Systems, …) | [warframe-public-export-plus](https://github.com/calamity-inc/warframe-public-export-plus) | `https://cdn.jsdelivr.net/gh/calamity-inc/warframe-public-export-plus@senpai/ExportRecipes.json` |
| Region resources per planet                    | [WARFRAME Wiki](https://wiki.warframe.com/w/Region_Resource)                               | built into `index.html` (no request)                                                             |

Only the fields the page needs are requested from warframestat.us, using the API's `only` parameter.
The two sources are linked by the part's unique name: the `uniqueName` of a part in the WFCD data matches the `resultType` of its blueprint in `ExportRecipes.json`.

The totals include the main blueprint and every part that is **not** ticked off. A ticked part counts as already built, so its crafting cost is left out.

Common Star Chart resources (Ferrite, Rubedo, Morphics, …) drop from enemies and containers on specific planets, which is not part of the official drop tables. The page therefore ships a small built-in table of region resources per planet, taken from the WARFRAME Wiki, and shows it in the _Where to farm_ column. Oxium and Tellurium are listed with their special sources.

> [!NOTE]
>
> - The built-in planet table is static. After game updates that change region resources, it has to be updated by hand (`PLANETS` in `index.html`).
> - Mission drop locations are only known for resources that appear in the WFCD data.
> - Resources that only appear in part recipes and are not in the planet table get a name derived from their internal ID, so a few rare names may be simplified.
> - If the part recipes cannot be loaded, the totals fall back to the main blueprint only. The page says so.

### Request rate

The page is designed to keep the load on the WFCD servers low:

- **Item list**: fetched **at most once every 24 hours** per browser.
- **Recipes**: fetched only for items in your build queue, one after another, and cached for **24 hours**.
- **Part recipes**: fetched from the jsDelivr CDN **at most once every 24 hours**. Only the needed fields are kept in the cache.
- **Refresh data** forces a full refresh.

If a request fails, the page uses the last cached copy, however old.

### Storage

Everything is stored in the visitor's browser via `localStorage`. Nothing is sent to or stored on a server operated by this project.

> [!WARNING]
> **Your build queue lives only in your browser.**
> Clearing your browsing history or site data, or using private/incognito mode, **permanently deletes your queue and amounts**.
> It is not synced between devices or browsers. Use the **Backup** button to save it as a file.

| Key           | Contents                                                   |
| ------------- | ---------------------------------------------------------- |
| `wrc-v1`      | Build queue, owned parts, owned resource amounts, language |
| `wrc-list`    | Cached item list                                           |
| `wrc-items`   | Cached recipes for the items in your queue                 |
| `wrc-recipes` | Cached part recipes (result, credits, ingredients)         |

## Privacy

- Full privacy policy (English and German): https://icehades.github.io/privacy.html
- No cookies, no tracking, no analytics.
- No external fonts. Game data is loaded from warframestat.us and the jsDelivr CDN (see the privacy policy).
- All tools store your data only in your browser. Each tool has a **Backup** button to export and import your data as a file.

## Credits

- Built with the help of [Claude](https://claude.ai) by Anthropic
- Game data: [Warframe Community Developers (WFCD)](https://github.com/WFCD)
- Part recipes: [warframe-public-export-plus](https://github.com/calamity-inc/warframe-public-export-plus) by calamity-inc
- Region resources per planet: [WARFRAME Wiki](https://wiki.warframe.com/w/Region_Resource)
- Warframe © Digital Extremes Ltd.

## Contact

Questions, bug reports or feedback? Reach me at icehades@pm.me
or open an [issue](https://github.com/IceHades/resource-calculator/issues).

**Rights holders:** If you are a rights holder (e.g. Digital Extremes or the maintainers
of one of the data sources) and do not want your content or data used in this project,
please contact me at the address above. I will remove or change the affected content promptly.

## License

The source code of this project is released under the [MIT License](LICENSE).
This license covers only the code in this repository. It does not cover Warframe, its names or any content owned by Digital Extremes Ltd.
