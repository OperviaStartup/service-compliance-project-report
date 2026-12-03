<div style="page-break-before: always;"></div>

<a id="capitulo-iv-product-implementation-validation"></a>
# Capítulo IV: Product Implementation & Validation

Este capítulo registra los incrementos implementados de Service Compliance. El proyecto integra una REST API en Java 17 y Spring Boot 4.1.1, persistencia mediante PostgreSQL, despliegue en Render, una Landing Page publicada mediante GitHub Pages, artefactos de diseño en Figma y una aplicación Android nativa en Kotlin para el operario. Cada Sprint distingue las capacidades del backend de los recorridos disponibles en la aplicación móvil.

La API de Sprint 1 cubre el flujo técnico inicial de autenticación/autorización, consulta y registro de obligaciones, ejecución y evidencia. No se atribuyen a ese incremento los futuros módulos completos de Service Planning, Compliance Management, Corrective Actions, Reports, administración empresarial ni sincronización offline. En particular, el registro de una ejecución a través de la API no implica que un supervisor haya determinado su Compliance Result.

<a id="41-software-configuration-management"></a>
## 4.1. Software Configuration Management

<a id="411-software-development-environment-configuration"></a>
### 4.1.1. Software Development Environment Configuration

El equipo organiza documentación, diseño e implementación en herramientas diferentes, vinculadas mediante repositorios y artefactos reproducibles. La configuración constatada en el backend incluye Spring Boot, Gradle, JPA/Hibernate, Flyway, PostgreSQL, Spring Security, JWT, validación de solicitudes y documentación OpenAPI/Swagger. Esta selección corresponde al código del repositorio `serviceComplianceAPI`, no al diseño anterior que mencionaba ASP.NET Core.

| Actividad | Herramienta / producto | Aplicación dentro de Opervia | Referencia |
|---|---|---|---|
| Gestión de historias y Sprint | Trello | Backlog, prioridades y tareas | Enlace del tablero del equipo; comprobar acceso público |
| Versionamiento | Git y GitHub | Report, Landing Page y API en repos independientes | https://github.com/OperviaStartup |
| Diseño UI/UX | Figma | Wireframes, mockups y prototipos | Archivo del equipo «Grupo-3: Service Compliance» |
| Diagramas de flujos | Lucidchart / Overflow | Wireflows y User Flows | Archivo de diagramas del equipo |
| Desarrollo backend | Java 17, Spring Boot 4.1.1 y Gradle | REST API propia | Repositorio `serviceComplianceAPI`, `build.gradle` |
| Persistencia | PostgreSQL, JPA/Hibernate, Flyway | Entidades y migraciones del backend | Repositorio backend y despliegue Render |
| Seguridad de API | Spring Security, JWT y BCrypt | Autenticación, contraseñas y autorización por rol | Repositorio backend |
| Documentación/ensayos | OpenAPI, Swagger UI | Documentación e invocación de endpoints | `/swagger-ui.html` y `/api-docs` de la API |
| Despliegue backend | Docker y Render | Construcción y exposición del servicio | Render, servicio `service-compliance-api` |
| Landing Page | HTML5, CSS3, JavaScript | Web informativa responsiva | `service-compliance-landingpage` |
| Despliegue web | GitHub Pages, GitHub Actions | Publicación del Landing Page | Workflow `pages.yml` |

El `build.gradle` del repositorio incluye Spring Boot `4.1.1`, toolchain Java 17, starters para web, data JPA, security y validation, Flyway y driver PostgreSQL. Los servicios externos de notificación y los mecanismos móviles de captura/sincronización forman parte del diseño posterior y no se presentan como integraciones terminadas.

<img src="resources/13-chapter-04/01-development-environment.png" alt="Entorno de desarrollo del backend" />

*Figura 4.1. Entorno de desarrollo utilizado para los módulos de la REST API.*

<a id="412-source-code-management"></a>
### 4.1.2. Source Code Management

El equipo mantiene repositorios separados para documentación, Landing Page y backend, todos dentro de la organización OperviaStartup. Esta separación distingue la evolución del informe y los artefactos UX/UI de los productos desplegables y permite relacionar cada incremento con sus commits.

| Producto | Repositorio | Estado en esta versión |
|---|---|---|
| Project Report | https://github.com/OperviaStartup/service-compliance-project-report | Documentación y recursos de diseño |
| Landing Page | https://github.com/OperviaStartup/service-compliance-landingpage | Código web y publicación GitHub Pages |
| REST API | https://github.com/OperviaStartup/serviceComplianceAPI | Código de Spring Boot, migraciones y endpoints |

El backend documentado trabaja sobre la rama `main`. La práctica observada de uso de `main` y Conventional Commits no permite afirmar, por sí sola, que GitFlow esté implementado completamente. La política propuesta contempla `main` para versiones estables, `develop` para integración, `feature/<tema>` para cambios aislados, `release/<versión>` para preparar versiones y `hotfix/<tema>` para correcciones urgentes.

Los mensajes de commit siguen la convención `tipo: descripción`, con tipos tales como `feat`, `fix`, `docs`, `test` y `chore`. Semantic Versioning se reserva para versiones identificables de los productos: `MAJOR.MINOR.PATCH`, sin confundir `0.0.1-SNAPSHOT` del build de Gradle con una release publicada de la API.

<img src="resources/13-chapter-04/02-backend-commits.png" alt="Historial de commits del backend" />

*Figura 4.2. Commits del repositorio de REST API, como evidencia de cambios registrados en GitHub.*

<img src="resources/13-chapter-04/03-report-commits.png" alt="Historial de commits de documentación" />

*Figura 4.3. Commits del Project Report; su participación se interpreta separadamente de la autoría del backend.*

<a id="413-source-code-style-guide--conventions"></a>
### 4.1.3. Source Code Style Guide & Conventions

Las convenciones se adaptan a las tecnologías realmente utilizadas y mantienen nombres técnicos en inglés para recursos, archivos y código fuente. En Java, se utilizan clases y enums en `PascalCase`, métodos y variables en `camelCase`, constantes en `UPPER_SNAKE_CASE` y nombres de paquetes en minúsculas. Los endpoints REST identifican recursos del negocio mediante sustantivos, y los códigos HTTP distinguen creación, consulta, rechazo por permisos y solicitudes inválidas.

El backend separa paquetes `authentication`, `obligations`, `executions` y `shared`. En los módulos observados se distinguen `application`, `domain` y `interface.rest`, con infraestructura de persistencia/seguridad según corresponda. Esta separación es una organización de código inspirada en DDD; no implica que los paquetes actuales implementen por completo los Bounded Contexts estratégicos definidos para el producto futuro.

<img src="resources/13-chapter-04/04-ddd-package-structure.png" alt="Paquetes de código de Service Compliance API" />

*Figura 4.4. Paquetes de módulos existentes en la API durante Sprint 1.*

Para la Landing Page se utilizan nombres semánticos de elementos HTML, estilos agrupados por función y JavaScript para interacciones del sitio. Los idiomas se representan mediante identificadores de mensaje en lugar de duplicar toda la estructura HTML.

La validación de entradas, el control de permisos en servidor y la protección de credenciales son responsabilidades de la API. La ocultación de un botón por rol nunca reemplaza la autorización del endpoint. Las pruebas de comportamiento deberían relacionarse con Acceptance Criteria y, cuando aplique BDD, emplear Gherkin con pasos verificables.

<a id="414-software-deployment-configuration"></a>
### 4.1.4. Software Deployment Configuration

El backend utiliza un servicio de Render configurado para ejecutar la aplicación Spring Boot y conectarla con PostgreSQL mediante variables de entorno. El flujo de despliegue documentado emplea Docker y Gradle para construir y ejecutar el artefacto Java. Flyway gestiona las migraciones del esquema y `ddl-auto=validate` contrasta el mapeo con las tablas existentes, evitando presentar Hibernate como mecanismo principal de creación del esquema en producción.

| Componente | Destino / mecanismo | Estado actual |
|---|---|---|
| REST API | Render, servicio Docker | Desplegado por el equipo |
| Database | PostgreSQL en Render | Desplegada y conectada a la API, según el equipo |
| Landing Page | GitHub Pages por GitHub Actions | Publicada |

Las variables `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET` y otras credenciales o parámetros sensibles se inyectan mediante la configuración del servicio, sin incluir valores secretos en el repositorio ni en el informe. Las capturas de la configuración deben revisarse antes de publicar el PDF para asegurar que no revelen contraseñas o tokens.

<img src="resources/13-chapter-04/05-render-blueprint.png" alt="Configuración de despliegue de servicio en Render" />

*Figura 4.5. Servicio backend registrado en Render.*

<img src="resources/13-chapter-04/06-render-environment-variables.png" alt="Variables de entorno del backend en Render" />

*Figura 4.6. Sección de variables de entorno utilizada para la conexión y configuración del despliegue, con valores sensibles ocultos.*

URLs de referencia documentadas por el equipo:

- API health: https://service-compliance-api.onrender.com/health
- Swagger UI: https://service-compliance-api.onrender.com/swagger-ui.html
- OpenAPI: https://service-compliance-api.onrender.com/api-docs
- Landing Page: https://operviastartup.github.io/service-compliance-landingpage/

Estas direcciones identifican los despliegues actuales del proyecto.

Deployment Diagram (C4). Para la documentación del despliegue real, el modelo debe representar: navegador del visitante, GitHub Pages; cliente de API/Swagger, servicio Java en Render, PostgreSQL. Las aplicaciones Android/Flutter no se mostrarán como contenedores desplegados: podrán aparecer únicamente identificadas como clientes futuros, diferenciados gráficamente. Este diagrama debe ser coherente con Spring Boot, no con un stack anterior de ASP.NET Core o MySQL.


