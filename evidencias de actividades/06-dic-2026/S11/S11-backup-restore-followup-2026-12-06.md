# S11 — comprobación complementaria de backup y restauración

**Fecha:** 6 de diciembre de 2026 (posterior al corte del 4/12).
**Resultado:** `scripts/verify-backup-restore.sh` terminó con código 0 y el mensaje `[OK] Backup was non-empty and restored into an isolated PostgreSQL database.`

## Alcance comprobado

- La prueba creó un PostgreSQL temporal de prueba con el directorio de datos en `tmpfs`.
- Insertó una fila sintética, generó un dump custom, restauró el dump en una segunda base aislada y comparó el valor restaurado.
- El contenedor se eliminó al finalizar; no se usaron ni leyeron `.env`, PEM, `device_identity.json`, credenciales reales ni datos persistentes.
- Salida conservada en [`backup-restore-isolated-2026-12-06.log`](./backup-restore-isolated-2026-12-06.log).

## Límite y pendientes S11

Esto valida el smoke test automatizado de backup/restore incluido en el repositorio. No demuestra la restauración de un dump completo de SomnGuard con migraciones y datos de negocio. La evidencia de integración API → PostgreSQL → S3Mock está en [`S3-api-db-s3mock-integration-2026-12-06.md`](../S3/S3-api-db-s3mock-integration-2026-12-06.md), y tampoco sustituye una instalación limpia de todos los servicios, una sesión autenticada completa del portal, la lectura desde el proveedor S3 desplegado, ni las capturas autenticadas pendientes del manual.

Este trabajo es complementario posterior a la fecha de corte y no se atribuye al 4 de diciembre ni a un control anterior.

## Uso de IA

OpenAI Codex ejecutó la prueba aislada existente y redactó este registro el 6 de diciembre de 2026. Los datos de prueba son sintéticos.
