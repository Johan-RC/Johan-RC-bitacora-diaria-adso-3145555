# S7 — resumen del barrido de idioma

**Fecha:** 4 de diciembre de 2026<br>
**Resultado:** barrido heurístico; no se declara CUMPLE.

Se ejecutó un detector de candidatos en los ocho repositorios visibles, limitado a contenido fuente de `main` y `develop`. Los números indican ubicaciones que requieren clasificación manual; no son errores confirmados. El detector no puede distinguir por sí solo comentarios, nombres internos, contratos API, campos de base de datos ni texto de interfaz.

| Repositorio | Candidatos en rutas/paths | Identificadores | Comentarios | Logs | Mensajes de commit |
|---|---:|---:|---:|---:|---:|
| API | 0 | 0 | 210 | 12 | 2 |
| App | 9 | 42 | 93 | 3 | 0 |
| DB | 0 | 0 | 36 | 0 | 0 |
| Device | 0 | 0 | 82 | 80 | 0 |
| Docs | 0 | 4 | 0 | 0 | 0 |
| Portal | 0 | 309 | 78 | 3 | 0 |
| Sitio | 0 | 3 | 1 | 0 | 0 |
| `.github` | 0 | 0 | 0 | 0 | 0 |

Las categorías “ruta/path” e “identificador” reflejan las columnas disponibles del detector y no prueban que cada candidato sea una ruta o un identificador prohibido por el Acta. El conteo debe depurarse archivo por archivo contra los campos enumerados por S7: identificadores, comentarios, logs, rutas, tablas y mensajes de commit. No se modificaron nombres o textos con posibles contratos externos. Los reportes crudos de candidatos se mantienen fuera de Git para no publicar fragmentos sin triage.

**Pendiente:** que los responsables de cada repositorio revisen los candidatos, confirmen contratos externos y corrijan lo que realmente incumpla el requisito de inglés.