<a id="42-landing-page-mobile-application-implementation"></a>
## 4.2. Landing Page & Mobile Application Implementation

El Sprint 1 estuvo orientado a disponer de un backend demostrable y un Landing Page publicado. El backend permite exponer y documentar servicios REST para el flujo inicial entre supervisor y operario; la publicación web habilita la presentación pública de la propuesta. La incorporación del administrador organizacional y las aplicaciones móviles completas corresponden a trabajo posterior al incremento verificado. El Landing Page publicado incluye acceso al prototipo mediante Figma, sin checkout ni captación de datos comerciales.

<a id="421-sprint-1"></a>
### 4.2.1. Sprint 1: Backend inicial y publicación del Landing Page

<a id="4211-sprint-planning-1"></a>
#### 4.2.1.1. Sprint Planning 1

El objetivo del Sprint fue exponer, mediante una API documentada y persistente, una primera secuencia técnica de operación del servicio: autenticar, consultar obligaciones, registrar ejecuciones y asociar evidencias. En paralelo se publicó el Landing Page de Opervia.

| Elemento de Sprint Planning | Registro de Sprint 1 |
|---|---|
| Sprint | 1 |
| Sprint anterior / retrospectiva | No aplica: primer Sprint de implementación descrito |
| Sprint Goal | Disponer de API REST accesible, documentada y persistente para un flujo inicial supervisor a operario y publicar un Landing Page informativo |
| Capacidad planificada | 26 Story Points en la tabla original; no equivale a velocidad efectivamente alcanzada |
| Medida de logro | Endpoints invocables, despliegue documentado, datos persistentes y Landing Page accesible; los resultados deben respaldarse con pruebas |

El Sprint Planning relaciona los compromisos US-17 (5 SP), US-02 (5 SP), US-04 (3 SP), US-05 (5 SP), US-06 (3 SP) y TS-01 (5 SP), con un total de 26 Story Points.

| Historia | Compromiso descrito | Evidencia de capacidad técnica |
|---|---|---|
| US-17 | Autenticarse y acceder según rol | Endpoints de autenticación, seguridad y autorización documentados |
| US-02 | Definir obligación | API para crear obligaciones |
| US-04 | Consultar obligaciones asignadas | Endpoint de consulta |
| US-05 | Registrar Execution | Endpoint de registro de ejecución |
| US-06 | Registrar evidencia | Endpoint de evidencia |
| TS-01 | REST API documentada | Swagger/OpenAPI documentado |
| US-18/US-19 | Presentación web y exploración del prototipo | Landing Page publicada con enlace a Figma |

<a id="4212-aspect-leaders-and-collaborators"></a>
#### 4.2.1.2. Aspect Leaders and Collaborators

La participación se presenta respetando los aportes declarados por el equipo. Jean Pool Alexander Arias Tasayco desarrolló tanto el backend como la versión inicial del Landing Page. Los seis integrantes participaron en Figma y documentación. La validación fue coordinada y realizada por Ángel Thyago Flores Eusebio y Carlos Franco Blancas Chávez, según la confirmación del equipo. Esta distribución no se debe reinterpretar como si cada miembro hubiera escrito código de la API o del Landing Page.

| Aspecto | Responsabilidad documentada | Evidencia adecuada |
|---|---|---|
| API REST, persistencia y despliegue | Jean Pool Alexander Arias Tasayco | Código, commits, configuración, screenshots y ensayos |
| Landing Page inicial y publicación | Jean Pool Alexander Arias Tasayco | Código web, commits y GitHub Pages |
| Diseño UX/UI | Participación de los seis integrantes | Version history de Figma y frames atribuidos |
| Project Report | Participación de los seis integrantes | Commits/PRs y Registro de Versiones |
| Sesiones de validación | Ángel Thyago Flores Eusebio y Carlos Franco Blancas Chávez | Grabaciones, participantes, actas y fichas heurísticas |
| Aplicaciones móviles | Ningún integrante ha implementado aún una app ejecutable | No se atribuyen commits ni evidencias inexistentes |

<img src="resources/13-chapter-04/07-sprint-responsibilities.png" alt="Tablero de tareas de Sprint 1" />

*Figura 4.7. Tablero de trabajo del Sprint. La asignación mostrada debe interpretarse junto con la autoría real confirmada de los entregables.*

<a id="4213-sprint-backlog-1"></a>
#### 4.2.1.3. Sprint Backlog 1

La siguiente matriz organiza las Engineering Tasks identificadas en el Sprint 1. El registro documental disponible no permite reconstruir estimaciones históricas en horas; por tanto, no se presentan cifras creadas a posteriori como si hubieran sido acordadas en Sprint Planning.

| Task ID | Relación | Engineering Task identificada | Responsable del producto implementado | Horas | Estado sustentado |
|---|---|---|---|---|---|
| S1-T01 | TS-01 | Configurar Spring Boot, Gradle y estructura modular | Jean | No registrada | Código presente |
| S1-T02 | US-17 | Implementar registro/login y JWT | Jean | No registrada | Código/endpoints presentes |
| S1-T03 | US-17 | Aplicar permisos SUPERVISOR/OPERATOR | Jean | No registrada | Código y rechazo por rol documentados |
| S1-T04 | TS-01 | Configurar PostgreSQL y migración Flyway | Jean | No registrada | Migración/despliegue evidenciados |
| S1-T05 | US-02/US-04 | Crear y consultar obligaciones | Jean | No registrada | Endpoints documentados |
| S1-T06 | US-05 | Registrar ejecuciones | Jean | No registrada | Endpoint documentado |
| S1-T07 | US-06 | Registrar y consultar evidencia | Jean | No registrada | Endpoints documentados |
| S1-T08 | TS-01 | Aplicar validaciones y respuestas de error | Jean | No registrada | Contrato/error evidenciado parcialmente |
| S1-T09 | TS-01 | Publicar Swagger/OpenAPI | Jean | No registrada | Captura de Swagger disponible |
| S1-T10 | US/TS | Diseñar/ejecutar pruebas unitarias, integración y flujo | Jean; validar participantes | No registrada | Evidencia de ejecución insuficiente para certificar suite completa |
| S1-T11 | UX | Diseñar pantallas core | Equipo de Figma | No registrada | Mockups de acceso, operario y supervisor disponibles; app no implementada |
| S1-T12 | SP-01 | Investigación de aprendizaje autónomo | No confirmada | No registrada | No ejecutada según el equipo; no computar como Done |
| S1-T13 | US-18/US-19 | Implementar Landing Page y acceso al prototipo | Jean | No registrada | Sitio publicado con enlace de prototipo |

La descomposición se limita a tareas identificadas en el incremento. Sin las estimaciones originales ni capturas de la evolución del tablero no es posible comprobar su duración o transición entre estados. Las tareas móviles corresponden a diseño y no se describen como entrega de APK.

<a id="4214-development-evidence-for-sprint-review"></a>
#### 4.2.1.4. Development Evidence for Sprint Review

La evidencia de desarrollo muestra configuración y código relacionados con las capacidades declaradas. El backend sigue una separación modular: seguridad/autenticación, obligaciones y ejecuciones, con piezas compartidas de infraestructura y contratos. Este avance constituye una implementación inicial del dominio; no significa que el código actual modele todos los BC de Strategic DDD.

| Evidencia | Relación con Sprint | Lectura correcta |
|---|---|---|
| E1: Paquetes modularizados | TS-01 | Organización del código Java/DDD |
| E2: Autenticación | US-17 | Implementación de seguridad y acceso |
| E3: Restricciones por rol | US-17 | Autorización de acciones según role |
| E4: Obligaciones | US-02 / US-04 | Registrar/consultar obligaciones de Sprint 1 |
| E5: Ejecuciones y evidencia | US-05 / US-06 | Persistencia asociada a ejecución |
| E6: Flyway y PostgreSQL | TS-01 | Esquema persistente y migraciones |
| E7: Docker y Render | TS-01 | Configuración y despliegue backend |

<img src="resources/13-chapter-04/08-ddd-source-tree.png" alt="Estructura de módulos Java" />

*Figura 4.8. Organización modular observada en el código fuente.*

<img src="resources/13-chapter-04/09-authentication-implementation.png" alt="Captura de autenticación del backend" />

*Figura 4.9. Evidencia técnica de autenticación.*

<img src="resources/13-chapter-04/10-role-authorization.png" alt="Captura de autorización por roles" />

*Figura 4.10. Evidencia de permisos y restricciones por rol.*

<img src="resources/13-chapter-04/11-obligation-implementation.png" alt="Captura de módulo de obligaciones" />

*Figura 4.11. Endpoints o código del módulo de obligaciones.*

<img src="resources/13-chapter-04/12-execution-evidence-implementation.png" alt="Captura de módulo de ejecución y evidencia" />

*Figura 4.12. Endpoints o código de ejecución y evidencia.*

<img src="resources/13-chapter-04/13-postgresql-flyway.png" alt="Captura de PostgreSQL y Flyway" />

*Figura 4.13. Configuración de persistencia en PostgreSQL y Flyway.*

Los commits enlazados a continuación ofrecen referencias verificables a los cambios del repositorio.

