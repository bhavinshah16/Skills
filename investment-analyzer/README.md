# Investment Analyzer

A Claude skill that reads a deal document, such as a brochure or offering memorandum, calculates the key return metrics, scores them against benchmarks, and gives a BUY / NEGOTIATE / PASS recommendation.

## Deals it covers

- **NNN and commercial real estate:** retail, industrial, office
- **Residential real estate:** single-family and small multifamily rentals
- **Business acquisitions:** franchises, operating businesses, service companies

## What you get

- The assumptions used, marked as your input or a default
- Core metrics: NOI, cap rate, cash-on-cash return, DSCR, IRR, NPV and equity multiple
- Extra metrics by deal type, such as lease terms, gross rent multiplier, or EBITDA and SDE multiples
- A green / yellow / red scorecard, with key strengths and risks
- A verdict with the reasoning, including what would need to change if it says NEGOTIATE

## Installation

**Claude app:** download [`investment-analyzer.skill`](./investment-analyzer.skill) and upload it as a custom skill.

**Claude Code:** the `.skill` file is a zip archive. From this folder, run:

```bash
mkdir -p ~/.claude/skills
unzip investment-analyzer.skill -d ~/.claude/skills
```

## Usage

Attach a deal document, or paste in the numbers, and ask:

- "Analyze this investment"
- "Run the numbers on this NNN deal"
- "Re-run at 20% down and a 6.5% rate"
- "What price makes this a good deal?"

## Default assumptions

The skill uses these unless you give it your own:

| Parameter | Default |
|---|---|
| Down payment | 25% |
| Interest rate | 7.0% |
| Loan term and amortization | 25 years |
| Vacancy | 8% residential, 0% NNN |
| Holding period | 10 years |
| Annual rent growth | As stated in the document, otherwise 2% |
| NPV discount rate | 8% |

Check the results against the source documents before relying on them. The output is analysis, not financial advice.
