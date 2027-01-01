---
name: excel-office
description: Create, inspect, and edit Excel workbooks with formulas, validation, charts, formatting, and verification for administrative and project tracking.
---

# Excel Office Work

Use this skill for administrative ledgers, action trackers, contract or asset registers, monthly reports, and data-quality checks.

## Structure

- Separate the workbook into an input area, calculation area, output or dashboard area, and instructions or legend.
- Mark editable cells consistently; avoid relying on color alone.
- Use one header row and avoid merged cells in data tables.
- Store dates as dates and numbers as numbers. Use explicit units in headers.
- Freeze panes, add filters, and protect formula cells when users will maintain the file.

## Formulas

- Prefer transparent formulas over pasted results.
- Use durable functions such as `SUMIFS`, `COUNTIFS`, `INDEX`, `MATCH`, `IFERROR`, `SUMPRODUCT`, and straightforward arithmetic.
- Do not rely on functions that the target spreadsheet application or recalculation engine cannot evaluate without checking compatibility.
- Check ranges after sorting, filtering, inserting rows, and copying formulas.
- A clean recalculation is not proof of correctness: verify at least two small examples manually.

## Validation and analysis

- Use data validation for controlled values such as status, owner, priority, and date.
- Add conditional formatting for exceptions that have a defined rule and threshold.
- For charts, state the metric, unit, period, source range, and whether larger or smaller is better.
- Check blank cells, duplicates, inconsistent text variants, impossible dates, negative quantities, and broken external links.

## Safety and delivery

- Keep a copy of the original workbook before editing.
- Preserve macros only when their source and business need are approved; never enable unknown macros.
- Do not include live credentials or private data in a shared copy.
- After writing formulas, recalculate with the target engine and check for `#REF!`, `#VALUE!`, `#NAME?`, `#DIV/0!`, and stale external links.
- Verify the print area, orientation, repeated header rows, and page breaks when the workbook will be printed or exported to PDF.

## Completion check

Run the Excel items in [检查清单](../../docs/检查清单.md) and document all hardcoded assumptions.

