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

Por decisión del equipo, la edición de TB2 comprende el informe, la presentación, el paquete de software y el registro de participación. Los videos App Validation, About-the-Product, About-the-Team y de exposición se excluyen de esta edición.

<div style="page-break-before: always;"></div>
<a id="anexo-c-etica-y-activacion"></a>

## Anexo C. Ética, responsabilidad y activación

Los [términos y condiciones del piloto académico](https://operviastartup.github.io/service-compliance-landingpage/terminos.html) están publicados y enlazados desde el pie de la landing. La página explica el acceso por invitación, el uso de datos de prueba, el manejo de evidencias y la revisión humana de los registros. Toma como referencia los códigos profesionales de [ACM e IEEE-CS](https://www.computer.org/education/code-of-ethics) y del [Colegio de Ingenieros del Perú](https://www.cip.org.pe/reglamentos/).

En las aplicaciones, la opción «Activar cuenta con invitación» permite pegar el enlace o su código y establecer una contraseña. Los términos se pueden consultar antes de enviar la activación. La interfaz habilita el botón una vez que el participante indica que leyó los términos. Las aplicaciones usan el contrato `POST /api/v1/invitations/accept` ya disponible en la API.

En el backend local se activaron dos invitaciones sintéticas y se comprobó el acceso con los perfiles de operario y supervisor. Kotlin pasó compilación debug y release, lint y 216 pruebas unitarias. Flutter pasó análisis estático y 32 pruebas, incluida la comprobación de que el formulario espera la confirmación de lectura. Flutter también muestra la hora de Lima tanto en la tarjeta operativa como en el detalle de revisión.

La [documentación pública de la API](https://service-compliance-api.onrender.com/api-docs) incluye la ruta de activación. La prueba autenticada de las invitaciones corresponde al entorno local.

<h2 id="anexo-d-reporte-cumplimiento" style="break-before: page;">Anexo D. Reporte de cumplimiento</h2>

En Flutter, el supervisor abre **Reportes**, selecciona un periodo y puede filtrar por servicio. La API limita la consulta a la empresa y sede de la sesión. El periodo usa fechas inclusivas de Lima.

| Criterio de US-15 | Comprobación |
|---|---|
| Consolidar obligaciones, resultados, excepciones, incumplimientos y correctivas | Las pruebas del backend verificaron el total de obligaciones, las excepciones, el resultado vigente tras reevaluar y el vencimiento de correctivas. Dos correctivas de un caso se cuentan por separado y el resultado se cuenta una sola vez. |
| Mostrar los casos sin evaluación como pendientes | La API distingue los envíos pendientes de evaluación de las obligaciones sin envío. La prueba del área de supervisión verifica la categoría en Flutter y que el filtro envía el identificador elegido. |
| Acotar el reporte a sede, servicio y periodo | Las pruebas verificaron el límite diario de Lima, el filtro por servicio y el rechazo para otra sede o una cuenta de operario. |

El reporte usa `GET /api/v1/operational-obligations/compliance-report`. Pasaron las 11 pruebas de integración de las suites de estado operativo y correctivas en PostgreSQL local. La suite de Flutter pasó 32 pruebas, incluida la del reporte con respuestas controladas. [Cambios de la API](https://github.com/OperviaStartup/serviceComplianceAPI/pull/37) · [Cambios de Flutter](https://github.com/OperviaStartup/service-compliance-flutter/pull/15)

<h2 id="anexo-e-acciones-correctivas" style="break-before: page;">Anexo E. Gestión de acciones correctivas</h2>

El supervisor abre una ejecución evaluada desde **Casos** y entra en **Gestionar correctivas**. Para un resultado no conforme, selecciona un operario activo de su sede, describe la acción y elige su fecha objetivo. El detalle muestra el estado, los envíos del operario y sus fotos. El supervisor registra un motivo al devolver la atención o al verificar el cierre.

| Comprobación | Resultado |
|---|---|
| Alcance y asignación | La API autentica al supervisor, acota los operarios a su sede y exige un resultado vigente no conforme. Una cuenta de operario recibió HTTP 403 al consultar la gestión del caso. |
| Atención y evidencia | La prueba local devolvió el primer envío, registró un segundo intento y descargó su fotografía autorizada. La huella del archivo coincidió con la de la imagen enviada. |
| Verificación con control de versión | El backend rechazó el cierre con una versión obsoleta y aceptó el cierre con la versión del nuevo envío. La consulta posterior conservó el mismo caso, la versión de la evaluación y su resultado no conforme. |

La API pasó 46 comprobaciones HTTP en PostgreSQL local. Flutter pasó 33 pruebas, incluida la navegación hasta el caso, la asignación y el cierre con respuestas controladas. [Cambios de la API](https://github.com/OperviaStartup/serviceComplianceAPI/pull/39) · [Cambios de Flutter](https://github.com/OperviaStartup/service-compliance-flutter/pull/17)

<h2 id="anexo-f-observaciones-historial" style="break-before: page;">Anexo F. Observaciones y trazabilidad del caso</h2>

Desde la revisión de una ejecución evaluada, el supervisor registra las observaciones del cliente con su fecha de Lima, origen y descripción. Puede corregir la última revisión de una observación y reevaluar el caso desde la versión seleccionada. La atención correctiva, las observaciones y las decisiones aparecen en el historial cronológico del caso.

| Historia | Verificación |
|---|---|
| US-13. Registrar una observación y conservar las decisiones | La API local registró una observación, conservó su revisión inicial al corregirla y la vinculó a una nueva decisión. Rechazó corregir una revisión anterior y volver a producir un resultado con la misma observación. |
| US-14. Consultar el historial del caso | La prueba recorrió 14 eventos en cuatro páginas sin duplicados, con una sola fecha de corte. El historial conservó el resultado no conforme previo, la reevaluación y el cierre de la acción correctiva. Una cuenta de operario recibió HTTP 403. |

Pasaron 15 comprobaciones HTTP sobre PostgreSQL local y 36 pruebas de Flutter. Las pruebas de Flutter verificaron la corrección de una observación, el envío de una reevaluación y la conservación de eventos al cargar otra página. [Cambios de Flutter](https://github.com/OperviaStartup/service-compliance-flutter/pull/19)

<h2 id="anexo-g-administracion-usuarios" style="break-before: page;">Anexo G. Administración de usuarios y cupos</h2>

En Flutter, la cuenta administradora abre un panel con cuentas activas, reservas vigentes y cupos disponibles. Desde allí invita por sede y rol, reenvía o cancela invitaciones y cambia el acceso o el estado de una cuenta. El alcance de la consulta se deriva de la empresa de la sesión.

| Criterio de US-20 | Comprobación |
|---|---|
| Invitar con empresa, sede y rol | La API conservó el rol de operario y la sede seleccionada, dejó la invitación pendiente y reservó el último cupo. El panel descartó las cuentas y sedes de otra empresa. |
| Informar que se agotaron los cupos | Una segunda invitación devolvió HTTP 409. La cantidad de cuentas activas se mantuvo y el panel mostró la restricción. Al cancelar la invitación pendiente, se liberó el cupo. |
| Mantener el acceso según el rol y el estado | Un supervisor recibió HTTP 403 al abrir administración. Cambiar el rol y la sede revocó la sesión anterior. Suspender liberó un cupo y reactivar volvió a ocuparlo. |

Pasaron 17 comprobaciones HTTP sobre PostgreSQL local, 24 pruebas de integración de identidad y 37 pruebas de Flutter. En la prueba local se registró el reenvío de una invitación sintética. [Cambios de la API](https://github.com/OperviaStartup/serviceComplianceAPI/pull/41) · [Cambios de Flutter](https://github.com/OperviaStartup/service-compliance-flutter/pull/21)

<img src="resources/13-chapter-04/tb2-cupos-reservados.png" alt="Flutter Web muestra cuentas activas, último cupo reservado y cero cupos disponibles" width="190" />

*Administración en Flutter Web con el último cupo reservado durante una prueba con datos sintéticos.*

<h2 id="anexo-h-planificacion-asignaciones" style="break-before: page;">Anexo H. Planificación y asignación de obligaciones</h2>

El administrador entra en **Planes de servicio** desde Flutter. Elige un servicio activo y una sede de su empresa, establece la vigencia inclusiva en Lima y agrega definiciones con horario, frecuencia, criterio de aceptación y reglas de evidencia. Al activar el plan puede generar las obligaciones de un periodo dentro de la vigencia. El supervisor entra en **Asignaciones** y escoge un operario activo de su sede. El sistema guarda el motivo, el responsable que efectuó el cambio y su fecha.

| Historia | Comprobación con PostgreSQL local |
|---|---|
| US-01. Crear un borrador | El catálogo se limitó a la empresa de la sesión. Repetir una creación con la misma clave recuperó el borrador original. |
| US-02. Definir las actividades y sus evidencias | Se editó el criterio de aceptación y se recuperó su valor persistido. Tras generar la obligación, el operario consultó la regla fotográfica de esa definición. |
| US-03. Activar y enmendar un plan | La API rechazó activar sin definiciones y modificar directamente la versión activa. Registró la fecha de activación y creó una enmienda en borrador enlazada a su predecesora. La segunda generación del mismo rango para ese plan produjo cero obligaciones nuevas. |
| US-25. Asignar y reasignar una obligación | El tablero descartó operadores de otra sede. La reasignación retiró la obligación del listado anterior y la mostró en la nueva cuenta. La API rechazó una versión desactualizada y bloqueó reasignar después del inicio. Se verificaron dos entradas de historial. |

Pasaron 35 verificaciones HTTP con cuentas sintéticas, 32 pruebas dirigidas del backend y 37 pruebas de Flutter. Desde Flutter Web en Edge se guardó una definición de una enmienda y se reasignó una obligación contra la API local. [Cambios de la API](https://github.com/OperviaStartup/serviceComplianceAPI/pull/43) · [Cambios de Flutter](https://github.com/OperviaStartup/service-compliance-flutter/pull/24)

<figure style="display:flex;justify-content:center;gap:16px;align-items:flex-start;">
<img src="resources/13-chapter-04/tb2-plan-activo.png" alt="Plan de servicio activo en Flutter Web" width="176" />
<img src="resources/13-chapter-04/tb2-reasignacion.png" alt="Formulario de reasignación de una obligación en Flutter Web" width="176" />
</figure>

*Plan activo y formulario de reasignación en Flutter Web con la API local.*

<h2 id="anexo-i-apk-entrega" style="break-before: page;">Anexo I. APK de entrega y contrato público</h2>

En un emulador Android 15 se instalaron los APK firmados de entrega y se comprobó el arranque hasta la pantalla de acceso. La prueba de instalación detectó que Kotlin v0.3.0 se cerraba al inicializar una dependencia de AndroidX. Para v0.3.1 se desactivó la optimización de código del build de release. Kotlin pasó 216 pruebas unitarias, lint y las compilaciones debug y release. Las versiones destinadas a instalación son [Kotlin v0.3.1](https://github.com/OperviaStartup/service-compliance-kotlin/releases/tag/v0.3.1) y [Flutter v0.8.0](https://github.com/OperviaStartup/service-compliance-flutter/releases/tag/v0.8.0).

<h2 id="anexo-j-alcance-validacion" style="break-before: page;">Anexo J. Alcance de la validación TB2</h2>

<div class="validation-scope">

| Área | Evidencia de la entrega |
|---|---|
| Despliegue público | El 3 de diciembre, Render respondió HTTP 200 en salud y OpenAPI y enumeró 61 operaciones. La API v0.6.0 de referencia expuso 68. La diferencia incluye consultas de correctivas, reportes, planificación, asignación y administración. El recorrido autenticado de v0.6.0 se verificó en PostgreSQL local. |
| Correo, alertas y avisos | La API integra Resend y Kotlin incluye un buzón operativo. Las pruebas locales verifican el flujo de invitación y la lógica de alertas. El envío real de correo queda por verificar en el entorno alojado. El push con Firebase Cloud Messaging descrito en TS-03 corresponde al diseño del backlog. |
| Dispositivos y usuarios | Los APK de entrega abrieron en un emulador Android 15. Las capturas del Capítulo IV corresponden a dos revisiones tempranas del prototipo y la landing. El registro revisado carece de una ronda documentada de uso de la beta final con las sesiones por segmento del enunciado y de una prueba en un dispositivo físico. |
| Mapa de impacto | La figura del Capítulo II y su tabla documentan metas, actores, impactos, entregables e historias. La figura se elaboró para el informe a partir de esa matriz. |

</div>

[Contrato público](https://service-compliance-api.onrender.com/api-docs) · [API v0.6.0](https://github.com/OperviaStartup/serviceComplianceAPI/releases/tag/v0.6.0)
