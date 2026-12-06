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

El correo respetuoso **“Solicitud respetuosa de revisión de PR pendientes — ADSO-3145555”** fue enviado a Jesús Ariel González Bonilla, Carlos Julio Cadena Sarasty y Javier Pinto el 4/12/2026 a las 02:49, hora de Bogotá. La aclaración de nombre “Javier Pinto” se había enviado a los mismos destinatarios el 4/12 a las 02:52. A las 09:08 (Bogotá), Gmail registró que Javier Pinto reaccionó con “me gusta” al correo de solicitud y también a la aclaración del saludo. No se encontró texto adicional: la reacción no equivale a revisión o aprobación de PR. Véase el registro [`instructor-email-reaction-2026-12-04.md`](./evidencias%20de%20actividades/04-dic-2026/Comunicaciones/instructor-email-reaction-2026-12-04.md). Esta consulta no permite inferir el estado de otros medios.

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

## Reconsulta de revisiones — 4 de diciembre de 2026, 09:35 (Bogotá)

Se consultaron de nuevo los metadatos y las revisiones de los 14 PR: todos permanecen abiertos y las 14 listas de revisiones siguen vacías. PR #29, #10, #12, #49, #50 y #51 muestran a cjsarasty456, ariel5253 y javierpintod como revisores solicitados. PR SomnGuard #68, #69, #30, #31, #32, #18 y #53 muestran a ariel5253 y Brayanperdomoo; no se añadieron otros usuarios. El PR final #15 sigue abierto hacia main y no tiene revisores. No se fusionó ningún PR.

La integración continúa rechazando con 403 las solicitudes de revisión adicionales en PR SomnGuard y #15. El correo enviado a los tres instructores recibió una reacción “me gusta” de Javier Pinto a las 09:08, pero no una respuesta escrita ni una revisión en GitHub. Esta reacción no cambia el estado de aprobaciones. Evidencia: [reviewer-request-results-2026-12-04.md](./evidencias%20de%20actividades/04-dic-2026/GitHub/reviewer-request-results-2026-12-04.md) y [instructor-email-reaction-2026-12-04.md](./evidencias%20de%20actividades/04-dic-2026/Comunicaciones/instructor-email-reaction-2026-12-04.md).

S5 App tiene además la rama publicada test/s5-app-coverage-2026-12-04 (commit fc3ebb9, base develop) con cobertura global de 3,39 %, pero aún no tiene PR. Para la rama de parche de dependencias codex/s5-app-cross-spawn-patch-2026-12-04, tampoco hay PR. Ninguna se cuenta en las 14 filas hasta que se cree su PR.

## Reintento autorizado — 4 de diciembre de 2026, 10:01 (Bogotá)

Johan autorizó el envío de solicitudes a los tres instructores. Se reintentó añadir ariel5253, cjsarasty456 y javierpintod en API #68/#69, Device #30/#31/#32, Portal #18, Docs #53 y entrega code-sena/ADSO-3145555 #15. Las ocho operaciones respondieron 403 Resource not accessible by integration; no alteraron esos PR. Se verificó la ubicación correcta de #15 antes del intento: code-sena/ADSO-3145555, rama final-delivery-somnguard hacia main. Los seis PR de Code SENA continúan mostrando la terna solicitada. No se encontró revisión enviada como resultado; las 14 listas siguen en cero al corte previo. Evidencia del reintento: [reviewer-request-retry-2026-12-04.md](./evidencias%20de%20actividades/04-dic-2026/GitHub/reviewer-request-retry-2026-12-04.md).

## S5 App — nueva medición (4 de diciembre de 2026)

La rama test/s5-app-coverage-2026-12-04 se actualizó; HEAD firmado y publicado e12b3ee. La ejecución npm test -- --coverage --runInBand pasó 7/7 suites y 49/49 pruebas. Cobertura global de todo src: 7,98 % de líneas, 8,72 % de sentencias, 9,88 % de funciones y 9,23 % de ramas. TypeScript pasa; ESLint dio 0 errores y 3 advertencias existentes. Se añadieron pruebas a authApi, devicesApi, usersApi y eventDisplay, pero el umbral S5 del 70 % no se alcanza. No hay PR ni CI de PR: la integración GitHub rechazó con 403 la creación. Log y SHA-256 en [S5-app-coverage-run-2026-12-04.md](./evidencias%20de%20actividades/04-dic-2026/S5/S5-app-coverage-run-2026-12-04.md).

## Reconsulta de revisiones — 4 de diciembre de 2026, 10:11 (Bogotá)