| Repositorio | Referencia comprobable | Alcance de la evidencia |
|---|---|---|
| `serviceComplianceAPI` | [Commit `7b3fad8`](https://github.com/OperviaStartup/serviceComplianceAPI/commit/7b3fad80fe1fa2991409dc53ec6b559a6d1432cb) | Cambio registrado en el historial de GitHub. |
| `service-compliance-landingpage` | [Commit `58bd0a0`](https://github.com/OperviaStartup/service-compliance-landingpage/commit/58bd0a02a1ba7a4e7bd69a80b6bd51b43ee77877) | Cambio registrado en el historial de GitHub. |

<a id="4215-testing-suite-evidence-for-sprint-review"></a>
#### 4.2.1.5. Testing Suite Evidence for Sprint Review

La verificación funcional documentada para el backend se centra en autenticación, permisos y relación obligación a ejecución a evidencia. La siguiente matriz resume los escenarios funcionales del incremento.

| Tipo de prueba | Historia | Escenario verificable | Resultado esperado |
|---|---|---|---|
| Integración / API | US-17 | Registro de usuario permitido por backend actual | `201 Created` si request es válida |
| Integración / API | US-17 | Credenciales válidas | `200 OK` y mecanismo de sesión/token |
| Autorización | US-17 | Operador intenta crear obligación | `403 Forbidden` |
| Integración / API | US-02 | Supervisor registra obligación válida | `201 Created` |
| Integración / API | US-04 | Usuario autorizado consulta obligaciones | `200 OK` |
| Integración / API | US-05 | Operario registra ejecución vinculada | `201 Created` |
| Integración / API | US-06 | Operario registra evidencia de ejecución | `201 Created` |
| Validación | US/TS | Request incompleto o inválido | `400 Bad Request` |
| Autenticación | US-17 | Token inválido/ausente | `401 Unauthorized` |

<a id="4216-execution-evidence-for-sprint-review"></a>
#### 4.2.1.6. Execution Evidence for Sprint Review

El flujo técnico propuesto para el Sprint puede recorrerse mediante Swagger: un supervisor autenticado registra una obligación; un operario autorizado consulta el trabajo, registra una ejecución y asocia evidencia; la API rechaza acciones reservadas al supervisor cuando las solicita un operador. El resultado demuestra una secuencia de operaciones REST, no una navegación real en Android/iOS.

<img src="resources/13-chapter-04/25-e2e-user-flow.png" alt="Diagrama del flujo de operaciones REST entre supervisor, sistema y operario" />

*Figura 4.14. Diagrama del flujo E2E documentado para backend. Es una representación de interacciones, no un screenshot de la ejecución de pruebas.*

<a id="4217-services-documentation-evidence-for-sprint-review"></a>
#### 4.2.1.7. Services Documentation Evidence for Sprint Review

La API publica un contrato OpenAPI consultable mediante Swagger UI. La relación de endpoints documentados para el incremento incluye autenticación, obligaciones, ejecución, evidencia y health check.

| Método | Ruta | Rol/restricción documentada | Resultado esperado principal |
|---|---|---|---|
| `POST` | `/api/v1/auth/register` | Público en backend actual | Crear cuenta (`201`) |
| `POST` | `/api/v1/auth/login` | Público | Autenticación (`200`) |
| `GET` | `/api/v1/auth/me` | Usuario autenticado | Datos del principal (`200`) |
| `POST` | `/api/v1/obligations` | Supervisor | Crear obligación (`201`) |
| `GET` | `/api/v1/obligations` | Autenticado; verificar filtro de alcance | Listar obligaciones (`200`) |
| `POST` | `/api/v1/executions` | Operario | Registrar ejecución (`201`) |
| `GET` | `/api/v1/executions/{id}` | Autenticado y autorizado | Consultar ejecución (`200`) |
| `POST` | `/api/v1/executions/{id}/evidence` | Operario | Registrar evidencia (`201`) |
| `GET` | `/api/v1/executions/{id}/evidence` | Autenticado y autorizado | Consultar evidencia (`200`) |
| `GET` | `/health` | Público | Comprobación de disponibilidad |

Consideración funcional. El endpoint público `/auth/register` documenta lo que existe en la API actual. No coincide todavía con la decisión comercial más reciente de que el administrador de la empresa prestadora cree o invite usuarios dentro de cupos contratados. El servicio tendrá que evolucionar; esta diferencia se registra como brecha real y no se oculta atribuyendo comportamiento de administrador al endpoint presente.

Los códigos `400`, `401`, `403`, `404` y `500` forman parte de la convención de respuesta del servicio.

<img src="resources/13-chapter-04/26-swagger-ui.png" alt="Interfaz Swagger UI del backend" />

*Figura 4.15. Swagger UI y grupos de recursos publicados para la REST API.*

Referencias: [Swagger UI](https://service-compliance-api.onrender.com/swagger-ui.html) · [OpenAPI Specification](https://service-compliance-api.onrender.com/api-docs) · [Código fuente](https://github.com/OperviaStartup/serviceComplianceAPI).


<a id="4218-software-deployment-evidence-for-sprint-review"></a>
#### 4.2.1.8. Software Deployment Evidence for Sprint Review

El equipo publicó la API y PostgreSQL en Render y el Landing Page en GitHub Pages. La API ejecuta las migraciones de Flyway antes de atender solicitudes. La publicación del Landing Page se realiza desde el repositorio de código mediante workflow GitHub Actions, lo que separa la autoría del HTML del mecanismo de despliegue.

<img src="resources/13-chapter-04/14-docker-render-configuration.png" alt="Configuración Docker y Render del backend" />

*Figura 4.16. Configuración del backend para ejecución en Render.*

<img src="resources/13-chapter-04/41-github-pages-workflow.png" alt="Workflow de publicación de Landing Page" />

*Figura 4.17. Workflow GitHub Actions para la publicación del sitio informativo.*

La versión vigente del sitio se encuentra publicada en [Service Compliance | Opervia](https://operviastartup.github.io/service-compliance-landingpage/). El Landing Page presenta la propuesta de valor, la cadena de trazabilidad y las experiencias de operario y supervisión. La publicación incluye un selector de idioma, con inglés como contenido predeterminado y español como alternativa.

<p align="center"><img src="resources/12-chapter-03/landing-page/landing-hero.png" alt="Captura de la sección principal de la landing page publicada de Service Compliance" width="800"></p>

*Figura 4.18. Sección principal de la landing page publicada de Service Compliance.*

<p align="center"><img src="resources/12-chapter-03/landing-page/landing-product-flow.png" alt="Captura de la sección de producto de la landing page publicada de Service Compliance" width="800"></p>

*Figura 4.19. Sección de producto de la landing page publicada, con ejecución, evidencia e historial de caso.*

La Landing Page comunica la propuesta de valor, el flujo de trazabilidad y el acceso al prototipo de producto.

<a id="4219-team-collaboration-insights-during-sprint"></a>
#### 4.2.1.9. Team Collaboration Insights during Sprint

La colaboración durante el Sprint tuvo dos tipos distintos de aportes: implementación directa de productos y trabajo de diseño/documentación/validación. El backend y la versión inicial de la Landing Page fueron desarrollados por Jean; todos los integrantes trabajaron en Figma y Project Report, mientras que Ángel y Carlos realizaron las validaciones, según lo informado por el equipo. Esta distribución debe reflejarse con precisión en los gráficos de GitHub y en los historiales de Figma, sin presentar como commits de backend contribuciones que se hicieron únicamente en documentación.

<img src="resources/13-chapter-04/30-sprint-collaboration.png" alt="Gráfico GitHub de contribuciones" />

*Figura 4.20. Vista de analíticos de colaboración disponible. El gráfico debe interpretarse por repositorio y periodo analizado.*

Los commits del Project Report no miden por sí solos la participación en diseño de pantallas, entrevistas o revisión de artefactos. Las contribuciones de Figma y validación necesitan evidencia específica (historial de cambios, responsables del artefacto, archivos y grabaciones), además de la tabla de participación del equipo.

<a id="422-sprint-2"></a>
### 4.2.2. Sprint 2: Revisión de cumplimiento, seguimiento correctivo y continuidad offline

El incremento documentado reúne cinco historias de usuario —US-10, US-11, US-12, US-14 y US-08— y la historia técnica TS-02. Su alcance conecta el registro del trabajo de campo con la revisión de supervisión, la decisión de cumplimiento, el seguimiento correctivo y la consulta del historial del caso. Por otro lado, la US-08 permite al operario continuar el registro sin conexión inmediata, mientras TS-02 proporciona la cola persistente y los mecanismos de sincronización idempotente que conservan el trabajo y evitan duplicar operaciones al reintentar.

<a id="4221-sprint-planning-2"></a>
#### 4.2.2.1. Sprint Planning 2

El objetivo del Sprint 2 fue que el trabajo registrado por el operario pueda conservarse ante una pérdida de conexión, recuperarse en el servidor y quedar disponible para una revisión de cumplimiento trazable. La revisión reúne los hechos de la ejecución; la decisión del supervisor expresa su evaluación; las acciones correctivas y el historial conservan las actuaciones posteriores sin reemplazar lo ocurrido originalmente.

| Sprint # | Sprint 2 |
|---|---|
| Date | 2026-11-22 |
| Time | 07:00 PM |
| Location | Reunion virtual mediante Discord |
| Prepared By | Flores Eusebio, Angel Thyago |
| Attendees (to planning meeting) | Flores Eusebio, Angel Thyago / Arias Tasayco, Jean Pool Alexander / Ayasta Martel, Zayd Jaffar / Blancas Chávez, Carlos Franco / Montes Maza, Augusto Sebastian / Sánchez Espinoza, Mathias Enrique |
| Sprint 1 Review Summary | El incremento anterior documentó autenticación/autorización, obligaciones, ejecución y evidencia en la API, junto con la publicación del Landing Page. |
| Sprint 1 Retrospective Summary | El Sprint 1 permitió establecer la base del backend y publicar el Landing Page. Como oportunidades de mejora, se identificaron la necesidad de fortalecer la integración con la aplicación móvil, ampliar las pruebas del flujo completo y documentar las evidencias junto con cada avance. Para el Sprint 2 se priorizaron estas mejoras, incorporando la revisión de cumplimiento y la continuidad del trabajo sin conexión. |
| Sprint 2 Goal | Permitir que el operario conserve su trabajo ante interrupciones de conectividad y lo sincronice sin duplicar registros, mientras el supervisor dispone de información trazable para revisar ejecuciones, evaluar el cumplimiento y gestionar acciones correctivas. El objetivo se comprobará cuando el trabajo sobreviva al reinicio de la aplicación, los reintentos no generen duplicados y las decisiones y actuaciones permanezcan consultables en el historial del caso. |
| Sprint 2 Velocity | 40 SP |
| Sum of Story Points | 39 SP: US-10 (5), US-11 (8), US-12 (5), US-14 (5), US-08 (8) y TS-02 (8). |

<a id="4222-aspect-leaders-and-collaborators"></a>
#### 4.2.2.2. Aspect Leaders and Collaborators

Los aspectos de trabajo considerados son revisión y decisión de cumplimiento, gestión correctiva e historial, continuidad offline y sincronización, pruebas e integración y documentación del incremento. El aspecto de continuidad offline comprende tanto el recorrido del operario de US-08 como la infraestructura de persistencia e idempotencia de TS-02. La matriz LACX identifica quién lidera cada aspecto y quién colabora, manteniendo correspondencia con las tareas del Sprint.

| Team Member (Last Name, First Name) | GitHub Username | Revisión y decisión de cumplimiento | Correctivas e historial del caso | Continuidad offline y sincronización | Pruebas e integración | Documentación |
|---|---|---|---|---|---|---|
| Arias Tasayco, Jean Pool Alexander | Jean-AT | L | C | C | C | C |
| Ayasta Martel, Zayd Jaffar | ZaydAyasta | C | L | C | C | C |
| Blancas Chávez, Carlos Franco | CarlosBlancas969 | C | C | C | C | C |
| Flores Eusebio, Angel Thyago | angelfdevs | C | C | L | C | L |
| Montes Maza, Augusto Sebastian | asmmaza | C | C | C | C | C |
| Sánchez Espinoza, Mathias Enrique | Nounz27 | C | C | C | L | C |


<a id="4223-sprint-backlog-2"></a>
#### 4.2.2.3. Sprint Backlog 2


| User Story ID | User Story Title | Work-Item / Task ID | Work-Item / Task Title | Description | Estimation (Hours) | Assigned To | Status |
|---|---|---|---|---|---|---|---|
| US-10 | Revisar la ejecución de una obligación | S2-T01 | Consultar una revisión consistente de la ejecución | Reunir obligación, criterios, ejecución, pasos, evidencias e impedimentos; identificar información faltante y aplicar el alcance del supervisor. | No registrada | Ayasta Martel, Zayd Jaffar | Done |
| US-11 | Evaluar el cumplimiento | S2-T02 | Registrar una decisión de cumplimiento versionada | Validar la revisión y los criterios, registrar resultado y fundamento y preservar las decisiones anteriores cuando exista reevaluación. | No registrada | Ayasta Martel, Zayd Jaffar | Done |
| US-12 | Asignar y dar seguimiento a una acción correctiva | S2-T03 | Gestionar la respuesta correctiva de un caso | Registrar una acción con responsable y fecha objetivo, consultar su estado y controlar su devolución o verificación sin cambiar el resultado original. | No registrada | Arias Tasayco, Jean Pool Alexander | Done |
| US-14 | Consultar el historial completo de un caso | S2-T04 | Recuperar la cronología del Compliance Case | Reunir los hechos y decisiones del caso en orden temporal, con paginación y aislamiento por rol y alcance autorizado. | No registrada | Arias Tasayco, Jean Pool Alexander | Done |
| US-08 | Continuar el registro sin conexión inmediata | S2-T05 | Habilitar el recorrido del operario sin conexión | Permitir continuar una actividad descargada, conservar su avance al reabrir la aplicación y distinguir el envío local pendiente de la confirmación del servidor. | No registrada | Flores Eusebio, Angel Thyago | Done |
| TS-02 | Implementar cola local e idempotencia de sincronización | S2-T06 | Implementar persistencia y procesamiento idempotente de operaciones | Guardar operaciones pendientes con identificadores, contenido y dependencias; recuperarlas después del reinicio y reutilizar su identidad en los reintentos para evitar efectos duplicados en el servidor. | No registrada | Flores Eusebio, Angel Thyago | Done |


<a id="4224-development-evidence-for-sprint-review"></a>
#### 4.2.2.4. Development Evidence for Sprint Review

El incremento comprende servicios de revisión de ejecuciones, decisiones de cumplimiento, gestión correctiva y consulta del historial del caso. En Kotlin, el desarrollo incorpora continuidad del registro sin conexión, persistencia de operaciones y sincronización posterior. La siguiente tabla identifica los commits de implementación relacionados con estas capacidades, diferenciando el soporte inicial del backend de las ampliaciones y la integración móvil.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| OperviaStartup/serviceComplianceAPI | feature/be-us-10-compliance-review | [88d5868](https://github.com/OperviaStartup/serviceComplianceAPI/commit/88d58685c6307ae94e2c4db0c2f0cd8daae060c8) | feat(compliance): add submitted execution review | Expose a supervisor-scoped, repeatable-read snapshot of the retained obligation definition, execution, evidence, exceptions, actors, and missing requirements without creating a compliance result or exposing private storage keys.<br><br>Refs: BE-US-10 | 2026-11-23 |
| OperviaStartup/serviceComplianceAPI | feature/be-us-11-compliance-result | [99c4e56](https://github.com/OperviaStartup/serviceComplianceAPI/commit/99c4e5621763aa2f9bba1bb6287fce75dfef8bfa) | feat(compliance): record versioned compliance results | Create one compliance case per obligation and append immutable, version-checked decisions with structured criteria and findings. Add Flyway V22, PostgreSQL concurrency and migration coverage, API documentation, and the compliance-decision CI flow.<br><br>Refs: BE-US-11 | 2026-11-23 |
| OperviaStartup/serviceComplianceAPI | feature/be-us-12-corrective-actions | [285b34c](https://github.com/OperviaStartup/serviceComplianceAPI/commit/285b34c92a70c1585a58bc9c352891d5bdf7930b) | feat(compliance): manage corrective actions | Add scoped corrective-action creation and queries, lifecycle history, optimistic concurrency, overdue calculation, Flyway V23, PostgreSQL coverage, and E2E workflow registration.<br><br>Refs: BE-US-12 | 2026-11-24 |
| OperviaStartup/serviceComplianceAPI | feature/be-us-14-case-timeline | [59f5c88](https://github.com/OperviaStartup/serviceComplianceAPI/commit/59f5c885c11a4badb95418630de3040a490190bb) | feat(compliance): expose case timeline | Project immutable case sources into a scoped, versioned timeline with stable asOf cursor pagination and protected resource references.<br><br>Refs: BE-US-14 | 2026-11-29 |
| OperviaStartup/serviceComplianceAPI | feature/be-us-08-offline-sync | [659af79](https://github.com/OperviaStartup/serviceComplianceAPI/commit/659af796baf12f74062628f501bd6efa02c66cbf) | feat(field-operations): add recoverable offline synchronization | Process bounded operator batches with per-item transactions, dependency ordering, 30-day replay protection, and stable sync outcomes. Add Flyway V20, Kotlin-facing documentation, and PostgreSQL/H2 coverage.<br><br>Refs: BE-US-08 | 2026-11-21 |
| OperviaStartup/serviceComplianceAPI | feature/operator-offline-flow | [1847a6c](https://github.com/OperviaStartup/serviceComplianceAPI/commit/1847a6c6283658ec11a94bb835ace3c312cb0338) | feat(operations): support operator offline evidence synchronization | Sin cuerpo adicional. | 2026-12-01 |
| OperviaStartup/service-compliance-kotlin | feature/operator-offline-flow | [a32eced](https://github.com/OperviaStartup/service-compliance-kotlin/commit/a32eced8aedfc9d56b417f2a23ea29a45c7fe45e) | feat(operations): persist and synchronize operator offline work | Sin cuerpo adicional. | 2026-12-01 |

Los commits de revisión, decisión, correctivas y timeline respaldan respectivamente US-10, US-11, US-12 y US-14. La implementación inicial del batch y sus ampliaciones proporcionan el soporte de sincronización del backend. El commit Kotlin incorpora el recorrido offline y la infraestructura de persistencia y sincronización que respaldan US-08 y TS-02.

US-08 y TS-02 comparten componentes de implementación, pero responden a criterios distintos. La primera se comprueba mediante la continuidad del trabajo del operario; la segunda mediante la persistencia de la cola y el procesamiento repetido de una misma operación. Cada operación conserva su identificador y contenido durante el reintento. Una respuesta perdida no debe producir una nueva ejecución, evidencia o impedimento, y una operación rechazada debe conservarse identificada para su revisión.

El registro offline se produce sobre actividades cuyo detalle ya fue descargado. El inicio y los cambios de pasos se guardan con identificadores de operación y dependencias. Las capturas conservan su contenido y fecha; la cola conserva sus referencias sin guardar las imágenes como texto en la base de datos. El envío final local bloquea nuevas modificaciones y permanece pendiente hasta que el servidor confirme su aceptación.

La sincronización mantiene el orden, las versiones y la identidad originales de las operaciones. Los reintentos de una operación aceptada recuperan su resultado sin duplicar efectos. Cuando la API confirma todo el grupo, la aplicación recupera el estado real y actualiza su información local antes de retirarlo de los pendientes. Los rechazos no cambian fechas ni versiones para superar las reglas del servidor.

<a id="4225-testing-suite-evidence-for-sprint-review"></a>
#### 4.2.2.5. Testing Suite Evidence for Sprint Review

La verificación del incremento relaciona las cinco historias de usuario y TS-02 con las pruebas automatizadas existentes en el backend y en la aplicación Kotlin. Las pruebas del backend se encuentran en el directorio src/test del repositorio OperviaStartup/serviceComplianceAPI. Las pruebas de lógica de Kotlin se encuentran en app/src/test y las instrumentadas en app/src/androidTest del repositorio OperviaStartup/service-compliance-kotlin.

**Relación de pruebas diseñadas**

- **US-10 — Revisión de ejecuciones:** ComplianceReviewIntegrationTests verifica el servicio de revisión con ejecuciones enviadas, datos históricos retenidos, requisitos faltantes y aislamiento por rol, empresa y sede. Comprueba que la revisión no cree automáticamente una decisión de cumplimiento ni exponga claves privadas de almacenamiento.
- **US-11 — Decisión de cumplimiento:** ComplianceDecisionIntegrationTests verifica el servicio de decisión, la elegibilidad de resultados, los criterios y versiones de revisión, la concurrencia y la conservación de decisiones anteriores. ComplianceDecisionMigrationTests comprueba los contratos de migración de su persistencia.
- **US-12 — Acciones correctivas:** CorrectiveActionIntegrationTests verifica el servicio de correctivas, la elegibilidad del caso, el responsable asignado, el ciclo de vida, la concurrencia y la preservación del resultado original. CorrectiveActionMigrationTests comprueba los contratos de migración correspondientes.
- **US-14 — Historial del caso:** ComplianceTimelineIntegrationTests verifica la consulta del timeline, el orden de hechos y decisiones, la paginación estable y los límites de autorización.
- **US-08 — Continuidad del operario:** FieldExecutionViewModelTest comprueba la lógica del FieldViewModel ante pérdida de conexión, recuperación del avance y envío pendiente. OfflineExecutionScreenInstrumentedTest, OfflineExceptionScreenInstrumentedTest y OfflineSubmissionScreenInstrumentedTest verifican los controles y estados del recorrido. Las pruebas de persistencia complementan la recuperación de datos después de recrear el almacenamiento.
- **TS-02 — Cola e idempotencia:** OfflineBatchPlannerTest y OfflineSyncRemoteTest verifican la preparación y el transporte de lotes. RoomOfflineOperationStoreTest comprueba la cola y sus dependencias; OfflineSyncEngineInstrumentedTest, OfflineSyncWorkerTest y OfflineSyncMigrationTest verifican el consumidor, los reintentos y la migración del almacenamiento. En el backend, OfflineSyncIntegrationTests comprueba el procesamiento del batch, las dependencias, la repetición idempotente, los conflictos y el vencimiento.

**Commits relacionados con testing**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| OperviaStartup/serviceComplianceAPI | feature/be-us-10-compliance-review | [88d5868](https://github.com/OperviaStartup/serviceComplianceAPI/commit/88d58685c6307ae94e2c4db0c2f0cd8daae060c8) | feat(compliance): add submitted execution review | Expose a supervisor-scoped, repeatable-read snapshot of the retained obligation definition, execution, evidence, exceptions, actors, and missing requirements without creating a compliance result or exposing private storage keys.<br><br>Refs: BE-US-10 | 2026-11-23 |
| OperviaStartup/serviceComplianceAPI | feature/be-us-11-compliance-result | [99c4e56](https://github.com/OperviaStartup/serviceComplianceAPI/commit/99c4e5621763aa2f9bba1bb6287fce75dfef8bfa) | feat(compliance): record versioned compliance results | Create one compliance case per obligation and append immutable, version-checked decisions with structured criteria and findings. Add Flyway V22, PostgreSQL concurrency and migration coverage, API documentation, and the compliance-decision CI flow.<br><br>Refs: BE-US-11 | 2026-11-23 |
| OperviaStartup/serviceComplianceAPI | feature/be-us-12-corrective-actions | [285b34c](https://github.com/OperviaStartup/serviceComplianceAPI/commit/285b34c92a70c1585a58bc9c352891d5bdf7930b) | feat(compliance): manage corrective actions | Add scoped corrective-action creation and queries, lifecycle history, optimistic concurrency, overdue calculation, Flyway V23, PostgreSQL coverage, and E2E workflow registration.<br><br>Refs: BE-US-12 | 2026-11-24 |
| OperviaStartup/serviceComplianceAPI | feature/be-us-14-case-timeline | [59f5c88](https://github.com/OperviaStartup/serviceComplianceAPI/commit/59f5c885c11a4badb95418630de3040a490190bb) | feat(compliance): expose case timeline | Project immutable case sources into a scoped, versioned timeline with stable asOf cursor pagination and protected resource references.<br><br>Refs: BE-US-14 | 2026-11-29 |
| OperviaStartup/serviceComplianceAPI | feature/be-us-08-offline-sync | [659af79](https://github.com/OperviaStartup/serviceComplianceAPI/commit/659af796baf12f74062628f501bd6efa02c66cbf) | feat(field-operations): add recoverable offline synchronization | Process bounded operator batches with per-item transactions, dependency ordering, 30-day replay protection, and stable sync outcomes. Add Flyway V20, Kotlin-facing documentation, and PostgreSQL/H2 coverage.<br><br>Refs: BE-US-08 | 2026-11-21 |
| OperviaStartup/serviceComplianceAPI | feature/operator-offline-flow | [1847a6c](https://github.com/OperviaStartup/serviceComplianceAPI/commit/1847a6c6283658ec11a94bb835ace3c312cb0338) | feat(operations): support operator offline evidence synchronization | Sin cuerpo adicional. | 2026-12-01 |
| OperviaStartup/service-compliance-kotlin | feature/operator-offline-flow | [a32eced](https://github.com/OperviaStartup/service-compliance-kotlin/commit/a32eced8aedfc9d56b417f2a23ea29a45c7fe45e) | feat(operations): persist and synchronize operator offline work | Sin cuerpo adicional. | 2026-12-01 |

<img src="resources/13-chapter-04/46-suite-test-kotlin.png" alt="Resultado de 177 pruebas unitarias de la aplicación Kotlin sin fallos ni pruebas omitidas" />

*Figura 4.21. Reporte de pruebas unitarias de Kotlin: 177 pruebas ejecutadas, sin fallos ni pruebas omitidas.*

<img src="resources/13-chapter-04/47-pipeline-backend.png" alt="Jobs aprobados del pipeline del backend para migraciones, flujos PostgreSQL y recorrido HTTP E2E" />

*Figura 4.22. Pipeline del backend con los jobs de migraciones, flujos PostgreSQL y recorrido HTTP E2E aprobados.*

<a id="4226-execution-evidence-for-sprint-review"></a>
#### 4.2.2.6. Execution Evidence for Sprint Review

Las siguientes capturas registran la comprobación de las funcionalidades del Sprint 2. El recorrido del operario se ejecutó con la aplicación Kotlin en un emulador Android y un backend local; las operaciones de supervisión se comprobaron mediante Swagger UI. Para la continuidad offline se utilizó la actividad «Validación offline - Recepción». La revisión, decisión y gestión correctiva se demostraron con otra actividad previamente enviada, «Prueba offline - Detalle», cuya ejecución tiene el identificador 2.

**Continuidad del registro sin conexión — US-08 y TS-02**

Después de descargar el detalle con conexión, se inició la actividad sin red y se marcó el primer paso. La pantalla conserva el avance de uno de tres pasos y muestra dos operaciones locales pendientes de sincronización. El botón de envío permanece deshabilitado porque todavía faltan pasos y fotografías.

<img src="resources/13-chapter-04/48-kotlin-k1.png" alt="Actividad offline con el primer paso marcado y dos operaciones locales pendientes de sincronización" />

*Figura 4.23. Registro del primer paso sin conexión y diferenciación del avance local pendiente.*

La comprobación de reapertura consistió en cerrar la aplicación y volver a consultar la actividad sin restablecer la conexión. Se conserva el primer paso marcado y el aviso de operaciones pendientes, lo que permite retomar el trabajo guardado en el dispositivo.

<img src="resources/13-chapter-04/49-kotlin-k2.png" alt="Actividad reabierta sin conexión con el primer paso y las operaciones pendientes conservados" />

*Figura 4.24. Recuperación del avance local después de cerrar y reabrir la aplicación.*

Desde el requisito «Piso limpio» se abrió la cámara del emulador y se guardó una fotografía de prueba. La vista permite consultar la imagen y presenta el estado «Pendiente de sincronización», diferenciando la captura local de una evidencia ya confirmada por el servidor. La imagen del emulador sirve para comprobar la captura y persistencia del archivo, sin representar una evaluación de la limpieza del área.

<img src="resources/13-chapter-04/50-kotlin-k3.png" alt="Fotografía de prueba del requisito Piso limpio guardada localmente y pendiente de sincronización" />

*Figura 4.25. Consulta de una fotografía guardada en el dispositivo durante el recorrido offline.*

Al completar los pasos, el contador muestra tres de tres y la cola acumula cinco operaciones pendientes. En este momento solo se había guardado una de las dos fotografías exigidas; por ello, completar los pasos todavía no habilita el envío de la ejecución.

<img src="resources/13-chapter-04/51-kotlin-k4-1.png" alt="Tres pasos completos y una de dos fotografías registradas, con el envío todavía deshabilitado" />

*Figura 4.26. Pasos completos y envío bloqueado mientras falta un requisito fotográfico.*

La sección de fotografías identifica «Piso limpio» como guardada en el dispositivo y «Mostrador ordenado» como pendiente. Esta distinción permite conocer qué evidencia falta antes de enviar, conservando la posibilidad de tomar la segunda fotografía sin conexión.

<img src="resources/13-chapter-04/52-kotlin-k4-2.png" alt="Requisitos fotográficos con Piso limpio guardado localmente y Mostrador ordenado todavía pendiente" />

*Figura 4.27. Identificación de la fotografía pendiente para completar los requisitos de la actividad.*

Después de guardar la segunda fotografía y confirmar «Enviar ejecución», la aplicación conserva el envío final en el dispositivo. La pantalla muestra siete operaciones pendientes y aclara que el servidor aún no ha aceptado la ejecución. Los pasos, evidencias y notas quedan bloqueados para mantener el contenido del envío pendiente.

<img src="resources/13-chapter-04/53-kotlin-k5.png" alt="Envío final guardado sin conexión con siete operaciones pendientes y edición bloqueada" />

*Figura 4.28. Envío final pendiente de sincronización, conservado localmente hasta su aceptación por el servidor.*

Tras restablecer la conexión y sincronizar el trabajo, el detalle presenta la actividad como «Completada» y habilita «Ver ejecución enviada». El estado refleja la confirmación del registro operativo en el servidor; la evaluación del supervisor se consulta por separado.

<img src="resources/13-chapter-04/54-kotlin-k6.png" alt="Detalle de Validación offline - Recepción con estado Completada después de sincronizar" />

*Figura 4.29. Actualización de la actividad después de la sincronización con el backend local.*

Finalmente, la ejecución aparece en Historial con resultado «Completada», revisión «Pendiente de revisión» y sincronización «guardada en el servidor». Esta consulta comprueba la recuperación del registro confirmado y mantiene la separación entre el envío del operario y la decisión posterior del supervisor. El recorrido visual respalda la continuidad y recuperación del trabajo; las pruebas de reintentos e idempotencia se relacionan en el índice 4.2.2.5.

<img src="resources/13-chapter-04/55-kotlin-k7.png" alt="Detalle del historial con ejecución completada, pendiente de revisión y guardada en el servidor" />

*Figura 4.30. Consulta de la ejecución sincronizada en el historial del operario.*

**Revisión de la ejecución — US-10**

Con una sesión de supervisor se consultó `GET /api/v1/compliance-reviews/executions/2`. La respuesta HTTP 200 identifica al responsable de la consulta, la obligación revisada y la versión `execution-2-v15`. Esta versión permite relacionar la información consultada con la decisión que se registrará posteriormente.

<img src="resources/13-chapter-04/56-swagger-us10-1.png" alt="Respuesta HTTP 200 de la revisión de la ejecución 2 con supervisor, obligación y versión de revisión" />

*Figura 4.31. Consulta autorizada de la revisión de una ejecución enviada mediante Swagger UI.*

Al desplazarse por la misma respuesta se observan los pasos de la obligación, sus instrucciones, posiciones y marcas de finalización. El supervisor puede contrastar el trabajo esperado con el avance registrado sin que esta consulta constituya por sí misma una decisión de cumplimiento.

<img src="resources/13-chapter-04/57-swagger-us10-2.png" alt="Pasos de la ejecución revisada con instrucciones, orden y estado de finalización" />

*Figura 4.32. Detalle de los pasos completados dentro de la revisión de la ejecución.*

**Registro de la decisión de cumplimiento — US-11**

Se invocó `POST /api/v1/compliance-reviews/executions/2/results` utilizando la versión de revisión consultada. En este escenario de prueba, el supervisor consideró insuficiente la justificación del impedimento y registró un resultado `NON_COMPLIANT`, con criterio, hallazgo y explicación. La respuesta HTTP 201 identifica el caso 1, el resultado 1 y la primera versión de la decisión; este resultado corresponde a la evaluación de supervisión y no al estado declarado por el operario.

<img src="resources/13-chapter-04/58-swagger-us11-1.png" alt="Respuesta HTTP 201 del resultado no conforme con caso, versión, criterio y fundamento del escenario de prueba" />

*Figura 4.33. Registro de una decisión de cumplimiento no conforme para la ejecución revisada.*

**Asignación y consulta de una acción correctiva — US-12**

A partir del caso con resultado no conforme se ejecutó `POST /api/v1/compliance-cases/1/corrective-actions`. La respuesta HTTP 201 devuelve la acción correctiva 1, vinculada al resultado que la originó, con operario responsable, descripción, fecha objetivo y estado inicial `ASSIGNED`. El evento de asignación queda incluido en la respuesta para conservar la trazabilidad de la actuación.

<img src="resources/13-chapter-04/59-swagger-us12-1.png" alt="Acción correctiva creada con HTTP 201, responsable, fecha objetivo, resultado de origen y estado ASSIGNED" />

*Figura 4.34. Creación y asignación de una acción correctiva vinculada al caso evaluado.*

Luego se consultó `GET /api/v1/corrective-actions/1`. La respuesta HTTP 200 recupera la misma acción con sus datos, versión y evento de asignación, permitiendo dar seguimiento al registro creado. Esta captura corresponde a la acción asignada, antes de una atención o verificación posterior.

<img src="resources/13-chapter-04/60-swagger-us12-2.png" alt="Consulta HTTP 200 de la acción correctiva 1 con datos persistidos, versión y evento de asignación" />

*Figura 4.35. Recuperación de la acción correctiva para consultar su estado y antecedentes.*

**Consulta del historial del caso — US-14**

Se solicitó `GET /api/v1/compliance-cases/1/timeline?limit=20`. La respuesta HTTP 200 identifica el caso, la versión de decisión y la obligación asociada. El comienzo de la colección de eventos muestra el inicio de la ejecución, permitiendo relacionar los hechos operativos con el caso de cumplimiento.

<img src="resources/13-chapter-04/61-swagger-us14-1.png" alt="Inicio del historial del caso 1 con obligación asociada, versión de decisión y evento de inicio de ejecución" />

*Figura 4.36. Consulta del historial del caso y su relación con la obligación ejecutada.*

Otro segmento de la misma respuesta muestra el resultado no conforme y el evento `CORRECTIVE_ACTION_ASSIGNED`. Este último conserva el actor, la fecha y las referencias a la obligación y a la acción correctiva, lo que permite identificar la actuación de supervisión dentro del historial.

<img src="resources/13-chapter-04/62-swagger-us14-2.png" alt="Segmento del historial con resultado no conforme y evento de asignación de la acción correctiva" />

*Figura 4.37. Trazabilidad de la asignación correctiva dentro del historial del caso.*

La vista complementaria detalla el evento `COMPLIANCE_RESULT_RECORDED`, con referencias a la ejecución y al resultado, el actor responsable, la fecha y la versión de decisión. Su relación con la asignación correctiva permite reconstruir qué decisión dio lugar a la actuación posterior.

<img src="resources/13-chapter-04/63-swagger-us14-3.png" alt="Evento de decisión de cumplimiento con ejecución, resultado, actor, fecha y versión dentro del historial" />

*Figura 4.38. Detalle del resultado de cumplimiento registrado en la cronología del caso.*

<a id="4227-services-documentation-evidence-for-sprint-review"></a>
#### 4.2.2.7. Services Documentation Evidence for Sprint Review

El alcance de servicios reúne las operaciones que permiten revisar ejecuciones, registrar decisiones, dar seguimiento a correctivas, recuperar el timeline y sincronizar registros pendientes. Swagger se utilizará como cliente de demostración y como interfaz de consulta del contrato OpenAPI.

| Historia | Método HTTP | Sintaxis de llamada | Alcance autorizado | Parámetros y contenido relevante | Resultado esperado principal |
|---|---|---|---|---|---|
| US-10 | GET | /api/v1/compliance-reviews/executions/{executionId} | SUPERVISOR | executionId de una ejecución enviada. | Consultar revisión de la ejecución (`200`) |
| US-11 | POST | /api/v1/compliance-reviews/executions/{executionId}/results | SUPERVISOR | executionId y cuerpo de decisión conforme al contrato vigente, incluyendo la revisión y las versiones exigidas. | Registrar decisión de cumplimiento (`201`) |
| US-12 | POST | /api/v1/compliance-cases/{caseId}/corrective-actions | SUPERVISOR | caseId, responsable, descripción y fecha objetivo de la acción. | Crear acción correctiva (`201`) |
| US-12 | GET | /api/v1/corrective-actions/{actionId} | SUPERVISOR y OPERATOR | actionId. | Consultar acción correctiva (`200`) |
| US-12 | POST | /api/v1/corrective-actions/{actionId}/return | SUPERVISOR | actionId, versión y datos de devolución exigidos. | Devolver atención para corrección (`200`) |
| US-12 | POST | /api/v1/corrective-actions/{actionId}/verify | SUPERVISOR | actionId, versión y datos de verificación exigidos. | Verificar y cerrar acción correctiva (`200`) |
| US-14 | GET | /api/v1/compliance-cases/{caseId}/timeline | SUPERVISOR | caseId; cursor opcional y limit para paginación. | Consultar historial del caso (`200`) |
| US-08 / TS-02 | POST | /api/v1/sync/batches | OPERATOR | Multipart con manifest JSON, operaciones con identificadores y dependencias y archivos cuando corresponda. | Procesar lote de sincronización (`200`) |

En la sincronización, la respuesta incluye el resultado individual de cada operación: `SYNCED`, `RETRYABLE` o `REQUIRES_ATTENTION`. El código HTTP `200` indica que el lote fue procesado; la confirmación de cada cambio depende de su resultado individual.

<a id="4228-software-deployment-evidence-for-sprint-review"></a>
#### 4.2.2.8. Software Deployment Evidence for Sprint Review

El backend de Service Compliance está desplegado en Render, siguiendo la configuración presentada en Sprint 1. El servicio utiliza Docker para construir el ejecutable con Gradle y ejecutar la API de Spring Boot sobre Java 17. PostgreSQL proporciona la persistencia y las credenciales de conexión se configuran mediante variables de entorno del servicio. Durante el arranque, Flyway aplica las migraciones y Hibernate valida la correspondencia entre las entidades y el esquema.

Para este Sprint, las validaciones de Kotlin se realizaron  de manera local. La aplicación se construyó e instaló desde Android Studio en el emulador Android conectada al backend . Este entorno permitió comprobar el registro de pasos y fotografías sin conexión, la conservación del envío pendiente y su sincronización posterior con la API, según las capturas del índice 4.2.2.6.

El Landing Page conserva el esquema de publicación mediante GitHub Pages documentado en Sprint 1.

<a id="4229-team-collaboration-insights-during-sprint"></a>
#### 4.2.2.9. Team Collaboration Insights during Sprint

Durante el Sprint se actualizaron los servicios de revisión, decisiones de cumplimiento, acciones correctivas e historial del caso, junto con sus estructuras de persistencia y pruebas automatizadas. En la aplicación móvil se incorporaron la continuidad offline, la cola local y la sincronización del avance, las evidencias y el envío final. Estos cambios se acompañaron de ajustes en los contratos documentados de la API y en el informe; los siguientes gráficos muestran la actividad registrada en los repositorios de backend y Kotlin.

<img src="resources/13-chapter-04/44-contribudores-repo-api.png" alt="Gráfico de contribuciones registradas en el repositorio del backend" />

*Figura 4.39. Actividad de contribuciones registrada en el repositorio del backend.*

<img src="resources/13-chapter-04/45-contribudores-repo-kotlin.png" alt="Gráfico de contribuciones registradas en el repositorio de la aplicación Kotlin" />

*Figura 4.40. Actividad de contribuciones registrada en el repositorio de la aplicación Kotlin.*

<a id="423-sprint-3"></a>

### 4.2.3. Sprint 3 — Entrega integrada y seguimiento del operario

#### 4.2.3.1. Sprint Planning 3

El incremento integra el registro offline del operario con el seguimiento posterior al envío. Se revisaron la continuidad de la ejecución, la consulta de avisos y correctivas, y el acceso del supervisor a la evidencia. El corte de integración es el 3 de diciembre de 2026. El repositorio permite reconstruir cambios y validaciones. Las horas de planificación, la capacidad del equipo y la velocidad histórica quedan pendientes de respaldo documental.

#### 4.2.3.2. Aspect Leaders and Collaborators

La tabla registra responsabilidades observables en las ramas y PR. La asignación formal de roles del Sprint requiere la matriz LACX acordada por el equipo.

| Aspecto | Responsabilidades verificables | Colaboración visible |
|---|---|---|
| Continuidad del operario | Ángel integró la cola local, fotos, impedimentos y envío. | Zayd verificó el recorrido con la rama de API y PostgreSQL local. |
| API, avisos y despliegue | Jean integró el buzón de avisos, corrigió los flujos de PostgreSQL y configuró el Blueprint de Render. | Ángel incorporó la consulta paginada de correctivas. Mathias implementó la bandeja, la atención y la captura de evidencia en Kotlin. |
| Supervisión | Augusto incorporó las tarjetas operativas de Flutter, con vencimiento de Lima y acceso a la evidencia enviada. | Se contrastaron Actividades y Casos con el contrato operativo y sus pruebas. Carlos documentó el flujo de impedimentos con datos de muestra en una rama anterior. |
| Documentación y entrega | Ángel documentó el Sprint 2 y actualizó la portada. | Zayd consolidó evidencias, revisión de PR y versionado de la línea base de entrega. |

#### 4.2.3.3. Sprint Backlog 3

| Referencia | Tarea de ingeniería | Criterio de revisión | Evidencia |
|---|---|---|---|
| US-08 / TS-02 | Conservar y sincronizar el avance iniciado sin red | Cerrar y reabrir con la cola intacta. Restaurar la red y confirmar un solo envío con sus datos. | [API #30](https://github.com/OperviaStartup/serviceComplianceAPI/pull/30), [Kotlin #5](https://github.com/OperviaStartup/service-compliance-kotlin/pull/5) |
| BE-US-23 | Consultar avisos del operario y registrar su lectura | La bandeja lista únicamente registros del destinatario y conserva su estado. | [API #29](https://github.com/OperviaStartup/serviceComplianceAPI/pull/29), [Kotlin #6](https://github.com/OperviaStartup/service-compliance-kotlin/pull/6) |
| BE-US-21 | Consultar y atender acciones correctivas asignadas | Consultar correctivas aunque todavía carezcan de aviso. Registrar la atención y asociar fotografías. | [API #34](https://github.com/OperviaStartup/serviceComplianceAPI/pull/34), [Kotlin #6](https://github.com/OperviaStartup/service-compliance-kotlin/pull/6) |
| BE-US-09 / BE-US-10 | Abrir evidencia desde la tarjeta de supervisión | Mostrar sede, estado y vencimiento. Abrir revisión cuando el envío esté confirmado. | [Flutter #10](https://github.com/OperviaStartup/service-compliance-flutter/pull/10) |
| Despliegue | Configurar la infraestructura de la API | Blueprint versionado, migraciones de esquema y comprobación pública de salud y OpenAPI. | [API #32](https://github.com/OperviaStartup/serviceComplianceAPI/pull/32). La comprobación pública todavía depende del entorno alojado. |

#### 4.2.3.4. Development Evidence for Sprint Review

| Repositorio | Commit | Cambio |
|---|---|---|
| API | [`1847a6c`](https://github.com/OperviaStartup/serviceComplianceAPI/commit/1847a6c) | Sincronización de fotos de requisitos legacy y metadatos de evidencia. |
| API | [`bf08e77`](https://github.com/OperviaStartup/serviceComplianceAPI/commit/bf08e77) | Conversión de fechas de la bandeja para PostgreSQL. |
| API | [`885e1fd`](https://github.com/OperviaStartup/serviceComplianceAPI/commit/885e1fd) | Blueprint de Render para la API y PostgreSQL. |
| API | [`c109879`](https://github.com/OperviaStartup/serviceComplianceAPI/commit/c109879) | Listado autenticado y paginado de correctivas asignadas. |
| Kotlin | [`a32eced`](https://github.com/OperviaStartup/service-compliance-kotlin/commit/a32eced) | Persistencia local y sincronización del operario. |
| Kotlin | [`a92922c`](https://github.com/OperviaStartup/service-compliance-kotlin/commit/a92922c) | Bandeja de avisos y envío de atención correctiva con foto. |
| Kotlin | [`e09f297`](https://github.com/OperviaStartup/service-compliance-kotlin/commit/e09f297) | Documentación de la rama que integra seguimiento y atención correctiva. |
| Flutter | [`6333254`](https://github.com/OperviaStartup/service-compliance-flutter/commit/6333254) | Tarjeta de obligación compartida entre Actividades y Casos. |
| Project Report | [`ab29189`](https://github.com/OperviaStartup/service-compliance-project-report/commit/ab29189) | Portada final y documentación del incremento anterior. |

#### 4.2.3.5. Testing Suite Evidence for Sprint Review

- **API.** El PR #34 aprobó 22 checks publicados en GitHub, incluidos los flujos con PostgreSQL. Los tests de la nueva consulta cubren visibilidad, paginación y restricciones de alcance.
- **API, release v0.2.0.** El JAR aplicó 29 migraciones sobre PostgreSQL vacío y pasó 33 comprobaciones HTTP con cuentas sintéticas. La prueba cubrió autenticación, ejecución, historial, revisión y atención correctiva con evidencia. El [workflow de `main`](https://github.com/OperviaStartup/serviceComplianceAPI/actions/runs/47117728087) aprobó al reintentar el job que recibió HTTP 429 de Maven Central antes de iniciar sus tests.
- **Kotlin offline.** La revisión de `a32eced` compiló el APK y ejecutó 177 pruebas unitarias. El emulador se usó con la API `1847a6c` y PostgreSQL aislado para verificar conservación, recuperación y sincronización.
- **Kotlin, integración.** El commit `e09f297` pasó 216 pruebas unitarias y lint. Se compiló el APK de depuración y el APK de instrumentación. La prueba instrumentada del flujo completo de correctivas sigue pendiente.
- **Flutter.** `flutter analyze` terminó sin hallazgos y pasaron 31 pruebas locales en `6333254`. Los tests verifican la tarjeta, el estado pendiente de envío y el acceso a la revisión cuando corresponde.

#### 4.2.3.6. Execution Evidence for Sprint Review

La actividad de prueba se descargó en línea. En modo avión, el operario inició la ejecución, marcó un paso, tomó una foto, la vinculó a un impedimento y confirmó el envío. Tras detener y abrir la app, el dispositivo mostraba cinco operaciones pendientes. La consulta al backend todavía devolvía `404` para la ejecución.

<img src="resources/13-chapter-04/tb2-envio-pendiente.png" alt="Envío guardado en Android después de reabrir sin conexión" width="280" />

*Envío pendiente después de reabrir la aplicación sin red.*

Al restablecer la red, la primera consulta de comprobación encontró el envío en el servidor 33 segundos después. No se pulsó el botón de sincronización. Se comprobó un registro histórico, un paso completo, el impedimento vinculado y una foto idéntica por SHA-256. El historial mostró «Completada» para el trabajo operativo y «Pendiente de revisión» para su evaluación.

<img src="resources/13-chapter-04/tb2-historial-confirmado.png" alt="Historial Android con la ejecución sincronizada y pendiente de revisión" width="280" />

*Registro confirmado por el servidor en el historial del operario.*

El recorrido de supervisión se comprobó en Flutter v0.2.0 con la API v0.2.0 local. La cuenta sintética consultó una obligación enviada en Actividades y abrió la revisión de su ejecución. El detalle mostró la excepción y la decisión vigente. El visor abrió la imagen de prueba devuelta por el servidor.

<img src="resources/13-chapter-04/tb2-flutter-obligacion.png" alt="Flutter mostrando una obligación enviada y el acceso a revisión" width="255" />

*Obligación de prueba consultada desde el módulo de supervisión.*

<img src="resources/13-chapter-04/tb2-flutter-fotografia.png" alt="Flutter mostrando la fotografía de prueba abierta en la revisión" width="255" />

*Fotografía de prueba recuperada por Flutter desde la API local.*

#### 4.2.3.7. Services Documentation Evidence for Sprint Review

| Método y ruta | Propósito | Contrato |
|---|---|---|
| `GET /api/v1/obligations/{id}` | Descargar pasos y requisitos antes de perder la conexión. | Devuelve los requisitos fotográficos y los requisitos configurados. |
| `POST /api/v1/sync/batches` | Reconciliar operaciones del operario con sus fotografías. | Multipart con manifiesto de operaciones, UUID y resultado por elemento. |
| `GET /api/v1/executions` | Consultar el historial personal y su evaluación. | Filtra por cuenta y alcance. Devuelve el resultado operativo y la decisión por separado. |
| `GET /api/v1/corrective-actions` | Listar correctivas asignadas al operario. | Identidad y sede autenticadas, paginación por cursor. |
| `POST /api/v1/corrective-actions/{id}/attention-submissions` | Registrar la atención y sus fotografías. | Multipart, versión esperada e idempotencia. |
| `GET /api/v1/operational-obligations` | Listar obligaciones para supervisión. | Incluye `reviewReady` para habilitar revisión de ejecuciones enviadas. |

Los contratos pueden revisarse en el [código de la API](https://github.com/OperviaStartup/serviceComplianceAPI) y en su documentación OpenAPI local. El [OpenAPI del despliegue](https://service-compliance-api.onrender.com/api-docs) respondió HTTP 200 con 54 rutas. El documento público incluye autenticación y sincronización, pero carece del listado `GET /api/v1/corrective-actions` incorporado en el PR #34.

#### 4.2.3.8. Software Deployment Evidence for Sprint Review

La [landing](https://operviastartup.github.io/service-compliance-landingpage/) respondió HTTP 200. El [Blueprint de Render](https://github.com/OperviaStartup/serviceComplianceAPI/pull/32) define Docker, PostgreSQL y health check. El [control público de salud](https://service-compliance-api.onrender.com/health) respondió HTTP 200 con estado `UP`. La documentación se sirve en `/api-docs`. La ruta por defecto `/v3/api-docs` respondió HTTP 401. Al corte, la diferencia entre las 54 rutas públicas y las 55 del JAR local seguía impidiendo confirmar que la release v0.2.0 estuviera activa.

Los APK de [Kotlin](https://github.com/OperviaStartup/service-compliance-kotlin/releases/tag/v0.2.0) y [Flutter](https://github.com/OperviaStartup/service-compliance-flutter/releases/tag/v0.2.0) se distribuyen para pruebas mediante GitHub Releases. Ambos abrieron el inicio de sesión en una instalación limpia en Android. Las pruebas autenticadas usaron PostgreSQL y la API locales. La validación en iOS y las sesiones con usuarios quedan pendientes.

#### 4.2.3.9. Team Collaboration Insights during Sprint

Las aportaciones del corte se pueden contrastar en los PR y las ramas de [backend](https://github.com/OperviaStartup/serviceComplianceAPI/pulls?q=is%3Apr+is%3Amerged), [Kotlin](https://github.com/OperviaStartup/service-compliance-kotlin/pulls?q=is%3Apr+is%3Amerged), [Flutter](https://github.com/OperviaStartup/service-compliance-flutter/pulls?q=is%3Apr+is%3Amerged) y [Project Report](https://github.com/OperviaStartup/service-compliance-project-report/pulls?q=is%3Apr+is%3Amerged). El historial permite atribuir el código y las revisiones publicadas. Las actividades de Figma, sesiones y coordinación requieren sus propias evidencias cuando no están registradas en GitHub.

<a id="43-validation-interviews"></a>
## 4.3. Validation Interviews

Las entrevistas de validación complementan las entrevistas de descubrimiento documentadas en el Capítulo II y se orientan a la comprensión de los flujos y la información presentada por el producto.

<a id="431-diseno-de-entrevistas"></a>
### 4.3.1. Diseño de entrevistas

Las sesiones de validación se orientan a comprobar si el usuario comprende el contexto de una obligación, distingue ejecución de cumplimiento y puede seguir los flujos sin interpretar mensajes técnicos o estados ambiguos. La evaluación utiliza el Landing Page y los prototipos disponibles.

| Segmento | User Goal / tarea | Indicador observable | Preguntas posteriores |
|---|---|---|---|
| Operario | Identificar qué actividad debe realizar | Encuentra obligación, zona y horario sin ayuda | ¿Qué harías ahora?, ¿qué información falta? |
| Operario | Registrar ejecución o Exception | Distingue completado, parcial e impedido; comprende evidencias | ¿El sistema confirma registro o cumplimiento? |
| Operario | Atender una Corrective Action | Reconoce que registrar atención no significa cerrar | ¿Quién revisa tu atención? |
| Supervisor | Revisar Execution y Evidence | Localiza criterio, resultados y evidencia relevante | ¿Qué necesitas antes de decidir? |
| Supervisor | Evaluar y verificar | Distingue Exception, Non-compliance y cierre correctivo | ¿Qué hecho debe conservarse en el historial? |
| Supervisor | Consultar caso y reporte | Reconstruye secuencia, filtros y estado de evaluación | ¿Qué responderías ante una observación del cliente? |
| Visitante comprador | Comprender Landing Page | Identifica propósito, destinatarios y acceso al prototipo | ¿Qué ofrece el producto y cómo abrirías el prototipo desde esta página? |

La evaluación debe observar un happy path y al menos una alternativa significativa por meta, registrar cuándo el participante necesita ayuda y recoger hallazgos negativos además de comentarios favorables. No se atribuye comprensión exitosa únicamente porque el participante exprese interés en la idea.

<a id="432-registro-de-entrevistas"></a>
### 4.3.2. Registro de entrevistas

El registro de validación organiza las tareas de los participantes, las observaciones de uso y los hallazgos vinculados a cada recorrido evaluado. Al corte siguen pendientes de documentación los registros y videos de las sesiones de validación. Las entrevistas de descubrimiento permanecen en el Capítulo II y la prueba técnica del emulador en el Sprint 3.

<a id="433-evaluaciones-segun-heuristicas"></a>
### 4.3.3. Evaluaciones según heurísticas

La evaluación toma como objeto pantallas y recorridos específicos del prototipo. La tabla registra los problemas observables en los mockups y relaciona cada hallazgo con su evidencia y recomendación.

| Heurística / principio | Hallazgo sobre artefacto visual disponible | Impacto potencial | Recomendación de diseño |
|---|---|---|---|
| Consistencia y estándares | Los mockups recientes del operario muestran navegación propia, mientras la supervisión conserva un menú anterior de cinco destinos | Incoherencia entre flujo aprobado y navegación del supervisor | Aplicar `Resumen/Actividades/Casos/Reportes`; conservar `Inicio/Trabajo/Historial/Perfil` en operario |
| Visibilidad del estado | Etiquetas de ejecución y cumplimiento se mezclan en algunas vistas | El usuario puede interpretar «enviado» como «cumplido» | Diferenciar estados operativos, revisión y SyncState |
| Correspondencia con el mundo real | Parte de los wireframes menciona mantenimiento y telemetría | No se ajusta a limpieza tercerizada | Sustituir por obligación, ejecución, evidencia y caso |
| Prevención de errores | La creación de Corrective Action muestra un estado seleccionable | Posibilidad de declarar cierre sin verificación | Estado inicial controlado y cierre exclusivo del supervisor |
| Reconocimiento antes que memoria | El historial US-22 se concentra en correctivas | Operario no puede reconstruir trabajo habitual | Incluir ejecuciones previas y resultados de revisión |
| Integridad de información | Los mockups de reportes de supervisor mantienen totales y barras inconsistentes | Reporte difícil de interpretar | Usar mismo conjunto de datos para KPI, leyenda y gráfico |
| Correspondencia estado a realidad | La confirmación de Exception incluye «Turno protegido», y ciertos previews sugieren validación automática de nitidez o protocolo | Se prometen decisiones no definidas ni implementadas | Confirmar solo registro del impedimento; no asumir evaluación automática |
| Visibilidad del estado | Se dispone de variantes de envío online y registro local offline del operario | Riesgo de confundir «actividad completada» con dato sincronizado y conforme | Diferenciar guardado local, envío confirmado y Compliance Result |
| Diseño inclusivo | Las capturas disponibles no muestran escala de texto ni foco accesible | Dificultades de lectura o interacción | Evaluar en dispositivo el contraste, lector de pantalla y tamaño dinámico |

Estas observaciones proceden de una auditoría de diseño, no de puntuaciones atribuidas a personas entrevistadas. La evaluación heurística formal requiere registrar tarea, heurística, gravedad, recomendación, evaluador y evidencia; las puntuaciones solo deben consignarse cuando exista una revisión aplicada en el formato oficial.
