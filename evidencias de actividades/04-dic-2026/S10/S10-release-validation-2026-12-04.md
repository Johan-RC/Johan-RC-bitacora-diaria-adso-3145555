# S10 — validación del paquete de entrega y sus hashes

**Fecha de consulta:** 4 de diciembre de 2026, hora de Bogotá.<br>
**Resultado:** comprobaciones técnicas completadas para los seis repositorios de la solución; alcance del sitio web requiere confirmación.

## Release, etiquetas y ramas

Se compararon los doce archivos locales del Release con las doce entradas del manifiesto `SHA256SUMS.txt`: **12 de 12 hashes coinciden**, dos ZIP por cada uno de los seis repositorios siguientes. Las seis etiquetas `final-delivery-2026` existen y, al consultar la historia remota con profundidad de 100 commits, sus commits son ancestros de `main`.

| Repositorio | SHA de la etiqueta `final-delivery-2026` | CI de `main` consultado |
|---|---|---|
| [somnguard-api](https://github.com/SomnGuard/somnguard-api) | `b28e23abe08781a720b43b3580b32adb27e4f7c4` | [ejecución 42424602578](https://github.com/SomnGuard/somnguard-api/actions/runs/42424602578): éxito; Docker Publish [42424602389](https://github.com/SomnGuard/somnguard-api/actions/runs/42424602389): éxito |
| [somnguard-app](https://github.com/SomnGuard/somnguard-app) | `bf8a362cc869961e01e86207ca91e0d5a3910d4c` | [ejecución 42424615755](https://github.com/SomnGuard/somnguard-app/actions/runs/42424615755): éxito |
| [somnguard-db](https://github.com/SomnGuard/somnguard-db) | `cc0577299ee8292247c4e490cac02bb704ad4e8c` | [ejecución 40241563463](https://github.com/SomnGuard/somnguard-db/actions/runs/40241563463): éxito |
| [somnguard-device](https://github.com/SomnGuard/somnguard-device) | `f1fe810b66a922abb3f7172fa1d03022bc703faa` | [ejecución 42535655877](https://github.com/SomnGuard/somnguard-device/actions/runs/42535655877): éxito |
| [somnguard-docs](https://github.com/SomnGuard/somnguard-docs) | `412081c9afc86e6f3275c1c32652af3749334aee` | La consulta de `main` no devolvió ejecución en esta verificación |
| [somnguard-portal](https://github.com/SomnGuard/somnguard-portal) | `e2788d1961fd018439d98db673025f679549c4c4` | [ejecución 42424626239](https://github.com/SomnGuard/somnguard-portal/actions/runs/42424626239): éxito |

Las ramas `main` actualmente contienen commits posteriores a las etiquetas de corte; no se movieron ni se recrearon las etiquetas. La relación de ancestro se comprobó para los seis repositorios.

## Pull request de entrega

El [PR ADSO-3145555 #15](https://github.com/code-sena/ADSO-3145555/pull/15) está abierto. Su lista actual contiene 176 rutas y todas pertenecen a `04-final-delivery/08-somnguard/`. No tiene revisores disponibles en la interfaz y no apareció una ejecución de CI.

## Alcance pendiente de confirmar

El paquete y las seis etiquetas cubren API, App, DB, Device, Docs y Portal. El repositorio de sitio `SomnGuard/somnguard.github.io` queda excluido en el README del paquete y no tiene etiqueta verificada en esta revisión. Como el texto del Acta dice “todos los repositorios”, se debe confirmar con los instructores si el sitio entra en el alcance de S10 antes de declarar el ítem formalmente cumplido.
