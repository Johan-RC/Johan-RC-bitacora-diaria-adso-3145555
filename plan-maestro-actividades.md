# Cuadro maestro de actividades y evidencias

**Aprendiz:** Johan Steven Rodriguez Charry  
**Ficha:** ADSO-3145555  
**Periodo del plan:** 14 de noviembre al 4 de diciembre de 2026  
**Entrega y sustentación:** 5 de diciembre de 2026  
**Corte de este estado:** 4 de diciembre de 2026, 07:52 (Bogotá)

## Cómo usar este cuadro

Este documento reúne las actividades que corresponden a Johan según el Acta 11-2026 y el correo del instructor. Sirve como índice para preparar las entradas diarias y enlazar evidencia; no reemplaza los archivos `AAAA-MM-DD.md` ni autoriza a declarar trabajo que no se realizó.

Los documentos fuente no asignan una tarea diferente a cada día. La distribución diaria debe reflejar trabajo real y se puede ajustar con el instructor. Las fechas de control indicadas abajo son las propuestas del correo/Acta, sujetas a confirmación.

**Conteo del Acta:** 25 ítems para Johan (8 P-J, 11 compartidos de SomnGuard y 6 individuales) y 24 para Brayan (7 P-B, los mismos 11 de SomnGuard y 6 individuales).

