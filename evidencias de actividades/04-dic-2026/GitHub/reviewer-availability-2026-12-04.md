# Disponibilidad de revisores en GitHub — 4 de diciembre de 2026

Se comprobó el selector de revisores autenticado en GitHub para el PR [SomnGuard API #68](https://github.com/SomnGuard/somnguard-api/pull/68). Al buscar los usuarios indicados por el aprendiz, la interfaz informó que no había revisores disponibles para `cjsarasty456` ni `javierpintod`.

| Búsqueda | Resultado visible | Captura |
|---|---|---|
| `cjsarasty456` en API #68 | “No reviewers available” / “No items available”; no se envió ninguna solicitud. | [PR-68-cjsarasty456-no-disponible.jpg](./PR-68-cjsarasty456-no-disponible.jpg) — SHA-256 `deb8e15cc76c2d9224418ad85f504117619ad4edf820750a7bd2618e072b456e`. |
| `javierpintod` en API #68 | “No reviewers available” / “No items available”; no se envió ninguna solicitud. | [PR-68-javierpintod-no-disponible.jpg](./PR-68-javierpintod-no-disponible.jpg) — SHA-256 `42fee4bb5e64f217cf25e87926ad110bdc50324d953f2ca43906bdfba25a7b1d`. |
| Selector de revisores de entrega final #15 | “No reviewers are available for this pull request.” | [PR-15-no-reviewers-available.jpg](./PR-15-no-reviewers-available.jpg) — SHA-256 `2342e21459b681cc3f348cffc224d7c3f7a49b3237fc2bd92ebf1fa75d55b21a`. |

La integración GitHub también rechazó con `403 Resource not accessible by integration` los ocho intentos de solicitar los tres instructores en API #68/#69, device #30/#31/#32, portal #18, docs #53 y entrega #15. No se cambiaron revisores ni permisos. En los seis PR de `code-sena/design-software-*` ya estaban solicitados `cjsarasty456`, `ariel5253` y `javierpintod`.

Estas capturas documentan la disponibilidad del selector en los PR indicados; no demuestran que los instructores hayan revisado o aprobado cambios.
