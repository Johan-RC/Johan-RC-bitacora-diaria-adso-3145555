# Solicitudes de revisión y estado de los PR — 4 de diciembre de 2026

**Consulta:** 4/12/2026, 06:37 (Bogotá).<br>
**Autorización:** Johan confirmó que se enviaran las solicitudes a `ariel5253`, `cjsarasty456` y `javierpintod` en los PR abiertos del plan.<br>
**Resultado:** las operaciones de solicitud fueron aceptadas en seis PR y rechazadas por permisos en ocho. Se volvió a consultar cada lista de revisiones y las listas de revisores actuales.

## Solicitudes aceptadas y estado actual

La API de GitHub aceptó la operación para los siguientes PR y muestra actualmente a los tres instructores solicitados:

| Ítem | PR | Revisores solicitados actualmente | Revisiones presentadas |
|---|---|---|---:|
| P-J1 | [web-shell #29](https://github.com/code-sena/design-software-web-shell/pull/29) | `cjsarasty456`, `ariel5253`, `javierpintod` | 0 |
| P-J2 | [design-system #10](https://github.com/code-sena/design-software-design-system/pull/10) | `cjsarasty456`, `ariel5253`, `javierpintod` | 0 |
| P-J3 | [frontend-platform #12](https://github.com/code-sena/design-software-frontend-platform/pull/12) | `cjsarasty456`, `ariel5253`, `javierpintod` | 0 |
| P-J4/P-J5 | [web-shell #49](https://github.com/code-sena/design-software-web-shell/pull/49) | `cjsarasty456`, `ariel5253`, `javierpintod` | 0 |
| P-J6 | [web-shell #50](https://github.com/code-sena/design-software-web-shell/pull/50) | `cjsarasty456`, `ariel5253`, `javierpintod` | 0 |
| P-J7 | [web-shell #51](https://github.com/code-sena/design-software-web-shell/pull/51) | `cjsarasty456`, `ariel5253`, `javierpintod` | 0 |

La respuesta aceptada no permite afirmar que se haya generado una notificación nueva cuando el revisor ya figuraba asignado; acredita el estado de la solicitud y la lista resultante.

## Solicitudes bloqueadas

GitHub devolvió `403 Resource not accessible by integration` al solicitar revisores en estos ocho PR:

- [somnguard-api #68](https://github.com/SomnGuard/somnguard-api/pull/68) y [#69](https://github.com/SomnGuard/somnguard-api/pull/69)
- [somnguard-device #30](https://github.com/SomnGuard/somnguard-device/pull/30), [#31](https://github.com/SomnGuard/somnguard-device/pull/31) y [#32](https://github.com/SomnGuard/somnguard-device/pull/32)
- [somnguard-portal #18](https://github.com/SomnGuard/somnguard-portal/pull/18)
- [somnguard-docs #53](https://github.com/SomnGuard/somnguard-docs/pull/53)
- [ADSO-3145555 #15](https://github.com/code-sena/ADSO-3145555/pull/15)

Las siete PR de SomnGuard muestran actualmente `ariel5253` y `Brayanperdomoo`; no muestran a `cjsarasty456` ni `javierpintod`. La PR #15 muestra cero revisores solicitados. En la interfaz, #68 no ofrece a `cjsarasty456` ni `javierpintod`, y #15 indica que no hay revisores disponibles. Las capturas y sus hashes de esas limitaciones están en [`reviewer-availability-2026-12-04.md`](./reviewer-availability-2026-12-04.md).

## Revisión presentada

A las 06:37 se consultó la lista de revisiones de los 14 PR del plan: **14 de 14 devuelven cero revisiones presentadas**. Una solicitud de revisión no equivale a un comentario, aprobación ni integración en `develop`. El PR de entrega #15 apunta a `main` porque pertenece al repositorio independiente de entrega; los PR de código de los demás repositorios apuntan a `develop`.
