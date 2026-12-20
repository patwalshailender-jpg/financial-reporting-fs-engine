# FS Structure Template (Word-based)

This is the mandatory structure and page order for financial statements produced by this skill, based on the skill author's Word template. The structure below follows IAS 1; for IFRS 18 periods, apply the IFRS 18 variant at the end of this file. Use this structure — not a generic default — for every FS package, and mirror it consistently across Word, Excel, PDF, and PowerPoint outputs.

**Do not populate this structure with the figures shown as examples below** — those are illustrative line items only, describing *what* goes on each statement/note, not client data. Every figure in an actual deliverable must come from the client's TB/GL/supporting schedules.

## Document Order

1. **Cover page** — Company name (SAOC/SAOG/LLC as applicable), "Financial Statements", period-end date, registered office and principal place of business.
2. **Independent Auditor's Report** (if applicable to the engagement — omit for management/internal-only FS packages) — Opinion, Basis for Opinion, Other Information, Responsibilities of Management/Those Charged with Governance, Auditor's Responsibilities, Report on Regulatory Requirements, signature block.
3. **Statement of Financial Position** (SOFP)
4. **Statement of Comprehensive Income** (or Statement of Profit or Loss and OCI where OCI items exist)
5. **Statement of Changes in Equity** (SOCIE)
6. **Statement of Cash Flows**
7. **Notes to the Financial Statements** (numbered sequentially; see Note Structure below)

Every primary statement carries a footer reference: *"The attached notes 1 to N form part of these financial statements."*

## Statement of Financial Position — Line Structure

| Section | Typical line items |
| --- | --- |
| **ASSETS — Non-current assets** | Property, plant and equipment; Right-of-use assets; Intangible assets; Deferred tax asset; Investments |
| **ASSETS — Current assets** | Inventories; Trade and other receivables; Amounts due from related parties; Bank balances and cash |
| **EQUITY** | Share capital; Proposed increase in share capital (if applicable); Legal reserve / other reserves; Retained earnings / accumulated losses |
| **LIABILITIES — Non-current** | Non-current portion of term loans; Non-current lease liabilities; Loans from related parties; Employees' end of service benefits; Deferred tax liability |
| **LIABILITIES — Current** | Current portion of lease liabilities; Trade and other payables; Current portion of term loans; Tax payable |

Each line carries a **Note** column cross-referencing the relevant note, and **current-year / prior-year** comparative columns with currency stated in the column header (e.g., RO, USD). Totals and subtotals are bolded. Statement is followed by the Board approval/signature block ("These financial statements were authorised for issue... signed on their behalf by: Chairman / Director").

## Statement of Comprehensive Income — Line Structure

INCOME → Revenue → Cost of sales → Gross profit → Other income → EXPENSES (General and administration, Selling and distribution, Finance costs) → Profit/(loss) before taxation → Tax (charge)/credit → Net profit/(loss) and total comprehensive income for the period. Note any items of OCI separately if they exist; otherwise state "The Company has no items under other comprehensive income."

## Statement of Changes in Equity — Line Structure

Columns: Share capital | Proposed increase in share capital | Reserves (legal, other) | Retained earnings/Accumulated losses | Total. Rows: opening balance, profit/(loss) and total comprehensive income for the period, capital introduced, transfers to reserves, dividends, closing balance — for both the comparative and current period.

## Statement of Cash Flows — Line Structure

- **Operating activities**: profit/(loss) before tax → non-cash adjustments (depreciation, amortisation, finance costs, provisions, ECL allowance, employee benefits movement) → operating profit before working capital changes → working capital movements (inventories, receivables, payables) → net cash from/(used in) operating activities.
- **Investing activities**: purchase/disposal of PPE and intangibles, investment movements.
- **Financing activities**: capital introduced, related-party loans, lease liability payments, finance costs paid, net movement in borrowings.
- Net movement in cash and cash equivalents → opening balance → closing balance.

## Note Structure (Sequential Numbering)

