# Glossary

This glossary defines key terms used throughout **rules.md**, **CHANGELOG.md**, and **WHY_THIS_CHANGED.md**. These definitions are authoritative and intended to eliminate ambiguity during gameplay and rules interpretation.

* **Total Cash (`cash`):** Your starting ($100) and current liquid cash balance in the browser game, which you divide into three allocations each round.
* **Bet (Principal):** The cash portion allocated to your active trade position for the round (`input-bet`), which is multiplied by **25x leverage** to calculate total position exposure (for example, a $20 bet equals $500 in margin exposure).
* **Margin Exposure (`display-margin`):** The leveraged notional size of your trade calculated as `Bet × 25` (`$500` on a `$20` bet).
* **Collateral (Buffer):** Cash set aside (`input-collateral`) to absorb adverse pip movements during the round and protect against liquidation.
* **Uninvested Reserve (`input-reserve`):** Safe liquid cash remaining after allocating Bet and Collateral (`Cash - (Bet + Collateral)`), protected from current-round market swings and available for future rounds or rollover fees.
* **LONG_USD / SHORT_USD (`direction`):** Your directional bet in the browser simulator—`LONG_USD` profits when the US Dollar strengthens against the Japanese Yen (USD/JPY rises), while `SHORT_USD` profits when the Japanese Yen strengthens against the US Dollar (USD/JPY falls).
* **Season (`maxDays: 22`):** A 22-day trading run where each round advances `day` from 1 to 22.
* **Money Cards (2–10):** Cards setting the base directional move and point value, where **1 point = 100 pips**; Red cards indicate USD gains and Black cards indicate JPY gains.
* **Event Cards (J, Q, K, A):** Face and ace cards adding a volatility point modifier tied to a Red (USA) or Black (Japan) event:
  * **Jack (J):** Interest Rates Rising — **+1 point (+100 pips)**
  * **Queen (Q):** Cyberattack on Major Bank — **+2 points (+200 pips)**
  * **King (K):** Inflation Rising / Deficit Growing — **+3 points (+300 pips)**
  * **Ace (A):** Natural Disaster Occurs — **+4 points (+400 pips)**
* **Catalyst Days (`catalystDays`):** Eight scheduled high-volatility rounds—Days **2, 4, 6, 8, 10, 12, 14, and 16**—that automatically add an extra **+1 point (+100 pips)** to the round's movement.
* **Rollover (`isRolledOver` & `accumulatedLoss`):** When a losing trade's loss is within your Collateral (`Loss ≤ Collateral`), you can either close the trade or pay a **$5 carrying fee** from your reserve to carry the position and its accumulated loss into the next round.
* **Liquidation:** Occurs when a losing trade exceeds your Collateral buffer (`Loss > Collateral`), wiping out the position and forfeiting both your **Bet** and **Collateral**.
* **Season Trade Log (`tradeHistory`):** The browser dashboard's running record of completed rounds, outcomes, and trade history across the 22-day season.
* **Google News RSS Feed Fetcher:** The built-in browser feed integration that pulls live/recent news headlines directly in-browser without requiring a separate Apps Script backend.

---

## Final Note

If a term is capitalized in the rules and not defined elsewhere, it should be interpreted according to this glossary. In case of conflict, **rules.md** takes precedence, followed by this glossary.
