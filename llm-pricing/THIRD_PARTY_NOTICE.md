# Third-Party Notices and Attribution

The `llm-pricing/` dataset is built from third-party open datasets combined with MeetNewAI's normalization and filtering. MeetNewAI's own annotations and derived fresh-3% cache-pool calculations are licensed under [CC BY 4.0](../LICENSE). Upstream datasets remain under their respective licenses as set out below.

## 1. real-api-pricing (MIT License)

- **Repository**: <https://github.com/Fei2411/real-api-pricing>
- **Homepage**: <https://real-api-pricing.vercel.app/>
- **Role**: Primary upstream source for `llm-pricing.jsonl`, `llm-pricing.csv`, and `official-context-windows.jsonl` (`snapshot_generated_at: 2026-12-08`, `fetched_at: 2026-12-11T21:29:49.556Z`).

```text
MIT License

Copyright (c) 2026 Fei2411

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 2. Awesome Coding Plan (CC BY 4.0)

- **Repository**: <https://github.com/mahonzhan/awesome-coding-plan>
- **Creator identification requested by upstream license**: `mahonzhan@gmail.com`
- **License**: Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), [upstream LICENCE](https://github.com/mahonzhan/awesome-coding-plan/blob/main/LICENCE))
- **Role**: Rows marked `"ccBy": true` in `llm-pricing.jsonl` (such as `chatgpt_plus::gpt-5.6-sol`) incorporate historical subscription throughput measurements originating from `awesome-coding-plan`.
- **Modifications**: Upstream measurements were mapped to canonical model IDs and four-week monthly windows by `real-api-pricing`, and further scaled by MeetNewAI's fresh-3% cache-pool normalization (`src/lib/models/plan-value.ts` in MeetNewAI). Derived estimates are not endorsed by the upstream authors.

## 3. Explicit Exclusions

The following data shown on MeetNewAI's web pages is **intentionally excluded** from this public dataset:

- **Codex Radar (`codexradar.com` / `deng.codexradar.com`)**: Permission-only / attribution-only telemetry; not licensed for third-party redistribution.
- **《财经》 / Caijing / `163.com` rows**: No verified open-content redistribution license (`3` upstream rows excluded during ingestion).
- **Third-party benchmark leaderboards (`rap.configs` / `rap.boards`)**: Artificial Analysis, DeepSWE, Terminal-Bench, FrontierCS, and Arena leaderboard scores are omitted to avoid redistributing third-party benchmarks without verified MIT/CC-BY redistribution terms.
