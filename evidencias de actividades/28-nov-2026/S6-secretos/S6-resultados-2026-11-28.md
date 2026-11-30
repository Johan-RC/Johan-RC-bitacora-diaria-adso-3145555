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


## Ampliación y cierre técnico del barrido — 29/11/2026

Se descargaron todas las ramas remotas de API, device, db, docs y portal; se escaneó el historial alcanzable de todas las referencias con `gitleaks git --log-opts="--all --full-history"`, y los árboles versionados de `main`, `develop` y las ramas S5 corregidas. Gitleaks 8.30.1 se verificó contra el digest publicado por GitHub.

- API: 21 coincidencias `generic-api-key` en el historial y 7 en cada snapshot versionado revisado (`main`, `develop` y la rama S5). Todas están bajo archivos de pruebas; no hay hallazgos de claves privadas ni patrones de credenciales de producción confirmados.
- Device, db, docs y portal: cero hallazgos en el historial de todas las ramas y en los árboles versionados revisados, incluidas las ramas S5.
- En el árbol de trabajo local permanecen archivos ignorados de desarrollo y artefactos generados. Se verificó que el API use endpoints locales/de red privada (PostgreSQL, MinIO/S3 y LiveKit loopback), que las credenciales de Brevo/FCM estén vacías, y que la identidad activa del device apunte a la API `loopback`. No se encontró evidencia de credenciales de producción compartidas en Git. Estos archivos siguen sin seguimiento y no se subieron.

Los JSON de evidencia conservan solo ruta relativa, línea, regla y commit corto; se eliminaron valores de coincidencia, fingerprints, autor, correo y rutas locales. Así, S6 queda **cerrada para los árboles versionados y el historial Git de los cinco repositorios**. Las credenciales de desarrollo locales se mantienen fuera del contenido publicado; este barrido no acredita que hayan sido rotadas y no deben añadirse a un commit.
