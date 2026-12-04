# Reintento de solicitudes de revisión — 4 de diciembre de 2026

Hora de consulta: aproximadamente 10:01 (Bogotá). Con autorización expresa de Johan, se intentó solicitar revisión a `ariel5253`, `cjsarasty456` y `javierpintod` en estos PR abiertos:

| Repositorio | PR | Resultado |
|---|---:|---|
| `SomnGuard/somnguard-api` | #68 | GitHub API respondió `403 Resource not accessible by integration`. |
| `SomnGuard/somnguard-api` | #69 | GitHub API respondió `403 Resource not accessible by integration`. |
| `SomnGuard/somnguard-device` | #30 | GitHub API respondió `403 Resource not accessible by integration`. |
| `SomnGuard/somnguard-device` | #31 | GitHub API respondió `403 Resource not accessible by integration`. |
| `SomnGuard/somnguard-device` | #32 | GitHub API respondió `403 Resource not accessible by integration`. |
| `SomnGuard/somnguard-portal` | #18 | GitHub API respondió `403 Resource not accessible by integration`. |
| `SomnGuard/somnguard-docs` | #53 | GitHub API respondió `403 Resource not accessible by integration`. |
| `code-sena/ADSO-3145555` | #15 | GitHub API respondió `403 Resource not accessible by integration`. PR abierto, fuente `final-delivery-somnguard`, destino `main`. |

La integración no modificó las solicitudes existentes en esos ocho PR. Los seis PR de Code SENA (`design-software-web-shell` #29/#49/#50/#51, `design-software-design-system` #10 y `design-software-frontend-platform` #12) ya muestran la terna solicitada `cjsarasty456`, `ariel5253` y `javierpintod`.

El PR #15 correcto está en `code-sena/ADSO-3145555` (no en `Johan-RC/ADSO-3145555`); su metadata se leyó antes de intentar la solicitud. El conector GitHub disponible no tiene permiso para enviar las ocho solicitudes rechazadas. Las 14 listas de revisiones siguen requiriendo revisión humana: las solicitudes pendientes no equivalen a aprobaciones.

Reconsulta de revisiones a las 10:11 (Bogotá): la API devolvió 0 revisiones enviadas en cada uno de los 14 PR auditados. Esta consulta fue de solo lectura; los estados abiertos se observaron en los metadatos consultados a las 09:35.