Se consultaron las 14 listas de revisiones de nuevo: todas devuelven cero revisiones presentadas. La integración no envió ninguna de las ocho solicitudes rechazadas; las seis listas de Code SENA que ya mostraban a los tres revisores siguen sin convertirse en aprobaciones. Los estados abiertos se verificaron por última vez en los metadatos consultados a las 09:35. Sin cambios de rama, comentarios, aprobaciones ni fusiones.

## Reconsulta del 4 de diciembre — 10:33 (Bogotá)

Se consultaron nuevamente las 14 listas de revisiones: las 14 siguen vacías. No hay aprobación ni revisión enviada. Los seis PR de Code SENA conservan las tres solicitudes registradas previamente; las solicitudes para los siete PR de SomnGuard y el PR de entrega #15 no se pudieron añadir por `403 Resource not accessible by integration`. La reacción de Javier al correo tampoco equivale a respuesta escrita ni a revisión. No se fusionó ningún PR.
## S5 App — revalidación y publicación bloqueada (4 de diciembre de 2026)

La rama test/s5-app-coverage-2026-12-04 quedó publicada en SomnGuard/somnguard-app, desde develop, con commit firmado 0b6ee6e. La suite completa aprobó 23/23 suites y 191/191 pruebas; cobertura global de src: 70,49 % líneas, 68,51 % sentencias, 62,18 % funciones y 59,64 % ramas. TypeScript, lint y 29/29 flujos de pantalla pasan. Solo la métrica de líneas llega al 70 %.

Se volvió a intentar crear el PR hacia develop; GitHub devolvió 403 Resource not accessible by integration. El estado combinado del commit no reporta checks y la consulta de workflow push no produjo ejecución. No hay PR de App para añadir a la tabla, ni revisión que solicitar para esta rama. El intento autorizado de solicitar revisores para los PR existentes también devolvió 403 en los ocho PR donde faltaban solicitudes, sin cambiar sus asignaciones. Evidencia técnica y hashes: S5-app-coverage-run-2026-12-04.md; resultado de la escritura denegada: s5-app-pr-and-review-attempt-2026-12-04.md. S5 sigue abierto por CI/PR y revisión de App, fallos #30/#31 de Device, medición DB pendiente de aclarar y validación de los instructores.
## Reconsulta final — 2026-12-04 12:04 (Bogotá)

