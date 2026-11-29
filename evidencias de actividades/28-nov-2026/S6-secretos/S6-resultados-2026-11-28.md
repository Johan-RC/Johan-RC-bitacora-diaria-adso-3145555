# S6 — revisión de secretos, recuperación del 25/11 ejecutada el 28/11/2026

Se analizó el árbol de trabajo y el historial completo de los cinco repositorios locales SomnGuard con Gitleaks v8.30.1. Los informes JSON se generaron con redacción total de los valores; este documento no conserva contraseñas, tokens ni claves.

| Repositorio | Árbol de trabajo | Historial Git | Clasificación observada |
|---|---:|---:|---|
| `somnguard-api` | 14 coincidencias | 17 coincidencias | El árbol incluye `.env` y claves PEM locales ignoradas, fixtures de pruebas y copias generadas en `target/`. Las coincidencias del historial son patrones genéricos de claves en datos de pruebas; no apareció una clave PEM ni el `.env` en el historial escaneado. |
| `somnguard-device` | 22 coincidencias | 0 | La mayoría procede de archivos de paquetes instalados dentro de `.venv`; también se detectó `data/device_identity.json`, que está ignorado por Git y no está rastreado. |
| `somnguard-db` | 0 | 0 | Sin coincidencias. |
| `somnguard-docs` | 0 | 0 | Sin coincidencias. |
| `somnguard-portal` | 0 | 0 | Sin coincidencias. |

Los archivos locales detectados en API y device están excluidos del seguimiento de Git. La inspección no confirmó secretos de producción en el árbol rastreado ni en el historial. Sin embargo, no se comprobó la vigencia/revocación de las credenciales de desarrollo que permanecen en archivos ignorados; por eso S6 queda **parcial**, no aprobada como “cero secretos vigentes”. No se eliminaron ni rotaron esos valores para evitar romper los servicios locales sin una validación de sus dependencias.

## Informes

- `S6-scan-summary-2026-11-28.txt`: resumen sin valores secretos.
- `somnguard-*-tree.json` y `somnguard-*-history.json`: reportes Gitleaks con redacción del 100%.

El barrido del árbol incluyó directorios generados y el entorno virtual de device, lo que explica falsos positivos de paquetes. La verificación de revocación/rotación de los archivos ignorados sigue pendiente para el cierre formal.
