> Official open data from [MeetNewAI](https://meetnewai.com). The MeetNewAI product source is closed; this repository contains public open datasets only.

# MeetNewAI Open Datasets

[![MeetNewAI](https://img.shields.io/badge/MeetNewAI-meetnewai.com-111827?style=flat-square)](https://meetnewai.com)
[![Hugging Face LLM Pricing](https://img.shields.io/badge/HuggingFace-LLM_API_Pricing-F59E0B?style=flat-square)](https://huggingface.co/datasets/jqzdev/meetnewai-llm-api-pricing)
[![Hugging Face AI Catalog](https://img.shields.io/badge/HuggingFace-AI_Tools_Catalog-F59E0B?style=flat-square)](https://huggingface.co/datasets/jqzdev/meetnewai-ai-tools-catalog)
[![Context7](https://img.shields.io/badge/Context7-Indexed-059669?style=flat-square)](https://context7.com/meetnewai/data)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-3B82F6?style=flat-square)](LICENSE)

Open datasets published and maintained by [MeetNewAI](https://meetnewai.com):

1. **AI Tools, Games, MCP Servers & Agent Skills Directory** (`latest.json`, `listings.jsonl`, `listings.csv`, `snapshots/`) — weekly verified snapshots of **607** listings (**442** products, **82** browser AI games, **59** MCP servers, **24** agent skills).
2. **Free AI API Credits** ([`free-api-credits/`](free-api-credits/README.md)) — **29** verified API providers (**14** global, **15** China mainland) offering standing free tiers or credit grants (`as_of: 2026-12-06`, `reviewed_on: 2026-12-15`). Live page: <https://meetnewai.com/free-tokens>.
3. **LLM API & Subscription Pricing** ([`llm-pricing/`](llm-pricing/README.md)) — **410** normalized LLM pricing rows (**382** subscription + **28** metered) across **101** model IDs and **21** vendors with MeetNewAI's fresh-3% cache-pool normalization, plus **3** official context-window records. Live page: <https://meetnewai.com/models/pricing>.

- Source feed (listings): <https://meetnewai.com/api/tools.json>
- How listings are checked: [meetnewai/docs](https://github.com/meetnewai/docs/blob/main/docs/methodology.md)
- Model pricing & sources: <https://meetnewai.com/models/pricing> · <https://meetnewai.com/models/sources>
- Free API credits directory: <https://meetnewai.com/free-tokens>

## Repository Layout

| Path | What | License |
|---|---|---|
| `latest.json` | Most recent weekly directory snapshot (607 items) | CC BY 4.0 |
| `listings.jsonl`, `listings.csv` | Flat JSONL and CSV exports of `latest.json` (`items`) | CC BY 4.0 |
| `snapshots/YYYY-MM-DD.json` | Dated directory snapshots (UTC date, written when content changes) | CC BY 4.0 |
| `scripts/snapshot.py` | Fetch, field allowlist filter, and change check (stdlib Python) | CC BY 4.0 |
| `.github/workflows/snapshot.yml` | Weekly GitHub Action (Mondays 02:17 UTC + manual runs) | CC BY 4.0 |
| `free-api-credits/` | 29 bilingual free AI API credit offers (`latest.json`, `latest.jsonl`, `latest.csv`, `README.md`) | CC BY 4.0 |
| `llm-pricing/` | 410 normalized LLM pricing rows + 3 official context windows (`llm-pricing.jsonl`, `llm-pricing.csv`, `official-context-windows.jsonl`, `README.md`, `THIRD_PARTY_NOTICE.md`) | MIT (`Fei2411/real-api-pricing`) + CC BY 4.0 (`awesome-coding-plan` + MeetNewAI annotations) |

## Listings Schema (`latest.json`, `listings.jsonl`, `listings.csv`)

Top level of `latest.json`: `version`, `name`, `provider` (`meetnewai`), `description`, `homepage`, `count`, `generatedAt` (ISO 8601 UTC), `items`.

| Field | Type | Meaning |
|---|---|---|
| `slug` | string | Listing id, stable across snapshots |
| `name` | string | Product name |
| `kind` | string | `product`, `game`, `mcp` or `skill` |
| `category` | string | Category slug |
| `categoryName` | string | Category name (English) |
| `url` | string | Official site |
| `domain` | string or null | Official domain; `null` when the official site lives under a path |
| `pricing` | string | Pricing note as checked, or `Price not checked yet` |
| `tags` | string[] | Tags (`\|`-delimited in `listings.csv`) |
| `listingUrl` | string | MeetNewAI page (English) |
| `listingUrlZh` | string | MeetNewAI page (Chinese) |
| `verified` | string `YYYY-MM-DD` | Last check on the official site |

## Find the most recently checked MCP servers

Run this Python 3 example from the repository root to build a bilingual shortlist. It uses each listing’s `verified` date, so a new weekly export can still surface servers last checked in an earlier week.

```python
import json
from pathlib import Path

snapshot = json.loads(Path("latest.json").read_text(encoding="utf-8"))
servers = [item for item in snapshot["items"] if item["kind"] == "mcp"]
latest_check = max((server["verified"] for server in servers), default=None)
shortlist = [server for server in servers if server["verified"] == latest_check]
print("Last checked", latest_check, "Servers", len(shortlist))
for server in sorted(shortlist, key=lambda row: row["name"].casefold()):
    print(server["name"], server["listingUrl"], server["listingUrlZh"])
```

The December 16, 2026 snapshot includes 59 MCP servers. The latest check covered 16 of them on December 13. Use `url` for the provider’s site and `listingUrl` or `listingUrlZh` for the corresponding MeetNewAI profile.

## What Is Excluded

- **Codex Radar (`codexradar`)**: Used on `meetnewai.com` with permission (attribution only) and **strictly excluded** from all files in this repository.
- **Third-party benchmark leaderboards (`rap.configs` / `rap.boards`)** and **unlicensed media articles (`Caijing` / `163.com`)**: Strictly excluded from `llm-pricing/`.

## Licenses and Attribution

- **First-party datasets** (`latest.json`, `listings.*`, `snapshots/`, `free-api-credits/`, and MeetNewAI's fresh-3% cache-pool normalization and annotations in `llm-pricing/`): licensed under [CC BY 4.0](LICENSE).
  > Data: MeetNewAI (https://meetnewai.com), CC BY 4.0.
- **Upstream `llm-pricing/` records**: incorporates MIT-licensed data from [Fei2411/real-api-pricing](https://github.com/Fei2411/real-api-pricing) (`Copyright (c) 2026 Fei2411`) and CC BY 4.0 measurements from [mahonzhan/awesome-coding-plan](https://github.com/mahonzhan/awesome-coding-plan). Full verbatim license text and attribution are in [`llm-pricing/THIRD_PARTY_NOTICE.md`](llm-pricing/THIRD_PARTY_NOTICE.md).
- Some directory listings started as leads from the [WorthToTry](https://worthtotry.com) catalogue (CC BY 4.0); their facts were re-checked on each official site and the descriptions are MeetNewAI's own.

## 中文

本仓库包含 [MeetNewAI](https://meetnewai.com) 维护的三个公开数据集：
1. **AI 工具 / 小游戏 / MCP 服务器 / Agent Skills 收录快照**（`latest.json`、`listings.jsonl`、`listings.csv`、`snapshots/`，共 607 条，按 CC BY 4.0 授权，每周自动更新）。
2. **免费 AI API 额度目录**（[`free-api-credits/`](free-api-credits/README.md)，共 29 家海外及中国大陆平台，中英双语，按 CC BY 4.0 授权）。
3. **LLM API 与包月订阅真实定价**（[`llm-pricing/`](llm-pricing/README.md)，共 410 条定价记录与 3 条官方上下文窗口记录，采用 MeetNewAI 3% 新鲜 Token 池归一化方法；上游分别遵循 `real-api-pricing` MIT 与 `awesome-coding-plan` CC BY 4.0 协议，详见 [`llm-pricing/THIRD_PARTY_NOTICE.md`](llm-pricing/THIRD_PARTY_NOTICE.md)）。**不包含 `codexradar` 及未获再分发授权的第三方榜单。**
