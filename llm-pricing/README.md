> Official open data from [MeetNewAI](https://meetnewai.com). Live UI & methodology: <https://meetnewai.com/models/pricing> · Sources & licensing: <https://meetnewai.com/models/sources>.

# MeetNewAI LLM API & Subscription Pricing Dataset

Normalized dataset of **410 LLM pricing quotes** (**382** subscription plan quotes + **28** metered API quotes) across **101 model IDs** and **21 vendors**, plus **3** official model context-window records.

- **Upstream snapshot generated (`snapshot_generated_at`)**: `2026-12-08`
- **Fetched (`fetched_at`)**: `2026-12-11T21:29:49.556Z`
- **Per-row observation dates (`dataDate`)**: `2026-06-01` through `2026-12-06~2026-12-08`
- **Official context-window check date (`checkedAt`)**: `2026-09-05`
- **Licensing**: Upstream records from [Fei2411/real-api-pricing](https://github.com/Fei2411/real-api-pricing) (MIT) and [awesome-coding-plan](https://github.com/mahonzhan/awesome-coding-plan) (CC BY 4.0); MeetNewAI's fresh-3% cache-pool normalization and annotations are CC BY 4.0. See [`THIRD_PARTY_NOTICE.md`](THIRD_PARTY_NOTICE.md).

## Files

| Path | Rows | Format | Notes |
|---|---|---|---|
| `llm-pricing.jsonl` | 410 | JSON Lines | Full pricing records with nested `listPrice` object and explicit `null` values |
| `llm-pricing.csv` | 410 | CSV | Flat table with `listPrice` expanded to `listPrice_cached`, `listPrice_input`, `listPrice_output` (empty cells for `null`) |
| `official-context-windows.jsonl` | 3 | JSON Lines | Official `contextTokens` and `maxOutputTokens` references (`checkedAt: "2026-09-05"`) |
| `THIRD_PARTY_NOTICE.md` | — | Markdown | Verbatim MIT license (`Fei2411`), CC BY 4.0 attribution (`awesome-coding-plan`), and explicit exclusions |

## Fresh-3% Cache-Pool Normalization Methodology

Upstream `real-api-pricing` subscription rows measure effective plan token pools under a default coding-agent mix of **97% prompt-cache re-reads, 2.5% fresh input, and 0.5% output**. Because cache re-reads cannot be spent as new generation or fresh prompt tokens, raw pool sizes can make a $20/month subscription appear orders of magnitude cheaper per million tokens than list API pricing.

MeetNewAI applies the following deterministic adjustment (`plan-value.ts`):

1. **Standard mix constants**:
   - `FRESH_SHARE = 0.025 + 0.005 = 0.03` (3% non-cached tokens)
   - `CACHE_SHARE = 1 - FRESH_SHARE = 0.97`
   - `CACHE_POOL_RATIO = 0.05`
2. **Blended API list rate (USD / 1M tokens)**:
   ```text
   blendedListUsd = 0.97 * (listPrice.cached ?? listPrice.input)
                  + 0.025 * listPrice.input
                  + 0.005 * listPrice.output
   ```
3. **Cache-pool scaling rule**:
   For non-official (`data_date_kind !== "official"`), `billing === "subscription"`, `unmetered === false` rows where `priceUsd > 0`, `monthlyTokens > 0`, `realUsdPerMTok > 0`, and `realUsdPerMTok / blendedListUsd < 0.05`:
   - `usableMonthlyTokens = monthlyTokens * 0.03`
   - `realUsdPerMTok = (priceUsd * 1_000_000) / usableMonthlyTokens`
4. **Unscaled rows**: Official credit/token tables (`data_date_kind === "official"`), `unmetered: true` plans, and `metered` API rows retain their unscaled values.

## Explicit `null` Handling

Missing values are preserved as explicit `null` in JSONL (never backfilled with synthetic defaults):

- `priceUsd: null` (`28` rows): All `metered` (pay-per-token API) rows have no flat monthly subscription fee.
- `monthlyTokens: null` (`29` rows): All `28` `metered` rows plus `1` `unmetered: true` subscription row (`devin_pro::swe-2`, where `realUsdPerMTok` is `0`).
- `listPrice: null` (`111` rows): No separate USD API list-rate triplet was recorded upstream for that plan/model entry (`listPrice_cached`, `listPrice_input`, `listPrice_output` are empty in CSV).
- `official-context-windows.jsonl`: `contextTokens: null` and `maxOutputTokens: null` on `gpt-5.6-sol` because the official OpenAI pricing page did not publish numeric token caps on `checkedAt: "2026-09-05"`.

## Schema

### `llm-pricing.jsonl` / `llm-pricing.csv`

| Field | Type | Nullable | Meaning |
|---|---|---|---|
| `id` | string | No | Unique `<plan_id>::<model_id>` key |
| `plan` | string | No | Plan or API tier name (upstream label) |
| `planEn` | string | No | English-normalized plan label |
| `billing` | string | No | `subscription` or `metered` |
| `model` | string | No | Canonical model identifier |
| `modelDisplay` | string | No | Human-readable model name |
| `vendor` | string | No | Normalized vendor name (`21` vendors) |
| `priceUsd` | number | Yes | Monthly subscription price in USD; `null` for `metered` API rows |
| `monthlyTokens` | number | Yes | Normalized monthly usable tokens; `null` for `metered` and `unmetered` rows |
| `realUsdPerMTok` | number | No | Effective USD per 1M tokens (`0` on `unmetered` plan) |
| `unmetered` | boolean | No | `true` if plan has no token cap |
| `listPrice` | object | Yes | USD per 1M tokens `{cached, input, output}` (flattened in CSV), or `null` |
| `confidence` | string | No | Evidence confidence: `high`, `medium`, or `low` |
| `tier` | string | No | Display tier (`main` or `full`) |
| `source` | string | No | Original upstream source string |
| `sourceEn` | string | No | English source citation |
| `dataDate` | string | No | Real observation date or range (`YYYY-MM-DD` or `YYYY-MM-DD~YYYY-MM-DD`) |
| `ccBy` | boolean | No | `true` when derived from CC BY 4.0 `awesome-coding-plan` measurements |
| `snapshot_generated_at` | string | No | Upstream snapshot generation date (`2026-12-08`) |
| `fetched_at` | string | No | ISO 8601 UTC fetch timestamp (`2026-12-11T21:29:49.556Z`) |

### `official-context-windows.jsonl`

| Field | Type | Nullable | Meaning |
|---|---|---|---|
| `model` | string | No | Canonical model identifier |
| `provider` | string | No | Model vendor |
| `contextTokens` | integer | Yes | Official context window in tokens, or `null` if unpublished |
| `maxOutputTokens` | integer | Yes | Official max output tokens, or `null` if unpublished |
| `source` | string | No | Official vendor pricing/documentation URL |
| `checkedAt` | string | No | Official check date (`2026-09-05`) |
| `snapshot_generated_at` | string | No | Upstream snapshot generation date (`2026-12-08`) |
| `fetched_at` | string | No | ISO 8601 UTC fetch timestamp (`2026-12-11T21:29:49.556Z`) |
