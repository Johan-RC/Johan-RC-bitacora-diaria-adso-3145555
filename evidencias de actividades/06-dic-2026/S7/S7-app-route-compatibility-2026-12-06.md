# S7 — comprobación de rutas internas de App

**Fecha:** 6 de diciembre de 2026, posterior al corte del Acta.
**PR:** [somnguard-app #39](https://github.com/SomnGuard/somnguard-app/pull/39), rama `codex/s7-app-english-routes-comments-2026-12-04` → `develop`.

## Comprobación realizada

Se revisó el árbol fuente de la rama y se buscó en `src` referencias internas a las ocho rutas antiguas (`cuenta`, `dispositivo`, `notificaciones`, `preferencias`, `privacidad-de-datos`, `seguridad`, `soporte` y `verificar-correo`). `git grep` no encontró referencias a esos slugs. El árbol actual contiene los archivos de rutas `account`, `device`, `notifications`, `preferences`, `privacy`, `security`, `support` y `verify-email`; las pantallas y referencias internas del diff usan esos nombres.

La ejecución de CI del PR [#12 / App CI](https://github.com/SomnGuard/somnguard-app/actions/runs/47500205144) terminó correctamente. GitHub no registra revisiones presentadas.

## Límite

La búsqueda confirma consistencia estática de las referencias dentro del código versionado de `src`; no verifica enlaces profundos externos, URLs guardadas en instalaciones, enlaces distribuidos por correo ni compatibilidad retroactiva. El PR conserva esa pregunta para revisión del equipo. Esta comprobación no se atribuye al corte del 4/12.

## Uso de IA

OpenAI Codex asistió en la búsqueda de referencias y en la redacción de este registro el 6 de diciembre de 2026.

## Seguimiento — compatibilidad hacia atrás añadida

Para mantener utilizables los enlaces/rutas anteriores, se agregaron ocho rutas alias en src/app/(tabs)/profile: cuenta → account, dispositivo → device, notificaciones → notifications, preferencias → preferences, privacidad-de-datos → privacy, seguridad → security, soporte → support y verificar-correo → verify-email. Cada alias redirige a la ruta inglesa y no cambia la pantalla de destino ni la sesión.

La prueba nueva cubre los ocho destinos. Validación local del árbol actual:
- npm test -- --runInBand: 3 suites, 15 pruebas aprobadas.
- npx tsc --noEmit: aprobó.
- npm run lint: 0 errores y 3 advertencias preexistentes en RegisterScreen, VerifyEmailScreen y VerifyResetCodeScreen.

Este cambio sigue local en la rama source del PR #39 y aún no está publicado; por tanto el CI verde citado arriba corresponde al head anterior. Después de publicar este commit debe ejecutarse CI de nuevo. No se consultaron enlaces externos guardados o métricas de uso; los aliases cubren el acceso por los slugs antiguos sin afirmar que existan consumidores externos.