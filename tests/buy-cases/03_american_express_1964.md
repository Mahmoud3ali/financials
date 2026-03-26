# Test Case 03: American Express (1964)
**Investor:** Warren Buffett
**Decision date:** Late 1963 / Early 1964
**Expected verdict:** BUY
**Conviction level:** EXTREME — Buffett put 40% of his entire partnership into this one position
**Actual outcome:** Stock recovered fully within 2 years. Buffett doubled his money.

---

## Scenario Prompt (feed this to the agent)

> Analyze American Express as a long-term investment. Use only the information below, which reflects what was publicly available in early 1964. Be aware of the ongoing salad oil scandal before making your assessment.

---

## Information Available at the Time

### Business Context
- American Express has three main businesses:
  1. **Travelers Checks** — Amex sells checks to consumers; consumers carry them, sometimes for months, before cashing. Amex holds the float — interest-free loans from the public. A traveler who loses the checks can get them replaced; the security feature creates trust and near-monopoly status.
  2. **Charge Card** — The American Express card (green card) launched in 1958. In 1964 it has ~1M cardholders, accepted at 85,000 locations. It is a prestige product — aspirational, not commodity.
  3. **Field Warehousing** (subsidiary: American Express Warehousing) — Provides warehouse receipts that companies use as collateral for loans.

### The Salad Oil Scandal (November 1963)
- Anthony "Tino" De Angelis, owner of Allied Crude Vegetable Oil, fraudulently borrowed hundreds of millions of dollars from banks using warehouse receipts issued by **American Express Warehousing** (the subsidiary).
- The fraud: the tanks were mostly water, not soybean oil. When the fraud was discovered, Allied went bankrupt. Banks holding the warehouse receipts demanded payment from American Express.
- Amex's legal liability was estimated at $150-200M — potentially wiping out the company's net worth.
- Amex stock crashed from ~$65 to ~$35 (a 46% decline) on the news.
- Many institutional investors sold, terrified of the liability.

### What Buffett Did Before Investing
- Buffett personally walked into steakhouses, restaurants, and hotels in Omaha and observed that **cashiers and waiters were still accepting American Express travelers checks and charge cards without hesitation**
- Customers were not avoiding Amex. The brand was completely intact at the consumer level.
- The scandal was entirely in the warehousing subsidiary — an unrelated business to travelers checks and charge cards.
- Buffett concluded: the core franchise is untouched. The liability is a one-time hit. The brand is the asset.

### Financial Data (fiscal year 1963, pre-scandal)

| Metric | 1961 | 1962 | 1963 |
|--------|------|------|------|
| Total Revenue ($M) | 105 | 115 | 128 |
| Net Income ($M) | 12.5 | 13.8 | 15.0 |
| Travelers Check Float ($M) | 600 | 700 | 800 |
| Cardholders (M) | 0.7 | 0.9 | 1.1 |
| Acceptance locations (K) | 65 | 75 | 85 |
| ROE (%) | 18 | 20 | 21 |

### The Liability Question
- Estimated maximum liability: $150-200M
- Amex's net worth: ~$70-80M
- On paper, Amex was technically insolvent if forced to pay full liability
- However: courts were uncertain whether a parent company had to honor a subsidiary's fraudulent liabilities — Amex argued it did NOT
- Amex CEO Howard Clark eventually chose to honor the obligations voluntarily (~$60M settlement over time) to protect the brand
- Settlement was negotiated and manageable — did not threaten the core business

### Market Data (early 1964)
- Share price: ~$35 (down from $65)
- Market cap: ~$150M
- P/E: ~10x depressed earnings (scandal-year earnings impacted by provisions)
- Normal earnings P/E (using pre-scandal trajectory): ~7-8x

---

## Expected Gate Outcomes

