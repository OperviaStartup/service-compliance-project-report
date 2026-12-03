<div style="page-break-before: always;"></div>
<a id="anexo-a-linea-base"></a>

## Anexo A. Línea base de implementación

| Componente | Alcance de la evidencia | Fuente |
|---|---|---|
| Backend | Contratos REST, migraciones y pruebas de ejecución, seguimiento y sincronización. | [API v0.2.0](https://github.com/OperviaStartup/serviceComplianceAPI/releases/tag/v0.2.0) |
| Kotlin | Aplicación Android para el operario, avance local, historial, avisos y atención correctiva. | [Integración en Kotlin #6](https://github.com/OperviaStartup/service-compliance-kotlin/pull/6) |
| Flutter | Aplicación de supervisión, estado operativo, consulta de evidencia y evaluación de cumplimiento. | [Flutter v0.2.0](https://github.com/OperviaStartup/service-compliance-flutter/releases/tag/v0.2.0) |
| Landing Page | Presentación del producto, segmentos y prototipos. | [Landing publicada](https://operviastartup.github.io/service-compliance-landingpage/) |
| Diseño de interacción | Flujos y pantallas de los segmentos. | [Prototipo en Figma](https://www.figma.com/design/5aLeroV2VsHrYEImQNATTI/Grupo-3---Service-Compliance?node-id=1-3) |

<div style="page-break-before: always;"></div>
<a id="anexo-b-videos"></a>

## Anexo B. Videos y exposición

| Material | Evidencia requerida para TB2 | Estado del registro |
|---|---|---|
| Video App Validation | Sesiones con usuarios, captura, registro de hallazgos, duración y enlace autorizado de OneDrive. | Fuera de la entrega. El Capítulo IV contiene evidencias de pruebas técnicas. |
| Video About-the-Product | Demostración y testimonios, captura, duración, OneDrive y enlace de YouTube para la landing. | Fuera de la entrega. |
| Video About-the-Team | Retrospectiva, testimonios y marcas de tiempo, captura y enlaces de OneDrive y YouTube. | Fuera de la entrega. |
| Video de exposición TB2 | Archivo MP4 y enlace privado, con un máximo de 15 minutos. | Fuera de la entrega. |

<div style="page-break-before: always;"></div>
<a id="anexo-c-etica-y-activacion"></a>

## Anexo C. Ética, responsabilidad y activación

Los [términos y condiciones del piloto académico](https://operviastartup.github.io/service-compliance-landingpage/terminos.html) están publicados y enlazados desde el pie de la landing. La página explica el acceso por invitación, el uso de datos de prueba, el manejo de evidencias y la revisión humana de los registros. Toma como referencia los códigos profesionales de [ACM e IEEE-CS](https://www.computer.org/education/code-of-ethics) y del [Colegio de Ingenieros del Perú](https://www.cip.org.pe/reglamentos/).

En las aplicaciones, la opción «Activar cuenta con invitación» permite pegar el enlace o su código y establecer una contraseña. Los términos se pueden consultar antes de enviar la activación. La interfaz habilita el botón una vez que el participante indica que leyó los términos. Las aplicaciones usan el contrato `POST /api/v1/invitations/accept` ya disponible en la API.

En el backend local se activaron dos invitaciones sintéticas y se comprobó el acceso con los perfiles de operario y supervisor. Kotlin pasó compilación debug y release, lint y 216 pruebas unitarias. Flutter pasó análisis estático y 32 pruebas, incluida la comprobación de que el formulario espera la confirmación de lectura. Flutter también muestra la hora de Lima tanto en la tarjeta operativa como en el detalle de revisión.

La [documentación pública de la API](https://service-compliance-api.onrender.com/api-docs) incluye la ruta de activación. La prueba autenticada de las invitaciones corresponde al entorno local.
