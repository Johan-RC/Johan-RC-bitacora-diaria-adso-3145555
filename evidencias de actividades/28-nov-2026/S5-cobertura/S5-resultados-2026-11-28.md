# S5 — cobertura, recuperación del 25/11 ejecutada el 28–29/11/2026

El cuadro maestro asignó S4, S5 y S6 al 25 de noviembre. Este bloque se recuperó con actividad real el 28 y 29 de noviembre; las fechas no se retrofechan. El Acta 11 pide cobertura unitaria de al menos 70 % por repositorio y CI verde.

| Repositorio | Cobertura local de líneas | Pruebas | CI remoto del PR |
|---|---:|---:|---|
| somnguard-api | **70,06 %** (3.671/5.240) | 197 | PR #69: build-and-test verde ([job](https://github.com/SomnGuard/somnguard-api/actions/runs/46330063964/job/141557584663)) |
| somnguard-device | **70,27 %** (3.240/4.611) | 273 | PR #32: lint-and-test verde ([job](https://github.com/SomnGuard/somnguard-device/actions/runs/46332974579/job/141566809451)) |
| somnguard-portal | **72,01 %** (2.661/3.695) | 139 | PR #18: build-lint-test verde ([job](https://github.com/SomnGuard/somnguard-portal/actions/runs/46332561968/job/141565499591)) |

Los tres PR tienen como rama base develop, de acuerdo con la regla de flujo indicada por Johan. Se mantienen abiertos para revisión; no se fusionó ninguno. Los PR #30 y #31 de device también siguen abiertos como candidatas anteriores. El PR #32 incorpora la corrección del runtime GLES que hizo pasar el CI.

## Alcance pendiente de aclaración

En somnguard-db se comprobó aplicar y revertir migraciones Liquibase en un entorno aislado, pero no se obtuvo una métrica de cobertura unitaria comparable con los tres repositorios de aplicación. Falta que el instructor confirme si somnguard-db se evalúa bajo S5 y qué métrica corresponde.

El texto de S5 en el Acta solicita CI verde sobre main; el flujo de PR establecido por Johan dirige los cambios desde ramas basadas en develop hacia develop. Los tres PR actuales tienen CI verde en sus cabezas, pero eso no demuestra CI de esos commits sobre main. No se cambió el destino de ningún PR; la conciliación de ambos requisitos queda pendiente de instrucción.

## Estado

S5 **supera localmente el umbral y tiene CI de PR verde en API, device y portal**. El resultado de cobertura de somnguard-db y el criterio de CI en main siguen sujetos a aclaración. Por eso se deja evidencia técnica y no se presenta como aceptación formal cerrada.

Los logs locales y reportes de cobertura continúan en esta carpeta. El registro consolidado del bloque y S4/S6 está en evidencias de actividades/25-nov-2026/S4-S6/README.md.
