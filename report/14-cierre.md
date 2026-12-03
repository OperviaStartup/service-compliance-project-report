<div style="page-break-before: always;"></div>
<a id="conclusiones-y-recomendaciones"></a>

## Conclusiones y recomendaciones

**Trazabilidad operativa.** El prototipo y la implementación responden al problema de reconstruir el trabajo tercerizado a partir de registros dispersos. Una obligación asignada conserva el paso, la evidencia y el impedimento que el operario reporta. El supervisor revisa la ejecución enviada y registra su decisión por separado. Esta separación permite explicar por qué una ejecución figura como completada y todavía está pendiente de revisión.

**Continuidad del trabajo.** La hipótesis técnica de que el operario puede seguir registrando una tarea ante una interrupción se comprobó en un emulador Android con PostgreSQL local. Después del reinicio sin red, la app conservó cinco operaciones. Tras reconectar, se envió una sola ejecución, con una fotografía idéntica a la captura local y asociada a su impedimento. La actividad se había descargado antes de perder la conexión.

**Alcance de la validación.** Las entrevistas de descubrimiento del Capítulo II informaron los segmentos, las tareas y los criterios de aceptación. La prueba técnica anterior verifica el comportamiento del sistema en un escenario. La comprensión por parte de usuarios, el ahorro de tiempo y el impacto en la supervisión requieren observaciones de campo con participantes y métricas acordadas. Los hallazgos de una revisión interna deben distinguirse de los resultados de entrevistas de validación.

**Evolución del producto.** Los APK beta se descargan desde GitHub Releases. El supervisor puede consultar reportes por sede, servicio y periodo, gestionar correctivas y registrar observaciones del cliente en Flutter. El historial conserva decisiones previas y correcciones. El administrador dispone de un panel de cupos, cuentas e invitaciones y de pantallas para definir y activar planes. Se comprobó con PostgreSQL local que una obligación generada desde un plan llega al listado de la cuenta asignada y puede reasignarse hasta el inicio de la ejecución. Queda por verificar el recorrido con el backend público y observar su uso con los tres roles. Las métricas de un piloto pueden medir los envíos confirmados, los reintentos y el tiempo dedicado a revisar cada caso.

**Referencias aplicadas.** Los trabajos de Gastaldi et al. (2025) y Xu et al. (2025) estudian la supervisión de la limpieza en hospitales. En Opervia orientan la decisión de asociar cada evaluación con criterios y evidencias observables. Los resultados clínicos de esos estudios pertenecen al contexto hospitalario. En la implementación móvil, Shevchenko y Hong (2026) aportan un precedente de cola local con sincronización automática y Sahandi Far et al. (2025) muestran un proceso de diseño y evaluación de usabilidad para captura móvil multiplataforma.

<a id="glosario-final"></a>

## Glosario

| Término | Uso en Service Compliance |
|---|---|
| Obligación | Actividad operativa programada y asignada a una cuenta dentro de una empresa y sede. |
| Ejecución | Registro del trabajo declarado por el operario, con pasos, evidencia y datos de envío. |
| Evidencia | Registro asociado a una ejecución o atención. Puede ser fotografía, ubicación, QR o firma según la configuración. |
| Impedimento | Reporte de una condición que dificulta o impide hacer el trabajo programado. |
| Evaluación | Decisión versionada del supervisor sobre el cumplimiento de una ejecución enviada. |
| Acción correctiva | Actuación asignada a partir de un resultado que requiere corrección y seguimiento. |
| Idempotencia | Propiedad que permite reintentar una operación con el mismo identificador sin duplicar sus efectos. |
| Sincronización | Envío y conciliación de operaciones guardadas en el dispositivo cuando se restablece la conexión. |

<a id="bibliografia-final"></a>

## Bibliografía

### Dominio y control del servicio

- Gastaldi, S., Accorgi, D., & D’Ancona, F. (2025). Tools and strategies for monitoring hospital environmental hygiene services. *Journal of Hospital Infection, 159*, 52–61. https://doi.org/10.1016/j.jhin.2025.01.011
- Xu, S., Sun, A., Wang, H., Zhu, Y., Wang, G., Liu, L., & Zheng, H. (2025). Enhancing the quality management of hospital environmental surfaces through the application of a multidisciplinary team model. *Scientific Reports, 15*, 23035. https://doi.org/10.1038/s41598-025-08823-4

### Métodos y técnicas de trabajo

- Android Developers. (s. f.). *Build an offline-first app*. https://developer.android.com/topic/architecture/data-layer/offline-first
- Fowler, M. (2014). *Bounded Context*. https://martinfowler.com/bliki/BoundedContext.html
- Gothelf, J., & Seiden, J. (2021). *Lean UX: Designing great products with agile teams* (3.ª ed.). O’Reilly Media.
- Sahandi Far, M., Fischer, J. M., Senge, S., Rathmakers, R., Meissner, T., Schneble, D., Narava, M., Eickhoff, S. B., & Dukart, J. (2025). Cross-platform ecological momentary assessment app (JTrack-EMA+): Development and usability study. *Journal of Medical Internet Research, 27*, e51689. https://doi.org/10.2196/51689
- Schwaber, K., & Sutherland, J. (2020). *The Scrum Guide*. https://scrumguides.org/scrum-guide.html
- Shevchenko, Y., & Hong, H. (2026). Sensor-based mobile app for assessment and tracking (SMAAT): Cross-sectional usability study. *JMIR Formative Research, 10*, e98984. https://doi.org/10.2196/98984

### Lenguajes, frameworks y herramientas

- Android Developers. (s. f.). *Overview of WorkManager*. https://developer.android.com/topic/libraries/architecture/workmanager
- Flutter. (s. f.). *Flutter documentation*. https://docs.flutter.dev/
- OpenAPI Initiative. (s. f.). *OpenAPI Specification*. https://spec.openapis.org/oas/latest.html
- PostgreSQL Global Development Group. (s. f.). *PostgreSQL documentation*. https://www.postgresql.org/docs/
- VMware. (s. f.). *Spring Boot reference*. https://docs.spring.io/spring-boot/
