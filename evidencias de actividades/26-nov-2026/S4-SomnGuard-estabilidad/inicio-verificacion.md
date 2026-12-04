# S4 SomnGuard — inicio de verificación

**Fecha de trabajo:** 26 de noviembre de 2026  
**Alcance:** inicio de las comprobaciones de estabilidad del Acta 11, ítem S4.  
**Rama local del API:** `recovery/2026-11-26-s4-stability`.

## Requisitos de S4

El Acta solicita comprobar que un token inválido devuelve 401, una solicitud incorrecta devuelve 400 sin traza, las listas vacías no fallan, las rutas protegidas redirigen y un servicio caído no tumba a los demás.

## Comprobaciones dirigidas ejecutadas

| Caso | Evidencia automatizada | Resultado |
|---|---|---|
| JWT mal formado | `SecurityControllersHttpTest#invalidBearerTokenReturnsUnauthorizedAndBadRequestsDoNotExposeStackTraces` | 401; pasó. |
| Solicitud de registro inválida | El mismo método de prueba HTTP | 400; el cuerpo no incluye `stackTrace`, `java.lang` ni `org.springframework`; pasó. |
| Lista sin eventos | `EventQueryServiceTest` | 6 pruebas del servicio; 0 fallos. Incluye resultados vacíos y paginación de cero elementos. |
| Ruta protegida | `RequireRole.test.tsx` | 4 pruebas; 0 fallos. Incluye redirección de sesión anónima y rol no permitido. |
| Almacenamiento no disponible | `GlobalExceptionHandlerTraceTest` | 3 pruebas; 0 fallos. El fallo de almacenamiento se traduce a 502 y la respuesta no expone la causa interna. |
| Caída parcial real | MinIO detenido temporalmente; lecturas de API y PostgreSQL durante la caída | MinIO figuró `exited`; API siguió `running healthy` y `/actuator/health` devolvió HTTP 200; PostgreSQL siguió `running healthy` y `pg_isready` aceptó conexiones. MinIO se inició de nuevo al terminar. |

## Límite de esta verificación

La caída real de MinIO sí se comprobó localmente y la API y PostgreSQL permanecieron disponibles. El endpoint de salud de la API devolvió HTTP 200 durante la caída; el servicio de almacenamiento se restauró después. La prueba confirma continuidad básica de esos servicios en este entorno, no continuidad de operaciones que dependan de MinIO.

El API y el portal están en la rama local `recovery/2026-11-26-s4-stability`; solo el repositorio del API tiene cambios en pruebas. No se ha hecho commit ni push. S4 sigue **en curso** hasta integrar la evidencia, ejecutar CI y completar la revisión requerida.
