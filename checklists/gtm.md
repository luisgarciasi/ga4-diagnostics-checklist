# GTM / Google Tag Manager

- [ ] Identify the intended container, environment, published version and workspace changes separately.
- [ ] Verify the installed container and Google tag destinations on the actual page.
- [ ] In Tag Assistant, inspect initialization, trigger conditions, variables and consent state.
- [ ] Check exact hostname and path conditions; test positive and negative URLs.
- [ ] Inspect network requests for each intended destination; a fired tag is not delivery evidence.
- [ ] Check hardcoded tags, multiple containers and duplicate event paths before adding tags.
- [ ] Compare preview and published behavior; preview alone does not establish production deployment.
- [ ] Preserve previous version and obtain explicit approval before publishing.
- [ ] Retest the affected URLs and document reception separately.

## Español
Identifica contenedor, versión publicada y cambios pendientes. Comprueba destinos, activadores, variables, consentimiento y solicitudes por separado. Prueba URLs positivas y negativas. No agregues etiquetas para compensar un problema no diagnosticado; revisa duplicidades y conserva la versión anterior antes de publicar.

Official reference: https://support.google.com/tagmanager/
