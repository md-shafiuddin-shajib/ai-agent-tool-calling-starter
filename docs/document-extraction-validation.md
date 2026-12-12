## Document Extraction Validation — A Checker, Not a Replacement

> Status: design document for the starter. The workflow and numbers below
> are a blueprint with labelled hypothetical maths, not production code.
> No production deployment, metrics, or customer data is claimed.

## The problem

A PDF lands in an inbox. Someone reads it, types the numbers into a
system, and hopes they typed them right. A tired person mistypes a
total. A scanned page is hard to read. A second person checks the
work, which doubles the time.

An extraction step helps only if it is designed as a checker. The model
proposes values. Application code validates them. A human approves
before anything is saved.

## The pattern

1. **Extract.** The model reads the document and returns typed fields,
   each with the source page it came from.
2. **Validate in code.** Totals must add up. Dates must fall in range.
   Required fields must be present. Rules the business already has,
   enforced deterministically, never by prompt.
3. **Show side by side.** Extracted values next to the original
   document, with a confidence note and the source page for each field.
4. **Approve.** A human approves or corrects. Nothing is written to the
   database by the model alone. The approval is logged with the user,
   the document, and the exact values saved.

## Hypothetical maths, assumptions stated

This is an illustration, not a measured result.

- Assume 50 documents a day, 10 minutes each to enter by hand. That is
  just over 8 hours a day.
- Assume extraction and validation cut human time to 3 minutes per
  document for review and approval. That saves about 6 hours a day in
  this hypothetical case.
- The saving holds only if documents are similar enough for extraction
  to work, and the error rate after review is lower than the manual
  error rate. Measure both before calling it a win.

## Failure modes

- **Confident wrong value.** Validation catches arithmetic and range
  errors. It cannot catch a plausible value read from the wrong row.
  The source page beside each field is the check for that.
- **Scanned and messy pages.** Extraction quality drops. Route low
  confidence documents to full manual entry instead of forcing review
  of a bad draft.
- **Silent schema drift.** A supplier changes their invoice layout.
  Field-level confidence and validation failures are the early signal.
  Log them by document source.

## What to log

Document id and source, fields extracted, validation results per rule,
confidence per field, reviewer decision, corrections made, and time
from arrival to approval. Correction patterns show which fields and
which suppliers need attention.

## Related docs

- `approval-flow.md` — approval states and the code gate.
- `tool-registry.md` — registry principles and the approval matrix.
- `observability.md` — per-call log fields and failure patterns.
