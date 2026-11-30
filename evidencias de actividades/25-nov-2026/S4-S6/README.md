# Evidencia consolidada — bloque asignado al 25/11/2026 (S4–S6)

**Ejecución efectiva:** 28–29/11/2026. Se conserva la fecha real de recuperación, sin retrofechar resultados.

## S4 — estabilidad

- PR [SomnGuard API #68](https://github.com/SomnGuard/somnguard-api/pull/68), base develop; CI build-and-test verde: [ejecución 46174412882](https://github.com/SomnGuard/somnguard-api/actions/runs/46174412882).
- 16 pruebas API y 4 del guard del portal; API saludable y PostgreSQL disponible mientras S3Mock se detuvo y se restauró.
- Capturas y logs reales: [carpeta de evidencia S4](../../28-nov-2026/S4-SomnGuard-estabilidad/), incluyendo s4-api-health-up-during-s3mock-stop.png, s4-docker-s3mock-stopped-api-db-running.png y los logs de pruebas.

## S5 — cobertura

| Repositorio | Cobertura de líneas local | Pruebas | Pull request | Job remoto |
|---|---:|---:|---|---|
| API | 70,06 % (3.671/5.240) | 197 | [#69 → develop](https://github.com/SomnGuard/somnguard-api/pull/69) | [build-and-test: success](https://github.com/SomnGuard/somnguard-api/actions/runs/46330063964/job/141557584663) |
| Device | 70,27 % (3.240/4.611) | 273 | [#32 → develop](https://github.com/SomnGuard/somnguard-device/pull/32) | [lint-and-test: success](https://github.com/SomnGuard/somnguard-device/actions/runs/46332974579/job/141566809451) |
| Portal | 72,01 % (2.661/3.695) | 139 | [#18 → develop](https://github.com/SomnGuard/somnguard-portal/pull/18) | [build-lint-test: success](https://github.com/SomnGuard/somnguard-portal/actions/runs/46332561968/job/141565499591) |

Los reportes locales, logs y comprobación de bases de rama están en [evidencia S5 del 28/11](../../28-nov-2026/S5-cobertura/). Los heads publicados de las tres candidatas con CI verde son API ade6dabf66dbcba8aaac4d411629394d7704d9f1, Device fc524b79e66cfb062a236782d13723a7f2d86488 y Portal 208fa0efe870561dc667e0bfe93b83403acab62e; los commits se firmaron con la identidad del aprendiz. Los PR #30 y #31 de device siguen abiertos como candidatas anteriores; el #32 es la candidata con la corrección del runtime GLES y CI verde.

**Pendiente de criterio:** somnguard-db usa migraciones Liquibase y no se midió cobertura unitaria comparable. El Acta menciona CI verde sobre main; los tres CI actuales corresponden a PR con base develop, conforme a la regla del aprendiz. Se requiere que el instructor indique cómo conciliar ambos criterios.

## S6 — secretos

- [Informe técnico S6](../../28-nov-2026/S6-secretos/S6-resultados-2026-11-28.md).
- [Resumen redactado de todas las referencias](../../28-nov-2026/S6-secretos/S6-allrefs-summary-2026-11-29.txt).
- Reportes JSON revisados: cinco repositorios (API, device, db, docs y portal), árboles versionados e historial de referencias.
- No se confirmaron credenciales de producción en el contenido versionado ni en el historial. Las coincidencias de patrón de API están clasificadas en fixtures de pruebas. Archivos locales ignorados de desarrollo permanecen fuera de Git; la auditoría no certifica su rotación/vigencia.

## Revisión externa

En los PR de SomnGuard están solicitadas revisiones de ariel5253; todavía no hay revisiones recibidas. Los usuarios cjsarasty456 y javierpintod no aparecen en el selector de revisores de esta organización y el conector de GitHub rechazó la solicitud por permisos. No se sustituyeron por otras personas ni se afirma que hayan sido solicitados.

No se fusionó ningún PR. Los resultados técnicos quedan documentados; las aprobaciones, la métrica de somnguard-db, el criterio de CI en main y el alcance de archivos locales ignorados requieren confirmación externa.
