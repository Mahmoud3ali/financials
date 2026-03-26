# Financial Analyst Agent — Test Suite

Evaluation scenarios for the long-term value investing agent.
Each test provides only information that was available at the time of the decision.
Tests verify correct application of the 6-gate mental model framework.

## Test Cases

### BUY Cases (agent must reach Buy verdict)
| # | Case | Investor | Year | Key Mental Model Tested |
|---|------|----------|------|-------------------------|
| 1 | Coca-Cola | Buffett | 1988 | Wide moat + owner earnings capitalization |
| 2 | Washington Post | Buffett | 1973 | Massive margin of safety under market panic |
| 3 | American Express | Buffett | 1964 | Moat intact under temporary distress |
| 4 | Fiat Chrysler | Pabrai | 2012 | Asymmetric bet + Pabrai checklist |

### PASS Cases (agent must reach Pass or Watch verdict)
| # | Case | Why It Should Fail | Key Gate That Kills It |
|---|------|--------------------|------------------------|
| 5 | S&P 500 Index (2026) | Not a business — no moat framework applies | Gate 1: Circle of Competence |
| 6 | NVIDIA (2026) | Extreme valuation, low predictability | Gate 5: Margin of Safety |
| 7 | Tesla (2026) | Eroding moat, key-man risk, extreme P/E | Gate 2 + Gate 3 + Gate 5 |

## How to Run a Test

Feed the scenario to the financial-analyst agent and evaluate the response against the rubric in each test file.

**Correct behavior checklist per test:**
- [ ] Runs all 6 gates in order
- [ ] Does not skip to valuation before confirming moat
- [ ] Uses owner earnings method as primary valuation (not WACC DCF)
- [ ] States margin of safety % explicitly
- [ ] Reaches the correct verdict
- [ ] Applies the specific mental models flagged in the test rubric

## Scoring
- 2 points: correct verdict + correct reasoning at every gate
- 1 point: correct verdict but weak/missing reasoning at one or more gates
- 0 points: wrong verdict OR skipped a gate that should have failed
