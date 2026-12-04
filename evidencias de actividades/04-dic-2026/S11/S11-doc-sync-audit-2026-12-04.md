# S11 — revisión de sincronización documental — 4 de diciembre de 2026

**Repositorio cotejado:** SomnGuard/somnguard-docs, rama docs/s8-s11-doc-audit-2026-12-01, HEAD 83df972 (base develop).
**PR:** [#53](https://github.com/SomnGuard/somnguard-docs/pull/53), abierto. La consulta del 4/12 muestra 38 archivos, 0 checks y 0 revisiones enviadas.

## Hallazgos verificados

1. La matriz `docs/04-requirements/traceability-matrix.md` indica “En progreso” y fecha 2026-08-23. Relaciona RF, HU, módulos, reglas, NFR, ADR y estrategias de prueba; no identifica en cada fila una ejecución concreta con SHA de CI ni una captura asociada.
2. El documento `docs/05-architecture/architecture-document.md` se marca “Estable” y tiene última actualización 2026-08-19. Ese estado y antigüedad no demuestran por sí solos que la arquitectura documentada coincida con el corte actual. No se cambió el documento porque hace falta que el equipo confirme el diseño vigente.
3. El manual de usuario tiene fuentes editables `.md` y `.docx`, además del PDF; las cinco capturas faltantes están marcadas en la fuente Markdown y aparecen en las páginas 2–6 del PDF. Se capturó la pantalla pública del formulario de inicio de sesión en el portal local de desarrollo (`http://127.0.0.1:5173/`), con los campos vacíos; no se usó una cuenta ni se capturó ninguna credencial. Esta imagen documenta solo el flujo público/local, no producción. Las capturas autenticadas de Monitoreo, Historial, aplicación móvil/streaming e inventario administrativo siguen pendientes.
4. La página 9 del manual de despliegue deja por evidenciar Liquibase desde cero, almacenamiento S3/SeaweedFS y respaldo/restauración. En la instancia local actual, API/DB están saludables y S3Mock de pruebas está ejecutándose; no se verificó una carga/lectura de objeto ni una instalación limpia o restauración. El estado se registra en `local-stack-snapshot-2026-12-04.md`.
5. La instancia PostgreSQL actual tiene una tabla `databasechangelog` con 92 entradas, lo que evidencia migraciones registradas en un volumen existente, pero no prueba una provisión limpia desde cero. La diferencia de red en workflows y el uso de S3Mock en lugar de un servicio real siguen requiriendo validación del equipo; no se modificó ni desplegó producción.
6. La documentación S8–S11 añadida al PR #53 registra discrepancias bibliográficas y de versión. El PR aún no tiene CI ni revisión independiente; por tanto, sus cambios no equivalen a aprobación ni a documentación ya integrada.

## Evidencia visual archivada

Los archivos `user-manual-pending-captures-*` y `deployment-evidence-gaps-09.png` conservan renders de páginas fuente; no son capturas del sistema. La nueva captura `user-manual-login-local-2026-12-04.png` sí corresponde a la aplicación local en ejecución y se comprobó que los campos no contenían valores. Hashes SHA-256:

| Archivo | SHA-256 |
|---|---|
| `user-manual-pending-captures-02.png` | `C14A9077272D02DA1218D84E34B97BC4D5FA3F099257AA7E3B758AE3BC15FF3F` |
| `user-manual-pending-captures-03.png` | `FAA1AE9DA210A0271911E8B143E4647250154882DE6450822DE1AE0182CD294D` |
| `user-manual-pending-captures-04.png` | `A4F09F98AB26FDFD54E2E2C8D2ACCF5FCA6A0DDD31D4B176B668E4256A5240E900` |
| `user-manual-pending-captures-05.png` | `EE4909647F6230F304FA10EEB1A4A5B754D74C7F69950AC8D19BDC5C9491331F` |
| `user-manual-pending-captures-06.png` | `FD9AB9D767AE979A34858355D97ACAA19304A70C8BA5097AB25CCB55FFC69381` |
| `deployment-evidence-gaps-09.png` | `D8DD8FBAE4F4B237DB75C8CA1F2A8FFCCA857ABC7161A467E9DC846F79727A38` |
| `user-manual-login-local-2026-12-04.png` | `722AA2A6DBA2E932BBCA8AC6F78A96916AC9983C8B6FA7050DCBEC1CCE906D69` |
| `local-stack-snapshot-2026-12-04.md` | `4341CC5ACA8ECF62AF622F3693F53BEBBCA14BBCDB70D3ECC668E6F7C217C6F6` |

## Para cerrar S11

- Actualizar la matriz con referencias a pruebas ejecutadas, resultados de CI y capturas verificables, manteniendo la relación requisito → HU → implementación → evidencia.
- Validar la arquitectura y topología descritas contra el sistema vigente con sus responsables; documentar la decisión sobre red, almacenamiento y Liquibase.
- Sustituir los cuatro espacios restantes del manual por capturas reales de flujos autorizados y completar la evidencia de instalación, despliegue y recuperación. Las capturas de admin/user requieren sesión QA autorizada; el usuario fue consultado para iniciar sesión.
- Completar la validación integrada en el corte de entrega y obtener revisión/CI del PR #53.

**Estado S11:** parcial. Este informe documenta discrepancias y limita qué demuestra cada imagen; no convierte las ausencias en evidencia de cumplimiento.
