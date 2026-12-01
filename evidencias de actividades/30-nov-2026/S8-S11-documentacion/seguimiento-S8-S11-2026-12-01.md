# Seguimiento S8/S11 — 1 de diciembre de 2026

El cuadro asigna S8 y S11 al 30/11. Esta continuación se trabajó el 1/12 y se registra en su fecha real.

## S8 — referencias y declaración de IA

- Se añadió la discrepancia de Fowler: la página vigente de Martin Fowler está fechada el 18/01/2024; la versión histórica coescrita por Martin Fowler y Matthew Foemmel está fechada el 10/09/2000. La entrada del artículo combina 2006 y ambos autores, combinación que las páginas oficiales consultadas no respaldan.
- Se conservan correcciones candidatas para Dinges et al. (1998), Forsgren et al. (2021) y el uso de sentence case APA 7. La referencia SPACE no se ofrece como sustituto de la fuente DORA.
- Se preparó una declaración de IA precisa para los informes y los archivos tocados. No se atribuye uso de IA a documentos previos ni a otros autores. Siguen sin declaración confirmada los otros repositorios y el PDF final.
- No se modificó el artículo PDF: los archivos `.tex`/`.bib` de `articulo-aplicada` no están en el clon, los repositorios consultados ni la búsqueda conectada. Falta localizar la fuente, corregirla, regenerar los formatos y validar todo el pareo cita/referencia.

## S11 — comparación documental

Se completó una matriz de discrepancias entre requisitos/trazabilidad, diseño, pruebas, manual, app y artículo. La estrategia de pruebas ahora registra el umbral del plan y el corte histórico: API 70,06 % (197 pruebas), device 70,27 % (273) y portal 72,01 % (139). No se infiere cobertura integral; DB no tiene una métrica de líneas comparable en esta evidencia y la app no fue medida en ese corte. La estrategia también deja explícita la verificación de `main` tras promover cambios por el flujo de ambientes.

Quedan anotados cinco espacios “Captura pendiente” del manual, estados documentales “En progreso” y necesidad de fijar la matriz de requisitos al commit de release. Por eso S11 queda completada como revisión y anotación de diferencias, pero la sincronización del paquete documental con un release sigue pendiente.

## Cambio documental propuesto

- Rama desde `develop`: `codex/s8-s11-doc-audit-2026-12-01`.
- Commit SSH firmado: `10fd7f5` — https://github.com/SomnGuard/somnguard-docs/commit/10fd7f5
- Archivos: README del repositorio; estrategia de pruebas; README de la publicación española; informe de reconciliación S11; auditoría APA 7 S8.
- La rama está publicada y propone cambios hacia `develop`. El conector de GitHub devolvió 403 al intentar crear el PR. No se registra un PR hasta que se complete su creación por un medio autorizado.

## Estado honesto al cierre del día

La revisión y la evidencia de S8/S11 están preparadas y publicadas en una rama. La actividad del 30/11 no se marca como completamente conforme: faltan el fuente editable del artículo, correcciones APA en los PDF y declaraciones de uso de IA confirmadas para cada documento/repositorio. S11 tiene su cotejo y diferencias registradas; falta ejecutar las actualizaciones documentales que dependen del release y de capturas actuales.

## Fuentes primarias añadidas

- Registro oficial NHTSA DOT-HS-808-762: https://rosap.ntl.bts.gov/view/dot/2518
- ACM, artículo SPACE: https://doi.org/10.1145/3454122.3454124
- Fowler, versión vigente: https://martinfowler.com/articles/continuousIntegration.html
- Fowler y Foemmel, versión histórica: https://martinfowler.com/articles/originalContinuousIntegration.html
- Guía APA: https://apastyle.apa.org/instructional-aids/creating-reference-list.pdf

## Declaración de uso de IA

OpenAI Codex asistió en la búsqueda de fuentes primarias y en la redacción de este seguimiento. La declaración aplica solo al trabajo de auditoría realizado el 1/12/2026.
