# Financial Reporting FS Engine

A Claude plugin for accountants, financial controllers and auditors. It prepares and reviews **draft IFRS financial statements starting from a Trial Balance (TB)**.

## What it does
1. Scopes the engagement and validates the TB
2. Maps TB accounts to financial statement lines and notes
3. Proposes adjusting journal entries for review (never posts them unilaterally)
4. Covers consolidation and IFRS 1 first-time adoption where applicable
5. Prepares the primary statements, accounting policies and notes
6. Reconciles statements, notes, cash flow, equity, tax, consolidation and FX
7. Maintains audit-trail registers (mapping, AJE, judgement, estimate, disclosure checklist, exceptions)
8. Guides Excel, Word, PDF and PowerPoint outputs in one consistent structure

## Example prompts
> Prepare IFRS financial statements from this trial balance. Entity: LLC, year ended 31 December 2026, currency USD.

> Map this TB to FS lines and notes and list the open items.

## Statement structure
The skill follows the order in `skills/financial-reporting-fs-engine/templates/fs_structure_template.md` (24 notes). That template reflects a commercial company layout (for example SAOC, SAOG or LLC entity forms). Adapt it for other entity types.

## What it runs and connects to
This plugin contains one skill (instructions and a Markdown template). It includes no scripts, hooks, MCP servers or external dependencies, and the plugin itself stores and sends no data. Claude may use its own tools, such as web search to check standards on ifrs.org, and its spreadsheet, document, PDF and presentation skills to produce files, where these are available.

## Disclaimer
Outputs are **drafts** for review by qualified accounting professionals. They are not professional or audit advice. Verify every treatment and disclosure against the official standards at https://www.ifrs.org and applicable local regulation.

IFRS® is a trademark of the IFRS Foundation. This plugin is not affiliated with or endorsed by the IFRS Foundation or Anthropic.

## License
MIT. See LICENSE.
