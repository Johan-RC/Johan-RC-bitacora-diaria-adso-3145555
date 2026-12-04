# Revisiones pendientes y aprobaciones

**Fotografía histórica al 30/11/2026:** se revisaron los PR abiertos de Johan correspondientes a los ítems del plan ADSO-3145555. En los 12 PR de esa lista, GitHub no mostraba revisiones enviadas; las solicitudes de revisión pendientes no cuentan como aprobación. Todos los PR de código apuntaban a `develop`.

## PR existentes para el Control 2 del 27 de noviembre

| Ítem | PR | Revisores solicitados | Estado al 30/11 |
|---|---|---|---|
| P-J1 | [web-shell #29](https://github.com/code-sena/design-software-web-shell/pull/29) | cjsarasty456, ariel5253, javierpintod | Abierto; CI #78 exitosa; 0 revisiones. |
| P-J2 | [design-system #10](https://github.com/code-sena/design-software-design-system/pull/10) | cjsarasty456, ariel5253, javierpintod | Abierto; CI #62 exitosa; 0 revisiones. |
| P-J3 | [frontend-platform #12](https://github.com/code-sena/design-software-frontend-platform/pull/12) | cjsarasty456, ariel5253, javierpintod | Abierto; CI #24 exitosa; 0 revisiones. |
| P-J4/P-J5 | [web-shell #49](https://github.com/code-sena/design-software-web-shell/pull/49) | cjsarasty456, ariel5253, javierpintod | Abierto; CI #75 exitosa; 0 revisiones. |
| P-J6 | [web-shell #50](https://github.com/code-sena/design-software-web-shell/pull/50) | cjsarasty456, ariel5253, javierpintod | Abierto; CI #74 exitosa; 0 revisiones. |
| P-J7 | [web-shell #51](https://github.com/code-sena/design-software-web-shell/pull/51) | cjsarasty456, ariel5253, javierpintod | Abierto; CI #76 exitosa; 0 revisiones. |

El control del 27 debía comprobar especialmente los PR obligatorios P-J1 a P-J3: CI verde, dos aprobaciones válidas e integración en develop. Al 30/11 ninguno está fusionado ni tiene una revisión enviada. En P-J4/P-J5 también sigue pendiente la validación técnica independiente del modelo STRIDE.

## PR posteriores que siguen abiertos esperando revisión

Estos PR se abrieron después del control del 27; no forman parte de lo que existía para revisar ese día.

| Ítem | PR | Revisores solicitados | Estado al 30/11 |
|---|---|---|---|
| S4 | [somnguard-api #68](https://github.com/SomnGuard/somnguard-api/pull/68) | ariel5253 | Abierto; 0 revisiones. |
| S5 | [somnguard-api #69](https://github.com/SomnGuard/somnguard-api/pull/69) | ariel5253 | Abierto; 0 revisiones. |
| S5 | [somnguard-device #30](https://github.com/SomnGuard/somnguard-device/pull/30) | ariel5253 | Abierto; 0 revisiones. |
| S5 | [somnguard-device #31](https://github.com/SomnGuard/somnguard-device/pull/31) | ariel5253 | Abierto; 0 revisiones. |
| S5 | [somnguard-device #32](https://github.com/SomnGuard/somnguard-device/pull/32) | ariel5253 | Abierto; 0 revisiones. |
| S5 | [somnguard-portal #18](https://github.com/SomnGuard/somnguard-portal/pull/18) | ariel5253 | Abierto; 0 revisiones. |

Los PR #30, #31 y #32 del dispositivo son propuestas sucesivas para el mismo bloque de cobertura. Se deben comparar y elegir antes de integrar; no se deben fusionar los tres. En los PR S4/S5 solo aparece un revisor solicitado y aún no hay aprobaciones; el criterio general de dos aprobaciones sigue sin cumplirse.

## Validaciones sin PR

- **S1:** los instructores deben confirmar si el video del arranque desde el manual y .env.example satisface la demostración en vivo.
- **S2:** falta validación formal de la evidencia de los roles admin y user de prueba.
- **S3:** falta revisión formal del recorrido real desde la interfaz hasta la base de datos.
- **P-J5:** falta validación técnica independiente del análisis STRIDE.

## I3 — Revisiones a PR de compañeros

Esta obligación corresponde a Johan y es distinta de las aprobaciones de los instructores. Las revisiones/comentarios encontrados en PR de compañeros están fechados el 18 de noviembre, fuera del intervalo posterior al control previsto del 20 y previo al del 27; no acreditan dos revisiones en ese intervalo.

## Estado vivo consultado el 4 de diciembre de 2026, 05:48 (Bogotá)

Se reconsultaron los 14 PR relacionados con el plan el 4/12 a las 05:47 (Bogotá): todos siguen abiertos y apuntan a las ramas registradas en la tabla. A las 05:48, las 14 consultas de revisiones devuelven cero revisiones enviadas. La consulta de CI para los heads actuales muestra diez ejecuciones exitosas, dos fallidas (device #30 y #31) y ninguna ejecución para docs #53 ni entrega #15. Una revisión solicitada no es una aprobación. Los PR de los repositorios de código SomnGuard y design-software apuntan a `develop`; el PR #15 pertenece al repositorio independiente de entrega ADSO-3145555 y apunta a `main`.

| Ítem | PR | Rama fuente → destino | Revisores que aparecen ahora | CI del head consultado | Revisiones enviadas |
|---|---|---|---|---|---:|
| P-J1 | [web-shell #29](https://github.com/code-sena/design-software-web-shell/pull/29) | `plan2/parte1-composicion` → `develop` | cjsarasty456, ariel5253, javierpintod | [#78, éxito](https://github.com/code-sena/design-software-web-shell/actions/runs/46178347505) | 0 |
| P-J2 | [design-system #10](https://github.com/code-sena/design-software-design-system/pull/10) | `plan2/parte1-visual` → `develop` | cjsarasty456, ariel5253, javierpintod | [#62, éxito](https://github.com/code-sena/design-software-design-system/actions/runs/46179312203) | 0 |
| P-J3 | [frontend-platform #12](https://github.com/code-sena/design-software-frontend-platform/pull/12) | `plan2/parte1-props-gate` → `develop` | cjsarasty456, ariel5253, javierpintod | [#24, éxito](https://github.com/code-sena/design-software-frontend-platform/actions/runs/46179827176) | 0 |
| P-J4/P-J5 | [web-shell #49](https://github.com/code-sena/design-software-web-shell/pull/49) | `recovery/2026-11-23-pj4-pj5-evidence` → `develop` | cjsarasty456, ariel5253, javierpintod | [#75, éxito](https://github.com/code-sena/design-software-web-shell/actions/runs/45931348863) | 0 |
| P-J6 | [web-shell #50](https://github.com/code-sena/design-software-web-shell/pull/50) | `recovery/2026-11-26-pj6-csp` → `develop` | cjsarasty456, ariel5253, javierpintod | [#74, éxito](https://github.com/code-sena/design-software-web-shell/actions/runs/45866411085) | 0 |
| P-J7 | [web-shell #51](https://github.com/code-sena/design-software-web-shell/pull/51) | `recovery/2026-11-26-pj7-visual-budget` → `develop` | cjsarasty456, ariel5253, javierpintod | [#76, éxito](https://github.com/code-sena/design-software-web-shell/actions/runs/45940714615) | 0 |
| S4 | [somnguard-api #68](https://github.com/SomnGuard/somnguard-api/pull/68) | `recovery/2026-11-28-s4-stability` → `develop` | ariel5253, Brayanperdomoo | [#112, éxito](https://github.com/SomnGuard/somnguard-api/actions/runs/46174412882) | 0 |
| S5 | [somnguard-api #69](https://github.com/SomnGuard/somnguard-api/pull/69) | `recovery/2026-11-28-s5-coverage` → `develop` | ariel5253, Brayanperdomoo | [#113, éxito](https://github.com/SomnGuard/somnguard-api/actions/runs/46330063964) | 0 |
| S5 | [somnguard-device #30](https://github.com/SomnGuard/somnguard-device/pull/30) | `recovery/2026-11-28-s5-coverage-develop` → `develop` | ariel5253, Brayanperdomoo | [#15, error](https://github.com/SomnGuard/somnguard-device/actions/runs/46330174884) | 0 |
| S5 | [somnguard-device #31](https://github.com/SomnGuard/somnguard-device/pull/31) | `codex/s5-device-coverage-ci-fix-2026-11-29` → `develop` | ariel5253, Brayanperdomoo | [#16, error](https://github.com/SomnGuard/somnguard-device/actions/runs/46331748941) | 0 |
| S5 | [somnguard-device #32](https://github.com/SomnGuard/somnguard-device/pull/32) | `codex/s5-device-coverage-ci-fix-2026-11-29-v2` → `develop` | ariel5253, Brayanperdomoo | [#17, éxito](https://github.com/SomnGuard/somnguard-device/actions/runs/46332974579) | 0 |
| S5 | [somnguard-portal #18](https://github.com/SomnGuard/somnguard-portal/pull/18) | `recovery/2026-11-28-s5-coverage-develop` → `develop` | ariel5253, Brayanperdomoo | [#12, éxito](https://github.com/SomnGuard/somnguard-portal/actions/runs/46332561968) | 0 |
| S8/S11 | [somnguard-docs #53](https://github.com/SomnGuard/somnguard-docs/pull/53) | `docs/s8-s11-doc-audit-2026-12-01` → `develop` | ariel5253, Brayanperdomoo | 0 checks en GitHub; no apareció una ejecución | 0 |
| S9/S10 | [ADSO-3145555 #15](https://github.com/code-sena/ADSO-3145555/pull/15) | `final-delivery-somnguard` → `main` | Ninguno | No apareció una ejecución | 0 |

El listado de PR #15 contiene 176 rutas y todas comienzan por `04-final-delivery/08-somnguard/`. Los PR #30, #31 y #32 son candidatas sucesivas del mismo trabajo de cobertura; no se deben fusionar en conjunto. #32 es la candidata device con CI exitoso.

### Solicitudes a instructores y comunicación

El 4/12 se intentó asignar a `ariel5253`, `cjsarasty456` y `javierpintod` en los ocho PR donde faltaba alguno de esos tres usuarios: API #68 y #69, device #30, #31 y #32, portal #18, docs #53 y ADSO-3145555 #15. Las ocho operaciones fueron rechazadas con `403 Resource not accessible by integration`; no cambiaron las listas de revisores. En la interfaz de API #68, la búsqueda de `cjsarasty456` y `javierpintod` devolvió “No reviewers available”. En el PR final #15 la interfaz indica que tampoco hay revisores disponibles. Las capturas y sus hashes constan en el [registro de disponibilidad](./evidencias%20de%20actividades/04-dic-2026/GitHub/reviewer-availability-2026-12-04.md).

El correo respetuoso **“Solicitud respetuosa de revisión de PR pendientes — ADSO-3145555”** fue enviado a Jesús Ariel González Bonilla, Carlos Julio Cadena Sarasty y Javier Pinto el 4/12/2026 a las 02:49, hora de Bogotá. La aclaración de nombre “Javier Pinto” se había enviado a los mismos destinatarios el 4/12 a las 02:52. La búsqueda de Gmail del 4/12 no encontró respuestas de esos tres instructores. Esto solo acredita el estado del correo consultado; no afirma que no exista comunicación por otro medio.

### Qué falta para considerar aprobados los cambios

- No hay revisión enviada ni aprobación en ninguno de los 14 PR.
- En los PR #29, #10, #12, #49, #50 y #51 ya aparecen solicitados los tres usuarios instructores (`cjsarasty456`, `ariel5253`, `javierpintod`); en los PR de SomnGuard #68, #69, #30, #31, #32, #18 y #53 aparecen `ariel5253` y `Brayanperdomoo`. No se pudo agregar a los otros instructores por el rechazo de la integración y porque GitHub no los ofrece como revisores disponibles en el selector de API #68. El PR final #15 no tiene revisores disponibles.
- La condición del Acta para P-J1–P-J3 pide dos aprobaciones de **compañeros que no sean coautores** además del CI y la integración en `develop`. Las asignaciones actuales son a instructores; no se deben contar automáticamente como esas aprobaciones de pares.
- P-J4–P-J7, S4, S5 y S8/S11 siguen sin revisión formal. En S5 quedan además las dos ejecuciones fallidas de device #30/#31 y la aclaración de cobertura de todos los repositorios de código.
- El PR #15 permanece sin revisores; la interfaz no ofreció ninguno para asignar.

## Actualización de solicitudes y revisiones consultada el 4 de diciembre de 2026, 06:37 (Bogotá)

Con autorización de Johan, se cursó/reintentó la solicitud de los revisores `ariel5253`, `cjsarasty456` y `javierpintod` para los PR abiertos del plan. GitHub aceptó las operaciones de los seis PR `code-sena` (#29, #10, #12, #49, #50 y #51); sus listas actuales muestran a los tres usuarios. Las ocho operaciones restantes fueron rechazadas con `403 Resource not accessible by integration`: SomnGuard API #68/#69, Device #30/#31/#32, Portal #18, Docs #53 y entrega ADSO-3145555 #15. Las siete PR SomnGuard continúan mostrando a `ariel5253` y `Brayanperdomoo`; la #15 no muestra revisores. La interfaz tampoco ofrece `cjsarasty456` ni `javierpintod` en API #68, ni revisores en #15. Véase el registro de evidencia [`reviewer-request-results-2026-12-04.md`](./evidencias%20de%20actividades/04-dic-2026/GitHub/reviewer-request-results-2026-12-04.md).

A las 06:37, GitHub devolvió cero revisiones presentadas en cada uno de los 14 PR. Por tanto, las solicitudes no equivalen a revisiones ni aprobaciones y no habilitan una fusión que requiera aprobación.

## Seguimiento de docs #53 tras actualización S8 (4 de diciembre de 2026)

El commit verificado [`83df972`](https://github.com/SomnGuard/somnguard-docs/commit/83df9725bbb0c83976b1fa36e880a3d1dd8d3af5) actualizó el contenido del PR [somnguard-docs #53](https://github.com/SomnGuard/somnguard-docs/pull/53), que sigue abierto hacia `develop`. La consulta actual muestra 38 archivos cambiados, cero ejecuciones de workflow, cero revisiones presentadas y los revisores solicitados `ariel5253` y `Brayanperdomoo`. No se logró añadir `cjsarasty456` ni `javierpintod` por las restricciones de la integración; su confirmación independiente sigue pendiente.

## Seguimiento de S5 App — 4 de diciembre de 2026

Se publicó la rama [`codex/s5-app-cross-spawn-patch-2026-12-04`](https://github.com/SomnGuard/somnguard-app/compare/develop...codex/s5-app-cross-spawn-patch-2026-12-04) desde `develop`, commit firmado [`685e14a`](https://github.com/SomnGuard/somnguard-app/commit/685e14a2c8c4be2a16bdaa257c77c4069a9c66d0). La petición de crear un PR a `develop` fue rechazada con `403 Resource not accessible by integration`. Por ello todavía no existe PR que agregar a la tabla, tampoco CI de PR ni solicitud de revisores para esa rama. Al abrirlo, solicitar la revisión de los instructores conforme a su disponibilidad y registrar el resultado aquí. La evidencia local y los resultados están en [`S5-app-security-and-coverage-followup-2026-12-04.md`](./evidencias%20de%20actividades/04-dic-2026/S5/S5-app-security-and-coverage-followup-2026-12-04.md).

## Seguimiento S6 API — normalización de fixtures (4 de diciembre de 2026, 07:52 Bogotá)

Se publicó desde develop la rama [codex/s6-api-test-fixtures-2026-12-04](https://github.com/SomnGuard/somnguard-api/compare/develop...codex/s6-api-test-fixtures-2026-12-04), con commit firmado eb9098b. Gitleaks v8.30.1 dio cero hallazgos en el árbol actualizado y 23 pruebas pasaron. El commit cambia solo cinco clases de prueba por datos explícitamente sintéticos; no cambia la aplicación ni reescribe historia.

La integración GitHub rechazó la creación del PR con 403 Resource not accessible by integration. Por ello aún no hay PR a develop, CI de PR ni lista donde pedir revisión. Abrirlo manualmente con el enlace de comparación anterior y, cuando exista, pedir las revisiones necesarias. El escaneo local de las otras copias detectó archivos ignorados (.env/PEM y device_identity.json) que no están en Git; su contenido no se leyó y queda pendiente confirmar que sean solo datos locales de desarrollo.

## Seguimiento S7 — ramas publicadas; PR pendientes (4 de diciembre de 2026)

Se publicaron seis ramas basadas en `develop`. Cada comparación de GitHub muestra un commit adelantado y ninguno detrás; no hay ejecuciones CI de `push` ni estados asociados. Los seis intentos de creación de PR mediante la integración devolvieron `403 Resource not accessible by integration`. Por eso todavía no existen PR a los que se pueda asociar CI ni enviar solicitudes de revisión. Los enlaces permiten abrirlos manualmente con destino `develop`:

| Repositorio | Comparación para abrir PR | Commit | Estado de revisión |
|---|---|---|---|
| API | [Abrir comparación](https://github.com/SomnGuard/somnguard-api/compare/develop...codex/s7-api-english-comments-2026-12-04) | `a9df189` | PR pendiente; sin solicitud posible antes de crearlo. |
| App | [Abrir comparación](https://github.com/SomnGuard/somnguard-app/compare/develop...codex/s7-app-english-routes-comments-2026-12-04) | `7078864` | PR pendiente; revisar compatibilidad de los ocho slugs renombrados. |
| DB | [Abrir comparación](https://github.com/SomnGuard/somnguard-db/compare/develop...codex/s7-db-english-comments-2026-12-04) | `3be2edc` | PR pendiente; sin solicitud posible antes de crearlo. |
| Device | [Abrir comparación](https://github.com/SomnGuard/somnguard-device/compare/develop...codex/s7-device-english-comments-logs-2026-12-04) | `f0ef5d7` | PR pendiente; sin solicitud posible antes de crearlo. |
| Portal | [Abrir comparación](https://github.com/SomnGuard/somnguard-portal/compare/develop...codex/s7-portal-english-comments-2026-12-04) | `d2a40eb` | PR pendiente; sin solicitud posible antes de crearlo. |
| Docs | [Abrir comparación](https://github.com/SomnGuard/somnguard-docs/compare/develop...codex/s7-openapi-route-summaries-2026-12-04) | `d23a82e` | PR pendiente; sin solicitud posible antes de crearlo. |

Con autorización de Johan, al crear los PR se podrán solicitar `ariel5253`, `cjsarasty456` y `javierpintod`, sujetos a disponibilidad y permisos de GitHub. La autorización no cuenta como solicitud enviada ni como revisión recibida. La evidencia técnica está en [`S7-branch-cleanup-2026-12-04.md`](./evidencias%20de%20actividades/04-dic-2026/S7/S7-branch-cleanup-2026-12-04.md).
