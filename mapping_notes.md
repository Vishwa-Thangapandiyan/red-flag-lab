# Mapping notes: Red Flag Lab

How every number in `financials.csv` is chosen. One section of definitions (true for every company), then one section per company with its labels and judgement calls.

Later, this file becomes the instructions for the extraction agent (roadmap steps 2–3), and `financials.csv` becomes the answer key to test it (step 6).

---

## General rules

1. **Numbers as first published.** Use the figures investors saw at the time, fake ones included. Never use restated numbers (avoids lookahead bias).
2. **Consolidated statements**, the whole group, for every company.
3. **One currency per company.** Don't convert. Ratios cancel units. Record it in the `currency` column.
4. **One accounting standard per company series.** Note which one (US GAAP, IFRS, Indian GAAP).
5. **Published formulas, same definition everywhere.** E.g. LVGI uses current liabilities + long-term debt only, not every liability.
6. **Count each item once.** If a deposit is already inside current assets, don't add it again.
7. **Write down every judgement call** in the company section below.

---

## Column definitions

| Column | Means | Common labels |
|---|---|---|
| `company` | Company name | — |
| `year` | Fiscal year end (March 31 of that year) | — |
| `currency` | Units of every number in the row | e.g. US$ millions, Rs. millions |
| `revenue` | Everything sold this year | Total revenues, Revenues, Net sales, Total income |
| `cogs` | Cost of **making** what was sold | Cost of revenues, Cost of sales, Cost of services |
| `sga` | Cost of **running** the business | Selling, general and administrative expenses; or Selling and marketing **+** General and administrative (add them) |
| `receivables` | Money customers still owe | Accounts receivable (net), Trade receivables, Sundry debtors |
| `current_assets` | Everything that turns into cash within a year | Total current assets |
| `ppe_net` | Physical things the company **uses**, after depreciation | Property, plant and equipment (net); Premises and equipment, net; Fixed assets; Net block |
| `bank_deposits_noncurrent` | Bank money locked **more than a year**, listed outside current assets. **0 if none or if already inside current assets** | Investments in bank deposits (non-current), Long-term deposits |
| `total_assets` | Everything the company owns | Total assets |
| `current_liabilities` | Everything due within a year | Total current liabilities |
| `long_term_debt` | Borrowed money due after a year | Long-term debt (excluding current portion), Long-term borrowings, Loans |
| `depreciation` | Wear on **equipment only** for the year | Note on property/equipment: "Depreciation expense…". Fallback: cash flow line "Depreciation and amortization" |
| `net_income` | Final profit after everything | Net income, Net profit, Profit after tax (PAT) |
| `cfo` | Cash in − cash out from running the business | Net cash provided by / from operating activities |

---

## Checks (later: code the agent must pass)

- Balance sheet balances: total assets = total liabilities + equity.
- Subtotals add up: current assets lines sum to total current assets.
- Every ratio for every company matches the hand-entered values in `financials.csv`.
- If unsure about a label → flag it for a human instead of guessing.

---

## Satyam Computer Services

- **Source:** Form 20-F, FY2008 (also has FY2007 comparatives) — https://sec.gov/Archives/edgar/data/1106056/000114554908001441/u93288e20vf.htm
- **Standard:** US GAAP · **Currency:** US$ millions · Consolidated
- **Years entered:** 2007, 2008

| Column | Label in the filing | Note |
|---|---|---|
| `revenue` | Total revenues | Selected Financial Data |
| `cogs` | Cost of revenues | Selected Financial Data |
| `sga` | Selling, general and administrative expenses | Single line |
| `receivables` | Accounts receivable, net of allowance for doubtful debts | Balance sheet |
| `ppe_net` | Premises and equipment, net | Different name for PP&E |
| `bank_deposits_noncurrent` | Investments in bank deposits | 2007: 767.6, listed below total current assets. 2008: 0, because that year's 826.7 sits **above** the line, inside current assets |
| `depreciation` | Note 7 "Premises and Equipment": "Depreciation expense amounted to…" | Used 39.7 / 32.4, not the cash flow line (41.5 / 33.6), which includes amortization |
| `long_term_debt` | Long-term debt (excluding current portion) | Retirement benefits and deferred tax not included (published LVGI formula) |
| `cfo` | Net cash provided by operating activities | Cash flow statement |

**Findings worth remembering:**
- FY2008 M-score = −1.89 → **not flagged** at −1.78. GMI, DSRI and TATA stayed quiet: the fraud turned fake bills into fake "paid" cash.
- DEPI 1.15 flagged, but about half of equipment was assets under construction (not depreciated yet): likely an innocent reason.
- Bank deposits moved from non-current (2007) to current (2008), so working capital jumped 609 → 1,862 and the Z-score looks safer.

---

## Infosys

- **Source:** Form 20-F, FY2008 — https://www.sec.gov/Archives/edgar/data/1067491/000106749108000015/form20f.htm
- **Standard:** · **Currency:** · Consolidated
- **Years entered:**

| Column | Label in the filing | Note |
|---|---|---|
| | | |

---

## Wipro

- **Source:** Form 20-F, FY2008 — https://sec.gov/Archives/edgar/data/1123799/000095013408010518/f41205e20vf.htm
- **Standard:** · **Currency:** · Consolidated
- **Years entered:**

| Column | Label in the filing | Note |
|---|---|---|
| | | |
