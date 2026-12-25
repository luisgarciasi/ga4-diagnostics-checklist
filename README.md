# GA4 Diagnostics Checklist

[Español](README.es.md)

**Diagnose before you modify.**

An independent, evidence-based troubleshooting framework for Google Analytics 4, Google Tag Manager, Google Ads conversion tracking and browser-related measurement issues.

Created by Luis García · Desértica for marketers, developers and digital agencies.

## Start here

| Resource | Purpose |
|---|---|
| [GA4 checklist](checklists/ga4.md) | Verify implementation, transport, reception and attribution |
| [Test matrix](templates/test-matrix.md) | Record reproducible evidence across environments |
| [Browser profile case study](case-studies/browser-profile-interference.md) | Understand profile-specific interference |
| [Spanish introduction](README.es.md) | Metodología en español |
| [Contributing](CONTRIBUTING.md) | Share improvements safely |
| [Changelog](CHANGELOG.md) | Track documentation milestones |

## Methodology

1. Identify the intended implementation and expected event.
2. Verify tag firing and event parameters.
3. Inspect network requests and distinguish transport from reception.
4. Confirm reception in GA4 Realtime or DebugView as appropriate.
5. Isolate browser profiles, devices and networks without disabling security protections.
6. Review consent, privacy settings and data filters.
7. Distinguish GA4 reception from Google Ads attribution.
8. Apply only authorized, evidence-supported changes with a rollback plan.
9. Retest and document limitations.

A successful HTTP response does not prove reporting or attribution. A tag firing does not prove delivery. Do not bypass consent or generate artificial ad clicks.

## Scope and status

Documentation milestone 0.2.0. Expanded bilingual diagnostic resources; the skill candidate is not runtime-validated. No client data or raw diagnostic logs are published. This independent project is not affiliated with Google.

## License

Original documentation is licensed under [CC BY 4.0](LICENSE). Credit Luis García · Desértica, link to the source and license, and indicate changes.

## Expanded resources

- [GTM](checklists/gtm.md), [Google Ads](checklists/google-ads.md), [domain migration](checklists/domain-migration.md)
- [Diagnostic workflow](workflows/diagnostic-workflow.md), [report template](templates/diagnostic-report.md)
- [Known issues](knowledge/known-issues.md), [domain case](case-studies/domain-migration.md), [conversion case](case-studies/conversion-tracking.md)
- [Skill candidate](SKILL.md)
