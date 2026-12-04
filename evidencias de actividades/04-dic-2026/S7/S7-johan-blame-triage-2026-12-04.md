# S7 — triage de candidatos atribuidos a Johan

**Fecha:** 4 de diciembre de 2026, 06:37 (Bogotá).<br>
**Alcance del contraste:** candidatos heurísticos de contenido fuente en `main` y `develop` de los ocho repositorios SomnGuard visibles.<br>
**Resultado:** triage de autoría de los candidatos propios completado; el ítem S7 global sigue pendiente de validación de responsables.

## Método y resultado

Se filtraron del reporte `s7-main-develop-language-audit.json` los candidatos de `main` y `develop`: 576 entradas en 250 grupos únicos de repositorio/rama/archivo. Se ejecutó `git blame` sobre cada grupo; no hubo fallos de atribución. El barrido encontró 18 coincidencias atribuidas a Johan, que son las mismas nueve líneas repetidas entre `main` y `develop`, en `somnguard-app/SomnGuard-app/src/features/auth/screens/RegisterScreen.tsx` (93, 96, 97, 99, 100, 112, 115, 118 y 121).

La inspección del archivo mostró que las coincidencias son palabras en español dentro del texto visible de términos y condiciones durante el registro: explicaciones para el usuario sobre la plataforma, el dispositivo, la cuenta, los datos y la eliminación de cuenta. No son nombres de variables, funciones, comentarios, logs, rutas, nombres de tablas ni mensajes de commit. No se cambió ese texto legal/de interfaz porque su idioma parece deliberado y traducirlo requiere decisión del responsable del producto.

## Clasificación

- No se confirmó un incumplimiento en identificadores, comentarios, logs, rutas, tablas o mensajes de commit atribuible a Johan en los candidatos de `main` y `develop` revisados.
- Las coincidencias propias se clasifican como texto de interfaz/condiciones legales en español, sujeto a confirmar si el alcance de S7 exige también que el contenido visible al usuario esté en inglés.
- El barrido de otras contribuciones aún contiene candidatos de otros autores y contratos que solo sus responsables pueden validar. No se declara S7 globalmente cumplido.

El reporte de candidatos contiene fragmentos sin clasificación y permanece local, sin publicar. Este resumen conserva únicamente las ubicaciones y la clasificación necesaria para la bitácora.
