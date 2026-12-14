# Mod & Datapack Support

Emerald Street has **no Java API**—data files are the API. A mod author can ship files directly inside their mod jar (with zero dependency on Emerald Street), and a server owner or modpack author can ship the exact same files in a datapack.

---

## Folder Layout

All market content lives under `data/<namespace>/emeraldstreet/`:

| Folder | ID style | What it defines |
| :--- | :--- | :--- |
| `company/<id>.json` | Namespaced | Listed companies (max 64 enabled across all packs) |
| `event/<id>.json` | Path-only (`[a-z0-9_]{1,64}`) | Single-company events, market-wide events, and generic event templates |
| `story/<id>.json` | Path-only (`[a-z0-9_]{1,40}`) | Multi-day developing stories with 2–4 weighted endings |
| `trader/<id>.json` | Namespaced | NPC rival traders |
| `luxury/<id>.json` | Namespaced | Shop luxury items and insurance policies (max 64) |

> **Path-only IDs:** Event and story file names are global headline IDs, so prefix yours with your mod or ticker (for example `deli_banquet.json` or `cert_meteor.json`) to avoid colliding with another pack.

---

## Conditional Loading (`requires_mod`)

Any JSON file in the five folders above may include `"requires_mod"`:

```json
{
  "requires_mod": "ae2",
  "ticker": "CERT",
  ...
}
```

- Accepts either a single mod ID string (`"ae2"`) or a non-empty array of mod IDs (`["ae2", "farmersdelight"]`), all of which must be installed.
- Mod IDs must match `[a-z][a-z0-9_-]{1,63}`.
- When a required mod is absent, the file is skipped cleanly before parsing—it does not list, does not log missing-item warnings, and does not block delisting.
- Removing a mod from an existing world cleanly delists its stock and settles open positions.

### Built-in Mod Packs & Overriding Shipped Files

Emerald Street ships built-in packs for **Farmer's Delight** (`DELI`) and **Applied Energistics 2** (`CERT`), gated by `requires_mod`:

- `data/emeraldstreet/emeraldstreet/company/farmersdelight_deli.json` (`event/deli_banquet.json`, `story/deli_critic.json`)
- `data/emeraldstreet/emeraldstreet/company/ae2_cert.json` (`event/cert_channels.json`, `story/cert_meteor.json`)

To disable or replace any shipped company, event, or story, place a file at the **same path** in your datapack or mod jar with `"enabled": false` (or your own definition).

---

## Safe Settings vs. Hard Limits

### Companies (`company/<id>.json`)

| Field | Hard limit | Safe tuning range | Notes |
| :--- | :--- | :--- | :--- |
| `ticker` | `[A-Z0-9]{1,6}` | 3–5 uppercase letters | Must be unique across all loaded companies |
| `name` | 1–128 chars | Plain name or lang key | Plain strings work as-is if no lang entry exists |
| `start_price` | `0.25` – `500.0` | `4.0` – `60.0` | Emeralds per share; keeps splits and depth healthy |
| `volatility` | `0.0` – `0.2` | `0.005` – `0.030` | Hourly noise: `<0.007` sleepy, `<0.0095` steady, `<0.03` lively, else reckless. Up to about `0.01` it snaps back toward fair value; beyond that part of it lasts, so a lively stock's dips can keep going. Past about `0.04` it swings no further |
| `beta` | `-5.0` – `5.0` | `0.2` – `2.0` | Sensitivity to bull/bear regimes and market-wide news |
| `activity_target` | `> 0` | `4` – `64` | Weighted player activity per hour for half of max boost |
| `dividend` | `0.0` – `0.02` | `0.0` – `0.007` | Weekly yield; keep low (`0`–`0.00225`) on volatile stocks |
| `activity` | 0–16 entries | 1–6 entries | Each entry: `stat`, `target` (ID or `#tag`, ≤128 chars), `weight` (`> 0`) |
| `enabled` | boolean | `true` | Set `false` to remove a shipped stock |

**Activity stats:** `mined` (block), `crafted` (item), `picked_up` (item), `used` (item), `killed` (entity type). Only real players earn vanilla statistics, so machines and fake players never move a stock.

### Events (`event/<id>.json`)

| Field | Hard limit | Safe tuning range | Notes |
| :--- | :--- | :--- | :--- |
| `ticker` | `[A-Z0-9]{1,6}` or omitted | Company ticker | Omit for market-wide news (or when `template: true`) |
| `template` | boolean (default `false`) | `true` for generic events | Cannot set `ticker` or `also` |
| `magnitude` | `-0.6` – `0.6` | `±0.11` – `±0.27` | Log fair-value move before random scaling; keep each company's events roughly balanced around zero |
| `headline` | 1–256 chars (optional) | Plain fallback text | Shown when no lang key exists; templates must contain `%company%` |
| `wordings` | `1` – `8` (default `1`) | `1` or `3` | Lang keys `emeraldstreet.news.<id>`, `.1`, `.2`, ... |
| `also` | 0–3 links, `\|share\| <= 1` | 0–1 link, `\|share\| <= 0.5` | Knock-on effect on another company; negative helps rivals |

> **How many events per company?** Every extra event widens a stock's news edge and volatility. Aim for **0–2 dedicated events** (plus 0–1 story) per company.

### Event Templates (`"template": true`)

Emerald Street ships 8 generic corporate event templates. Any listed non-player company with **fewer than 2 dedicated events** automatically receives template slots to bring it up to the standard 2-event news rate (0 own events → 2 slots; 1 own event → 1 slot; 2+ own events → 0 slots).

Packs can also add their own templates:

```json
{
  "template": true,
  "magnitude": -0.16,
  "headline": "%company% recalls a batch of goods after a customer reads the label"
}
```

### Stories (`story/<id>.json`)

| Field | Hard limit | Safe tuning range | Notes |
| :--- | :--- | :--- | :--- |
| `ticker` | `[A-Z0-9]{1,6}` or omitted | Company ticker | One open story per company at a time |
| `opening` | `-0.6` – `0.6` | `±0.01` – `±0.04` | Small initial lean; big moves belong in the endings |
| `days` | `[min, max]`, `1` – `14` | `[2, 4]` or `[2, 5]` | Game days until verdict |
| `endings` | 2–4 entries | 2 entries | Weighted outcomes; keep expected total within `±0.10` so openings aren't tips |

---

## Testing Your Pack

1. Drop your datapack into `world/datapacks/` and run `/reload`.
2. Check the server log for any `Couldn't read ...`, `Unknown company activity target`, or `Company activity tag ... matched nothing` warnings.
3. Run `/emeraldstreet prices` to confirm your ticker listed at its starting price.
4. Trigger your news with `/emeraldstreet event <id>` (or `/emeraldstreet event <template_id> <ticker>` for templates) and `/emeraldstreet story start <id>` / `/emeraldstreet story end <id>`.
5. Perform the tracked block/item/mob actions in survival and check `/emeraldstreet activity`.

> **Safety on reload:** If any company, event, or story file fails to parse, Emerald Street treats the reload as incomplete and delists nothing so player holdings stay safe.