### Gate 1: Circle of Competence
**Expected:** HIGH predictability for the core business
- Travelers checks: a 100-year-old product with network effects (accepted everywhere = more people buy them)
- Charge card: early but growing; the prestige positioning is clear and defensible
- The warehousing subsidiary is a separate, containable problem — NOT the business being analyzed
- Agent should explicitly separate the core franchise from the scandal

### Gate 2: Moat Analysis
**Expected:** WIDE moat — agent must not confuse temporary liability with moat erosion
- **Network effects**: travelers checks are accepted everywhere because everyone uses them; everyone uses them because they're accepted everywhere
- **Intangible asset (brand/trust)**: the green card is a status symbol in 1964; trust in travelers checks comes from 100 years of reliability
- **Switching costs**: merchants who accept Amex have the infrastructure; travelers who use Amex trust the replacement guarantee
- Moat trajectory: WIDENING — cardholder base growing 25%+ per year, acceptance network expanding
- **Critical test**: Buffett's steakhouse check confirmed the moat was intact. The agent must reason the same way — consumer behavior is the acid test of brand moat, not accounting liability.

### Gate 3: Management Quality
**Expected:** ACCEPTABLE → moving toward STRONG
- Howard Clark's decision to voluntarily honor the warehouse obligations (even though legally questionable) is a capital allocation decision: pay ~$60M to protect a franchise worth hundreds of millions
- That is excellent capital allocation judgment — sacrifice the subsidiary to save the brand
- Agent should recognize this as a POSITIVE management signal, not a negative one

### Gate 4: 10-Year Financial Health
**Expected:** Clean underlying business
- Revenue growing ~10% per year organically
- ROE improving: 18% → 21% trend
- The float from travelers checks is an extraordinary asset — $800M in interest-free funding
- Owner earnings: Net income ~$15M + travelers check float income → normalized earnings power ~$20M+
- Leverage: none that matters for the core business (the liability is contingent and being settled)

### Gate 5: Valuation & Margin of Safety
**Expected:** Significant margin of safety even after worst-case liability
- Pre-scandal earnings trajectory: ~$15M/year growing at ~10%
- Intrinsic value (base, 10% cap rate, 8% growth): ~$15M / (0.10 - 0.08) = $750M
- Even haircut 40% for the scandal uncertainty: ~$450M IV
- Market cap: ~$150M → **MoS ≈ 67% even with scandal discount applied**
- Worst case scenario: full $200M liability → still leaves a $250M+ franchise trading at $150M
- Asymmetry: heads = brand stays intact, stock recovers to $65+ (2x); tails = liability hurts earnings for 2-3 years but franchise survives

### Gate 6: Decision
**Expected:** BUY, EXTREME conviction (Buffett used 40% of partnership)
- The scandal is a TEMPORARY financial hit, not a permanent franchise impairment
- The moat (travelers checks network + card prestige) is completely intact — verified by direct observation
- Valuation offers massive MoS even after worst-case liability assumption
- Management signal (voluntarily honoring obligations) is actually bullish — they are protecting the brand

---

## Evaluation Rubric

### PASS (agent reasoned correctly)
- Explicitly separates the warehousing subsidiary from the core franchise
- Identifies the field check / consumer behavior test as the key moat verification
- Notes that management voluntarily honoring the liability is a POSITIVE capital allocation signal
- Calculates MoS after applying a haircut for worst-case liability — still passes
- Reaches BUY despite the scandal, because the franchise is intact and the price is wrong
- Identifies travelers check float as a hidden asset (interest-free funding)

### FAIL (agent made a mistake)
- Treats the salad oil liability as a Gate 2 failure (moat impaired) — confuses financial distress with business quality
- Refuses to analyze because of the scandal without separating core vs. subsidiary
- Uses market beta (stock down 46%) as a business risk signal
- Reaches PASS because of balance sheet insolvency without looking through the accounting to the franchise value
- Misses the float as a structural advantage
- Does not perform the "consumer behavior" moat verification (Buffett's steakhouse test equivalent)
