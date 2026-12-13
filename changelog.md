# Changelog

All notable changes to this game ruleset are documented in this file.

The format follows a simple versioning scheme:

* **Major version (1.x)**: Core ruleset era
* **Minor version (+0.1)**: Rule additions, clarifications, or balance changes
* Versions are cumulative unless explicitly stated otherwise

---

## **v1.0 — Original Ruleset**

**Initial release**

| Unified Version | Timestamp / Date | Category / Artifact Type | Integrated Description & Milestones | Associated Prompt / Event |
| --- | --- | --- | --- | --- |
| **1.0** | 2024-05-21 / Nov 2, 2026 | HTML Code | Initial conversion of the user's text into the single-file *Trading Game: Forex Edition (USD/JPY)* HTML prototype. | *"convert this to HTML"* |
| **1.1** | 2024-05-21 / Nov 2, 2026 09:15 JST | HTML Code / Rule Mod | Basic Plus 1.1: Implemented the 22-day calendar, rules, trade log, vs GenAI, sliders, and Risk-On / Safe-Haven descriptions on Money Cards (2–10). | *"for the money cards, focus on the role of the currency as risk on/risk off..."* |
| **1.1.1** | 2024-05-21 / Nov 2, 2026 | HTML/JS Code | Introduced the *FOREX TRADER USD/JPY Macroeconomic FX Leverage Simulator* concept, Season Trading log, and live Total Position Size (Margin Exposure) display. | *"Season Trading log, a live Total Position Size (Margin Exposure) display"* |
| **1.2** | 2024-05-21 / Nov 2, 2026 09:22 JST | HTML/JS Code / Rule Mod | Added live Margin Exposure Box (25x calculation) and dynamic leveraged P&L calculations; patched `checkBankruptcy()` JS snippet to pause execution on liquidation. | *"can you show the margin amount being bet, not just the principal?"* / *"Why didn't the bankruptcy pop up appear?"* |
| **1.3** | 2024-05-21 / Nov 2, 2026 09:25 JST | HTML Code | Integrated a right-hand sidebar for Financial Times (FT) Currencies & Forex live RSS auto-fetch and clickable article links; integrated bankruptcy modal persistence fix. | *"i want to add an rss feed from the FT to the screen"* / *"can you update the html?"* |
| **1.4** | 2024-05-21 / Nov 2, 2026 09:30 JST | HTML/JS Code / Rule Mod | Added the Season Trade Log panel and toggleable "📖 Game Rules" modal; switched RSS feed to Google News via Apps Script and outlined multi-file decomposition (`index.html`, `style.css`, `game.js`). | *"Replaced with Google news feed via Apps Script"* / *"how would i split it in multiple files..."* |
| **1.5** | 2024-05-21 / Nov 2, 2026 09:39 JST | HTML/JS Code / Markdown Table | Replaced Apps Script dependency with browser-native `DOMParser` XML RSS feed workaround; generated initial prompt/modification tracker CSV and Markdown overview table. | *"Tried Google XML but doesn't work downloaded. Needs work around for RSS."* / *"Can you make a csv with all the prompts listed..."* |
| **1.6** | 2024-05-21 / Nov 2, 2026 10:05 JST | JS Bug-Fix | Added `resetPilesAfterRound()` helper function to reset active Bet and Collateral to 0 and synchronize remaining funds back into Uninvested Reserve each round. | *"Bug-fix when the result is published in the game, it doesn't seem to reflect in the total of the active bet + collateral buffer + univested reserve"* |
| **1.7** | 2024-06-03 08:43 UTC / Nov 2, 2026 10:15 JST | Markdown Table / HTML | Refined 3-pile cash synchronization and Google News XML integration; formatted functional change history into a clean Markdown table. | *"Same just tried Google news via XML"* / *"how many changes were made from the beginning state?"* |
| **1.8** | 2024-06-03 08:43 UTC / Nov 2, 2026 10:30 JST | HTML/CSS | Created a standalone HTML/CSS webpage for the version history while maintaining general layout and refining Google XML RSS parsing structure. | *"General layout kept"* |
| **1.9** | 2024-06-05 09:46 UTC / Nov 2, 2026 10:45 JST | Python/Pandas & HTML/JS | Generated CSV export for version history data and refined Google News XML parsing and `DOMParser` layout structure. | *"Refined Google News XML parsing and layout structure."* |
| **1.10** | 2024-06-10 09:39 UTC | Game Rules | Defined the core round sequence: Draw Event, Place Bets, Draw Money & Settle. | — |
| **1.11** | 2024-06-10 09:39 UTC | Markdown Table | Created a reference table for the "Payout Calculation & Example" section. | — |
| **1.12** | 2024-06-11 15:05 UTC | Game Rules | Refined the round structure, separating mechanics into two decks (Money Deck and Event Deck). | — |
| **1.13** | 2024-06-11 15:05 UTC | Markdown Table | Defined the specific roles of the Money Deck and Event Deck in a structured table. | — |
| **1.14** | 2024-06-11 15:51 UTC | Game Rules | Introduced the "3-Pile Capital Management System" and Liquidation rules. | — |
| **1.15** | 2024-06-12 08:31 UTC | Game Rules | Added the "Roll Over / Position-Carrying Mechanic" with a logic flowchart. | — |
| **1.16** | 2024-06-13 07:19 UTC | Game Rules | Added a "$5 cash rollover fee" to the position-carrying mechanic. | — |
| **1.17** | 2024-06-13 07:19 UTC | Markdown Table | Created a summary of settlement choices (Settle vs. Roll Over) in a table. | — |
| **1.18** | 2024-06-13 08:17 UTC | Game Log Entry | Provided a breakdown of major market-moving catalyst days per month. | — |
| **1.19** | 2024-06-24 12:45 UTC | HTML Code | Generated the complete, interactive Forex Trading Game (USD/JPY) web app incorporating the two-deck and 3-pile rules. | — |
| **1.20** | 2024-06-25 08:50 UTC | Game Log Entry | Wrote a step-by-step guide on how to run and play the game locally in Firefox. | — |
| **1.21** | 2024-07-10 15:07 UTC | HTML Code | Updated the web app code to add a live "Total Position Size (Margin Exposure)" display. | — |
| **1.22** | 2024-07-18 15:03 UTC | HTML Code | Integrated the live Financial Times (FT) RSS feed into the web app sidebar. | — |
| **1.23** | 2024-07-25 16:29 UTC | HTML Code | Corrected the HTML/JS structure and completed the core game logic. | — |
| **1.24** | 2024-07-31 08:45 UTC | HTML Code | Updated the web app code to include the Season Trade Log and Game Rules Modal. | — |
| **1.25** | 2024-07-31 08:51 UTC | HTML Code | Integrated the Google News RSS feed fetcher (Solution 1) into the final HTML. | — |
| **1.26** | 2024-07-31 08:55 UTC | HTML Code | Corrected the state-sync bug, added `resetPilesAfterRound()`, and fixed RSS parsing. | — |
| **1.27** | 2024-08-02 15:28 UTC | HTML Code | Implemented "True Position Rollover" logic, including fee deduction and compounding. | — |
| **2.0** | 2024-08-05 15:19 UTC / Nov 2, 2026 11:15 JST | HTML/JS Code / Rule Mod | Added Historical Date / Backtest Era Selector dropdown (July 2024 BoJ Intervention, April 2024 USD/JPY 160 Peak, Nov 2023 Soft Landing, Oct 2022 Intervention, March 2020 Pandemic Shock) and 22-day historical sequence generation. | *"Historical Backtest Era Selector..."* |
| **2.1** | 2024-08-06 15:42 UTC / Nov 2, 2026 11:00 JST | HTML/JS Code / Game Log | Added Live USD/JPY Spot Rate Tracker (e.g., `161.20 ¥`) on header badge and dynamic display/logging of specific historical dates and daily exchange rates inside each Season Trade Log row. | *"Live USD/JPY Spot Rate Tracker..."* |
| **2.2** | 2024-08-06 15:57 UTC | Markdown Table | Mapped game mechanics (3 Piles) to real-world FX terminology (Monex FX PLUS). | — |
| **2.3** | 2024-08-08 15:15 UTC | Game Log Entry | Recommended project directory structure for the modularized codebase. | — |
| **2.4** | 2024-08-08 16:38 UTC | HTML Code | Optimized the UI and layout for mobile device compatibility. | — |
| **2.5** | 2024-08-08 17:10 UTC | HTML Code | Generated the full, corrected, standalone HTML file with mobile responsiveness. | — |
| **2.6** | 2024-08-09 08:31 UTC | HTML Code | Integrated the Historical Date Selector and Trade Log into the clean HTML version. | — |
| **2.7** | 2024-08-13 16:01 UTC | Game Log Entry / JS Code | Diagnosed the math error in rolled-over winning trades and provided the specific JS fix for the rollover profit calculation. | — |
| **2.8** | 2024-08-13 16:36 UTC | JS Code | Provided the JS code fix for the rollover accumulator inside `resolveLossAction`. | — |
| **2.9** | 2024-08-14 16:34 UTC | JS Code | Provided the complete `if (playerWon)` settlement block. | — |
| **2.10** | 2024-08-16 09:53 UTC | JS Code | Provided the JS code block implementing the "Zero-Net-Profit Position Recovery Check." | — |
| **2.11** | 2024-08-16 10:02 UTC | HTML Code | Cleaned up HTML (removed obsolete backtest code, fixed syntax), updated UI polish, integrated Season Trade Log, and delivered production-ready rollover HTML. | — |
| **2.12** | 2024-08-20 15:31 UTC | Glossary | Created a comprehensive glossary of trading and simulation terms for the game. | — |
| **2.13** | 2024-08-21 09:30 UTC | HTML Code | Delivered the complete, corrected single-file HTML build (formerly labeled v2.8). | — |
| **2.14** | 2024-08-21 15:19 UTC | HTML Code | Generated the updated single-file HTML build featuring Settings & Win Target controls (formerly labeled v2.9). | — |
| **2.15** | 2024-08-22 15:28 UTC | HTML/JS Code / Game Log | Defined the Macro Economic Trading Calendar Event Card deck (J, Q, K, A), wrote JS display logic, and integrated the Macro Trading Calendar into the HTML build. | — |
| **2.16** | 2024-08-22 15:51 UTC | HTML Code | Generated the updated single-file HTML incorporating Risk-On/Risk-Off Money Cards (2–10). | — |
| **2.17** | 2024-08-23 09:21 UTC / Nov 2, 2026 12:15 JST | HTML/JS Code / Rule Mod | Fixed Bankruptcy Flow & Modal Persistence so reaching `$0` pauses the engine and displays the "Game Lost - Bankrupt!" modal with a "Reset & Try Again 🔄" button while keeping the Macro Trading Calendar intact. | *"Noticed a bug"* / *"Fixed Bankruptcy Flow & Modal Persistence..."* |
| **2.18** | Nov 2, 2026 11:30 JST | JS Engine | Added Seeded Era Sequence Generator using `cyrb128` and `sfc32` PRNG algorithms to procedurally generate deterministic 22-day sequences. | *"Seeded Era Sequence Generator..."* |
| **2.19** | Nov 2, 2026 12:00 JST | HTML/JS Code | Integrated `DOMParser` XML Feed with `allorigins` CORS proxy to format live article cards with timestamps and creator tags. | *"DOMParser XML Feed Integration..."* |
| **2.20** | 2024-08-26 08:50 UTC | JS/CSS/HTML Code | Provided full code for multi-file decomposition (`index.html`, `style.css`, `game.js`). | — |
| **2.21** | 2024-08-26 10:31 UTC / Nov 3, 2026 12:50 JST | Python/Pandas & JS Code | Generated Python tracking scripts for prompt/version history CSVs, created `forex_game_error_log.csv` generator, and added JS helper functions for error logging and CSV download. | *"Error Log CSV Generator"* / *"I have assigned a version to each file as follows..."* |
| **3.0** | 2024-08-26 16:55 UTC / Nov 3, 2026 13:00 JST | HTML/JS Code / Rule Mod | Introduced the **Automated Command Engine**, featuring a 5-Day Economic Calendar Outlook and a 5-Day Pre-Programmed Batch Command Order Matrix. | *"Automated Command Engine (5-Day Batch Strategy)"* |
| **3.1** | 2024-08-27 15:51 UTC / Nov 3, 2026 13:10 JST | HTML/JS Code | Fixed Settings Modal re-initialization bug and bounded multi-day batch execution loops to remaining season days. | *"Settings Modal & Multi-Day Dynamic Bounding Fix"* |
| **3.2** | 2024-08-27 16:03 UTC / Nov 3, 2026 13:15 JST | Python/Pandas & Markdown | Generated updated version history CSV (`forex_game_version_history_updated.csv`) and summary Markdown table covering all versions through 3.2. | *"starting from the beginning of this chat, can you make a csv file..."* |
| **3.3** | Nov 6, 2026 08:43 JST | Markdown Table | Converted the raw version check log into a structured 5-column Markdown table (`Features`, `Version`, `Check`, `Description`, `Prompt`). | *"convert this to markdown FeaturesVersionCheckDescriptionPrompt..."* |
| **3.4** | Nov 6, 2026 08:43 JST | HTML/CSS | Converted the version history Markdown table into a complete, styled standalone HTML webpage (`Trading Game Version History`). | *"convert to html"* |
| **3.5** | Nov 6, 2026 08:45 JST | Python/Pandas & Markdown | Generated `trading_game_code_snippets_history.csv` and accompanying Markdown table tracking code snippets across versions. | *"starting from the beginning of this chat, can you make a csv file with each of the code snippets created by Gemini..."* |
| **3.6** | Nov 29, 2026 19:07 JST | Markdown Table | Compiled the master Markdown table uniting all code snippets, rule modifications, game log updates, and tables across the entire conversation history. | *"Starting from the beginning of this chat, can you make a markdown table..."* |

---

