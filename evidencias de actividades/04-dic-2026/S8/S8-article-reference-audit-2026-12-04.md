# S8 — auditoría visual de referencias del artículo — 4 de diciembre de 2026

## Alcance y método

Se compararon los tres PDF disponibles del artículo de SomnGuard: el formato ACM (6 páginas), APA 7 (21 páginas) e IEEE (7 páginas). Se extrajo el texto para localizar las citas y se renderizó la última página de cada archivo para inspeccionar visualmente las referencias. No se modificaron los PDF. El README del paquete confirma que el equipo aún no eligió formato final y que no se encontró el manuscrito editable `.tex`/`.bib`.

## Hallazgos comprobables

| Hallazgo | Evidencia en el PDF | Comprobación |
|---|---|---|
| Atribución incorrecta del informe DOT-HS-808-762 | Los tres formatos listan “Dinges & Grace”; en APA el cuerpo también cita “Dinges y Grace, 1998”. | El registro oficial ROSA P identifica a David F. Dinges, Malissa M. Mallis, Greg Maislin y John Walker Powell, e incluye el número de informe DOT-HS-808-762: [registro y cita oficial](https://rosap.ntl.bts.gov/view/dot/2518). Debe corregirse tanto la cita en texto como la referencia, previa confirmación editorial. |
| Fuente DORA sin identificar | La referencia dice “Forsgren (2021). DORA Metrics in Practice. ACM Queue” y enlaza únicamente a `https://queue.acm.org/`; el texto la usa para justificar las métricas DORA. | La búsqueda por título exacto no permitió localizar un artículo de ACM Queue con esos datos. La portada genérica no identifica el trabajo citado. Hace falta que los autores aporten la fuente exacta o acuerden una fuente verificable que sostenga esa afirmación; no se sustituyó automáticamente. |
| Fecha/versión ambigua de Integración Continua | Los tres formatos registran Fowler y Foemmel (2006), pero enlazan a la página actual. | La página actual de Fowler explica que el texto fue escrito originalmente en 2001, actualizado en 2006 y reescrito en 2023; la página histórica presenta el original del 10/09/2000 y a los dos autores: [página actual](https://martinfowler.com/articles/continuousIntegration.html) · [página original](https://martinfowler.com/articles/originalContinuousIntegration.html). Los autores deben decidir qué versión respalda la cita y ajustar fecha, autoría y enlace de manera coherente. |
| Formato APA 7 en la página de referencias | La versión APA muestra varios títulos de obras y artículos en Title Case; además, aparece un asterisco aislado entre “Apéndice B” y “Referencias”. | La guía oficial indica sentence case para títulos de obras y reportes, el número identificador del informe entre paréntesis después del título, correspondencia entre cita y referencia y una lista titulada “References”: [guía APA 7](https://apastyle.apa.org/instructional-aids/creating-reference-list.pdf). El asterisco debe confirmarse en el archivo fuente para saber si es intencional. |

## Propuesta bibliográfica para validar

Si los autores confirman que el informe DOT-HS-808-762 es la fuente usada, una entrada APA 7 candidata es:

> Dinges, D. F., Mallis, M. M., Maislin, G., & Powell, J. W. (1998). *Evaluation of techniques for ocular measurement as an index of fatigue and as the basis for alertness management* (Report No. DOT-HS-808-762). U.S. Department of Transportation, National Highway Traffic Safety Administration. https://rosap.ntl.bts.gov/view/dot/2518

En ese caso, la cita narrativa y parentética debe usar Dinges et al. (1998) y (Dinges et al., 1998), respectivamente. Esta es una propuesta de corrección basada en los metadatos oficiales; no se aplicó al PDF por falta de fuente editable y validación de los autores.

## Capturas de evidencia

Las imágenes son renderizados de las páginas finales de los archivos originales, no capturas de pantalla editadas:

- [ACM, página 6](./acm-references-page6.png) — SHA-256 `BA6A5557FB9C16D7A76D1BD7AA78F92B9E72E988F9FD313D88E3BBA0E7F7D5BC`
- [APA 7, página 21](./apa-references-page21.png) — SHA-256 `4DD580DEE8C9B79C1F2731CD5A132F44960C28740129CF8ECFA4970D41542BDA`
- [IEEE, página 7](./ieee-references-page7.png) — SHA-256 `175EAD1947E62ED0ECC1DDD9112F7ED8E5F8F96A9C2268DE87190650583D0FB8`

## Estado

S8 permanece parcial. El commit firmado y verificado `83df972` ya dejó una auditoría documental inicial en [PR somnguard-docs #53](https://github.com/SomnGuard/somnguard-docs/pull/53). Estas capturas agregan evidencia visual de los tres formatos. Para cerrar S8 hacen falta el fuente editable, selección del formato final, validación de las citas/referencias por autores y declaraciones de uso de IA confirmadas por quienes redactaron cada documento. No se afirma que esos pendientes estén resueltos.
