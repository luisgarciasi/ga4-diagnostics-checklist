# Diagnóstico de GA4

[English](README.md)

**Diagnostica antes de modificar.**

Metodología independiente para profesionales de marketing, desarrollo web y agencias.

## Checklist inicial

1. Registra propiedad, flujo, etiqueta, URL de prueba y resultado esperado.
2. Comprueba activadores y parámetros en Tag Assistant.
3. Inspecciona las solicitudes de red en DevTools: destino, evento, identificador de medición y respuesta.
4. Confirma recepción en Tiempo real o DebugView cuando corresponda. HTTP 204 no demuestra por sí solo recepción en informes.
5. Compara con un perfil limpio y otro navegador, manteniendo las protecciones de seguridad.
6. Revisa consentimiento y filtros sin eludir preferencias de privacidad.
7. Distingue recepción de eventos de atribución publicitaria. No generes clics artificiales en anuncios.
8. Aplica solo cambios autorizados, con respaldo y plan de reversión.
9. Repite las pruebas y documenta resultados y limitaciones.

Proyecto independiente de Luis García · Desértica. No afiliado a Google.

## Licencia

La documentación original se publica bajo [CC BY 4.0](LICENSE). Reconoce la autoría de Luis García · Desértica, enlaza la fuente y la licencia e indica los cambios realizados.

## Recursos ampliados — 0.2.0

- [GA4](checklists/ga4.md), [GTM](checklists/gtm.md), [Google Ads](checklists/google-ads.md), [migración](checklists/domain-migration.md)
- [Flujo](workflows/diagnostic-workflow.md), [informe](templates/diagnostic-report.md), [matriz](templates/test-matrix.md)
- [Problemas conocidos](knowledge/known-issues.md), [caso de dominio](case-studies/domain-migration.md), [caso de conversiones](case-studies/conversion-tracking.md)
- [Skill candidata](SKILL.md), pendiente de validación en Codex.
