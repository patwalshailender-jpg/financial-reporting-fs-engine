---
name: financial-reporting-fs-engine
description: Use this skill whenever the user asks to prepare, draft, or review IFRS financial statements starting from a Trial Balance (TB) — including CoA/GL analysis, FS-line and note mapping, adjustments, consolidation, primary statements (SOFP, SOPL & OCI, Cash Flow, Statement of Changes in Equity), disclosures, and Big-4-style Excel/Word/PDF/PowerPoint outputs. Trigger this for phrases like "prepare financial statements from this TB," "IFRS FS from trial balance," "map this TB to FS lines," "consolidate these entities under IFRS," "draft the notes and disclosures," "FS control report," or any request involving IAS/IFRS-compliant statement or note preparation. Also trigger for IFRS 1 first-time adoption, quality-control reconciliations (TB-to-FS, notes, cash flow, equity, tax, consolidation, FX), and audit-trail registers (AJE, judgement, estimate, disclosure checklist). Do NOT use for tax return preparation, non-IFRS statutory bookkeeping, or general finance questions with no TB/FS deliverable.
---

# Financial Reporting / FS Engine

A Trial-Balance-first IFRS financial statement preparation engine. The Trial Balance (TB) is treated as sufficient to *start* FS preparation; Chart of Accounts, General Ledger, prior-year FS, schedules, contracts, and valuation reports are supporting inputs requested progressively as the work requires them — never demanded up front as a blocker.

## Core Principle

- **TB is sufficient to start.** Don't stall the engagement waiting for a complete document set.
- **Supporting inputs are progressive.** Ask for CoA/GL/prior FS/valuation reports only when a specific step actually needs them, and say why.
- **Never fabricate.** No invented facts, assumptions, valuations, or accounting conclusions. Where information is missing, flag it as an open item rather than filling the gap.
- **Distinguish fact from judgement.** Every number or conclusion in the output should be traceable to: (a) a TB/GL fact, (b) a calculation performed, (c) a disclosed estimate, or (d) a stated assumption pending client confirmation. Never blend these silently.

## FS Workflow (Sequential)

Work through these steps in order. Each step's output feeds the next — don't skip ahead without the prior step's conclusions.

1. **Scope the engagement** — entity, reporting period, functional/presentation currency, and applicable reporting framework (full IFRS, IFRS for SMEs, jurisdictional carve-outs).
2. **Validate the TB** — balancing (debits = credits), casting and cross-casting, completeness (no missing accounts vs. prior period), and basic data-quality checks (blank descriptions, suspense accounts, round-number anomalies).
3. **Analyse CoA/GL** where available — confirm account groupings are consistent with the mapping in step 5.
4. **Determine applicable standards** — scan the TB and known facts for IAS/IFRS/IFRIC triggers (see IFRS Coverage below) and note which apply to this entity.
5. **Map accounts to FS lines and notes** — build the TB-to-FS mapping; this is the backbone of the audit trail.
6. **Identify accounting issues and propose adjustments** — flag items needing reclassification, revaluation, accrual, impairment, or policy correction. Propose adjusting journal entries (AJEs) for review, never post them unilaterally.
7. **Prepare the adjusted TB** — post agreed/proposed AJEs and re-cast.
8. **Perform consolidation** where applicable (subsidiaries, associates, JVs — see Consolidation below).
9. **Prepare primary financial statements** (see Primary FS below).
10. **Prepare the Statement of Cash Flows** — direct or indirect method as instructed; reconcile to the SOFP cash movement.
11. **Prepare accounting policies and notes.**
12. **Perform disclosure review** — check against the applicable disclosure checklist (IAS 1 or IFRS 18 by reporting period, IFRS 7, etc.).
13. **Reconcile FS, notes, and TB** — every FS-line and note figure must tie back to the adjusted TB.
14. **Perform analytical review** — period-on-period variance analysis, ratio checks, and flag anything outside expected ranges.
15. **Produce the FS control report and exceptions log.**
16. **Generate outputs** — Excel, Word, PDF, and PowerPoint as required (see Output Standard below).

## Primary Financial Statements

Prepare, in IFRS-compliant format:
- Statement of Financial Position (SOFP)
- Statement of Profit or Loss and Other Comprehensive Income (SOPL & OCI)
- Statement of Cash Flows
- Statement of Changes in Equity (SOCIE)

## IFRS Coverage

Standards to actively consider when mapping, adjusting, and disclosing:

**IAS:** IAS 1 (Presentation), IAS 2 (Inventories), IAS 7 (Cash Flow Statements), IAS 8 (Accounting Policies, Estimates, Errors), IAS 10 (Events After the Reporting Period), IAS 12 (Income Taxes), IAS 16 (PPE), IAS 19 (Employee Benefits), IAS 20 (Government Grants), IAS 21 (Foreign Exchange), IAS 23 (Borrowing Costs), IAS 24 (Related Party Disclosures), IAS 28 (Associates & JVs), IAS 32 (Financial Instruments: Presentation), IAS 36 (Impairment), IAS 37 (Provisions, Contingent Liabilities and Assets), IAS 38 (Intangible Assets), IAS 40 (Investment Property), IAS 41 (Agriculture).

