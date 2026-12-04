# S5 DB — verificación de reversibilidad Liquibase (4 de diciembre de 2026)

## Alcance y resultado

Se ejecutó la comprobación de rollback en un worktree aislado de `origin/develop` de `SomnGuard/somnguard-db`, commit base `049dc07`. No se modificó ni publicó la rama `develop` y la prueba no tocó la base persistente del entorno local.

El script terminó correctamente en el entorno temporal:

1. `validate`: sin errores.
2. `update`: aplicó 95 changesets; `DATABASECHANGELOG` quedó en 95.
3. `rollback-count`: revirtió los 95 changesets; `DATABASECHANGELOG` quedó en 0.
4. `update`: reaplicó los 95 changesets; `DATABASECHANGELOG` quedó en 95.
5. `status` y `validate`: sin cambios pendientes ni errores; el script finalizó con `[OK] Rollback verification completada.` y limpió los recursos temporales.

## Qué demuestra y qué no

Esto demuestra que las migraciones de la rama `develop` pueden validarse, revertirse por completo y reaplicarse en una base temporal limpia. **No es una medición de cobertura unitaria**, no asigna al repositorio DB un porcentaje de cobertura de 70 %, y tampoco sustituye CI de PR o revisión. La métrica exigible para Liquibase debe aclararla el equipo/instructor.

El primer intento aislado contra una copia de `main` terminó con un falso fallo del chequeo de disponibilidad del script aunque Docker reportaba PostgreSQL `healthy`. No alteró `main` ni la base persistente. Se repitió en el worktree de `develop`; la ejecución documentada arriba sí terminó correctamente.

## Evidencia conservada

Se retuvieron localmente las salidas completas. No se publican los logs SQL íntegros porque incluyen sentencias de migración y valores semilla; se comparte este resumen con los estados y conteos verificables.

- Log de terminal de `develop`: SHA-256 `F8C77D9A295B6168D31F210282F2A93CDD5AC19772034D0C15A54B2CAD8B737A`.
- Salida detallada de Liquibase: SHA-256 `8F9F81E6BD42E9C17776B460893BB1BA3F96C0C08E2B485202D5E4A4CFA259DF`.
- Intento previo de `main` (fallo del chequeo de readiness): conservado localmente como `db-liquibase-rollback-2026-12-04.log`.
