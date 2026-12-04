# P-J8 — comparación de diagramas de actividades

**Fecha de comprobación:** 4 de diciembre de 2026<br>
**Resultado técnico:** comparación de las cuatro fuentes; igualdad de contenido verificada por SHA de blob de Git.<br>
**Pendiente:** incorporar la explicación al paquete final, si los instructores confirman el destino, y sustentarla oralmente en vivo.

## Qué se comparó

Se comparó cada fuente canónica de `SomnGuard/somnguard-docs` en `main` con la copia incluida en la rama `final-delivery-somnguard` de la PR [code-sena/ADSO-3145555 #15](https://github.com/code-sena/ADSO-3145555/pull/15). Los SHA de blob coinciden en los cuatro pares:

| Diagrama | Fuente canónica | Copia de la entrega | SHA de blob en ambos |
|---|---|---|---|
| Registro de cuenta | [somnguard-docs](https://github.com/SomnGuard/somnguard-docs/blob/main/docs/08-uml/diagrams/source/ac-account-registration.mmd) | [ADSO-3145555](https://github.com/Johan-RC/ADSO-3145555/blob/final-delivery-somnguard/04-final-delivery/08-somnguard/02-software-analysis/diagrams/source/ac-account-registration.mmd) | `41f9335657bf73eef7d33127a03a07548a2d107b` |
| Detección de evento | [somnguard-docs](https://github.com/SomnGuard/somnguard-docs/blob/main/docs/08-uml/diagrams/source/ac-event-detection.mmd) | [ADSO-3145555](https://github.com/Johan-RC/ADSO-3145555/blob/final-delivery-somnguard/04-final-delivery/08-somnguard/02-software-analysis/diagrams/source/ac-event-detection.mmd) | `8cd3992dc4a1ec0a2002ca2bfbd9f55dcd57757a` |
| Sincronización offline | [somnguard-docs](https://github.com/SomnGuard/somnguard-docs/blob/main/docs/08-uml/diagrams/source/ac-offline-sync.mmd) | [ADSO-3145555](https://github.com/Johan-RC/ADSO-3145555/blob/final-delivery-somnguard/04-final-delivery/08-somnguard/02-software-analysis/diagrams/source/ac-offline-sync.mmd) | `68061510a4bf745108a164e8d8faa55c54b97199` |
| Generación de reporte | [somnguard-docs](https://github.com/SomnGuard/somnguard-docs/blob/main/docs/08-uml/diagrams/source/ac-report-generation.mmd) | [ADSO-3145555](https://github.com/Johan-RC/ADSO-3145555/blob/final-delivery-somnguard/04-final-delivery/08-somnguard/02-software-analysis/diagrams/source/ac-report-generation.mmd) | `7f34d1eb720ecef1174e5df9eff0a1b829a08edc` |

## Trazabilidad y participación reportada

El historial accesible de `somnguard-docs` atribuye a `CristianJPalma` el commit [b5d1cbaa](https://github.com/SomnGuard/somnguard-docs/commit/b5d1cbaa3e0cd671b76d4a06ab0ddb35cb436310), fechado el 19 de agosto de 2026, cuyo mensaje indica que incorpora diagramas de secuencia, actividad, estado y clase. El índice canónico también lista las cuatro fuentes `ac-*.mmd`.

La bitácora del 17 de noviembre registra la confirmación de Johan: Cristian elaboró esos cuatro diagramas; su aporte consistió en opiniones, consejos y orientación sobre cómo realizarlos. Esta explicación distingue copia idéntica de autoría: **Johan no reclama la creación original de estas cuatro fuentes**. La declaración de participación debe ser confirmada por Johan antes de la sustentación.

## Límites de esta evidencia

La coincidencia de SHA demuestra igualdad byte a byte de cada archivo en las referencias consultadas; por sí sola no demuestra quién ideó cada decisión de diseño. La atribución de contribución individual en el párrafo anterior proviene de la declaración de Johan registrada en su bitácora. Este archivo no reemplaza la explicación oral en vivo que solicita P-J8.

## Declaración de uso de IA

OpenAI Codex asistió el 4 de diciembre de 2026 en la comparación de los SHA de Git, la consulta del historial accesible y la redacción de este informe. Johan debe revisar y confirmar la declaración antes de presentarlo.
