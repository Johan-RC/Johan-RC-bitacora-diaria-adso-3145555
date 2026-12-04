# Revisión de CI fallida — S5 Device (4 de diciembre de 2026)

Se inspeccionaron los jobs `lint-and-test` de ambos PR del dispositivo. No se cambiaron ni cerraron los PR.

| PR | Workflow/job | Resultado observado |
|---|---|---|
| [#30](https://github.com/SomnGuard/somnguard-device/pull/30) | [run 46330174884](https://github.com/SomnGuard/somnguard-device/actions/runs/46330174884), job 141557936275 | Fallaron cuatro pruebas MediaPipe por ausencia de `libEGL.so.1`; dos pruebas de `manager` también esperaban el primer registro/alerta y no lo recibieron. Cobertura 69,51 %, debajo del gate 70 %. |
| [#31](https://github.com/SomnGuard/somnguard-device/pull/31) | [run 46331748941](https://github.com/SomnGuard/somnguard-device/actions/runs/46331748941), job 141562947799 | Cuatro pruebas MediaPipe fallaron porque faltaba `libGLESv2.so.2`; 269 pasaron. Cobertura 69,64 %, debajo del gate 70 %. |

El workflow que usa #31 instala `libegl1`, pero no `libgles2`, paquete que provee `libGLESv2.so.2`. Existe la rama firmada `codex/s5-device-coverage-ci-fix-2026-11-29-v2` (commit `fc524b79e66cfb062a236782d13723a7f2d86488`, basada en `develop`) que añade `libgles2`. Intenté avanzar la rama que alimenta el PR #31 con ese commit: GitHub rechazó el push por la regla del repositorio `Changes must be made through a pull request` (GH013). No forcé cambios ni evadí la regla.

Queda pendiente que un instructor/maintainer decida cómo revisar el arreglo por PR sin duplicar el trabajo ya abierto; después debe correr CI otra vez. El PR #30 conserva además los fallos propios de sus pruebas de manager; #31 incluye la corrección de timestamps, pero sigue sin CI verde hasta validar MediaPipe y alcanzar el umbral real de cobertura.
