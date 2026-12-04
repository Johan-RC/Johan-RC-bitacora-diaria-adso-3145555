# I5 — búsqueda de defectos P0/P1 y atribución — 4 de diciembre de 2026

**Resultado:** búsqueda organizacional y revisión de contexto completadas; no se puede certificar todavía “ningún defecto grave atribuible al código propio”.

## Búsquedas

Las búsquedas de issues abiertos con `P0` y `P1` no devolvieron resultados en las organizaciones `code-sena` ni `SomnGuard`. Las búsquedas por las palabras `critical` y `high` devolvieron resultados adicionales que no siempre representan severidad de seguridad: algunos usan esos términos como criticidad funcional del producto.

Se inspeccionaron los issues de seguridad/incidentes relevantes identificados:

- [code-sena/design-software-docs #481](https://github.com/code-sena/design-software-docs/issues/481), epic abierto que agrupa 20 incidentes de la prueba E2E de DEV. Sus criterios de cierre exigen resolver las sub-issues, repetir el recorrido rol × endpoint y no dejar incidentes críticos o altos abiertos.
- [#482 — HU-IAM-025](https://github.com/code-sena/design-software-docs/issues/482) documenta que roles sin permiso reciben datos personales desde `GET /users`, `/roles` y `/modules`; el texto identifica INC-01 como crítico. Está abierto, asignado a `MariaOyola` y en refinamiento. La evidencia disponible no atribuye ese defecto a un cambio de Johan.
- [design-software-web-shell #35](https://github.com/code-sena/design-software-web-shell/issues/35) registra dos avisos **moderados** de React Router y declara que no hay avisos altos ni críticos; está asignado a `MariaOyola`.
- [#484 — HU-ENV-022](https://github.com/code-sena/design-software-docs/issues/484) y [#485 — HU-SHELL-017](https://github.com/code-sena/design-software-docs/issues/485) son bugs de sesión/JWKS abiertos en refinamiento, asignados a `EmersonMolano`; la búsqueda no los clasifica como P0/P1 ni como defectos de código de Johan.

## Conclusión y límite

No aparece evidencia en estos resultados de un issue P0/P1 atribuido a Johan. Sin embargo, las búsquedas de issues no prueban por sí solas la ausencia de defectos ocultos ni reemplazan una revisión de autoría por los responsables. El incidente crítico de IAM permanece abierto en el proyecto y debe resolverse/verificarse por su equipo antes de dar por certificado el estado global. I5 queda **parcial; validación de autoría y remediación externa pendientes**. No se tocó código ajeno ni se rebajó la severidad del incidente.
