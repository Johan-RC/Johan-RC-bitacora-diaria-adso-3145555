# Revisiones pendientes y aprobaciones

**Estado consultado:** 30 de noviembre de 2026. Se revisaron los PR abiertos de Johan correspondientes a los ítems del plan ADSO-3145555. En los 12 PR de esta lista, GitHub no muestra revisiones enviadas; las solicitudes de revisión pendientes no cuentan como aprobación. Todos apuntan a develop.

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

## Actualización de PR abiertos al 4 de diciembre de 2026

Se volvió a consultar GitHub el 4/12/2026. Los 12 PR registrados arriba continúan abiertos y sin revisiones enviadas. Se encontraron estos dos PR adicionales relacionados con la entrega ADSO-3145555; ninguno muestra una revisión enviada:

| Alcance | PR | Rama fuente → destino | Revisores solicitados | Estado consultado al 04/12 |
|---|---|---|---|---|
| Auditoría documental S8–S11 | [somnguard-docs #53](https://github.com/SomnGuard/somnguard-docs/pull/53) | docs/s8-s11-doc-audit-2026-12-01 → develop | ariel5253, Brayanperdomoo | Abierto; 0 revisiones enviadas; GitHub muestra 0 checks. |
| Entrega final SomnGuard | [ADSO-3145555 #15](https://github.com/code-sena/ADSO-3145555/pull/15) | final-delivery-somnguard → main | Ninguno | Abierto; 0 revisiones enviadas; no hay solicitud de revisión registrada. |

En los 14 PR abiertos consultados no aparecen revisiones enviadas. Las solicitudes de revisión pendientes no equivalen a aprobación. El PR de documentación #53 tiene dos revisores solicitados en GitHub, y el PR de entrega final #15 no tiene revisores asignados; ambos se incluyen en la solicitud de acompañamiento a los instructores. El PR #15 apunta a main porque pertenece al repositorio de entrega ADSO-3145555, no a uno de los repositorios de aplicación SomnGuard.
