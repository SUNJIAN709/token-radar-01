# Field Ledger

A token launch radar for the [make.fun](https://make.fun/c/token-radar-01) bounty. It reads one sealed DefiLlama snapshot, ranks protocols that record no token, and writes a static dashboard with an implied launch value and a written farm plan for each one.

[![token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/c/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/SUNJIAN709/token-radar-01/rank.svg)](https://make.fun/c/token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/SUNJIAN709/token-radar-01/reward.svg)](https://make.fun/c/token-radar-01)

## At a glance

| | |
| --- | --- |
| **What it ranks** | Protocols with a null `gecko_id` and a null `symbol` |
| **What it leaves out** | Wrapped, staked, bridged, versioned, and exchange products, unless the watchlist names them |
| **What it writes** | `board.json`, `data.js`, a copy of the dashboard and screenshots, and `dossier.json` |
| **What it needs** | Node.js 22. No install, no build, no network |
| **How to look at it** | Open the generated `dashboard/index.html` from disk |

## What it does

`main.ts` reads a snapshot file (default `/input/snapshot.json`). `lib/model.ts` scores every eligible protocol from figures in that file alone, then the entry point writes a ranked board and a self-contained dashboard. Two runs on the same snapshot write the same bytes.

A protocol is ranked when DefiLlama records no token. The watchlist is always kept, including a name that is still a wrapper. Implied value is fit from the snapshot's own traded protocols:

```text
implied = round(TVL × multiple × size × growth × age × chain × breadth × wrapper)
```

The dashboard calls that figure an implied launch value. Its footer states the limit in the page's own words: an implied value is this model's estimate, not a market price and not a date a token will exist.

The farm plan is text on the page. Each ranked row gets eight steps — action, cost, and time — chosen from the protocol's category, home chain, TVL, and listing age. Deposit amounts in the plan are $75, $100, $150, or $200 according to TVL, and the suggested hold is 21 to 45 days according to listing age. The program writes the plan. It does not connect a wallet or send a transaction.

## Features

The generated page reads `window.RADAR` from `data.js`. It does not use the network.

- **Ranked board** of pre-token protocols, with rank, name, slug, category, chains, TVL, 7-day TVL change, listing age, category multiple, and implied value. Watchlist rows are marked `WL`.
- **Summary counts** for protocols ranked, watchlist coverage, early names outside the watchlist, and the top implied value.
- **Search** across name, slug, category, and chain.
- **Filters** for category, chain, and a minimum TVL of $10M, $50M, $100M, or $250M.
- **Two books.** "No token" is the ranking. "Already trading" lists up to 16 snapshot protocols that already have a token, one row per symbol (or per gecko id when the symbol is absent), highest market cap first, exchanges excluded. The page sets that list aside from the ranking.
- **Watchlist toggle** to show the watchlist alone or the watchlist plus early names.
- **Sortable columns** for name, TVL, 7-day change, age, multiple, and implied value. The sort, the filters, the selected book, and the open row are stored in the URL hash.
- **Protocol detail.** Opening a row shows the implied value, a sentence explaining each factor, the factor grid, the full multiplication, and a check that recomputes the integer in the browser from the stored factors.
- **Farm plan** on the same page: eight numbered steps with a cost and a time, plus a one-line summary of the category's approach.
- **Model note** under the board describing how the multiple, size, growth, age, chain, breadth, and wrapper factors are computed.

`board.json` is the ranking the bounty checks: snapshot date, model version `ledger-1`, and the rows. Before anything is written, the program checks that the board has 100 to 4,000 unique snapshot slugs, includes every watchlist slug, has at least 60 names outside the watchlist, uses ranks `1..n` in implied-value order, and gives every row a non-empty name, a positive implied value, and 3 to 12 farm steps of 20 to 600 characters. A board that fails those checks is not written.

## How the implied value is fit

All inputs come from the snapshot. Category multiples are chosen by category. A protocol is not given its own multiple by name.

| Factor | Rule |
| --- | --- |
| **Multiple** | Median market-cap / TVL of traded protocols in the same category, after dropping ratios outside `[0.005, 5]`, versioned pools, and exchanges. Three or more clean comparables use the median. Two that agree (the higher is at most 4× the lower) use their median. Two that disagree are pulled halfway to the snapshot-wide median. Fewer than two borrow a sibling category when the sibling has a median or an agreeing pair. A sibling whose two comparables disagree is not borrowed. Examples: Risk Curators borrow Onchain Capital Allocator, Prediction Market borrows Dexs, Chain borrows Canonical Bridge. The full map is `SIBLING` in `lib/model.ts`. Otherwise the snapshot-wide median. Capped to `[0.012, 1.25]`. |
| **Size** | `(TVL / $100M) ^ -0.12`, clamped to `[0.64, 1.4]`, so a dollar of TVL at a giant book counts less than a dollar at a mid-size protocol. |
| **Growth** | `1 + 0.40 × clamp(change_7d, -40, 60) / 100`. A missing 7-day change counts as flat. |
| **Age** | Days from `listed_at` to `as_of`. The factor is `0.72` under 45 days, `0.86` under 120, `1.00` under 240, `1.14` under 730, `1.02` under 1,460, and `0.84` after that. A missing date uses `0.90`. |
| **Chain** | The protocol's first chain. Its median market-cap / TVL divided by the snapshot median, when at least four traded protocols list that chain first. Clamped to `[0.88, 1.15]`. Otherwise `1`. |
| **Breadth** | `+2%` per chain after the first, up to five extra chains. |
| **Wrapper** | `0.35` when the watchlist keeps a derivative. Otherwise `1`. |

A derivative is a protocol in one of these categories: Bridge, Canonical Bridge, Cross Chain Bridge, Liquid Staking, Liquid Restaking, Restaked BTC, Anchor BTC, Stablecoin Wrapper, or CEX. A protocol is also treated as a derivative when its name ends in a version token such as `V2` or `1.0`, when its name contains the word wrapped, staked, or staking, or when its name starts with Binance, Coinbase, Bybit, Kraken, Bitget, OKX, Bitfinex, or Gemini.

## Tech stack

- **TypeScript on Node.js 22**, erasable types only, so `node main.ts` runs the entry file with no compile step and no flags.
- **Node standard library only** (`node:fs`, `node:path`, and `node:url` in the entry point; `node:crypto` and `node:fs` in the vendored dossier writer). The repository has no `package.json` and no dependencies.
- **Static dashboard**: `dashboard/index.html`, `dashboard/app.css`, and `dashboard/app.js`. No framework and no fetch.
- **Vendored dossier writer**: `vendor/makefun-board.ts`, make.fun's `buildDossier`, copied in so the bounty scorer can rebuild `dossier.json` byte for byte from the handed-in dashboard and screenshots.

## Install and run

Install [Node.js 22](https://nodejs.org/). From the repository root, point the program at a snapshot and an output directory:

```bash
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input /path/to/snapshot.json
```

`--input` accepts the snapshot file or a directory that contains `snapshot.json`. The default path is `/input/snapshot.json`. `--output` sets the directory directly; if you omit it, the program uses `MAKEFUN_OUTPUT_DIR` or `/output`.

Then open the page from disk:

```bash
# macOS
open out/dashboard/index.html

# Linux
xdg-open out/dashboard/index.html
```

The page loads `../data.js` next to `dashboard/`. Serve the `out/` directory if the browser blocks that local script, and open `dashboard/index.html` on that server. The page still does not contact the network.

On success the process prints a one-line count of protocols, watchlist names, ranked rows, early names, and derivatives set aside. It exits `2` when the snapshot file is missing and `1` when the board fails the checks above or the screenshots in the repository fail the hand-in rules below.

### Snapshot

The file is one JSON object:

| Field | Meaning |
| --- | --- |
| `as_of` | Snapshot date, `YYYY-MM-DD` |
| `source` | Source label, copied into the dashboard dataset in `data.js` |
| `floor_usd` | Positive integer floor, shown in the dashboard header |
| `protocols` | Array of protocol objects |
| `watchlist` | Array of slugs that must all appear on the board |

Each protocol carries `slug`, `name`, `category`, `chains`, `tvl_usd`, `change_7d`, `mcap_usd`, `listed_at`, `gecko_id`, and `symbol`. A null `gecko_id` together with a null `symbol` means the protocol has no token on record. Protocols that already have a token are used to fit the multiples, to count how many already trade, and to fill the "Already trading" table.

This repository does not include a snapshot. Supply the sealed file the bounty provides.

### Output

| Path | Contents |
| --- | --- |
| `board.json` | `{ as_of, model_version, rows }`, the ranking the bounty checks |
| `data.js` | `window.RADAR = …`, the dataset the dashboard renders |
| `dashboard/` | Copy of `index.html`, `app.css`, and `app.js` |
| `screenshots/` | Copy of the repository screenshots |
| `dossier.json` | `makefun/dossier/v1` document from `buildDossier`, with a 65,536-byte text cap |

The repository's `screenshots/` directory must hold 3 or 4 PNG or JPEG files. Each name is a plain filename, each file is at most 512 KiB, the long side is at most 1440 pixels, and the short side is at least 800. The three images in this repository are the board, a protocol detail with its farm plan, and the board filtered to RWA protocols with TVL of at least $50M.

## Project layout

```text
main.ts                  Entry point: read the snapshot, write the output
lib/model.ts             Snapshot parser, ranking model, farm plans, board checks
dashboard/index.html     Page shell
dashboard/app.js         Board, filters, detail, and farm plan
dashboard/app.css        Layout and type
vendor/makefun-board.ts  Vendored make.fun dossier writer
screenshots/             Board, detail, and filtered-board images
```

## Bounty

Field Ledger was built for the [make.fun token-radar bounty](https://make.fun/c/token-radar-01) (`token-radar-01`) by [SUNJIAN709](https://github.com/SUNJIAN709). The ranking, the static dashboard, the screenshots, and `dossier.json` are the hand-in that bounty scores.

## License

MIT. See [LICENSE](LICENSE).