Los 14 PR siguen abiertos/no fusionados y sus 14 listas de revisiones están vacías. Los workflows pull_request consultados al corte registran diez éxitos, dos fallas (Device #30/#31) y ningún run para Docs #53 ni entrega #15. La asignación actual es: seis PR code-sena con cjsarasty456, ariel5253 y javierpintod; siete PR SomnGuard con ariel5253 y Brayanperdomoo; el PR final #15 no tiene revisor. La repetición autorizada de solicitudes para los ocho PR donde faltaban los instructores devolvió 403 y no produjo cambios. Evidencia: [pr-status-recheck-2026-12-04.md](./evidencias%20de%20actividades/04-dic-2026/GitHub/pr-status-recheck-2026-12-04.md).

Para S5 App, GitHub verifica la firma del commit 0b6ee6e como válida, pero no reporta workflow de push ni CI asociado. Sigue sin PR porque crear el PR a develop devolvió 403.
## Análisis técnico de S5 — 4 de diciembre de 2026

Liquibase en un worktree aislado de `develop` validó, aplicó, revirtió y reaplicó 95 changesets (conteos 95 → 0 → 95); no es un porcentaje de cobertura unitaria ni reemplaza CI. Los jobs Device de PR #30 y #31 se inspeccionaron: ambos quedan bajo 70 % real y fallan pruebas MediaPipe por dependencias EGL/GLES ausentes; #30 registra también dos pruebas fallidas del manager. La rama firmada `codex/s5-device-coverage-ci-fix-2026-11-29-v2` añade `libgles2`, pero el push a la rama existente del PR #31 fue rechazado con GH013 (cambios solo por PR). Se dejó intacto el flujo de revisión, sin duplicar ni cerrar PR. Informe: [device-s5-ci-failure-analysis-2026-12-04.md](./evidencias%20de%20actividades/04-dic-2026/GitHub/device-s5-ci-failure-analysis-2026-12-04.md) y [S5-db-liquibase-rollback-2026-12-04.md](./evidencias%20de%20actividades/04-dic-2026/S5/S5-db-liquibase-rollback-2026-12-04.md).

## P-J5 web-shell — PR #53 (4 de diciembre de 2026)

El PR [code-sena/design-software-web-shell #53](https://github.com/code-sena/design-software-web-shell/pull/53), rama `fix/pj5-federation-security-2026-12-04` hacia `develop`, sigue abierto y mergeable; head firmado/verificado `7692dc55196f66b4e8b6a56f80b61a9bfcb57c1d`. GitHub registra a `cjsarasty456`, `ariel5253` y `javierpintod` como revisores solicitados y cero revisiones presentadas. CI [#80](https://github.com/code-sena/design-software-web-shell/actions/runs/47437564903) está exitoso: 214/214 pruebas, checks estáticos/build y E5 de navegador 4/4. La validación E5 contra ambiente desplegado quedó omitida. La primera ejecución #79 falló tres pruebas y quedó corregida en el commit que precede al #80; el detalle está en el informe P-J5.

La rama no se fusionó. Para el cierre técnico independiente todavía hay que validar autorización por endpoint en IAM/API, política CSP y publicación con integridad/procedencia verificable; el timeout de `import()` no cancela la carga subyacente. Evidencia: [P-J5-STRIDE-remediation-2026-12-04.md](./evidencias%20de%20actividades/04-dic-2026/P-J5/P-J5-STRIDE-remediation-2026-12-04.md).

## Reconsulta complementaria — 6 de diciembre de 2026

Se verificaron los 22 PR relacionados con el plan. Siguen abiertos y sin revisiones presentadas. Hay 18 CI exitosas, dos fallidas (Device #30/#31) y dos sin ejecución visible (Docs #53 y entrega #15). DB #45 ya existía; no se creó un PR duplicado. El detalle, enlaces a los workflows y fallos está en [la evidencia de GitHub del 6/12](evidencias%20de%20actividades/06-dic-2026/GitHub/PR-status-2026-12-06.md). La fotografía histórica del 4/12 se conserva sin cambios.

## Revisiones propias a PR de compañeros — 6 de diciembre de 2026

Con autorización de Johan, se publicaron dos revisiones `REQUEST_CHANGES` en PR de Brayanperdomoo. La revisión del portal [#21](https://github.com/SomnGuard/somnguard-portal/pull/21#pullrequestreview-6209398175) y la de API [#73](https://github.com/SomnGuard/somnguard-api/pull/73#pullrequestreview-6209400752) encontraron diffs de comentarios y texto de log sin cambios de comportamiento observables; ambas solicitan cambiar el destino de `main` a `develop`, según el flujo acordado. GitHub mostró un check exitoso en cada PR y aprobación obligatoria pendiente. No se aprobaron ni fusionaron. Son revisiones complementarias posteriores al corte y no acreditan retroactivamente los controles previos. Detalle: [I3-peer-pr-review-2026-12-06.md](evidencias%20de%20actividades/06-dic-2026/I3/I3-peer-pr-review-2026-12-06.md).

## Reconsulta del PR de entrega — 6 de diciembre de 2026

Se consultó nuevamente [ADSO-3145555 #15](https://github.com/code-sena/ADSO-3145555/pull/15): continúa abierto, sin merge y sin revisiones presentadas. La lista de revisores de GitHub respondió “No reviewers available for this pull request”; no permitió solicitar a `ariel5253`, `cjsarasty456` ni `javierpintod`. El PR se dejó sin cambios. Esta limitación corresponde al selector de GitHub para este repositorio, no a una respuesta de los instructores.

La reconsulta del 6/12 también confirmó CI exitosa, pero cero revisiones enviadas, para DB #45, API #74 y #75, App #39 y Device #36. Docs #53 sigue sin run visible y sin revisiones. Los enlaces a cada ejecución y el estado observado están en [`2026-12-06.md`](2026-12-06.md).

## Revalidación de App #39 — 6 de diciembre de 2026

Tras publicar las ocho redirecciones de compatibilidad en el head firmado `9296459bc61247a23462fceda466a7e2a02020c5`, la ejecución [App CI #13](https://github.com/SomnGuard/somnguard-app/actions/runs/47632963702) concluyó con éxito. El PR sigue abierto hacia `develop`, con cero revisiones enviadas y sin merge. Los PR de SomnGuard continúan sin respuestas de instructores; las solicitudes faltantes no se pudieron añadir por 403 de la integración de GitHub. La reconsulta completa de los 22 PR, incluyendo las listas vacías, está en [PR-status-2026-12-06.md](evidencias%20de%20actividades/06-dic-2026/GitHub/PR-status-2026-12-06.md).
