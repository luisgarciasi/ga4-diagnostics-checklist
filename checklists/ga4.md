# GA4 diagnostic checklist

Record pass, fail, not tested or not applicable for each item.

- [ ] Identify property, stream, measurement ID and deployed tag version.
- [ ] Define expected event, parameters, test URL and consent state.
- [ ] Inspect tag firing and trigger conditions in Tag Assistant.
- [ ] Inspect network requests: destination, event, measurement ID and HTTP status. A successful response is transport evidence, not proof of reporting.
- [ ] Correlate events in Realtime; use DebugView with debug mode enabled when appropriate.
- [ ] Check data filters, consent and reporting delays.
- [ ] Compare a clean browser profile with the original, keeping system security enabled.
- [ ] Compare another browser or device if needed.
- [ ] Investigate profile-specific settings without assuming the exact culprit.
- [ ] Verify Ads conversion actions, campaign goals and attribution separately. Do not click your own ads to manufacture conversions.
- [ ] Obtain approval before production changes; preserve rollback options.
- [ ] Retest positive and negative cases and document duplicate events and limitations.

Official references: [Analytics Help](https://support.google.com/analytics/), [Tag Manager Help](https://support.google.com/tagmanager/), [Google Ads Help](https://support.google.com/google-ads/).

## Additional checks / Comprobaciones adicionales

- [ ] Compare expected destination and actual request for each measurement path.
- [ ] Verify debug mode and filter state before interpreting DebugView absence.
- [ ] Record positive and negative target URLs, timestamps and duplicate request counts.
- [ ] Distinguish current deployed version from preview; do not infer attribution from transport.

Consulta [problemas conocidos](../knowledge/known-issues.md) y [flujo de diagnóstico](../workflows/diagnostic-workflow.md). Registra recepción, informes y atribución como pendientes cuando no exista evidencia.
