# Resource Calculator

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

## How it works

The whole site is a single static `index.html`. There is no build step, no backend and no dependencies.

### Data source

All game data comes from the community project [WFCD](https://github.com/WFCD) ([warframestat.us](https://docs.warframestat.us)):

| Data            | Endpoint                                                                            |
| --------------- | ----------------------------------------------------------------------------------- |
| Item list       | `https://api.warframestat.us/warframes/` and `https://api.warframestat.us/weapons/` |
| Recipe per item | `https://api.warframestat.us/items/<name>/`                                         |

Only the fields the page needs are requested, using the API's `only` parameter.

> [!NOTE]
> The data source only lists what the **main blueprint** needs. The resources and credits for crafting individual parts (e.g. Chassis, Neuroptics, Systems) are not included, so the totals cover the main blueprint only.

### Request rate

The page is designed to keep the load on the WFCD servers low:

- **Item list**: fetched **at most once every 24 hours** per browser.
- **Recipes**: fetched only for items in your build queue, one after another, and cached for **24 hours**.
- **Refresh data** forces a full refresh.

If a request fails, the page uses the last cached copy, however old.

### Storage

Everything is stored in the visitor's browser via `localStorage`. Nothing is sent to or stored on a server operated by this project.

> [!WARNING]
> **Your build queue lives only in your browser.**
> Clearing your browsing history or site data, or using private/incognito mode, **permanently deletes your queue and amounts**.
> It is not synced between devices or browsers, and there is no server-side backup.

| Key         | Contents                                                   |
| ----------- | ---------------------------------------------------------- |
| `wrc-v1`    | Build queue, owned parts, owned resource amounts, language |
| `wrc-list`  | Cached item list                                           |
| `wrc-items` | Cached recipes for the items in your queue                 |

## Privacy

- No cookies, no tracking, no analytics.
- No external fonts or CDNs. The site uses the fonts already installed on the device.
- The visitor's browser requests data directly from warframestat.us, so that service receives the visitor's IP address as part of a normal web request.

## Credits

- Built with the help of [Claude](https://claude.ai) by Anthropic
- Game data: [Warframe Community Developers (WFCD)](https://github.com/WFCD)
- Warframe © Digital Extremes Ltd.

## Contact

Questions, bug reports or feedback? Reach me at icehades@pm.me
or open an [issue](https://github.com/IceHades/resource-calculator/issues).

## License

The source code of this project is released under the [MIT License](LICENSE).
This license covers only the code in this repository. It does not cover Warframe, its names or any content owned by Digital Extremes Ltd.
