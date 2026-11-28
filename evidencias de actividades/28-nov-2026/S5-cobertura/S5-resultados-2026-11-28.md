# S5 — cobertura, 28 de noviembre de 2026

El criterio del cuadro maestro es al menos 70% de cobertura unitaria por repositorio y CI verde. Estos resultados son locales; los workflows de GitHub no se han ejecutado para estas ramas.

| Repositorio | Resultado local | Estado |
|---|---:|---|
| `somnguard-api` | 70.06% líneas (3,671/5,240); 197 pruebas; JaCoCo check pasó | Supera localmente el umbral |
| `somnguard-device` | 70.27% líneas (3,240/4,611); 273 pruebas; Ruff limpio | Supera localmente el umbral |
| `somnguard-portal` | 10.76% líneas (398/3,697); 35 pruebas pasaron | Incompleto: la ejecución falla el umbral global de 70% |

## Validaciones adicionales

- Portal: `npm run build` pasó y `npm run lint` terminó con código 0, con advertencias existentes.
- API: `docker compose --env-file .env.example config --quiet` y `docker build -q -t somnguard-api:s5-local .` pasaron. `mvn -B checkstyle:check` terminó con código 0, aunque reportó 1,001 violaciones no bloqueantes porque `failOnViolation` está desactivado.
- Los workflows de API y device se ajustaron para exigir el umbral y subir reportes. El workflow del portal ya mide y sube reporte; su cobertura global todavía falla.
- Commits locales firmados, aún sin publicar: API `ade6dab`, device `422ba2a` y portal `2d5eda4`. No se abrieron PR porque el portal no cumple todavía el umbral.

## Archivos adjuntos

- `api-jacoco-2026-11-28.xml`: reporte JaCoCo actual.
- `device-coverage-2026-11-28.xml`: cobertura XML de pytest-cov.
- `portal-lcov-2026-11-28.info` y `portal-summary-2026-11-28.json`: salida de Vitest/V8.
- Los archivos `*-baseline` conservan las medidas iniciales de hoy.

S5 permanece iniciada e incompleta. No se han publicado commits ni verificado CI remoto. Falta ampliar la cobertura real del portal hasta 70% y confirmar si `somnguard-db` y la validación Liquibase/rollback pertenecen al alcance.
