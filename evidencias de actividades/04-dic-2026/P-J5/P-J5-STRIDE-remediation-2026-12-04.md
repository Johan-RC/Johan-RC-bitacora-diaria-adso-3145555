# P-J5 — análisis STRIDE y mitigaciones en web-shell

Fecha: 4 de diciembre de 2026

Repositorio: [code-sena/design-software-web-shell](https://github.com/code-sena/design-software-web-shell)

PR: [#53 — fix(security): harden P-J5 federation remotes](https://github.com/code-sena/design-software-web-shell/pull/53)

Rama: `fix/pj5-federation-security-2026-12-04` → `develop`

Commit final firmado/verificado: [`7692dc5`](https://github.com/code-sena/design-software-web-shell/commit/7692dc55196f66b4e8b6a56f80b61a9bfcb57c1d)

## Hallazgos y trabajo implementado

| Categoría | Amenaza en el contexto revisado | Mitigación del web-shell | Límite pendiente |
|---|---|---|---|
| Suplantación | Los datos de identidad y permisos entregados al remote podrían presentarse como autorización. | Se deja explícito en el análisis que identidad/guards de interfaz no son un control del servidor. | IAM/API deben autenticar y autorizar cada operación; no se modificaron ni se validaron esos servicios. |
| Manipulación | El manifiesto podía apuntar a una URL inesperada y registrar un remote externo. | Allowlist cerrada a nueve remotes y URL exactas por ambiente; nombres desconocidos, tipos incorrectos y URLs arbitrarias se rechazan. | No se verifica firma/hash de `remoteEntry.js` ni de sus chunks; falta contrato de integridad y procedencia en CI/CD. |
| Repudio | Sin trazabilidad del manifiesto/artefacto desplegado no se puede identificar publicación, commit o publicador. | Se documentó evidencia mínima que debe retener el pipeline: manifiesto/artefactos, hashes, commit, pipeline, publicador y fecha. | No se encontró configuración de despliegue suficiente para implantar o confirmar esa retención. |
| Divulgación | Un remote recibía capacidades HTTP autenticadas y resolver de nombres compartidos sin ámbito. | Cada remote recibe cliente HTTP de rutas permitidas por dominio y resolver de entidades filtrado; Audit solo conserva `GET/HEAD` de consulta de horarios. `clear()` no limpia la caché compartida. | Esto es defensa en profundidad: los remotes todavía comparten JavaScript y capacidades del navegador. Revisar CSP y controles del servidor. |
| Denegación de servicio | Una importación federada sin respuesta podía dejar la ruta esperando y los fallos reintentar sin límite. | Fallback después de 15 s y máximo dos intentos por remote y carga de página. | `Promise.race` no cancela `import()` ni detiene necesariamente la descarga o ejecución tardía. Debe evaluarse con runtime e infraestructura reales. |
| Elevación de privilegios | Permisos del cliente podrían alterarse para saltar controles visuales. | El documento advierte que guards de cliente no autorizan operaciones y la capacidad HTTP inyectada queda limitada por API/ruta. | Solo IAM/API puede aplicar la decisión. Faltan pruebas con roles y denegación por endpoint. |

El detalle técnico completo está en [`P-J5-STRIDE-remediation.md`](https://github.com/code-sena/design-software-web-shell/blob/fix/pj5-federation-security-2026-12-04/P-J5-STRIDE-remediation.md). Este PR complementa el borrador previo [#49](https://github.com/code-sena/design-software-web-shell/pull/49); no lo sustituye ni afirma que haya validación de seguridad independiente.

## Validación y evidencia de CI

- Local, después de corregir CI: `npm run typecheck` pasó; ESLint de los archivos TypeScript corregidos pasó; `npm run build` pasó. El build mantiene el aviso conocido de federation sobre el manifiesto y usa stubs.
- [Run #79](https://github.com/code-sena/design-software-web-shell/actions/runs/47436071873): primera ejecución; fallaron tres pruebas. Los fallos motivaron preservar el contrato genérico de manifiesto, filtrar el resolver por dominio y conservar para Audit solo la consulta de horarios de lectura.
- [Run #80](https://github.com/code-sena/design-software-web-shell/actions/runs/47437564903): éxito. Typecheck, typecheck E2E, lint, design tokens y build; 23/23 archivos de prueba, 214/214 pruebas; navegador E5 4/4. El job que requiere ambiente desplegado se omitió, por lo que no se demuestra comportamiento contra un despliegue publicado.
- La captura visual del resumen verde del run #80 se presentó en esta conversación de Codex. El enlace permanente al run es la evidencia reproducible archivada en GitHub Actions.

## Estado

El PR permanece abierto hacia `develop`, sin merge. GitHub muestra como revisores solicitados a `cjsarasty456`, `ariel5253` y `javierpintod`; al corte de esta nota hay cero revisiones presentadas. P-J5 queda **completado parcialmente**: las mitigaciones en el shell y el CI están preparados, pero faltan revisión independiente y confirmación de los controles operativos/API descritos arriba.
