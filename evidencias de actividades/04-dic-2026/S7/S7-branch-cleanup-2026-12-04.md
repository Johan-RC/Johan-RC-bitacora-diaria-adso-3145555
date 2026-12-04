# S7 — cambios preparados en ramas para revisión

**Fecha:** 4 de diciembre de 2026.<br>
**Estado:** ramas publicadas; S7 no se declara cerrado.

## Cambios publicados

Los seis commits siguientes parten del `develop` vigente al crear las ramas. La comparación actual de GitHub muestra `ahead_by: 1` y `behind_by: 0` en cada repositorio. Las firmas locales reportan estado `G` (firma válida).

| Repositorio | Rama | Commit | Alcance |
|---|---|---|---|
| [API](https://github.com/SomnGuard/somnguard-api/compare/develop...codex/s7-api-english-comments-2026-12-04) | `codex/s7-api-english-comments-2026-12-04` | [`a9df189`](https://github.com/SomnGuard/somnguard-api/commit/a9df189b174347b4e2dc8131cb9b0c7cdedc0724) | Traducción de comentarios y mensajes de log seleccionados. |
| [App](https://github.com/SomnGuard/somnguard-app/compare/develop...codex/s7-app-english-routes-comments-2026-12-04) | `codex/s7-app-english-routes-comments-2026-12-04` | [`7078864`](https://github.com/SomnGuard/somnguard-app/commit/7078864a868a736449e8d6c04070f2b909fa8f5b) | Traducción de comentarios/logs seleccionados y cambio de ocho slugs internos del perfil a inglés, con sus referencias. |
| [DB](https://github.com/SomnGuard/somnguard-db/compare/develop...codex/s7-db-english-comments-2026-12-04) | `codex/s7-db-english-comments-2026-12-04` | [`3be2edc`](https://github.com/SomnGuard/somnguard-db/commit/3be2edc65ae7db7868caecb5c96e44db320ac9fb) | Traducción de comentarios SQL seleccionados; sin cambios de esquema. |
| [Device](https://github.com/SomnGuard/somnguard-device/compare/develop...codex/s7-device-english-comments-logs-2026-12-04) | `codex/s7-device-english-comments-logs-2026-12-04` | [`f0ef5d7`](https://github.com/SomnGuard/somnguard-device/commit/f0ef5d7c063ad8e441673dbefaba8fd43de0628b) | Traducción de comentarios y mensajes de log/impresión seleccionados. |
| [Portal](https://github.com/SomnGuard/somnguard-portal/compare/develop...codex/s7-portal-english-comments-2026-12-04) | `codex/s7-portal-english-comments-2026-12-04` | [`d2a40eb`](https://github.com/SomnGuard/somnguard-portal/commit/d2a40eb0fb583a281217f26eadef4893eb16520c) | Traducción de comentarios/logs seleccionados; se conservó el texto español visible para usuarios. |
| [Docs](https://github.com/SomnGuard/somnguard-docs/compare/develop...codex/s7-openapi-route-summaries-2026-12-04) | `codex/s7-openapi-route-summaries-2026-12-04` | [`d23a82e`](https://github.com/SomnGuard/somnguard-docs/commit/d23a82eef8dc54628675b7cac44e804efd206194) | Traducción al inglés de dos resúmenes de operaciones OpenAPI. |

## Validación y límites

- `git diff --check` terminó sin errores en las seis ramas.
- Un barrido léxico dirigido no basta para certificar el inglés de todo el código. La revisión posterior encontró comentarios españoles en líneas no modificadas; no se afirma cumplimiento global ni se presentan candidatos heurísticos como errores confirmados.
- En `somnguard-app` se renombraron rutas internas, por lo que hace falta revisar compatibilidad de enlaces y ejecutar pruebas. No se ejecutaron pruebas locales; no había dependencias instaladas en esa copia.
- GitHub no muestra ejecuciones CI de `push` ni estados asociados a estos seis commits. Tampoco hay CI de PR porque aún no existen PR.
- La integración rechazó los seis intentos de crear PR con `403 Resource not accessible by integration`. No se intentó eludir el bloqueo.

## Pendiente para revisión

Crear manualmente cada PR con destino `develop` desde los enlaces de comparación de la tabla. Después, revisar la compatibilidad de rutas de App, obtener CI verde y solicitar las revisiones autorizadas de `ariel5253`, `cjsarasty456` y `javierpintod` donde GitHub los ofrezca. La autorización para solicitar revisiones no equivale a tener un PR ni a una aprobación.
