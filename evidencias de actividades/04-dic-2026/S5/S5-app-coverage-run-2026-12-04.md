# S5 App — ejecución de cobertura adicional (4 de diciembre de 2026)

- Rama publicada: `test/s5-app-coverage-2026-12-04`, basada en `develop` en `a1d4567`; HEAD firmado y publicado `e12b3ee` (pruebas y ajuste de auth en `32a318f`, corrección de tipos de pruebas en `e12b3ee`).
- Comando: `npm test -- --coverage --runInBand`.
- Resultado: 7 suites aprobadas y 49 pruebas aprobadas.
- Cobertura global —sin excluir pantallas ni reducir el alcance de `src`—: 7,98 % de líneas, 8,72 % de sentencias, 9,88 % de funciones y 9,23 % de ramas.
- Se añadieron pruebas para `authApi`, `devicesApi`, `usersApi` y `eventDisplay`. La cobertura de esos módulos probados quedó entre 95,94 % y 100 % según métrica. Para que `logout` se ejecute bajo Jest, `authApi` ahora importa `tokenStore` de forma estática; los tres escenarios de cierre de sesión pasan.
- `npx tsc --noEmit` terminó sin diagnósticos. `npm run lint` terminó con 0 errores y 3 advertencias preexistentes en `RegisterScreen.tsx`, `VerifyEmailScreen.tsx` y `VerifyResetCodeScreen.tsx`.
- Esta mejora **no satisface** el mínimo S5 de 70 % por repositorio. La medición incluye el código de interfaz y el resto de `src`; la mayor parte aún no tiene pruebas.
- Registros: `s5-app-coverage-2026-12-04-final.log`, `typecheck-final-2026-12-04.log` y `lint-2026-12-04-final.log`.
- SHA-256 test: `2705803A62745DF538ECB83597777B21BE2E2247E00BFB0EFE9640E6B289F62D`; TypeScript: `D465941429C0E19A49A167D3DAC14CACFEEA5537CEF221911AEA67026ACCE3E7`; lint: `EC48BC9D27C13A321189DBC384C4DD9FFD954B3612422546FADE514668EC5ECC`.
- Pendiente: ampliar cobertura hasta el umbral, abrir PR hacia `develop` y obtener CI y revisión. La rama no tiene PR; la integración de GitHub rechazó solicitudes de escritura con `403 Resource not accessible by integration`.

## Medición final en la rama publicada (4 de diciembre de 2026)

La ejecución de toda la suite en SomnGuard-app, sin excluir archivos de src, terminó en 23/23 suites y 191/191 pruebas aprobadas. Cobertura global: 70,49 % de líneas, 68,51 % de sentencias, 62,18 % de funciones y 59,64 % de ramas. El 70 % se supera en líneas; las otras tres métricas quedan por debajo, por lo que esta medición no prueba un umbral de 70 % en cada métrica.

Rama test/s5-app-coverage-2026-12-04, basada en develop (a1d4567cc6d502bb2edbcd6e61228f8022a3b77f), commit final firmado/publicado 0b6ee6e9b6822c58053b09d999f519e44aa2752d (test(app): raise coverage above 70 percent). npx tsc --noEmit terminó sin errores; npm run lint pasó sin errores ni advertencias. La prueba dirigida final de flujos de pantalla aprobó 29/29 pruebas.

GitHub no muestra estados asociados al commit ni una ejecución push. Se intentó crear un PR hacia develop y pedir revisores a los tres instructores; la integración respondió 403 Resource not accessible by integration. No existe un PR de esta rama, CI de PR ni solicitud de revisión enviada para ella. Por tanto, la medición local de cobertura de líneas es evidencia técnica, pero no cierra S5.

| Evidencia | SHA-256 |
|---|---|
| s5-app-full-suite-2026-12-04.log | 1704DABC4A59FEA178D79B448F9F19CD8B060EBC10A725685C0DE73CEF6029AC |
| s5-screen-workflows-final-2026-12-04.log | CCA515C632B2F6FC1813E5FF77AB779C55945E433C976EA84D2DFBA83B6D698B |
| s5-lint-final-2026-12-04.log | A11BBC9B8E813E46F42B0238096EB320A29A2573DBA1EA97EE405280E927E142 |
| typecheck-final-2026-12-04.log | D465941429C0E19A49A167D3DAC14CACFEEA5537CEF221911AEA67026ACCE3E7 |

El conjunto de S5 sigue pendiente de la revisión/CI de App, resolver Device #30/#31 (ambos fallan aunque #32 pasa), aclarar la métrica aplicable al repositorio DB y obtener validación de instructores. La tabla consolidada y los enlaces están en revisiones.md.