**Estado de Johan al corte 04/12:** 14 PR están abiertos y las consultas realizadas a las 06:37 mostraron cero revisiones enviadas. Diez ejecuciones de CI en los heads consultados son exitosas, dos fallan (device #30 y #31) y dos PR no reportan ejecución (#53 y entrega #15). S5 App sigue bajo el umbral de cobertura; S6 ya tiene una rama API con Gitleaks limpio y 23 pruebas, pero aún no tiene PR/CI por el 403 de GitHub y quedan archivos locales ignorados por verificar; S7–S11, validaciones externas y sustentación mantienen pendientes descritos abajo.

El detalle actual de PR, CI, revisores, correos y limitaciones de acceso queda en [`revisiones.md`](./revisiones.md); la evidencia del corte está en `evidencias de actividades/04-dic-2026/`.

- Cada ítem se evalúa como **CUMPLE** o **NO CUMPLE**; no hay estado parcial para la evaluación final.
- Los ítems marcados **(O)** son obligatorios. Para los demás se requiere al menos el 80% del bloque correspondiente.
- Para cerrar un resultado: evidencia en el repositorio mediante PR desde la cuenta del aprendiz hacia `develop`, CI en verde, dos aprobaciones de compañeros que no sean coautores y pruebas alineadas con los criterios.
- Mantener los límites entre evidencia del PDF, trabajo realizado y propuesta de organización. No convertir una fecha sugerida en requisito oficial.

## Estado de recuperación de los bloques 18 y 19

Este es un estado operativo de las fechas de trabajo acordadas; la recuperación se realizó el 23, 25 y 26 de noviembre, no en las fechas originales.

| Bloque | Estado actual | Pendiente para el cierre formal |
|---|---|---|
| 18 de noviembre | **Completado parcialmente — a la espera de revisión.** P-J4/P-J5, S1 y S2 tienen trabajo técnico y evidencia registrados. El CI #75 del PR #49 está en verde. | Revisión técnica del STRIDE; revisiones/aprobaciones válidas e integración del PR #49 en `develop`. Confirmar con los instructores si el video de S1 sustituye la sustentación en vivo; validar formalmente la evidencia S2. |
| 19 de noviembre | **Completado parcialmente — a la espera de revisión.** P-J6 tiene CI #74 en verde; S3 está probado técnicamente y su informe y capturas están publicados. | Revisiones/aprobaciones válidas e integración del PR #50 en `develop`; respuesta de los instructores sobre la evidencia S3. |

## A. Proyecto design-software de Johan

| Ítem | Actividad del Acta | Evidencia requerida | Obligatorio | Estado verificado al corte |
|---|---|---|---|---|
| P-J1 | Fusionar web-shell PR #29 en `develop`. | PR fusionado, CI verde y dos aprobaciones de compañeros no coautores. | Sí (O) | CI #78 verde y PR #29 abierta hacia `develop`; cero revisiones y cero fusiones. Las solicitudes actuales son a instructores; no se cuentan automáticamente como las dos aprobaciones de compañeros que pide el Acta. Evidencia de CI/PR en `evidencias de actividades/28-nov-2026/P-J1-P-J3/`. |
| P-J2 | Fusionar design-system PR #10 en `develop`. | PR fusionado, CI verde y dos aprobaciones de compañeros no coautores. | Sí (O) | CI #62 verde y PR #10 abierta hacia `develop`; cero revisiones y cero fusiones. Las solicitudes actuales son a instructores; no se cuentan automáticamente como aprobaciones de compañeros. Evidencia de CI/PR en `evidencias de actividades/28-nov-2026/P-J1-P-J3/`. |
| P-J3 | Fusionar frontend-platform PR #12 en `develop`. | PR fusionado, CI verde y dos aprobaciones de compañeros no coautores. | Sí (O) | CI #24 verde y PR #12 abierta hacia `develop`; cero revisiones y cero fusiones. Las solicitudes actuales son a instructores; no se cuentan automáticamente como aprobaciones de compañeros. Evidencia de CI/PR en `evidencias de actividades/28-nov-2026/P-J1-P-J3/`. |
| P-J4 | Medir y registrar en `develop` los Core Web Vitals de web-shell: LCP, INP y CLS. | Informe con tres corridas, valores, comando reproducible y PR fusionado en `develop`. | No | Trabajo técnico y CI #75 completados en PR #49. El remote es simulado, no producción. **Completado parcialmente:** revisores solicitados, sin revisiones enviadas; pendientes validaciones/aprobaciones requeridas e integración en `develop`. |
| P-J5 | Elaborar el modelo de amenazas STRIDE de la federación y dejarlo en `develop`. | Documento con amenazas, mitigaciones y responsables, validado técnicamente y fusionado en `develop`. | No | Borrador STRIDE actualizado y CI #75 en PR #49; commit `044d9b5`. Revisión estática propia actualizada el 26/11; no sustituye la validación de responsables. **Completado parcialmente:** pendiente validación independiente, revisiones/aprobaciones requeridas e integración en `develop`. |
| P-J6 | Activar Content-Security-Policy y comprobar que una prueba automatizada falla si se elimina. | Política activa, prueba de regresión y ejecución visible en CI. | No | PR #50 abierto hacia `develop`; head `6f61ea7` y CI #74 exitoso. **Completado parcialmente:** revisores solicitados, sin revisiones enviadas; pendiente aprobación e integración en `develop`. Evidencia en la bitácora del 26/11. |
| P-J7 | Ejecutar regresión visual y presupuesto de tamaño. | Pruebas conectadas al CI y corrida verde con resultados reproducibles. | No | **Completada técnicamente; a espera de revisión/aprobación e integración.** Rama `recovery/2026-11-26-pj7-visual-budget`, commit firmado `b3ac09c`, [PR #51](https://github.com/code-sena/design-software-web-shell/pull/51) abierto hacia `develop`, CI #76 verde y revisiones solicitadas a `ariel5253`, `cjsarasty456` y `javierpintod`. Evidencia en `evidencias de actividades/26-nov-2026/P-J7-regresion-visual-presupuesto/`. |
| P-J8 | Explicar por escrito los cuatro archivos de actividades idénticos detectados en el caso SomnGuard. | Escrito de autoría sobre los cuatro archivos. La sustentación oral y el cambio en vivo del código propio se verifican aparte en I6. | Sí (O) | Informe preparado en la rama del PR [ADSO-3145555 #15](https://github.com/code-sena/ADSO-3145555/pull/15), con cuatro pares de SHA de blob y límites de atribución. Johan debe confirmar la declaración antes de presentarla; PR abierto, sin revisiones. Evidencia en `evidencias de actividades/04-dic-2026/P-J8/`. |

## B. Proyecto SomnGuard compartido

| Ítem | Actividad del Acta | Evidencia requerida | Obligatorio | Estado verificado al corte |
|---|---|---|---|---|
| S1 | Levantar el sistema desde cero usando únicamente el manual de instalación y `.env.example`, sin cambiar código. | Procedimiento reproducible y demostración en vivo ante los instructores. | Sí (O) | Evidencia técnica local: README, cinco capturas y video en `evidencias de actividades/18-nov-2026/S1-SomnGuard-arranque-desde-cero-2026-11-25-final/`; PostgreSQL, 92 changesets, MailHog/S3Mock, API `/actuator/health` UP y portal HTTP 200. **Falta la demostración en vivo**; el video no la sustituye sin validación del instructor. |
| S2 | Ingresar con cada rol declarado usando usuarios de prueba documentados. | Usuarios de prueba documentados y evidencia de acceso para cada rol. | Sí (O) | Evidencia técnica local en `evidencias de actividades/18-nov-2026/S2-SomnGuard-roles-admin-user-2026-11-25-final/`: dos cuentas sintéticas; admin obtuvo 200 y user 403 en `/api/v1/users`; no se guardaron contraseñas ni tokens. **Pendiente de validación formal y de cerrar la entrega con el flujo de revisión requerido.** |
| S3 | Verificar los flujos principales desde la pantalla hasta la base de datos. | Recorrido con datos guardados y visibles, sin datos inventados ni funciones simuladas. | Sí (O) | Recorrido local documentado: UI, cámara integrada, edge, API, PostgreSQL y portal; historial de 26 eventos y conteos registrados en el informe. Capturas 05–07 en `evidencias de actividades/26-nov-2026/S3-SomnGuard-flujo-real/`. **Pendiente de revisión/validación de instructores y cierre formal.** |
| S4 | Comprobar estabilidad ante errores y caídas parciales. | Pruebas de token inválido (401), petición mala (400 sin trazas), listas vacías, rutas protegidas y servicio caído sin tumbar los demás. | No | Verificación técnica y CI completados (28/11); PR #68 abierta hacia `develop`. Las 16 pruebas API y 4 del guard del portal pasan; API siguió healthy (HTTP 200) y PostgreSQL aceptó conexiones durante la caída controlada de S3Mock. CI #112 verde. GitHub muestra a ariel5253 y Brayanperdomoo como revisores solicitados; cero revisiones y ninguna fusión. Evidencia en `evidencias de actividades/28-nov-2026/S4-SomnGuard-estabilidad/`. |
| S5 | Alcanzar cobertura de pruebas unitarias de al menos 70% por repositorio y CI verde. | Reportes de cobertura por repositorio y ejecuciones verdes. | No | API (70,06 %), Device (70,27 %) y Portal (72,01 %) tienen cobertura reportada. SomnGuard App permanece en 2,53 % de líneas, 2,49 % de sentencias, 2,21 % de funciones y 0,94 % de ramas con recolección global; sus 7 pruebas pasan, pero no alcanzan el umbral. Se publicó en rama desde `develop` el parche de dependencias commit `685e14a`: auditoría bajó de 19 (1 crítica, 6 altas, 12 moderadas) a 4 moderadas (0 altas/críticas). GitHub rechazó crear el PR con 403, así que no hay PR, CI ni revisiones para esa rama. DB usa Liquibase; el método de cobertura requiere aclaración. Los PR API #69 y Portal #18 están verdes; Device #30/#31 fallan y #32 está verde; sin revisiones enviadas. **S5 no está completo.** Evidencia: `evidencias de actividades/04-dic-2026/S5/`.
| S6 | Evitar secretos expuestos en código o historial. | Revisión de archivos e historial de repositorios, sin contraseñas ni claves expuestas. | Sí (O) | El barrido de historial en ocho repositorios registró 14 patrones solo en cinco archivos de pruebas del API; el contexto muestra fixtures sintéticos, sin presencia en código de producción. Se sustituyeron los literales de cinco pruebas por fixtures explícitos de test en la rama codex/s6-api-test-fixtures-2026-12-04 desde develop, commit firmado eb9098b. Gitleaks v8.30.1 reportó 0 hallazgos en el árbol de esa rama y 23/23 pruebas pasaron. El escaneo de árboles locales encontró además .env y PEM ignorados en la copia API, data/device_identity.json ignorado y falsos positivos dentro del .venv del dispositivo; esos archivos no están rastreados y no se inspeccionó su contenido. La creación del PR hacia develop fue rechazada con 403, así que faltan PR, CI y revisiones. **Corrección técnica publicada en rama; sin cierre formal hasta CI/revisión y confirmación de material local.** Evidencia sin valores en evidencias de actividades/04-dic-2026/S6/. |
| S7 | Mantener el código en inglés. | Identificadores, comentarios, logs, rutas, tablas y mensajes de commit en inglés. | No | Triage de autoría de 576 candidatos en `main`/`develop` (250 grupos repo/rama/archivo), sin fallos de `git blame`: los 18 hits propios son nueve líneas de texto legal/de interfaz en español, repetidas en ambas ramas; no se confirmaron infracciones propias en los campos listados por el Acta. **S7 global sigue pendiente** de triage de otros autores y de confirmar si el inglés se exige también para el texto visible al usuario. Informe en `evidencias de actividades/04-dic-2026/S7/S7-johan-blame-triage-2026-12-04.md`. |
| S8 | Mantener documentación con referencias APA 7 reales y declaración de uso de IA en cada documento y repositorio. | Referencias existentes y coincidentes con las citas; declaración de uso de IA donde corresponda. | No | Fuentes primarias revalidadas para ROSA P, Fowler y guía APA; los hallazgos se añadieron al PR #53 en el commit firmado `83df972` (base `develop`). El PR sigue abierto, con 0 CI y 0 revisiones. No existe fuente editable `.tex`/`.bib`, así que no se verificó relación cita-argumento ni se regeneró el PDF; las declaraciones de IA de archivos históricos siguen sin confirmación de autores. **Parcial, pendiente de autores/revisores.** Evidencia en `evidencias de actividades/04-dic-2026/S8/S8-source-verification-2026-12-04.md`.
| S9 | Completar `08-somnguard` dentro del PR #15 con carpetas 01 a 09 y dos videos dentro de la duración solicitada. | PR con el paquete completo. | Sí (O) | El PR #15 tiene 176 rutas, todas bajo `04-final-delivery/08-somnguard/`; `videos.md` registra pitch 1:19 y tutorial 3:38. La revisión documentada detectó que el pitch no declara público/ventaja/CTA y que el tutorial público muestra nombres, rostros, campos de acceso, eventos, ID de dispositivo y logs; no se confirmó si son datos ficticios ni autorización. PR abierto, sin revisores ni CI. **Paquete presente; revisión de contenido/privacidad y revisión formal pendientes.** |
| S10 | Crear la etiqueta `final-delivery-2026` en `main` de todos los repositorios y publicar dos ZIP por repositorio con SHA-256 coincidentes en un Release; un solo PR debe tocar únicamente la carpeta del proyecto. | Etiquetas, Release, dos ZIP por repo con hashes verificados y PR con alcance correcto. | Sí (O) | Seis etiquetas de API, App, DB, Device, Docs y Portal existen y son ancestros de `main`; los 12 ZIP del Release coinciden con las 12 entradas SHA-256. El PR #15 tiene 176 rutas y todas están en la carpeta requerida. El README del paquete excluye `somnguard.github.io`, pero el Acta dice “todos los repositorios”; **falta confirmar si el sitio entra en el alcance**. Detalle en `evidencias de actividades/04-dic-2026/S10/`. |
| S11 | Sincronizar la documentación con el sistema construido. | Requisitos, diseño, pruebas, manuales y artículo consistentes con la versión entregada. | No | PR #53 contiene la auditoría S8–S11, está abierto y GitHub reporta cero checks. Siguen pendientes trazabilidad HU→prueba→captura, capturas del manual, cotejo completo de arquitectura y validación integrada sobre las etiquetas. La red de producción declarada por workflows API/DB no coincide y requiere confirmación; no se modificó producción. **Pendiente.** |

## C. Compromisos individuales de Johan

| Ítem | Actividad del Acta | Evidencia requerida | Obligatorio | Estado verificado al corte |
|---|---|---|---|---|
| I1 | Firmar todos los commits desde el inicio del plan con identidad propia. | Historial de commits con firma GitHub `Verified` e identidad de Johan. | Sí (O) | El barrido histórico previo verificó 66 commits propios firmados; ocho commits de merge generados por GitHub se distinguen de los commits personales. El commit P-J8 `ed4fc340` fue verificado localmente. La actualización de auditoría se publicó firmada en `main` en el commit [`97af7e7`](https://github.com/Johan-RC/Johan-RC-bitacora-diaria-adso-3145555/commit/97af7e75585aea22fc0e7a3d4c20a872febae738); GitHub confirmó `verified: true` y `reason: valid` el 4/12 a las 05:44 (Bogotá). La evidencia respalda la firma de este corte; mantener firma en cada commit posterior. |
| I2 | Mantener bitácora diaria del 14 de noviembre al 4 de diciembre con actividad real cada día hábil. | Archivos diarios fechados, avances y enlaces a evidencia; registrar ausencia o bloqueo con veracidad. | Sí (O) | Se añadieron 3 y 4 de diciembre con evidencia. Para el 2 de diciembre no se encontró registro; el archivo deja la brecha y solicita confirmación, sin inventar actividad ni ausencia. **I2 sigue sin poder acreditarse** hasta resolver esa fecha. |
| I3 | Revisar PR de compañeros entre controles. | Al menos dos revisiones a PR de compañeros en cada intervalo de control, con comentarios comprobables. | No | Búsquedas GitHub `reviewed-by:Johan-RC` en `code-sena` y `SomnGuard` para 20–26/11 y 27/11–4/12 no devolvieron PR revisadas. No acreditan las dos revisiones por intervalo. **Pendiente; no se reconstruye retroactivamente.** Evidencia en `evidencias de actividades/04-dic-2026/I3/I3-review-search-2026-12-04.md`. |
| I4 | Aportar a SomnGuard al menos el 17,5% de commits netos y líneas propias de la participación del equipo. | Cálculo reproducible al corte, excluyendo andamiaje, merges y archivos generados. | No | Cálculo preliminar previo: 8,96 % de commits propios y 7,59 % de líneas fuente comparables; ambos por debajo de 17,5 %. Se conserva el método como preliminar; la medición disponible no alcanza el umbral. |
| I5 | No dejar defectos graves P0/P1 atribuibles al código propio. | Revisión del backlog y evidencia de corrección o ausencia de esos defectos. | No | Búsquedas de P0/P1 sin resultados en ambas organizaciones. Se identificó el #482 abierto con INC-01 crítico de permisos/datos personales en IAM, asignado a `MariaOyola` y en refinamiento; no hay evidencia que lo atribuya a Johan. Búsqueda de issues no certifica ausencia ni autoría. **Parcial; falta remediación/validación del responsable y cierre de atribución.** Informe en `evidencias de actividades/04-dic-2026/I5/I5-severity-attribution-review-2026-12-04.md`. |
| I6 | Sustentar en vivo y realizar un cambio en vivo sobre su propio código. | Demostración comprensible del código y cambio realizado por Johan. | Sí (O) | Pendiente de la sesión del 5 de diciembre ante los tres instructores. No hay evidencia de sustentación/cambio en vivo al corte. |

## D. Controles y fechas del plan

Las fechas de control aparecen como propuesta del instructor y deben confirmarse en la reunión:

| Fecha propuesta | Control / entrega | Preparación esperada |
|---|---|---|
| Viernes 20 de noviembre, 6:00 p. m. | Control 1 | Estado de bitácora, commits firmados y primeras revisiones. |
| Viernes 27 de noviembre, 6:00 p. m. | Control 2 | PR con CI verde y aprobaciones. |
| Viernes 4 de diciembre, 6:00 p. m. | Congelación/cierre del trabajo | Lo que llegue después no cuenta para el plan. |
| Sábado 5 de diciembre, hora por concertar | Entrega y sustentación | Sustentar ante los instructores los ítems y el código propio. |

**Resultado reportado de Control 1 (20/11):** Johan informa que los instructores no realizaron el control. No se atribuyen a esa fecha revisión ni acuerdos no presenciados; si se reprograma, se registrará en la fecha efectiva.

## E. Orden de trabajo para los registros diarios

Esta secuencia es una guía operativa, no una asignación diaria contenida en los PDF:

1. **Desbloquear validaciones externas:** el correo a los tres instructores está enviado. En los seis PR de `code-sena` aparecen los tres como revisores solicitados; en los siete PR SomnGuard solo aparecen `ariel5253` y `Brayanperdomoo`, y el PR final #15 no tiene revisores. Ocho solicitudes adicionales fueron rechazadas por GitHub con 403 y el selector no ofrece a `cjsarasty456` ni `javierpintod` en API #68, ni revisores en el PR #15. Se conserva evidencia y falta intervención del propietario/instructores.
2. **Cerrar la línea de design-software:** publicar cambios con commits `Verified`, obtener revisiones válidas, confirmar CI y fusionar los PR aprobados a `develop`.
3. **Cerrar SomnGuard:** demostrar S1, conseguir cuentas autorizadas para S2 y probar los flujos reales requeridos por S3/S4.
4. **Completar la evidencia transversal:** cobertura, seguridad, idioma, citas/declaración de IA, paquete final, etiquetas, ZIP y hashes.
5. **Preparar la entrega:** reconciliar porcentaje de contribución, defectos, bitácora, revisiones y sustentación/cambio en vivo.

Cada entrada diaria debe registrar solo lo que efectivamente se hizo, la evidencia producida, resultados medidos y pendientes. Si un día hábil no hubo trabajo, dejar constancia veraz; no crear resultados retrospectivos.

## Fuentes y trazabilidad

- Acta 11-2026, de 13 de noviembre de 2026, adjunta al correo del instructor.
- Copia PDF del correo y del plan: `pdf-correo-plandemejoramiento.pdf` (carpeta `OneDrive/Pictures/Screenshots`).
- Se cotejó el texto completo de Acta 11 (10 páginas) con las tres páginas escaneadas del correo; se distinguieron los requisitos fuente de la distribución diaria usada como guía.
- Estado técnico y de PR reconsultado el 4 de diciembre de 2026; los registros detallados y enlaces están en `revisiones.md` y en `evidencias de actividades/04-dic-2026/`.