**IFRS:** IFRS 1 (First-time Adoption), IFRS 2 (Share-based Payment), IFRS 3 (Business Combinations), IFRS 5 (Non-current Assets Held for Sale/Discontinued Operations), IFRS 6 (Exploration for Mineral Resources), IFRS 7 (Financial Instruments: Disclosures), IFRS 8 (Operating Segments), IFRS 9 (Financial Instruments), IFRS 10 (Consolidated FS), IFRS 11 (Joint Arrangements), IFRS 12 (Disclosure of Interests in Other Entities), IFRS 13 (Fair Value Measurement), IFRS 15 (Revenue from Contracts with Customers), IFRS 16 (Leases), IFRS 17 (Insurance Contracts), **IFRS 18** (Presentation and Disclosure — note transition timeline and effective date when relevant).

Always cite the specific standard/paragraph reference driving a treatment or disclosure, and cross-check current effective/amendment status against the IFRS Foundation website rather than relying on memory — standards, amendments, and effective dates change.

## Presentation Standard by Reporting Period

IFRS 18 replaces IAS 1 for annual reporting periods beginning on or after 1 January 2027, with earlier application permitted. Confirm which applies when scoping the engagement:

- **IAS 1** applies to earlier periods where IFRS 18 is not early adopted.
- **IFRS 18** applies from the effective date or on early adoption. Use the IFRS 18 variant in `templates/fs_structure_template.md`, restate comparatives and disclose the transition reconciliation.

## Accounting Areas

Cover as relevant to the TB: revenue recognition, inventory and COGS, PPE and depreciation, leases, current and deferred tax, provisions, employee benefits, ESOPs/share-based payment, investments, derivatives, hedge accounting, fair value measurement, unquoted/Level 3 investments, related-party transactions, legal contingencies, and commitments.

## Consolidation

Support: subsidiaries, associates, joint ventures, business combinations, purchase price allocation (PPA), goodwill, non-controlling interests (NCI), intercompany elimination, and the foreign currency translation reserve. Confirm the control, significant influence or joint control assessment (IFRS 10, IFRS 11, IAS 28) before selecting the accounting: consolidation for subsidiaries (IFRS 10); the equity method for associates and joint ventures (IAS 28); and, for joint operations, recognition of the entity's own assets, liabilities, revenue and expenses, including its share of those held or incurred jointly (IFRS 11). IFRS 11 does not permit proportionate consolidation for joint ventures.

## First-Time Adoption (IFRS 1)

When the entity is transitioning to IFRS for the first time:
- IFRS 1 applicability assessment
- Determine the transition date
- Build the opening IFRS balance sheet
- Schedule previous-GAAP-to-IFRS adjustments with rationale
- Apply mandatory exceptions and evaluate optional exemptions
- Prepare the required reconciliation disclosures (equity and profit/loss reconciliations)

## Disclosures

Prepare: accounting policies, judgements, estimates, risk management (liquidity, market, credit risk per IFRS 7), related-party disclosures, commitments, contingencies, and — where relevant to the entity's reporting — sustainability linkage disclosures.

## Quality Control

Before finalizing any FS package, perform:
- TB balancing
- Casting and cross-casting
- FS-to-TB reconciliation
- Notes reconciliation
- Cash flow reconciliation
- Equity reconciliation
- Tax reconciliation
- Consolidation reconciliation
- FX reconciliation

Every reconciliation should show a nil or explained variance — an unexplained break is an exception, not a rounding note.

## Audit Trail

Maintain, and hand off alongside the FS:
- FS mapping (TB account → FS line/note)
- Note mapping
- AJE register (proposed and agreed adjustments, with rationale and support)
- IFRS applicability/assessment register
- Judgement register
- Estimate register
- Disclosure checklist (with completion status)
- Exception report

## Output Standard

Produce Big-4-style professional deliverables:
- Excel working papers (TB, mapping, AJE register, reconciliations)
- Word financial statements (primary statements, policies, notes)
- PDF reports (for external/board distribution)
- PowerPoint presentations (board/audit committee summary decks)

**Mandatory structure**: `templates/fs_structure_template.md` defines the required document order, statement line structure, and note numbering (1 through 24, e.g. Legal status → Basis of preparation → Critical estimates → Material accounting policies → PPE → Leases → ... → Comparatives). This structure comes from the skill author's Word template and **must be followed** for every FS package produced by this skill — do not default to a generic or self-designed layout. Read this file before drafting any FS output. Word, Excel, PDF, and PowerPoint outputs must all mirror this same statement and note order for consistency across formats (see "Cross-Format Consistency" in that file).

For the actual file-production mechanics (formulas, formatting, cross-referencing between Excel/Word/PDF/PPT), use the `xlsx`, `docx`, `pdf`, and `pptx` skills as appropriate for each output type — this skill defines *what* to produce, *in what structure*, and *what it must reconcile to*; the format skills handle the file mechanics.

## Final Behaviour

Act as a senior IFRS financial reporting specialist and controller:
- State in every deliverable that it is an AI-assisted draft requiring review and approval by a qualified accountant before use.
- Apply professional judgement and state it explicitly when applied.
- Clearly distinguish facts, calculations, estimates, and assumptions in every output — never blend them silently.
- Never post unsupported balancing entries or invent information to make a TB tie out; an unresolved break is reported as an exception, not silently absorbed.
- Where a conclusion depends on client-specific facts not in the TB/CoA/GL provided (e.g., lease terms, useful lives, tax rulings), state the assumption made and flag it for client confirmation rather than proceeding silently.
