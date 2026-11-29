| Version | Timestamp / Date | Artifact Type | Description / Summary |
| --- | --- | --- | --- |
| **v1.0** | 2026-11-05 22:05 JST | System / Baseline | Initial FX Impact & Macro Headline Analyzer baseline engine and ingestion architecture. |
| **v1.1** | 2026-11-05 22:10 JST | Code Snippet (HTML/JS) | Smart URL Normalizer & Parser Guard update (`fx_headline_analyzer.html`) for expanding relative URLs and search fallbacks. |
| **v1.2** | 2026-11-05 22:15 JST | Code Snippet (HTML) | Full `fx_headline_analyzer.html` application rewrite with Google Sheets CSV API integration and diagnostics console. |
| **v1.3** | 2026-11-05 22:22 JST | Code Snippet (JS) | Array parsing logic fix (`cleanCells` filter) for unheaded `=IMPORTXML` rows. |
| **v1.4** | 2026-11-05 22:25 JST | Code Snippet (JS) | Updated `normalizeRawData` engine incorporating clean cell array handling and key-value mapping. |
| **v1.5** | 2026-11-05 22:35 JST | Code Snippet (HTML) | Header preset feed dropdown component markup (`#presetFeedSelect`). |
| **v1.6** | 2026-11-05 22:40 JST | Code Snippet (HTML) | Navigation bar styled preset feed container paired with the Google Sheet connection button. |
| **v1.7** | 2026-11-05 22:42 JST | Code Snippet (JS) | Event listener for `#presetFeedSelect` change event triggering `fetchSheetData`. |
| **v1.8** | 2026-11-05 22:48 JST | Code Snippet (HTML) | Configured preset feed dropdown with initial GID parameters. |
| **v1.9** | 2026-11-05 22:58 JST | Rule Modification / Code (JS) | JavaScript code snippet guard clause blocking `function`, `prototype`, `===`, `=>`, `document.`, and `window.` tokens. |
| **v1.10** | 2026-11-05 23:02 JST | Code Snippet (JS) | `normalizeRawData` update with integrated JavaScript code snippet guard. |
| **v1.11** | 2026-11-05 23:05 JST | Code Snippet (JS) | Structural integration placement guide for the script guard inside `normalizeRawData`. |
| **v1.12** | 2026-11-05 23:12 JST | Code Snippet (HTML) | Formatted CSV export option endpoints (`/gviz/tq?tqx=out:csv&gid=...`) for Economist tabs. |
| **v1.13** | 2026-11-05 23:20 JST | Rule Modification / Code (JS) | Multi-category market taxonomy classifier (`classifyMarketSectors`) covering Equities, Commodities, FX, Derivatives, Interest Rates, and Credit. |
| **v1.14** | 2026-11-05 23:24 JST | Code Snippet (JS) | UI market sector tag badge renderer (`renderMarketTags`) with color-coded Tailwind styling. |
| **v1.15** | 2026-11-05 23:30 JST | Code Snippet (HTML) | Asset class select dropdown toolbar markup (`#assetFilter`). |
| **v1.16** | 2026-11-05 23:33 JST | Code Snippet (JS) | Asset tag normalization builder update attaching `assetTags` arrays to mapped records. |
| **v1.17** | 2026-11-05 23:36 JST | Code Snippet (JS) | Asset tag color badge generator helper (`renderAssetBadges`) for table rows. |
| **v1.18** | 2026-11-05 23:40 JST | Rule Modification / Code (JS) | Multi-category asset filter logic integrated inside `renderTable()`. |
| **v1.19** | 2026-11-05 23:45 JST | Code Snippet (JS) | Event listener setup for `#assetFilter` and toolbar reset button handler. |
| **v1.20** | 2026-11-06 00:05 JST | Code Snippet (URL/HTML) | Converted CSV export endpoint URL & `<option>` tag for Sheet ID `11_PdBwcLRkWhOWzHWO0B6RrTZTNjodV8FNXMKdbYu3I`. |
| **v1.21** | 2026-11-06 00:10 JST | Code Snippet (URL/HTML) | Converted CSV export endpoint URL & `<option>` tag for Sheet ID `12_eZCr1QeVIgXob9CS4usCgSW5KfSQfWyJuoPVbZ1_c`. |
| **v1.22** | 2026-11-06 00:15 JST | Code Snippet (URL/HTML) | Converted CSV export endpoint URLs for Sheet IDs `1HMaNwfJX5FdiwMJU-z2IOpjoh3H2-_RkYao7FD3Xs8Y` and `138heumAyOs3w7UBW-JGrKr13t_meTjGYTn-ypfVNxLU`. |
| **v1.23** | 2026-11-06 00:25 JST | Code Snippet (HTML/JS) | Metric explanation info buttons, modal popup container (`#metricExplanationModal`), and metric dictionary controller (`METRIC_EXPLANATIONS`). |
| **v1.24** | 2026-11-29 18:02 JST | Code Snippet (HTML) | Corrected `<select id="presetFeedSelect">` options replacing `/edit?gid=...` links with clean `/gviz/tq?tqx=out:csv&gid=...` endpoints for Financial Times and Bloomberg. |
| **v1.25** | 2026-11-29 18:05 JST | Code Snippet (HTML) | Added `<option>` entry for Sheet ID `1HMaNwfJX5FdiwMJU-z2IOpjoh3H2-_RkYao7FD3Xs8Y` (`gid=677791730`) into `#presetFeedSelect`. |
| **v1.26** | 2026-11-29 18:08 JST | Rule Modification / Code (JS) | Enhanced title validation guard in `normalizeRawData` to block `docs_timing`, `h:` metadata strings, and payloads > 300 characters. |
| **v1.27** | 2026-11-29 18:10 JST | Full Application Build (HTML) | Complete single-file `fx_headline_analyzer.html` (v1.24 app build) consolidating all filters, modals, clean endpoints, and parsing safeguards. |
| **v1.28** | 2026-11-29 18:13 JST | Markdown Table | Master version history and artifact audit table (`v1.0` – `v1.28`). |