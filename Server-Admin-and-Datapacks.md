# Server Admin & Datapacks

## Operator Commands (`/emeraldstreet`)

All commands under `/emeraldstreet` require gamemaster / operator permission (level 2).

### Toggling Systems
- `/emeraldstreet companies <enable|disable>` — Enable or disable player companies (run without arguments to list active companies).
- `/emeraldstreet tax <on|off>` — Toggle capital gains and corporate taxes (run without arguments to inspect Treasury balances).
- `/emeraldstreet loans <on|off>` — Toggle small business loans (run without arguments to inspect loan totals).
- `/emeraldstreet policies <on|off>` — Toggle Ministry policies (run without arguments to inspect active/upcoming measures).
- `/emeraldstreet policies enact <measure>` — Manually enact a specific Ministry measure.
- `/emeraldstreet traders <on|off|show|hide>` — Enable/disable NPC traders, or show/hide them on leaderboards (run without arguments to inspect trader records).

### Inspecting & Testing the Market
- `/emeraldstreet prices` — Print current prices for all listed stocks.
- `/emeraldstreet ledger` — Print the exchange ledger and audit summary.
- `/emeraldstreet activity` — Print pending in-world activity per stock.
- `/emeraldstreet luxuries` — List all loaded Shop luxuries, prices, and editions.
- `/emeraldstreet event <id> [ticker]` — Trigger a market event headline (pass a ticker for generic template events).
- `/emeraldstreet story start <id>` / `/emeraldstreet story end <id> [ending]` — Start or resolve a market story.
- `/emeraldstreet report <ticker>` — Trigger a company report immediately.
- `/emeraldstreet advance <hours>` — Advance market time by 1 to 2400 market hours.

### Player & Company Helpers
- `/emeraldstreet deposit <emeralds> [players]` — Deposit emeralds directly into one or more players' exchange accounts.
- `/emeraldstreet company <type>` — Found a starter company of the given type for the executing player.
- `/emeraldstreet scandal` / `/emeraldstreet strike` — Trigger a scandal or strike on the executing player's company.

---

## Datapack Customization

Emerald Street loads its market content from datapacks under `data/<namespace>/emeraldstreet/`. For the full pack-author guide—including `requires_mod`, event templates, safe tuning ranges, and overriding shipped mod packs—see [Mod & Datapack Support](Mod-and-Datapack-Support).

| Folder | What it defines |
| :--- | :--- |
| `company/<id>.json` | Listed villager-run companies (ticker, name key, start price, volatility, beta, dividend, and in-world activity stats) |
| `event/<id>.json` | Market news events, headlines, price effects, and optional knock-on effects |
| `story/<id>.json` | Multi-part market stories with opening headlines and possible endings |
| `trader/<id>.json` | NPC traders and their personalities |
| `luxury/<id>.json` | Shop luxury items, pricing, limited editions, weekly subscriptions, and delivered item stacks |

### Example: Company (`data/mypack/emeraldstreet/company/crop.json`)

```json
{
  "ticker": "CROP",
  "name": "emeraldstreet.company.crop",
  "start_price": 4.0,
  "volatility": 0.005,
  "beta": 0.5,
  "activity_target": 32,
  "dividend": 0.007,
  "activity": [
    { "stat": "mined", "target": "minecraft:wheat", "weight": 1 },
    { "stat": "mined", "target": "minecraft:carrots", "weight": 1 }
  ]
}
```

> **Note:** `start_price` must be between `0.25` and `500` emeralds so pre-split prices stay well above `0.01` and market depth stays tradable even if the stock approaches bankruptcy.

### Example: Luxury (`data/mypack/emeraldstreet/luxury/suit.json`)

```json
{
  "maker": "WOOL",
  "price": 250,
  "items": [
    { "id": "emeraldstreet:suit_jacket" },
    { "id": "emeraldstreet:suit_trousers" }
  ]
}
```

> **Note:** If any company, event, or story file in a datapack fails to parse, Emerald Street treats the reload as incomplete and avoids delisting existing stocks so player holdings stay safe.
