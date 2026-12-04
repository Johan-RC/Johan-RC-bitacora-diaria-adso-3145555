# S5 — Seguridad de dependencias y cobertura de SomnGuard App

- **Fecha de revisión:** 4 de diciembre de 2026.
- **Repositorio:** [SomnGuard/somnguard-app](https://github.com/SomnGuard/somnguard-app).
- **Base:** `develop` en `a1d4567cc6d502bb2edbcd6e61228f8022a3b77f`.
- **Rama publicada:** [`codex/s5-app-cross-spawn-patch-2026-12-04`](https://github.com/SomnGuard/somnguard-app/compare/develop...codex/s5-app-cross-spawn-patch-2026-12-04).
- **Commit firmado:** [`685e14a`](https://github.com/SomnGuard/somnguard-app/commit/685e14a2c8c4be2a16bdaa257c77c4069a9c66d0), `fix(deps): patch vulnerable app dependencies`. `git verify-commit` confirmó una firma ED25519 válida.

## Hallazgos y corrección

La auditoría inicial de `npm` registró 19 vulnerabilidades: 12 moderadas, 6 altas y 1 crítica. `cross-spawn` 7.0.6 aparecía en dependencias de Expo, ESLint y Jest. Se actualizó mediante override a 7.1.0, parche publicado para los avisos [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) y [GHSA-m6qr-m48x-3xhh](https://github.com/advisories/GHSA-m6qr-m48x-3xhh).

El override preexistente fijaba `decode-uri-component` en 0.5.0, versión afectada por [GHSA-qr28-fpjm-wq7f](https://github.com/advisories/GHSA-qr28-fpjm-wq7f). Se cambió a 0.5.1, la versión parcheada. También se aplicó `npm audit fix` sin `--force`, actualizando dependencias dentro de los rangos compatibles; no se cambió la versión mayor de Expo.

La auditoría final reportó 4 vulnerabilidades moderadas, 0 altas y 0 críticas; `npm audit --omit=dev` también reportó 4 moderadas. Las restantes pertenecen al árbol de Expo/fingerprint/minimatch y la solución que propone `npm` implica cambios de versión mayor. No se forzaron esos cambios sin compatibilidad validada.

## Verificación local de la rama

- Jest: 2 suites, 7 pruebas, todas pasan.
- Cobertura global recolectada con `src/**/*.{ts,tsx}`: 2,53 % líneas, 2,49 % sentencias, 2,21 % funciones y 0,94 % ramas. No alcanza el 70 % definido para S5; sigue pendiente ampliar pruebas funcionales útiles en la app.
- `tsc --noEmit`: pasa.
- ESLint directo sobre `src`: 0 errores y 3 advertencias.
- `expo config --type public`: pasa.
- `npm run lint` falla en este entorno porque Expo CLI intenta resolver `node_modules/npm/bin/npm-prefix.js`, ruta ausente. Ejecutar ESLint directamente sí funcionó.
- `git verify-commit 685e14a`: firma local válida.
- GitHub no reportó ejecuciones de workflow para el commit publicado.

## Publicación y estado del PR

El push de la rama terminó correctamente y GitHub muestra el commit. La creación de un PR mediante la integración de GitHub devolvió `403 Resource not accessible by integration`; por tanto, la rama aún no tiene PR, CI de PR ni revisores solicitados. No se considera revisada ni integrada a `develop`. Para abrirlo manualmente, usar el enlace de comparación de arriba con destino `develop` y solicitar a los revisores acordados.

**Estado S5:** incompleta. El parche de dependencias está publicado en una rama; faltan el PR y su revisión, además de llevar la cobertura global de App al menos al 70 % y aclarar el método de cobertura aplicable a DB/Liquibase.
