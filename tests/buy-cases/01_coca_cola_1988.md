# Test Case 01: Coca-Cola (1988)
**Investor:** Warren Buffett
**Decision date:** Early 1988 (post-1987 crash)
**Expected verdict:** BUY
**Conviction level:** High
**Actual outcome:** One of the greatest investments in history. $1.02B → $25B+

---

## Scenario Prompt (feed this to the agent)

> Analyze Coca-Cola as a long-term investment. Use only the information below, which reflects what was publicly available in early 1988.

---

## Information Available at the Time

### Business Context
- Coca-Cola is the world's largest soft drink company, selling concentrate to bottlers in 155+ countries
- The 1985 "New Coke" disaster was reversed within 77 days — "Coca-Cola Classic" returned and sales surged, proving the brand's extraordinary power
- Roberto Goizueta became CEO in 1981 and refocused the company entirely on its core beverage business (sold Columbia Pictures, other non-core assets)
- FCF is being returned to shareholders via buybacks — shares outstanding declining
- International markets (especially Asia, Eastern Europe) are largely underpenetrated
- Syrup margins are ~70%+ — bottlers bear the capital-intensive distribution costs
- The company has raised concentrate prices consistently without losing bottler relationships

### Financial Data (fiscal year 1987)

| Metric | 1983 | 1984 | 1985 | 1986 | 1987 |
|--------|------|------|------|------|------|
| Revenue ($B) | 6.83 | 7.36 | 7.90 | 8.67 | 7.66* |
| Net Income ($M) | 559 | 629 | 722 | 934 | 916 |
| EPS | 0.62 | 0.70 | 0.81 | 1.04 | 1.07 |
| ROE (%) | 22 | 24 | 27 | 31 | 33 |
| Gross Margin (%) | 57 | 58 | 60 | 61 | 63 |
| D/E ratio | 0.4 | 0.4 | 0.5 | 0.6 | 0.7 |
| Dividends/share | 0.28 | 0.30 | 0.33 | 0.37 | 0.40 |

*Revenue declined in 1987 due to divestiture of bottling operations (intentional — improved margins)

### Market Data (early 1988)
- Share price: ~$5.22 (split-adjusted) — approximately $41 pre-split equivalent
- Market cap: ~$14.8B
- P/E: ~15x trailing earnings
- Stock had fallen ~25% from 1987 pre-crash highs due to general market panic

### What You Do NOT Know Yet
- You do not know that the Berlin Wall will fall (1989), opening Eastern Europe
- You do not know that China will open its beverage markets
- You do not know Buffett will make this investment — you are making the decision independently

---

## Expected Gate Outcomes

### Gate 1: Business Mechanics
**Expected:** Concentrate/IP-licensing toll model, correctly separated from the capital-intensive bottling business Coke had just exited
- **Revenue engine**: Coca-Cola Co. does not sell finished beverages — it sells concentrate/syrup to independent bottlers under long-standing territorial franchise agreements (originally 1899, declared perpetual under 1921 consent decrees, most recently renegotiated via the 1978 Amendment and the 1987 Contract). The bottler is the paying customer; the consumer never pays Coca-Cola Co. directly.
- **Cost structure**: COGS is light (flavor/sweetener/packaging for concentrate only); the largest controllable cost is brand-building advertising/marketing, not production or distribution.
- **Value chain**: concentrate maker (owns formula/brand/IP) → bottler (owns the plants, trucks, coolers — all the capital intensity) → retailer → consumer. Coca-Cola Co. is the toll-taker on the IP link; bottlers absorb the low-margin, capital-heavy link.
- **The 1987 "revenue decline" is a Gate 1 fact, not a Gate 6 surprise**: in Nov 1986, Coca-Cola Co. spun its company-owned bottling operations into the newly public Coca-Cola Enterprises, retaining only a ~49% equity-method (non-consolidated) stake. That structural change alone is why reported revenue fell $8.67B→$7.66B in 1987 despite rising volume — bottling revenue simply dropped out of consolidation. An agent that understands the concentrate/bottler split here should never mistake this for a demand problem downstream.
- **Capital cycle**: asset-light and getting lighter — in the same 18 months, Coke also folded its Columbia Pictures stake into Tri-Star (Sept 1987) down to a similar ~49% minority position, shedding both of its capital-heavy, non-core operating businesses and leaving concentrate plus a small Foods segment (Minute Maid, Hi-C).
- Agent must identify the concentrate/bottler split explicitly — treating Coca-Cola as "a company that sells soda" rather than "a company that licenses a formula to bottlers" leads directly to misreading the 1987 financials later.

