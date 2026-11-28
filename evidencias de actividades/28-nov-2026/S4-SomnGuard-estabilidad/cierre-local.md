# S4 SomnGuard — validación local

**Fecha de ejecución:** 28 de noviembre de 2026
**Alcance:** completar las comprobaciones técnicas S4 programadas para el 24 y 25 de noviembre.
**Entorno:** API SomnGuard, PostgreSQL y S3Mock locales en Docker; pruebas del portal ejecutadas localmente.

## Resultados

| Requisito S4 | Comprobación | Resultado observado |
|---|---|---|
| Token inválido y solicitud incorrecta | `SecurityControllersHttpTest` | 7 pruebas pasaron; la prueba añadida verifica JWT inválido → 401 y registro mal formado → 400 sin traza ni nombres de clases internas en el cuerpo. |
| Listas vacías | `EventQueryServiceTest` | 6 pruebas pasaron; incluye respuesta vacía y paginación sin resultados. |
| Rutas protegidas | `RequireRole.test.tsx` | 4 pruebas pasaron; cubren redirección para sesión anónima y rol sin permiso. |
| Error seguro ante almacenamiento no disponible | `GlobalExceptionHandlerTraceTest` | 3 pruebas pasaron; el error de almacenamiento se traduce a 502 y no expone la causa interna. |
| Aislamiento ante caída parcial | Se detuvo solo el contenedor local S3Mock (`somnguard-api-minio-1`) durante la observación | S3Mock quedó `exited`; API permaneció `running / healthy`, `/actuator/health` respondió HTTP 200 y PostgreSQL siguió aceptando conexiones (`pg_isready`). Después se inició de nuevo S3Mock; API y PostgreSQL siguieron disponibles. |

## Comandos y evidencias reproducibles

- API: `mvn -Dtest=SecurityControllersHttpTest,GlobalExceptionHandlerTraceTest,EventQueryServiceTest test` — 16 pruebas, 0 fallos, 0 errores.
- Portal: `npm test -- src/app/router/guards/RequireRole.test.tsx` — 1 archivo y 4 pruebas pasaron.
- Checkstyle: `mvn -B -DskipTests checkstyle:check` terminó con `BUILD SUCCESS`; el plugin reportó 1001 violaciones y `failOnViolation=false`, por lo que este resultado no equivale a una revisión limpia del estilo.
- Los informes Surefire se archivan junto a este documento. La captura de Docker con S3Mock detenido y API/base de datos activos es `s4-docker-s3mock-stopped-api-db-running.png`; la captura de `/actuator/health` con estado `UP` durante la misma caída es `s4-api-health-up-during-s3mock-stop.png`.

## Estado de entrega

La verificación técnica local de S4 está completa. El cambio quedó publicado en el [PR #68 hacia `develop`](https://github.com/SomnGuard/somnguard-api/pull/68), desde `recovery/2026-11-28-s4-stability`. Al archivar esta evidencia, GitHub muestra 1 comprobación CI pendiente. La revisión de `ariel5253` quedó solicitada y pendiente; `cjsarasty456` y `javierpintod` no aparecen disponibles en el selector de revisores de este repositorio. El PR permanece abierto y no se fusionó.
