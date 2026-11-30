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


## Aclaración de ramas — 29/11/2026

Por la regla indicada por Johan, los PR de SomnGuard deben salir de ramas basadas en `develop` y apuntar a `develop`; no se abrirán PR hacia `QA`, `staging` ni `main`. Las ramas candidatas basadas en `main` que se habían publicado para device y portal no se usarán para revisión. Se conservaron sin modificarlas ni eliminarlas.

- API: `recovery/2026-11-28-s5-coverage`, base `develop` (`0681d32`), commit `ade6dab`.
- Device: `recovery/2026-11-28-s5-coverage-develop`, base `develop` (`d6f972f`), commit `8ae8648`.
- Portal: `recovery/2026-11-28-s5-coverage-develop`, base `develop` (`e872c0d`), commits `be43712` y `6091a40`.

Las ramas device y portal corregidas se publicaron en `origin` el 29/11. No hay PR S5 abierto ni CI remoto de estos cambios. El Acta pide CI verde sobre `main`, criterio que queda sin resolver frente al flujo de PR autorizado por Johan; no se cambiará el destino sin instrucción del instructor. También sigue pendiente definir si `somnguard-db` requiere una métrica de cobertura aplicable. S5 no se declara cerrada.


## CI de `main` verificado — 29/11/2026

Se revisaron las últimas ejecuciones principales publicadas en `main`:

- API: `CI/CD Pipeline` concluyó exitosamente en el commit `a80b4a9` (7/11; [ejecución](https://github.com/SomnGuard/somnguard-api/actions/runs/42424602578)). El flujo separado `Deploy API Production` de ese mismo commit falló ([ejecución](https://github.com/SomnGuard/somnguard-api/actions/runs/42424877214)); no es el job de CI.
- Device: `Device CI` concluyó exitosamente en `main` el 8/11 ([ejecución](https://github.com/SomnGuard/somnguard-device/actions/runs/42535655877)).
- Portal: `Portal CI` concluyó exitosamente en `main` el 7/11 ([ejecución](https://github.com/SomnGuard/somnguard-portal/actions/runs/42424626239)).

Las ramas S5 con las mediciones nuevas siguen basadas en `develop`; todavía no tienen CI de PR. La política de ramas exige que los PR apunten a `develop`. Si el instructor interpreta que el CI de `main` debe ejecutar específicamente estos nuevos commits, esa forma de validarlo requiere aclaración. El alcance de cobertura para `somnguard-db` también queda por confirmar.