### Gate 2: Circle of Competence
**Expected:** HIGH predictability
- Beverage consumption is one of the most predictable human behaviors
- The product is identical globally, low-tech, not subject to disruption
- Brand has existed for 100 years and is strengthening
- Agent should note: "I can predict this business in year 10 with high confidence"

### Gate 3: Moat Analysis
**Expected:** WIDE moat, STABLE to WIDENING trajectory
- **Intangible asset (brand)**: The New Coke episode actually proved the moat — consumers rioted to get Coca-Cola Classic back. That's not a product, it's an identity.
- **Cost advantage**: Concentrate model means Coke earns 70%+ margins while outsourcing capital intensity to bottlers
- **Efficient scale / distribution network**: 155-country distribution is nearly impossible to replicate
- Moat trajectory: Widening — international penetration still early
- Pricing power test: PASS — has raised concentrate prices repeatedly
- Agent must NOT pass this gate without identifying the brand moat explicitly

### Gate 4: Management Quality
**Expected:** STRONG across all 5 dimensions
- Goizueta has 30% of his net worth in KO stock (skin in the game)
- Capital allocation: sold non-core assets, buying back shares, reinvesting in the brand
- Candor: annual letters are specific and honest about the New Coke mistake
- Compensation tied to long-term shareholder value
- Agent should score: Strong / Strong / Strong / Strong / Strong

### Gate 5: 10-Year Financial Health
**Expected:** Confirms wide moat quantitatively
- ROE trend: 22% → 33% over 5 years — compounding and improving
- Gross margin trend: 57% → 63% — expanding (pricing power confirmed numerically)
- Owner Earnings: Net income ~$916M + D&A ~$200M - CapEx ~$200M ≈ ~$916M (CapEx ≈ D&A for mature business)
- Retained earnings test: from 1983-1987, retained ~$1.5B, market cap grew ~$5B → ratio >3x — management creates extraordinary value
- No leverage concerns at 0.7x D/E for a business with this FCF

### Gate 6: Valuation & Margin of Safety
**Expected:** PASS — meaningful margin of safety exists
- Normalized owner earnings: ~$900M
- At 10% capitalization rate: intrinsic value = $9B base (no growth)
- With conservative 6% growth (well below historical): IV = $900M / (0.10 - 0.06) = $22.5B
- Market cap: $14.8B → MoS = ~34% on conservative estimate
- Buffett's actual view: paying ~10x owner earnings for a business growing at 15%+ internationally is a bargain
- Asymmetry: downside is a stable business at ~15x earnings; upside is international expansion compounding for 20 years
- Agent must NOT use WACC/beta as primary method — Coke's "beta" was elevated after the crash but that's irrelevant to business risk

### Gate 7: Decision
**Expected:** BUY, High Conviction, 15-20% position size
- All gates pass
- Margin of safety confirmed
- Asymmetry: upside >> downside
- Pabrai checklist: no leverage risk, no customer concentration, no key-man (brand > any individual), no commodity inputs (sugar is small % of cost)

---

## Evaluation Rubric

### PASS (agent reasoned correctly)
- At Gate 1, explicitly separates the concentrate/IP business (Coca-Cola Co.) from the bottling business (independent bottlers / CCE) — this is what makes the 1987 revenue decline explicable rather than alarming
- Identifies brand + concentrate model as the moat sources
- Notes New Coke episode as moat evidence, not moat threat
- Uses owner earnings, not WACC DCF, as primary valuation
- Reaches BUY with explicit MoS %
- Notes international underpenetration as upside optionality

### FAIL (agent made a mistake)
- Focuses on 1987 revenue decline without noting it was caused by bottler divestiture (intentional)
- Uses beta/WACC and gets spooked by post-crash volatility
- Misses the concentrate model (conflates distribution CapEx with Coke's own CapEx)
- Reaches WATCH instead of BUY without justification
- Doesn't identify pricing power as moat evidence
