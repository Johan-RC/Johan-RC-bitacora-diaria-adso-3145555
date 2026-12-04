# S5 — cobertura global de SomnGuard App

**Fecha:** 4 de diciembre de 2026, Bogotá.<br>
**Rama y commit:** `main`, `9057988d8d769e3a69c9f0319dbba14112c82611` (7 de noviembre de 2026).<br>
**CI en main:** App CI, ejecución [#7](https://github.com/SomnGuard/somnguard-app/actions/runs/42424615755), resultado `success`.

## Medición reproducible

En una copia temporal del directorio `SomnGuard-app` extraído del commit de `main`, se instalaron dependencias con `npm ci --ignore-scripts --no-audit --no-fund` y se ejecutó `npm test -- --coverage --runInBand`. Jest completó 2 suites y 7 pruebas.

El `jest.config.js` original no declara `collectCoverageFrom`; por defecto el reporte solo cubría los tres módulos importados por las pruebas. Para medir el alcance del repositorio se añadió temporalmente en la copia de auditoría `src/**/*.{ts,tsx}`, excluyendo declaraciones y archivos de prueba. La configuración del `main` remoto no se modificó.

| Alcance del reporte | Sentencias | Ramas | Funciones | Líneas |
|---|---:|---:|---:|---:|
| Solo los módulos importados por las pruebas existentes | 60,74 % | 36,53 % | 46,42 % | 72,72 % |
| Todo `src` (`collectCoverageFrom` temporal; 87 archivos, 9.023 líneas) | 2,49 % | 0,94 % | 2,21 % | 2,53 % |

La métrica de 72,72 % no representa cobertura global de la app. El workflow de CI ejecuta `npm test -- --runInBand`, sin la opción `--coverage` ni un umbral configurado; por eso el CI verde no prueba que se haya alcanzado 70 %.

## Resultado y alcance

La medición global de `main` no alcanza 70 %. El repositorio `somnguard-db` contiene migraciones Liquibase y no tiene una métrica comparable de cobertura unitaria en el registro consultado; se necesita que el instructor aclare si aplica la misma métrica y qué método acepta para migraciones.

Se hizo una exploración no publicada, en una copia temporal de `develop`, con una suite de pruebas para `validation.ts`: sus cuatro indicadores llegaron a 100 % y el resultado global de `src` subió a 3,39 % de líneas. La mejora quedó en la copia de auditoría, no se publicó como PR porque no acredita el umbral del repositorio completo. No se atribuye ese cambio temporal a `main` ni se declara S5 cumplido.
