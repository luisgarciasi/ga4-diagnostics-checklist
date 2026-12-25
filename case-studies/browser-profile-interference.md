# Browser profile interference

An anonymized diagnostic pattern: a tag appears to fire, but the habitual browser profile does not send the expected GA4 request. A clean profile on the same computer sends the expected event with HTTP 204; another browser confirms reception in GA4. This supports a profile-specific interference hypothesis, not identification of a particular extension or proof that every event is received.

## Lessons

- Separate tag firing, transport, reception and attribution.
- Compare environments with the same consent state and configuration.
- Keep system security enabled.
- Avoid changing a working production implementation without evidence.
- Document unresolved causes and test limitations.

No customer identifiers or original logs are included.
