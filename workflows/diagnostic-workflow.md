# Diagnostic workflow / Flujo de diagnóstico

| Stage | Evidence / Evidencia | Does not establish / No demuestra |
|---|---|---|
| Configuration | Intended IDs, trigger, deployed version | Actual firing |
| Firing | Tag Assistant event and conditions | Network delivery |
| Transport | Matching request and response | GA4 receipt or Ads credit |
| Reception | Correlated event in appropriate GA4 view | Final reports or Ads attribution |
| Reporting | Processed event in relevant report | Advertising credit |
| Attribution | Eligible credited conversion in Ads | All future conversions |

Start with existing evidence; identify the first unverified stage. Compare equivalent consent states, browser profiles and URLs. Use positive and negative cases. Record timestamps and versions. If a test generates events, obtain appropriate authorization and label test data. Do not bypass consent or security.

Stop when evidence is insufficient or a change exceeds scope. Propose the smallest reversible correction, obtain approval, retest affected stages, and record residual uncertainty. Do not repeat the entire investigation when existing evidence remains valid.

En español: identifica la primera etapa sin evidencia; aísla variables, documenta hipótesis y solicita autorización antes de modificar. Repite solo pruebas afectadas y registra qué sigue pendiente.
