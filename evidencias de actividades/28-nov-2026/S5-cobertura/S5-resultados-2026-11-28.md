# S5 — cobertura, recuperación del 25/11 ejecutada el 28/11/2026

El cuadro maestro asignó S4, S5 y S6 al miércoles 25 de noviembre. El Acta 11 define para S5 cobertura de pruebas unitarias de al menos 70% por repositorio y CI verde. La medición que sigue se ejecutó el 28/11 y no se atribuye retroactivamente al día 25.

| Repositorio | Cobertura local de líneas | Pruebas | Resultado local |
|---|---:|---:|---|
| `somnguard-api` | **70.06%** (3,671/5,240) | 197 | JaCoCo check aprobado |
| `somnguard-device` | **70.27%** (3,240/4,611) | 273 | `pytest --cov-fail-under=70` aprobado; Ruff limpio |
| `somnguard-portal` | **72.01%** (2,661/3,695) | 139 | `vitest run --coverage` aprobado |

Las mediciones cubren los tres repositorios de aplicación. En `somnguard-db` se validó aplicar y revertir las migraciones Liquibase sobre un entorno aislado; el repositorio no produjo una medida de cobertura unitaria comparable. Como el criterio habla de cada repositorio de código, su inclusión y la métrica aplicable quedan por confirmar antes de declarar S5 cerrada. `somnguard-docs` no es un repositorio de código de aplicación.

## Verificaciones locales adicionales

- Portal: las 139 pruebas y el gate de líneas terminaron con código 0; `npm run build`, `npm run lint` y `git diff --check` pasaron. Oxlint mantuvo advertencias informativas existentes.
- API: el gate JaCoCo pasó; el archivo de ejecución conserva los resultados completos.
- Device: el gate de cobertura y Ruff pasaron.
- Base de datos: la verificación Liquibase de apply/rollback/reapply concluyó correctamente en el compose de prueba.
- Todavía no se han confirmado CI remotos para los commits de recuperación. Una ejecución verde anterior de `main` no valida estos cambios ni demuestra que el gate esté en la rama principal.

## Estado

S5 **cumple localmente en API, device y portal**, pero sigue **pendiente de cierre formal** hasta comprobar los CI remotos y aclarar el alcance/métrica de `somnguard-db`. Los cambios están publicados en ramas firmadas de recuperación: API `ade6dab` (`develop`), device `422ba2a` (`main`) y portal `75c98d8` (`main`). No se han abierto aún los PR de S5, por lo que no hay CI remoto de estos cambios ni integración en la rama objetivo.

## Evidencia

Los logs de pruebas y validación, reportes JaCoCo/Coverage.py/Vitest y la validación Liquibase están en esta carpeta. `baseline-s5-2026-11-28.md` conserva las cifras iniciales medidas antes de ampliar pruebas.
