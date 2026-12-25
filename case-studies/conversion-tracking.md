# Conversion tracking: transport is not attribution

An anonymized diagnostic pattern: a native Ads conversion request is observed on target pages while a corresponding GA4 custom event remains unconfirmed. These are separate measurement paths. A successful request does not establish a credited conversion, and a missing GA4 event does not by itself invalidate the native Ads request.

## Recommended checks
- Compare destination IDs, event names, triggers and consent for each path.
- Verify positive and negative pages and count matching requests.
- Check GA4 reception and Ads credited conversions independently.
- Do not add an imported action as a second primary goal without checking overlap.

## Español
Una solicitud nativa observada y un evento GA4 sin confirmar son evidencias distintas. Comprueba cada ruta por separado. No declares resuelta la atribución ni dupliques acciones principales. El resultado final de recepción y atribución permanece pendiente en este patrón.
