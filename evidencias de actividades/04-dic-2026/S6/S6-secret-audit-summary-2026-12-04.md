# S6 — resumen de auditoría de secretos

**Fecha:** 4 de diciembre de 2026<br>
**Resultado:** no se puede declarar CUMPLE todavía.

Se ejecutó Gitleaks v8.30.1 fijado por digest sobre los ocho repositorios públicos visibles de SomnGuard, revisando los árboles y el historial accesible. El reporte con valores redactados queda en el archivo local de preparación; este resumen no copia valores que puedan parecer credenciales.

El escaneo registró 14 coincidencias `generic-api-key`, todas en cinco archivos de prueba del repositorio API y siete ubicaciones archivo/línea; varias se repiten en commits históricos. Seis tienen patrones claramente sintéticos; las ocho restantes no se clasifican como falsas positivas sin confirmación de quien mantiene esos tests. El fixture de LiveKit incluye un literal de 52 caracteres sin marcador sintético evidente. La tabla de ubicaciones redactadas está en [`S6-finding-locations-redacted`](./S6-finding-locations-redacted-2026-12-04.md). El escaneo no encontró patrones en otros siete repositorios ni fuera de tests del API; eso no acredita por sí solo que los fixtures sean falsos positivos.

La auditoría previa encontró archivos locales ignorados de desarrollo (`.env`, material PEM y `device_identity.json`) que no forman parte del historial público. Su vigencia o rotación no se certificó en esta auditoría. Por eso el resultado no equivale a una certificación de “cero secretos vigentes” en todas las máquinas.

**Pendiente:** revisión de las ocho coincidencias por un responsable de API y confirmación del alcance/rotación de secretos locales ignorados. No se publica aquí ningún valor, token, clave o contenido de esos archivos.
