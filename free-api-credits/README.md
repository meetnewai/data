> Official open data from [MeetNewAI](https://meetnewai.com). Source page: <https://meetnewai.com/free-tokens> (中文: <https://meetnewai.com/zh/free-tokens>).

# MeetNewAI Free AI API Credits Dataset

Verified directory of **29 AI API providers** offering standing free tiers or new-user credit grants (**14 global**, **15 China mainland**), with bilingual (English + Chinese) quota descriptions, access gates, official console application links, and official rate-limit documentation links where verified.

- **Verified as of (`as_of`)**: `2026-12-06`
- **Last reviewed on (`reviewed_on`)**: `2026-12-15`
- **Count**: `29` providers (`14` `global`, `15` `cn`; `19` `standing`, `10` `grant`)
- **License**: [CC BY 4.0](../LICENSE)

## Files

| Path | Format | Notes |
|---|---|---|
| `latest.json` | JSON | Wrapper metadata (`as_of`, `reviewed_on`, `count`, `items`) + all 29 provider records; preserves `null` |
| `latest.jsonl` | JSON Lines | One JSON object per line; preserves explicit `null` for missing fields |
| `latest.csv` | CSV | Flat table; missing/`null` fields are represented as empty cells |

## Schema

| Field | Type | Nullable | Meaning |
|---|---|---|---|
| `id` | string | No | Stable provider identifier (e.g. `google`, `groq`, `zhipu`) |
| `name` | string | No | Provider display name |
| `kind` | string | No | `standing` (ongoing free tier) or `grant` (time-limited or one-time new-user credits/voucher) |
| `region` | string | No | `global` or `cn` (China mainland) |
| `gate` | string | No | Access requirement: `none`, `phone`, `identity` (real-name/ID check), or `anonymous` (no API key required for base tier) |
| `offer_en` | string | No | English summary of the free quota or credit grant |
| `offer_zh` | string | No | Chinese summary of the free quota or credit grant |
| `note_en` | string | Yes | Additional English caveat or training/upgrade note; `null` if none |
| `note_zh` | string | Yes | Additional Chinese caveat or training/upgrade note; `null` if none |
| `applyUrl` | string | No | Direct URL to the provider's API key / console / offer page |
| `rate_limit_source_url` | string | Yes | Official rate-limit documentation URL where recorded; `null` if not separately linked |
| `as_of` | string | No | Date (`YYYY-MM-DD`) when official quotas and links were last verified (`2026-12-06`) |
| `reviewed_on` | string | No | Date (`YYYY-MM-DD`) of the latest editorial review (`2026-12-15`) |

## License and Attribution

This dataset is licensed under [CC BY 4.0](../LICENSE). Please attribute as:

> Data: MeetNewAI Free AI API Credits (https://meetnewai.com/free-tokens), CC BY 4.0.
