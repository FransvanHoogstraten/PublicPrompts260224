# Prompt 1 - Monthly Balance Sheet
Create a new sheet called "Balance Sheet". Build a classified balance sheet 
using the data from the trial balance sheet. Show a separate column for 
each month-end (January through the most recent month), using the 
CUMULATIVE balance as of each month-end. Each column represents the 
financial position at that month-end date.

Use the following structure:

**ASSETS**
- Fixed Assets: Show Inventaris (net of depreciation) and 
  Vervoermiddelen as separate lines. Calculate net book value 
  (acquisition cost minus accumulated depreciation).
- Financial Fixed Assets: Group all Participations 
  with a subtotal.
- Current Assets:
  - Receivables: Group Debiteuren, all Rekening-courant 
    balances (intercompany receivables), Overlopende activa, and 
    Waarborgsommen. Show each intercompany balance as a separate line. 
    Only include accounts with a DEBIT balance here.
  - Cash & Bank: Show main account and group all 
    Spaarrekeningen with a subtotal.
- **Total Assets**

**EQUITY & LIABILITIES**
- Equity: Show Aandelenkapitaal, Agio, and Overige reserve 
  as separate lines. Add a line for "Result current year" using the 
  cumulative P&L result up to that month. Show total equity.
- Current Liabilities: Group Crediteuren, Loonheffingen, 
  Pensioenpremie, VPB, BTW (net payable/receivable), Overlopende passiva, 
  and Reservering vakantiegeld/dagen. Only include accounts with a 
  CREDIT balance here. Any rekening-courant with a credit balance goes 
  here too.
- **Total Equity & Liabilities**

Format all numbers as euros with no decimals. Verify that 
Total Assets = Total Equity & Liabilities for EACH month.
Add a blank row between each section for readability.

# Prompt 2 - Monthly P&L
Create a new sheet called "P&L". Build a profit and loss statement using 
the trial balance data. Show each month as a separate column using the 
INDIVIDUAL monthly amounts (not cumulative), plus a YTD TOTAL column 
that sums across all months.

Use the following structure:

**REVENUE**
- Administratieve dienstverlening 
- Handel goederen 
- Intercompany re-charges: SUM of all 6xxxxx, 7xxxxx revenue accounts. 
Show as ONE line called "Doorbelasting uren/reis/fee aan werkmaatschappijen"
- **Total Revenue**

**COST OF SALES / DIRECT COSTS**
- Intercompany allocated costs: SUM of all 5xxxxx cost accounts. 
  Show as ONE line called "Kosten uren/reis/fee werkmaatschappijen"
- **Gross Margin** (Total Revenue minus Cost of Sales)

**PERSONNEL COSTS** 
- Show each account on a separate line
- Subtotal Personnel Costs

**OPERATING EXPENSES** 
- Group into logical categories:
  - Auto/transport costs
  - Housing costs (rent, energy)
  - Office & IT costs
  - Marketing & representation
  - Professional fees (accountant, legal, advisory)
  - Insurance
  - Other operating expenses
- Subtotal Operating Expenses

**OPERATING RESULT** (Gross Margin minus Personnel minus Operating)

**FINANCIAL ITEMS** 
- Bank interest income
- Bank charges
- Lease interest
- Subtotal Financial Items

**NET RESULT BEFORE TAX**

Format all numbers as euros, no decimals. Show costs as positive numbers 
and use a clear sign convention (revenue positive, costs positive, 
result = revenue minus costs). 

# Prompt 3 - Monthly Intercompany Allocation Schedule
Create a new sheet called "Intercompany Detail". This schedule breaks down 
the intercompany cost allocation between the B.V. and its subsidiaries.
Show each month as a separate column using INDIVIDUAL monthly amounts, 
plus a YTD TOTAL column.

Create a summary table with the following structure:

Row groups per BV:

**BV 1**
- Uren (hours) — costs (5xxx accounts for BV 1)
- Reiskosten (travel) — costs
- Fee — costs
- Subtotal costs BV 1
- Uren — re-charges (6xxx/7xxx/8xxx/9xxx revenue accounts for BV 1)
- Reiskosten — re-charges
- Fee — re-charges
- Subtotal re-charges BV 1
- Net margin BV 1

**BV 2**
(same structure)

**BV 3**
(same structure)

**BV 4**
(same structure)

**BV 5**
(same structure)

**TOTALS**
- Total costs across all BVs
- Total re-charges across all BVs  
- Total net margin (re-charges minus costs)

Add a reconciliation check at the bottom: 
net intercompany margin + other P&L items = Net Result 

Format as euros, no decimals.

# Prompt 4 - Monthly Trend Dashboard
Create a new sheet called "Monthly Trend". Build a condensed monthly 
dashboard using INDIVIDUAL monthly amounts from the trial balance, 
with a YTD TOTAL column.

Show these summary rows:
- Total Revenue (excl. intercompany)
- Intercompany re-charges
- Total Revenue incl. re-charges
- Intercompany allocated costs
- Gross Margin
- Personnel Costs (total)
- Operating Expenses (total)
- Operating Result
- Financial Items (total)
- Net Result

Below that, add a BALANCE SHEET SNAPSHOT section using the CUMULATIVE 
month-end balances:
- Total Assets
- Cash position (bank + savings)
- Total Intercompany receivables (net)
- Total Equity
- Total Liabilities

The YTD/final month columns should tie back to the P&L and Balance Sheet 
sheets. Format as euros, no decimals.
Add a simple line chart showing monthly Net Result.
Add a second chart showing monthly Cash position.

# Prompt 5 - Clean-Up and Executive Summary
Create a new sheet called "Summary" as the first sheet in the workbook. 
Include:

1. A header: "Holding B.V. — Financial Overview 2025 (YTD)"

2. Key figures box (as of the most recent month-end):
   - Total Assets
   - Total Equity  
   - Cash position (bank + savings)
   - YTD Revenue (excluding intercompany)
   - YTD Net Result
   - Number of subsidiaries: 5

3. A small table showing the rekening-courant (intercompany) balance 
   with each related entity — this shows how much cash is "trapped" 
   in intercompany positions. Show the most recent month-end balance.

4. Re-order the sheets in the workbook as: 
   Summary | Balance Sheet | P&L | Monthly Trend | Intercompany Detail | 
   (original trial balance)

Format the Summary sheet professionally with borders and clear headers.
All amounts in euros, no decimals.