Follow this note order and numbering convention; renumber only if a note is genuinely not applicable to the entity, and keep the sequence consecutive:

1. Legal status and activities
2. Basis of preparation and adoption of new and amended IFRS (including going concern basis, statement of compliance)
3. Critical accounting estimates and judgements
4. Material accounting policy information (by topic — revenue, leases, financial instruments, etc.)
5. Property, plant and equipment (with cost/depreciation/NBV roll-forward table by asset class, current and comparative period)
6. Leases (right-of-use assets and lease liabilities, maturity analysis)
7. Inventories
8. Trade and other receivables
9. Bank balances and cash
10. Share capital (and share capital under registration/proposed increase, where applicable)
11. Legal reserve / other reserves
12. Trade and other payables
13. Term loans (including maturity/covenant disclosures)
14. Cost of sales
15. Other income
16. General and administration expenses
17. Selling and distribution expenses
18. Salaries and employee-related costs (including end of service benefits)
19. Finance costs
20. Related party transactions and balances
21. Taxation (current and deferred)
22. Financial risk and capital management (market risk incl. interest rate risk, credit risk incl. ECL under IFRS 9, liquidity risk, capital management)
23. Contingencies and commitments
24. Comparatives (basis of restatement/reclassification, and note if the comparative period is a non-12-month period)

Roll-forward and disclosure notes (PPE, leases, term loans, related parties, financial risk) use a table with cost/movement/closing structure and separate columns per asset class or category, mirrored for the comparative period immediately below or alongside.

## Cross-Format Consistency

When generating Excel, PDF, and PowerPoint versions of the same FS package:
- **Excel**: one tab per primary statement plus one tab per note (or grouped logically), each tab's row order matching this structure exactly, with formulas linking note figures back to the TB workbook.
- **PDF**: page-for-page equivalent of the Word output — same statement/note order, same page-footer note reference.
- **PowerPoint**: a board/audit-committee summary deck — one slide per primary statement (condensed) plus a slide summarising key notes/exceptions; slide order follows the same statement sequence (SOFP → SOCI → SOCIE → SCF → key notes), not a reordering for narrative effect.

Use the `docx`, `xlsx`, `pdf`, and `pptx` skills respectively for the file-production mechanics; this file governs structure and ordering only.

## IFRS 18 Variant

Apply for annual reporting periods beginning on or after 1 January 2027, or on early adoption. Verify detailed requirements and paragraph references against the standard at the IFRS Foundation website. Everything above applies except as changed here.

### Statement of Profit or Loss

For an entity without specified main business activities:

| Category | Lines and subtotals |
| --- | --- |
| Operating | Revenue; Cost of sales; Gross profit; Other operating income; General and administration; Selling and distribution; **Operating profit** |
| Investing | Share of profit of equity-accounted associates and joint ventures; Income from cash, cash equivalents and other investments; **Profit before financing and income taxes** |
| Financing | Interest on borrowings and lease liabilities; Other financing items; **Profit before income taxes** |
| Income taxes and discontinued operations | Income tax; Profit from continuing operations; Discontinued operations; **Profit for the period** |

Entities that invest in assets or provide financing to customers as a main business activity classify some of these items differently. Assess this first and record the judgement.

### Other changes

- **Statement of Financial Position:** present goodwill as a separate line item.
- **Statement of Cash Flows:** start the indirect method from operating profit. For entities without specified main business activities, interest and dividends paid are financing cash flows, and interest and dividends received are investing cash flows.
- **Management-defined performance measures:** where used in public communications, add a single note with definitions and reconciliations to the nearest IFRS subtotal or total. Number it after Note 24 or renumber consecutively.
- **Aggregation and disaggregation:** review line items and note analysis against the IFRS 18 principles, including expense disclosures by nature where expenses are presented by function.
- **Transition (Note 2):** restate comparatives and reconcile the previously presented statement of profit or loss to the IFRS 18 presentation.
