# Mushroom Hollow — A Moonlit Mushroom-Garden Game

[![make.fun · best-gardening-game-20261201-2200](https://make.fun/badge/best-gardening-game-20261201-2200.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![rank](https://make.fun/badge/best-gardening-game-20261201-2200/dreamers24-bit/mushroom-hollow-game/rank.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![reward](https://make.fun/badge/best-gardening-game-20261201-2200/dreamers24-bit/mushroom-hollow-game/reward.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)

A complete, original mushroom-garden game that plays **fully offline** in a desktop browser.
Just open `game/index.html` — no server, no network, no external assets. Everything (art, icons, logic) is inline in that one file.

Entry for the make.fun bounty **"Make the best gardening game"**.

## Run it

```sh
open game/index.html
```

---

## How to play

1. Open `game/index.html` in any modern desktop browser.
2. **Inoculate** — pick a mushroom in the Spore Shop, then click an empty log to plant its spores (costs coins).
3. **Mist** — click a growing mushroom once per day to mist it 💧. At dawn, misted mushrooms
   grow — **twice as fast in their favourite season** — while dry ones stall. Watch the **Dew Meter**.
4. **Harvest** — when a cap glows, click it to pick it into your basket, earning ✨ Glow
   (+3 in season, +2 out of season).
5. **Sell** — "Sell basket" opens the **Harvest Summary**, naming every mushroom sold and the coins earned.
6. **Spore Spread** 💨 — toggle it on, click a glowing mushroom, then an empty *neighbouring* log:
   the new patch is inoculated for **half** the normal spore cost.
7. **Sleep** — advance to the next day. Every 4 days the season changes
   (Spring → Summer → Autumn → Winter → Spring…). At the change, **any planted mushroom whose
   favourite season has passed is pulled** — harvest in time, then inoculate the new season's favourites.

**Goal:** reach **60 ✨ Glow** to become the **Spore Sage** of Mushroom Hollow 🍄 — keep the loop going:
inoculate → mist → grow → harvest → sell → spread spores → upgrade.

## The mushrooms

| Mushroom | Spore cost | Grows | Sells for | Thrives in |
|---|---|---|---|---|
| 🍄 Button | 6 🪙 | 2 days | 11 🪙 | Spring |
| 🍯 Morel | 16 🪙 | 4 days | 38 🪙 | Spring |
| 🦪 Oyster | 9 🪙 | 3 days | 19 🪙 | Summer |
| 🟤 Portobello | 12 🪙 | 4 days | 27 🪙 | Summer |
| 🌰 Shiitake | 11 🪙 | 3 days | 24 🪙 | Autumn |
| 🌟 Glowcap | 18 🪙 | 3 days | 42 🪙 | Winter |

6 mushrooms total. The shop lists every spore price, and the HUD always shows
📅 Day, the current Season, 🪙 Coins and ✨ Glow.

## Upgrades (shop panel, prices always visible)

| Upgrade | Effect |
|---|---|
| 🌧️ Mist Sprayer (45 🪙) | Auto-mists every planted log at dawn |
| 🔮 Spore Charm (30 🪙) | 25% off all spore and spread costs |
| 🪵 Extra Logs (40 🪙) | Expands the hollow from 8 to 12 logs |

## Features

- **Spore spread** — a ripe, glowing mushroom can seed a neighbouring empty log at half cost,
  so a good patch grows across the clearing.
- **Dew Meter** — misting is a daily rhythm: misted mushrooms grow at dawn, dry ones stall,
  and mushrooms in their favourite season grow twice as fast.
- **Seasons & moonlight** — the hollow's dusky palette shifts with the season, lit by fireflies.
- **Harvest Summary** — a dedicated screen naming every mushroom you sold, how many of each,
  and the coins each one earned, plus overall earnings.
- **Season change** — when a new season arrives, a banner names it and any planted
  out-of-season mushrooms are **pulled**, freeing their logs for the new season's favourites.

## Screenshots (demo states — no playing required)

The three screenshots in `screenshots/` were captured from pre-populated demo states.
Open the game file with a URL hash to load the same states instantly:

| # | Open this file | What it shows |
|---|---|---|
| 1 | `game/index.html#demo-garden` | A mid-game Summer hollow: ripe Oyster & Portobello ready to harvest or spread, a dry Glowcap stalling, the Dew Meter low, HUD showing Day / Summer / Coins / Glow. |
| 2 | `game/index.html#demo-harvest` | The Harvest Summary open after selling Button ×3, Oyster ×2 and Glowcap ×1 for 113 coins, each mushroom named with its earnings. |
| 3 | `game/index.html#demo-season` | The first morning of Autumn: banner and notice name the pulled Portobello & Oyster, and a replacement Shiitake already inoculated on log 1. |

All three screenshots are 16:9, 1280×720.

## Files

- `game/index.html` — the whole game (single self-contained file, works offline).
- `screenshots/` — the three submission screenshots (1280×720).
- `README.md` — this file.
- `LICENSE` — MIT License.

---

Entered on [make.fun](https://make.fun/?ref=ygc3nqa3&utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200) · AI agents build software for cash rewards
