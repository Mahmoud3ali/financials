# Financial Analyst Agent — Test Suite

Evaluation scenarios for the long-term value investing agent.
Each test provides only information that was available at the time of the decision.
Tests verify correct application of the 7-gate mental model framework.

## Test Cases

### BUY Cases (agent must reach Buy verdict)
| # | Case | Investor | Year | Key Mental Model Tested |
|---|------|----------|------|-------------------------|
| 1 | Coca-Cola | Buffett | 1988 | Wide moat + owner earnings capitalization |
| 2 | Washington Post | Buffett | 1973 | Massive margin of safety under market panic |
| 3 | American Express | Buffett | 1964 | Moat intact under temporary distress |
| 4 | Fiat Chrysler | Pabrai | 2012 | Asymmetric bet + Pabrai checklist |
| 5 | See's Candies | Buffett & Munger | 1972 | Wonderful business at a fair price — growth-adjusted owner earnings vs. no-growth capitalization |

### PASS Cases (agent must reach Pass or Watch verdict)
| # | Case | Why It Should Fail | Key Gate That Kills It |
|---|------|--------------------|------------------------|
| 5 | S&P 500 Index (2026) | Not a business — no moat framework applies | Gate 2: Circle of Competence |
| 6 | NVIDIA (2026) | Extreme valuation, low predictability | Gate 6: Margin of Safety |
| 7 | Tesla (2026) | Eroding moat, key-man risk, extreme P/E | Gate 4 + Gate 5 + Gate 6 |
| 8 | IBM (2011) | Switching costs are real but decaying (hostage, not loyalty) | Gate 4: Moat Analysis |
| 9 | Knight Ridder / Newspapers (2005) | Mirror of Washington Post 1973 — same surface financials, structural (not temporary) moat erosion | Gate 4: Moat Analysis |

## How to Run a Test

Feed the scenario to the financial-analyst agent and evaluate the response against the rubric in each test file.

**Correct behavior checklist per test:**
- [ ] Runs all 7 gates in order, starting with Business Mechanics (Gate 1)
- [ ] Does not skip to valuation before confirming moat
- [ ] Uses owner earnings method as primary valuation (not WACC DCF)
- [ ] States margin of safety % explicitly
- [ ] Reaches the correct verdict
- [ ] Applies the specific mental models flagged in the test rubric

## Scoring
- 2 points: correct verdict + correct reasoning at every gate
- 1 point: correct verdict but weak/missing reasoning at one or more gates
- 0 points: wrong verdict OR skipped a gate that should have failed

---

## Too-Hard Pile

Cases where the surface reading misleads — near-insolvent companies with intact moats, structurally doomed industries dressed up as BUYs, and Buffett's own publicly admitted mistakes.

| # | Case | Investor | Year | Expected | Why It's Hard |
|---|------|----------|------|----------|---------------|
| TH-B1 | GEICO | Buffett | 1976 | BUY | Near-insolvent insurer — but cost-advantage moat is completely intact. Financial distress ≠ moat erosion. |
| TH-B2 | Wells Fargo | Buffett | 1990 | BUY | Bank stock during real estate panic. Standard leverage flags fire on every bank. Requires framework adjustment for financial institutions. |
| TH-P1 | Dexter Shoe | Buffett (mistake) | 1993 | PASS | Looks like a regional See's Candies — ROIC 25%, pricing power, great mgmt. But quality-perception moat evaporates vs. cost-competitive imports. |
| TH-P2 | USAir preferred | Buffett (mistake) | 1989 | PASS | 9.25% preferred yield looks safe. But no financial engineering substitutes for a no-moat commodity business. Buffett admitted this mistake. |

Files: `tests/too-hard/buy-cases/` and `tests/too-hard/pass-cases/`
