---
name: ga4-diagnostics-checklist
description: Diagnose GA4, GTM and Google Ads conversion tracking using evidence before changing tags, domains or campaign goals.
---

# Diagnose before modifying / Diagnostica antes de modificar

1. Read [known issues](knowledge/known-issues.md) and [workflow](workflows/diagnostic-workflow.md).
2. Establish scope, expected event, deployed version, consent and test environment.
3. Use the [GA4](checklists/ga4.md), [GTM](checklists/gtm.md), [Ads](checklists/google-ads.md) and [domain migration](checklists/domain-migration.md) checklists as relevant.
4. Separate firing, transport, reception, reporting and attribution. Mark untested stages explicitly.
5. Prefer existing evidence and read-only checks; avoid redundant tests. Browser tests can generate measurement events: obtain permission when necessary.
6. Never publish tags, change campaign goals, budgets, bidding, consent or production code without explicit authorization. Keep security protections enabled.
7. Use [report template](templates/diagnostic-report.md) and [test matrix](templates/test-matrix.md). Retest only affected paths after authorized changes.
8. Propose anonymized additions to known issues after validation; never publish raw logs or client identifiers.

This is a documentation skill candidate; installation and runtime validation are not included in milestone 0.2.0.
