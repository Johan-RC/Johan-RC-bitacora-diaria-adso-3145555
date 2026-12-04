# S6 — ubicaciones redactadas de hallazgos Gitleaks

**Fecha de revisión contextual:** 4 de diciembre de 2026.<br>
**Herramienta:** Gitleaks v8.30.1, fijado por digest; ocho repositorios e historial accesible.<br>
**Regla detectada:** `generic-api-key`. No se copian valores ni fragmentos de credenciales.

Los 14 hallazgos quedan confinados a cinco archivos de prueba del repositorio API y siete ubicaciones archivo/línea. Algunos se repiten porque la misma línea aparece en varios commits históricos.

| Archivo de prueba | Líneas señaladas | Hallazgos históricos | Observación de contexto |
|---|---:|---:|---|
| `src/test/java/com/somnguard/platform/security/ApiKeyAuthenticationFilterTest.java` | 60 | 3 | Valor asignado a una variable local de una prueba de autenticación. |
| `src/test/java/com/somnguard/security/adapter/in/web/SecurityControllersHttpTest.java` | 60, 135, 226 | 3 | Constante de contraseña de prueba y payloads de pruebas HTTP. |
| `src/test/java/com/somnguard/device_management/application/usecase/LiveKitTokenServiceTest.java` | 14 | 2 | Argumentos de configuración pasados al servicio en una prueba. Un literal tiene 52 caracteres y no se clasificó como sintético por inspección segura; el responsable de API/LiveKit debe confirmar su origen. |
| `src/test/java/com/somnguard/telemetry_service/application/usecase/EvidenceServiceTest.java` | 65 | 3 | Variable local llamada `plainKey` dentro de una prueba de servicio. |
| `src/test/java/com/somnguard/telemetry_service/application/usecase/TelemetryServiceTest.java` | 59 | 3 | Variable local llamada `plainKey` dentro de una prueba de telemetría. |
| **Total** | **7 ubicaciones** | **14** | No se registraron hallazgos en los otros siete repositorios examinados ni fuera de código de pruebas en API. |

Seis patrones se habían clasificado como claramente sintéticos por sus marcadores de prueba; ocho siguen sin confirmación del propietario. El contexto de prueba reduce la sospecha de uso de producción, pero no basta para certificar que un valor no fue una credencial real. La lectura de contexto sustituyó todos los literales por marcadores antes de producir esta evidencia.

**Resultado:** S6 continúa pendiente hasta que el responsable confirme esas ocho coincidencias, en especial el fixture de LiveKit, y se aclare la vigencia del material de desarrollo local ignorado descrito en el resumen S6. No se publicó ningún secreto ni se modificó el historial.
