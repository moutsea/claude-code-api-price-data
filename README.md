# Claude Code API price data (December 2026)

Monthly snapshot of Code By AI (codebyai.net) model prices, API benchmarks and model rankings, published as CSV. This edition is **December 2026**.

Maintained by Code By AI.

## Files

| File | Contents |
|---|---|
| [data/prices-2026-12-15.csv](data/prices-2026-12-15.csv) | Payable prices in USD per 1M tokens (input, cache read, output) for every text model in the Code By AI catalog: 75 model IDs, 76 rows, because Claude Haiku 5.5 is priced in two prompt-length bands. |
| [data/benchmarks-2026-12-14_2026-12-20.csv](data/benchmarks-2026-12-14_2026-12-20.csv) | 7-day success rate for Claude Opus 5.5, Claude Sonnet 5.5 and Claude Fable 5.2, and median first byte for Claude Opus 5.5, window 2026-12-14–2026-12-20 UTC. Partial export: the full benchmarks table for this window has not been exported yet. |
| [data/rankings-2026-12-14_2026-12-20.csv](data/rankings-2026-12-14_2026-12-20.csv) | The same four values for the rankings window 2026-12-14–2026-12-20 UTC. Partial export: rank, billed calls and mean cost per call for this window are not included, and the full rankings table has not been exported yet. |

## Sources

- Prices: [https://www.codebyai.net/api/public/models](https://www.codebyai.net/api/public/models) (machine-readable catalog) and [https://www.codebyai.net/facts](https://www.codebyai.net/facts). Retrieved 2026-12-22; every row was checked against the /facts price table. The prices file keeps its original file-name label, and the retrieval date is recorded in its `retrieved_date` column.
- Benchmarks: [https://www.codebyai.net/benchmarks](https://www.codebyai.net/benchmarks). Success = clean 2xx / eligible requests; only cohorts with ≥50 samples from ≥5 accounts; window 2026-12-14–2026-12-20 UTC.
- Rankings: [https://www.codebyai.net/rankings](https://www.codebyai.net/rankings).

Price check on 2026-12-22 (USD per 1M tokens, input / output): Claude Haiku 4.5 $0.25 / $1.25, Claude Sonnet 4.6 $0.75 / $3.75, Claude Opus 5.5 $1.00 / $5.00, Claude Opus 4.6 $1.25 / $6.25.

## Updates

This dataset is updated once a month, on the 1st. Each monthly edition adds new dated CSV files and updates the month in this title.

## License

The data is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may copy, redistribute and adapt it, including commercially, as long as you give credit to Code By AI and link to this repository.

Suggested attribution: "Code By AI, Claude Code API price data (December 2026), https://github.com/moutsea/claude-code-api-price-data, CC BY 4.0".

A comparison of Claude Code API providers that uses this data: best-claude-code-api-alternatives-2026.
