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

## Medición de contratos del esquema añadida

Para hacer medible la cobertura pertinente a un repositorio de migraciones, se preparó `tests/schema-contract.sql` en una rama basada en `origin/develop` (`codex/s5-db-contract-coverage-2026-12-04`, base `049dc07`). El script declara 38 contratos seleccionados: esquemas, tablas, columnas clave, restricciones, relaciones, vistas materializadas e índices; además ejecuta una prueba de comportamiento que verifica que PostgreSQL rechace un número de serie vacío con `ck_device_serial_not_empty`.

La suite se integró al verificador Liquibase de Bash y PowerShell, después de reaplicar las migraciones, para que la ejecute el workflow existente. La ejecución completa en base temporal pasó: `SCHEMA_CONTRACT_COVERAGE=38/38 (100.00 percent)`, 95 changesets aplicados, rollback a cero, 95 reaplicados, `status` sin pendientes, `validate` sin errores y limpieza de recursos temporales.

Ese 100 % es cobertura de los 38 contratos declarados, **no** cobertura de líneas ni cobertura exhaustiva de todas las sentencias o reglas SQL. La ejecución local de contratos contra el servicio de desarrollo también pasó; su inserción inválida fue rechazada y no dejó registros. La rama ya está publicada: `codex/s5-db-contract-coverage-2026-12-04`, commit firmado `226e0f0`. El conector de GitHub rechazó crear el PR con `403 Resource not accessible by integration`; no hay aún CI de PR ni revisión. [Comparación para abrir el PR hacia develop](https://github.com/SomnGuard/somnguard-db/compare/develop...codex/s5-db-contract-coverage-2026-12-04). El equipo/instructor debe confirmar si esta métrica de contratos satisface el criterio de S5 para DB.

El primer intento aislado contra una copia de `main` terminó con un falso fallo del chequeo de disponibilidad del script aunque Docker reportaba PostgreSQL `healthy`. No alteró `main` ni la base persistente. Se repitió en el worktree de `develop`; la ejecución documentada arriba sí terminó correctamente.

## Evidencia conservada

Se retuvieron localmente las salidas completas. No se publican los logs SQL íntegros porque incluyen sentencias de migración y valores semilla; se comparte este resumen con los estados y conteos verificables.

- Log de terminal de `develop`: SHA-256 `F8C77D9A295B6168D31F210282F2A93CDD5AC19772034D0C15A54B2CAD8B737A`.
- Salida detallada de Liquibase: SHA-256 `8F9F81E6BD42E9C17776B460893BB1BA3F96C0C08E2B485202D5E4A4CFA259DF`.
- Log local de ejecución con contratos (sin publicarlo por contener salida de migraciones): `SomnGuard/somnguard-db/rollback-evidence.log`, SHA-256 `4A47735F14EEE7734D74647065E0D99F418063E942A01A111E2E20A6D3FBCBF3`.
- Intento previo de `main` (fallo del chequeo de readiness): conservado localmente como `db-liquibase-rollback-2026-12-04.log`.
