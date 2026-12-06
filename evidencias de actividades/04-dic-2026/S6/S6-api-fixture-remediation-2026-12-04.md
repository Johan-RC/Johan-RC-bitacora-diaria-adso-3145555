# S6 — corrección de fixtures de pruebas API

**Fecha y hora:** 4 de diciembre de 2026, 07:52 (Bogotá)  
**Base:** SomnGuard/somnguard-api, develop en 0681d32  
**Rama:** codex/s6-api-test-fixtures-2026-12-04  
**Commit:** eb9098b, firmado y verificado localmente

## Hallazgos y acción

El escaneo Gitleaks v8.30.1 de los ocho historiales públicos había reportado 14 detecciones genéricas, todas en cinco archivos de pruebas del API. La lectura de contexto confirmó que eran datos de pruebas: una clave entregada a un validador simulado, contraseñas de escenarios HTTP y credenciales de prueba para un servidor LiveKit local. Los otros dos fixtures ya estaban marcados como claves de prueba. No se encontró una clave de producción en código.

Se reemplazaron los literales ambiguos por datos TEST_ONLY en cinco clases de prueba: autenticación de dispositivo, controladores HTTP, LiveKit, Evidence y Telemetry. No se modificó código de producción ni se reescribió el historial.

## Validación

- Gitleaks v8.30.1 sobre el árbol de la rama: 0 hallazgos.
- Maven: 23 pruebas aprobadas en cinco clases.
- Las pruebas HTTP necesitaron claves RSA de prueba generadas localmente para el perfil test. Los PEM temporales se borraron después de la ejecución; no se incluyeron en el commit.
- Los otros árboles locales de API, App, DB, Device, Docs, Portal, website y configuración org fueron escaneados con redacción completa. App, DB, Docs, Portal, website y configuración org no dieron hallazgos. El árbol local de Device solo produjo detecciones en dependencias de .venv y en data/device_identity.json, ignorado por Git.
- La copia API existente contiene .env y archivos PEM ignorados por Git. No se leyó su contenido ni se puede afirmar si sus valores locales son vigentes. Ninguno aparece en el commit ni en la rama S6.

## Publicación y pendiente

La rama quedó publicada desde develop. GitHub rechazó la creación del PR por el error 403 Resource not accessible by integration. No hay PR, ejecución de CI ni solicitud de revisores para esta rama. Enlace para abrirlo manualmente: https://github.com/SomnGuard/somnguard-api/compare/develop...codex/s6-api-test-fixtures-2026-12-04

La corrección local de S6 está preparada, pero su aceptación formal requiere CI y revisión del PR. La autenticidad de los archivos locales ignorados queda sin verificar, sin exponer sus contenidos.

## Actualización posterior al corte — 6 de diciembre de 2026

La revisión anterior decía que la rama no tenía PR por el 403 recibido al intentar crearlo el 4/12. La consulta actual de GitHub confirma que luego quedó abierto [somnguard-api #74](https://github.com/SomnGuard/somnguard-api/pull/74), desde `codex/s6-api-test-fixtures-2026-12-04` hacia `develop`. El workflow `CI/CD Pipeline` del head `eb9098b` finalizó exitosamente en [run 47491572507](https://github.com/SomnGuard/somnguard-api/actions/runs/47491572507). GitHub muestra revisores solicitados y la API de revisiones aún no registra envíos. No está fusionado.

Esta actualización no cambia la limitación central de S6: los archivos locales ignorados `.env`, PEM y `device_identity.json` no se leyeron, y no existe confirmación de sus responsables sobre vigencia o rotación. No se declara cero secretos vigentes en todas las máquinas.
