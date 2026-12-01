<div align="center">

<img width="84" alt="Universidad Peruana de Ciencias Aplicadas" src="assets/upc-logo.png" />

<p>Universidad Peruana de Ciencias Aplicadas</p>

<p>Carrera de Ingeniería de Software</p>

<br>

<p style="font-size: 14pt;"><strong>1ASI0729</strong></p>

<p style="font-size: 14pt;"><strong>Desarrollo de Aplicaciones Open Source</strong></p>

<p>NRC</p>

<p style="font-size: 14pt;"><strong>7750</strong></p>

<p style="font-size: 16pt;"><strong>Informe del Trabajo Final</strong></p>

<p>Docente</p>

<p style="font-size: 14pt;"><strong>Bautista Ubillús, Efraín Ricardo</strong></p>

<br>

<p>Equipo</p>

<p style="font-size: 14pt;"><strong>AndesHeavyTech</strong></p>

<p>Proyecto</p>

<p style="font-size: 14pt;"><strong>MaquiControl</strong></p>

<br>

<p><strong>Integrantes</strong></p>

<table>
  <tr><th align="left">Código</th><th align="left">Apellidos y nombres</th></tr>
  <tr><td align="left">u202410783</td><td align="left">Castillo Guevara, Mathias Alejandro</td></tr>
  <tr><td align="left">u202416147</td><td align="left">Cespedes Lezcano, Carlos Gabriel</td></tr>
  <tr><td align="left">u202417747</td><td align="left">Salazar Marquina, Kevin Junior</td></tr>
</table>

<br>

<p><strong>Período 202620</strong></p>

<br>

<p><strong>Noviembre 2026</strong></p>

</div>

<div style="page-break-after: always;"></div>

# MaquiControl

## Registro de Versiones del Informe

| Versión | Fecha | Autor(es) | Descripción de modificación                                                                                                                                                                                                            |
| :---: | :---: | :--- |:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0.1 | 08/09/2026 | Carlos Gabriel Cespedes Lezcano | Creación de la estructura inicial del informe y desarrollo del Capítulo I: Introducción, incluyendo Startup Profile, Solution Profile, Lean UX Process y segmentos objetivo.                                                           |
| 0.2 | 10/09/2026 | Carlos Gabriel Cespedes Lezcano y Nicolas Tantalean Granda | Desarrollo del análisis competitivo, estrategias frente a competidores, diseño y registro de entrevistas, así como el análisis preliminar de los segmentos objetivo.                                                                   |
| 0.3 | 11/09/2026 | Carlos Gabriel Cespedes Lezcano y Mathias Alejandro Castillo Guevara | Desarrollo de artefactos de Needfinding, incluyendo User Personas, User Task Matrix y User Journey Mapping, además de la incorporación de perfiles de integrantes.                                                                     |
| 0.4 | 14/09/2026 | Carlos Gabriel Cespedes Lezcano y Wilmer Sebastián Gutiérrez Lizarbe | Ampliación del análisis de entrevistas y desarrollo de User Personas, User Journey Mapping y Empathy Mapping para los segmentos objetivo.                                                                                              |
| 0.5 | 15/09/2026 | Carlos Gabriel Cespedes Lezcano, Nicolas Tantalean Granda y Mathias Alejandro Castillo Guevara | Corrección de información de entrevistas; incorporación de Big Picture Event Storming, Ubiquitous Language, User Stories, Product Backlog y nuevos artefactos de Needfinding.                                                          |
| 0.6 | 16/09/2026 | Angiela Stephany Fuentes Alvarez y Carlos Gabriel Cespedes Lezcano | Desarrollo de Student Outcome y del Capítulo IV: Product Design, incluyendo Style Guidelines, Information Architecture, Landing Page UI Design, Impact Mapping, Web Application UX/UI Design y arquitectura de software basada en DDD. |
| 0.7 | 17/09/2026 | Carlos Gabriel Cespedes Lezcano | Integración del registro de versiones, Project Report Collaboration Insights, Student Outcome y fotografías de los integrantes, conservando los avances existentes en la rama `develop`.                                               |
| 0.8 | 18/09/2026 | Mathias Alejandro Castillo Guevara y Carlos Gabriel Cespedes Lezcano | Desarrollo completo del punto 5.1. Software Configuration Management y actualización de referencias bibliográficas técnicas.                                                                                                                                              |
| 0.9 | 19/09/2026 | Carlos Gabriel Cespedes Lezcano | Corrección de inconsistencias del informe AV1: actualización de Student Outcome, consolidación estadística del análisis de entrevistas, corrección de Needfinding, alineación entre User Stories y Product Backlog, y mejora de la estructura y navegación del Capítulo IV. |
| 0.10 | 19/09/2026 | Carlos Gabriel Cespedes Lezcano | Desarrollo del punto 4.7 Software Object-Oriented Design y del punto 4.8 Database Design, incorporando diagramas de clases y de base de datos para los seis Bounded Contexts de MaquiControl. |
| 0.11 | 19/09/2026 | Carlos Gabriel Cespedes Lezcano | Desarrollo del punto 5.2.1 Sprint 1, incorporando Sprint Planning, matriz de líderes y colaboradores, Sprint Backlog, evidencias de desarrollo, ejecución y despliegue de la Landing Page, y análisis de colaboración del equipo. |
| 0.12 | 07/10/2026 | Nicolas Tantalean Granda, Mathias Alejandro Castillo Guevara y Wilmer Sebastián Gutiérrez Lizarbe | Estructura inicial del punto 5.2.2 Sprint 2, diagramas PlantUML de Event Storming y Design-Level, y actualización de las descripciones de componentes y diagramas de arquitectura. |
| 0.13 | 08/10/2026 | Carlos Gabriel Cespedes Lezcano | Actualización del Capítulo V para TB1: herramientas reales del entorno (Angular 22, Node.js 24, WebStorm, json-server), configuración de despliegue en GitHub Pages, Azure Static Web Apps y Azure App Service, desarrollo del punto 5.2.2 Sprint 2 con las evidencias de la aplicación web, la Fake API y la Landing Page v2.0.0, corrección de los diagramas de contenedores y componentes para reflejar el código implementado, actualización de Project Report Collaboration Insights y Student Outcome para TB1, y avance de Conclusiones, Bibliografía y Anexos. |
| 0.14 | 05/11/2026 | Carlos Gabriel Cespedes Lezcano | Corrección del Capítulo IV según la retroalimentación del TB1: unificación de los nombres de comandos entre Design-Level Event Storming, diagramas de clases, base de datos y Frontend Web Application; nuevo Catálogo de comandos y trazabilidad; incorporación de Reject Reservation y Reject Worked Hours; división de servicios en CommandService y QueryService; alineación de estados de Rental y Subscription. |
| 0.15 | 09/11/2026 | Carlos Gabriel Cespedes Lezcano | Corrección del Big Picture y del Design-Level Event Storming según la retroalimentación del profesor: diagramas en horizontal como línea de tiempo, actor debajo de cada comando, cadenas Command → Aggregate → Domain Event → Policy → Command y cierre de cada flujo en Command → Aggregate sin evento final; actualización del Catálogo de comandos. Diagramas de componentes por Bounded Context con capas y packages en lugar de clases, y diagramas de clases divididos en un diagrama general y uno por agregado. |
| 0.16 | 13/11/2026 | Carlos Gabriel Cespedes Lezcano | Avance AV2: desarrollo del punto 5.2.3 Sprint 3 con la RESTful API en Spring Boot, su documentación OpenAPI, el despliegue en Azure App Service con Azure Database for MySQL y la integración de la aplicación web; actualización del punto 5.1.4 con la configuración de despliegue de la API; incorporación de View Fleet Rentals a las queries de Rental Management; diseño de las entrevistas de validación (5.3); actualización de Project Report Collaboration Insights, Student Outcome, Conclusiones, Bibliografía y Anexos. |
| 0.17 | 13/11/2026 | Carlos Gabriel Cespedes Lezcano | Migración del despliegue de la RESTful API de Azure App Service (Publish: Code, Java 21) a despliegue por contenedor (Publish: Container, JDK 27): nuevo `Dockerfile` multi-stage, archivos `docker-compose` para desarrollo local y verificación previa a producción, Azure Container Registry `maquicontrolacr`, y reconfiguración del App Service existente para extraer la imagen; actualización de los puntos 5.1.1 y 5.1.4 con las herramientas y la configuración de despliegue reales. |
| 0.18 | 24/11/2026 | Carlos Gabriel Cespedes Lezcano | Corrección del informe según la retroalimentación del AV2: carátula con la relación de integrantes alineada, Problem Statement y Hypothesis Statements en español con la plantilla de Lean UX, Sprint Goals en español enfocados en el negocio, descomposición de cada User Story en engineering tasks de 4 a 8 horas, anexo de usuarios de prueba por segmento, JDK 27 en la RESTful API, tabla de hallazgos con heurística y severidad en las entrevistas de validación, corrección de niveles de títulos, tabla de contenidos, sección de Conclusiones y recomendaciones, y revisión de ortografía. |
| 0.19 | 26/11/2026 | Kevin Junior Salazar Marquina | Documentación del incremento de catálogo del Sprint 4: objetivo de negocio, tareas de US-020 y US-021, commits, pruebas, ejecución con ambos roles, capturas antes y después, integración mediante el PR #3 y aporte escrito al Student Outcome 3. |
| 0.20 | 26/11/2026 | Carlos Gabriel Cespedes Lezcano | Cierre de la entrega TB2: carátula con los tres integrantes del equipo desde el Sprint 4, incorporación de US-033 Consultar historial mecánico al punto 5.2.4 Sprint 4 con sus engineering tasks, commits, pruebas, resultados de ejecución, endpoint y despliegue; actualización del Sprint Planning, de la matriz de Aspect Leaders and Collaborators, del reporte de colaboración y del aporte al Student Outcome 3 del Sprint 4; y actualización de Conclusiones y recomendaciones. |
| 0.21 | 26/11/2026 | Carlos Gabriel Cespedes Lezcano | Unificación de la sección Student Outcome en un solo cuadro acumulativo: incorporación de las acciones de la entrega TB2 de Castillo Guevara, Cespedes Lezcano y Salazar Marquina en los criterios de comunicación oral y escrita, actualización de las celdas de Conclusiones con el avance TB2 y eliminación del cuadro separado del Sprint 4. |
| 0.22 | 26/11/2026 | Carlos Gabriel Cespedes Lezcano | Actualización del punto 5.4 Video About-the-Product con la versión final del video: descripción, cuadro representativo, duración, pauta de secuencias y enlaces de Microsoft Stream y YouTube; actualización del anexo de videos. |
| 0.23 | 27/11/2026 | Mathias Alejandro Castillo Guevara | Ampliación y precisión del incremento de historial mecánico (US-033) en el Reporte de colaboración - Sprint 4 y la sección 5.2.4 Sprint 4: detalle técnico de los 9 commits individuales (`d84f109`–`e6d58fe`) y el merge `2578ddd` en `develop` de `maquicontrol-webapp`, actualización del cronograma y la tabla del Sprint Backlog 4, recuento exacto de pruebas unitarias (23 pruebas en 4 archivos), consumo de `GET /api/v1/maintenances/history` y trazabilidad de integración. |
| 0.24 | 28/11/2026 | Carlos Gabriel Cespedes Lezcano | Actualización de la sección Video About-the-Team con la versión final del video: resumen, cuadro representativo, duración, pauta de secuencias y enlaces de Microsoft Stream y YouTube; actualización del anexo de videos. |
| 0.25 | 28/11/2026 | Carlos Gabriel Cespedes Lezcano | Incorporación de la captura del diálogo de historial mecánico (US-033) en el punto 5.2.4.5 Execution Evidence for Sprint Review. |
| 0.26 | 28/11/2026 | Carlos Gabriel Cespedes Lezcano | Registro en el punto 5.2.4.4 del enlace a los Términos del servicio, con protección de datos personales y compromiso ético, agregado al footer del Landing Page. |
| 0.27 | 28/11/2026 | Carlos Gabriel Cespedes Lezcano | Actualización de los gráficos de GitHub Insights (Contributors y Commits) de los repositorios del informe, la aplicación web, la Landing Page y la RESTful API después de la integración en `main` de la entrega TB2, con la descripción del aporte del Sprint 4 en cada repositorio. |
| 0.28 | 28/11/2026 | Carlos Gabriel Cespedes Lezcano | Revisión final para la versión v4.0.2: descripción de la startup alineada con los segmentos de Lima, perfiles de integrantes con el equipo actual, Student Outcome en tiempo pasado para las entregas ya expuestas, Lean UX Canvas actualizado, flujo de integración real en GitFlow, asistentes y cronograma del Sprint Planning 4 corregidos, versiones vigentes de los productos en los anexos y bibliografía ordenada y ampliada. |
| 0.29 | 01/12/2026 | Carlos Gabriel Cespedes Lezcano | Ajustes posteriores a la exposición: integrantes de la carátula alineados en una tabla de código y nombres, enlace al tablero de Trello en el punto 5.2.3.3 Sprint Backlog 3, Student Outcome de TB2 en tiempo pasado y redacción del Reporte de colaboración de AV1 en tiempo pasado. |

## Project Report Collaboration Insights

**Repositorio de la organización:** [upc-pre-202620-1asi0729-7750-heavytech](https://github.com/upc-pre-202620-1asi0729-7750-heavytech)  
**Repositorio del informe:** [maquicontrol-report - develop](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-report/tree/develop)

### Reporte de colaboración - Avance de la entrega AV1

Durante el desarrollo de la entrega AV1, el equipo utilizó un flujo de trabajo basado en GitFlow. Las actividades realizadas hasta esta etapa fueron distribuidas entre los integrantes y desarrolladas en ramas independientes de tipo `feature`, creadas desde `develop`.

Cada integrante registró sus aportes mediante commits relacionados con las secciones asignadas. Las ramas fueron publicadas y posteriormente integradas en `develop` mediante Git Flow Helper, conservando el historial de cambios y los merge commits correspondientes.

Estas evidencias reflejan la participación registrada al corte de la entrega AV1.

#### Evidencias de commits en `develop`

![Historial de commits de develop - Parte 1](assets/project-report-collaboration-av1-commits.png)

![Historial de commits de develop - Parte 2](assets/project-report-collaboration-av1-commits-2.png)

#### Resumen de contribuciones

con corte temporal en el commit `69f392a`, previo a esta actualización

| Integrante | Commits sin merges |
| :--- | :---: |
| Carlos Gabriel Cespedes Lezcano | 23 |
| Nicolas Tantalean Granda | 5 |
| Mathias Alejandro Castillo Guevara | 5 |
| Wilmer Sebastián Gutiérrez Lizarbe | 5 |
| Angiela Stephany Fuentes Alvarez | 2 |
| **Total** | **40** |

Estas evidencias reflejan la participación de todos los integrantes en la elaboración del informe y mantienen coherencia con las modificaciones documentadas en el Registro de Versiones del Informe.

### Reporte de colaboración - Entrega TB1

Para la entrega TB1 el equipo mantuvo el flujo GitFlow en el repositorio del informe. Cada integrante trabajó sus secciones en ramas `feature` creadas desde `develop` y las integró con Git Flow Helper. En este periodo se corrigieron los artefactos observados en AV1, se incorporaron los Bounded Contexts Category, Subscription y Billing, se elaboraron los diagramas PlantUML de Event Storming y Design-Level, se alinearon los diagramas de contenedores y componentes con el código implementado y se documentó el punto 5.2.2 Sprint 2.

#### Evidencias de commits en `develop`

![Historial de commits de develop - TB1 - Parte 1](assets/project-report-collaboration-tb1-commits.png)

![Historial de commits de develop - TB1 - Parte 2](assets/project-report-collaboration-tb1-commits2.png)

#### Resumen de contribuciones

con corte temporal en el commit `b9f368e`, previo a esta actualización

| Integrante | Commits en el periodo TB1 | Commits acumulados |
| :--- | :---: | :---: |
| Carlos Gabriel Cespedes Lezcano | 20 | 43 |
| Nicolas Tantalean Granda | 12 | 17 |
| Mathias Alejandro Castillo Guevara | 10 | 15 |
| Wilmer Sebastián Gutiérrez Lizarbe | 1 | 6 |
| Angiela Stephany Fuentes Alvarez | 0 | 2 |
| **Total** | **43** | **83** |

Los commits del periodo TB1 se cuentan desde el commit `69f392a`, corte de la entrega AV1, y no incluyen merge commits. Durante TB1, la participación de Angiela Stephany Fuentes Alvarez se concentró en el repositorio de la Landing Page, donde implementó cambios integrados en la versión v2.0.0, tal como se detalla en el punto 5.2.2.8.

### Reporte de colaboración - Avance de la entrega AV2

Para el avance AV2 el equipo trabajó la RESTful API en el nuevo repositorio `maquicontrol-platform`, repartiendo los Bounded Contexts entre los integrantes, y mantuvo GitFlow en el informe para corregir el Capítulo IV según la retroalimentación del TB1 y documentar el Sprint 3. El detalle por repositorio se presenta en el punto 5.2.3.8.

#### Evidencias de commits en `develop`

![Historial de commits de develop - AV2](assets/project-report-collaboration-av2-commits.png)

#### Resumen de contribuciones

| Integrante | Commits en el Informe (AV2) | Commits en el Backend | Commits en el Frontend (AV2) |
|---|---:|---:|---:|
| Carlos Gabriel Cespedes Lezcano | 22 | 48 | 2 |
| Mathias Alejandro Castillo Guevara | 0 | 17 | 0 |
| Nicolas Tantalean Granda | 0 | 13 | 0 |
| Wilmer Sebastián Gutiérrez Lizarbe | 0 | 6 | 0 |
| Angiela Stephany Fuentes Alvarez | 0 | 0 | 2 |

Los commits del periodo AV2 se cuentan desde el commit `dc3a8ea`, corte de la entrega TB1, y no incluyen merge commits.

### Reporte de colaboración - Sprint 4

Kevin Junior Salazar Marquina se incorporó al desarrollo del incremento de catálogo del Sprint 4. Implementó los filtros de US-020 y US-021 y sus traducciones, agregó 11 pruebas del componente y verificó el comportamiento con las cuentas de propietario y contratista conectadas al backend publicado. Los cambios se registraron en dos commits de `maquicontrol-webapp` y se integraron en `develop` mediante el [PR #3](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/pull/3).

Mathias Alejandro Castillo Guevara desarrolló la consulta del historial mecánico de US-033 en la aplicación web. Implementó `getHistory` en `MaintenanceApiEndpoint` y `getMaintenanceHistory` en `MaintenanceManagementApi`, las señales y acciones de historial (`history`, `historyMachineryId`, `historyLoading`, `historyError`, `loadMaintenanceHistory` y `clearMaintenanceHistory`) en `MaintenanceManagementStore`, los manejadores, botón por tarjeta y diálogo modal en `MachineryList` con sus estilos, las traducciones en `es-419.json` y `en.json`, y la prueba unitaria en `machinery-list.spec.ts`. Los cambios se registraron en 9 commits en la rama `feature/sprint-4-mechanical-history` de `maquicontrol-webapp` ([`d84f109`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/d84f109) hasta [`e6d58fe`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/e6d58fe)) y se integraron en `develop` mediante el merge [`2578ddd`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/2578ddd) ([comparación `bed98fa...2578ddd`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/compare/bed98fa...2578ddd)).

Carlos Gabriel Cespedes Lezcano aplicó las correcciones del informe indicadas en la retroalimentación del AV2, verificó el incremento del Sprint 4 contra la RESTful API publicada en Azure, alineó el repositorio de la API con su nuevo nombre `maquicontrol-platform` y el JDK 27 del despliegue por contenedor, documentó el punto 5.2.4 Sprint 4 y preparó la integración y el release de la entrega.

Desde el Sprint 4 el equipo de MaquiControl está conformado por tres integrantes: Mathias Alejandro Castillo Guevara, Carlos Gabriel Cespedes Lezcano y Kevin Junior Salazar Marquina. Los registros de las entregas AV1, TB1 y AV2 conservan las contribuciones de los integrantes que participaron en esos periodos.

La [sección 5.2.4](#524-sprint-4) relaciona las tareas con los commits, las comprobaciones y las capturas del incremento. Los registros de las entregas anteriores conservan las contribuciones realizadas por el equipo en cada periodo.

### Gráficos de GitHub Insights

Los siguientes gráficos se obtuvieron de la pestaña **Insights** de cada repositorio de la organización. La vista **Contributors** muestra los commits por integrante en la rama `main` durante el último mes (y en el trimestre de octubre en el caso de la Fake API), sin contar los merge commits. La vista **Commits** muestra la cantidad de commits por semana durante el último año.

#### Informe (`maquicontrol-report`)

El informe concentra la mayor participación del equipo. Los aportes se registran desde septiembre, durante AV1, y continúan en octubre con las correcciones y el desarrollo de TB1, en noviembre con la corrección del Capítulo IV y el Sprint 3 del avance AV2 y, en la última semana, con el Sprint 4, las correcciones del AV2 y el cierre de la entrega TB2, que es el periodo con más commits después de AV1. En el Sprint 4 aparecen los aportes de Mathias Castillo (historial mecánico) y de Kevin Salazar (AresSalamar), que se incorporó al equipo en este Sprint.

![Contributors del repositorio del informe](assets/insights-report-contributors.png)

![Commits por semana del repositorio del informe](assets/insights-report-commits.png)

#### Aplicación web (`maquicontrol-webapp`)

La aplicación web se desarrolló en el Sprint 2, entre fines de septiembre y la primera semana de octubre, hasta la publicación de la versión `v1.0.1`. En noviembre, durante el Sprint 3, se conectó con la RESTful API, y en la última semana del ciclo se integraron los incrementos del Sprint 4: los filtros por categoría y ubicación de Kevin Salazar (AresSalamar) y el historial mecánico de Mathias Castillo, publicados en la versión `v3.0.0`.

![Contributors del repositorio de la aplicación web](assets/insights-webapp-contributors.png)

![Commits por semana del repositorio de la aplicación web](assets/insights-webapp-commits.png)

#### Landing Page (`maquicontrol-website`)

La Landing Page se construyó en el Sprint 1 y se actualizó en el Sprint 2 con los enlaces hacia la aplicación web, en la versión `v2.0.0`. En el cierre del ciclo se incorporaron los videos About-the-Product y About-the-Team y el enlace a los Términos del servicio en el footer, publicados en las versiones `v4.0.0` y `v4.0.1`.

![Contributors del repositorio de la Landing Page](assets/insights-website-contributors.png)

![Commits por semana del repositorio de la Landing Page](assets/insights-website-commits.png)

#### Fake API (`maquicontrol-platform-mock`)

El repositorio de la Fake API se creó en octubre para publicar en Azure App Service los servicios simulados que consume la aplicación web.

![Contributors del repositorio de la Fake API](assets/insights-platform-contributors.png)

![Commits por semana del repositorio de la Fake API](assets/insights-platform-commits.png)

#### RESTful API (`maquicontrol-platform`)

El repositorio de la RESTful API se creó en noviembre, durante el Sprint 3. Es el repositorio con más integrantes participando en el código, porque cada uno desarrolló uno o más Bounded Contexts. Después del Sprint 3 el repositorio solo recibió la migración del despliegue a contenedor y el cambio de nombre a `maquicontrol-platform`, ya que el Sprint 4 se resolvió en la aplicación web sin modificar la API.

![Contributors del repositorio de la RESTful API](assets/insights-backend-contributors.png)

![Commits por semana del repositorio de la RESTful API](assets/insights-backend-commits.png)

## Contenido

- [Student Outcome](#student-outcome)

**[Capítulo I: Introducción](#capítulo-i-introducción)**

- [1.1. Startup Profile](#11-startup-profile)
  - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
  - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
- [1.2. Solution Profile](#12-solution-profile)
  - [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
    - [1.2.1.1. What](#1211-what)
    - [1.2.1.2. Who](#1212-who)
    - [1.2.1.3. Where](#1213-where)
    - [1.2.1.4. When](#1214-when)
    - [1.2.1.5. Why](#1215-why)
    - [1.2.1.6. How](#1216-how)
    - [1.2.1.7. How Much](#1217-how-much)
  - [1.2.2. Lean UX Process](#122-lean-ux-process)
    - [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
    - [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
    - [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
    - [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
- [1.3. Segmentos objetivo](#13-segmentos-objetivo)

**[Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)**

- [2.1. Competidores](#21-competidores)
  - [2.1.1. Análisis competitivo](#211-análisis-competitivo)
  - [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
- [2.2. Entrevistas](#22-entrevistas)
  - [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
  - [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
  - [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
- [2.3. Needfinding](#23-needfinding)
  - [2.3.1. User Personas](#231-user-personas)
  - [2.3.2. User Task Matrix](#232-user-task-matrix)
  - [2.3.3. User Journey Mapping](#233-user-journey-mapping)
  - [2.3.4. Empathy Mapping](#234-empathy-mapping)
- [2.4. Big Picture Event Storming](#24-big-picture-event-storming)
- [2.5. Ubiquitous Language](#25-ubiquitous-language)

**[Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)**

- [3.1. User Stories](#31-user-stories)
- [3.2. Impact Mapping](#32-impact-mapping)
- [3.3. Product Backlog](#33-product-backlog)

**[Capítulo IV: Product Design](#capítulo-iv-product-design)**

- [4.1. Style Guidelines](#41-style-guidelines)
  - [4.1.1. General Style Guidelines](#411-general-style-guidelines)
  - [4.1.2. Web Style Guidelines](#412-web-style-guidelines)
- [4.2. Information Architecture](#42-information-architecture)
  - [4.2.1. Organization Systems](#421-organization-systems)
  - [4.2.2. Labeling Systems](#422-labeling-systems)
  - [4.2.3. SEO Tags and Meta Tags](#423-seo-tags-and-meta-tags)
  - [4.2.4. Searching Systems](#424-searching-systems)
  - [4.2.5. Navigation Systems](#425-navigation-systems)
- [4.3. Landing Page UI Design](#43-landing-page-ui-design)
  - [4.3.1. Landing Page Wireframes](#431-landing-page-wireframes)
  - [4.3.2. Landing Page Mock-ups](#432-landing-page-mock-ups)
- [4.4. Web Applications UX/UI Design](#44-web-applications-uxui-design)
  - [4.4.1. Web Applications Wireframes](#441-web-applications-wireframes)
  - [4.4.2. Web Applications Wireflow Diagrams](#442-web-applications-wireflow-diagrams)
  - [4.4.3. Web Applications Mock-ups](#443-web-applications-mock-ups)
  - [4.4.4. Web Applications User Flow Diagrams](#444-web-applications-user-flow-diagrams)
- [4.5. Web Applications Prototyping](#45-web-applications-prototyping)
- [4.6. Domain-Driven Software Architecture](#46-domain-driven-software-architecture)
  - [4.6.1. Design-Level Event Storming](#461-design-level-event-storming)
  - [4.6.2. Software Architecture Context Diagram](#462-software-architecture-context-diagram)
  - [4.6.3. Software Architecture Container Diagram](#463-software-architecture-container-diagram)
  - [4.6.4. Software Architecture Components Diagrams](#464-software-architecture-components-diagrams)
- [4.7. Software Object-Oriented Design](#47-software-object-oriented-design)
  - [4.7.1. Class Diagrams](#471-class-diagrams)
- [4.8. Database Design](#48-database-design)
  - [4.8.1. Database Diagrams](#481-database-diagrams)

**[Capítulo V: Product Implementation, Validation & Deployment](#capítulo-v-product-implementation-validation--deployment)**

- [5.1. Software Configuration Management](#51-software-configuration-management)
  - [5.1.1. Software Development Environment Configuration](#511-software-development-environment-configuration)
  - [5.1.2. Source Code Management](#512-source-code-management)
  - [5.1.3. Source Code Style Guide & Conventions](#513-source-code-style-guide--conventions)
  - [5.1.4. Software Deployment Configuration](#514-software-deployment-configuration)
- [5.2. Landing Page, Services & Applications Implementation](#52-landing-page-services--applications-implementation)
  - [5.2.1. Sprint 1](#521-sprint-1)
    - [5.2.1.1. Sprint Planning 1](#5211-sprint-planning-1)
    - [5.2.1.2. Aspect Leaders and Collaborators](#5212-aspect-leaders-and-collaborators)
    - [5.2.1.3. Sprint Backlog 1](#5213-sprint-backlog-1)
    - [5.2.1.4. Development Evidence for Sprint Review](#5214-development-evidence-for-sprint-review)
    - [5.2.1.5. Execution Evidence for Sprint Review](#5215-execution-evidence-for-sprint-review)
    - [5.2.1.6. Services Documentation Evidence for Sprint Review](#5216-services-documentation-evidence-for-sprint-review)
    - [5.2.1.7. Software Deployment Evidence for Sprint Review](#5217-software-deployment-evidence-for-sprint-review)
    - [5.2.1.8. Team Collaboration Insights during Sprint](#5218-team-collaboration-insights-during-sprint)
  - [5.2.2. Sprint 2](#522-sprint-2)
    - [5.2.2.1. Sprint Planning 2](#5221-sprint-planning-2)
    - [5.2.2.2. Aspect Leaders and Collaborators](#5222-aspect-leaders-and-collaborators)
    - [5.2.2.3. Sprint Backlog 2](#5223-sprint-backlog-2)
    - [5.2.2.4. Development Evidence for Sprint Review](#5224-development-evidence-for-sprint-review)
    - [5.2.2.5. Execution Evidence for Sprint Review](#5225-execution-evidence-for-sprint-review)
    - [5.2.2.6. Services Documentation Evidence for Sprint Review](#5226-services-documentation-evidence-for-sprint-review)
    - [5.2.2.7. Software Deployment Evidence for Sprint Review](#5227-software-deployment-evidence-for-sprint-review)
    - [5.2.2.8. Team Collaboration Insights during Sprint](#5228-team-collaboration-insights-during-sprint)
  - [5.2.3. Sprint 3](#523-sprint-3)
    - [5.2.3.1. Sprint Planning 3](#5231-sprint-planning-3)
    - [5.2.3.2. Aspect Leaders and Collaborators](#5232-aspect-leaders-and-collaborators)
    - [5.2.3.3. Sprint Backlog 3](#5233-sprint-backlog-3)
    - [5.2.3.4. Development Evidence for Sprint Review](#5234-development-evidence-for-sprint-review)
    - [5.2.3.5. Execution Evidence for Sprint Review](#5235-execution-evidence-for-sprint-review)
    - [5.2.3.6. Services Documentation Evidence for Sprint Review](#5236-services-documentation-evidence-for-sprint-review)
    - [5.2.3.7. Software Deployment Evidence for Sprint Review](#5237-software-deployment-evidence-for-sprint-review)
    - [5.2.3.8. Team Collaboration Insights during Sprint](#5238-team-collaboration-insights-during-sprint)
  - [5.2.4. Sprint 4](#524-sprint-4)
    - [5.2.4.1. Sprint Planning 4](#5241-sprint-planning-4)
    - [5.2.4.2. Aspect Leaders and Collaborators](#5242-aspect-leaders-and-collaborators)
    - [5.2.4.3. Sprint Backlog 4](#5243-sprint-backlog-4)
    - [5.2.4.4. Development Evidence for Sprint Review](#5244-development-evidence-for-sprint-review)
    - [5.2.4.5. Execution Evidence for Sprint Review](#5245-execution-evidence-for-sprint-review)
    - [5.2.4.6. Services Documentation Evidence for Sprint Review](#5246-services-documentation-evidence-for-sprint-review)
    - [5.2.4.7. Software Deployment Evidence for Sprint Review](#5247-software-deployment-evidence-for-sprint-review)
    - [5.2.4.8. Team Collaboration Insights during Sprint](#5248-team-collaboration-insights-during-sprint)
- [5.3. Validation Interviews](#53-validation-interviews)
  - [5.3.1. Diseño de Entrevistas](#531-diseño-de-entrevistas)
  - [5.3.2. Registro de Entrevistas](#532-registro-de-entrevistas)
  - [5.3.3. Evaluaciones según heurísticas](#533-evaluaciones-según-heurísticas)
- [5.4. Video About-the-Product](#54-video-about-the-product)

**[Conclusiones](#conclusiones)**

- [Conclusiones y recomendaciones](#conclusiones-y-recomendaciones)
- [Video About-the-Team](#video-about-the-team)

**[Bibliografía](#bibliografía)**


**[Anexos](#anexos)**

- [Anexo: Repositorios y productos desplegados](#anexo-repositorios-y-productos-desplegados)
- [Anexo: Usuarios de prueba](#anexo-usuarios-de-prueba)
- [Anexo: Videos del Producto y del Equipo](#anexo-videos-del-producto-y-del-equipo)

<div style="page-break-after: always;"></div>

## Student Outcome

El curso contribuye al cumplimiento del **ABET - EAC - Student Outcome 3: Capacidad de comunicarse efectivamente con un rango de audiencias**.

El siguiente cuadro presenta las acciones verificables realizadas por los integrantes durante las entregas AV1, TB1, el avance AV2 y la entrega TB2, y su relación con las dimensiones de comunicación oral y escrita del Student Outcome 3.

| **Criterio específico** | **Acciones realizadas** | **Conclusiones** |
| :--- | :--- | :--- |
| **Comunica oralmente con efectividad a diferentes rangos de audiencia.** | **Fuentes Alvarez, Angiela Stephany**<br>**AV1:** Realizó la entrevista a Piero Reaño, representante del segmento de contratistas independientes y responsables de obra. Adaptó las preguntas al contexto del entrevistado para recopilar información sobre disponibilidad, costos, mantenimiento y gestión de maquinaria. El registro, resumen, captura y evidencia audiovisual de la entrevista fueron incorporados en la sección 2.2.2.<br>**TB1:** Expuso en el Stage Review la Landing Page v2.0.0 y su integración con la aplicación web desplegada.<br>**AV2:** Expuso en el Sprint Review las validaciones de periodo y estado de reservas que incorporó en la aplicación web.<br><br>**Tantalean Granda, Nicolas**<br>**AV1:** Sustentó los resultados del análisis competitivo, la investigación de usuarios y la especificación de requisitos durante la exposición de AV1.<br>**TB1:** Expuso en el Stage Review la planificación del Sprint 2, el Sprint Backlog y las User Stories atendidas.<br>**AV2:** Expuso en el Sprint Review el registro, el inicio de sesión con JWT y la seguridad por roles de la RESTful API.<br><br>**Gutiérrez Lizarbe, Wilmer Sebastián**<br>**AV1:** Realizó la entrevista a Harold Angello, representante del segmento de contratistas y responsables de obra. Adaptó las preguntas al contexto del entrevistado para recopilar información sobre sus necesidades, experiencias y problemas relacionados con el alquiler de maquinaria.<br>**TB1:** Expuso en el Stage Review el Event Storming y los diagramas Design-Level elaborados en PlantUML.<br>**AV2:** Expuso en el Sprint Review las reglas de negocio de Fleet, Rental, IAM y Profiles cubiertas con pruebas unitarias.<br><br>**Castillo Guevara, Mathias Alejandro**<br>**AV1:** Realizó la entrevista a Renzo Huamán, representante del segmento de contratistas independientes. La información obtenida fue empleada posteriormente en la elaboración de artefactos de Needfinding.<br>**TB1:** Expuso en el Stage Review la arquitectura de software y los diagramas C4 de contenedores y componentes.<br>**AV2:** Expuso en el Sprint Review los endpoints de Operations, Subscription y Billing y sus eventos de integración.<br>**TB2:** Expuso en el Sprint Review la consulta del historial mecánico incorporada al catálogo. Presentó su testimonio ante cámara en el Video About-the-Team, describiendo las actividades realizadas y las competencias desarrolladas durante los cuatro Sprints.<br><br>**Cespedes Lezcano, Carlos Gabriel**<br>**AV1:** Realizó las entrevistas a José Ramírez, Carlos Stephano Mendoza y Andrea López, representantes relacionados con la administración y el alquiler de maquinaria. Recopiló información sobre disponibilidad, tarifas, mantenimiento, coordinación y control operativo.<br>**TB1:** Presentó la demostración en vivo de la aplicación web desplegada en Azure Static Web Apps, la Fake API en Azure App Service y el flujo de suscripción con Mercado Pago en modo sandbox. <br>**AV2:** Presentó la demostración en vivo de la aplicación web conectada a la RESTful API desplegada en Azure App Service, su documentación en Swagger UI y la base de datos en Azure Database for MySQL.<br>**TB2:** Presentó la demostración en vivo del producto final desplegado. Narró en voz en off la presentación y la retrospectiva del equipo en el Video About-the-Team y presentó su testimonio ante cámara.<br><br>**Salazar Marquina, Kevin Junior**<br>**TB2:** Se incorporó al equipo en el Sprint 4. Expuso en el Sprint Review la búsqueda por categoría y ubicación del catálogo. Presentó su testimonio ante cámara en el Video About-the-Team, explicando cómo se integró a un proyecto en curso.|**Avance AV1:** Las entrevistas permitieron establecer comunicación directa con representantes de ambos segmentos objetivo y adaptar las preguntas al contexto de cada participante. Carlos, Mathias, Wilmer y Angiela realizaron entrevistas y documentaron sus resultados en el informe. Nicolas aportó su evidencia de comunicación oral en la exposición de AV1, sustentando el análisis competitivo, la investigación de usuarios y la especificación de requisitos.<br><br>**Avance TB1:** En el Stage Review cada integrante expuso las secciones y productos que lideró en el Sprint 2. La demostración en vivo de la aplicación web y la Landing Page permitió explicar las funcionalidades a una audiencia técnica y no técnica.<br><br>**Avance AV2:** Cada integrante expuso en el Sprint Review el Bounded Context o producto que lideró en el Sprint 3, apoyándose en la aplicación desplegada y en Swagger UI para explicar el funcionamiento a una audiencia técnica y no técnica.<br><br>**Entrega TB2:** El equipo, reducido a tres integrantes desde el Sprint 4, presenta el producto final en el Sprint Review y registra en el Video About-the-Team el testimonio ante cámara de cada participante, describiendo sus actividades, el logro del outcome y las competencias desarrolladas. La narración en voz en off de la retrospectiva permite comunicar el proceso completo a una audiencia que no siguió el proyecto. |
| **Comunica por escrito con efectividad a diferentes rangos de audiencia.** | **Fuentes Alvarez, Angiela Stephany**<br>**AV1:** Documentó Student Outcome y desarrolló contenido del Capítulo IV: Product Design, incluyendo Style Guidelines, Information Architecture y Landing Page UI Design.<br>**TB1:** Desarrolló cambios de la Landing Page integrados en la versión v2.0.0, incluyendo los enlaces hacia la aplicación web desplegada.<br>**AV2:** Implementó en la aplicación web la validación de las fechas del periodo de alquiler y de las transiciones de estado de las reservas.<br><br>**Tantalean Granda, Nicolas**<br>**AV1:** Documentó el análisis competitivo, el diseño de entrevistas, User Stories y Product Backlog, organizando los requisitos identificados para los segmentos objetivo.<br>**TB1:** Estructuró el punto 5.2.2 Sprint 2, incluyendo Sprint Planning, Aspect Leaders and Collaborators y Sprint Backlog.<br>**AV2:** Desarrolló el Bounded Context Identity & Access Management de la RESTful API: agregado de cuenta de usuario, registro con hash de contraseñas, inicio de sesión con JWT y comandos de roles.<br><br>**Gutiérrez Lizarbe, Wilmer Sebastián**<br>**AV1:** Documentó los resultados de la entrevista a Harold Angello y desarrolló artefactos de Needfinding, incluyendo User Persona, User Journey Mapping y Empathy Mapping.<br>**TB1:** Elaboró los diagramas PlantUML de Big Picture Event Storming y Design-Level Event Storming.<br>**AV2:** Desarrolló la primera versión de Fleet, Rental, IAM y Profiles en la RESTful API y las pruebas unitarias de reglas de ubicación, periodo de alquiler, roles y contacto.<br><br>**Castillo Guevara, Mathias Alejandro**<br>**AV1:** Documentó la entrevista a Renzo Huamán y elaboró artefactos de Needfinding relacionados con User Personas, User Task Matrix, User Journey Mapping y Empathy Mapping.<br>**TB1:** Actualizó las descripciones de componentes y los diagramas de arquitectura de software del punto 4.6.<br>**AV2:** Desarrolló los Bounded Contexts Operations, Subscription y Billing de la RESTful API, con sus servicios CQRS, ACL hacia Mercado Pago y SUNAT, persistencia, controladores y pruebas de dominio.<br>**TB2:** Documentó el incremento del historial mecánico de US-033 explicando, para el usuario propietario de flota, qué información se muestra en el catálogo y, para el equipo, el consumo del endpoint `GET /api/v1/maintenances/history`, las señales del store y las pruebas del componente, registrando el alcance en los mensajes de commit según Conventional Commits.<br><br>**Cespedes Lezcano, Carlos Gabriel**<br>**AV1:** Participó en la estructuración y corrección del informe; documentó entrevistas, Needfinding, Big Picture Event Storming, Ubiquitous Language, Impact Mapping, Web Application UX/UI Design y la arquitectura de software basada en DDD.<br>**TB1:** Documentó los Bounded Contexts Category, Subscription y Billing, actualizó el Capítulo V con la configuración real de herramientas y despliegue, completó el punto 5.2.2 Sprint 2 con evidencias de la aplicación web y la Fake API, y alineó los diagramas C4 con el código implementado. <br>**AV2:** Desarrolló la base compartida y los contextos Profiles, Fleet, Rental y Maintenance de la RESTful API, la desplegó en Azure, conectó la aplicación web con ella y documentó el punto 5.2.3 Sprint 3 y la configuración de despliegue del punto 5.1.4.<br>**TB2:** Redactó el punto 5.2.4 Sprint 4 y aplicó las correcciones señaladas en la retroalimentación del AV2, reescribiendo los Sprint Goals y los Hypothesis Statements en lenguaje de negocio y detallando las engineering tasks, los commits y los endpoints para la audiencia técnica. Documentó además el anexo de usuarios de prueba para que el docente pueda verificar el producto desplegado.<br><br>**Salazar Marquina, Kevin Junior**<br>**TB2:** Describió el incremento de búsqueda por categoría y ubicación, sus criterios de revisión y su relación con las historias US-020 y US-021. Registró la implementación y las pruebas en commits separados, explicó el alcance en el PR #3 y documentó en la sección 5.2.4 la planificación, las tareas, las capturas y los resultados de ejecución.| **Avance AV1:** Los integrantes han documentado los resultados de investigación, requisitos, decisiones de diseño y arquitectura mediante contenido escrito y artefactos visuales. El uso de una estructura común, lenguaje técnico y control de versiones permite comunicar el avance del proyecto de forma organizada y trazable.<br><br>**Avance TB1:** El equipo documentó la implementación del Sprint 2, la configuración de despliegue y la arquitectura actualizada. Los diagramas y descripciones reflejan el código implementado, lo que facilita que docentes, usuarios y desarrolladores comprendan el estado real del producto.<br><br>**Avance AV2:** El equipo documentó la RESTful API con OpenAPI, su despliegue y el Sprint 3. Los mensajes de commit siguen Conventional Commits y los endpoints usan los mismos nombres del Catálogo de comandos, lo que permite seguir cada funcionalidad desde el informe hasta el código.<br><br>**Entrega TB2:** El equipo documentó el Sprint 4 y corrigió el informe según la retroalimentación del AV2, separando con claridad el lenguaje de negocio del lenguaje técnico: los Sprint Goals y las hipótesis se dirigen al lector no técnico, mientras que las engineering tasks, los commits, los endpoints y las pruebas permiten al docente y al equipo verificar cada incremento. El mismo criterio se aplicó al incorporar a un integrante nuevo en el Sprint 4, que pudo ubicarse en el proyecto leyendo la documentación existente. |

# Capítulo I: Introducción

## 1.1. Startup Profile
Esta sección presenta el perfil de AndesHeavyTech, la startup responsable del desarrollo de MaquiControl. Se describe su propósito, enfoque de negocio y propuesta de valor dentro del sector de alquiler y gestión de maquinaria pesada, así como los perfiles de los integrantes que participan en el desarrollo del proyecto.

### 1.1.1. Descripción de la Startup
AndesHeavyTech tiene como objetivo transformar digitalmente la gestión, contratación y supervisión del alquiler de maquinaria pesada en el sector construcción, empezando por las pequeñas empresas de alquiler y los contratistas de obras de Lima Metropolitana, abarcando actividades desde la reserva de equipos y programación de mantenimientos hasta la emisión automatizada de comprobantes de pago. A través de su plataforma principal, AndesHeavyTech permite a las empresas proveedoras y contratistas organizar de forma centralizada sus solicitudes de alquiler, asignar maquinaria y operadores de manera eficiente, y monitorear el estado operativo y financiero de sus flotas en tiempo real.

La solución busca resolver la falta de trazabilidad, la informalidad en la disponibilidad de equipos y los retrasos en los procesos administrativos en entornos donde las operaciones de obra deben adaptarse a cronogramas exigentes. Para ello, AndesHeavyTech integra funcionalidades de catálogo dinámico con disponibilidad en tiempo real, programación de mantenimientos preventivos y correctivos, alertas automáticas de estado de máquina y emisión instantánea de facturación electrónica integrada a los estándares tributarios de SUNAT.

Una de las principales fortalezas del sistema es su capacidad para adaptarse a la realidad operativa del sector industrial: contempla la sincronización de datos entre personal de campo y administradores, la gestión transparente de valorizaciones por horas trabajadas, y dashboards especializados que reflejan el rendimiento de la flota y el cumplimiento de contratos en tiempo real. Esta solución aporta un valor diferencial tanto para los gestores de flota que planifican como para los contratistas que requieren equipos garantizados en obra.

**Misión:** Optimizar la comercialización, gestión operativa y trazabilidad tributaria del alquiler de maquinaria pesada mediante una plataforma inteligente, eficiente y adaptable a las necesidades del sector construcción e infraestructura.

**Visión:** AndesHeavyTech aspira a convertirse en la plataforma tecnológica preferida por empresas de alquiler de maquinaria y contratistas en Latinoamérica, facilitando operaciones más eficientes, transparentes y formalizadas a través de la innovación digital aplicada al sector industrial.

### 1.1.2. Perfiles de integrantes del equipo

El equipo que cierra el proyecto en la entrega TB2 está conformado por tres integrantes:

| Foto | Apellido y Nombre |
| --- | --- |
| ![Foto Mathias](assets/Foto_MathiasCastillo.jpeg) | **Castillo Guevara, Mathias Alejandro**<br> **Código: U202410783** \| **Carrera: Ingeniería de Software**<br>*Resumen:* Estudiante de Ingeniería de Software con conocimientos en desarrollo web, incluyendo HTML, CSS y JavaScript, además de lenguajes de programación como C++ y Python. Aporta al equipo conocimientos relacionados con tecnologías y desarrollo web, participando en el trabajo colaborativo orientado al desarrollo de la solución. |
| ![Foto Carlos](assets/Foto_CarlosCespedes.jpeg) | **Cespedes Lezcano, Carlos Gabriel**<br> **Código: U202416147** \| **Carrera: Ingeniería de Software**<br>*Resumen:* Estudiante de Ingeniería de Software con conocimientos en desarrollo web, incluyendo HTML, CSS y JavaScript, así como en los lenguajes de programación C++ y Python. Cuenta con nociones básicas sobre el consumo de APIs y el manejo de bases de datos relacionales y no relacionales. |
| ![Foto Kevin](assets/Foto_KevinSalazar.jpeg) | **Salazar Marquina, Kevin Junior**<br> **Código: U202417747** \| **Carrera: Ingeniería de Software**<br>*Resumen:* Estudiante de Ingeniería de Software que se incorporó al equipo en el Sprint 4. Desarrolló en la aplicación web Angular la búsqueda del catálogo por categoría y ubicación, con sus traducciones y pruebas unitarias, y la documentó en el informe. Aporta al equipo su interés por el desarrollo frontend y su capacidad para integrarse rápidamente a un proyecto en curso a partir de su documentación.

Los siguientes integrantes participaron en el proyecto hasta el Sprint 3, y sus aportes se mantienen registrados en el Registro de versiones, el Student Outcome y los Sprints correspondientes:

| Foto | Apellido y Nombre |
| --- | --- |
| ![Foto Angiela](assets/Foto_AngielaFuentes.jpeg) | **Fuentes Alvarez, Angiela Stephany**<br> **Código: U202520331** \| **Carrera: Ingeniería de Software**<br>*Resumen:* Estudiante de Ingeniería de Software con interés en el análisis de requisitos, diseño de soluciones tecnológicas y experiencia de usuario. Cuenta con conocimientos en desarrollo de software y herramientas de colaboración para proyectos tecnológicos. Se caracteriza por ser una persona organizada, responsable y comprometida con el trabajo en equipo, con disposición para aprender nuevas tecnologías y adaptarse a diferentes herramientas y procesos de desarrollo. |
| ![Foto Sebastián](assets/Foto_SebastianGutierrez.jpeg) | **Gutiérrez Lizarbe, Wilmer Sebastián**<br> **Código: U202412044** \| **Carrera: Ingeniería de Software**<br>*Resumen:* Estudiante de Ingeniería de Software con conocimientos en desarrollo web (HTML5, CSS3, JavaScript/TypeScript, Angular), arquitectura backend (Java, Spring Boot) y gestión de bases de datos relacionales y no relacionales. Aporta al equipo capacidad analítica para el diseño de arquitecturas distribuidas, integración de APIs RESTful y lógica de negocio orientada a procesos industriales. |
| ![Foto Nicolas](assets/Foto_NicolasTantalean.jpeg) | **Tantalean Granda, Nicolas**<br> **Código: U202410728** \| **Carrera: Ingeniería de Software**<br>*Resumen:* Estudiante de Ingeniería de Software con conocimientos en desarrollo web, incluyendo HTML, CSS y JavaScript, así como en los lenguajes de programación C++ y Python. Aporta al equipo conocimientos relacionados con lenguajes de programación y desarrollo de soluciones de software. |

## 1.2. Solution Profile
Esta sección describe la problemática que MaquiControl busca resolver y la propuesta de solución planteada por AndesHeavyTech. Se analizan las principales dificultades relacionadas con el alquiler, control y disponibilidad de maquinaria pesada, y se aplica el proceso Lean UX para definir las necesidades, supuestos e hipótesis que orientan el desarrollo del producto.

### 1.2.1. Antecedentes y problemática
En esta sección se presentan los antecedentes del sector de alquiler y gestión de maquinaria pesada, así como las principales dificultades que enfrentan los actores involucrados en este proceso. Se analizan problemas relacionados con la disponibilidad de equipos, la coordinación de alquileres, el seguimiento de mantenimientos, la comunicación entre proveedores y clientes, y la falta de información centralizada. A partir de estas limitaciones se establece la problemática que MaquiControl busca abordar mediante una solución digital orientada a mejorar la organización, trazabilidad y eficiencia de las operaciones.

#### 1.2.1.1. What

**¿Cuál es el problema?**

El problema se define como la ausencia de un recurso tecnológico centralizado capaz de organizar, planificar y supervisar el proceso de gestión, alquiler y mantenimiento de maquinaria pesada, así como la emisión de comprobantes de pago. Actualmente, la falta de un sistema digital unificado provoca **descoordinación**, **errores en la disponibilidad de equipos**, **pérdidas de tiempo por paradas no programadas**, **retrasos en la facturación electrónica** y **aumento de costos operativos** tanto para los proveedores de maquinaria como para las empresas contratistas. Esto genera impactos negativos en la eficiencia, la productividad de las obras y la liquidez de las PYMEs del sector.

#### 1.2.1.2. Who

**¿Quiénes están involucrados en el problema?**

Este problema involucra principalmente a **proveedores y gestores de flota de maquinaria pesada**, encargados de administrar el inventario, programar mantenimientos y asignar equipos; a **contratistas y jefes de obra**, responsables de la ejecución de proyectos de construcción o minería que requieren alquileres garantizados; a **técnicos de mantenimiento**, quienes registran las revisiones operativas de los equipos; y al **personal administrativo y contable**, que exige información exacta para la liquidación de horas máquina y la emisión de facturas electrónicas conformes a SUNAT. La falta de integración entre estos actores genera cuellos de botella que afectan directamente la continuidad de los proyectos.

#### 1.2.1.3. Where

**¿Dónde surge el problema?**

El problema surge en **obras de construcción, proyectos mineros, frentes de infraestructura y canteras** en todo el país, donde la ejecución de tareas requiere maquinaria en óptimas condiciones operativas. También se presenta en las **oficinas de control y centros administrativos de los proveedores**, donde la falta de visibilidad en tiempo real sobre la ubicación, estado técnico y disponibilidad de la flota limita la capacidad de respuesta ante imprevistos o solicitudes urgentes.

#### 1.2.1.4. When

**¿Cuándo se presenta el problema?**

El problema inicia desde la **búsqueda y reserva inicial de maquinaria**, cuando los contratistas no cuentan con información actualizada sobre la disponibilidad de equipos. Se intensifica durante la **ejecución en obra**, cuando ocurren averías imprevistas debido al descontrol en el historial de mantenimientos preventivos, y persiste hasta la etapa de **cierre del servicio y facturación**, donde se generan discrepancias en la liquidación de horas trabajadas y demoras en la emisión de comprobantes de pago.

#### 1.2.1.5. Why

**¿Por qué surge el problema?**

El problema se origina principalmente por la alta informalidad del sector y la continua dependencia de procesos manuales, tales como el registro de mantenimientos en papel, la coordinación de alquileres mediante mensajería informal y el cálculo manual de tarifas de alquiler. La ausencia de una solución SaaS integrada dificulta la comunicación fluida entre el personal operativo de obra y el área administrativa.

#### 1.2.1.6. How

**¿Cómo se utilizará el producto?**

La plataforma operará bajo un modelo distribuido accesible desde entornos web y móviles. Los clientes o contratistas navegarán por un catálogo interactivo con filtros por categoría, ubicación y precio para realizar reservas de maquinaria. Los proveedores gestionarán sus flotas, recibirán alertas automáticas para programar mantenimientos preventivos y monitorearán el estado de los contratos. Al finalizar el periodo de alquiler, la plataforma calculará automáticamente el monto correspondiente y generará la facturación electrónica integrada en cumplimiento con las normativas locales.

#### 1.2.1.7. How Much

**¿Cuál es la magnitud del problema?**

En el sector de la construcción e infraestructura, las averías no detectadas a tiempo por falta de mantenimiento representan pérdidas operativas de hasta un 25% en el tiempo de ejecución de una obra. Asimismo, las demoras administrativas y la falta de digitalización en el cobro y facturación electrónica afectan directamente la liquidez de más del 40% de las pequeñas y medianas empresas proveedoras de equipos.

### 1.2.2. Lean UX Process
En esta sección se aplica el proceso Lean UX para analizar la problemática desde una perspectiva centrada en los usuarios y en la validación temprana de supuestos. Se identifican los principales problemas, necesidades y comportamientos de los segmentos objetivo, y a partir de ellos se formulan supuestos y declaraciones de hipótesis que permiten orientar el desarrollo de MaquiControl. El resultado de este proceso se sintetiza en un Lean UX Canvas, que sirve como base para definir qué aspectos de la propuesta deben ser investigados y validados durante el proyecto.

#### 1.2.2.1. Lean UX Problem Statements
El estado actual del **alquiler y la gestión de flotas de maquinaria pesada** se ha enfocado principalmente en **pequeñas empresas de alquiler y contratistas independientes que coordinan los alquileres por WhatsApp y llamadas, registran los mantenimientos en papel u hojas de cálculo, no conocen la disponibilidad real de los equipos y emiten sus comprobantes de forma manual y tardía**.

Lo que los productos y servicios existentes no logran resolver es **la falta de una plataforma única que reúna la consulta del catálogo de maquinaria con disponibilidad en tiempo real, la gestión de los contratos de alquiler, el control preventivo del mantenimiento y la emisión de comprobantes electrónicos conforme a la normativa tributaria peruana**.

Nuestro producto abordará esta brecha mediante **una plataforma web que integra el seguimiento de la disponibilidad de la maquinaria, el flujo de solicitudes de alquiler, la programación del mantenimiento de la flota y un módulo de facturación electrónica, conectados mediante una RESTful API**.

Nuestro enfoque inicial serán **los propietarios y administradores de pequeñas empresas de alquiler de maquinaria y los contratistas independientes responsables de pequeñas obras de construcción en Lima Metropolitana**.

Sabremos que tenemos éxito cuando veamos **un aumento del 30 % en las reservas concretadas a través de la plataforma, una reducción del 25 % en el tiempo de inactividad de la maquinaria gracias a las alertas de mantenimiento y una disminución del 50 % en el tiempo de emisión de comprobantes durante los primeros seis meses**.

#### 1.2.2.2. Lean UX Assumptions

**1. Business Assumptions:**
* Creemos que los proveedores de maquinaria pesada necesitan una plataforma digital centralizada para gestionar sus flotas y contratos, eliminando los registros manuales.
* Creemos que la monetización se alcanzará mediante cobro de suscripciones a proveedores de maquinaria y comisiones por transacción de alquiler realizada en la plataforma.
* Creemos que nuestros clientes iniciales serán empresas proveedoras de maquinaria de construcción y pequeñas empresas contratistas en Lima Metropolitana.
* Creemos que el valor diferenciador más importante es la integración inmediata del control de alquileres con la facturación electrónica automatizada.

**2. Business Outcome Assumptions:**
* Lograr la afiliación de al menos 15 empresas proveedoras de maquinaria pesada en los primeros 3 meses de lanzamiento.
* Reducir el tiempo promedio de contratación y emisión de facturas electrónicas de 3 días a menos de 15 minutos.
* Alcanzar una tasa de retención de clientes del 80% en el segundo trimestre de operación.

**3. User Assumptions:**
* **Clientes / Contratistas:** Necesitan alquilar maquinaria pesada garantizando disponibilidad inmediata, precios transparentes y equipos en buen estado técnico.
* **Proveedores de Maquinaria:** Buscan maximizar la tasa de ocupación de sus equipos, controlar los costos de mantenimiento y simplificar el cobro y la emisión de facturas electrónicas.
* **Técnicos de Mantenimiento:** Requieren registrar y recibir alertas de revisiones técnicas preventivas para evitar averías en obra.

**4. User Outcome and Benefit Assumptions:**
* Los contratistas podrán encontrar y alquilar maquinaria verificada en menos tiempo y sin intermediarios informales.
* Los proveedores reducirán los tiempos muertos de sus máquinas y tendrán visibilidad completa del estado financiero y operativo de su flota.
* Los contadores generarán facturas electrónicas sin errores de tipeo ni discrepancias con las horas máquina trabajadas.

**5. Feature Assumptions:**
* **Feature 1:** Catálogo interactivo de maquinaria pesada con filtros por tipo, ubicación, precio y disponibilidad en tiempo real.
* **Feature 2:** Módulo de gestión y reserva de contratos de alquiler con cálculo automático de tarifas por hora o día.
* **Feature 3:** Módulo de control de mantenimientos con programación de alertas preventivas y registro de historial técnico.
* **Feature 4:** Módulo de facturación electrónica integrado que genera comprobantes (facturas/boletas) en formato XML y PDF autorizados por SUNAT.
* **Feature 5:** Dashboard con métricas de rendimiento de flota, ingresos generados y próximos mantenimientos.

#### 1.2.2.3. Lean UX Hypothesis Statements

Se formula una declaración de hipótesis por cada Feature Assumption, siguiendo la plantilla de Lean UX: *Creemos que lograremos* [resultado de negocio], *si* [User Personas] *obtienen* [beneficio o resultado para el usuario] *con* [funcionalidad o solución]. Los User Personas corresponden a los segmentos objetivo: Luis Herrera (propietarios y administradores de pequeñas empresas de alquiler de maquinaria) y Renzo Huamán (contratistas independientes y responsables de pequeñas obras de construcción).

**Declaración de hipótesis 1 (Feature 1):**<br>
**Creemos que lograremos** un aumento del 30 % en las reservas de maquinaria concretadas a través de la plataforma,<br>
**si** los contratistas independientes como Renzo Huamán<br>
**obtienen** la posibilidad de encontrar y reservar en pocos minutos maquinaria disponible con tarifas transparentes,<br>
**con** un catálogo interactivo de maquinaria pesada con filtros por tipo, ubicación, precio y disponibilidad en tiempo real.

**Declaración de hipótesis 2 (Feature 2):**<br>
**Creemos que lograremos** una reducción del 40 % en el tiempo que toma cerrar una reserva,<br>
**si** los propietarios y administradores de empresas de alquiler como Luis Herrera<br>
**obtienen** contratos de alquiler registrados sin errores y con la tarifa calculada automáticamente,<br>
**con** un módulo de gestión y reserva de contratos de alquiler con cálculo automático de tarifas por hora o por día.

**Declaración de hipótesis 3 (Feature 3):**<br>
**Creemos que lograremos** una disminución del 25 % en las averías de maquinaria durante las obras,<br>
**si** los propietarios y administradores de empresas de alquiler como Luis Herrera<br>
**obtienen** avisos oportunos para realizar las revisiones preventivas de cada equipo,<br>
**con** un módulo de control de mantenimientos con alertas preventivas e historial técnico de cada maquinaria.

**Declaración de hipótesis 4 (Feature 4):**<br>
**Creemos que lograremos** una reducción del 50 % en los errores y en el tiempo de emisión de los comprobantes de pago,<br>
**si** los propietarios y administradores de empresas de alquiler como Luis Herrera<br>
**obtienen** comprobantes electrónicos emitidos de inmediato a partir de las horas trabajadas validadas en cada alquiler,<br>
**con** un módulo de facturación electrónica integrado que genera facturas y boletas autorizadas por SUNAT.

**Declaración de hipótesis 5 (Feature 5):**<br>
**Creemos que lograremos** una tasa de retención de clientes del 80 % en el segundo trimestre de operación,<br>
**si** los propietarios de empresas de alquiler como Luis Herrera<br>
**obtienen** una visión clara de la ocupación de su flota, de sus ingresos y de los próximos mantenimientos,<br>
**con** un dashboard con métricas de rendimiento de la flota, ingresos generados y mantenimientos programados.

#### 1.2.2.4. Lean UX Canvas
![Lean UX Canvas](./assets/lean-ux-canvas.png)
*El Lean UX Canvas se actualizó en la entrega TB2 para reflejar el problema de negocio, los segmentos de Lima Metropolitana, los resultados esperados y las cinco hipótesis del punto 1.2.2.3.*

## 1.3. Segmentos objetivo

Para el desarrollo y validación de MaquiControl se han definido dos segmentos objetivo relacionados directamente con la contratación y gestión de maquinaria pesada. La selección considera tanto su relación con la problemática identificada como la posibilidad de acceder a representantes reales durante las etapas de investigación y validación del producto.

#### Segmento 1: Propietarios y administradores de pequeñas empresas de alquiler de maquinaria

- **Descripción del segmento:** Personas responsables de pequeñas empresas o negocios dedicados al alquiler de maquinaria y equipos para construcción. Administran la disponibilidad de sus equipos, coordinan reservas con clientes, realizan seguimiento de mantenimientos y controlan pagos y contratos.

- **Edad:** Aproximadamente entre 25 y 55 años.
- **Ubicación geográfica:** Principalmente Lima Metropolitana y otras ciudades con actividad de construcción.
- **Rol:** Propietarios, administradores, encargados de operaciones o responsables de alquiler.
- **Uso de tecnología:** Utilizan smartphones, WhatsApp, llamadas telefónicas, hojas de cálculo y otras herramientas básicas para coordinar alquileres y registrar información.
- **Necesidades principales:** Controlar la disponibilidad de la maquinaria, evitar cruces de reservas, registrar mantenimientos y centralizar la información de clientes y alquileres.

#### Segmento 2: Contratistas independientes y responsables de pequeñas obras de construcción

- **Descripción del segmento:** Personas que realizan o supervisan proyectos de construcción y que necesitan alquilar maquinaria o equipos durante determinadas etapas de una obra. Este grupo puede incluir contratistas independientes, maestros de obra, supervisores y pequeños empresarios del sector construcción.

- **Edad:** Aproximadamente entre 25 y 55 años.
- **Ubicación geográfica:** Lima Metropolitana y zonas urbanas con alta actividad de construcción.
- **Rol:** Contratistas independientes, maestros de obra, supervisores o responsables de pequeñas empresas constructoras.
- **Uso de tecnología:** Utilizan principalmente smartphones, WhatsApp, redes sociales y búsquedas en Internet para contactar proveedores y coordinar servicios.
- **Necesidades principales:** Encontrar maquinaria disponible rápidamente, conocer precios y características, coordinar fechas de alquiler y contar con información clara sobre el estado de su solicitud.
# Capítulo II: Requirements Elicitation & Analysis

## 2.1. Competidores
En esta sección se identifican y describen los principales competidores de MaquiControl, considerando soluciones digitales que ofrecen funcionalidades relacionadas con la gestión, alquiler y control de maquinaria. El análisis permite conocer sus principales características, fortalezas y debilidades, con el fin de identificar oportunidades de diferenciación para nuestra propuesta de valor.

### 2.1.1. Análisis competitivo

#### Competitive Analysis Landscape

**¿Por qué llevar a cabo este análisis?**  
*¿De qué manera MaquiControl puede diferenciarse de las soluciones de alquiler de maquinaria pesada locales e internacionales mediante una plataforma SaaS integral que unifique la gestión operativa de flota, la programación preventiva de mantenimientos y la facturación electrónica instantánea compatible con SUNAT?*

| Sección | Criterio / Perfil | Su startup: **MaquiControl (AndesHeavyTech)** | Competidor 1: **RentaFacil / Portales Locales** | Competidor 2: **EquipmentShare** | Competidor 3: **Gestión Manual / Excel** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Perfil** | **Overview** | Plataforma SaaS integral para la gestión, reserva, mantenimiento preventivo y facturación electrónica de maquinaria pesada. | Portales web de directorio, anuncios clasificados y empresas tradicionales de alquiler local. | Plataforma internacional avanzada de telemetría, rastreo GPS y gestión de flota para construcción. | Control interno informal ejecutado en hojas de cálculo, cuadernos y mensajería instantánea. |
| **Perfil** | **Ventaja competitiva / ¿Qué valor ofrece a los clientes?** | Unificación en un solo flujo digital del alquiler, control técnico de mantenimiento y emisión automática de facturas SUNAT. Transparencia y eliminación de tiempos muertos. | Presencia local previa y red de contactos directos. Contacto rápido vía telefónica o WhatsApp para cotizaciones puntuales. | Telemetría IoT avanzada y alta escala internacional. Control preciso de activos mediante hardware especializado y sensores en tiempo real. | Cero costo directo de software e implementación inmediata. Flexibilidad absoluta en la anotación empírica de datos. |
| **Perfil de Marketing** | **Mercado objetivo** | PYMEs de alquiler de maquinaria y pequeños/medianos contratistas en Perú y Latinoamérica. | Empresas de construcción y contratistas independientes que buscan equipamiento urgente. | Grandes corporaciones de construcción, minería e infraestructura masiva en EE.UU./Global. | Maestros de obra, contratistas independientes y microproveedores informales. |
| **Perfil de Marketing** | **Estrategias de marketing** | Inbound marketing B2B, alianzas con gremios de construcción (CAPECO) y prueba gratuita SaaS. | Anuncios pagados en redes sociales, clasificados impresos/web y prospección telefónica. | Marketing corporativo B2B, eventos de la industria pesada y fuerza de ventas directa. | Recomendación boca a boca (*Word of Mouth*) y redes de contactos personales. |
| **Perfil de Producto** | **Productos & Servicios** | Catálogo interactivo, motor de reservas, alertas de mantenimiento y facturación XML/PDF. | Listado estático de equipos, formulario de contacto y cotización bajo solicitud. | Rastreo GPS, diagnóstico de motores, control de activos y portal de alquiler corporativo. | Planillas de Excel editables, cuadernos de campo y comprobantes en portal externo. |
| **Perfil de Producto** | **Precios & Costos** | Suscripción mensual/anual por tamaño de flota + comisión por transacción de alquiler. | Cotizaciones variables según negociación directa, volumen y duración del servicio. | Suscripción Enterprise de alto costo + tarifas corporativas de arrendamiento. | Sin costo de software (cubierto por licencias estándar de ofimática o papel). |
| **Perfil de Producto** | **Canales de distribución (Web y/o Móvil)** | Aplicación Web Progresiva (PWA) accesible desde navegadores web y dispositivos móviles. | Sitio web informativo, llamadas telefónicas directas y mensajería vía WhatsApp. | Plataforma web Enterprise y aplicación móvil nativa (iOS / Android). | Archivos locales de computadora, hojas impresas y carpetas físicas. |
| **Análisis SWOT** | **Fortalezas** | • Plataforma SaaS All-In-One (alquiler, mantenimiento, SUNAT).<br>• Interfaz responsiva intuitiva.<br>• Automatización de alertas preventivas. | • Posicionamiento de marca local.<br>• Confianza por relaciones comerciales previas. | • Tecnología IoT y telemetría de vanguardia.<br>• Respaldo de grandes capitales. | • Cero costo de software.<br>• Familiaridad total de uso. |
| **Análisis SWOT** | **Debilidades** | • Marca nueva en el mercado peruano.<br>• Dependencia de la adopción tecnológica inicial. | • Proceso de reserva estático y manual.<br>• Sin gestión interna de mantenimiento. | • Costos inaccesibles para PYMEs.<br>• Sin localización tributaria SUNAT. | • Alto riesgo de pérdida de datos y sobreventa.<br>• Sin alertas ni análisis en tiempo real. |
| **Análisis SWOT** | **Oportunidades** | • Exigencia de formalización SUNAT.<br>• Insatisfacción por averías imprevistas. | • Migración digital mediante alianzas. | • Captura de sector minero corporativo. | • Gran volumen de mercado por digitalizar. |
| **Análisis SWOT** | **Amenazas** | • Resistencia al cambio informal.<br>• Entrada de competidores globales. | • Pérdida de cuota ante plataformas en tiempo real. | • Barreras normativas en LATAM. | • Perpetuación de la informalidad. |

---

### 2.1.2. Estrategias y tácticas frente a competidores
A partir del análisis FODA cruzado, MaquiControl aplicará las siguientes estrategias y tácticas preliminares:

1. **Estrategia de Penetración de Mercado vs. Gestión Manual (Excel/WhatsApp):**
    * *Táctica:* Ofrecer una prueba gratuita (*Free Trial*) de 30 días acompañada de una plantilla de migración asistida, demostrando la reducción del 50% en tiempo administrativo y la eliminación de cruces de reservas desde la primera semana.
2. **Estrategia de Diferenciación vs. Portales Locales Tradicionales:**
    * *Táctica:* Promover la funcionalidad de **Catálogo Dinámico con Disponibilidad Garantizada en Tiempo Real** e integración instantánea con **Facturación Electrónica SUNAT**, posicionando a MaquiControl no solo como un directorio, sino como el sistema operativo del negocio de alquiler.
3. **Estrategia de Costo-Efectividad vs. Competidores Internacionales (EquipmentShare):**
    * *Táctica:* Comercializar una solución SaaS *cloud-native* sin necesidad de instalación de hardware costoso en etapas iniciales, ofreciendo planes de suscripción adaptados a la cantidad de máquinas de la PYME (desde 1 hasta 20 equipos).
4. **Estrategia de Mitigación de Amenazas Operativas:**
    * *Táctica:* Implementar un módulo de **Historial Técnico Certificado** que otorgue un "Sello de Mantenimiento al Día" a las máquinas registradas, incrementando la confianza de los contratistas y justificando tarifas de alquiler más competitivas.

## 2.2. Entrevistas
En esta sección se desarrolla el proceso de recolección de información mediante entrevistas dirigidas a representantes de los segmentos objetivo definidos para MaquiControl. El propósito es conocer sus experiencias, necesidades, problemas y comportamientos relacionados con el alquiler y gestión de maquinaria, de modo que los hallazgos obtenidos sirvan como base para el análisis de requisitos y la posterior construcción de los User Personas y demás artefactos de Needfinding.

### 2.2.1. Diseño de entrevistas
Para la recolección de requisitos se diseñaron guías de entrevista breves y estructuradas de 8 preguntas clave por segmento objetivo. Estas combinan datos demográficos/tecnológicos para el perfilamiento de arquetipos (*User Personas*) con preguntas profundas sobre la problemática operativa y de negocio.

#### Segmento 1: Propietarios y administradores de empresas de alquiler de maquinaria

1. **¿Cuál es su nombre, edad, cargo, dispositivos y aplicaciones que utiliza a diario para administrar su negocio?** *(Complementaria)*
2. **¿Qué marcas o proveedores prefiere y qué fuentes consulta antes de tomar decisiones operativas?** *(Complementaria)*
3. **¿Cómo gestiona actualmente el inventario, la disponibilidad y los mantenimientos de su flota?** *(Principal)*
4. **¿Qué sucede cuando una máquina sufre una avería inesperada en obra y cómo gestiona las pérdidas?** *(Principal)*
5. **¿Cómo realiza la conciliación de horas trabajadas y la emisión de facturas electrónicas (SUNAT)?** *(Principal)*
6. **¿Cuáles son sus principales objetivos o prioridades dentro de su trabajo diario? (Complementaria)**
7. **¿Qué situaciones relacionadas con el alquiler o gestión de maquinaria le generan mayor frustración? (Complementaria)**
8. **¿Qué aplicaciones, páginas web o herramientas digitales utiliza con mayor frecuencia para trabajar y comunicarse? (Complementaria)**

#### Segmento 2: Contratistas independientes y responsables de obras de construcción

1. **¿Cuál es su nombre, edad, cargo, nivel educativo y qué dispositivos/navegadores utiliza en obra?** *(Complementaria)*
2. **¿A través de qué canales o influencias del sector busca y contrata proveedores de maquinaria?** *(Complementaria)*
3. **¿Qué dificultades encuentra respecto a la transparencia de tarifas y la disponibilidad real de los equipos?** *(Principal)*
4. **¿Ha experimentado paradas de obra por fallas mecánicas en maquinaria alquilada? ¿Cómo afectó sus costos?** *(Principal)*
5. **¿Cómo valida el conteo de horas trabajadas y qué exige en una plataforma digital para reservar maquinaria?** *(Principal)*
6. **¿Cuáles son sus principales objetivos o prioridades dentro de su trabajo diario? (Complementaria)**
7. **¿Qué situaciones relacionadas con el alquiler o gestión de maquinaria le generan mayor frustración? (Complementaria)**
8. **¿Qué aplicaciones, páginas web o herramientas digitales utiliza con mayor frecuencia para trabajar y comunicarse? (Complementaria)**

### 2.2.2. Registro de entrevistas

En esta sección se presentan las entrevistas realizadas a representantes de los segmentos objetivo de MaquiControl. Cada entrevista permite recopilar información sobre sus experiencias, necesidades, problemas y hábitos relacionados con la gestión y alquiler de maquinaria. Los resultados obtenidos servirán como base para el análisis de entrevistas y la construcción de los artefactos de Needfinding.

#### Segmento 1: Propietarios y administradores de pequeñas empresas de alquiler de maquinaria

##### Entrevista 1

- **Nombre y apellidos:** José Ramírez
- **Edad:** 27 años
- **Ocupación:** Director de una pequeña empresa dedicada al alquiler de maquinaria
- **Distrito:** Comas
- **Timing en el video:** 0:00-3:14

  **Captura de la entrevista:**
![Captura de la entrevista a Jose Ramirez](assets/interview-jose-ramirez.png)

**Resumen de la entrevista:**

José Ramírez dirige una pequeña empresa dedicada al alquiler de maquinaria y utiliza principalmente un teléfono Android y una laptop con navegador Chrome para realizar sus actividades laborales. Para coordinar con clientes y trabajadores utiliza principalmente WhatsApp y llamadas telefónicas, mientras que Excel le permite llevar algunos registros relacionados con el negocio.

Para encontrar proveedores de maquinaria, suele recurrir a recomendaciones de otros contratistas y contactos del sector. También utiliza WhatsApp, Google, Facebook y páginas web de empresas para comparar diferentes alternativas antes de tomar una decisión.

Uno de los principales problemas que identifica en el proceso de alquiler es la falta de transparencia en las tarifas, debido a que algunos precios pueden variar dependiendo del tiempo de uso o del costo del transporte. Asimismo, ha experimentado situaciones en las que una máquina supuestamente disponible finalmente se encontraba alquilada o en mantenimiento.

Respecto a las fallas mecánicas, indicó que en una ocasión una avería provocó aproximadamente un día de retraso en una obra. La espera por la llegada del técnico ocasionó que parte del personal permaneciera inactivo y que el cronograma se viera afectado, incrementando los costos de la operación.

El control de las horas trabajadas se realiza en coordinación con el operador y el encargado de la obra. En una futura plataforma digital, considera importante poder consultar claramente las horas registradas, el precio del alquiler, la disponibilidad y el estado de la maquinaria, además de recibir un comprobante de la reserva.

Sus principales prioridades son garantizar la disponibilidad de la maquinaria, reducir retrasos y mantener un adecuado control de costos. Entre sus principales frustraciones se encuentran la falta de información clara, las fallas inesperadas de los equipos y las demoras en las entregas.

##### Entrevista 2

- **Nombre y apellidos:** Carlos Stephano Mendoza
- **Edad:** 52 años
- **Ocupación:** Encargado de operaciones en un pequeño negocio de alquiler de maquinaria
- **Distrito:** San Juan de Lurigancho
- **Timing en el video:** 3:14-7:37

**Captura de la entrevista:**
![Captura de la entrevista a Carlos Mendoza](assets/interview-carlos-stephano-mendoza.png)

**Resumen de la entrevista:**

Stephano Mendoza se desempeña como encargado de operaciones en un pequeño negocio dedicado al alquiler de maquinaria. Para realizar sus actividades utiliza principalmente un teléfono celular y una computadora de escritorio. Su navegador habitual es Google Chrome y emplea WhatsApp para coordinar con clientes y trabajadores.

Para seleccionar proveedores, generalmente recurre a empresas o personas con las que ya ha trabajado anteriormente o que han sido recomendadas por otros empresarios del sector. También realiza búsquedas mediante Google y consulta grupos de Facebook relacionados con construcción y maquinaria.

Entre los problemas que encuentra durante el proceso de alquiler destaca la falta de claridad en los precios, debido a que algunas cotizaciones no incluyen inicialmente costos adicionales como transporte o combustible. También ha experimentado situaciones en las que una máquina aparecía como disponible, pero ya había sido reservada por otro cliente.

Las fallas mecánicas representan otra dificultad frecuente. Cuando una máquina presenta una avería, debe esperar la llegada de un técnico y, en caso de que la reparación tome demasiado tiempo, buscar un equipo alternativo. Esto puede ocasionar pérdidas de tiempo, gastos adicionales de transporte y problemas en el cumplimiento de los compromisos asumidos con los clientes.

Para validar las horas trabajadas, compara la información del horómetro de la máquina con el reporte entregado por el operador. En una plataforma digital de alquiler considera importante poder consultar el historial de uso de la maquinaria, el precio por hora, las fechas disponibles y recibir una confirmación formal de la reserva.

Sus principales prioridades son mantener las máquinas operativas, cumplir con los plazos acordados con los clientes y reducir los tiempos muertos. Sus mayores frustraciones están relacionadas con cambios de último momento, máquinas que dejan de estar disponibles pese a haber sido coordinadas previamente y problemas en el registro de los mantenimientos.

Entre las herramientas digitales que utiliza con mayor frecuencia se encuentran WhatsApp, Excel, Gmail, Google Maps, páginas web de proveedores y Facebook Marketplace.

##### Entrevista 3

- **Nombre y apellidos:** Andrea López
- **Edad:** 30 años
- **Ocupación:** Administradora de una empresa familiar de alquiler de maquinaria
- **Distrito:** Surco
- **Timing en el video:** 7:37-10:05

**Captura de la entrevista:**
![Captura de la entrevista a Andrea Lopez](assets/interview-andrea-lopez.png)

**Resumen de la entrevista:**

Andrea López, administradora de 30 años de una pequeña empresa familiar dedicada al alquiler de maquinaria, señala que actualmente la gestión del negocio se realiza principalmente mediante WhatsApp y hojas de cálculo de Excel. Esta forma de trabajo genera dificultades para mantener actualizada la información sobre disponibilidad, reservas y mantenimiento de los equipos.

Uno de los principales problemas identificados es el cruce de fechas de alquiler, provocado por la falta de actualización o comunicación entre las personas encargadas. También menciona situaciones en las que se ofrece una máquina que posteriormente resulta estar en mantenimiento. Para Andrea, sería especialmente útil contar con una plataforma que centralice la información del negocio y permita consultar rápidamente el estado de cada equipo.

La entrevistada considera indispensable disponer de un calendario de disponibilidad y valora que la plataforma pueda utilizarse fácilmente desde un teléfono móvil. Asimismo, destaca que una solución sencilla, clara y con pocos pasos facilitaría su adopción.

#### Segmento 2: Contratistas independientes y responsables de obras de construcción

##### Entrevista 1

- **Nombre y apellidos:** Harold Angello
- **Edad:** 41 años
- **Ocupación:** Ingeniero civil y propietario de una pequeña constructora
- **Distrito:** Surco
- **Timing en el video:** 10:05-16:58

**Captura de la entrevista:**
![Captura de la entrevista a Harold Angello](assets/interview-harold-angello.png)

**Resumen de la entrevista:**

Harold Angello es ingeniero civil y dirige una pequeña constructora. Supervisa entre dos y tres obras de forma simultánea. En campo utiliza principalmente su iPhone, mientras que en la oficina revisa cotizaciones y correos desde una laptop con Google Chrome.

Para buscar maquinaria, primero contacta a proveedores de confianza. Cuando requiere equipos nuevos o especializados, realiza búsquedas en Google, revisa reseñas y solicita recomendaciones en grupos de WhatsApp de colegas ingenieros.

Su principal dificultad es la falta de disponibilidad real de las máquinas: algunos proveedores confirman equipos que luego ya fueron comprometidos con otras obras. Asimismo, las fallas mecánicas generan paradas de obra, costos por tiempos muertos y retrasos que afectan el cumplimiento de los plazos acordados con sus clientes.

Actualmente, los encargados de cada obra reportan las horas trabajadas por WhatsApp al finalizar el día. En una plataforma digital, Harold espera visualizar en un solo lugar el estado de las reservas y los equipos asignados a todas sus obras.

Sus principales prioridades son evitar que las obras se detengan por falta de maquinaria y cumplir los plazos comprometidos con sus clientes. Sus mayores frustraciones son las dobles reservas, las fallas mecánicas y la falta de visibilidad centralizada de sus equipos. Utiliza WhatsApp, Gmail, Google Calendar y Microsoft Excel como herramientas de trabajo.

##### Entrevista 2

- **Nombre y apellidos:** Renzo Huamán
- **Edad:** 38 años
- **Ocupación:** contratista independiente
- **Distrito:** Surco
- **Timing en el video:** 16:58–20:01

**Captura de la entrevista:**
![Captura de la entrevista a Renzo Huaman](assets/interview-renzo-huaman.png)

**Resumen de la entrevista:**

Renzo Huamán es un contratista de 38 años con formación en construcción civil, habituado a operar con su teléfono en obra y una laptop en oficina. Para sus tareas diarias se apoya en WhatsApp, Facebook, Google Maps y Excel, gestionando sus proyectos con el objetivo principal de evitar tiempos muertos, controlar los costos y cumplir estrictamente los cronogramas pactados con sus clientes.

Al buscar maquinaria, prioriza las recomendaciones de colegas sobre las búsquedas en internet, pero enfrenta constantes fricciones con los proveedores tradicionales. Sus mayores frustraciones radican en la falta de transparencia en las tarifas —con cargos imprevistos de flete u operador—, la falsa disponibilidad que deja la obra sin equipo, y las averías mecánicas que paralizan la jornada generando sobrecostos por mano de obra inactiva.

Para solucionar estos problemas y reemplazar el control manual que lleva en su cuaderno de obra, Renzo adoptaría una plataforma digital siempre que ofrezca precios finales transparentes por hora, garantía de disponibilidad en tiempo real y un comprobante formal que respalde cada reserva.

##### Entrevista 3

- **Nombre y apellidos:** Piero Reaño
- **Edad:** 25 años
- **Ocupación:** Contratista independiente
- **Distrito:** Surquillo
- **Timing en el video:** 20:01-25:42

**Captura de la entrevista:**
![Captura de la entrevista a Piero Reaño](assets/interview-piero-reano.png)

**Resumen de la entrevista:**

Piero Reaño, contratista independiente de 25 años, trabaja en proyectos de construcción y remodelación, donde utiliza principalmente excavadoras, retroexcavadoras y cargadores. Actualmente busca maquinaria mediante proveedores conocidos, recomendaciones, Google, Facebook y grupos de WhatsApp.

Entre sus principales dificultades identifica la falta de disponibilidad actualizada, los costos adicionales no informados y las fallas mecánicas que pueden generar retrasos en las obras. Además, gestiona las horas trabajadas y la asignación de maquinaria mediante WhatsApp, llamadas y Excel.

El entrevistado considera útil una plataforma que centralice la disponibilidad, reservas, costos, horas trabajadas, mantenimiento y ubicación de las máquinas. También destaca la importancia de contar con información actualizada, precios transparentes y una experiencia sencilla desde el celular.


**Video consolidado de las entrevistas:** [Ver entrevistas completas](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202416147_upc_edu_pe/IQCtDKm3Mx7YSICszqpbHVACAZ5fOdZ3xGF08nsq6eXrey4?e=WBrQyq&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

### 2.2.3. Análisis de entrevistas

A partir de las seis entrevistas realizadas, tres por cada segmento objetivo, se identificaron necesidades, problemas y expectativas relacionadas con la gestión y el alquiler de maquinaria. Los resultados permitieron comprender tanto la perspectiva de quienes administran la oferta de equipos como la de quienes necesitan utilizarlos en proyectos de construcción.

#### Análisis del Segmento 1: Propietarios y administradores de pequeñas empresas de alquiler de maquinaria

De las tres entrevistas realizadas, se obtuvieron los siguientes resultados representativos:

| Hallazgo común | Frecuencia | Porcentaje |
| :--- | :---: | :---: |
| Utilizan WhatsApp para coordinar actividades del negocio. | 3 de 3 | 100 % |
| Utilizan hojas de cálculo o registros manuales para organizar información. | 3 de 3 | 100 % |
| Han experimentado problemas relacionados con la disponibilidad de maquinaria. | 3 de 3 | 100 % |
| Consideran importante controlar el mantenimiento y estado de los equipos. | 3 de 3 | 100 % |
| Valoran el acceso a la información desde dispositivos móviles. | 3 de 3 | 100 % |
| Identifican problemas de transparencia o variación en los costos. | 2 de 3 | 66,7 % |
#### Análisis del Segmento 2: Contratistas independientes y responsables de obras de construcción

De las tres entrevistas realizadas, se obtuvieron los siguientes resultados representativos:

| Hallazgo común | Frecuencia | Porcentaje |
| :--- | :---: | :---: |
| Utilizan WhatsApp como medio de búsqueda, comunicación o coordinación. | 3 de 3 | 100 % |
| Han experimentado problemas relacionados con la disponibilidad de maquinaria. | 3 de 3 | 100 % |
| Consideran que las fallas mecánicas pueden afectar los plazos y costos de una obra. | 3 de 3 | 100 % |
| Necesitan registrar o consultar las horas trabajadas por la maquinaria. | 3 de 3 | 100 % |
| Valoran una plataforma accesible desde dispositivos móviles. | 3 de 3 | 100 % |
| Identifican costos adicionales que no siempre se informan inicialmente. | 2 de 3 | 66,7 % |

#### Conclusiones del análisis de entrevistas

Los dos segmentos presentan problemas relacionados con la fragmentación y desactualización de la información, aunque desde perspectivas diferentes. Los propietarios y administradores necesitan controlar eficientemente la oferta y el estado de su flota, mientras que los contratistas requieren consultar disponibilidad confiable y coordinar la maquinaria utilizada en sus obras.

MaquiControl puede conectar ambas necesidades mediante una plataforma centralizada que permita gestionar la disponibilidad, las reservas, los costos, los mantenimientos y las horas trabajadas. La solución debe priorizar la facilidad de uso, el acceso desde dispositivos móviles, la transparencia de la información y la confirmación formal de las operaciones.

## 2.3. Needfinding

En esta sección se presentan los principales artefactos obtenidos a partir del análisis de la información recolectada durante las entrevistas y el estudio de los segmentos objetivo. El proceso de Needfinding permite identificar las necesidades, comportamientos, objetivos y dificultades de los usuarios, sirviendo como base para la elaboración de los User Personas, User Task Matrix, User Journey Maps y Empathy Maps.

### 2.3.1. User Personas

Los User Personas representan arquetipos construidos a partir de la información recopilada durante las entrevistas y el análisis de los segmentos objetivo. Estos perfiles permiten sintetizar características, necesidades, objetivos, motivaciones y frustraciones comunes de los usuarios, sirviendo como base para los siguientes artefactos del proceso de Needfinding.

#### Segmento 1: Propietarios y administradores de pequeñas empresas de alquiler de maquinaria

A partir de las entrevistas realizadas al primer segmento objetivo, se identificaron patrones relacionados con la gestión de disponibilidad de maquinaria, control de costos, coordinación con clientes, mantenimiento de equipos y uso de herramientas digitales. Estos hallazgos fueron utilizados para construir el siguiente User Persona.

##### Luis Herrera

Luis Herrera representa al administrador de una pequeña empresa dedicada al alquiler de maquinaria. Su perfil refleja las principales características, necesidades, objetivos y frustraciones identificadas en las entrevistas realizadas al segmento.

![User Persona - Luis Herrera](assets/user-persona-luis-herrera.png)

#### Segmento 2: Contratistas independientes y responsables de obras de construcción

A partir de las entrevistas realizadas a Harold Angello, Renzo Huamán y Piero Reaño, se identificaron patrones relacionados con la disponibilidad confiable de maquinaria, la transparencia de las tarifas, el control de las horas trabajadas y la continuidad operativa de las obras. Estos hallazgos fueron sintetizados en el siguiente User Persona.

##### Renzo Huamán

Renzo Huamán representa al contratista independiente que supervisa varias obras y requiere información confiable sobre disponibilidad de maquinaria, tarifas transparentes y registro digital de horas trabajadas.

![User Persona - Renzo Huamán](assets/user-persona-renzo-huaman.png)

### 2.3.2. User Task Matrix


| Tarea (Task) | Luis Herrera — Frecuencia | Luis Herrera — Importancia | Renzo Huamán — Frecuencia | Renzo Huamán — Importancia |
| :--- | :---: | :---: | :---: | :---: |
| Verificar disponibilidad real de una máquina | Alta | Alta | Alta | Alta |
| Coordinar reservas con clientes/proveedores vía WhatsApp o llamada | Alta | Alta | Alta | Media |
| Registrar/controlar el estado de mantenimiento de los equipos | Alta | Alta | Baja | Media |
| Cotizar y comparar precios de alquiler entre proveedores | Media | Alta | Alta | Alta |
| Gestionar imprevistos por fallas mecánicas en obra | Media | Alta | Media | Alta |
| Validar y conciliar las horas trabajadas de la maquinaria | Alta | Media | Media | Media |
| Emitir o recibir comprobantes/facturas del servicio | Media | Media | Baja | Media |
| Buscar referencias o recomendaciones de proveedores | Baja | Media | Media | Alta |

**Análisis:** la tarea con mayor frecuencia e importancia compartida por ambos User Persona es **verificar la disponibilidad real de la maquinaria**, lo cual confirma que la disponibilidad poco confiable es el dolor central identificado en ambos segmentos. Luis Herrera, al administrar la flota, prioriza con mayor frecuencia e importancia el control del mantenimiento, tarea que para Renzo Huamán es secundaria, pues él consume el servicio en vez de administrarlo. En cambio, Renzo le da mayor peso a cotizar y comparar precios y a buscar recomendaciones, dado que su rol implica seleccionar proveedores para cada nueva obra. Ambos coinciden en la relevancia alta de gestionar imprevistos por fallas mecánicas, reflejando que este riesgo operativo afecta a toda la cadena, tanto a quien alquila como a quien administra la flota.

### 2.3.3. User Journey Mapping


El siguiente User Journey Map representa el proceso actual seguido por el User Persona Luis Herrera para gestionar el alquiler de maquinaria, desde la recepción de una solicitud hasta el cierre del servicio. El recorrido muestra sus principales acciones, canales utilizados, problemas, emociones y oportunidades de mejora en el contexto actual, sin considerar todavía la solución MaquiControl.

![User Journey Map - Luis Herrera](assets/user-journey-luis-herrera.png)

El siguiente User Journey Map representa el proceso actual seguido por Harold Angello para buscar, reservar y supervisar maquinaria en sus obras.

![User Journey Map - Harold Angello](assets/user-journey-harold-angello.png)

El siguiente User Journey Map fue elaborado en la plataforma UXPressia para el User Persona Renzo Huamán. El recorrido documenta la experiencia completa en el escenario actual (*As-Is*) cuando Renzo necesita contratar una retroexcavadora para una obra de zanjado y habilitación urbana, enfrentando la falta de transparencia en costos, la informalidad en las reservas y las averías no previstas.

![User Journey Map - Renzo Huamán](assets/user-journey-renzo-huaman.png)
### 2.3.4. Empathy Mapping

A continuación se presentan los Empathy Mapping de los segmentos objetivos de MaquiControl.

#### Segmento 1: Propietarios y administradores de pequeñas empresas de alquiler de maquinaria

El siguiente Empathy Map representa a Luis Herrera, User Persona del Segmento 1. El artefacto sintetiza los principales comportamientos, necesidades, frustraciones, pensamientos y expectativas identificados a partir de las entrevistas realizadas a usuarios pertenecientes a este segmento.

![Empathy Map - Luis Herrera](assets/empathy-map-luis-herrera.png)


#### Segmento 2: Contratistas independientes y responsables de obras de construcción

![Empathy Map - Harold Angello](assets/empathy-map-harold-angello.png)

| Cuadrante | Descripción y Hallazgos Clave |
| :--- | :--- |
| **¿Qué piensa y siente?** | Piensa en cómo coordinar la logística de sus 2 a 3 obras simultáneas sin paradas. Siente frustración por la doble reserva de equipos y ansiedad por no retrasar los plazos acordados con los clientes. |
| **¿Qué ve?** | Ve paradas de obra por averías mecánicas imprevistas, falta de transparencia en las tarifas finales y reportes diarios de horas recibidos por WhatsApp. |
| **¿Qué escucha?** | Escucha recomendaciones de proveedores en grupos de WhatsApp de ingenieros, promesas incumplidas de stock por parte de alquiladores y reclamos por retrasos en obra. |
| **¿Qué dice y hace?** | Exige visibilidad de todos sus equipos en un solo lugar centralizado. Cotiza proveedores por Google o WhatsApp y transcribe reportes de horas a hojas de Excel en su laptop. |
| **Ganancias (Gains)** | Disponibilidad garantizada en tiempo real, cumplimiento estricto de los plazos de entrega y supervisión centralizada multi-obra de alquileres y costos. |
| **Dolores (Pains)** | Doble reserva de maquinaria por proveedores poco éticos, paradas de obra por fallas mecánicas y dispersión de datos entre múltiples chats de WhatsApp y hojas de cálculo. |

A continuación se presenta el Empathy Map elaborado en **UXPressia** para el User Persona **Renzo Huamán**, contratista independiente del Segmento 2. Este artefacto sintetiza sus observaciones, sentimientos, influencias, dolores y metas en el contexto de sus actividades diarias en obra.

![Empathy Map - Renzo Huamán](assets/empathy-map-renzo-huaman.png)

## 2.4. Big Picture Event Storming

El Big Picture Event Storming de MaquiControl fue elaborado con el objetivo de representar de manera visual los principales procesos, eventos, actores, sistemas externos y problemas identificados dentro del dominio de alquiler y gestión de maquinaria pesada. El análisis toma como base la problemática definida en el proyecto, las entrevistas realizadas, los User Personas, el User Task Matrix y los principales hallazgos del proceso de Needfinding.

Durante la sesión se identificaron eventos relacionados con la búsqueda y disponibilidad de maquinaria, gestión de reservas, control de flota, mantenimiento, ejecución del servicio, validación de horas trabajadas, facturación electrónica, suscripciones, alertas operativas y visualización de información mediante dashboards. Por tratarse de una vista estratégica del dominio, el Big Picture se concentra en eventos de dominio, actores, sistemas externos y hotspots; los comandos y las políticas se reservan para el modelado detallado posterior mediante Design-Level Event Storming.

El mapa se lee de izquierda a derecha como una línea de tiempo y se organiza en cuatro fases consecutivas: (1) suscripción del propietario y registro de su flota, (2) descubrimiento de maquinaria y gestión de la reserva, (3) ejecución del servicio y mantenimiento, y (4) facturación y cierre del alquiler. Cada fase continúa la línea de tiempo de la anterior; los actores se ubican debajo del evento que originan, y los hotspots y sistemas externos junto al evento al que afectan.

Asimismo, se identificaron hotspots relevantes como las reservas duplicadas, información de disponibilidad desactualizada, fallas mecánicas inesperadas, dispersión de información entre WhatsApp y Excel, discrepancias en el registro de horas trabajadas y retrasos en la facturación. Estos hallazgos permiten comprender el dominio de negocio a alto nivel y sirven como base para posteriores actividades de modelado mediante Domain-Driven Design.

![Big Picture Event Storming - MaquiControl](assets/big-picture-event-storming.png)
A partir del mapa se reconocen áreas de dominio candidatas como Discovery and Availability, Rental and Reservation Management, Fleet and Maintenance Management, Service Execution and Hour Control, Subscription Management, Billing and SUNAT Compliance, Operational Notifications y Dashboard and Analytics. Estas áreas todavía no representan Bounded Contexts definitivos, ya que su refinamiento se realizará posteriormente mediante Design-Level Event Storming.

## 2.5. Ubiquitous Language

El Ubiquitous Language de MaquiControl reúne los principales términos utilizados dentro del dominio de alquiler y gestión de maquinaria. Su propósito es establecer un vocabulario común entre los miembros del equipo y los stakeholders, evitando ambigüedades durante el análisis, diseño y desarrollo de la solución.

| Term | Definition |
|------|------------|
| **Machinery (Maquinaria)** | Equipo o máquina pesada utilizada para realizar trabajos de construcción, movimiento de tierra u otras actividades similares, y que puede ser ofrecida en alquiler. |
| **Fleet (Flota)** | Conjunto de máquinas administradas por una empresa de alquiler de maquinaria. |
| **Machinery Owner (Propietario de maquinaria)** | Persona o empresa responsable de una o más máquinas ofrecidas para alquiler. |
| **Fleet Administrator (Administrador de flota)** | Persona encargada de supervisar la disponibilidad, reservas, estado operativo y mantenimiento de una flota de maquinaria. |
| **Contractor (Contratista)** | Persona o empresa que requiere maquinaria para realizar trabajos o proyectos y que puede solicitar su alquiler. |
| **Site Manager (Responsable de obra)** | Persona encargada de coordinar actividades en una obra y verificar los recursos necesarios, incluyendo maquinaria. |
| **Machinery Catalog (Catálogo de maquinaria)** | Conjunto organizado de máquinas disponibles para consulta por parte de potenciales clientes. |
| **Machinery Category (Categoría de maquinaria)** | Clasificación administrable que agrupa máquinas por tipo (por ejemplo, excavadoras o grúas) y permite filtrar el catálogo. |
| **Machinery Availability (Disponibilidad de maquinaria)** | Estado que indica si una máquina puede ser alquilada durante un periodo determinado. |
| **Rental Request (Solicitud de alquiler)** | Solicitud realizada por un contratista para alquilar una maquinaria específica en determinadas fechas. |
| **Quotation (Cotización)** | Propuesta que contiene las condiciones y el costo estimado de un alquiler de maquinaria. |
| **Reservation (Reserva)** | Confirmación anticipada mediante la cual una maquinaria queda separada para un cliente y periodo determinados. |
| **Rental (Alquiler)** | Acuerdo mediante el cual una maquinaria es utilizada por un cliente durante un periodo determinado a cambio de un pago. |
| **Rental Period (Periodo de alquiler)** | Intervalo de tiempo durante el cual una maquinaria permanece asignada a un alquiler. |
| **Rental Rate (Tarifa de alquiler)** | Precio establecido para el uso de una maquinaria durante un periodo o cantidad de horas determinada. |
| **Machinery Assignment (Asignación de maquinaria)** | Asociación de una maquinaria específica con un servicio o alquiler confirmado. |
| **Service Execution (Ejecución del servicio)** | Periodo durante el cual la maquinaria se encuentra trabajando para el contratista según las condiciones acordadas. |
| **Worked Hours (Horas trabajadas)** | Cantidad de horas efectivas durante las cuales una maquinaria ha sido utilizada en un servicio. |
| **Hour Validation (Validación de horas)** | Proceso mediante el cual se verifica que las horas registradas de uso de la maquinaria sean correctas antes del cierre del servicio. |
| **Machinery Status (Estado de maquinaria)** | Condición actual de una máquina, por ejemplo disponible, reservada, alquilada o en mantenimiento. |
| **Maintenance (Mantenimiento)** | Actividades preventivas o correctivas realizadas para conservar o recuperar el estado operativo de una maquinaria. |
| **Maintenance Schedule (Programa de mantenimiento)** | Planificación de las fechas o periodos en los que una maquinaria debe recibir mantenimiento. |
| **Mechanical Failure (Falla mecánica)** | Problema técnico que impide o limita el funcionamiento normal de una maquinaria. |
| **Maintenance Record (Registro de mantenimiento)** | Historial de intervenciones, reparaciones y mantenimientos realizados a una maquinaria. |
| **Machinery Return (Devolución de maquinaria)** | Proceso mediante el cual la maquinaria es entregada al propietario después de finalizar el alquiler. |
| **Rental Closure (Cierre de alquiler)** | Finalización formal de un alquiler después de la devolución de la maquinaria, validación de horas y cálculo del monto correspondiente. |
| **Rental Amount (Monto de alquiler)** | Importe económico calculado por el uso de una maquinaria durante el periodo contratado. |
| **Electronic Invoice (Factura electrónica)** | Comprobante electrónico emitido como resultado de una operación de alquiler. |
| **Late Penalty (Penalidad por mora)** | Recargo aplicado al monto de un alquiler cuando la maquinaria es devuelta después de la fecha pactada. |
| **Subscription Plan (Plan de suscripción)** | Modalidad de pago mediante la cual una empresa accede a determinadas funcionalidades y capacidades de MaquiControl. |
| **Essential Plan** | Plan de suscripción orientado a pequeños negocios que administran hasta 5 máquinas. |
| **Pro Plan** | Plan de suscripción orientado a negocios en crecimiento que administran hasta 20 máquinas. |
| **Subscription (Suscripción)** | Relación comercial mediante la cual un usuario mantiene acceso a MaquiControl de acuerdo con un plan contratado. |
| **Subscription Payment (Pago de suscripción)** | Transacción procesada mediante un proveedor de pagos externo para activar o renovar una suscripción. |
| **Service Commission (Comisión de servicio)** | Importe asociado a una operación de alquiler que puede formar parte del modelo de ingresos de MaquiControl. |
| **Operational Alert (Alerta operativa)** | Aviso generado ante cambios relevantes como reservas, mantenimiento, disponibilidad o estado de una máquina. |
| **Operational Dashboard (Panel operativo)** | Vista consolidada que permite conocer el estado de la flota, reservas, alquileres y principales indicadores operativos. |
| **Double Booking (Reserva duplicada)** | Situación no deseada en la que una misma maquinaria es reservada para periodos que se superponen. |

# Capítulo III: Requirements Specification

## 3.1. User Stories

En esta sección se especifican las épicas, User Stories y Technical Stories de MaquiControl junto con sus criterios de aceptación en formato Gherkin (`Given-When-Then`), redactados en tiempo presente, tercera persona, sin detalles de interfaz de usuario y de forma comprobable. Cada historia contempla tanto el flujo principal esperado (*happy path*) como escenarios alternativos de validación, conflicto, autorización o fallo (*unhappy paths*).

| Epic / Story ID | Tipo | Título | User Story | Criterios de aceptación | Relacionado con |
|---|---|---|---|---|---|
| EP-01 | Epic | Gestión de maquinaria y disponibilidad | Permitir la administración del inventario, estado y disponibilidad de las maquinarias de alquiler. | El sistema permite registrar, consultar, actualizar, desactivar y controlar el estado operativo y de mantenimiento de las maquinarias del inventario, garantizando la integridad de sus datos y disponibilidad. | — |
| US-001 | User Story | Registrar maquinaria | Como propietario de una empresa de alquiler, quiero registrar una maquinaria con sus características, para mantener actualizado el inventario. | **Scenario 1 (Happy Path):**<br>**Given:** el propietario cuenta con permisos de registro y una suscripción activa dentro del límite de flota.<br>**When:** ingresa los datos obligatorios válidos de la maquinaria (nombre, categoría, tarifa y ubicación).<br>**Then:** el sistema registra la maquinaria con estado inicial disponible y la incorpora al inventario activo.<br><br>**Scenario 2 (Unhappy Path — Datos inválidos o incompletos):**<br>**Given:** el propietario tiene permisos de registro.<br>**When:** omite campos obligatorios o ingresa una tarifa por hora menor o igual a cero.<br>**Then:** el sistema rechaza el registro, no guarda la maquinaria e informa los errores de validación.<br><br>**Scenario 3 (Unhappy Path — Rol sin permisos):**<br>**Given:** un usuario con rol de contratista u operador intenta registrar una maquinaria.<br>**When:** envía los datos de un nuevo equipo al inventario.<br>**Then:** el sistema deniega la operación por falta de permisos de propietario. | EP-01 |
| US-002 | User Story | Consultar disponibilidad | Como administrador, quiero consultar la disponibilidad de una maquinaria por fecha, para evitar reservas duplicadas. | **Scenario 1 (Happy Path):**<br>**Given:** existe una maquinaria activa registrada en el inventario.<br>**When:** el administrador consulta la disponibilidad para un periodo de fechas válido.<br>**Then:** el sistema informa si la maquinaria se encuentra disponible, reservada, alquilada o en mantenimiento dentro de dicho rango.<br><br>**Scenario 2 (Unhappy Path — Rango de fechas inválido):**<br>**Given:** existe una maquinaria registrada en el inventario.<br>**When:** el administrador consulta la disponibilidad con una fecha de fin anterior a la fecha de inicio.<br>**Then:** el sistema rechaza la consulta e informa que el rango de fechas es inválido.<br><br>**Scenario 3 (Unhappy Path — Maquinaria inexistente o inactiva):**<br>**Given:** la maquinaria consultada no existe o se encuentra dada de baja.<br>**When:** el administrador solicita su disponibilidad.<br>**Then:** el sistema informa que la maquinaria no está disponible para consulta operativa. | EP-01 |
| US-003 | User Story | Gestionar mantenimiento | Como propietario, quiero actualizar el estado de mantenimiento de una maquinaria, para evitar que sea reservada cuando no está operativa. | **Scenario 1 (Happy Path):**<br>**Given:** existe una maquinaria registrada sin alquileres activos en ejecución.<br>**When:** el propietario cambia su estado operativo a mantenimiento.<br>**Then:** el sistema actualiza el estado a mantenimiento e impide nuevas reservas mientras permanezca en dicho estado.<br><br>**Scenario 2 (Unhappy Path — Alquiler en curso):**<br>**Given:** la maquinaria se encuentra asignada a un alquiler actualmente en ejecución.<br>**When:** el propietario intenta cambiar su estado directamente a mantenimiento sin cerrar ni reasignar la operación.<br>**Then:** el sistema rechaza el cambio de estado e informa que existe una operación activa vinculada.<br><br>**Scenario 3 (Unhappy Path — Maquinaria dada de baja):**<br>**Given:** la maquinaria se encuentra en estado inactivo.<br>**When:** el propietario intenta cambiar su estado a mantenimiento.<br>**Then:** el sistema rechaza la transición e indica que el equipo debe reactivarse previamente. | EP-01 |
| US-016 | User Story | Editar datos de maquinaria | Como propietario, quiero modificar los datos técnicos de un equipo, para mantener la información actualizada. | **Scenario 1 (Happy Path):**<br>**Given:** la maquinaria está registrada y pertenece a la organización del propietario.<br>**When:** el propietario actualiza sus especificaciones técnicas, ubicación o tarifa con valores válidos.<br>**Then:** el sistema guarda los cambios en el catálogo conservando el historial previo.<br><br>**Scenario 2 (Unhappy Path — Valores inválidos):**<br>**Given:** la maquinaria está registrada en el inventario.<br>**When:** el propietario ingresa una tarifa negativa o deja vacío un campo obligatorio.<br>**Then:** el sistema rechaza la modificación, conserva los datos anteriores e informa el error de validación.<br><br>**Scenario 3 (Unhappy Path — Recurso de otra organización):**<br>**Given:** la maquinaria pertenece a otra organización.<br>**When:** el propietario intenta actualizar sus especificaciones.<br>**Then:** el sistema deniega la operación por falta de autorización sobre el equipo. | EP-01 |
| US-017 | User Story | Dar de baja maquinaria | Como propietario, quiero desactivar una maquinaria fuera de servicio, para retirarla del inventario activo. | **Scenario 1 (Happy Path):**<br>**Given:** la maquinaria está registrada y no posee reservas confirmadas ni alquileres en ejecución.<br>**When:** el propietario cambia su estado a inactivo.<br>**Then:** el sistema desactiva la maquinaria y la excluye de las búsquedas del catálogo.<br><br>**Scenario 2 (Unhappy Path — Compromisos vigentes):**<br>**Given:** la maquinaria tiene al menos una reserva confirmada o un alquiler en curso.<br>**When:** el propietario intenta darla de baja.<br>**Then:** el sistema rechaza la desactivación e informa que existen compromisos vigentes que deben resolverse primero. | EP-01 |
| EP-02 | Epic | Gestión de reservas | Permitir la creación, consulta, modificación y cancelación de reservas de maquinaria. | El sistema controla el ciclo de vida completo de las reservas, bloquea los periodos confirmados y evita conflictos de disponibilidad. | — |
| US-004 | User Story | Crear una reserva | Como contratista, quiero reservar una maquinaria disponible, para utilizarla en mi obra durante el periodo requerido. | **Scenario 1 (Happy Path):**<br>**Given:** la maquinaria está activa y disponible durante el periodo solicitado.<br>**When:** el contratista registra una solicitud de reserva válida con fechas futuras y datos de obra.<br>**Then:** el sistema crea la reserva, calcula el importe estimado y registra el periodo solicitado.<br><br>**Scenario 2 (Unhappy Path — Equipo no operativo):**<br>**Given:** la maquinaria se encuentra en estado de mantenimiento o inactiva.<br>**When:** el contratista intenta crear una reserva sobre dicho equipo.<br>**Then:** el sistema rechaza la solicitud e informa que el equipo no está disponible para alquiler.<br><br>**Scenario 3 (Unhappy Path — Rango temporal inválido):**<br>**Given:** la maquinaria está activa en el catálogo.<br>**When:** el contratista ingresa una fecha de inicio pasada o una fecha de fin anterior a la fecha de inicio.<br>**Then:** el sistema rechaza la reserva e informa el error en el rango de fechas. | EP-02 |
| US-005 | User Story | Evitar reservas duplicadas | Como administrador, quiero evitar reservas que se superpongan, para garantizar la disponibilidad correcta de la maquinaria. | **Scenario 1 (Happy Path):**<br>**Given:** la maquinaria no tiene reservas confirmadas ni mantenimientos programados en el periodo solicitado.<br>**When:** se evalúa una nueva solicitud de reserva para esas fechas.<br>**Then:** el sistema valida la ausencia de conflictos y permite registrar la reserva.<br><br>**Scenario 2 (Unhappy Path — Superposición de periodos):**<br>**Given:** existe una reserva confirmada o activa para una maquinaria en un periodo determinado.<br>**When:** se intenta registrar otra reserva cuyo rango se superpone total o parcialmente con dicho periodo.<br>**Then:** el sistema rechaza la nueva reserva e informa la existencia de un conflicto de disponibilidad.<br><br>**Scenario 3 (Unhappy Path — Confirmación concurrente):**<br>**Given:** existen dos solicitudes pendientes para la misma maquinaria en fechas superpuestas.<br>**When:** el administrador confirma una de ellas e intenta confirmar posteriormente la segunda.<br>**Then:** el sistema impide confirmar la segunda solicitud e informa que el periodo ya se encuentra ocupado. | EP-02 |
| US-006 | User Story | Cancelar una reserva | Como administrador, quiero cancelar una reserva, para liberar la maquinaria cuando ya no sea necesaria. | **Scenario 1 (Happy Path):**<br>**Given:** existe una reserva en estado pendiente o confirmada cuyo alquiler aún no inicia.<br>**When:** el administrador o contratista autorizado cancela la reserva indicando un motivo válido.<br>**Then:** el sistema cambia su estado a cancelada y libera el periodo bloqueado para nuevas solicitudes.<br><br>**Scenario 2 (Unhappy Path — Alquiler en curso o finalizado):**<br>**Given:** el alquiler asociado a la reserva ya está en ejecución o completado.<br>**When:** se intenta cancelar la reserva.<br>**Then:** el sistema rechaza la cancelación e informa que un alquiler iniciado o finalizado no admite cancelación.<br><br>**Scenario 3 (Unhappy Path — Sin motivo o sin permisos):**<br>**Given:** un usuario ajeno a la reserva intenta cancelarla o se omite el motivo de cancelación.<br>**When:** solicita la cancelación de la reserva.<br>**Then:** el sistema rechaza la operación por falta de autorización o ausencia de motivo válido. | EP-02 |
| US-018 | User Story | Modificar fechas de reserva | Como contratista, quiero solicitar la extensión de una reserva activa, para continuar mis trabajos en obra. | **Scenario 1 (Happy Path):**<br>**Given:** existe una reserva confirmada o en curso y la maquinaria está disponible en las fechas adicionales.<br>**When:** el contratista solicita extender la fecha de fin hacia un periodo libre.<br>**Then:** el sistema actualiza el periodo bloqueado y recalcula el importe estimado.<br><br>**Scenario 2 (Unhappy Path — Conflicto con reserva o mantenimiento futuro):**<br>**Given:** la maquinaria tiene otra reserva confirmada o un mantenimiento programado en las fechas adicionales solicitadas.<br>**When:** el contratista intenta extender la fecha de fin.<br>**Then:** el sistema rechaza la extensión e informa el conflicto de disponibilidad.<br><br>**Scenario 3 (Unhappy Path — Nueva fecha inválida):**<br>**Given:** existe una reserva en curso.<br>**When:** el contratista ingresa una fecha de fin anterior a la fecha de inicio o al término actual.<br>**Then:** el sistema rechaza la modificación e informa que la nueva fecha es inválida. | EP-02 |
| US-019 | User Story | Aprobar o rechazar reservas | Como administrador, quiero revisar las solicitudes pendientes de alquiler, para confirmar o rechazar contratos. | **Scenario 1 (Happy Path — Aprobación):**<br>**Given:** existe una reserva pendiente y la maquinaria continúa disponible en el periodo solicitado.<br>**When:** el administrador aprueba la solicitud.<br>**Then:** el sistema actualiza el estado a confirmada, bloquea el periodo y notifica al contratista.<br><br>**Scenario 2 (Happy Path — Rechazo):**<br>**Given:** existe una reserva en estado pendiente.<br>**When:** el administrador rechaza la solicitud registrando un motivo válido.<br>**Then:** el sistema actualiza el estado a rechazada, mantiene libre el periodo y notifica al contratista.<br><br>**Scenario 3 (Unhappy Path — Estado incompatible o rechazo sin motivo):**<br>**Given:** la reserva ya se encuentra confirmada, rechazada o cancelada, o el administrador omite el motivo al rechazar.<br>**When:** intenta aprobar o rechazar la reserva.<br>**Then:** el sistema impide la operación e informa que el estado actual no permite esa transición o que el motivo es obligatorio. | EP-02 |
| EP-03 | Epic | Consulta y contratación de maquinaria | Facilitar que los contratistas consulten las maquinarias disponibles y sus condiciones de alquiler. | El sistema expone características técnicas, tarifas, ubicación y disponibilidad actualizada de las maquinarias activas. | — |
| US-007 | User Story | Consultar catálogo de maquinaria | Como contratista, quiero consultar el catálogo de maquinarias, para elegir el equipo adecuado para mi obra. | **Scenario 1 (Happy Path):**<br>**Given:** existen maquinarias activas registradas en la plataforma.<br>**When:** el contratista consulta el catálogo de maquinarias.<br>**Then:** el sistema muestra únicamente los equipos activos con sus características principales, tarifa y estado.<br><br>**Scenario 2 (Unhappy Path — Catálogo vacío):**<br>**Given:** no existen maquinarias activas registradas en el sistema.<br>**When:** el contratista consulta el catálogo.<br>**Then:** el sistema devuelve un listado vacío e informa que no hay equipos disponibles actualmente.<br><br>**Scenario 3 (Regla de negocio — Exclusión de equipos inactivos):**<br>**Given:** existen maquinarias dadas de baja en el inventario.<br>**When:** el contratista consulta el catálogo.<br>**Then:** el sistema excluye las maquinarias inactivas de los resultados mostrados. | EP-03 |
| US-008 | User Story | Consultar tarifas | Como contratista, quiero consultar las tarifas de alquiler, para calcular el presupuesto de mi obra. | **Scenario 1 (Happy Path):**<br>**Given:** una maquinaria activa cuenta con tarifa y unidad de cobro registradas.<br>**When:** el contratista consulta los datos tarifarios de la maquinaria.<br>**Then:** el sistema muestra la tarifa vigente, la moneda y la unidad de cobro.<br><br>**Scenario 2 (Unhappy Path — Maquinaria inexistente o inactiva):**<br>**Given:** la maquinaria solicitada no existe o se encuentra retirada del catálogo activo.<br>**When:** el contratista consulta su tarifa.<br>**Then:** el sistema informa que el equipo no se encuentra disponible para cotización. | EP-03 |
| US-009 | User Story | Consultar reservas por obra | Como contratista, quiero consultar las reservas asociadas a mi obra, para organizar el uso de las maquinarias contratadas. | **Scenario 1 (Happy Path):**<br>**Given:** el contratista posee reservas registradas asociadas a sus obras.<br>**When:** consulta las reservas filtrando por una obra específica.<br>**Then:** el sistema muestra la maquinaria, el periodo, el importe y el estado de cada reserva de dicha obra.<br><br>**Scenario 2 (Unhappy Path — Obra sin reservas):**<br>**Given:** la obra consultada pertenece al contratista, pero aún no registra reservas.<br>**When:** consulta las reservas de esa obra.<br>**Then:** el sistema informa que no existen reservas asociadas a la obra indicada.<br><br>**Scenario 3 (Unhappy Path — Obra perteneciente a otro contratista):**<br>**Given:** la obra consultada pertenece a otro contratista.<br>**When:** el usuario intenta consultar sus reservas.<br>**Then:** el sistema deniega el acceso por falta de permisos sobre la obra. | EP-03 |
| US-020 | User Story | Filtrar maquinaria por categoría | Como contratista, quiero filtrar equipos por tipo de máquina, para agilizar la búsqueda de equipos específicos. | **Scenario 1 (Happy Path):**<br>**Given:** existen maquinarias activas registradas en distintas categorías.<br>**When:** el contratista selecciona una categoría válida.<br>**Then:** el sistema lista únicamente los equipos activos pertenecientes a dicha categoría.<br><br>**Scenario 2 (Unhappy Path — Categoría sin equipos):**<br>**Given:** existe una categoría válida que no tiene maquinarias activas asociadas.<br>**When:** el contratista filtra el catálogo por esa categoría.<br>**Then:** el sistema devuelve un listado vacío e informa que no hay maquinarias disponibles en dicha categoría.<br><br>**Scenario 3 (Unhappy Path — Categoría inexistente):**<br>**Given:** el contratista envía un identificador de categoría que no existe.<br>**When:** aplica el filtro de categoría.<br>**Then:** el sistema rechaza el criterio inválido e informa que la categoría no existe. | EP-03 |
| US-021 | User Story | Buscar maquinaria por ubicación | Como contratista, quiero buscar equipos según su ubicación, para reducir costos de flete. | **Scenario 1 (Happy Path):**<br>**Given:** existen equipos activos registrados en distintas ubicaciones o sedes.<br>**When:** el contratista ingresa una ciudad o ubicación de obra válida.<br>**Then:** el sistema muestra los equipos ubicados en esa zona u ordenados por cercanía.<br><br>**Scenario 2 (Unhappy Path — Sin cobertura en la ubicación):**<br>**Given:** no existen maquinarias activas en la ubicación ingresada.<br>**When:** el contratista realiza la búsqueda por ubicación.<br>**Then:** el sistema informa que no hay equipos registrados en esa zona.<br><br>**Scenario 3 (Unhappy Path — Criterio inválido):**<br>**Given:** el contratista realiza una búsqueda por ubicación.<br>**When:** envía un criterio vacío o con formato no válido.<br>**Then:** el sistema rechaza el filtro y solicita ingresar una ubicación válida. | EP-03 |
| EP-04 | Epic | Control de horas y facturación | Permitir el registro de horas trabajadas y la generación de información para el control de cobros. | El sistema registra y valida horas trabajadas, calcula importes y penalidades por mora, y gestiona la emisión de comprobantes electrónicos. | — |
| US-010 | User Story | Registrar horas trabajadas | Como administrador, quiero registrar las horas trabajadas por cada maquinaria, para calcular correctamente el costo del servicio. | **Scenario 1 (Happy Path):**<br>**Given:** existe una operación de servicio activa asociada a un alquiler confirmado.<br>**When:** el administrador registra una cantidad válida de horas trabajadas.<br>**Then:** el sistema guarda el parte de horas en estado pendiente de validación, actualiza el acumulado y calcula el importe parcial.<br><br>**Scenario 2 (Unhappy Path — Cantidad de horas inválida):**<br>**Given:** existe una operación de servicio activa.<br>**When:** el administrador ingresa horas negativas, iguales a cero o superiores al máximo permitido por jornada.<br>**Then:** el sistema rechaza el registro e informa que las horas deben estar dentro de un rango válido.<br><br>**Scenario 3 (Unhappy Path — Alquiler no iniciado o cancelado):**<br>**Given:** la reserva está en estado pendiente, rechazada o cancelada.<br>**When:** se intenta registrar horas trabajadas para dicha reserva.<br>**Then:** el sistema impide el registro e informa que la operación no se encuentra activa. | EP-04 |
| US-011 | User Story | Validar horas trabajadas | Como propietario, quiero validar las horas registradas, para asegurar que los cobros se basen en información correcta. | **Scenario 1 (Happy Path — Aprobación):**<br>**Given:** existen horas trabajadas registradas en estado pendiente de validación.<br>**When:** el propietario aprueba el registro tras verificar el horómetro.<br>**Then:** el sistema cambia su estado a validado y las habilita para la liquidación y facturación.<br><br>**Scenario 2 (Happy Path — Rechazo con observación):**<br>**Given:** existen horas registradas con discrepancias frente al horómetro.<br>**When:** el propietario rechaza el registro indicando una observación.<br>**Then:** el sistema marca el registro como rechazado, notifica la corrección requerida y bloquea su facturación.<br><br>**Scenario 3 (Unhappy Path — Registro ya procesado o sin autorización):**<br>**Given:** el registro de horas ya está validado o el solicitante no tiene rol de propietario.<br>**When:** intenta aprobar o rechazar las horas.<br>**Then:** el sistema rechaza la operación e informa que el parte ya se encuentra procesado o que carece de permisos. | EP-04 |
| US-012 | User Story | Generar resumen de facturación | Como propietario, quiero obtener un resumen de facturación, para controlar los ingresos generados por los alquileres. | **Scenario 1 (Happy Path):**<br>**Given:** existen alquileres finalizados con horas validadas dentro del periodo consultado.<br>**When:** el propietario solicita el resumen de facturación.<br>**Then:** el sistema calcula y presenta cliente, maquinaria, horas validadas, recargos aplicados e importe total.<br><br>**Scenario 2 (Unhappy Path — Sin operaciones facturables):**<br>**Given:** no existen alquileres finalizados con horas validadas en el periodo consultado.<br>**When:** el propietario solicita el resumen de facturación.<br>**Then:** el sistema informa que no hay operaciones listas para facturar en ese rango.<br><br>**Scenario 3 (Unhappy Path — Horas pendientes de validación):**<br>**Given:** un alquiler finalizado mantiene partes de horas pendientes de validación.<br>**When:** el propietario intenta generar la liquidación definitiva de ese alquiler.<br>**Then:** el sistema advierte que existen horas sin validar que deben resolverse antes del cierre contable. | EP-04 |
| US-022 | User Story | Emitir comprobante de pago | Como propietario, quiero generar comprobantes electrónicos, para cumplir con los requisitos fiscales. | **Scenario 1 (Happy Path):**<br>**Given:** las horas trabajadas están validadas, el alquiler está liquidado y los datos fiscales del cliente son válidos.<br>**When:** el propietario solicita la emisión del comprobante electrónico.<br>**Then:** el sistema genera la factura electrónica con los datos del contrato y registra el comprobante emitido.<br><br>**Scenario 2 (Unhappy Path — Datos fiscales inválidos o faltantes):**<br>**Given:** el cliente carece de RUC válido o faltan datos tributarios obligatorios.<br>**When:** el propietario solicita emitir el comprobante.<br>**Then:** el sistema rechaza la emisión e informa los datos fiscales requeridos.<br><br>**Scenario 3 (Unhappy Path — Emisión duplicada o servicio fiscal no disponible):**<br>**Given:** el alquiler ya posee un comprobante emitido o el servicio externo del PSE/SUNAT no está disponible.<br>**When:** el propietario solicita la emisión.<br>**Then:** el sistema impide duplicar la factura o registra el estado pendiente informando la indisponibilidad temporal del servicio fiscal. | EP-04 |
| US-023 | User Story | Aplicar penalizaciones por mora | Como propietario, quiero aplicar cargos por entrega tardía, para compensar retrasos no acordados. | **Scenario 1 (Happy Path — Con mora):**<br>**Given:** la maquinaria es devuelta después de la fecha pactada sin una extensión aprobada.<br>**When:** el sistema liquida el alquiler.<br>**Then:** el sistema calcula el recargo por mora según el tiempo de retraso y lo suma al importe final.<br><br>**Scenario 2 (Happy Path — Sin mora):**<br>**Given:** la maquinaria es devuelta dentro del plazo pactado o dentro de una prórroga aprobada.<br>**When:** el sistema liquida el alquiler.<br>**Then:** el sistema cierra la liquidación sin aplicar recargos por mora.<br><br>**Scenario 3 (Unhappy Path — Fechas inconsistentes):**<br>**Given:** la fecha de devolución registrada es anterior a la fecha de entrega inicial.<br>**When:** el sistema procesa el cálculo de penalidad.<br>**Then:** el sistema rechaza la liquidación y solicita corregir las fechas operativas. | EP-04 |
| EP-05 | Epic | Landing Page de MaquiControl | Presentar la propuesta de valor y los servicios de MaquiControl a visitantes interesados. | El sitio web estático comunica la propuesta de valor por segmento, soporta internacionalización y accesibilidad, y dirige los llamados a la acción hacia la aplicación web. | — |
| US-013 | User Story | Mostrar propuesta de valor | Como visitante, quiero conocer la propuesta de valor de MaquiControl, para identificar cómo puede ayudar a mi empresa. | **Scenario 1 (Happy Path):**<br>**Given:** el visitante accede a la Landing Page desde escritorio o dispositivo móvil.<br>**When:** consulta el contenido principal y los enlaces de acción.<br>**Then:** el sitio presenta la propuesta de valor, los servicios de MaquiControl y permite navegar hacia la aplicación web.<br><br>**Scenario 2 (Happy Path — Cambio de idioma):**<br>**Given:** el visitante accede a la Landing Page en su idioma por defecto (`en_US`).<br>**When:** cambia el idioma a español latinoamericano (`es_419`).<br>**Then:** el sitio actualiza todos los textos visibles y etiquetas de accesibilidad al idioma seleccionado.<br><br>**Scenario 3 (Unhappy Path — Recurso multimedia externo no disponible):**<br>**Given:** un recurso multimedia externo incrustado (como el video promocional) falla al cargar.<br>**When:** el visitante recorre la Landing Page.<br>**Then:** el sitio conserva disponible toda la información textual y las acciones de navegación sin interrumpir el acceso. | EP-05 |
| US-014 | User Story | Mostrar información por segmento | Como visitante, quiero consultar información relacionada con mi tipo de negocio, para determinar si MaquiControl se adapta a mis necesidades. | **Scenario 1 (Happy Path):**<br>**Given:** el visitante accede a la Landing Page.<br>**When:** consulta la información dirigida a empresas de alquiler o contratistas.<br>**Then:** el sitio presenta beneficios específicos por segmento y habilita el acceso directo al módulo correspondiente de la aplicación web.<br><br>**Scenario 2 (Unhappy Path — Falla de conectividad hacia la aplicación web):**<br>**Given:** el visitante selecciona el enlace de su segmento hacia la aplicación web durante una caída de red.<br>**When:** intenta completar la redirección externa.<br>**Then:** la Landing Page permanece estable y permite al visitante reintentar o continuar consultando la información comercial del sitio. | EP-05 |
| US-015 | User Story | Solicitar contacto o demostración | Como visitante, quiero enviar una solicitud de contacto, para obtener más información sobre MaquiControl. | **Scenario 1 (Happy Path):**<br>**Given:** el visitante desea recibir información comercial o una demostración.<br>**When:** proporciona su nombre, correo electrónico válido, segmento y mensaje.<br>**Then:** el sistema registra la solicitud de contacto y emite una confirmación verificable de recepción.<br><br>**Scenario 2 (Unhappy Path — Datos obligatorios inválidos o faltantes):**<br>**Given:** el visitante intenta enviar una solicitud de contacto.<br>**When:** omite campos obligatorios o ingresa un correo electrónico con formato inválido.<br>**Then:** el sistema rechaza el envío e informa los campos que requieren corrección.<br><br>**Scenario 3 (Unhappy Path — Indisponibilidad del servicio receptor):**<br>**Given:** el visitante envía datos válidos mientras el servicio de recepción de solicitudes no responde.<br>**When:** procesa el envío.<br>**Then:** el sistema informa que la solicitud no pudo enviarse y sugiere reintentar posteriormente. | EP-05 |
| US-024 | User Story | Calculadora de ahorro / ROI | Como visitante, quiero simular mi ahorro operativo según el tamaño de mi flota, para evaluar la compra del SaaS. | **Scenario 1 (Happy Path):**<br>**Given:** el visitante accede a la sección comercial de estimación de ahorro.<br>**When:** ingresa una cantidad válida de maquinarias (mayor o igual a 1) y parámetros positivos.<br>**Then:** el sistema calcula y presenta el ahorro estimado en horas operativas y costos.<br><br>**Scenario 2 (Unhappy Path — Cantidad de maquinarias inválida):**<br>**Given:** el visitante utiliza la calculadora de ahorro.<br>**When:** ingresa cero, un valor negativo o un dato no numérico como tamaño de flota.<br>**Then:** el sistema rechaza el cálculo e informa que debe ingresar una cantidad entera positiva de maquinarias. | EP-05 |
| US-025 | User Story | Chat de soporte comercial | Como visitante, quiero enviar preguntas directas en la landing, para resolver dudas antes de registrarme. | **Scenario 1 (Happy Path):**<br>**Given:** el visitante navega en la Landing Page dentro del horario de atención comercial.<br>**When:** envía una consulta de texto válida mediante el canal de soporte comercial.<br>**Then:** el sistema registra el mensaje y conecta la conversación con un asesor comercial.<br><br>**Scenario 2 (Unhappy Path — Mensaje vacío o fuera de horario):**<br>**Given:** el visitante intenta enviar una consulta vacía o accede fuera del horario de atención comercial.<br>**When:** envía la solicitud en el canal de soporte.<br>**Then:** el sistema impide enviar mensajes vacíos o informa que no hay asesores en línea, ofreciendo registrar un correo de contacto. | EP-05 |
| EP-06 | Epic | Gestión de usuarios y acceso | Gestionar el ciclo de vida de las cuentas de usuario y la seguridad de acceso a la plataforma. | El sistema controla el registro, la autenticación segura, la recuperación de credenciales, la gestión de perfiles y los permisos por rol. | — |
| US-026 | User Story | Registrar cuenta de usuario | Como usuario nuevo, quiero crear una cuenta en el sistema, para acceder a las funciones del software. | **Scenario 1 (Happy Path):**<br>**Given:** el usuario no posee una cuenta previa con el correo ingresado.<br>**When:** proporciona correo válido, contraseña segura y un rol público permitido (propietario o contratista).<br>**Then:** el sistema crea la cuenta con credenciales cifradas y confirma el registro.<br><br>**Scenario 2 (Unhappy Path — Correo duplicado):**<br>**Given:** ya existe una cuenta registrada con el correo ingresado.<br>**When:** el usuario intenta crear una nueva cuenta con ese mismo correo.<br>**Then:** el sistema rechaza el registro e informa que el correo electrónico ya se encuentra registrado.<br><br>**Scenario 3 (Unhappy Path — Contraseña débil o rol no permitido):**<br>**Given:** el usuario intenta registrarse.<br>**When:** ingresa una contraseña que no cumple los requisitos mínimos de seguridad, un correo inválido o un rol interno restringido.<br>**Then:** el sistema rechaza el registro e informa los criterios incumplidos. | EP-06 |
| US-027 | User Story | Iniciar sesión | Como usuario registrado, quiero autenticarme en el sistema, para acceder a mi panel personalizado. | **Scenario 1 (Happy Path):**<br>**Given:** la cuenta del usuario existe y se encuentra activa.<br>**When:** ingresa su correo electrónico y contraseña correctos.<br>**Then:** el sistema autentica al usuario, emite una sesión válida y habilita las funciones correspondientes a su rol.<br><br>**Scenario 2 (Unhappy Path — Credenciales incorrectas):**<br>**Given:** el usuario intenta autenticarse en la plataforma.<br>**When:** ingresa una contraseña errónea o un correo no registrado.<br>**Then:** el sistema deniega el acceso e informa que las credenciales son inválidas sin revelar qué campo falló.<br><br>**Scenario 3 (Unhappy Path — Cuenta bloqueada o inactiva):**<br>**Given:** la cuenta está suspendida o bloqueada temporalmente por intentos fallidos.<br>**When:** el usuario intenta iniciar sesión.<br>**Then:** el sistema rechaza el acceso e informa que la cuenta se encuentra restringida. | EP-06 |
| US-028 | User Story | Recuperar contraseña | Como usuario, quiero solicitar el restablecimiento de clave, para recuperar el acceso en caso de olvido. | **Scenario 1 (Happy Path):**<br>**Given:** el usuario tiene una cuenta activa registrada.<br>**When:** solicita el restablecimiento ingresando su correo registrado.<br>**Then:** el sistema genera un token temporal de un solo uso y envía el enlace seguro de recuperación.<br><br>**Scenario 2 (Unhappy Path — Correo no registrado):**<br>**Given:** el usuario solicita restablecer su contraseña.<br>**When:** ingresa un correo que no corresponde a ninguna cuenta.<br>**Then:** el sistema muestra una respuesta neutra por seguridad y no genera enlace de restablecimiento.<br><br>**Scenario 3 (Unhappy Path — Token expirado o inválido):**<br>**Given:** el usuario utiliza un enlace de recuperación expirado o ya consumido.<br>**When:** intenta registrar una nueva contraseña.<br>**Then:** el sistema rechaza el cambio e indica que debe solicitar un nuevo enlace. | EP-06 |
| US-029 | User Story | Gestionar roles de usuario | Como administrador, quiero asignar roles (propietario, contratista, operador), para restringir accesos. | **Scenario 1 (Happy Path):**<br>**Given:** existe un usuario registrado dentro de la organización y el solicitante tiene permisos administrativos.<br>**When:** asigna un rol válido al usuario.<br>**Then:** el sistema actualiza el rol y ajusta inmediatamente sus permisos de acceso a los módulos.<br><br>**Scenario 2 (Unhappy Path — Usuario sin autorización o rol inválido):**<br>**Given:** el solicitante no tiene permisos administrativos o indica un rol inexistente.<br>**When:** intenta modificar los permisos de un usuario.<br>**Then:** el sistema rechaza la operación por falta de autorización o rol inválido.<br><br>**Scenario 3 (Unhappy Path — Único propietario de la organización):**<br>**Given:** la organización cuenta con un único usuario con rol de propietario.<br>**When:** se intenta cambiar su rol a uno de menor privilegio.<br>**Then:** el sistema impide el cambio para no dejar la organización sin responsable. | EP-06 |
| US-030 | User Story | Actualizar perfil | Como usuario, quiero modificar mis datos personales, para mantener actualizada mi información. | **Scenario 1 (Happy Path):**<br>**Given:** el usuario mantiene una sesión autenticada activa.<br>**When:** actualiza sus datos personales y de contacto con valores válidos.<br>**Then:** el sistema guarda los cambios realizados en su perfil.<br><br>**Scenario 2 (Unhappy Path — Datos obligatorios vacíos o inválidos):**<br>**Given:** el usuario mantiene una sesión activa.<br>**When:** intenta guardar campos obligatorios vacíos o un formato de teléfono o documento inválido.<br>**Then:** el sistema rechaza la actualización y conserva los datos vigentes.<br><br>**Scenario 3 (Unhappy Path — Perfil de otro usuario):**<br>**Given:** el usuario autenticado intenta modificar los datos de perfil de un tercero.<br>**When:** envía la actualización sobre un identificador ajeno.<br>**Then:** el sistema deniega la operación por falta de autorización. | EP-06 |
| EP-07 | Epic | Mantenimiento preventivo y correctivo | Controlar los programas de mantenimiento, reparaciones y la hoja de vida técnica de los equipos. | El sistema programa mantenimientos preventivos, registra reparaciones, mantiene la hoja de vida técnica y gestiona reportes de averías en obra. | — |
| US-031 | User Story | Programar mantenimientos preventivos | Como propietario, quiero agendar alertas periódicas por horas uso, para prevenir fallas mayores. | **Scenario 1 (Happy Path):**<br>**Given:** la maquinaria acumula horas de trabajo registradas.<br>**When:** el acumulado alcanza el umbral configurado o el propietario programa un mantenimiento preventivo en fechas libres.<br>**Then:** el sistema emite la alerta de mantenimiento preventivo y reserva el periodo programado.<br><br>**Scenario 2 (Unhappy Path — Umbral o fecha inválida):**<br>**Given:** el propietario configura o programa un mantenimiento preventivo.<br>**When:** ingresa un umbral menor o igual a cero, o una fecha anterior a la actual.<br>**Then:** el sistema rechaza la programación e informa los datos inválidos.<br><br>**Scenario 3 (Unhappy Path — Conflicto con reserva confirmada):**<br>**Given:** la maquinaria posee una reserva confirmada en el rango seleccionado.<br>**When:** el propietario intenta programar un mantenimiento preventivo en esas mismas fechas.<br>**Then:** el sistema advierte el conflicto de agenda e impide superponer ambos periodos. | EP-07 |
| US-032 | User Story | Registrar orden de reparación | Como técnico, quiero ingresar los detalles de reparaciones efectuadas, para mantener la ficha técnica del equipo. | **Scenario 1 (Happy Path):**<br>**Given:** una maquinaria cuenta con una orden de mantenimiento en ejecución.<br>**When:** el técnico registra la descripción de los trabajos realizados, repuestos y costo válido.<br>**Then:** el sistema anexa la reparación al historial técnico de la máquina y actualiza el estado de la orden.<br><br>**Scenario 2 (Unhappy Path — Costo negativo o detalle omitido):**<br>**Given:** existe una orden de mantenimiento abierta.<br>**When:** el técnico omite la descripción técnica o ingresa un costo negativo.<br>**Then:** el sistema rechaza el registro e informa los errores de validación.<br><br>**Scenario 3 (Unhappy Path — Orden ya cerrada o cancelada):**<br>**Given:** la orden de mantenimiento ya se encuentra completada o cancelada.<br>**When:** el técnico intenta registrar reparaciones adicionales sobre la misma orden.<br>**Then:** el sistema impide la modificación por tratarse de una orden cerrada. | EP-07 |
| US-033 | User Story | Consultar historial mecánico | Como contratista, quiero ver el registro de mantenimientos de un equipo, para validar su estado antes de rentarlo. | **Scenario 1 (Happy Path):**<br>**Given:** una maquinaria publicada en el catálogo cuenta con intervenciones técnicas registradas.<br>**When:** el contratista solicita su historial mecánico.<br>**Then:** el sistema muestra cronológicamente las revisiones preventivas, reparaciones correctivas y sus fechas.<br><br>**Scenario 2 (Unhappy Path — Equipo sin historial previo):**<br>**Given:** una maquinaria activa no registra mantenimientos realizados hasta la fecha.<br>**When:** el contratista consulta su historial mecánico.<br>**Then:** el sistema informa que el equipo aún no cuenta con intervenciones registradas.<br><br>**Scenario 3 (Unhappy Path — Maquinaria inexistente o inactiva):**<br>**Given:** el identificador de maquinaria no existe o corresponde a un equipo dado de baja.<br>**When:** el usuario consulta su historial.<br>**Then:** el sistema informa que la ficha técnica solicitada no está disponible. | EP-07 |
| US-034 | User Story | Reportar avería en obra | Como contratista, quiero reportar una falla mecánica durante el uso, para solicitar soporte urgente. | **Scenario 1 (Happy Path):**<br>**Given:** existe un alquiler en estado activo asignado al contratista.<br>**When:** el contratista envía un reporte de avería con descripción de la falla y nivel de severidad válido.<br>**Then:** el sistema registra la incidencia, actualiza el estado operativo si la falla es crítica y notifica de inmediato al propietario.<br><br>**Scenario 2 (Unhappy Path — Alquiler no activo):**<br>**Given:** la reserva está pendiente, rechazada, cancelada o ya completada.<br>**When:** el contratista intenta reportar una avería asociada a dicha reserva.<br>**Then:** el sistema rechaza el reporte e informa que solo admite reportes sobre alquileres en ejecución.<br><br>**Scenario 3 (Unhappy Path — Descripción vacía):**<br>**Given:** existe un alquiler activo.<br>**When:** el contratista envía un reporte sin detallar la falla ocurrida.<br>**Then:** el sistema rechaza el registro e indica que la descripción de la avería es obligatoria. | EP-07 |
| EP-08 | Epic | Operaciones de campo y seguimiento | Monitorear el estado físico de la maquinaria mediante los registros de entrega, devolución y lecturas. | El sistema garantiza la trazabilidad de la maquinaria desde su entrega en obra hasta su devolución y eventual reemplazo por falla. | — |
| US-035 | User Story | Registrar check-in de entrega | Como operador, quiero registrar el estado inicial del equipo al entregarlo en obra, para evitar disputas por daños. | **Scenario 1 (Happy Path):**<br>**Given:** existe una reserva confirmada lista para iniciar servicio.<br>**When:** el operador registra la lectura inicial válida del horómetro, observaciones y evidencias de entrega.<br>**Then:** el sistema genera el registro de entrega digital (check-in) y cambia el estado del alquiler a en curso.<br><br>**Scenario 2 (Unhappy Path — Horómetro inicial inconsistente):**<br>**Given:** la maquinaria posee un horómetro acumulado previo registrado en el sistema.<br>**When:** el operador ingresa un horómetro inicial negativo o menor al último valor registrado.<br>**Then:** el sistema rechaza el check-in e informa la inconsistencia en la lectura.<br><br>**Scenario 3 (Unhappy Path — Reserva no confirmada o entrega duplicada):**<br>**Given:** la reserva no se encuentra confirmada o ya registra un check-in previo.<br>**When:** el operador intenta registrar la entrega.<br>**Then:** el sistema impide la operación por estado incompatible de la reserva. | EP-08 |
| US-036 | User Story | Registrar check-out de devolución | Como operador, quiero registrar el estado del equipo al ser devuelto, para verificar su condición final. | **Scenario 1 (Happy Path):**<br>**Given:** existe una operación de alquiler en curso.<br>**When:** el operador registra la lectura final válida del horómetro (mayor o igual al inicial) y las evidencias de retorno.<br>**Then:** el sistema cierra la recepción (check-out), actualiza el horómetro acumulado y habilita la liquidación final.<br><br>**Scenario 2 (Unhappy Path — Horómetro final menor al inicial):**<br>**Given:** existe una operación en curso con horómetro inicial registrado.<br>**When:** el operador ingresa un horómetro final inferior al horómetro de entrega.<br>**Then:** el sistema rechaza el check-out e informa que la lectura final no puede ser menor a la inicial.<br><br>**Scenario 3 (Unhappy Path — Operación no iniciada o partes pendientes):**<br>**Given:** la operación aún no registra check-in o mantiene partes de horas pendientes de validación.<br>**When:** se intenta completar el cierre definitivo de devolución.<br>**Then:** el sistema bloquea el cierre hasta regularizar el estado o validar las horas pendientes. | EP-08 |
| US-037 | User Story | Reasignar equipo por falla | Como administrador, quiero asignar una máquina de reemplazo, para evitar detener los trabajos del cliente. | **Scenario 1 (Happy Path):**<br>**Given:** una maquinaria en alquiler activo presenta una avería y existe otro equipo equivalente disponible en el periodo restante.<br>**When:** el administrador asigna la maquinaria sustituta.<br>**Then:** el sistema traslada los días restantes del alquiler al equipo reemplazo, actualiza el estado del equipo averiado y notifica al contratista.<br><br>**Scenario 2 (Unhappy Path — Sin equipos disponibles para reemplazo):**<br>**Given:** un equipo en alquiler sufre una avería, pero no existe ninguna maquinaria disponible en las fechas restantes.<br>**When:** el administrador intenta realizar la reasignación.<br>**Then:** el sistema informa la falta de disponibilidad sustituta y ofrece opciones de reprogramación o cierre anticipado.<br><br>**Scenario 3 (Unhappy Path — Equipo sustituto ocupado o en mantenimiento):**<br>**Given:** el equipo seleccionado como reemplazo tiene una reserva confirmada o está en mantenimiento.<br>**When:** el administrador intenta asignarlo al alquiler afectado.<br>**Then:** el sistema rechaza la reasignación para evitar conflictos de disponibilidad. | EP-08 |
| EP-09 | Epic | Reportes y analítica de negocio | Proporcionar paneles e informes financieros y operativos sobre la flota de alquiler. | El sistema calcula métricas de utilización e ingresos, exporta reportes auditables y registra valoraciones del servicio. | — |
| US-038 | User Story | Consultar reporte de utilización | Como propietario, quiero visualizar el porcentaje de uso de mi flota, para identificar los equipos más rentables. | **Scenario 1 (Happy Path):**<br>**Given:** existen maquinarias y alquileres registrados dentro de un periodo válido.<br>**When:** el propietario consulta el reporte de utilización de flota.<br>**Then:** el sistema calcula y presenta el porcentaje de ocupación, horas acumuladas e ingresos por maquinaria.<br><br>**Scenario 2 (Unhappy Path — Periodo sin actividad):**<br>**Given:** no existen alquileres registrados en el rango de fechas consultado.<br>**When:** el propietario solicita el reporte de utilización.<br>**Then:** el sistema muestra los indicadores en cero e informa que no hay actividad registrada para dicho periodo.<br><br>**Scenario 3 (Unhappy Path — Rango temporal inválido):**<br>**Given:** el propietario consulta el reporte de utilización.<br>**When:** ingresa una fecha de fin anterior a la fecha de inicio.<br>**Then:** el sistema rechaza la consulta e informa que el intervalo de fechas es inválido. | EP-09 |
| US-039 | User Story | Exportar reportes en Excel/PDF | Como administrador, quiero descargar la lista de reservas y facturas, para realizar auditorías externas. | **Scenario 1 (Happy Path):**<br>**Given:** el administrador define criterios de consulta válidos que devuelven registros de reservas o facturas.<br>**When:** solicita exportar el reporte en formato Excel o PDF.<br>**Then:** el sistema genera y entrega el archivo descargable con los registros filtrados en el formato elegido.<br><br>**Scenario 2 (Unhappy Path — Consulta sin resultados):**<br>**Given:** los criterios definidos por el administrador no arrojan registros.<br>**When:** solicita exportar el reporte.<br>**Then:** el sistema informa que no existen datos para exportar y evita generar un documento vacío.<br><br>**Scenario 3 (Unhappy Path — Formato no soportado):**<br>**Given:** el administrador solicita una exportación de reporte.<br>**When:** indica un formato distinto a Excel o PDF.<br>**Then:** el sistema rechaza la solicitud e informa los formatos admitidos. | EP-09 |
| US-040 | User Story | Calificar servicio y maquinaria | Como contratista, quiero puntuar el desempeño del equipo rentado, para retroalimentar la calidad del servicio. | **Scenario 1 (Happy Path):**<br>**Given:** el alquiler se encuentra completado y aún no registra una calificación del contratista.<br>**When:** el contratista envía una puntuación entre 1 y 5 junto con un comentario válido.<br>**Then:** el sistema registra la valoración en el perfil de la maquinaria y actualiza su promedio.<br><br>**Scenario 2 (Unhappy Path — Alquiler no finalizado o calificación duplicada):**<br>**Given:** el alquiler está en curso o cancelado, o ya cuenta con una calificación previa del mismo contratista.<br>**When:** intenta registrar una valoración.<br>**Then:** el sistema rechaza la operación e informa que solo se admite una calificación por alquiler finalizado.<br><br>**Scenario 3 (Unhappy Path — Puntuación fuera de rango):**<br>**Given:** el alquiler está completado.<br>**When:** el contratista ingresa una puntuación menor a 1 o mayor a 5.<br>**Then:** el sistema rechaza la calificación e indica que el puntaje debe estar entre 1 y 5. | EP-09 |
| EP-10 | Epic | API RESTful de MaquiControl | Proporcionar servicios REST para que otros sistemas puedan consultar y gestionar información de MaquiControl. | La API valida solicitudes, aplica autenticación JWT y autorización por rol, devuelve respuestas JSON estructuradas y utiliza códigos HTTP estándar. | — |
| TS-001 | Technical Story | Consultar maquinarias mediante API | Como desarrollador, quiero consultar las maquinarias mediante `GET /api/machinery`, para integrar el inventario con otros sistemas. | **Scenario 1 (Happy Path — `200 OK` con resultados):**<br>**Given:** existen maquinarias activas registradas y el cliente incluye un token JWT válido.<br>**When:** ejecuta una petición `GET /api/machinery` con parámetros de filtro válidos.<br>**Then:** la API responde con código `200 OK` y una lista JSON de maquinarias.<br><br>**Scenario 2 (Happy Path — `200 OK` colección vacía):**<br>**Given:** el cliente está autenticado y no existen maquinarias que coincidan con el filtro enviado.<br>**When:** ejecuta `GET /api/machinery`.<br>**Then:** la API responde con código `200 OK` y una lista JSON vacía `[]`.<br><br>**Scenario 3 (Unhappy Path — `400 Bad Request` o `401 Unauthorized`):**<br>**Given:** el cliente envía parámetros con tipo de dato inválido o no incluye un token JWT válido.<br>**When:** ejecuta `GET /api/machinery`.<br>**Then:** la API responde con código `400 Bad Request` con detalle del error o `401 Unauthorized` por falta de autenticación. | EP-10 |
| TS-002 | Technical Story | Registrar reservas mediante API | Como desarrollador, quiero registrar reservas mediante `POST /api/reservations`, para permitir que otros sistemas creen reservas. | **Scenario 1 (Happy Path — `201 Created`):**<br>**Given:** el cliente autenticado envía datos válidos y no existe conflicto de fechas para la maquinaria.<br>**When:** ejecuta `POST /api/reservations`.<br>**Then:** la API persiste la reserva, responde con código `201 Created` y devuelve el recurso creado.<br><br>**Scenario 2 (Unhappy Path — `400 Bad Request`):**<br>**Given:** el cuerpo de la petición omite campos obligatorios o contiene un rango de fechas inválido.<br>**When:** ejecuta `POST /api/reservations`.<br>**Then:** la API rechaza la petición y responde con código `400 Bad Request` detallando los errores de validación.<br><br>**Scenario 3 (Unhappy Path — `404 Not Found` o `409 Conflict`):**<br>**Given:** la maquinaria indicada no existe, o ya posee una reserva superpuesta o está en mantenimiento.<br>**When:** ejecuta `POST /api/reservations`.<br>**Then:** la API responde con código `404 Not Found` si el equipo no existe o `409 Conflict` si existe conflicto de disponibilidad. | EP-10 |
| TS-003 | Technical Story | Validar conflictos de reservas en la API | Como desarrollador, quiero validar los conflictos de fechas en la API, para mantener la consistencia de la disponibilidad. | **Scenario 1 (Happy Path — `200 OK` / `201 Created` sin conflicto):**<br>**Given:** la maquinaria no registra reservas confirmadas ni mantenimientos superpuestos en el periodo solicitado.<br>**When:** el cliente consulta disponibilidad o envía `POST /api/reservations`.<br>**Then:** la API confirma disponibilidad (`200 OK`) o crea la reserva (`201 Created`).<br><br>**Scenario 2 (Unhappy Path — `409 Conflict`):**<br>**Given:** ya existe una reserva confirmada o un mantenimiento programado que se superpone con el periodo solicitado.<br>**When:** se envía una petición para reservar dicho periodo.<br>**Then:** la API rechaza la solicitud y responde con código `409 Conflict` detallando el solapamiento.<br><br>**Scenario 3 (Unhappy Path — `400 Bad Request` por intervalo inválido):**<br>**Given:** la petición incluye una fecha de fin anterior o igual a la fecha de inicio.<br>**When:** la API evalúa la disponibilidad.<br>**Then:** responde con código `400 Bad Request` indicando que el rango temporal es inválido. | EP-10 |
| TS-004 | Technical Story | Validar datos incorrectos en la API | Como desarrollador, quiero validar los datos recibidos por la API, para evitar registros incompletos o incorrectos. | **Scenario 1 (Happy Path — Carga válida):**<br>**Given:** la petición HTTP incluye un cuerpo JSON válido conforme al esquema del endpoint.<br>**When:** la API procesa la solicitud.<br>**Then:** supera la validación y devuelve la respuesta exitosa correspondiente (`200 OK` o `201 Created`).<br><br>**Scenario 2 (Unhappy Path — `400 Bad Request` por reglas de campo):**<br>**Given:** la solicitud contiene campos obligatorios nulos, vacíos, formatos erróneos o valores numéricos negativos.<br>**When:** la API valida la petición.<br>**Then:** responde con código `400 Bad Request` y un cuerpo estructurado detallando cada error encontrado.<br><br>**Scenario 3 (Unhappy Path — `400 Bad Request` por JSON mal formado):**<br>**Given:** la solicitud presenta sintaxis JSON inválida o tipos incompatibles.<br>**When:** la API intenta deserializar el cuerpo de la petición.<br>**Then:** responde con código `400 Bad Request` informando que el formato de entrada es inválido. | EP-10 |
| TS-005 | Technical Story | Autenticación basada en JWT | Como desarrollador, quiero asegurar los endpoints con JWT, para proteger las rutas privadas de la API. | **Scenario 1 (Happy Path — `200 OK` autorizado):**<br>**Given:** el cliente incluye en la cabecera `Authorization` un token JWT vigente, correctamente firmado y con el rol requerido.<br>**When:** envía una petición a un endpoint privado.<br>**Then:** la API verifica el token, autoriza el acceso y responde con el código de éxito correspondiente.<br><br>**Scenario 2 (Unhappy Path — `401 Unauthorized`):**<br>**Given:** el cliente envía una petición a una ruta privada sin token, con token expirado o con firma inválida.<br>**When:** la API evalúa la autenticación.<br>**Then:** rechaza la petición y responde con código `401 Unauthorized`.<br><br>**Scenario 3 (Unhappy Path — `403 Forbidden`):**<br>**Given:** el cliente envía un token JWT válido, pero su rol carece de permisos para la operación solicitada.<br>**When:** ejecuta la petición hacia el recurso restringido.<br>**Then:** la API deniega la operación y responde con código `403 Forbidden`. | EP-10 |
| TS-006 | Technical Story | Registro masivo de horómetros | Como desarrollador, quiero procesar lotes de lecturas mediante `POST /api/horometers/batch`, para permitir la sincronización móvil offline. | **Scenario 1 (Happy Path — `200 OK`):**<br>**Given:** el cliente autenticado envía un lote de lecturas válidas de horómetro en orden cronológico y sin valores decrecientes.<br>**When:** ejecuta `POST /api/horometers/batch`.<br>**Then:** la API actualiza las lecturas en el sistema y responde con código `200 OK` y el resumen del lote.<br><br>**Scenario 2 (Unhappy Path — `400 Bad Request` o `422 Unprocessable Entity`):**<br>**Given:** el lote contiene lecturas negativas o menores al último horómetro registrado para una maquinaria.<br>**When:** ejecuta `POST /api/horometers/batch`.<br>**Then:** la API rechaza las lecturas inconsistentes y responde con `400 Bad Request` o `422 Unprocessable Entity` detallando los registros rechazados.<br><br>**Scenario 3 (Unhappy Path — Lote vacío o sin token):**<br>**Given:** la lista enviada está vacía o el cliente omite el token JWT requerido.<br>**When:** ejecuta `POST /api/horometers/batch`.<br>**Then:** la API responde con `400 Bad Request` o `401 Unauthorized` según corresponda. | EP-10 |
| TS-007 | Technical Story | Endpoint para facturación fiscal | Como desarrollador, quiero integrar la API con el WebService del PSE/SUNAT, para tramitar la emisión de facturas. | **Scenario 1 (Happy Path — `200 OK`):**<br>**Given:** el cliente autenticado envía una solicitud de facturación con RUC válido, alquiler liquidado y horas validadas.<br>**When:** ejecuta `POST /api/invoices/issue`.<br>**Then:** la API envía el documento al PSE/SUNAT y responde con código `200 OK` junto al CDR firmado.<br><br>**Scenario 2 (Unhappy Path — `400 Bad Request` o `422 Unprocessable Entity`):**<br>**Given:** la solicitud incluye un RUC inválido, horas sin validar o corresponde a un alquiler que ya cuenta con factura emitida.<br>**When:** ejecuta `POST /api/invoices/issue`.<br>**Then:** la API rechaza la operación y responde con código `400 Bad Request` o `422 Unprocessable Entity`.<br><br>**Scenario 3 (Unhappy Path — `502 Bad Gateway` / `503 Service Unavailable`):**<br>**Given:** los datos de facturación son válidos, pero el servicio externo del PSE/SUNAT no responde o devuelve error técnico.<br>**When:** ejecuta `POST /api/invoices/issue`.<br>**Then:** la API registra la falla de integración externa y responde con código `502 Bad Gateway` o `503 Service Unavailable`. | EP-10 |
| TS-008 | Technical Story | Webhooks de eventos de reserva | Como desarrollador, quiero notificar eventos vía Webhook, para mantener sincronizados sistemas externos. | **Scenario 1 (Happy Path — Entrega `2xx`):**<br>**Given:** existe un endpoint externo suscrito y activo para eventos de reserva.<br>**When:** una reserva cambia de estado en el sistema.<br>**Then:** la API ejecuta un callback `HTTP POST` con la carga JSON firmada del evento y registra la entrega exitosa tras recibir respuesta `2xx`.<br><br>**Scenario 2 (Unhappy Path — Error o timeout del receptor):**<br>**Given:** el endpoint suscrito responde con código `4xx`/`5xx` o excede el tiempo máximo de respuesta.<br>**When:** la API intenta entregar la notificación del evento.<br>**Then:** registra el fallo de entrega y programa reintentos sin afectar el cambio de estado de la reserva.<br><br>**Scenario 3 (Unhappy Path — Suscripción inválida o inactiva):**<br>**Given:** se registra una URL no válida o un endpoint acumula el máximo de fallos consecutivos.<br>**When:** se valida o dispara el webhook.<br>**Then:** la API rechaza el registro con `400 Bad Request` o deshabilita temporalmente la suscripción inactiva. | EP-10 |
| EP-11 | Epic | Gestión de suscripciones y pagos | Permitir que los propietarios contraten, paguen y administren su plan de suscripción a MaquiControl. | El sistema gestiona los planes disponibles, el procesamiento de pagos mediante proveedor externo, las renovaciones y el cumplimiento estricto de los límites de flota. | — |
| US-041 | User Story | Consultar planes de suscripción | Como propietario, quiero ver los planes de suscripción disponibles (Essential, Pro), para elegir el que se ajuste al tamaño de mi flota. | **Scenario 1 (Happy Path):**<br>**Given:** existen planes de suscripción configurados en la plataforma y el propietario está autenticado.<br>**When:** consulta los planes disponibles.<br>**Then:** el sistema muestra el nombre, precio, beneficios y límite de maquinarias de cada plan.<br><br>**Scenario 2 (Unhappy Path — Usuario sin rol de propietario o catálogo no disponible):**<br>**Given:** el usuario solicitante no tiene rol de propietario o no existen planes activos configurados.<br>**When:** consulta los planes de suscripción.<br>**Then:** el sistema deniega el acceso por rol o informa que no hay planes disponibles en ese momento. | EP-11 |
| US-042 | User Story | Contratar un plan de suscripción | Como propietario, quiero seleccionar y pagar un plan de suscripción mediante el proveedor de pagos, para habilitar la gestión de mi flota en MaquiControl. | **Scenario 1 (Happy Path):**<br>**Given:** el propietario selecciona un plan disponible y no posee una suscripción activa vigente para el mismo plan.<br>**When:** completa un pago aprobado a través del proveedor de pagos externo (sandbox).<br>**Then:** el sistema activa la suscripción, registra la transacción y la vincula a la organización del propietario.<br><br>**Scenario 2 (Unhappy Path — Pago rechazado o cancelado):**<br>**Given:** el propietario selecciona un plan e inicia el pago.<br>**When:** el proveedor de pagos rechaza el cobro o cancela la transacción.<br>**Then:** el sistema mantiene la suscripción inactiva, registra el intento fallido e informa que debe reintentar el pago.<br><br>**Scenario 3 (Unhappy Path — Suscripción activa duplicada):**<br>**Given:** el propietario ya cuenta con una suscripción activa vigente.<br>**When:** intenta contratar una segunda suscripción paralela del mismo plan.<br>**Then:** el sistema impide duplicar la suscripción activa e informa el estado de su plan actual. | EP-11 |
| US-043 | User Story | Renovar suscripción | Como propietario, quiero que mi suscripción se renueve automáticamente al vencer el periodo contratado, para mantener el acceso sin interrupciones. | **Scenario 1 (Happy Path):**<br>**Given:** la suscripción activa alcanza su fecha de renovación.<br>**When:** el proveedor de pagos aprueba el cobro automático de renovación.<br>**Then:** el sistema extiende la fecha de vencimiento de la suscripción por el nuevo periodo y registra el pago.<br><br>**Scenario 2 (Unhappy Path — Cobro automático rechazado):**<br>**Given:** la suscripción alcanza su fecha de vencimiento.<br>**When:** el proveedor de pagos rechaza el cobro por tarjeta expirada o fondos insuficientes.<br>**Then:** el sistema marca la suscripción como vencida o en mora, notifica al propietario y restringe nuevas altas de maquinaria.<br><br>**Scenario 3 (Unhappy Path — Suscripción cancelada previamente):**<br>**Given:** la suscripción se encuentra en estado cancelada por decisión previa del propietario.<br>**When:** llega el fin del periodo pagado.<br>**Then:** el sistema no ejecuta el cobro automático y finaliza la vigencia de la suscripción. | EP-11 |
| US-044 | User Story | Consultar estado de la suscripción | Como propietario, quiero consultar el estado y el historial de pagos de mi suscripción, para verificar mi situación con la plataforma. | **Scenario 1 (Happy Path):**<br>**Given:** el propietario tiene una suscripción registrada en la plataforma.<br>**When:** consulta el estado de su suscripción.<br>**Then:** el sistema muestra el plan vigente, el estado, la fecha de vencimiento, la cantidad de maquinarias registradas frente al límite y el historial de pagos.<br><br>**Scenario 2 (Unhappy Path — Sin suscripción registrada):**<br>**Given:** el propietario aún no contrata ningún plan de suscripción.<br>**When:** consulta el estado de su suscripción.<br>**Then:** el sistema informa que no cuenta con un plan activo e indica los planes disponibles para contratación. | EP-11 |
| US-045 | User Story | Bloquear registro de maquinaria al superar el límite del plan | Como sistema, quiero impedir que un propietario registre más maquinarias que las permitidas por su plan, para hacer cumplir los límites comerciales de la suscripción. | **Scenario 1 (Happy Path — Dentro del límite):**<br>**Given:** el propietario cuenta con una suscripción activa y su cantidad de maquinarias activas es menor al límite del plan.<br>**When:** registra una maquinaria adicional con datos válidos.<br>**Then:** el sistema permite el registro de la maquinaria en el inventario.<br><br>**Scenario 2 (Unhappy Path — Límite de flota alcanzado):**<br>**Given:** el propietario alcanza el límite máximo de maquinarias permitidas por su plan vigente.<br>**When:** intenta registrar una maquinaria adicional.<br>**Then:** el sistema rechaza el registro e informa que debe actualizar su plan de suscripción.<br><br>**Scenario 3 (Unhappy Path — Suscripción vencida o inexistente):**<br>**Given:** el propietario carece de una suscripción activa o su suscripción se encuentra vencida.<br>**When:** intenta registrar una maquinaria.<br>**Then:** el sistema bloquea el registro e informa que requiere una suscripción activa. | EP-11 |

## 3.2. Impact Mapping

El Impact Mapping de MaquiControl permite relacionar los objetivos de negocio con los comportamientos esperados de los User Personas, los entregables necesarios para provocar dichos impactos y las User Stories asociadas.

Se definieron tres Business Goals orientados a reducir conflictos de reservas, mejorar la trazabilidad de los alquileres y mantener actualizado el estado de mantenimiento de la maquinaria.

Los principales actores considerados son Luis Herrera, representante del segmento de propietarios y administradores de maquinaria, y Renzo Huamán, representante del segmento de contratistas y responsables de obra.

![Impact Mapping - MaquiControl](assets/impact-mapping-maquicontrol.png)

## 3.3. Product Backlog

El Product Backlog reúne y prioriza las 45 User Stories y las 8 Technical Stories definidas en la sección 3.1. Los identificadores, títulos y descripciones mantienen trazabilidad directa con las historias y sus criterios de aceptación.

| Orden | User Story ID | Título | Descripción | Story Points |
| :---: | :---: | :--- | :--- | :---: |
| 1 | **US-001** | Registrar maquinaria | Como propietario de una empresa de alquiler, quiero registrar una maquinaria con sus características, para mantener actualizado el inventario. | 2 |
| 2 | **US-002** | Consultar disponibilidad | Como administrador, quiero consultar la disponibilidad de una maquinaria por fecha, para evitar reservas duplicadas. | 2 |
| 3 | **US-003** | Gestionar mantenimiento | Como propietario, quiero actualizar el estado de mantenimiento de una maquinaria, para evitar que sea reservada cuando no está operativa. | 3 |
| 4 | **US-004** | Crear una reserva | Como contratista, quiero reservar una maquinaria disponible, para utilizarla en mi obra durante el periodo requerido. | 3 |
| 5 | **US-005** | Evitar reservas duplicadas | Como administrador, quiero evitar reservas que se superpongan, para garantizar la disponibilidad correcta de la maquinaria. | 3 |
| 6 | **US-006** | Cancelar una reserva | Como administrador, quiero cancelar una reserva, para liberar la maquinaria cuando ya no sea necesaria. | 2 |
| 7 | **US-007** | Consultar catálogo de maquinaria | Como contratista, quiero consultar el catálogo de maquinarias, para elegir el equipo adecuado para mi obra. | 1 |
| 8 | **US-008** | Consultar tarifas | Como contratista, quiero consultar las tarifas de alquiler, para calcular el presupuesto de mi obra. | 1 |
| 9 | **US-009** | Consultar reservas por obra | Como contratista, quiero consultar las reservas asociadas a mi obra, para organizar el uso de las maquinarias contratadas. | 2 |
| 10 | **US-010** | Registrar horas trabajadas | Como administrador, quiero registrar las horas trabajadas por cada maquinaria, para calcular correctamente el costo del servicio. | 3 |
| 11 | **US-011** | Validar horas trabajadas | Como propietario, quiero validar las horas registradas, para asegurar que los cobros se basen en información correcta. | 3 |
| 12 | **US-012** | Generar resumen de facturación | Como propietario, quiero obtener un resumen de facturación, para controlar los ingresos generados por los alquileres. | 3 |
| 13 | **US-013** | Mostrar propuesta de valor | Como visitante, quiero conocer la propuesta de valor de MaquiControl, para identificar cómo puede ayudar a mi empresa. | 1 |
| 14 | **US-014** | Mostrar información por segmento | Como visitante, quiero consultar información relacionada con mi tipo de negocio, para determinar si MaquiControl se adapta a mis necesidades. | 1 |
| 15 | **US-015** | Solicitar contacto o demostración | Como visitante, quiero enviar una solicitud de contacto, para obtener más información sobre MaquiControl. | 1 |
| 16 | **US-016** | Editar datos de maquinaria | Como propietario, quiero modificar los datos técnicos de un equipo, para mantener la información actualizada. | 2 |
| 17 | **US-017** | Dar de baja maquinaria | Como propietario, quiero desactivar una maquinaria fuera de servicio, para retirarla del inventario activo. | 1 |
| 18 | **US-018** | Modificar fechas de reserva | Como contratista, quiero solicitar la extensión de una reserva activa, para continuar mis trabajos en obra. | 3 |
| 19 | **US-019** | Aprobar o rechazar reservas | Como administrador, quiero revisar las solicitudes pendientes de alquiler, para confirmar o rechazar contratos. | 2 |
| 20 | **US-020** | Filtrar maquinaria por categoría | Como contratista, quiero filtrar equipos por tipo de máquina, para agilizar la búsqueda de equipos específicos. | 1 |
| 21 | **US-021** | Buscar maquinaria por ubicación | Como contratista, quiero buscar equipos según su ubicación, para reducir costos de flete. | 2 |
| 22 | **US-022** | Emitir comprobante de pago | Como propietario, quiero generar comprobantes electrónicos, para cumplir con los requisitos fiscales. | 3 |
| 23 | **US-023** | Aplicar penalizaciones por mora | Como propietario, quiero aplicar cargos por entrega tardía, para compensar retrasos no acordados. | 2 |
| 24 | **US-024** | Calculadora de ahorro / ROI | Como visitante, quiero simular mi ahorro operativo según el tamaño de mi flota, para evaluar la compra del SaaS. | 2 |
| 25 | **US-025** | Chat de soporte comercial | Como visitante, quiero enviar preguntas directas en la Landing Page, para resolver dudas antes de registrarme. | 2 |
| 26 | **US-026** | Registrar cuenta de usuario | Como usuario nuevo, quiero crear una cuenta en el sistema, para acceder a las funciones del software. | 2 |
| 27 | **US-027** | Iniciar sesión | Como usuario registrado, quiero autenticarme en el sistema, para acceder a mi panel personalizado. | 2 |
| 28 | **US-028** | Recuperar contraseña | Como usuario, quiero solicitar el restablecimiento de clave, para recuperar el acceso en caso de olvido. | 2 |
| 29 | **US-029** | Gestionar roles de usuario | Como administrador, quiero asignar roles de propietario, contratista u operador, para restringir los accesos correspondientes. | 2 |
| 30 | **US-030** | Actualizar perfil | Como usuario, quiero modificar mis datos personales, para mantener actualizada mi información. | 1 |
| 31 | **US-031** | Programar mantenimientos preventivos | Como propietario, quiero agendar alertas periódicas por horas de uso, para prevenir fallas mayores. | 3 |
| 32 | **US-032** | Registrar orden de reparación | Como técnico, quiero ingresar los detalles de las reparaciones efectuadas, para mantener la ficha técnica del equipo. | 2 |
| 33 | **US-033** | Consultar historial mecánico | Como contratista, quiero consultar el registro de mantenimientos de un equipo, para validar su estado antes de alquilarlo. | 2 |
| 34 | **US-034** | Reportar avería en obra | Como contratista, quiero reportar una falla mecánica durante el uso, para solicitar soporte urgente. | 2 |
| 35 | **US-035** | Registrar check-in de entrega | Como operador, quiero registrar el estado inicial del equipo al entregarlo en obra, para evitar disputas por daños. | 2 |
| 36 | **US-036** | Registrar check-out de devolución | Como operador, quiero registrar el estado del equipo al ser devuelto, para verificar su condición final. | 2 |
| 37 | **US-037** | Reasignar equipo por falla | Como administrador, quiero asignar una máquina de reemplazo, para evitar detener los trabajos del cliente. | 3 |
| 38 | **US-038** | Consultar reporte de utilización | Como propietario, quiero visualizar el porcentaje de uso de mi flota, para identificar los equipos más rentables. | 2 |
| 39 | **US-039** | Exportar reportes en Excel/PDF | Como administrador, quiero descargar la lista de reservas y facturas, para realizar auditorías externas. | 2 |
| 40 | **US-040** | Calificar servicio y maquinaria | Como contratista, quiero puntuar el desempeño del equipo alquilado, para retroalimentar la calidad del servicio. | 1 |
| 41 | **TS-001** | Consultar maquinarias mediante API | Como desarrollador, quiero consultar las maquinarias mediante `GET /api/machinery`, para integrar el inventario con otros sistemas. | 2 |
| 42 | **TS-002** | Registrar reservas mediante API | Como desarrollador, quiero registrar reservas mediante `POST /api/reservations`, para permitir que otros sistemas creen reservas. | 3 |
| 43 | **TS-003** | Validar conflictos de reservas en la API | Como desarrollador, quiero validar los conflictos de fechas en la API, para mantener la consistencia de la disponibilidad. | 3 |
| 44 | **TS-004** | Validar datos incorrectos en la API | Como desarrollador, quiero validar los datos recibidos por la API, para evitar registros incompletos o incorrectos. | 2 |
| 45 | **TS-005** | Autenticación basada en JWT | Como desarrollador, quiero asegurar los endpoints con JWT, para proteger las rutas privadas de la API. | 3 |
| 46 | **TS-006** | Registro masivo de horómetros | Como desarrollador, quiero procesar lotes de lecturas mediante `POST /api/horometers/batch`, para permitir la sincronización móvil. | 3 |
| 47 | **TS-007** | Endpoint para facturación fiscal | Como desarrollador, quiero integrar la API con el servicio del PSE/SUNAT, para tramitar la emisión de facturas. | 3 |
| 48 | **TS-008** | Webhooks de eventos de reserva | Como desarrollador, quiero notificar eventos mediante webhooks, para mantener sincronizados los sistemas externos. | 3 |
| 49 | **US-041** | Consultar planes de suscripción | Como propietario, quiero ver los planes de suscripción disponibles (Essential, Pro), para elegir el que se ajuste al tamaño de mi flota. | 1 |
| 50 | **US-042** | Contratar un plan de suscripción | Como propietario, quiero seleccionar y pagar un plan de suscripción mediante el proveedor de pagos, para habilitar la gestión de mi flota en MaquiControl. | 3 |
| 51 | **US-043** | Renovar suscripción | Como propietario, quiero que mi suscripción se renueve automáticamente al vencer el periodo contratado, para mantener el acceso sin interrupciones. | 3 |
| 52 | **US-044** | Consultar estado de la suscripción | Como propietario, quiero consultar el estado y el historial de pagos de mi suscripción, para verificar mi situación con la plataforma. | 2 |
| 53 | **US-045** | Bloquear registro de maquinaria al superar el límite del plan | Como sistema, quiero impedir que un propietario registre más maquinarias que las permitidas por su plan, para hacer cumplir los límites comerciales de la suscripción. | 2 |
# Capítulo IV: Product Design

## 4.1. Style Guidelines

En esta sección se presentan las principales decisiones visuales y de estilo utilizadas en MaquiControl con el objetivo de mantener una experiencia consistente entre la Landing Page y la Web Application.

Se definen criterios relacionados con identidad visual, paleta de colores, tipografía, jerarquía visual, componentes, espaciado y comportamiento responsive. Estas decisiones permiten establecer una base común para el diseño y desarrollo de las interfaces del producto digital.

### 4.1.1. General Style Guidelines

La identidad visual de MaquiControl busca transmitir una imagen profesional, tecnológica y orientada a la gestión de maquinaria.

La interfaz utiliza principalmente una paleta oscura acompañada de elementos en color naranja para resaltar acciones importantes y componentes interactivos.

Los principales colores utilizados son:

#### Color Palette

MaquiControl utiliza una paleta de colores de alto contraste que combina superficies oscuras con un color naranja de acento para destacar acciones importantes.

| Uso | Vista | Código HEX |
|---|---|---|
| Background | ![#0F1115](https://img.shields.io/badge/Color-0F1115?style=flat&color=0F1115) | `#0F1115` |
| Surface | ![#171A20](https://img.shields.io/badge/Color-171A20?style=flat&color=171A20) | `#171A20` |
| Secondary Surface | ![#1F232B](https://img.shields.io/badge/Color-1F232B?style=flat&color=1F232B) | `#1F232B` |
| Primary Text | ![#F5F5F5](https://img.shields.io/badge/Color-F5F5F5?style=flat&color=F5F5F5) | `#F5F5F5` |
| Secondary Text | ![#A8ADB8](https://img.shields.io/badge/Color-A8ADB8?style=flat&color=A8ADB8) | `#A8ADB8` |
| Primary Accent | ![#F59E0B](https://img.shields.io/badge/Color-F59E0B?style=flat&color=F59E0B) | `#F59E0B` |
| Secondary Accent | ![#D97706](https://img.shields.io/badge/Color-D97706?style=flat&color=D97706) | `#D97706` |
| Borders | ![#2A2F38](https://img.shields.io/badge/Color-2A2F38?style=flat&color=2A2F38) | `#2A2F38` |

#### Typography
La tipografía principal utilizada es `Inter`, con fuentes alternativas Arial, Helvetica y sans-serif.

La jerarquía visual se establece mediante diferentes tamaños y pesos tipográficos, utilizando títulos grandes para comunicar la propuesta de valor y textos secundarios con menor contraste para información complementaria.

También se mantienen criterios consistentes de diseño como:

| Elemento | Tipografía | Peso aproximado | Aplicación |
|---|---|---|---|
| Main Headings | Inter | Bold / 700 | Hero y títulos principales |
| Section Headings | Inter | Bold / 700 | Títulos de secciones |
| Card Titles | Inter | Semi Bold / 600 | Beneficios, perfiles y pasos |
| Body Text | Inter | Regular / 400 | Descripciones y contenido |
| Buttons | Inter | Semi Bold / 600 | Call to Action |
| Navigation | Inter | Regular / 400-500 | Enlaces de navegación |

La jerarquía tipográfica se mantiene mediante variaciones de tamaño y peso, permitiendo distinguir claramente títulos, subtítulos, textos descriptivos y acciones.

### 4.1.2. Web Style Guidelines

La Landing Page de MaquiControl aplica un sistema visual consistente a sus principales componentes.

#### Typography

La interfaz utiliza la familia tipográfica:

`Inter, Arial, Helvetica, sans-serif`

Los títulos utilizan pesos elevados y tamaños responsivos mediante la función CSS `clamp()`, permitiendo adaptar su tamaño según el ancho de la pantalla.

#### Buttons

Los botones mantienen una altura y espaciado consistente y utilizan bordes redondeados.

Se emplean principalmente los siguientes estilos:

- **Primary Button:** fondo naranja (`#f59e0b`) y texto oscuro.
- **Secondary Button:** fondo transparente, texto claro y borde oscuro.
- **Outline Button:** fondo transparente con borde visible.

Los botones incluyen estados `hover` que modifican ligeramente el color o la posición del componente.

#### Cards

Las tarjetas se utilizan para organizar beneficios, segmentos, pasos del proceso y planes de suscripción.

Estas utilizan:

- Fondo `#171a20`.
- Bordes `#2a2f38`.
- Bordes redondeados.
- Espaciado interno amplio.
- Texto principal claro y contenido secundario en tonos grises.

#### Responsive Design

La Landing Page adapta sus layouts mediante CSS responsive.

En pantallas grandes se utilizan estructuras de múltiples columnas para beneficios, segmentos, pasos y planes.

En pantallas pequeñas estas estructuras se reorganizan verticalmente para facilitar la lectura y la interacción.

#### Accessibility

Los enlaces y botones incorporan estilos `focus-visible` para facilitar la navegación mediante teclado.

Cuando un elemento recibe foco, se utiliza un contorno de color naranja:

css
`outline: 3px solid var(--accent);`
`outline-offset: 4px;`

## 4.2. Information Architecture

La arquitectura de información de MaquiControl se encuentra orientada a organizar de manera clara y progresiva la información relacionada con la gestión y alquiler de maquinaria. La estructura de la Landing Page presenta inicialmente la propuesta de valor de la solución y posteriormente desarrolla sus principales beneficios, segmentos objetivo, funcionamiento y planes, facilitando que los usuarios comprendan progresivamente la propuesta antes de realizar una acción.

### 4.2.1. Organization Systems

La información de la Landing Page de MaquiControl se organiza mediante una estructura secuencial y jerárquica.

El contenido se presenta desde información general hacia información más específica, permitiendo que el visitante comprenda progresivamente la propuesta de valor de la plataforma.

La organización principal es la siguiente:

1. Header y navegación.
2. Presentación principal de MaquiControl.
3. Beneficios principales.
4. Identificación de perfiles de usuario.
5. Explicación del funcionamiento de la plataforma.
6. Propuesta de valor y trazabilidad.
7. Call to Action final.
8. Footer.

Además, la información relacionada se agrupa mediante tarjetas, especialmente en las secciones de beneficios, perfiles y pasos del proceso.

### 4.2.2. Labeling Systems

El sistema de etiquetado utiliza textos breves y directos que permiten identificar claramente cada sección y acción de la Landing Page.

Entre las principales etiquetas utilizadas se encuentran:

- Inicio
- Beneficios
- Cómo funciona
- Nosotros
- Gestionar mi flota
- Buscar maquinaria
- Soy propietario
- Necesito maquinaria
- Consulta
- Coordina
- Controla
- Comenzar ahora

Las etiquetas utilizan lenguaje relacionado directamente con las necesidades de los usuarios y con las principales acciones disponibles en MaquiControl.

### 4.2.3. SEO Tags and Meta Tags

La Landing Page de MaquiControl incorpora etiquetas HTML orientadas a mejorar la identificación del sitio por los motores de búsqueda y proporcionar información básica sobre el contenido de la página.

En el elemento `<head>` se han implementado las siguientes etiquetas:

- **Title:** `MaquiControl | Machinery Rental Management`
- **Description:** describe a MaquiControl como una plataforma para la gestión de flotas, reservas, disponibilidad y mantenimiento de maquinaria.
- **Keywords:** incluye términos relacionados con alquiler de maquinaria, gestión de flotas, maquinaria pesada, alquiler de equipos, mantenimiento y MaquiControl.
- **Author:** identifica a `AndesHeavyTech` como autor del sitio.

Además, se incluyen etiquetas técnicas necesarias para una correcta visualización:

- `charset="UTF-8"` para la codificación de caracteres.
- `viewport` para adaptar correctamente la página a dispositivos móviles.

La configuración implementada en la Landing Page es la siguiente:


`<meta charset="UTF-8">`

`<meta name="viewport"
      content="width=device-width, initial-scale=1.0">`

`<meta name="description"
      content="MaquiControl helps machinery rental businesses manage fleets, reservations, availability and maintenance from one platform.">`

`<meta name="keywords"
      content="machinery rental, fleet management, heavy machinery, equipment rental, maintenance, MaquiControl">`

`<meta name="author"
      content="AndesHeavyTech">`

`<title>MaquiControl | Machinery Rental Management</title>`


### 4.2.4. Searching Systems

La Landing Page de MaquiControl no incorpora un sistema de búsqueda interno.

El acceso a funciones de búsqueda de maquinaria se realiza mediante llamadas a la acción como "Buscar maquinaria" y "Necesito maquinaria", las cuales están orientadas a dirigir al usuario hacia la Web Application.

El sistema de búsqueda detallado forma parte de la funcionalidad de la Web Application y no de la Landing Page.

### 4.2.5. Navigation Systems

La Landing Page utiliza una navegación principalmente lineal y mediante anclas internas.

En la versión Desktop, el header incluye accesos a:

- Inicio
- Beneficios
- Cómo funciona
- Nosotros

Además, se incluye el botón "Ir a la plataforma" como acceso principal hacia la aplicación.

En la versión Mobile, la navegación se simplifica mediante un menú compacto, permitiendo mantener la interfaz limpia en pantallas pequeñas.

La navegación también se complementa con diferentes Call to Action distribuidos a lo largo de la página, como:

- Gestionar mi flota.
- Buscar maquinaria.
- Soy propietario.
- Necesito maquinaria.
- Comenzar ahora.

Estas acciones permiten dirigir al usuario hacia la experiencia correspondiente según su perfil.

## 4.3. Landing Page UI Design

En esta sección se presenta el diseño de la Landing Page de MaquiControl, desarrollado a partir de los lineamientos visuales definidos previamente y de las necesidades de los segmentos objetivo.

El diseño busca comunicar de forma clara la propuesta de valor de MaquiControl, presentar sus principales beneficios y orientar a los visitantes hacia las acciones correspondientes según su perfil.

Para validar la estructura y apariencia de la interfaz, se elaboraron wireframes y mock-ups en versiones Desktop y Mobile, permitiendo representar tanto la organización inicial de los contenidos como la propuesta visual de alta fidelidad.

### 4.3.1. Landing Page Wireframes

En esta sección se presentan los wireframes de la Landing Page de MaquiControl.
Estos diseños representan la estructura inicial de la interfaz, la distribución de los principales componentes y la jerarquía de información antes de aplicar los estilos visuales definitivos.

Los wireframes consideran las principales secciones de la Landing Page:

- Header y navegación principal.
- Hero Section.
- Beneficios de MaquiControl.
- Segmentos objetivo.
- Sección "Cómo funciona".
- Propuesta de valor.
- Planes de suscripción.
- Call to Action final.
- Footer.

Asimismo, se consideran versiones adaptadas para diferentes tamaños de pantalla, principalmente Desktop y Mobile.

![wireframeDesktop](assets/Wireframe-Desktop1440.png)

![wiereframeMobile](assets/Wireframe-Mobile390.png)


### 4.3.2. Landing Page Mock-ups

En esta sección se presentan los mockups de alta fidelidad de la Landing Page de MaquiControl.

Los mockups aplican la identidad visual definida previamente, incluyendo colores, tipografía, componentes, botones, tarjetas, iconografía y distribución responsive.

La interfaz final está compuesta por las siguientes secciones:

- Header.
- Hero Section.
- Benefits Section.
- Target Segments Section.
- How It Works Section.
- Value Proposition.
- Pricing Section.
- Final Call to Action.
- Footer.

Los diseños contemplan versiones Desktop y Mobile con el objetivo de mantener una experiencia consistente en diferentes dispositivos.

![Mockup-Desktop1440](assets/Mockup-Desktop1440.png)
![Mockup-Mobile390](assets/Mockup-Mobile390.png)

## 4.4. Web Applications UX/UI Design

En esta sección se presenta el proceso de diseño UX/UI de la Web Application de MaquiControl.

El diseño fue desarrollado tomando como referencia las necesidades identificadas durante la etapa de investigación, los User Personas, las User Stories y los principales procesos definidos para la plataforma.

Para representar progresivamente la experiencia de usuario se elaboraron wireframes, wireflow diagrams, mock-ups y user flow diagrams. Estos artefactos permiten visualizar la estructura de las interfaces, la relación entre las diferentes vistas y los recorridos que realizan los usuarios para completar sus principales tareas dentro de MaquiControl.

#### Web Application Information Architecture

La arquitectura de información organiza la experiencia en cuatro áreas: acceso público, herramientas para propietarios o administradores, herramientas para contratistas o responsables de obra y elementos compartidos. Esta separación prioriza las tareas de cada segmento y evita presentar funciones administrativas a usuarios que solo necesitan buscar, reservar y hacer seguimiento a una maquinaria.

![MaquiControl Web Application Information Architecture](assets/information-architecture.png)

### 4.4.1. Web Applications Wireframes

En esta sección se presentan los wireframes de la Web Application de MaquiControl. Estos diseños de baja fidelidad permiten representar la estructura, distribución y jerarquía de los principales elementos de la interfaz antes de aplicar los estilos visuales definitivos.

Los wireframes muestran las principales vistas y funcionalidades de la aplicación, considerando las necesidades de los segmentos objetivo identificados durante la etapa de investigación. Asimismo, permiten validar la ubicación de componentes, navegación entre vistas y organización de la información antes de desarrollar los mock-ups de alta fidelidad.

A continuación, se presentan los wireframes correspondientes a las principales vistas de la Web Application de MaquiControl.

![Web-Application-Wireframe](assets/web_applications_wireframes.png)


### 4.4.2. Web Applications Wireflow Diagrams

Los Wireflow Diagrams permiten representar la relación entre los wireframes y las acciones que conectan las diferentes vistas de la Web Application de MaquiControl.

Estos diagramas muestran cómo el usuario puede desplazarse entre las interfaces para completar determinadas tareas, combinando la representación visual de las pantallas con las conexiones que describen el flujo de navegación.

Los wireflows permiten validar la continuidad de la experiencia y detectar posibles problemas de navegación antes de la implementación de la aplicación.

A continuación, se presentan los principales Wireflow Diagrams de MaquiControl.
![Web-Application-Wireflow](assets/web_applications_wireflows.png)

### 4.4.3. Web Applications Mock-ups

Los mock-ups presentan la propuesta visual de alta fidelidad de la Web Application de MaquiControl.

A diferencia de los wireframes, estas interfaces incorporan la identidad visual definida en las Style Guidelines, incluyendo colores, tipografía, iconografía, componentes, botones, tarjetas, estados visuales y jerarquías de información.

Los mock-ups permiten representar de manera más cercana la apariencia final de la aplicación y sirven como referencia visual para la etapa de implementación.

A continuación, se presentan los mock-ups correspondientes a las principales vistas de la Web Application de MaquiControl.
![Web-Application-Mock-Ups](assets/webapplicationsmockups.png)

#### Responsive Web Application Evidence

La adaptación responsive se verificó sobre una misma vista de dashboard operativo para conservar la jerarquía, el contenido y las acciones principales en todos los dispositivos. Los cambios responden al espacio disponible y no eliminan información necesaria para completar las tareas.

| Tamaño | Estructura y navegación | Adaptación principal |
| :--- | :--- | :--- |
| Desktop, desde 1025 px | Barra lateral completa, cuatro indicadores por fila y contenido en dos columnas. | Aprovecha el ancho para visualizar inventario, calendario y alertas simultáneamente. |
| Tablet, entre 768 y 1024 px | Barra lateral compacta, indicadores en dos columnas y contenido principal apilado. | Conserva acceso permanente a los módulos reduciendo la densidad horizontal. |
| Mobile, hasta 600 px | Navegación inferior, contenido en una columna y acción principal a ancho completo. | Prioriza interacción táctil, lectura vertical y estados visibles sin depender de *hover*. |

![Dashboard responsive en Desktop](assets/responsive-web-app-desktop.png)

![Dashboard responsive en Tablet](assets/responsive-web-app-tablet.png)

![Dashboard responsive en Mobile](assets/responsive-web-app-mobile.png)

### 4.4.4. Web Applications User Flow Diagrams

Los User Flow Diagrams representan los recorridos que realizan los usuarios para completar las principales tareas dentro de la Web Application de MaquiControl. Fueron definidos tomando como referencia las User Stories y las necesidades identificadas para los User Personas.

Cada flujo documenta el camino exitoso y también las decisiones, validaciones, estados vacíos, conflictos, cancelaciones y mecanismos de recuperación relevantes. De esta manera, la navegación no se limita al *happy path* y permite anticipar la respuesta de la interfaz ante datos inválidos, indisponibilidad o errores de persistencia.

| Flujo | Objetivo principal | Alternativas y errores cubiertos |
| :--- | :--- | :--- |
| UF-01 | Acceder a la plataforma | Campos inválidos, credenciales incorrectas, cuenta inactiva, recuperación y reintento. |
| UF-02 | Registrar maquinaria | Datos incompletos, equipo duplicado, cancelación y error de guardado. |
| UF-03 | Programar mantenimiento | Datos inválidos, conflicto con reserva, cambio de fecha y fallo de persistencia. |
| UF-04 | Revisar solicitud de alquiler | Rechazo, indisponibilidad, alternativa y conflicto concurrente. |
| UF-05 | Buscar y reservar maquinaria | Sin resultados, modificación de filtros, conflicto de fechas, autenticación y fallo de registro. |
| UF-06 | Liquidar servicio | Lecturas inválidas, borrador, rechazo de horas y discrepancia del importe. |

#### UF-01: Acceder a la plataforma

![User Flow para acceder a la plataforma](assets/uf-01-access-platform.png)

#### UF-02: Registrar maquinaria

![User Flow para registrar maquinaria](assets/uf-02-register-machinery.png)

#### UF-03: Programar mantenimiento

![User Flow para programar mantenimiento](assets/uf-03-schedule-maintenance.png)

#### UF-04: Revisar solicitud de alquiler

![User Flow para revisar una solicitud de alquiler](assets/uf-04-review-rental-request.png)

#### UF-05: Buscar y reservar maquinaria

![User Flow para buscar y reservar maquinaria](assets/uf-05-search-and-book.png)

#### UF-06: Liquidar servicio

![User Flow para liquidar un servicio](assets/uf-06-settle-service.png)

## 4.5. Web Applications Prototyping
En esta sección se presenta el prototipo interactivo de la Web Application de MaquiControl, desarrollado a partir de los mock-ups y User Flow Diagrams definidos previamente.

El prototipo permite simular la navegación entre las principales vistas de la aplicación y validar la secuencia de interacción que siguen los usuarios para completar sus tareas principales. Las conexiones entre pantallas fueron definidas considerando los recorridos planteados en los User Flows y el sistema de navegación establecido para la aplicación.

Se consideraron las principales funcionalidades de MaquiControl, como el acceso a la plataforma, visualización del dashboard, consulta y gestión de maquinaria, reservas, mantenimiento, disponibilidad y seguimiento de servicios.

A continuación, se presenta una captura del prototipo en funcionamiento y el enlace al video de demostración, donde se muestran los principales flujos de navegación e interacción de la aplicación.
![Web Application Prototype](assets/web-application-prototype.png)
**Video:** [MaquiControl Web Application Prototype](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202416147_upc_edu_pe/IQDTToyT3z0WS4p91D9YPA8hAZ7EcCttmB3Q_ULdJAyTY0Q?e=SnpDhm&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

## 4.6. Domain-Driven Software Architecture

En esta sección se presenta la arquitectura de software de MaquiControl desde una perspectiva orientada al dominio.

La propuesta arquitectónica toma como referencia los procesos de negocio identificados previamente, el Ubiquitous Language, el Big Picture Event Storming y los principales requisitos funcionales de la plataforma.

A partir de estos elementos se identifican los principales límites del dominio, las responsabilidades del sistema y las relaciones entre los diferentes componentes que conforman la solución.

La arquitectura se documenta mediante Design-Level Event Storming y diagramas C4 a nivel de Context, Container y Component.
### 4.6.1. Design-Level Event Storming

En esta sección se presenta el Design-Level Event Storming de MaquiControl, desarrollado a partir del Big Picture Event Storming realizado previamente.

El objetivo de esta etapa es profundizar en el dominio del problema e identificar los principales Bounded Contexts, Aggregates, Commands, Domain Events, Policies, Queries y Read Models de la solución. Las políticas expresan reglas reactivas con la estructura evento ocurrido, política aplicada y comando desencadenado.

La sesión se realizó en equipo tomando como punto de partida los eventos del Big Picture. Para cada Bounded Context se ubicaron los Domain Events en orden temporal, se identificó el actor y el Command que origina cada evento, se agruparon los Commands en el Aggregate que valida sus reglas de negocio y se definieron las Policies que reaccionan a eventos propios o de otros Bounded Contexts. Finalmente se definieron los Read Models que cada actor necesita consultar y se marcaron como hotspots los riesgos pendientes. Los modelos se contrastaron con la implementación de la aplicación web para que los Aggregates, estados y reglas coincidan con el código.

Cada diagrama se lee de izquierda a derecha como una línea de tiempo y cada fila representa un flujo. El actor se ubica debajo del Command que ejecuta, el Command actúa sobre el Aggregate y el Aggregate publica un Domain Event. Cuando el sistema debe reaccionar, una Policy escucha ese evento y ejecuta automáticamente el siguiente Command, y así sucesivamente hasta que el flujo termina. El último paso de cada flujo es un Command que modifica un Aggregate sin publicar un nuevo evento, porque ya no hay ninguna reacción pendiente. Las cadenas pueden continuar en otro Bounded Context (por ejemplo, Maintenance Started dispara Change Machinery Status en Fleet Management); en ese caso el nombre del contexto aparece entre paréntesis. Los eventos en color claro provienen de otro Bounded Context, los Read Models indican la query que los consulta y el Aggregate del que se obtienen, y los recuadros de reglas de negocio resumen las invariantes de cada Aggregate.

A partir del análisis realizado se identificaron los siguientes Bounded Contexts principales: Fleet Management, Rental Management, Maintenance Management y Operations Management como core; Profiles Management, Subscription Management y Billing Management como soporte; e Identity & Access Management como genérico.

#### Fleet Management Bounded Context

Este Bounded Context concentra la gestión de la maquinaria y de sus categorías. El propietario de flota ejecuta los comandos Register Machinery, Update Machinery, Change Machinery Status y Delete Machinery sobre el agregado Machinery, y Create Category, Rename Category y Delete Category sobre el agregado Category. Las reglas exigen datos técnicos obligatorios, tarifa por hora no negativa, categorías con nombre único que no se pueden eliminar si tienen maquinaria, y no permiten eliminar maquinaria con alquileres activos. Sus políticas ejecutan Change Machinery Status a partir de eventos propios y de otros contextos: dejan la maquinaria disponible al registrarse, la marcan como reservada cuando Rental Management confirma una reserva, la liberan cuando se cancela y la pasan a mantenimiento mientras Maintenance Management la atiende. Los read models Machinery Catalog, Machinery Availability y Category Catalog informan al contratista y al propietario.

![Fleet Management Design-Level Event Storming](assets/fleet-management-design-level.png)
#### Rental Management Bounded Context

Este Bounded Context gestiona las solicitudes y reservas de maquinaria. El contratista ejecuta Request Rental y Cancel Reservation, y el propietario de flota ejecuta Confirm Reservation o Reject Reservation sobre una solicitud pendiente. Su agregado Rental controla el periodo de alquiler, evita reservas superpuestas sobre la misma maquinaria, solo permite las transiciones REQUESTED, CONFIRMED, IN_PROGRESS y COMPLETED, y registra el motivo cuando una reserva termina como REJECTED o CANCELLED. Los comandos Start Rental y Complete Rental no tienen actor humano: los ejecutan las políticas que reaccionan a Operations Management cuando la operación inicia (Operation Started) y cuando termina (Operation Completed). Los read models Pending Rental Requests y My Reservations informan al propietario y al contratista, y el hotspot identificado es la posibilidad de solicitudes superpuestas antes de la confirmación.

![Rental Management Design-Level Event Storming](assets/rental-management-design-level.png)

#### Maintenance Management Bounded Context

Este Bounded Context agrupa la programación, ejecución y cierre de los mantenimientos, junto con el reporte de averías. El propietario de flota ejecuta Schedule Maintenance, Start Maintenance, Cancel Maintenance y Complete Maintenance, y el contratista ejecuta Report Breakdown desde la obra. Su agregado Maintenance exige descripción, tipo preventivo, correctivo o de inspección, costo no negativo, solo permite cancelar un mantenimiento que aún no empezó y registra la fecha de cierre al completarse. Sus políticas ejecutan Schedule Maintenance de forma automática: un mantenimiento correctivo cuando se reporta una avería y uno preventivo cuando las horas validadas en Operations Management alcanzan el umbral definido. Los read models Maintenance Schedule, Breakdown Reports y Maintenance History informan al propietario y al contratista.

![Maintenance Management Design-Level Event Storming](assets/maintenance-management-design-level.png)

#### Operations Management Bounded Context

Este Bounded Context representa la ejecución del servicio de una reserva confirmada. El operador ejecuta Start Operation y Record Worked Hours, y el propietario de flota ejecuta Validate Worked Hours o Reject Worked Hours sobre cada registro y, al final, Complete Operation. Su agregado Service Operation exige una reserva confirmada para iniciar, horas no negativas y que ningún registro quede pendiente antes de completar. Sus políticas habilitan la operación cuando Rental Management confirma una reserva, solicitan la validación o el rechazo de cada registro de horas y permiten completar la operación cuando no quedan registros pendientes. Los read models Service Operation Status y Worked Hours Summary informan al propietario y al operador, y el hotspot es la diferencia entre las horas registradas manualmente y el horómetro.

![Operations Management Design-Level Event Storming](assets/operations-management-design-level.png)

#### Profiles Management Bounded Context

Este Bounded Context gestiona el perfil de cada usuario y la organización a la que pertenece. Sus comandos son Create Profile, Update Profile, Create Organization y Update Organization. El agregado Profile exige nombres, documento e información de contacto válida, y la entidad Organization exige razón social, RUC y dirección. Cuando Identity & Access Management registra una nueva cuenta, su política solicita al usuario los datos del perfil, que este registra con Create Profile, y luego solicita los datos de la organización. Los read models Profile Details y Organization Details informan al usuario, y el hotspot es que el RUC todavía no se verifica contra SUNAT.

![Profiles Management Design-Level Event Storming](assets/profiles-management-design-level.png)

#### Subscription Management Bounded Context

Este Bounded Context gestiona la contratación, activación y cancelación de la suscripción de un propietario de flota. El propietario ejecuta Subscribe to Plan (Essential o Pro) y es redirigido a Mercado Pago Checkout Pro; al volver, la aplicación ejecuta Confirm Checkout, que registra el pago. Si el pago es aprobado, una política ejecuta Activate Subscription. El propietario puede ejecutar Cancel Subscription sobre una suscripción activa. Los estados de la suscripción son PENDING_PAYMENT, ACTIVE y CANCELLED, y los del pago siguen los de Mercado Pago (PENDING, IN_PROCESS, APPROVED, REJECTED y CANCELLED). El límite de maquinarias del plan se aplica en Fleet Management al registrar maquinaria. Los read models Plan Catalog, Subscription Status y Payment History informan al propietario.

![Subscription Management Design-Level Event Storming](assets/subscription-management-design-level.png)

#### Billing Management Bounded Context

Este Bounded Context concentra el cálculo del monto de alquiler, la emisión de comprobantes electrónicos ante SUNAT y la aplicación de penalidades por mora. Sus agregados son Invoice y Late Penalty, ambos referenciando el alquiler mediante su identificador. Calculate Rental Amount y Apply Late Penalty se ejecutan por políticas: el monto se calcula cuando Operations Management completa la operación (Operation Completed) y la penalidad se aplica cuando Rental Management completa un alquiler después de la fecha pactada. Issue Invoice lo ejecuta el propietario de flota desde la aplicación una vez calculado el monto. Los read models Invoice Details, Invoice History y Late Penalties informan al propietario y al contratista, y el hotspot es el rechazo o la demora de SUNAT.

![Billing Management Design-Level Event Storming](assets/billing-management-design-level.png)

#### Identity & Access Management Bounded Context

Este Bounded Context se encarga del registro, la autenticación y los roles de los usuarios de MaquiControl. El visitante ejecuta Sign Up indicando su correo, contraseña y su rol (propietario de flota, administrador de flota, contratista u operador; el rol de administrador del sistema no se puede elegir), y el usuario ejecuta Sign In y Sign Out. Como el rol se elige dentro de Sign Up, no existe un comando separado de asignación de roles. Su agregado User Account exige un correo válido y único, una credencial y un rol al registrarse, y solo permite iniciar sesión a cuentas activas. El evento User Signed Up es consumido por Profiles Management, que pide al usuario completar su perfil. El read model Current Session alimenta los guards de rutas, y el hotspot es que el token JWT debe expirar y descartarse en el cliente al cerrar sesión.

![Identity and Access Management Design-Level Event Storming](assets/identity-access-management-design-level.png)

#### Catálogo de comandos y trazabilidad

La siguiente tabla es la referencia única de los comandos de MaquiControl. Cada comando conserva el mismo nombre en el Design-Level Event Storming, en el diagrama de clases (clase `<Comando>Command` atendida por el `CommandService` del contexto), en el endpoint de los Web Services y en la Frontend Web Application (método del store y botón de la vista). Los comandos marcados como *Política* no tienen botón: los ejecuta el sistema al reaccionar a un evento. Cuando la columna Domain Event muestra *— (fin del flujo)*, el comando cierra su flujo en el Aggregate y no publica un evento, porque ningún otro paso reacciona a él.

| Bounded Context | Command | Actor | Domain Event | Endpoint (Web Services) | Frontend Web Application |
| --- | --- | --- | --- | --- | --- |
| Fleet Management | Register Machinery | Fleet Owner | Machinery Registered | `POST /api/v1/machinery` | `registerMachinery()` · botón *Register machinery* |
| Fleet Management | Update Machinery | Fleet Owner | — (fin del flujo) | `PUT /api/v1/machinery/{machineryId}` | `updateMachinery()` · botón *Save* |
| Fleet Management | Change Machinery Status | Fleet Owner / Política | — (fin del flujo) | `PATCH /api/v1/machinery/{machineryId}/status` | `changeMachineryStatus()` · selector de estado |
| Fleet Management | Delete Machinery | Fleet Owner | — (fin del flujo) | `DELETE /api/v1/machinery/{machineryId}` | `deleteMachinery()` · botón *Delete* |
| Fleet Management | Create Category | Fleet Owner | — (fin del flujo) | `POST /api/v1/categories` | `createCategory()` · botón *Create category* |
| Fleet Management | Rename Category | Fleet Owner | — (fin del flujo) | `PUT /api/v1/categories/{categoryId}` | `renameCategory()` · botón *Rename* |
| Fleet Management | Delete Category | Fleet Owner | — (fin del flujo) | `DELETE /api/v1/categories/{categoryId}` | `deleteCategory()` · botón *Delete* |
| Identity & Access Management | Sign Up | Visitor | User Signed Up | `POST /api/v1/authentication/sign-up` | `signUp()` · botón *Create account* |
| Identity & Access Management | Sign In | User | — (fin del flujo) | `POST /api/v1/authentication/sign-in` | `signIn()` · botón *Sign in* |
| Identity & Access Management | Sign Out | User | — (fin del flujo) | No aplica (el cliente descarta el token JWT) | `signOut()` · botón *Sign out* |
| Rental Management | Request Rental | Contractor | Rental Requested | `POST /api/v1/rentals` | `requestRental()` · botón *Request rental* |
| Rental Management | Confirm Reservation | Fleet Owner | Reservation Confirmed | `PATCH /api/v1/rentals/{rentalId}/status` (`CONFIRMED`) | `confirmReservation()` · botón *Confirm* |
| Rental Management | Reject Reservation | Fleet Owner | — (fin del flujo) | `PATCH /api/v1/rentals/{rentalId}/status` (`REJECTED`, motivo) | `rejectReservation()` · botón *Reject* |
| Rental Management | Cancel Reservation | Contractor | Reservation Cancelled | `PATCH /api/v1/rentals/{rentalId}/status` (`CANCELLED`, motivo) | `cancelReservation()` · botón *Cancel request* |
| Rental Management | Start Rental | Política | — (fin del flujo) | No aplica (reacciona a Operation Started) | Estado *In progress* en *My reservations* |
| Rental Management | Complete Rental | Política | Rental Completed | No aplica (reacciona a Operation Completed) | Estado *Completed* en *My reservations* |
| Maintenance Management | Schedule Maintenance | Fleet Owner / Política | — (fin del flujo) | `POST /api/v1/maintenances` | `scheduleMaintenance()` · botón *Schedule* |
| Maintenance Management | Start Maintenance | Fleet Owner | Maintenance Started | `PATCH /api/v1/maintenances/{maintenanceId}/status` (`IN_PROGRESS`) | `startMaintenance()` · botón *Start* |
| Maintenance Management | Cancel Maintenance | Fleet Owner | — (fin del flujo) | `PATCH /api/v1/maintenances/{maintenanceId}/status` (`CANCELLED`) | `cancelMaintenance()` · botón *Cancel* |
| Maintenance Management | Complete Maintenance | Fleet Owner | Maintenance Completed | `PATCH /api/v1/maintenances/{maintenanceId}/status` (`COMPLETED`, costo) | `completeMaintenance()` · botón *Complete* |
| Maintenance Management | Report Breakdown | Contractor | Breakdown Reported | `POST /api/v1/breakdown-reports` | `reportBreakdown()` · botón *Report breakdown* |
| Operations Management | Start Operation | Operator | Operation Started | `POST /api/v1/service-operations` | `startOperation()` · botón *Start operation* |
| Operations Management | Record Worked Hours | Operator | Worked Hours Recorded | `POST /api/v1/service-operations/{operationId}/worked-hours` | `recordWorkedHours()` · botón *Record* |
| Operations Management | Validate Worked Hours | Fleet Owner | Worked Hours Validated | `PATCH /api/v1/service-operations/{operationId}/worked-hours/{workedHoursId}/status` (`VALIDATED`) | `validateWorkedHours()` · botón *Validate* |
| Operations Management | Reject Worked Hours | Fleet Owner | — (fin del flujo) | `PATCH /api/v1/service-operations/{operationId}/worked-hours/{workedHoursId}/status` (`REJECTED`) | `rejectWorkedHours()` · botón *Reject* |
| Operations Management | Complete Operation | Fleet Owner | Operation Completed | `PATCH /api/v1/service-operations/{operationId}/status` (`COMPLETED`) | `completeOperation()` · botón *Complete operation* |
| Profiles Management | Create Profile | User (tras User Signed Up) | Profile Created | `POST /api/v1/profiles` | `createProfile()` · botón *Save profile* |
| Profiles Management | Update Profile | User | — (fin del flujo) | `PUT /api/v1/profiles/{profileId}` | `updateProfile()` · botón *Save profile* |
| Profiles Management | Create Organization | User | — (fin del flujo) | `POST /api/v1/organizations` | `createOrganization()` · botón *Save organization* |
| Profiles Management | Update Organization | User | — (fin del flujo) | `PUT /api/v1/organizations/{organizationId}` | `updateOrganization()` · botón *Save organization* |
| Subscription Management | Subscribe to Plan | Fleet Owner | Subscription Requested | `POST /api/v1/subscriptions` | `subscribeToPlan()` · botón *Subscribe* |
| Subscription Management | Confirm Checkout | Fleet Owner (retorno de Mercado Pago) | Subscription Payment Approved | `POST /api/v1/subscriptions/{subscriptionId}/payments` | `confirmCheckout()` · vista *Checkout result* |
| Subscription Management | Activate Subscription | Política | — (fin del flujo) | No aplica (reacciona a Subscription Payment Approved) | Estado *Active* en *My subscription* |
| Subscription Management | Cancel Subscription | Fleet Owner | — (fin del flujo) | `PATCH /api/v1/subscriptions/{subscriptionId}/status` (`CANCELLED`) | `cancelSubscription()` · botón *Cancel subscription* |
| Billing Management | Calculate Rental Amount | Política | Rental Amount Calculated | No aplica (reacciona a Operation Completed) | Monto visible en *Invoices* |
| Billing Management | Issue Invoice | Fleet Owner | — (fin del flujo) | `PATCH /api/v1/invoices/{invoiceId}/status` (`ISSUED`) | `issueInvoice()` · botón *Issue invoice* |
| Billing Management | Apply Late Penalty | Política | — (fin del flujo) | No aplica (reacciona a Rental Completed) | Penalidad visible en *Invoices* |

Las queries siguen la misma regla: cada read model del Event Storming corresponde a una clase `<Query>Query` atendida por el `QueryService` del contexto y a un endpoint `GET` del recurso correspondiente. Por ejemplo, las queries de Rental Management son:

| Query | Actor | Endpoint (Web Services) | Frontend Web Application |
| --- | --- | --- | --- |
| View My Reservations | Contractor | `GET /api/v1/rentals/my-reservations` | `loadRentals()` · vista *Reservations* |
| View Pending Requests | Fleet Owner | `GET /api/v1/rentals/pending-requests` | `loadRentals()` · contador *pending* |
| View Fleet Rentals | Fleet Owner | `GET /api/v1/rentals/fleet-rentals` | `loadRentals()` · vista *Reservations* |
| Check Machinery Availability | Contractor | `GET /api/v1/rentals/availability` | Validación en *Request rental* |
| Get Rental By Id | Participante | `GET /api/v1/rentals/{rentalId}` | Vista *Service operation* |

View Fleet Rentals se incorporó en el Sprint 3 para que el propietario vea todos los alquileres de sus maquinarias (confirmados, en curso, completados y cancelados) y no solo las solicitudes pendientes.

### 4.6.2. Software Architecture Context Diagram

El Software Architecture Context Diagram presenta a MaquiControl como el sistema central de la solución y define su frontera respecto a los actores humanos y a los sistemas externos que interactúan con la plataforma.

- **Fleet Administrator**: Utiliza MaquiControl para administrar el inventario de maquinaria pesada, programar y registrar tareas de mantenimiento preventivo y correctivo, evaluar solicitudes de alquiler y supervisar las operaciones en campo.
- **Contractor / Site Manager**: Utiliza la plataforma para consultar el catálogo de maquinaria disponible por categoría y ubicación, enviar solicitudes de alquiler, realizar seguimiento a sus reservas activas y verificar la ejecución de los servicios contratados.
- **SUNAT**: Sistema gubernamental tributario con el cual MaquiControl se comunica mediante HTTPS para la emisión, validación y control de comprobantes de pago electrónicos generados en la facturación de servicios.
- **Payment Provider (Mercado Pago)**: Plataforma externa (Checkout Pro, en modo sandbox durante el desarrollo) encargada del procesamiento seguro de cobros recurrentes y transacciones electrónicas asociadas a los planes de suscripción de las empresas cliente.

Este diagrama de nivel 1 del modelo C4 permite dimensionar el alcance funcional del ecosistema, estableciendo con claridad las fronteras del sistema sin profundizar en decisiones internas de tecnología o implementación.

![MaquiControl Software Architecture Context Diagram](assets/context.png)

### 4.6.3. Software Architecture Container Diagram

El Software Architecture Container Diagram detalla la arquitectura de alto nivel de MaquiControl, ilustrando las unidades de despliegue independientes (containers), las responsabilidades asignadas a cada una y los protocolos de comunicación utilizados.

La solución se compone de los siguientes containers principales:
- **Web Application (Azure Static Web Apps)**: Servicio de hospedaje estático con CDN y HTTPS, responsable de alojar y servir los paquetes compilados (HTML, JavaScript, CSS y assets) de la aplicación Angular hacia los navegadores cliente mediante HTTPS.
- **Single Page Application (Angular)**: Ejecuta la lógica de presentación e interactividad directamente en el navegador del usuario cliente. Proporciona una interfaz reactiva desarrollada con TypeScript, componentes basados en Angular y Angular Material, y un manejo reactivo de estado.
- **REST API (Spring Boot / Java)**: Container de backend que concentra la lógica de negocio, reglas de dominio y casos de uso organizados bajo principios de Domain-Driven Design (DDD). Expone servicios web RESTful seguros mediante HTTPS y serialización JSON. Desde el Sprint 3 se despliega en Azure App Service y persiste sus datos en Azure Database for MySQL.
- **Database (Relational Database)**: Almacena de forma estructurada y persistente las entidades de la plataforma (cuentas de usuario, perfiles, maquinaria, alquileres, órdenes de mantenimiento, partes operativos de servicio, facturas y suscripciones).

**Flujo de interacción y comunicaciones:**
1. Tanto el **Fleet Administrator** como el **Contractor / Site Manager** acceden inicialmente al **Web Application Server** a través de HTTPS para descargar los artefactos estáticos de la aplicación.
2. Una vez cargada en el navegador web, ambos usuarios interactúan de forma directa y continua con la **Single Page Application**, ejecutando allí sus operaciones cotidianas (búsqueda de flota, gestión de reservas, asignación de mantenimiento y registro de operaciones).
3. La **Single Page Application** se comunica con la **REST API** mediante peticiones asíncronas HTTPS/JSON para autenticar usuarios y coordinar las transacciones de negocio.
4. La **REST API** persiste y consulta los datos en la base de datos relacional mediante Spring Data JPA.
5. Finalmente, la **REST API** gestiona la integración externa con **SUNAT** para la emisión de comprobantes electrónicos y con **Mercado Pago** para la recaudación de suscripciones.

![MaquiControl Software Architecture Container Diagram](assets/container.png)

### 4.6.4. Software Architecture Components Diagrams

En esta sección se presentan los diagramas de componentes (Nivel 3 de C4 Model) de MaquiControl, desagregando internamente tanto la **Single Page Application (Frontend)** como la **REST API (Backend)** en sus capas y artefactos de código (componentes UI, almacenes de estado reactivo, modelos de dominio, servicios HTTP, controladores REST, servicios de aplicación y repositorios).

En los diagramas de componentes del frontend, la capa Presentation se divide en **Views**, que son las páginas con ruta propia, y **Components**, que son las piezas de interfaz que se muestran dentro de esas páginas. Los Bounded Contexts se presentan en este orden: primero los core (Fleet, Rental, Maintenance y Operations), luego los de soporte (Profiles, Subscription y Billing) y al final el genérico (Identity & Access Management).

#### Single Page Application Component Diagram

Presenta la descomposición de alto nivel de la Single Page Application en carpetas por Bounded Context, tal como está organizado el código fuente en `src/app`. Cada Bounded Context se divide en las capas `presentation`, `application`, `domain` e `infrastructure`:

- **fleet-management**: catálogo de maquinaria, formulario de maquinaria y gestión de categorías.
- **rental-management**: solicitud de alquiler y listado de reservas propias.
- **maintenance-management**: programación de mantenimientos y reporte de averías.
- **operations-management**: operación de servicio y registro y validación de horas trabajadas.
- **profiles-management**: perfil del usuario y organización.
- **subscription-management**: planes de suscripción y pago con Mercado Pago Checkout Pro (sandbox).
- **identity-access-management**: inicio de sesión, registro con rol de propietario de flota o contratista, guards de rutas por sesión y rol, e interceptor HTTP.
- **shared**: layout, selector de idioma, páginas compartidas y clases base de infraestructura (`BaseApi`, `BaseApiEndpoint`, `BaseAssembler`).

Todos los Bounded Contexts consumen la **REST API** mediante HTTPS y JSON bajo el prefijo `/api/v1`.

![MaquiControl Single Page Application Component Diagram](assets/spa-components.png)

#### Fleet Frontend Component Diagram

- **Presentation Layer**:
  - `MachineryList`: catálogo de maquinaria para propietarios y contratistas; permite eliminar maquinaria propia o solicitar su alquiler.
  - `MachineryForm`: registro y edición de maquinaria mediante `createMachinery()` y `updateMachinery()`.
  - `CategoryManagement`: creación, renombrado y eliminación de categorías, validando nombres únicos y categorías en uso.
- **Application Layer**:
  - `FleetManagementStore`: mantiene las señales `machinery()` y `categories()` y expone `loadMachinery()`, `createMachinery()`, `updateMachinery()`, `deleteMachinery()`, `changeMachineryStatus()` y las operaciones de categorías.
- **Domain Layer**:
  - `Machinery` (`isAvailable()`, `isInMaintenance()`, `withStatus()`), `Category`, los Value Objects `MachineryLocation` y `Money`, y el enum `MachineryStatus`.
- **Infrastructure Layer**:
  - `FleetManagementApi`, `MachineryApiEndpoint` y `CategoryApiEndpoint`: llamadas HTTP a `/api/v1/machinery` y `/api/v1/categories`, con sus assemblers.

![Fleet Frontend Component Diagram](assets/fleet-frontend-components.png)

#### Rental Frontend Component Diagram

- **Presentation Layer**:
  - `RentalRequestPage`: selección de fechas para alquilar una maquinaria disponible mediante `requestRental()`.
  - `ReservationList`: listado de las reservas del usuario, con confirmación y cancelación mediante `confirmReservation()` y `cancelReservation()`.
- **Application Layer**:
  - `RentalManagementStore`: expone `loadRentals()`, `requestRental()`, `confirmReservation()`, `cancelReservation()` y `hasOverlappingActiveRental()`.
- **Domain Layer**:
  - `Rental` (`calculateTotal()`, `isActive()`, `isPending()`), los Value Objects `RentalPeriod` y `Money`, y el enum `RentalStatus`.
- **Infrastructure Layer**:
  - `RentalManagementApi` y `RentalApiEndpoint`: llamadas HTTP a `/api/v1/rentals`, con `RentalAssembler`.

![Rental Frontend Component Diagram](assets/rental-frontend-components.png)

#### Maintenance Frontend Component Diagram

- **Presentation Layer**:
  - `MaintenanceSchedulePage`: programa, inicia y completa mantenimientos, y actualiza el estado de la maquinaria en Fleet Management.
  - `BreakdownReportForm`: reporte de averías mediante `reportBreakdown()`.
- **Application Layer**:
  - `MaintenanceManagementStore`: expone `loadMaintenances()`, `scheduleMaintenance()`, `startMaintenance()`, `completeMaintenance()` y `reportBreakdown()`.
- **Domain Layer**:
  - `Maintenance`, `BreakdownReport`, el Value Object `Money` y los enums `MaintenanceType`, `MaintenanceStatus` y `BreakdownSeverity`.
- **Infrastructure Layer**:
  - `MaintenanceManagementApi` y `MaintenanceApiEndpoint`: llamadas HTTP a `/api/v1/maintenances`, con `MaintenanceAssembler`.

![Maintenance Frontend Component Diagram](assets/maintenance-frontend-components.png)

#### Operations Frontend Component Diagram

- **Presentation Layer**:
  - `ServiceOperationPage`: inicia y completa la operación de servicio de un alquiler confirmado y valida las horas trabajadas.
  - `WorkedHoursForm`: captura las horas trabajadas de un día y las envía a la página.
- **Application Layer**:
  - `OperationsManagementStore`: expone `loadOperations()`, `startOperation()`, `recordWorkedHours()`, `validateWorkedHours()` y `completeOperation()`.
- **Domain Layer**:
  - `ServiceOperation` (`calculateTotalHours()`), `WorkedHours` (`isValidated()`) y los enums `OperationStatus` y `WorkedHoursStatus`.
- **Infrastructure Layer**:
  - `OperationsManagementApi` y `ServiceOperationApiEndpoint`: llamadas HTTP a `/api/v1/service-operations`, con `ServiceOperationAssembler`.

![Operations Frontend Component Diagram](assets/operations-frontend-components.png)

#### Profiles Frontend Component Diagram

- **Presentation Layer**:
  - `ProfilePage`: muestra y edita el perfil del usuario mediante `saveProfile()`.
  - `OrganizationForm`: registra la empresa del usuario mediante `saveOrganization()`.
- **Application Layer**:
  - `ProfilesManagementStore`: expone `loadProfiles()`, `loadOrganizations()`, `saveProfile()` y `saveOrganization()`.
- **Domain Layer**:
  - `Profile`, `Organization`, el Value Object `ContactInformation` y el enum `OrganizationType`.
- **Infrastructure Layer**:
  - `ProfilesManagementApi`, `ProfileApiEndpoint` y `OrganizationApiEndpoint`: llamadas HTTP a `/api/v1/profiles` y `/api/v1/organizations`, con sus assemblers.

![Profiles Frontend Component Diagram](assets/profiles-frontend-components.png)

#### Subscription Frontend Component Diagram

- **Presentation Layer**:
  - `Plans`: muestra los planes Essential y Pro a los propietarios de flota e inicia la suscripción mediante `subscribe()`.
  - `CheckoutResult`: recibe el retorno de Mercado Pago y confirma el pago mediante `confirmCheckout()`.
- **Application Layer**:
  - `SubscriptionManagementStore`: expone `loadPlans()`, `loadSubscriptions()`, `subscribe()` y `confirmCheckout()`.
- **Domain Layer**:
  - `Plan`, `Subscription` (`activate()`, `cancel()`, `isActive()`, `isPendingPayment()`), `Payment`, el Value Object `Money` y los enums `PlanCode`, `SubscriptionStatus` y `PaymentStatus`.
- **Infrastructure Layer**:
  - `SubscriptionManagementApi`, `PlanApiEndpoint`, `SubscriptionApiEndpoint` y `PaymentApiEndpoint`: llamadas HTTP a `/api/v1/plans`, `/api/v1/subscriptions` y `/api/v1/payments`.

![Subscription Frontend Component Diagram](assets/subscription-frontend-components.png)

#### Identity & Access Frontend Component Diagram

- **Presentation Layer**:
  - `SignInForm`: formulario de inicio de sesión que invoca `signIn()` del store.
  - `SignUpForm`: formulario de registro que permite elegir el rol de contratista o propietario de flota e invoca `signUp()`.
  - `AuthenticationSection`: muestra al usuario autenticado en la barra superior e invoca `signOut()`.
- **Application Layer**:
  - `IdentityAccessStore`: store basado en Angular Signals que mantiene la sesión y expone `signIn()`, `signUp()`, `signOut()`, `loadRoles()`, `hasRole()` y `hasAnyRole()`.
- **Domain Layer**:
  - `UserAccount`, `Role` y `Credential`, junto con los comandos `SignInCommand` y `SignUpCommand`.
- **Infrastructure Layer**:
  - `IdentityAccessApi`: expone `signIn()`, `signUp()`, `getRoles()` y `userAccountExists()`.
  - `SignInPort`: token de inyección que selecciona `FakeSignInApiEndpoint` o `SignInApiEndpoint` según el entorno.
  - `SignUpApiEndpoint` y `RoleApiEndpoint`: llamadas HTTP a `/api/v1/authentication/sign-up` y `/api/v1/roles`.
  - `identityAccessGuard`, `roleGuard` e `identityAccessInterceptor`: protegen las rutas por sesión y rol, y adjuntan la sesión a las solicitudes.

![Identity and Access Frontend Component Diagram](assets/identity-access-frontend-components.png)

#### Shared Frontend Component Diagram

- **Presentation Layer**:
  - `Layout`: estructura de la aplicación con barra superior, navegación según el rol, `router-outlet` y pie de página.
  - `LanguageSwitcher`: cambia el idioma entre inglés y español mediante `useLanguage()`.
  - `FooterContent`, `Home`, `PageNotFound` y `TermsOfService`: componentes y páginas compartidas.
- **Application Layer**:
  - `TranslatedTitleStrategy`: traduce el título del navegador en cada ruta.
- **Domain Layer**:
  - `BaseEntity`: contrato común de identificador para todas las entidades.
- **Infrastructure Layer**:
  - `BaseApi`, `BaseApiEndpoint` (`getAll()`, `getById()`, `create()`, `update()`, `delete()`) y `BaseAssembler`: clases base que reutilizan todos los Bounded Contexts.

![Shared Frontend Component Diagram](assets/shared-frontend-components.png)

#### REST API Component Diagrams

Los siguientes diagramas detallan la estructura interna de la REST API desarrollada en Spring Boot y Java. El primero es la vista general y solo muestra los Bounded Contexts, sin sus capas. Después, cada Bounded Context tiene su propio diagrama, que muestra sus cuatro capas (`interfaces`, `application`, `domain` e `infrastructure`) y los packages en que se divide cada capa, tal como están organizados en el código. Como el nivel de componentes todavía es una vista de alto nivel, estos diagramas muestran packages y no clases; las clases se detallan en los diagramas de clases de la sección 4.7. En todos los contextos los controladores de `interfaces.rest` envían comandos y queries a `application`, la implementación de los servicios ejecuta el comportamiento de los agregados de `domain` y los adaptadores de `infrastructure.persistence.jpa` implementan los repositorios del dominio.

#### API Application Component Diagram

Presenta la visión global de la REST API y la interconexión de sus ocho Bounded Contexts principales con la Single Page Application, la base de datos relacional y los sistemas externos:
- **Identity & Access Management**: Registro con rol, inicio de sesión con JWT, cuentas y roles mediante `/api/v1/authentication/*`, `/api/v1/user-accounts` y `/api/v1/roles`.
- **Profiles Management**: Gestión de datos de perfiles personales y empresas mediante `/api/v1/profiles/*` y `/api/v1/organizations/*`.
- **Fleet Management**: Administración de maquinaria, categorías, disponibilidad y tarifas horarias mediante `/api/v1/machinery/*` y `/api/v1/categories/*`.
- **Rental Management**: Gestión de solicitudes y reservas de alquiler mediante `/api/v1/rentals/*`.
- **Maintenance Management**: Programación de mantenimientos y reporte de averías mediante `/api/v1/maintenances/*` y `/api/v1/breakdown-reports/*`.
- **Operations Management**: Registro y validación de horas trabajadas y cierre de operaciones mediante `/api/v1/service-operations/*`.
- **Subscription Management**: Planes, suscripciones y pagos con Mercado Pago mediante `/api/v1/plans/*` y `/api/v1/subscriptions/*`.
- **Billing Management**: Cálculo del monto de alquiler, emisión de comprobantes electrónicos ante SUNAT y penalidades por mora mediante `/api/v1/invoices/*` y `/api/v1/late-penalties/*`.
- **Shared Kernel Bounded Context**: Clases transversales, Value Objects base y utilitarios compartidos.

![MaquiControl API Application Component Diagram](assets/c4-api-component-diagram.png)

#### Fleet Management Bounded Context Component Diagram

Muestra las capas y packages del Bounded Context de Fleet Management:
- `interfaces`: `rest` (controladores de `/api/v1/machinery` y `/api/v1/categories`, con los subpackages `resources` y `transform`), `acl` (facade que usan Rental y Maintenance para consultar dueño, estado y tarifa de la maquinaria).
- `application`: `commandservices` y `queryservices` (contratos de los servicios), `internal.commandservices` e `internal.queryservices` (sus implementaciones), `internal.eventhandlers` (reaccionan a los eventos de integración de Rental y Maintenance y envían Change Machinery Status) y `acl` (implementación del facade).
- `domain`: `model.aggregates` (`Machinery` y `Category`), `model.valueobjects`, `model.commands`, `model.queries`, `model.events` y `repositories`.
- `infrastructure`: `persistence.jpa` con `adapters`, `assemblers`, `entities` y `repositories`.

![Fleet Management Component Diagram](assets/c4-fleet-management-component-diagram.png)

#### Rental Management Bounded Context Component Diagram

Muestra las capas y packages del Bounded Context de Rental Management:
- `interfaces`: `rest` (controladores de `/api/v1/rentals`, con los subpackages `resources` y `transform`), `acl` (facade para leer los alquileres y saber quién participa en ellos) y `events` (eventos de integración Reservation Confirmed, Reservation Cancelled, Rental Started y Rental Completed).
- `application`: `commandservices` y `queryservices` (contratos de los servicios), `internal.commandservices` e `internal.queryservices` (sus implementaciones), `internal.eventhandlers` (traducen los eventos de dominio a eventos de integración y escuchan Operation Started y Operation Completed), `internal.policies` (Start Rental y Complete Rental), `internal.outboundservices.acl` (consulta la maquinaria en Fleet Management) y `acl`.
- `domain`: `model.aggregates` (`Rental`), `model.valueobjects`, `model.commands`, `model.queries`, `model.events` y `repositories`.
- `infrastructure`: `persistence.jpa` con `adapters`, `assemblers`, `entities` y `repositories`.

![Rental Management Component Diagram](assets/c4-rental-management-component-diagram.png)

#### Maintenance Management Bounded Context Component Diagram

Muestra las capas y packages del Bounded Context de Maintenance Management:
- `interfaces`: `rest` (controladores de `/api/v1/maintenances` y `/api/v1/breakdown-reports`, con los subpackages `resources` y `transform`) y `events` (eventos de integración Maintenance Started y Maintenance Completed).
- `application`: `commandservices` y `queryservices` (contratos de los servicios), `internal.commandservices` e `internal.queryservices` (sus implementaciones), `internal.eventhandlers` (traducen los eventos de dominio a eventos de integración y, ante Worked Hours Validated, programan el mantenimiento preventivo) e `internal.outboundservices.acl` (consulta Fleet Management, Rental Management y Operations Management).
- `domain`: `model.aggregates` (`Maintenance`), `model.entities` (`BreakdownReport`), `model.valueobjects`, `model.commands`, `model.queries`, `model.events` y `repositories`.
- `infrastructure`: `persistence.jpa` con `adapters`, `assemblers`, `entities` y `repositories`.

![Maintenance Management Component Diagram](assets/c4-maintenance-management-component-diagram.png)

#### Operations Management Bounded Context Component Diagram

Muestra las capas y packages del Bounded Context de Operations Management:
- `interfaces`: `rest` (controladores de `/api/v1/service-operations`, con los subpackages `resources` y `transform`), `acl` (facade para leer operaciones completadas y horas validadas) y `events` (eventos de integración Operation Started, Worked Hours Validated y Operation Completed).
- `application`: `commandservices` y `queryservices` (contratos de los servicios), `internal.commandservices` e `internal.queryservices` (sus implementaciones), `internal.eventhandlers` (publican los eventos de integración), `internal.outboundservices.acl` (consulta Rental Management y Fleet Management) y `acl`.
- `domain`: `model.aggregates` (`ServiceOperation`), `model.entities` (`WorkedHours`), `model.valueobjects`, `model.commands`, `model.queries`, `model.events` y `repositories`.
- `infrastructure`: `persistence.jpa` con `adapters`, `assemblers`, `entities` y `repositories`.

![Operations Management Component Diagram](assets/c4-operations-management-component-diagram.png)

#### Profiles Management Bounded Context Component Diagram

Muestra las capas y packages del Bounded Context de Profiles Management:
- `interfaces`: `rest` (controladores de `/api/v1/profiles` y `/api/v1/organizations`, con los subpackages `resources` y `transform`) y `acl` (facade para obtener el perfil de un usuario).
- `application`: `commandservices` y `queryservices` (contratos de los servicios), `internal.commandservices` e `internal.queryservices` (sus implementaciones), `internal.outboundservices.acl` (consulta la cuenta en Identity & Access Management) y `acl`.
- `domain`: `model.aggregates` (`Profile` y `Organization`), `model.valueobjects`, `model.commands`, `model.queries`, `model.events` y `repositories`.
- `infrastructure`: `persistence.jpa` con `adapters`, `assemblers`, `entities` y `repositories`.

![Profiles Management Component Diagram](assets/c4-profiles-management-component-diagram.png)

#### Identity & Access Management Bounded Context Component Diagram

Muestra las capas y packages del Bounded Context de Identity & Access Management:
- `interfaces`: `rest` (controladores de `/api/v1/authentication`, `/api/v1/user-accounts` y `/api/v1/roles`, con los subpackages `resources` y `transform`) y `acl` (facade para buscar cuentas y roles por correo).
- `application`: `commandservices` y `queryservices` (contratos de los servicios), `internal.commandservices` e `internal.queryservices` (sus implementaciones), `internal.eventhandlers` (crea los roles al iniciar), `internal.outboundservices` (contratos de `hashing` y `tokens`) y `acl`.
- `domain`: `model.aggregates` (`UserAccount`), `model.entities` (`Role`), `model.valueobjects`, `model.commands`, `model.queries`, `model.events` y `repositories`.
- `infrastructure`: `persistence.jpa` con `adapters`, `assemblers`, `entities` y `repositories`, `hashing.bcrypt` (BCrypt), `tokens.jwt` (JWT) y `authorization.sfs` (configuración de Spring Security y filtro del token).

![Identity and Access Management Component Diagram](assets/c4-identity-access-management-component-diagram.png)

#### Subscription Management Bounded Context Component Diagram

Muestra las capas y packages del Bounded Context de Subscription Management:
- `interfaces`: `rest` (controladores de `/api/v1/plans` y `/api/v1/subscriptions`, con los subpackages `resources` y `transform`) `acl` (facade para saber si hay una suscripción activa y leer el límite de maquinarias de su plan) y `events` (eventos de integración Subscription Activated y Subscription Cancelled).
- `application`: `commandservices` y `queryservices` (contratos de los servicios), `internal.commandservices` e `internal.queryservices` (sus implementaciones), `internal.eventhandlers` (traducen los eventos de dominio a eventos de integración), `internal.outboundservices.acl` (Anti-Corruption Layer frente a Mercado Pago Checkout Pro) y `acl`.
- `domain`: `model.aggregates` (`Subscription` y `SubscriptionPlan`), `model.entities` (`Payment`), `model.valueobjects`, `model.commands`, `model.queries`, `model.events` y `repositories`.
- `infrastructure`: `persistence.jpa` con `adapters`, `assemblers`, `entities` y `repositories` y `seeding` (crea los planes Essential y Pro al iniciar).

![Subscription Management Component Diagram](assets/c4-subscription-management-component-diagram.png)

#### Billing Management Bounded Context Component Diagram

Muestra las capas y packages del Bounded Context de Billing Management:
- `interfaces`: `rest` (controladores de `/api/v1/invoices` y `/api/v1/late-penalties`, con los subpackages `resources` y `transform`).
- `application`: `commandservices` y `queryservices` (contratos de los servicios), `internal.commandservices` e `internal.queryservices` (sus implementaciones), `internal.eventhandlers` (reaccionan a Operation Completed y Rental Completed) e `internal.outboundservices.acl` (consulta Rental Management y Fleet Management, y Anti-Corruption Layer para enviar comprobantes a SUNAT).
- `domain`: `model.aggregates` (`Invoice` y `LatePenalty`), `model.valueobjects`, `model.commands`, `model.queries`, `model.events` y `repositories`.
- `infrastructure`: `persistence.jpa` con `adapters`, `assemblers`, `entities` y `repositories`.

![Billing Management Component Diagram](assets/c4-billing-management-component-diagram.png)

## 4.7. Software Object-Oriented Design

El diseño orientado a objetos de MaquiControl representa las principales clases, interfaces, enumeraciones, atributos, operaciones y relaciones que conforman cada Bounded Context. Los modelos mantienen los límites definidos mediante Domain-Driven Design y evitan los tipos de datos primitivos en los atributos y parámetros del dominio. Cada identificador se modela como un Value Object propio (`MachineryId`, `RentalId`, `ProfileId`, entre otros), de modo que un agregado de otro contexto se referencia por su identificador tipado y no por un número sin significado, evitando el acoplamiento directo entre contextos. Los conceptos del dominio que antes se representaban como texto o números también se modelan como Value Objects que validan su propio formato, por ejemplo `EmailAddress`, `PhoneNumber`, `PersonName`, `DocumentNumber`, `TaxId`, `MachinerySpecification`, `HoursWorked`, `WorkShift`, `InvoiceNumber` y `MachineryLimit`. Los valores monetarios se modelan mediante el Value Object `Money`, que encapsula el importe y su moneda. Los tipos primitivos solo aparecen dentro de los Value Objects, que son los responsables de validarlos. Los identificadores de cada contexto se agrupan en el paquete `Identifiers` de su diagrama.

La capa de aplicación de cada contexto se divide en un `CommandService` y un `QueryService`. El `CommandService` tiene un método `handle` por cada comando del Design-Level Event Storming, y cada comando se modela como una clase propia agrupada en el paquete `Commands` (por ejemplo `RegisterMachineryCommand` o `RejectReservationCommand`). Del mismo modo, el `QueryService` atiende una clase por cada query de los read models, agrupadas en el paquete `Queries`. Así, los nombres del diagrama de clases coinciden uno a uno con el Catálogo de comandos de la sección 4.6.1 y con la implementación en Spring Boot.

Para reducir la complejidad, cada Bounded Context tiene primero un diagrama general con todas sus clases y, cuando tiene más de un agregado, un diagrama por cada agregado. El agregado es el límite de consistencia transaccional y también la unidad en que se programa, por lo que cada diagrama de agregado agrupa solo su raíz, sus entidades, sus Value Objects, los comandos y queries que lo usan y su repositorio. Los Bounded Contexts con un solo agregado (Rental, Maintenance, Operations, Profiles e Identity & Access Management) se presentan con su diagrama general, que corresponde a ese único agregado.

### 4.7.1. Class Diagrams

#### Fleet Management Bounded Context Class Diagram

El diagrama general de Fleet Management representa los agregados `Machinery` y `Category`. El agregado `Machinery` es responsable del registro, actualización, clasificación, ubicación, estado y disponibilidad de la maquinaria. También incluye los objetos de valor `MachineryLocation` y `Money`; este último representa la tarifa por hora mediante un importe y una moneda.

![Fleet Management Class Diagram](assets/fleet-management-class-diagram.png)

##### Machinery Aggregate Class Diagram

Agrupa la raíz `Machinery`, sus Value Objects (`MachinerySpecification`, `MachineryLocation`, `Money`), el estado `MachineryStatus`, los comandos Register Machinery, Update Machinery, Change Machinery Status y Delete Machinery, sus queries y `MachineryRepository`. La categoría se referencia solo por `CategoryId`.

![Fleet Management - Machinery Aggregate Class Diagram](assets/fleet-management-machinery-aggregate-class-diagram.png)

##### Category Aggregate Class Diagram

Agrupa la raíz `Category`, los Value Objects `CategoryCode` y `CategoryName`, los comandos Create Category, Rename Category y Delete Category, la query View Categories y `CategoryRepository`.

![Fleet Management - Category Aggregate Class Diagram](assets/fleet-management-category-aggregate-class-diagram.png)

#### Rental Management Bounded Context Class Diagram

El diagrama de Rental Management representa el agregado `Rental` y los objetos de valor `RentalPeriod` y `Money`. Este modelo administra las solicitudes de alquiler, confirmaciones, cancelaciones, fechas de reserva y estados del proceso, además de calcular el importe total sin perder la moneda asociada.

![Rental Management Class Diagram](assets/rental-management-class-diagram.png)

#### Maintenance Management Bounded Context Class Diagram

El diagrama de Maintenance Management representa el agregado `Maintenance`, las entidades asociadas a los reportes de averías y el objeto de valor `Money` para registrar el costo del mantenimiento con su moneda. Permite programar, iniciar, cancelar y completar mantenimientos y conservar el historial técnico de cada maquinaria.

![Maintenance Management Class Diagram](assets/maintenance-management-class-diagram.png)

#### Operations Management Bounded Context Class Diagram

El diagrama de Operations Management representa el agregado `ServiceOperation` y los registros de horas trabajadas. El modelo permite iniciar y finalizar servicios, registrar horas de operación, validar los registros realizados y consultar el historial operativo de una maquinaria.

![Operations Management Class Diagram](assets/operations-management-class-diagram.png)

#### Profiles Management Bounded Context Class Diagram

El diagrama de Profiles Management representa el agregado `Profile`, la información de contacto y la organización asociada al usuario. Este modelo permite administrar los datos personales, de contacto y organizacionales sin acoplar el contexto de perfiles con la gestión de credenciales.

![Profiles Management Class Diagram](assets/profiles-management-class-diagram.png)

#### Subscription Management Bounded Context Class Diagram

El diagrama de Subscription Management representa los agregados `Subscription` y `SubscriptionPlan`, y los pagos (`Payment`) registrados como parte del ciclo de vida de la suscripción. Utiliza el Value Object `Money` para el precio del plan y el importe de cada pago, evitando operar montos sin su moneda asociada.

![Subscription Management Class Diagram](assets/subscription-management-class-diagram.png)

##### Subscription Aggregate Class Diagram

Agrupa la raíz `Subscription`, la entidad `Payment`, sus estados, el Value Object `Money`, los comandos Subscribe to Plan, Confirm Checkout, Activate Subscription y Cancel Subscription, sus queries y `SubscriptionRepository`. El plan se referencia solo por `PlanId`.

![Subscription Management - Subscription Aggregate Class Diagram](assets/subscription-management-subscription-aggregate-class-diagram.png)

##### Subscription Plan Aggregate Class Diagram

Agrupa la raíz `SubscriptionPlan`, su precio (`Money`), `PlanName`, `MachineryLimit`, el código y el ciclo de facturación, la query View Plans y `SubscriptionPlanRepository`.

![Subscription Management - Subscription Plan Aggregate Class Diagram](assets/subscription-management-subscription-plan-aggregate-class-diagram.png)

#### Billing Management Bounded Context Class Diagram

El diagrama de Billing Management representa los agregados `Invoice` y `Late Penalty`, ambos referenciando el alquiler correspondiente mediante un identificador externo. Atiende los comandos Calculate Rental Amount, Issue Invoice y Apply Late Penalty, y registra el rechazo de SUNAT cuando ocurre, utilizando el Value Object `Money` para los importes involucrados.

![Billing Management Class Diagram](assets/billing-management-class-diagram.png)

##### Invoice Aggregate Class Diagram

Agrupa la raíz `Invoice`, sus Value Objects (`InvoiceNumber`, `SunatCdr`, `Money`), el estado `InvoiceStatus`, los comandos Calculate Rental Amount e Issue Invoice, sus queries y `InvoiceRepository`.

![Billing Management - Invoice Aggregate Class Diagram](assets/billing-management-invoice-aggregate-class-diagram.png)

##### Late Penalty Aggregate Class Diagram

Agrupa la raíz `LatePenalty`, su monto (`Money`) y motivo (`Reason`), el comando Apply Late Penalty, la query View Late Penalties y `LatePenaltyRepository`.

![Billing Management - Late Penalty Aggregate Class Diagram](assets/billing-management-late-penalty-aggregate-class-diagram.png)

#### Identity & Access Management Bounded Context Class Diagram

El diagrama de Identity & Access Management representa el agregado `UserAccount`, sus credenciales y los roles asignados. El modelo concentra las operaciones de registro, autenticación, cambio de contraseña, asignación de roles y control del estado de las cuentas.

![Identity and Access Management Class Diagram](assets/identity-access-management-class-diagram.png)

## 4.8. Database Design

El diseño de base de datos de MaquiControl se organiza según los límites definidos para cada Bounded Context. Cada modelo especifica las tablas, columnas, tipos de datos, claves primarias, claves foráneas, restricciones y cardinalidades necesarias para persistir la información de sus agregados y entidades.

Para conservar la independencia entre Bounded Contexts, las asociaciones internas utilizan claves foráneas, mientras que las relaciones con agregados pertenecientes a otros contextos se representan mediante identificadores externos. De esta manera se evita el acoplamiento directo entre los modelos de persistencia y se mantiene una responsabilidad claramente definida sobre los datos.

Las entidades utilizan claves primarias numéricas `BIGINT` generadas por la base de datos, en lugar de UUID. Los valores monetarios se persisten como pares de columnas de importe y código de moneda, manteniendo en la base de datos la semántica definida por el patrón `Money` del modelo de dominio.

### 4.8.1. Database Diagrams

#### Fleet Management Bounded Context Database Diagram

El modelo de Fleet Management almacena el catálogo de categorías y la información principal de cada maquinaria y su ubicación. La tabla `categories` administra las categorías disponibles, `machinery` conserva los datos técnicos, la tarifa y el estado operativo referenciando su categoría mediante `category_id`, mientras que `machinery_locations` representa la ubicación asociada mediante una relación uno a uno. El propietario se referencia mediante un identificador externo perteneciente a Profiles Management.

![Fleet Management Database Diagram](assets/fleet-management-database-diagram.png)

#### Rental Management Bounded Context Database Diagram

El modelo de Rental Management almacena las solicitudes y reservas de maquinaria. La tabla `rentals` conserva el estado, importe y fechas de seguimiento del alquiler, mientras que `rental_periods` define el intervalo reservado. La maquinaria y el perfil del contratista se mantienen como referencias externas para respetar los límites entre contextos.

![Rental Management Database Diagram](assets/rental-management-database-diagram.png)

#### Maintenance Management Bounded Context Database Diagram

El modelo de Maintenance Management almacena los mantenimientos programados y los reportes de averías relacionados. Una maquinaria puede contar con múltiples registros de mantenimiento y cada mantenimiento puede contener cero o varios reportes. Las restricciones controlan los estados, tipos, severidad, costos y finalización de las intervenciones.

![Maintenance Management Database Diagram](assets/maintenance-management-database-diagram.png)

#### Operations Management Bounded Context Database Diagram

El modelo de Operations Management conserva la ejecución de los servicios y los registros de horas trabajadas. Cada operación puede incluir múltiples registros de horas, los cuales contienen fecha, hora de inicio, hora de fin, duración, observaciones y estado de validación. Las reservas, maquinarias y perfiles de operadores se identifican mediante referencias externas.

![Operations Management Database Diagram](assets/operations-management-database-diagram.png)

#### Profiles Management Bounded Context Database Diagram

El modelo de Profiles Management almacena perfiles, información de contacto y organizaciones. Cada perfil posee un único registro de contacto y puede pertenecer opcionalmente a una organización. El identificador de la cuenta de usuario se conserva como una referencia externa a Identity & Access Management.

![Profiles Management Database Diagram](assets/profiles-management-database-diagram.png)

#### Subscription Management Bounded Context Database Diagram

El modelo de Subscription Management almacena los planes de suscripción disponibles, las suscripciones contratadas y los pagos asociados. La tabla `subscription_plans` define el límite de maquinarias y el precio de cada plan, `subscriptions` conserva el estado y vigencia de la suscripción contratada por un propietario, y `payments` registra cada transacción procesada mediante el proveedor de pagos externo.

![Subscription Management Database Diagram](assets/subscription-management-database-diagram.png)

#### Billing Management Bounded Context Database Diagram

El modelo de Billing Management almacena los comprobantes electrónicos y las penalidades por mora. La tabla `invoices` conserva el monto, estado y datos de emisión ante SUNAT, mientras que `late_penalties` registra los recargos aplicados por devoluciones tardías. Ambas tablas referencian el alquiler correspondiente mediante un identificador externo perteneciente a Rental Management.

![Billing Management Database Diagram](assets/billing-management-database-diagram.png)

#### Identity & Access Management Bounded Context Database Diagram

El modelo de Identity & Access Management almacena cuentas, credenciales y roles. Las credenciales mantienen una relación uno a uno con cada cuenta, mientras que la relación muchos a muchos entre cuentas y roles se resuelve mediante la tabla intermedia `user_account_roles`. Las restricciones garantizan correos únicos, estados válidos y una asignación no duplicada de roles.

![Identity and Access Management Database Diagram](assets/identity-access-management-database-diagram.png)

# Capítulo V: Product Implementation, Validation & Deployment

El presente capítulo describe y evidencia el proceso de implementación, comprobación, despliegue y validación de la solución integral de software MaquiControl, desarrollada por la startup AndesHeavyTech. El producto digital está diseñado para transformar la gestión, contratación y monitoreo operativo del alquiler de maquinaria pesada, proporcionando una plataforma centralizada y trazable para empresas proveedoras (Fleet Administrators) y contratistas o jefes de obra (Contractors / Site Managers).

La solución se compone de tres productos digitales interconectados que aplican prácticas de desarrollo web adaptativo (*Responsive Web Design*):
1. **Landing Page:** Sitio web estático de alta conversión y presentación institucional del modelo de negocio de AndesHeavyTech, con puntos de contacto (*call-to-action*) diferenciados por segmento objetivo.
2. **RESTful Web Services (Backend API):** Servicio backend desarrollado en Java con Spring Boot 4, fundamentado en una arquitectura hexagonal guiada por el dominio (*Domain-Driven Design* - DDD), que expone recursos mediante endpoints RESTful seguros y gestiona la persistencia transaccional con una base de datos relacional.
3. **Frontend Web Application:** Aplicación web de página única (*Single Page Application* - SPA) construida con Angular, que consume los servicios de la RESTful API y proporciona una interfaz enriquecida, accesible y adaptable a dispositivos de escritorio y móviles.

A continuación, se establecen las decisiones, políticas y directrices de Gestión de Configuración de Software (SCM) que garantizan la consistencia, integridad, reproducibilidad y calidad en todo el ciclo de desarrollo.

## 5.1. Software Configuration Management

La Gestión de Configuración de Software (*Software Configuration Management* - SCM) establece el marco normativo, los procesos operacionales y las herramientas requeridas para controlar la evolución de los artefactos de software producidos durante el ciclo de vida de MaquiControl. El propósito fundamental de la SCM en AndesHeavyTech es asegurar la consistencia, integridad, trazabilidad bidireccional y reproducibilidad de cada versión del software frente a cambios dinámicos en los requisitos, evitando divergencias en los entornos de trabajo y posibilitando una colaboración distribuida ordenada entre los miembros del equipo.

En el marco del proyecto MaquiControl, el alcance de la SCM comprende:
- **Control de versiones del código fuente y documentación:** Administración centralizada de repositorios Git alojados en la plataforma GitHub, estructurados conforme al flujo de trabajo GitFlow y documentados mediante Markdown.
- **Gestión de entornos de desarrollo:** Estandarización de herramientas, SDKs, compiladores y utilitarios para asegurar paridad estricta entre los entornos de desarrollo locales y los entornos de ejecución en la nube.
- **Gobernanza de estilos y estándares de codificación:** Adopción obligatoria de guías de estilo internacionales en idioma inglés para garantizar legibilidad, mantenibilidad y reducción de deuda técnica.
- **Configuración y automatización del despliegue:** Definición de pipelines de Integración Continua y Despliegue Continuo (CI/CD) para publicar de forma confiable, auditable e independiente los tres productos digitales de la solución.

### 5.1.1. Software Development Environment Configuration

Para garantizar la homogeneidad en los entornos de trabajo de los integrantes del equipo y mitigar incidentes de incompatibilidad técnica, se han definido y estandarizado las herramientas requeridas para cada actividad del ciclo de vida del software.

A continuación, se detallan los productos de software seleccionados, organizados según el tipo de actividad, indicando su propósito dentro del proyecto MaquiControl, el modelo de distribución (SaaS o local), la versión mínima recomendada y las rutas oficiales de acceso o descarga:

| Actividad / Categoría | Nombre del Producto | Modelo | Versión | Propósito en el Proyecto MaquiControl | Ruta de Referencia o Descarga |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **Project Management** | GitHub Projects | SaaS | Cloud | Planificación iterativa ágil, gestión del Product Backlog, tableros Kanban de Sprints y asignación de tareas (*work-items*) a los integrantes. | [GitHub Projects](https://github.com/features/issues) |
| **Project Management** | Discord | SaaS | Desktop / Web | Comunicación síncrona, coordinación de Daily Standups, sesiones de Pair Programming y reuniones de retrospectiva de Sprint. | [Discord Download](https://discord.com/download) |
| **Requirements Management** | GitHub Issues & Milestones | SaaS | Cloud | Registro, categorización y seguimiento granular de historias de usuario, requisitos funcionales, tareas técnicas y defectos (*bugs*). | [GitHub Issues](https://github.com/features/issues) |
| **Requirements Management** | Miro | SaaS | Cloud | Dinámicas colaborativas visuales de Event Storming (Big Picture y Design-Level), definición de Bounded Contexts y mapeo de historias de usuario. | [Miro Platform](https://miro.com/) |
| **Product UX/UI Design** | Figma | SaaS / Local | v124+ | Diseño del Design System, wireframes de baja fidelidad, mockups de alta fidelidad, flujos de interacción (*user flows*) y prototipos navegables web y móvil. | [Figma Downloads](https://www.figma.com/downloads/) |
| **Product UX/UI Design** | UXPressia | SaaS | Cloud | Elaboración y documentación de artefactos de diseño centrado en el usuario: User Personas, User Journey Maps, Empathy Maps e Impact Mapping. | [UXPressia](https://uxpressia.com/) |
| **Software Development (SDK & Runtime)** | Eclipse Temurin OpenJDK (Java SE) | Local | 27.0.x | Kit de desarrollo oficial de Java para compilar y ejecutar la lógica de negocio, servicios RESTful y algoritmos transaccionales del backend. | [Adoptium Temurin 27](https://adoptium.net/temurin/releases/?version=27) |
| **Software Development (Build Tool)** | Apache Maven | Local | 3.9.x | Herramienta de gestión de dependencias, automatización de construcción, compilación y empaquetado del backend en archivos ejecutables JAR. | [Apache Maven](https://maven.apache.org/download.cgi) |
| **Software Development (Containerization)** | Docker Desktop | Local | 4.x | Plataforma de contenedores para construir y probar localmente la imagen Docker de la RESTful API (multi-stage build con Maven y Eclipse Temurin) antes de publicarla en Azure Container Registry. | [Docker Desktop](https://www.docker.com/products/docker-desktop/) |
| **Software Development (Framework)** | Spring Boot | Framework | 4.1.x | Framework de desarrollo de backend Java para la creación rápida de servicios RESTful empresariales con Spring Data JPA y Spring Security. | [Spring Initializr](https://start.spring.io/) |
| **Software Development (Runtime)** | Node.js & npm | Local | v24.x LTS (npm v11.x) | Entorno de ejecución de JavaScript y gestor de paquetes para la compilación de la aplicación Angular y la ejecución de la Fake API. El `package.json` del frontend fija `"engines": { "node": "^22.22.3 \|\| ^24.15.0" }`. | [Node.js Downloads](https://nodejs.org/en/download) |
| **Software Development (Framework/CLI)** | Angular CLI | Framework / CLI | 22.x | Interfaz de línea de comandos para la generación de componentes standalone, servicios y la compilación optimizada de la Single Page Application. | [Angular Docs](https://angular.dev/tools/cli) |
| **Software Development (UI Library)** | Angular Material | Biblioteca | 22.x | Componentes de interfaz (formularios, tarjetas, tablas, toolbar) con tema global y personalización de colores para cumplir el contraste de accesibilidad. | [Angular Material](https://material.angular.dev/) |
| **Software Development (i18n)** | ngx-translate | Biblioteca | 18.x | Internacionalización de la aplicación web en inglés (`en`) y español latinoamericano (`es-419`) mediante diccionarios JSON en `public/i18n`. | [ngx-translate](https://github.com/ngx-translate/core) |
| **Software Development (IDE Backend)** | IntelliJ IDEA (Ultimate / Community) | Local | 2024.x | Entorno de desarrollo integrado especializado en Java y Spring Boot, con refactorización avanzada, navegación de código e integración con Maven. | [IntelliJ IDEA](https://www.jetbrains.com/idea/download/) |
| **Software Development (IDE Frontend)** | WebStorm | Local | 2025.x+ | IDE utilizado para el desarrollo de la Landing Page, la aplicación Angular y la Fake API, con terminal integrada y el plugin Git Flow Helper para aplicar GitFlow. | [WebStorm](https://www.jetbrains.com/webstorm/download/) |
| **Software Development (Mock API)** | json-server | Local / Cloud | 0.17.4 | Fake API REST basada en `db.json` que expuso las colecciones de los Bounded Contexts bajo `/api/v1` durante el Sprint 2. Desde el Sprint 3 solo se usa como servicio de pagos con Mercado Pago. | [json-server](https://github.com/typicode/json-server) |
| **Software Development (VCS Client)** | Git | Local | 2.45+ | Sistema de control de versiones distribuido para la gestión de ramas, confirmaciones locales y sincronización con GitHub. | [Git SCM](https://git-scm.com/downloads) |
| **Software Development (Database)** | MySQL | Local / Server | 8.x | Sistema de gestión de bases de datos relacional usado por la RESTful API en el perfil `dev` (local) y en producción mediante Azure Database for MySQL. |
| **Software Development (DB Tool)** | DBeaver Community | Local | 24.x | Cliente universal de administración y consulta de bases de datos relacionales para validación de estructuras y datos en desarrollo. | [DBeaver Download](https://dbeaver.io/download/) |
| **Software Deployment (Cloud Hosting)** | Microsoft Azure App Service | SaaS | Linux | Hospedaje de la RESTful API en Spring Boot como imagen Docker (JDK 27, región Central US) y del servicio de pagos json-server (Node 24 LTS, plan F1). |
| **Software Deployment (Container Registry)** | Azure Container Registry | SaaS | Basic | Registro privado de imágenes Docker. Aloja la imagen `maquicontrol-backend` construida localmente y publicada en el App Service mediante despliegue por contenedor (*Publish: Container*). | [Azure Container Registry](https://azure.microsoft.com/products/container-registry) |
| **Software Deployment (Cloud Database)** | Azure Database for MySQL - Servidor flexible | SaaS | B1ms (Burstable) | Base de datos MySQL 8 de producción de la RESTful API, alojada en la región Chile Central. |
| **Software Deployment (Frontend Hosting)** | Azure Static Web Apps | SaaS | Plan Free | Hospedaje de la Single Page Application Angular con CDN, HTTPS y despliegue continuo desde la rama `main` mediante GitHub Actions. | [Azure Static Web Apps](https://azure.microsoft.com/products/app-service/static) |
| **Software Deployment (Landing Hosting)** | GitHub Pages | SaaS | Cloud | Publicación del sitio estático de la Landing Page desde la rama `main` del repositorio `maquicontrol-website`. | [GitHub Pages](https://pages.github.com/) |
| **Software Integration (Payments)** | Mercado Pago Checkout Pro | SaaS | Sandbox | Pasarela de pagos en modo de prueba para la contratación de los planes de suscripción. El Access Token se configura solo como variable de entorno en Azure. | [Mercado Pago Developers](https://www.mercadopago.com.pe/developers) |
| **Software Deployment (CI/CD)** | GitHub Actions | SaaS | Cloud | Motor de automatización de flujos de trabajo para ejecutar pruebas unitarias, verificación de sintaxis y disparar el despliegue automático ante confirmaciones. | [GitHub Actions](https://github.com/features/actions) |
| **Software Documentation (API Specs)** | SpringDoc OpenAPI & Swagger UI | Biblioteca / SaaS | 3.2.x | Generación automática y visualización interactiva de especificaciones OpenAPI 3.0 para la documentación y pruebas de los endpoints de la API REST. | [SpringDoc OpenAPI](https://springdoc.org/) |
| **Software Documentation (API Client)** | Postman | SaaS / Local | v11.x | Plataforma colaborativa para el diseño, depuración, ejecución y pruebas de integración de solicitudes HTTP hacia los endpoints de la RESTful API. | [Postman Download](https://www.postman.com/downloads/) |
| **Software Documentation (Diagrams)** | Mermaid.js / PlantUML | SaaS / Local | - | Herramientas de diagramación basada en texto (*Diagrams as Code*) integradas en Markdown para generar diagramas C4, UML y flujos de arquitectura. | [Mermaid Live](https://mermaid.live/) |

#### Procedimiento de aprovisionamiento del entorno de desarrollo local

Para asegurar que cualquier miembro del equipo de AndesHeavyTech pueda clonar, compilar y ejecutar los proyectos de software de forma inmediata, se establece el siguiente protocolo estándar de aprovisionamiento:

1. **Instalación de herramientas base:**
  - Instalar Git 2.45+ y configurar la identidad del desarrollador con el comando:
    ```bash
    git config --global user.name "Nombre Apellido"
    git config --global user.email "codigo@upc.edu.pe"
    git config --global core.autocrlf input
    ```
  - Instalar JDK 27 y verificar la variable de entorno `JAVA_HOME` (`java -version`).
  - Instalar Node.js v20 LTS y validar su correcto funcionamiento (`node -v` y `npm -v`).
  - Instalar globalmente Angular CLI mediante el comando `npm install -g @angular/cli`.
  - Instalar Docker Desktop para construir y ejecutar localmente la imagen de la RESTful API.

2. **Configuración de extensiones en Visual Studio Code:**
  - *Angular Language Service*: soporte de sintaxis, autocompletado y validación de plantillas Angular.
  - *ESLint*: verificación de cumplimiento de reglas de estilo y buenas prácticas en TypeScript y JavaScript.
  - *Prettier - Code Formatter*: formateo consistente del código en cada guardado.
  - *Markdown All in One*: soporte integral para la edición, formateo y navegación de documentación Markdown.

3. **Configuración de IntelliJ IDEA para el Backend:**
  - Habilitar el procesamiento de anotaciones (*Enable Annotation Processing*) para permitir la generación de código en tiempo de compilación por parte de Project Lombok.
  - Configurar el SDK del proyecto en Java 27 y sincronizar las dependencias declaradas en el archivo `pom.xml` a través de Maven.
  - Configurar el soporte de Spring Boot para la inspección y ejecución de configuraciones en `application.properties` o `application.yml`.

### 5.1.2. Source Code Management

El código fuente de todos los artefactos de software producidos para MaquiControl se administra de manera centralizada en la organización pública de GitHub de AndesHeavyTech:

- **Organización en GitHub:** [https://github.com/upc-pre-202620-1asi0729-7750-heavytech](https://github.com/upc-pre-202620-1asi0729-7750-heavytech)

Dentro de dicha organización se han estructurado repositorios dedicados e independientes para cada producto de la solución, garantizando un ciclo de vida desacoplado y una trazabilidad estricta:

1. **Repositorio de la Landing Page:**
- **URL:** [https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website)
- **Descripción:** Alberga el código fuente del sitio web público y estático de difusión comercial de MaquiControl (HTML5 semántico, CSS3 adaptable y JavaScript modular), optimizado para SEO, accesibilidad e interfaces responsivas en escritorio y móviles.

2. **Repositorio de Web Services (RESTful API):**
- **URL:** [https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform)
- **Descripción:** Contiene la RESTful API desarrollada con Spring Boot 4 y Java 27, organizada por Bounded Contexts con DDD y CQRS. Expone los endpoints bajo el prefijo `/api/v1`, protegidos con JWT, persiste los datos en MySQL y documenta sus servicios con OpenAPI (Swagger UI). Se empaqueta en una imagen Docker (`Dockerfile` multi-stage) para su despliegue en contenedor.

3. **Repositorio del servicio de pagos (Fake API):**
- **URL:** [https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform-mock](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform-mock)
- **Descripción:** Contiene la Fake API construida con json-server que la aplicación web consumió en el Sprint 2. Desde el Sprint 3 solo se usa como intermediario con Mercado Pago para crear las preferencias de Checkout Pro y consultar los pagos.

4. **Repositorio de Frontend Web Application:**
- **URL:** [https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp)
- **Descripción:** Aloja el código de la Single Page Application (SPA) desarrollada con el framework Angular y TypeScript. Implementa la arquitectura basada en componentes, servicios HTTP para el consumo de la RESTful API, guards de protección de rutas y estilos CSS basados en el Design System del producto.

5. **Repositorio del Informe y Gestión del Proyecto (Project Report):**
- **URL:** [https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-report](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-report)
- **Descripción:** Repositorio central que contiene el informe técnico colaborativo en formato Markdown, las minutas de Sprint Planning, el registro de versiones y los artefactos de análisis y diseño.

#### Estrategia de Ramificación: GitFlow Workflow

El equipo de desarrollo de AndesHeavyTech adopta de manera estricta el modelo de ramificación **GitFlow** (propuesto originalmente por Vincent Driessen en *"A successful Git branching model"*). Este flujo proporciona un marco de trabajo robusto para aislar el trabajo en curso, ordenar las entregas iterativas y gestionar versiones estables de producción.

A continuación, se ilustra la interacción entre las ramas mediante un diagrama de flujo Git:

```mermaid
gitGraph
   commit id: "Initial commit"
   branch develop
   checkout develop
   commit id: "Setup develop environment"
   branch feature/US01-machinery-catalog
   checkout feature/US01-machinery-catalog
   commit id: "feat: add machinery entity"
   commit id: "feat: implement catalog endpoint"
   checkout develop
   merge feature/US01-machinery-catalog id: "Merge feature into develop"
   branch release/v1.0.0
   checkout release/v1.0.0
   commit id: "chore: bump version to 1.0.0"
   commit id: "fix: correct pagination response"
   checkout main
   merge release/v1.0.0 tag: "v1.0.0" id: "Deploy v1.0.0 to prod"
   checkout develop
   merge release/v1.0.0 id: "Sync release fixes to develop"
   checkout main
   branch hotfix/v1.0.1
   checkout hotfix/v1.0.1
   commit id: "fix: resolve CORS policy header"
   checkout main
   merge hotfix/v1.0.1 tag: "v1.0.1" id: "Deploy hotfix v1.0.1"
   checkout develop
   merge hotfix/v1.0.1 id: "Sync hotfix to develop"
```

Las ramas y sus políticas de operación se definen a continuación:

- **Ramas de larga duración (*Long-lived branches*):**
  - `main`: Representa el estado de producción oficial del software. Solo contiene código probado, auditado y listo para despliegue. Está estrictamente prohibido realizar confirmaciones directas (*direct push*); las integraciones se efectúan exclusivamente mediante fusiones (*merges*) provenientes de ramas `release/*` o `hotfix/*`. Cada integración en `main` se etiqueta formalmente con un Git Tag siguiendo la especificación de Versionado Semántico.
  - `develop`: Constituye la rama principal de integración continua para el desarrollo activo. Refleja las últimas características completadas que formarán parte de la siguiente versión. Es la rama base desde la cual se originan todas las ramas de tipo `feature/*` y hacia la cual estas se fusionan una vez validadas.

- **Ramas de soporte y corta duración (*Short-lived branches*):**
  - **Feature Branches (`feature/<identificador>-<descripcion-corta>`):**
    - *Propósito:* Desarrollar nuevas funcionalidades o historias de usuario específicas de forma aislada.
    - *Origen:* Se ramifican siempre desde `develop`.
    - *Destino:* Se fusionan de regreso en `develop` mediante `git merge --no-ff`, que conserva el merge commit de cada funcionalidad, o mediante un Pull Request cuando se requiere la revisión de otro integrante, siempre después de ejecutar las pruebas unitarias.
    - *Nomenclatura:* `feature/US<numero>-<descripcion>` o `feature/<issue-id>-<slug>`.  
      *Ejemplos:* `feature/US01-machinery-catalog`, `feature/US08-rental-reservation`, `feature/US15-maintenance-alert`.
    - *Limpieza:* La rama se elimina de GitHub inmediatamente después de completarse la fusión para evitar acumulación de ramas obsoletas.
  - **Release Branches (`release/v<MAJOR>.<MINOR>.<PATCH>`):**
    - *Propósito:* Preparar una nueva versión para su puesta en producción. Permite congelar el alcance funcional (*feature freeze*), ejecutar pruebas de integración y aceptación del Sprint, y realizar correcciones menores de configuración o documentación sin detener el desarrollo de nuevas características en `develop`.
    - *Origen:* Se ramifican desde `develop` cuando se han integrado todos los features comprometidos en el Sprint.
    - *Destino:* Se fusionan tanto en `main` (generando el tag de versión) como de regreso en `develop` (para propagar los ajustes realizados durante la estabilización).
    - *Nomenclatura:* `release/vX.Y.Z` (ej. `release/v1.0.0`, `release/v1.1.0`).
  - **Hotfix Branches (`hotfix/v<MAJOR>.<MINOR>.<PATCH>`):**
    - *Propósito:* Resolver incidencias o defectos críticos descubiertos directamente en el entorno de producción que no pueden esperar al ciclo regular de Sprint.
    - *Origen:* Se ramifican directamente desde `main` a partir del tag de la versión afectada.
    - *Destino:* Se fusionan inmediatamente en `main` (generando un nuevo tag con incremento de parche) y simultáneamente en `develop` (o en la rama `release` activa si existiera).
    - *Nomenclatura:* `hotfix/vX.Y.Z` (ej. `hotfix/v1.0.1`, `hotfix/v1.0.2`).


#### Especificación de Versionado Semántico: Semantic Versioning 2.0.0 (SemVer)

Para la asignación unívoca y transparente de versiones a los productos de software de MaquiControl, el equipo aplica la especificación oficial **Semantic Versioning 2.0.0** (`MAJOR.MINOR.PATCH`):

$$ \text{Versión} = \text{MAJOR}.\text{MINOR}.\text{PATCH} $$

- **MAJOR (Versión Mayor):** Se incrementa ante cambios estructurales que introducen incompatibilidades hacia atrás en las interfaces públicas, tales como reestructuración de contratos en la API RESTful (rompimiento de endpoints JSON existentes), cambios profundos en el modelo relacional o reemplazo de la arquitectura base (ejemplo: de `v1.4.2` a `v2.0.0`).
- **MINOR (Versión Menor):** Se incrementa ante la adición de nuevas funcionalidades compatibles con las versiones existentes, correspondiente habitualmente al cierre de hitos de evaluación académica o Sprints de desarrollo (por ejemplo, incorporación de un nuevo Bounded Context como *Maintenance Management* o nueva vista en la SPA; de `v1.0.0` a `v1.1.0`).
- **PATCH (Parche):** Se incrementa ante correcciones de errores, optimizaciones de rendimiento internas o ajustes de configuración menores que no alteran la interfaz pública ni agregan funcionalidad (ejemplo: resolución de un error de CORS o validación de campos vacíos; de `v1.1.0` a `v1.1.1`).

#### Convención de Confirmaciones: Conventional Commits 1.0.0

Para garantizar un historial de control de versiones legible, estructurado y apto para la generación automatizada de bitácoras de cambios (*changelogs*), todos los mensajes de confirmación (*commits*) en los repositorios de AndesHeavyTech deben respetar el estándar **Conventional Commits 1.0.0**.

La estructura formal obligatoria es:

```text
<tipo>[ámbito opcional]: <descripción concisa>

[cuerpo explicativo opcional]

[pie de página opcional: referencias a issues o breaking changes]
```

**Reglas de estilo para los mensajes de confirmación:**
1. **Idioma:** Redacción obligatoria en **idioma inglés**.
2. **Tiempo verbal:** Verbo en imperativo presente (ej. *"add"*, *"fix"*, *"refactor"*, nunca *"added"*, *"fixing"* ni *"agregó"*).
3. **Puntuación:** La primera línea no debe superar los 72 caracteres y no debe terminar con punto final.
4. **Trazabilidad:** Cuando corresponda a una historia de usuario o issue registrado en GitHub, debe citarse el identificador en el pie del commit (ej. `Closes #12`).


A continuación, se presentan los tipos admitidos y ejemplos reales aplicados a MaquiControl:

| Tipo | Propósito | Ejemplo Aplicado en MaquiControl |
| :--- | :--- | :--- |
| `feat` | Incorporación de una nueva funcionalidad visible para el usuario o nuevo endpoint en la API. | `feat(catalog): add machinery search filter by location and category` |
| `fix` | Corrección de un defecto o fallo detectado en el código fuente. | `fix(rental): prevent double booking for overlapping reservation dates` |
| `docs` | Modificaciones o adiciones en documentación técnica, comentarios de API o archivos Markdown. | `docs(readme): add chapter 5.1 software configuration management` |
| `style` | Cambios que no afectan la lógica del código (formateo, espacios en blanco, comas, nombres CSS BEM). | `style(landing): format hero section buttons according to design system` |
| `refactor` | Reestructuración de código que no corrige errores ni agrega nuevas funcionalidades. | `refactor(auth): extract jwt token generation to independent helper service` |
| `perf` | Modificación de código orientada específicamente a optimizar el rendimiento y tiempo de respuesta. | `perf(database): add composite index to machinery availability query` |
| `test` | Incorporación o corrección de pruebas unitarias, de integración o suites de pruebas de aceptación. | `test(maintenance): add unit tests for maintenance schedule calculation` |
| `build` | Cambios que afectan el sistema de construcción, dependencias externas o empaquetado (Maven, npm). | `build(maven): upgrade spring-boot-starter-parent to version 3.3.3` |
| `ci` | Modificaciones en los archivos y scripts de configuración de integración y despliegue continuo. | `ci(github-actions): add automated maven test execution workflow` |
| `chore` | Tareas rutinarias de mantenimiento de repositorio que no modifican código de producción ni pruebas. | `chore(git): update gitignore to exclude ide and local temporary files` |


### 5.1.3. Source Code Style Guide & Conventions

La uniformidad estilística y la adhesión a buenas prácticas de programación son indispensables para garantizar la legibilidad, facilitar la colaboración técnica en equipo y asegurar la mantenibilidad a largo plazo de MaquiControl.

**Directriz transversal obligatoria:**  
Todo el código fuente —incluyendo nombres de clases, interfaces, métodos, variables, atributos, constantes, tablas de base de datos, nombres de archivos, comentarios técnicos y especificaciones de pruebas— debe redactarse rigurosamente en **idioma inglés**.

A continuación, se describen los estándares y guías oficiales adoptadas para cada tecnología del proyecto:

#### 1. HTML y CSS (Landing Page y Plantillas Angular)
Se adoptan las directrices de la **Google HTML/CSS Style Guide** y los estándares de sintaxis de la **W3C**:

- **Semántica HTML5:** Utilizar elementos semánticos de estructura (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`) en lugar de contenedores genéricos `<div>` redundantes.
- **Minúsculas y comillas:** Todas las etiquetas, atributos y valores de atributos deben escribirse en minúsculas. Los valores de atributos deben delimitarse estrictamente con comillas dobles (`class="btn-primary"`).
- **Nomenclatura CSS:** Se aplica la convención **BEM (*Block Element Modifier*)** en formato `kebab-case` para la definición de clases, garantizando modularidad y evitando colisiones de especificidad (ejemplo: `.machinery-card`, `.machinery-card__title`, `.machinery-card__button--disabled`).
- **Indentación:** Dos (2) espacios de indentación; no se admiten caracteres de tabulación.
- **Variables de diseño:** Definir colores primarios, secundarios, tipografías y espaciados mediante variables nativas CSS (*Custom Properties*) alineadas con el Design System de MaquiControl (ejemplo: `--color-primary-amber: #D97706;`).
- **Accesibilidad (a11y):** Obligatoriedad de incorporar atributos `alt` descriptivos en imágenes y etiquetas `aria-label` o `for` en elementos interactivos y formularios.

#### 2. JavaScript y TypeScript (Frontend Angular)
Se adoptan la **Google TypeScript Style Guide** y la guía oficial **Angular Coding Style Guide**:

- **Nomenclatura de identificadores:**
  - `PascalCase`: Nombres de clases, interfaces, tipos (*type aliases*), enumeraciones (*enums*) y decoradores (ejemplo: `MachineryService`, `RentalOrder`, `MachineryStatus`).
  - `camelCase`: Nombres de variables, propiedades de objetos, funciones, métodos e instancias (ejemplo: `calculateDailyRate()`, `contractorProfile`, `isAvailable`).
  - `UPPER_SNAKE_CASE`: Constantes verdaderas e inmutables a nivel de módulo (ejemplo: `DEFAULT_PAGE_SIZE`, `API_TIMEOUT_MS`).
- **Interfaces:** No utilizar el prefijo `I` en nombres de interfaces (usar `Contractor` en lugar de `IContractor`), siguiendo las recomendaciones del equipo de TypeScript.
- **Tipado estricto:** Prohibido el uso indiscriminado del tipo `any`. Se exige tipado estricto en parámetros y firmas de retorno de funciones (`strict: true` en `tsconfig.json`).
- **Estructura y sufijos de archivos en Angular:** Cada archivo debe reflejar su responsabilidad mediante sufijos normalizados:
  - Componentes: `machinery-list.component.ts` (plantilla: `machinery-list.component.html`, estilos: `machinery-list.component.css`).
  - Servicios: `machinery.service.ts`.
  - Modelos / Interfaces: `machinery.model.ts`.
  - Guards de ruta: `auth.guard.ts`.
- **Inyección de dependencias:** Preferir el uso de la función idiomática `inject()` o la inyección por constructor declarando dependencias como `private readonly` (ejemplo: `private readonly machineryService = inject(MachineryService);`).

#### 3. Java y Spring Boot (Backend RESTful API)
Se adoptan la **Google Java Style Guide** y las convenciones oficiales de **Spring Boot Reference Documentation**:

- **Nomenclatura de identificadores:**
  - `PascalCase`: Nombres de clases, interfaces, registros (*records*) y enumeraciones (ejemplo: `MachineryController`, `RentalOrderRepository`, `MachineryState`).
  - `camelCase`: Nombres de métodos y variables locales (ejemplo: `findAvailableMachinery()`, `rentalDurationInDays`).
  - `UPPER_SNAKE_CASE`: Constantes estáticas e inmutables (`static final`) (ejemplo: `MAX_RENTAL_HOURS_PER_DAY`).
- **Arquitectura de paquetes orientada a Domain-Driven Design (DDD):** Organización por Bounded Contexts y separación en capas según el modelo:
  ```text
  com.andesheavytech.maquicontrol
  ├── fleetmanagement
  │   ├── interfaces.rest            # Controladores REST y DTOs de solicitud/respuesta
  │   ├── application.services       # Servicios de aplicación y casos de uso
  │   ├── domain.model               # Entidades, Aggregates, Value Objects y eventos de dominio
  │   ├── domain.repositories        # Interfaces de repositorios del dominio
  │   └── infrastructure.persistence # Implementaciones JPA de repositorios y adaptadores
  ├── rentalmanagement
  └── identityandaccess
  ```
- **Inyección de dependencias:** Inyección obligatoria mediante constructor utilizando la anotación `@RequiredArgsConstructor` de Project Lombok sobre campos declarados como `private final`. Se prohíbe la inyección directa de campos con `@Autowired`.
- **Diseño de APIs RESTful:**
  - Endpoints en minúsculas y plural utilizando sustantivos (ejemplo: `/api/v1/machineries`, `/api/v1/rentals/{id}/confirmations`).
  - Uso riguroso de métodos HTTP: `GET` (lectura idempotente), `POST` (creación de recursos), `PUT` (reemplazo completo), `PATCH` (actualización parcial) y `DELETE` (eliminación o baja lógica).
  - Códigos de estado HTTP conformes al estándar: `200 OK`, `201 Created`, `204 No Content`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`.
- **Manejo centralizado de excepciones:** Utilizar un controlador global `@RestControllerAdvice` para capturar excepciones del dominio y de validación, retornando respuestas estructuradas en conformidad con la especificación **RFC 7807 (Problem Details for HTTP APIs)**.
- **Validación declarativa:** Emplear anotaciones de `jakarta.validation` (`@NotNull`, `@NotBlank`, `@Size`, `@Positive`) en los DTOs de entrada, auditadas con `@Valid` en los métodos controladores.

#### 4. Gherkin (Especificaciones BDD de Aceptación)
Se adoptan las **Gherkin Conventions for Readable Specifications** para documentar los criterios de aceptación en los escenarios de pruebas:

- **Estructura semántica:** Utilizar las palabras clave estándar `Feature`, `Scenario`, `Given` (contexto inicial), `When` (evento o acción disparadora), `Then` (resultado esperado verificable) y `And` (condición complementaria).
- **Estilo declarativo vs. imperativo:** Los escenarios deben describir el comportamiento y valor de negocio del sistema, evitando detallar clics específicos de la interfaz de usuario o llamadas técnicas a APIs.
- **Uso de Ubiquitous Language:** Todos los sustantivos y verbos empleados en los escenarios deben corresponder exactamente a los términos formalizados en el lenguaje ubicuo de MaquiControl (ejemplo: `Fleet Administrator`, `Contractor`, `Machinery`, `Rental Order`, `Check-in`).

*Ejemplo de especificación BDD para MaquiControl:*
```gherkin
Feature: Machinery Rental Reservation
  As a Contractor
  I want to reserve a specific backhoe for my construction project
  So that I guarantee its availability on the required start date

  Scenario: Successful rental reservation for available machinery
    Given that the backhoe with ID "CAT-420F" is in "AVAILABLE" status
    And the Contractor "Harold Angello" has an active verified account
    When the Contractor submits a rental request from "2026-10-01" to "2026-10-15"
    Then the system should change the machinery status to "RESERVED"
    And generate a Rental Order with status "PENDING_CONFIRMATION"
    And send a notification email to the Fleet Administrator
```

### 5.1.4. Software Deployment Configuration

La estrategia de despliegue de MaquiControl separa el trabajo local del entorno publicado. La Landing Page y la aplicación web automatizan cada publicación con GitHub Actions; la RESTful API, desde que se migró a contenedores, se construye y publica como imagen Docker en Azure Container Registry.
- **Development (Local):** estaciones de los desarrolladores. Aplicación Angular en `http://localhost:4200` y RESTful API en Spring Boot en `http://localhost:8080/api/v1`, ejecutada con Docker Compose (imagen construida desde el `Dockerfile` del repositorio) y MySQL local (perfil `dev`).
- **Production:** productos publicados en la nube, vinculados a la rama `main` de cada repositorio y etiquetados con versiones semánticas mediante GitFlow (`release/*` y tags).

Cada producto se despliega de forma independiente:

```mermaid
flowchart LR
    subgraph GitHub ["GitHub - upc-pre-202620-1asi0729-7750-heavytech"]
        RepoLanding["Repo: maquicontrol-website\n(branch: main)"]
        RepoFrontend["Repo: maquicontrol-webapp\n(branch: main)"]
        RepoBackend["Repo: maquicontrol-platform\n(branch: main)"]
        RepoMock["Repo: maquicontrol-platform-mock\n(branch: main)"]
    end

    subgraph CI_CD ["GitHub Actions"]
        PagesBuild["GitHub Pages\ndeployment"]
        SwaBuild["Azure Static Web Apps CI/CD\n(ng build)"]
        AppServiceBuild["Build and deploy Node.js app\nto Azure Web App"]
    end

    subgraph DockerFlow ["Despliegue manual por contenedor"]
        DockerBuild["docker build / docker push\n(Dockerfile, JDK 27)"]
        ACR["Azure Container Registry\n(maquicontrolacr)"]
    end

    subgraph Cloud ["Producción"]
        Pages["Landing Page\n(GitHub Pages)"]
        Swa["Web Application SPA\n(Azure Static Web Apps - Free)"]
        Backend["RESTful API Spring Boot\n(Azure App Service - Container - Central US)"]
        MySQL["Azure Database for MySQL\nFlexible Server (Chile Central)"]
        AppService["Servicio de pagos json-server\n(Azure App Service F1 - Central US)"]
        MercadoPago["Mercado Pago\nCheckout Pro (sandbox)"]
    end

    RepoLanding --> PagesBuild --> Pages
    RepoFrontend --> SwaBuild --> Swa
    RepoBackend --> DockerBuild --> ACR --> Backend
    RepoMock --> AppServiceBuild --> AppService
    Pages -->|Enlaces a la plataforma| Swa
    Swa -->|HTTPS REST / JSON + JWT| Backend
    Backend -->|JDBC / TLS| MySQL
    Swa -->|Preferencias y consulta de pagos| AppService
    AppService --> MercadoPago
```

#### 1. Despliegue de la Landing Page
- **Plataforma seleccionada:** GitHub Pages.
- **Tipo de producto:** sitio web estático (HTML5, CSS3, JavaScript y diccionarios de traducción `i18n/en.json` e `i18n/es.json`).
- **Procedimiento de despliegue:**
  1. En el repositorio `maquicontrol-website`, ingresar a **Settings → Pages**.
  2. Seleccionar como origen la rama `main` y la carpeta raíz (`/`).
  3. Cada release de GitFlow que integra cambios en `main` dispara una nueva publicación del sitio.
- **Versión publicada:** `v4.0.1`, con los botones conectados a la aplicación web desplegada, los videos About-the-Product y About-the-Team y el enlace a los Términos del servicio.
- **URL pública de despliegue:** [https://upc-pre-202620-1asi0729-7750-heavytech.github.io/maquicontrol-website/](https://upc-pre-202620-1asi0729-7750-heavytech.github.io/maquicontrol-website/)

#### 2. Despliegue de los Web Services (RESTful API en Azure App Service como contenedor)
Desde el Sprint 3 los servicios se exponen mediante la RESTful API construida con Spring Boot 4 en el repositorio `maquicontrol-platform`. A partir de la migración a contenedores, la API se compila con JDK 27 y se empaqueta en una imagen Docker en lugar de publicarse como archivo `.jar`. La API persiste sus datos en Azure Database for MySQL y documenta sus endpoints con OpenAPI (Swagger UI).

- **Base de datos:** Azure Database for MySQL - Servidor flexible `maquicontrol-mysql` (MySQL 8, nivel *Burstable* B1ms, carga de trabajo *Desarrollo/pruebas*), base de datos `maquicontrol` y autenticación de MySQL. Se creó en la región **Chile Central**, porque la directiva de la suscripción Azure for Students solo permite las regiones `centralus`, `northcentralus`, `brazilsouth`, `chilecentral` y `westus`, y en las demás regiones permitidas no había capacidad para el servidor flexible. Las reglas de red permiten el acceso desde los servicios de Azure.
- **Imagen Docker:** el `Dockerfile` del repositorio usa una construcción multi-stage: una etapa `eclipse-temurin:27-jdk` compila el proyecto con el Maven Wrapper (`./mvnw package -DskipTests`) y una etapa final `eclipse-temurin:27-jre` copia únicamente el `.jar` resultante, ejecutándolo con un usuario no root. La imagen se construye y prueba localmente con `docker compose` (perfiles `docker-compose.container-db.yml` con MySQL en contenedor, `docker-compose.host-docker-internal.yml` apuntando al MySQL del host, y `docker-compose.prod.yml` para verificarla contra la base de datos de Azure antes de publicarla).
- **Registro de contenedores:** Azure Container Registry `maquicontrolacr` (SKU Basic, autenticación con credenciales de administrador, región Central US). La imagen se etiqueta y sube manualmente: `docker build -t maquicontrolacr.azurecr.io/maquicontrol-backend:1.0.0 .` y `docker push maquicontrolacr.azurecr.io/maquicontrol-backend:1.0.0`.
- **Plataforma de la API:** Azure App Service `maquicontrol-backend` (Linux, modo de publicación *Container*, región Central US, grupo de recursos `maquicontrol-rg`), configurado con `az webapp config container set` para extraer la imagen anterior desde el Container Registry.
- **Variables de entorno:** `DATABASE_URL`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USER`, `DATABASE_PASSWORD`, `JWT_SECRET`, `SPRING_PROFILES_ACTIVE=prod`, `PORT=8080` y `WEBSITES_PORT=8080`, configuradas únicamente en **Configuración → Variables de entorno** del App Service. Las variables `DOCKER_REGISTRY_SERVER_URL`, `DOCKER_REGISTRY_SERVER_USERNAME` y `DOCKER_REGISTRY_SERVER_PASSWORD` permiten al App Service autenticarse ante el Container Registry para extraer la imagen. Ninguna credencial se guarda en el repositorio; el perfil `prod` de Spring Boot las lee al iniciar.
- **Publicación del contenedor:** a diferencia del resto de productos, el backend ya no usa un workflow de GitHub Actions para desplegarse (se eliminó `.github/workflows/deploy-azure.yml`); la construcción y publicación de la imagen se realiza manualmente desde la estación de trabajo mediante Docker y Azure CLI, reiniciando el App Service con `az webapp restart` para aplicar la nueva imagen.
- **Verificación del despliegue:**
  - Documentación OpenAPI: [https://maquicontrol-backend-cxhsd2a4apa8bjdy.centralus-01.azurewebsites.net/swagger-ui/index.html](https://maquicontrol-backend-cxhsd2a4apa8bjdy.centralus-01.azurewebsites.net/swagger-ui/index.html)
  - Roles disponibles (endpoint público): `GET https://maquicontrol-backend-cxhsd2a4apa8bjdy.centralus-01.azurewebsites.net/api/v1/roles`

**Servicio de pagos (Fake API).** La Fake API del Sprint 2 (`maquicontrol-platform-mock`, Node 24, plan F1) se mantiene únicamente como intermediario con Mercado Pago: crea las preferencias de Checkout Pro y consulta el estado de los pagos con el token `MERCADO_PAGO_ACCESS_TOKEN`, guardado en sus variables de entorno. El resultado del pago se registra después en la RESTful API mediante `POST /api/v1/subscriptions/{subscriptionId}/payments`.

#### 3. Despliegue de la Frontend Web Application (Angular SPA)
- **Plataforma seleccionada:** Azure Static Web Apps (plan Free, región Central US).
- **Configuración de entorno de producción (`src/environments/environment.ts`):**
  ```typescript
  export const environment = {
    production: true,
    apiBaseUrl: 'https://maquicontrol-backend-cxhsd2a4apa8bjdy.centralus-01.azurewebsites.net/api/v1',
    paymentsApiBaseUrl: 'https://maquicontrol-mockapi-beaxb2dta0grcpcd.centralus-01.azurewebsites.net/api/v1',
  };
  ```
- **Configuración de enrutamiento para Single Page Application (`public/staticwebapp.config.json`):**
  Angular gestiona las rutas del lado del cliente, por lo que todas las rutas se reescriben hacia `index.html` para evitar errores 404 al recargar el navegador:
  ```json
  {
    "navigationFallback": {
      "rewrite": "/index.html"
    }
  }
  ```
- **Procedimiento de despliegue:**
  1. Crear el recurso Static Web App en Azure y vincularlo con el repositorio `maquicontrol-webapp`, rama `main`.
  2. Seleccionar el preset de compilación **Angular**, con *App location* `/` y *Output location* `dist/maquicontrol-frontend/browser`.
  3. Azure agrega el workflow `.github/workflows/azure-static-web-apps-lemon-pebble-0a946d810.yml`, que compila y publica la aplicación ante cada push a `main`.
- **URL pública de despliegue:** [https://lemon-pebble-0a946d810.4.azurestaticapps.net](https://lemon-pebble-0a946d810.4.azurestaticapps.net)

## 5.2. Landing Page, Services & Applications Implementation

Durante el Sprint 1 se desarrolló el primer incremento funcional de MaquiControl, enfocado en la implementación y despliegue de la Landing Page. El producto fue construido con HTML5, CSS3 y JavaScript, incorporando diseño responsive, contenido dirigido a los dos segmentos objetivo, planes comerciales e internacionalización en español e inglés.

Durante el Sprint 2 se implementó y desplegó la Frontend Web Application en Angular, organizada por Bounded Contexts, junto con una Fake API que expone sus servicios y la integración de pagos en modo sandbox. Además, la Landing Page se conectó con la aplicación publicada. La RESTful API en Spring Boot se mantiene planificada para los siguientes Sprints.

Durante el Sprint 3 se implementó la primera versión de los Web Services como una RESTful API en Spring Boot, organizada por Bounded Contexts con DDD y CQRS, se desplegó en Azure App Service con Azure Database for MySQL y se conectó la Frontend Web Application con ella.

### 5.2.1. Sprint 1

#### 5.2.1.1. Sprint Planning 1

El Sprint 1 comprendió el periodo del 8 al 19 de septiembre de 2026. Su objetivo principal fue implementar y publicar una primera versión funcional de la Landing Page de MaquiControl, además de consolidar los requisitos, artefactos UX/UI y decisiones de arquitectura requeridos para los siguientes incrementos del producto.

| Campo | Detalle |
|---|---|
| **Sprint #** | Sprint 1 |
| **Sprint Planning Background** | |
| Date | 2026-09-08 |
| Time | 08:00 PM |
| Location | Reunión virtual en Discord (servidor del equipo AndesHeavyTech) |
| Prepared By | Cespedes Lezcano, Carlos Gabriel |
| Attendees (to planning meeting) | Cespedes Lezcano, Carlos Gabriel / Fuentes Alvarez, Angiela Stephany / Tantalean Granda, Nicolas / Gutiérrez Lizarbe, Wilmer Sebastián / Castillo Guevara, Mathias Alejandro |
| Sprint 0 Review Summary | No aplica, es el primer Sprint del proyecto. |
| Sprint 0 Retrospective Summary | No aplica, es el primer Sprint del proyecto. |
| **Sprint Goal & User Stories** | |
| Sprint 1 Goal | *Nuestro enfoque está en* que los visitantes conozcan la propuesta de valor de MaquiControl y encuentren la información que corresponde a su tipo de negocio, en español o en inglés.<br>*Creemos que esto brinda* una comprensión clara de cómo MaquiControl les ayuda a controlar y alquilar maquinaria pesada *a* los propietarios de pequeñas empresas de alquiler de maquinaria y a los contratistas de obras.<br>*Esto se confirmará cuando* visitantes de ambos segmentos ingresen a la Landing Page publicada, lean el contenido dirigido a su segmento y lleguen a la sección de planes de suscripción. |
| User Stories | US-013 Mostrar propuesta de valor y US-014 Mostrar información por segmento. |
| Sprint 1 Velocity | 2 |
| Sum of Story Points | 2 |

#### 5.2.1.2. Aspect Leaders and Collaborators

La siguiente matriz identifica a los líderes y colaboradores de los principales aspectos trabajados durante el Sprint. Se utiliza `L` para líder y `C` para colaborador.

| Team Member | GitHub Username / Git Author | Landing Page | UX/UI Design | Requirements & Report | Architecture & Database | SCM & Deployment |
|---|---|:---:|:---:|:---:|:---:|:---:|
| Cespedes Lezcano, Carlos Gabriel | `Leikop` | L | C | L | L | C |
| Fuentes Alvarez, Angiela Stephany | `angielafuentes` | C | L | C | C |  |
| Tantalean Granda, Nicolas | `NicolasTantalean` |  | C | L |  | C |
| Castillo Guevara, Mathias Alejandro | `mathias9939` |  | C | C | C | L |
| Gutiérrez Lizarbe, Wilmer Sebastián | `WILMER SEBASTIAN` |  | C | C |  |  |

#### 5.2.1.3. Sprint Backlog 1

El Sprint Backlog se reconstruyó a partir de las User Stories seleccionadas y del historial verificable de commits. Cada User Story se descompone en varias engineering tasks estimadas entre 4 y 8 horas. Las horas corresponden a una estimación retrospectiva basada en la complejidad de cada tarea, debido a que durante este Sprint no se mantuvo un tablero público con estimaciones formales. La documentación del informe se registra en su propio repositorio y no forma parte de las engineering tasks.

| Sprint | Story ID | Story Title | Task ID | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
|---|---|---|---|---|---|---:|---|---|
| Sprint 1 | US-013 | Mostrar propuesta de valor | S1-T01 | Crear la estructura de la Landing Page | Implementar con HTML5 semántico el encabezado, el hero, los beneficios, los planes y el pie de página. | 4 | Carlos Cespedes | Done |
| Sprint 1 | US-013 | Mostrar propuesta de valor | S1-T02 | Implementar los estilos responsive | Desarrollar los estilos de la navegación, el hero y los beneficios, y adaptarlos a móviles, tablets y escritorio. | 6 | Carlos Cespedes | Done |
| Sprint 1 | US-013 | Mostrar propuesta de valor | S1-T03 | Aplicar el diseño visual del mock-up | Aplicar la paleta, la tipografía y la ilustración principal de maquinaria definidas en el mock-up. | 4 | Carlos Cespedes | Done |
| Sprint 1 | US-013 | Mostrar propuesta de valor | S1-T04 | Incorporar los planes comerciales | Agregar los planes Essential y Pro con sus beneficios, precios y llamados a la acción. | 4 | Carlos Cespedes | Done |
| Sprint 1 | US-014 | Mostrar información por segmento | S1-T05 | Implementar el contenido por segmento | Incorporar secciones diferenciadas para propietarios de empresas de alquiler y para contratistas de obras. | 4 | Carlos Cespedes | Done |
| Sprint 1 | US-014 | Mostrar información por segmento | S1-T06 | Incorporar la internacionalización | Implementar los textos en español e inglés y el cambio de idioma con JavaScript. | 5 | Carlos Cespedes | Done |

Durante el Sprint 1 no se configuró un tablero público de GitHub Projects. La trazabilidad se mantuvo mediante ramas feature, commits y merges registrados en los repositorios públicos. Como mejora de proceso, los siguientes Sprints deberán contar con un tablero público desde el inicio.

- [Repositorio del informe](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-report)
- [Repositorio de la Landing Page](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website)

#### 5.2.1.4. Development Evidence for Sprint Review

La siguiente tabla presenta los principales commits asociados con la implementación de la Landing Page. Los identificadores y mensajes provienen del historial del repositorio público.

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website | `develop` | `788fc8e` | `feat(landing): add landing page wireframe structure.` | No se registró body adicional. | 14/09/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website | `develop` | `345111b` | `feat(landing): add basic wireframe layout styles.` | No se registró body adicional. | 14/09/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website | `develop` | `fe49312` | `feat(landing): implement final mockup styles.` | No se registró body adicional. | 14/09/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website | `develop` | `1f8759e` | `feat(i18n): add English and Spanish landing page translations.` | No se registró body adicional. | 14/09/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website | `develop` | `dde212a` | `feat(landing): add machinery hero illustration.` | No se registró body adicional. | 14/09/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website | `develop` | `b81271d` | `feat(landing): add pricing plans and finalize landing page.` | No se registró body adicional. | 15/09/2026 |

#### 5.2.1.5. Execution Evidence for Sprint Review

La Landing Page se encuentra disponible públicamente y permite comprobar el incremento funcional desarrollado. La página presenta navegación interna, diseño responsive, beneficios, contenido por segmento, explicación del funcionamiento, planes comerciales, llamados a la acción y selección de idioma.

- **URL de ejecución:** [MaquiControl Landing Page](https://upc-pre-202620-1asi0729-7750-heavytech.github.io/maquicontrol-website/)
- **Tecnologías:** HTML5, CSS3 y JavaScript.
- **Resultado de verificación:** La URL pública respondió correctamente y mostró el contenido desplegado.

![Sprint 1 Landing Page Execution Evidence](assets/sprint-1-landing-page-execution.png)

#### 5.2.1.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 1 no se implementaron servicios RESTful ni se generó documentación OpenAPI/Swagger. El alcance funcional se concentró en la Landing Page y en la definición de requisitos, arquitectura, clases y modelos de base de datos que servirán como base para la implementación del backend.

La documentación de servicios será incorporada en un Sprint posterior cuando se encuentre disponible el repositorio de la RESTful API y se implementen sus primeros endpoints. Por lo tanto, esta evidencia no aplica al incremento desarrollado durante el Sprint 1.

#### 5.2.1.7. Software Deployment Evidence for Sprint Review

La Landing Page fue desplegada mediante GitHub Pages desde el repositorio público de AndesHeavyTech. El despliegue permite acceder al producto mediante HTTPS sin requerir instalación local.

| Elemento | Detalle |
|---|---|
| Producto desplegado | MaquiControl Landing Page |
| Plataforma | GitHub Pages |
| Repositorio | [maquicontrol-website](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website) |
| URL pública | [https://upc-pre-202620-1asi0729-7750-heavytech.github.io/maquicontrol-website/](https://upc-pre-202620-1asi0729-7750-heavytech.github.io/maquicontrol-website/) |
| Protocolo | HTTPS |
| Estado verificado | Disponible - HTTP 200 |
| Última versión identificada | `1.1.0` |

La captura de ejecución presentada en la sección anterior evidencia que el artefacto desplegado es accesible públicamente y carga correctamente sus recursos HTML, CSS, JavaScript e imágenes.

![Sprint 1 Landing Page Deployment Evidence](assets/sprint-1-landing-page-execution.png)

#### 5.2.1.8. Team Collaboration Insights during Sprint

Durante el Sprint 1, el equipo utilizó Git y GitHub aplicando ramas de tipo `feature`, Conventional Commits e integración sobre la rama `develop`. Las contribuciones se distribuyeron entre investigación, requisitos, UX/UI, documentación, arquitectura, configuración y desarrollo de la Landing Page.

Para el conteo se excluyeron commits de merge y se normalizaron las identidades `Carlos` y `Leikop`, debido a que corresponden al mismo integrante.

| Integrante / Identidad Git | Commits en el informe | Commits en la Landing Page | Total identificado |
|---|---:|---:|---:|
| Carlos Cespedes (`Carlos` / `Leikop`) | 29 | 7 | 36 |
| Mathias Castillo (`mathias9939`) | 13 | 0 | 13 |
| Nicolas Tantalean (`NicolasTantalean`) | 6 | 0 | 6 |
| Wilmer Gutiérrez (`WILMER SEBASTIAN`) | 5 | 0 | 5 |
| Angiela Fuentes (`Angiela Fuentes`) | 2 | 0 | 2 |

Las cantidades representan actividad registrada en los repositorios y no constituyen por sí solas una medición completa de la calidad o complejidad de las contribuciones. También deben considerarse las entrevistas, coordinación, elaboración de artefactos visuales, revisión de contenidos y demás actividades realizadas fuera del repositorio.

![Project Report Collaboration Commits](assets/project-report-collaboration-av1-commits.png)

![Project Report Collaboration Additional Commits](assets/project-report-collaboration-av1-commits-2.png)

### 5.2.2. Sprint 2

#### 5.2.2.1. Sprint Planning 2

El Sprint 2 se enfocó en construir la primera versión funcional de la aplicación web de MaquiControl, publicarla en la nube junto con los servicios que consume y conectar la Landing Page con la plataforma.

| Campo | Detalle |
|---|---|
| **Sprint #** | Sprint 2 |
| **Sprint Planning Background** | |
| Date | 2026-10-01 |
| Time | 08:00 PM |
| Location | Reunión virtual en Discord (servidor del equipo AndesHeavyTech) |
| Prepared By | Cespedes Lezcano, Carlos Gabriel |
| Attendees (to planning meeting) | Cespedes Lezcano, Carlos Gabriel / Fuentes Alvarez, Angiela Stephany / Tantalean Granda, Nicolas / Gutiérrez Lizarbe, Wilmer Sebastián / Castillo Guevara, Mathias Alejandro |
| Sprint 1 Review Summary | Se publicó en GitHub Pages la Landing Page responsive y bilingüe (versión `1.1.0`), con contenido por segmento y planes comerciales. |
| Sprint 1 Retrospective Summary | Se acordó mantener GitFlow y Conventional Commits, y se identificó como mejora contar con un tablero público desde el inicio del Sprint. |
| **Sprint Goal & User Stories** | |
| Sprint 2 Goal | *Nuestro enfoque está en* que los propietarios de flota publiquen su maquinaria y atiendan las solicitudes de alquiler, y que los contratistas encuentren, reserven y registren las horas trabajadas de los equipos que necesitan.<br>*Creemos que esto brinda* un control centralizado y actualizado de la disponibilidad de la maquinaria, de los alquileres y de las horas trabajadas *a* las pequeñas empresas de alquiler de maquinaria y a los contratistas de obras.<br>*Esto se confirmará cuando* un propietario publique una maquinaria, un contratista solicite su alquiler y el propietario lo confirme en la aplicación web publicada, y un propietario contrate un plan de suscripción. |
| User Stories | US-001, US-003, US-004, US-006, US-007, US-009, US-010, US-011, US-016, US-017, US-019, US-026, US-027, US-029, US-030, US-031, US-034, US-041 y US-042. |
| Sprint 2 Velocity | 40 |
| Sum of Story Points | 40 |

#### 5.2.2.2. Aspect Leaders and Collaborators

La matriz se elaboró a partir del historial de commits de los repositorios del Sprint. Se utiliza `L` para líder y `C` para colaborador.

| Team Member | GitHub Username / Git Author | Web Application (Angular) | Fake API & Payments | Landing Page | Architecture & Diagrams | Sprint Report | SCM & Deployment |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Cespedes Lezcano, Carlos Gabriel | `Leikop` | L | L | C | C | C | L |
| Fuentes Alvarez, Angiela Stephany | `angielafuentes` | C |  | L |  |  |  |
| Tantalean Granda, Nicolas | `NicolasTantalean` |  |  |  |  | L |  |
| Castillo Guevara, Mathias Alejandro | `mathias9939` |  |  |  | L |  |  |
| Gutiérrez Lizarbe, Wilmer Sebastián | `WILMER SEBASTIAN` |  |  |  | C |  |  |

#### 5.2.2.3. Sprint Backlog 2

Cada User Story del Sprint se descompone en varias engineering tasks estimadas entre 4 y 8 horas. Las horas corresponden a una estimación retrospectiva basada en la complejidad de cada tarea.

| Sprint | Story ID | Story Title | Task ID | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
|---|---|---|---|---|---|---:|---|---|
| Sprint 2 | US-026 | Registrar cuenta de usuario | S2-T01 | Configurar el proyecto Angular | Crear el workspace en Angular 22 con Angular Material, el shell de navegación, las clases base de infraestructura y la Fake API local. | 6 | Carlos Cespedes | Done |
| Sprint 2 | US-026 | Registrar cuenta de usuario | S2-T02 | Implementar el modelo y el endpoint de registro | Desarrollar el modelo de cuenta, los comandos, los assemblers y el endpoint de registro en la Fake API. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-026 | Registrar cuenta de usuario | S2-T03 | Crear el formulario de registro | Implementar el formulario de registro con selección de rol y validaciones de los campos. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-026 | Registrar cuenta de usuario | S2-T04 | Enlazar la Landing Page con la aplicación | Conectar los botones de registro e inicio de sesión de la Landing Page con las rutas de la aplicación web. | 4 | Angiela Fuentes | Done |
| Sprint 2 | US-027 | Iniciar sesión | S2-T05 | Implementar el inicio de sesión | Desarrollar el puerto de inicio de sesión y el interceptor HTTP que adjunta la sesión a cada solicitud. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-027 | Iniciar sesión | S2-T06 | Proteger las rutas privadas | Implementar el guard de rutas y la sección de autenticación de la barra superior. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-029 | Gestionar roles de usuario | S2-T07 | Restringir rutas por rol | Implementar `roleGuard` para separar las funciones del propietario de flota y del contratista. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-029 | Gestionar roles de usuario | S2-T08 | Adaptar la navegación al rol | Mostrar en el menú lateral solo las opciones que corresponden al rol del usuario. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-001 | Registrar maquinaria | S2-T09 | Crear el formulario de maquinaria | Desarrollar el formulario de registro de maquinaria con sus datos técnicos, tarifa y ubicación. | 5 | Carlos Cespedes | Done |
| Sprint 2 | US-001 | Registrar maquinaria | S2-T10 | Gestionar las categorías | Implementar la gestión de categorías con nombres únicos y protección de las categorías en uso. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-001 | Registrar maquinaria | S2-T11 | Enlazar la Landing Page con la gestión de flota | Conectar los enlaces de maquinaria y de gestión de flota de la Landing Page con la aplicación web. | 4 | Angiela Fuentes | Done |
| Sprint 2 | US-016 | Editar datos de maquinaria | S2-T12 | Habilitar la edición de maquinaria | Crear la ruta de edición y cargar los datos actuales de la maquinaria en el formulario. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-016 | Editar datos de maquinaria | S2-T13 | Guardar los cambios de la maquinaria | Actualizar los datos desde el catálogo del propietario y mostrar la confirmación del cambio. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-017 | Dar de baja maquinaria | S2-T14 | Implementar la baja de maquinaria | Agregar la acción de eliminación al catálogo del propietario con un diálogo de confirmación. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-017 | Dar de baja maquinaria | S2-T15 | Actualizar el catálogo tras la baja | Retirar la maquinaria dada de baja del catálogo y mostrar el resultado de la operación. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-007 | Consultar catálogo de maquinaria | S2-T16 | Mostrar el catálogo de maquinaria | Mostrar la maquinaria publicada con su estado, tarifa y la acción de alquilar. | 5 | Carlos Cespedes | Done |
| Sprint 2 | US-007 | Consultar catálogo de maquinaria | S2-T17 | Traducir la aplicación | Incorporar ngx-translate con los diccionarios `en` y `es-419` en las vistas y la navegación. | 6 | Carlos Cespedes | Done |
| Sprint 2 | US-007 | Consultar catálogo de maquinaria | S2-T18 | Mejorar la accesibilidad | Agregar etiquetas ARIA y corregir el contraste de los componentes del catálogo y la navegación. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-030 | Actualizar perfil | S2-T19 | Implementar el modelo de perfil | Desarrollar el modelo y la infraestructura de perfil y organización. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-030 | Actualizar perfil | S2-T20 | Crear las vistas de perfil | Implementar las vistas para consultar y actualizar el perfil y la organización. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-004 | Crear una reserva | S2-T21 | Implementar el modelo de alquiler | Desarrollar el modelo de alquiler con su periodo, su monto y su estado. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-004 | Crear una reserva | S2-T22 | Crear la página de solicitud de alquiler | Implementar la solicitud con validación de fechas y de disponibilidad de la maquinaria. | 5 | Carlos Cespedes | Done |
| Sprint 2 | US-019 | Aprobar o rechazar reservas | S2-T23 | Listar las solicitudes pendientes | Mostrar al propietario las solicitudes pendientes de sus maquinarias. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-019 | Aprobar o rechazar reservas | S2-T24 | Confirmar reservas | Permitir que el propietario confirme una solicitud pendiente y actualizar su estado. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-006 | Cancelar una reserva | S2-T25 | Cancelar reservas | Permitir la cancelación de una reserva registrando su motivo. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-006 | Cancelar una reserva | S2-T26 | Liberar la disponibilidad | Liberar el periodo reservado de la maquinaria cuando la reserva se cancela. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-009 | Consultar reservas por obra | S2-T27 | Filtrar las reservas por participante | Mostrar solo las reservas en las que el usuario es solicitante o propietario de la maquinaria. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-009 | Consultar reservas por obra | S2-T28 | Crear la vista de reservas | Implementar la lista de reservas con su periodo, maquinaria y estado. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-031 | Programar mantenimientos preventivos | S2-T29 | Implementar el modelo de mantenimiento | Desarrollar el modelo y la infraestructura de los mantenimientos programados. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-031 | Programar mantenimientos preventivos | S2-T30 | Crear la página de programación | Implementar la página para programar un mantenimiento preventivo de una maquinaria. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-003 | Gestionar mantenimiento | S2-T31 | Actualizar el estado por mantenimiento | Marcar la maquinaria como en mantenimiento al iniciar el trabajo y liberarla al completarlo. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-003 | Gestionar mantenimiento | S2-T32 | Bloquear el alquiler en mantenimiento | Impedir que se solicite el alquiler de una maquinaria mientras está en mantenimiento. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-034 | Reportar avería en obra | S2-T33 | Crear el formulario de avería | Desarrollar el formulario de reporte de avería asociado a una maquinaria. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-034 | Reportar avería en obra | S2-T34 | Listar las averías reportadas | Mostrar al propietario las averías reportadas de cada maquinaria. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-010 | Registrar horas trabajadas | S2-T35 | Implementar el modelo de operación | Desarrollar el modelo de operación de servicio y sus horas trabajadas. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-010 | Registrar horas trabajadas | S2-T36 | Crear el formulario de horas | Implementar el formulario para registrar las horas trabajadas de una operación. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-011 | Validar horas trabajadas | S2-T37 | Validar las horas registradas | Permitir que el propietario valide las horas registradas de una operación. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-011 | Validar horas trabajadas | S2-T38 | Mostrar el estado de las horas | Indicar en la lista de operaciones si las horas están pendientes o validadas. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-041 | Consultar planes de suscripción | S2-T39 | Crear la página de planes | Implementar la vista de los planes Essential y Pro con sus beneficios y precios. | 4 | Angiela Fuentes | Done |
| Sprint 2 | US-041 | Consultar planes de suscripción | S2-T40 | Enlazar los planes de la Landing Page | Conectar los botones de planes de la Landing Page con la contratación en la aplicación web. | 4 | Angiela Fuentes | Done |
| Sprint 2 | US-041 | Consultar planes de suscripción | S2-T41 | Separar las traducciones de la Landing Page | Mover los textos a `i18n/en.json` e `i18n/es.json` y apuntar los enlaces a la aplicación desplegada. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-042 | Contratar un plan de suscripción | S2-T42 | Crear las preferencias de pago | Crear las preferencias de Checkout Pro de Mercado Pago desde la Fake API. | 5 | Carlos Cespedes | Done |
| Sprint 2 | US-042 | Contratar un plan de suscripción | S2-T43 | Confirmar el pago de la suscripción | Redirigir al pago en modo sandbox y confirmar el resultado del pago en la aplicación. | 4 | Carlos Cespedes | Done |
| Sprint 2 | US-042 | Contratar un plan de suscripción | S2-T44 | Desplegar los productos | Publicar la Fake API en Azure App Service, la aplicación en Azure Static Web Apps y los releases `1.0.0` (frontend) y `v2.0.0` (Landing Page). | 6 | Carlos Cespedes | Done |

- [Repositorio de la Frontend Web Application](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp)
- [Repositorio de la Fake API](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform-mock)
- [Repositorio de la Landing Page](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website)

#### 5.2.2.4. Development Evidence for Sprint Review

La tabla presenta los commits principales del Sprint. Los identificadores y mensajes provienen del historial de cada repositorio.

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `a9c3c5c` | `chore(project): initialize Angular workspace` | No se registró body adicional. | 01/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `c73db7a` | `feat(shared): add the application shell and navigation.` | No se registró body adicional. | 01/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `3d039c5` | `feat(fleet-management): display the machinery catalog.` | No se registró body adicional. | 01/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `251137e` | `feat(identity-access-management): add UserAccount aggregate model.` | No se registró body adicional. | 06/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `a35ae2f` | `feat(identity-access-management): add the identityAccessGuard route guard.` | No se registró body adicional. | 06/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `5b3e346` | `feat(fleet-management): add publish, edit and delete actions to the machinery catalog.` | No se registró body adicional. | 06/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `f9d49c9` | `feat(profiles-management): add profile page and organization form views` | No se registró body adicional. | 06/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `58fd436` | `feat(rental-management): add rental request page and reservation list, gated by ownership` | No se registró body adicional. | 06/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `6310df8` | `feat: add plans page` | No se registró body adicional. | 07/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `6311df0` | `feat(maintenance-management): add maintenance schedule page and breakdown report form` | No se registró body adicional. | 07/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `3bf8343` | `feat(operations-management): add service operation page and worked hours form` | No se registró body adicional. | 07/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `bd07544` | `feat(shared): add ngx-translate with en and es-419 dictionaries and language switcher` | No se registró body adicional. | 07/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `019b1a1` | `feat(identity-access-management): add role-based access and replace machinery type with category` | No se registró body adicional. | 07/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `52cdfe0` | `feat(subscription-management): add subscription plans with Mercado Pago sandbox checkout` | No se registró body adicional. | 07/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `86f98cd` | `feat(fleet-management): add category management with unique names and in-use protection` | No se registró body adicional. | 07/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `ea50db1` | `fix(maintenance-management): mark machinery as in maintenance while in progress and remove code comments` | No se registró body adicional. | 07/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `5230f71` | `feat(shared): add ARIA labels and contrast fixes, and show only the user's own reservations` | No se registró body adicional. | 07/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `065ac7b` | `chore(release): bump version to 1.0.0 and set node engine for deployment` | No se registró body adicional. | 07/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform-mock | `main` | `2a54743` | `chore: add the mock API as its own deployable project` | No se registró body adicional. | 07/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform-mock | `main` | `e1bb8fd` | `feat(payments): add Mercado Pago sandbox checkout and payment confirmation endpoints` | No se registró body adicional. | 07/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website | `develop` | `d9654ee` | `feat: connect landing page to platform` | No se registró body adicional. | 06/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website | `develop` | `5d0961c` | `feat: connect plans buttons` | No se registró body adicional. | 07/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website | `develop` | `2fa0cd0` | `feat(landing): move translations to i18n files and link to deployed platform` | No se registró body adicional. | 07/10/2026 |

#### 5.2.2.5. Execution Evidence for Sprint Review

La aplicación web se encuentra disponible públicamente. Al ingresar, el usuario se registra como propietario de flota o contratista y accede a las funciones de su rol:

- **Propietario de flota:** registro, edición y eliminación de maquinaria; gestión de categorías; confirmación y cancelación de reservas; programación de mantenimientos; validación de horas trabajadas; perfil y organización; contratación de planes con Mercado Pago (sandbox).
- **Contratista:** consulta del catálogo, solicitud de alquiler de maquinaria disponible, consulta de sus reservas, reporte de averías y registro de horas trabajadas.
- **Ambos roles:** cambio de idioma entre inglés y español, y cierre de sesión.

| Producto | URL de ejecución |
|---|---|
| Frontend Web Application | [https://lemon-pebble-0a946d810.4.azurestaticapps.net](https://lemon-pebble-0a946d810.4.azurestaticapps.net) |
| Landing Page | [https://upc-pre-202620-1asi0729-7750-heavytech.github.io/maquicontrol-website/](https://upc-pre-202620-1asi0729-7750-heavytech.github.io/maquicontrol-website/) |

![Sprint 2 Web Application Execution Evidence](assets/sprint-2-web-application-execution.png)

#### 5.2.2.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 2 los servicios se exponen mediante una Fake API construida con json-server. Todas las colecciones aceptan las operaciones `GET`, `POST`, `PUT`, `PATCH` y `DELETE` bajo el prefijo `/api/v1`. Por ser una Fake API, no se generó documentación OpenAPI/Swagger; esta se incorporará con la RESTful API en Spring Boot.

**URL base:** `https://maquicontrol-mockapi-beaxb2dta0grcpcd.centralus-01.azurewebsites.net/api/v1`

| Bounded Context | Endpoint | Acciones utilizadas por la aplicación |
|---|---|---|
| Identity & Access Management | `/roles`, `/user-accounts` | Consultar roles y validar credenciales en el inicio de sesión. |
| Identity & Access Management | `POST /authentication/sign-up` | Registrar una cuenta de usuario (reescrito hacia `/user-accounts`). |
| Profiles Management | `/profiles`, `/organizations` | Consultar y actualizar el perfil y la organización del usuario. |
| Fleet Management | `/machinery`, `/categories` | Registrar, consultar, actualizar y eliminar maquinarias y categorías. |
| Rental Management | `/rentals` | Solicitar, confirmar, cancelar y listar reservas. |
| Maintenance Management | `/maintenances` | Programar, iniciar y completar mantenimientos. |
| Operations Management | `/service-operations` | Registrar y validar horas trabajadas. |
| Subscription Management | `/plans`, `/subscriptions` | Consultar planes y registrar suscripciones. |
| Billing Management | `POST /payments/checkout-preferences` | Crear la preferencia de Checkout Pro de Mercado Pago (sandbox) y obtener la URL de pago. |
| Billing Management | `GET /payments/{paymentId}` | Consultar el estado de un pago directamente en Mercado Pago. |
| Plataforma | `GET /health` | Comprobar que el servicio está en ejecución. |

**Ejemplo de solicitud:** `GET /api/v1/machinery/1`

```json
{
  "id": 1,
  "ownerProfileId": 1,
  "categoryId": 1,
  "name": "Excavadora CAT 320",
  "brand": "Caterpillar",
  "model": "320",
  "manufactureYear": 2022,
  "hourlyRate": { "amount": 280, "currency": "PEN" },
  "status": "AVAILABLE"
}
```

#### 5.2.2.7. Software Deployment Evidence for Sprint Review

Los tres productos se publicaron con despliegue automático desde la rama `main` de cada repositorio, según la configuración descrita en el punto 5.1.4.

| Producto desplegado | Plataforma | Repositorio | URL pública | Versión |
|---|---|---|---|---|
| Landing Page | GitHub Pages | [maquicontrol-website](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website) | [Landing Page](https://upc-pre-202620-1asi0729-7750-heavytech.github.io/maquicontrol-website/) | `v2.0.0` |
| Frontend Web Application | Azure Static Web Apps (Free) | [maquicontrol-webapp](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp) | [Web Application](https://lemon-pebble-0a946d810.4.azurestaticapps.net) | `1.0.0` |
| Fake API | Azure App Service (F1, Central US) | [maquicontrol-platform-mock](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform-mock) | [Fake API](https://maquicontrol-mockapi-beaxb2dta0grcpcd.centralus-01.azurewebsites.net/api/v1/health) | — |

Durante el despliegue se resolvieron dos incidencias: la política de regiones de la suscripción Azure for Students rechazó la región East US 2, por lo que los recursos se crearon en Central US; y se agregó `staticwebapp.config.json` para que las rutas de Angular no devuelvan 404 al recargar la página.

![Sprint 2 Deployment Evidence](assets/sprint-2-deployment-evidence.png)

#### 5.2.2.8. Team Collaboration Insights during Sprint

Durante el Sprint 2 el equipo aplicó GitFlow con ramas `feature` y `release`, Conventional Commits e integración sobre `develop`. Las versiones publicadas se etiquetaron como `v1.0.0` en el frontend y `v2.0.0` en la Landing Page. Para el conteo se consideraron los commits del 01/10/2026 al 07/10/2026, se excluyeron los commits de merge y se normalizaron las identidades `Carlos`, `Leikop` y `leikop`, que corresponden al mismo integrante. El conteo del informe tiene corte en el commit `b9f368e`.

| Integrante / Identidad Git | Commits en el Informe | Commits en el Frontend | Commits en la Fake API | Commits en la Landing Page | Total identificado |
|---|---:|---:|---:|---:|---:|
| Carlos Cespedes (`Carlos` / `Leikop`) | 5 | 98 | 4 | 1 | 108 |
| Nicolas Tantalean (`NicolasTantalean`) | 11 | 0 | 0 | 0 | 11 |
| Angiela Fuentes (`angielafuentes`) | 0 | 1 | 0 | 4 | 5 |
| Mathias Castillo (`mathias9939`) | 2 | 0 | 0 | 0 | 2 |
| Wilmer Gutiérrez (`WILMER SEBASTIAN`) | 1 | 0 | 0 | 0 | 1 |

Las cantidades representan la actividad registrada en los repositorios y no miden por sí solas la calidad o complejidad de cada aporte.

![Sprint 2 Frontend Commits](assets/sprint-2-frontend-commits.png)

### 5.2.3. Sprint 3

#### 5.2.3.1. Sprint Planning 3

El Sprint 3 se enfocó en construir la primera versión de los Web Services de MaquiControl como una RESTful API en Spring Boot, desplegarla en Azure con una base de datos MySQL y conectar la aplicación web con ella en lugar de la Fake API.

| Campo | Detalle |
|---|---|
| **Sprint #** | Sprint 3 |
| **Sprint Planning Background** | |
| Date | 2026-11-04 |
| Time | 08:00 PM |
| Location | Reunión virtual en Discord (servidor del equipo AndesHeavyTech) |
| Prepared By | Cespedes Lezcano, Carlos Gabriel |
| Attendees (to planning meeting) | Cespedes Lezcano, Carlos Gabriel / Fuentes Alvarez, Angiela Stephany / Tantalean Granda, Nicolas / Gutiérrez Lizarbe, Wilmer Sebastián / Castillo Guevara, Mathias Alejandro |
| Sprint 2 Review Summary | Se publicaron la aplicación web `1.0.0` en Azure Static Web Apps, la Fake API en Azure App Service y la Landing Page `v2.0.0`. Los flujos de flota, alquileres, mantenimiento, operaciones y suscripciones funcionaron con datos simulados y pagos de Mercado Pago en modo sandbox. |
| Sprint 2 Retrospective Summary | La Fake API no validaba reglas de negocio ni permisos: cualquier usuario podía modificar datos ajenos y el inicio de sesión era simulado. Se acordó implementar las reglas en el backend, repartir los Bounded Contexts entre los integrantes y alinear primero los nombres de comandos del Capítulo IV con el código. |
| **Sprint Goal & User Stories** | |
| Sprint 3 Goal | *Nuestro enfoque está en* que propietarios y contratistas completen todo el ciclo de alquiler con su propia cuenta, viendo solo sus alquileres, sin reservas que se crucen en las mismas fechas y con el estado de cada maquinaria actualizado cuando se alquila o entra a mantenimiento.<br>*Creemos que esto brinda* confianza en que la información de su flota, de sus alquileres y de sus pagos es correcta y está protegida *a* las pequeñas empresas de alquiler de maquinaria y a los contratistas de obras.<br>*Esto se confirmará cuando* un propietario y un contratista, cada uno con su cuenta, completen en la aplicación publicada la solicitud, la confirmación y el registro de horas de un alquiler, y al volver a ingresar encuentren la misma información. |
| User Stories | TS-001, TS-002, TS-003, TS-004, TS-005, TS-007, US-002, US-005, US-022, US-023 y US-044. |
| Sprint 3 Velocity | 28 |
| Sum of Story Points | 28 |

#### 5.2.3.2. Aspect Leaders and Collaborators

La matriz se elaboró a partir del historial de commits del repositorio `maquicontrol-platform` y de los demás repositorios del Sprint. Se utiliza `L` para líder y `C` para colaborador.

| Team Member | GitHub Username / Git Author | IAM & Profiles API | Fleet & Rental API | Maintenance API | Operations, Subscription & Billing API | Web App Integration | SCM & Deployment | Sprint Report |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Cespedes Lezcano, Carlos Gabriel | `leikop` | C | L | L | C | L | L | L |
| Tantalean Granda, Nicolas | `NicolasTantalean` | L |  |  |  |  |  |  |
| Castillo Guevara, Mathias Alejandro | `mathias9939` |  | C |  | L |  |  |  |
| Gutiérrez Lizarbe, Wilmer Sebastián | `Wilmer Sebastián Gutiérrez Lizarbe` | C | C |  |  |  |  |  |
| Fuentes Alvarez, Angiela Stephany | `angielafuentes` |  |  |  |  | C |  |  |

#### 5.2.3.3. Sprint Backlog 3

El Sprint Backlog 3 se gestionó en un tablero de Trello, donde se registraron las User Stories del Sprint, sus engineering tasks y el estado de cada una.

**Tablero de Trello del Sprint 3:** [AI-TODU AV2 - Sprint 3](https://trello.com/b/82JkmgZH/ai-todu-av2-sprint-3)

Cada User Story del Sprint se descompone en varias engineering tasks estimadas entre 4 y 8 horas. Las horas corresponden a una estimación retrospectiva basada en la complejidad de cada tarea.

| Sprint | Story ID | Story Title | Task ID | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
|---|---|---|---|---|---|---:|---|---|
| Sprint 3 | TS-001 | Consultar maquinarias mediante API | S3-T01 | Configurar el proyecto Spring Boot | Crear el proyecto con Spring Boot 4 y Java 27, perfiles `dev` y `prod`, estrategia de nombres en snake case y OpenAPI. | 6 | Carlos Cespedes | Done |
| Sprint 3 | TS-001 | Consultar maquinarias mediante API | S3-T02 | Implementar la base compartida | Desarrollar la raíz de agregado, `Result`, el manejo de errores con `ProblemDetail` y el outbox transaccional. | 6 | Carlos Cespedes | Done |
| Sprint 3 | TS-001 | Consultar maquinarias mediante API | S3-T03 | Implementar los agregados de Fleet Management | Desarrollar los agregados `Machinery` y `Category` con sus value objects y reglas. | 6 | Carlos Cespedes | Done |
| Sprint 3 | TS-001 | Consultar maquinarias mediante API | S3-T04 | Exponer los endpoints de flota | Publicar los endpoints de maquinaria y categorías y el *seeding* de categorías. | 5 | Carlos Cespedes | Done |
| Sprint 3 | TS-001 | Consultar maquinarias mediante API | S3-T05 | Conectar la flota de la aplicación web | Reemplazar la Fake API por la RESTful API en el catálogo y en la gestión de maquinaria. | 6 | Carlos Cespedes | Done |
| Sprint 3 | TS-001 | Consultar maquinarias mediante API | S3-T06 | Desplegar la RESTful API | Crear el servidor MySQL flexible en Chile Central y el App Service en Central US, y publicar la imagen Docker de la API. | 6 | Carlos Cespedes | Done |
| Sprint 3 | TS-002 | Registrar reservas mediante API | S3-T07 | Implementar el agregado Rental | Desarrollar el agregado `Rental` con su periodo, estados y eventos de dominio. | 6 | Carlos Cespedes | Done |
| Sprint 3 | TS-002 | Registrar reservas mediante API | S3-T08 | Exponer los endpoints de reservas | Publicar los endpoints de reservas y la ACL hacia Fleet Management. | 5 | Carlos Cespedes | Done |
| Sprint 3 | TS-002 | Registrar reservas mediante API | S3-T09 | Corregir permisos y nombres de reservas | Restringir lecturas y acciones a los participantes y renombrar comandos y queries según el Catálogo de comandos. | 5 | Carlos Cespedes | Done |
| Sprint 3 | TS-002 | Registrar reservas mediante API | S3-T10 | Consultar los alquileres de la flota | Agregar `ViewFleetRentalsQuery` para que el propietario vea todos los alquileres de sus maquinarias. | 4 | Carlos Cespedes | Done |
| Sprint 3 | TS-002 | Registrar reservas mediante API | S3-T11 | Conectar los alquileres de la aplicación web | Reemplazar la Fake API por la RESTful API en la solicitud, confirmación y cancelación de reservas. | 5 | Carlos Cespedes | Done |
| Sprint 3 | TS-003 | Validar conflictos de reservas en la API | S3-T12 | Implementar la regla de no superposición | Rechazar en el agregado `Rental` los periodos que se crucen con reservas confirmadas. | 4 | Carlos Cespedes | Done |
| Sprint 3 | TS-003 | Validar conflictos de reservas en la API | S3-T13 | Validar el periodo en la aplicación web | Validar las fechas del periodo y las transiciones de estado de la reserva en la aplicación web. | 4 | Angiela Fuentes | Done |
| Sprint 3 | TS-004 | Validar datos incorrectos en la API | S3-T14 | Probar las reglas de ubicación y periodo | Cubrir con pruebas unitarias las reglas de ubicación de la maquinaria y del periodo de alquiler. | 4 | Wilmer Gutiérrez | Done |
| Sprint 3 | TS-004 | Validar datos incorrectos en la API | S3-T15 | Probar las reglas de roles y contacto | Cubrir con pruebas unitarias las reglas de roles de usuario y de datos de contacto del perfil. | 4 | Wilmer Gutiérrez | Done |
| Sprint 3 | TS-005 | Autenticación basada en JWT | S3-T16 | Implementar el registro de cuentas | Desarrollar el agregado `UserAccount`, sus roles y el hash de contraseñas con BCrypt. | 6 | Nicolas Tantalean | Done |
| Sprint 3 | TS-005 | Autenticación basada en JWT | S3-T17 | Implementar el inicio de sesión con JWT | Emitir tokens JWT y configurar la seguridad *stateless* de la API. | 6 | Nicolas Tantalean | Done |
| Sprint 3 | TS-005 | Autenticación basada en JWT | S3-T18 | Proteger los endpoints por rol | Configurar `@PreAuthorize` por rol y resolver el perfil del usuario a partir del token en cada contexto. | 4 | Carlos Cespedes | Done |
| Sprint 3 | TS-005 | Autenticación basada en JWT | S3-T19 | Implementar Profiles Management | Desarrollar el agregado `Profile`, la entidad `Organization`, la ACL hacia IAM y sus endpoints. | 6 | Carlos Cespedes | Done |
| Sprint 3 | TS-005 | Autenticación basada en JWT | S3-T20 | Conectar la autenticación de la aplicación web | Reemplazar el inicio de sesión simulado por la RESTful API y enviar el JWT como bearer token. | 5 | Carlos Cespedes | Done |
| Sprint 3 | US-002 | Consultar disponibilidad | S3-T21 | Exponer la consulta de disponibilidad | Publicar la consulta de disponibilidad de una maquinaria para un periodo. | 4 | Carlos Cespedes | Done |
| Sprint 3 | US-002 | Consultar disponibilidad | S3-T22 | Publicar los eventos de alquiler | Actualizar el estado de la maquinaria cuando un alquiler se confirma, inicia o termina, mediante eventos de integración. | 5 | Mathias Castillo | Done |
| Sprint 3 | US-002 | Consultar disponibilidad | S3-T23 | Implementar Maintenance Management | Desarrollar el agregado `Maintenance`, los reportes de avería y la programación preventiva por horas acumuladas. | 7 | Carlos Cespedes | Done |
| Sprint 3 | US-002 | Consultar disponibilidad | S3-T24 | Actualizar la disponibilidad por mantenimiento | Cambiar el estado de la maquinaria al iniciar, completar o cancelar un mantenimiento. | 4 | Carlos Cespedes | Done |
| Sprint 3 | US-005 | Evitar reservas duplicadas | S3-T25 | Verificar la disponibilidad al confirmar | Comprobar al confirmar una reserva pendiente que no exista otra confirmada en el mismo periodo. | 4 | Carlos Cespedes | Done |
| Sprint 3 | US-005 | Evitar reservas duplicadas | S3-T26 | Mostrar los conflictos en la aplicación web | Mostrar en la aplicación web los mensajes de error que devuelve la API ante una reserva duplicada. | 4 | Carlos Cespedes | Done |
| Sprint 3 | US-022 | Emitir comprobante de pago | S3-T27 | Implementar Operations Management | Desarrollar el agregado `ServiceOperation` y el registro de horas trabajadas. | 6 | Mathias Castillo | Done |
| Sprint 3 | US-022 | Emitir comprobante de pago | S3-T28 | Validar las horas para la facturación | Implementar la validación de horas y los eventos hacia Rental y Billing que originan el comprobante. | 5 | Mathias Castillo | Done |
| Sprint 3 | US-023 | Aplicar penalizaciones por mora | S3-T29 | Implementar las penalidades por mora | Desarrollar el agregado `LatePenalty` y sus endpoints. | 5 | Mathias Castillo | Done |
| Sprint 3 | US-023 | Aplicar penalizaciones por mora | S3-T30 | Aplicar la política de mora | Calcular la penalidad cuando un alquiler termina después de la fecha acordada y cubrirla con pruebas de dominio. | 4 | Mathias Castillo | Done |
| Sprint 3 | TS-007 | Endpoint para facturación fiscal | S3-T31 | Implementar el agregado Invoice | Desarrollar el agregado `Invoice`, su persistencia y sus endpoints. | 6 | Mathias Castillo | Done |
| Sprint 3 | TS-007 | Endpoint para facturación fiscal | S3-T32 | Integrar la emisión con SUNAT | Implementar la ACL hacia SUNAT y las políticas de emisión de comprobantes. | 5 | Mathias Castillo | Done |
| Sprint 3 | US-044 | Consultar estado de la suscripción | S3-T33 | Implementar Subscription Management | Desarrollar los planes, la suscripción y sus endpoints. | 6 | Mathias Castillo | Done |
| Sprint 3 | US-044 | Consultar estado de la suscripción | S3-T34 | Integrar Mercado Pago | Implementar la ACL de Mercado Pago y la confirmación del pago de la suscripción. | 6 | Mathias Castillo | Done |
| Sprint 3 | US-044 | Consultar estado de la suscripción | S3-T35 | Validar el pago de la suscripción | Validar el monto y el pagador al confirmar el pago y restringir la consulta de la suscripción a su dueño. | 4 | Carlos Cespedes | Done |

- [Repositorio de la RESTful API](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform)
- [Repositorio de la Frontend Web Application](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp)

#### 5.2.3.4. Development Evidence for Sprint Review

La tabla presenta los commits principales del Sprint. Los identificadores y mensajes provienen del historial de cada repositorio.

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `fad5928` | `chore: initial commit.` | No se registró body adicional. | 05/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `4d5fd58` | `feat(shared): add transactional outbox for domain events.` | No se registró body adicional. | 05/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `4447220` | `feat(shared): add problem detail error handling, health endpoint, and message bundles.` | No se registró body adicional. | 05/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `ac367cc` | `test(fleet-rental): cover location and rental period rules.` | No se registró body adicional. | 05/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `c698298` | `feat(iam): add JWT sign-in and stateless security.` | No se registró body adicional. | 06/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `3a652bf` | `feat(iam): add sign up, sign in, roles, and signed-in account endpoints.` | No se registró body adicional. | 07/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `091e02f` | `feat(profiles): add profile and organization endpoints and profiles context facade.` | No se registró body adicional. | 07/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `195a3d6` | `feat(fleet): add persistence adapters, machinery and category endpoints, and fleet context facade.` | No se registró body adicional. | 07/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `1ea7973` | `feat(rental): add persistence adapter, integration events, and rental endpoints.` | No se registró body adicional. | 07/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `8b4670f` | `feat(operations): implement REST resources, assemblers and service operations controller` | No se registró body adicional. | 07/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `fb630e4` | `feat(subscription): implement persistence adapters, REST controllers and unit tests` | No se registró body adicional. | 07/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `9234c85` | `feat(billing): implement persistence adapters, REST controllers and domain unit tests` | No se registró body adicional. | 07/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `e420ad3` | `feat(maintenance): add maintenance endpoints.` | No se registró body adicional. | 08/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `904a2c2` | `fix(subscription): validate payer and amount on checkout and restrict subscription reads to its owner` | No se registró body adicional. | 10/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `b07db37` | `refactor(rental): rename reservation commands and queries as in the design catalog and show a rental only to its participants` | No se registró body adicional. | 10/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `55427c0` | `feat(maintenance): split start and cancel commands, add breakdown reports resource and schedule preventive maintenance by accumulated hours` | No se registró body adicional. | 10/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `0fecf9b` | `chore(build): target Java 21 LTS to match the report and ease cloud deployment` | No se registró body adicional. | 11/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `1539699` | `ci(deploy): add GitHub Actions workflow to deploy the backend to Azure App Service` | No se registró body adicional. | 11/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform | `main` | `bbe4aa1` | `feat(rental): let fleet owners view every rental of their machinery` | No se registró body adicional. | 13/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `546e2e0` | `fix(rental-management): validate rental period dates` | No se registró body adicional. | 13/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `develop` | `8a4a7ea` | `fix(rental-management): validate reservation status transitions` | No se registró body adicional. | 13/10/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `main` | `4f57791` | `chore: remove the json-server mock now that the app uses the real backend` | No se registró body adicional. | 13/11/2026 |
| upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp | `main` | `6cb9c03` | `feat: connect the web app to the MaquiControl RESTful API` | Sign-in, sign-up, profiles, organizations, fleet, rentals, maintenance, service operations and subscriptions now call the Spring Boot backend deployed on Azure, with the JWT sent as a bearer token. | 13/11/2026 |

#### 5.2.3.5. Execution Evidence for Sprint Review

La aplicación web desplegada ahora consume la RESTful API. El usuario se registra con su rol, inicia sesión con un token JWT emitido por el backend y solo puede consultar o modificar los datos que le corresponden:

- **Propietario de flota:** registra su perfil, categorías y maquinarias; confirma o rechaza las solicitudes de alquiler y ve todos los alquileres de su flota; programa, inicia y completa mantenimientos con su técnico responsable; valida o rechaza las horas trabajadas y completa la operación; contrata un plan con Mercado Pago (sandbox).
- **Contratista:** registra su perfil, consulta el catálogo, solicita el alquiler de una maquinaria disponible, inicia la operación de servicio, registra sus horas trabajadas y reporta averías.
- **Reglas aplicadas por el backend:** una reserva no puede superponerse con otra confirmada; la maquinaria pasa a *Rented* o *In maintenance* mediante eventos de integración; solo los participantes de un alquiler pueden ver su operación; los errores de validación se muestran en el idioma del usuario.

| Producto | URL de ejecución |
|---|---|
| Frontend Web Application | [https://lemon-pebble-0a946d810.4.azurestaticapps.net](https://lemon-pebble-0a946d810.4.azurestaticapps.net) |
| RESTful API (Swagger UI) | [https://maquicontrol-backend-cxhsd2a4apa8bjdy.centralus-01.azurewebsites.net/swagger-ui/index.html](https://maquicontrol-backend-cxhsd2a4apa8bjdy.centralus-01.azurewebsites.net/swagger-ui/index.html) |
| Landing Page | [https://upc-pre-202620-1asi0729-7750-heavytech.github.io/maquicontrol-website/](https://upc-pre-202620-1asi0729-7750-heavytech.github.io/maquicontrol-website/) |

Catálogo del propietario con la maquinaria registrada en la API:

![Sprint 3 Web Application Machinery](assets/sprint-3-web-application-machinery.png)

Reserva confirmada vista por el contratista:

![Sprint 3 Web Application Reservations](assets/sprint-3-web-application-reservations.png)

Operación de servicio con horas trabajadas validadas por el propietario:

![Sprint 3 Web Application Operation](assets/sprint-3-web-application-operation.png)

#### 5.2.3.6. Services Documentation Evidence for Sprint Review

La RESTful API documenta todos sus endpoints con OpenAPI 3 mediante springdoc. Swagger UI permite autenticarse con el botón **Authorize** (esquema *bearer* JWT) y probar cada operación. Todas las rutas usan el prefijo `/api/v1`, aceptan y devuelven JSON, y responden los errores con el formato `ProblemDetail` (RFC 9457).

**URL base:** `https://maquicontrol-backend-cxhsd2a4apa8bjdy.centralus-01.azurewebsites.net/api/v1`

| Bounded Context | Endpoint | Acciones implementadas | Rol requerido |
|---|---|---|---|
| Identity & Access Management | `POST /authentication/sign-up`, `POST /authentication/sign-in` | Registrar una cuenta con su rol e iniciar sesión obteniendo el token JWT. | Público |
| Identity & Access Management | `GET /roles`, `GET /user-accounts/me` | Consultar los roles y la cuenta autenticada. | Público / Autenticado |
| Profiles Management | `POST`, `PUT /profiles/{profileId}`, `GET /profiles/me` | Crear, actualizar y consultar el perfil propio. | Autenticado |
| Profiles Management | `POST`, `PUT /organizations/{organizationId}` | Registrar y actualizar la organización vinculada al perfil. | Autenticado |
| Fleet Management | `GET /machinery`, `GET /machinery/mine` | Consultar el catálogo y la flota propia. | Autenticado / Fleet Owner |
| Fleet Management | `POST`, `PUT /machinery/{machineryId}`, `PATCH /machinery/{machineryId}/status`, `DELETE /machinery/{machineryId}` | Registrar, actualizar, cambiar el estado y eliminar maquinaria. | Fleet Owner |
| Fleet Management | `GET`, `POST`, `PUT /categories/{categoryId}`, `DELETE /categories/{categoryId}` | Consultar y gestionar categorías. | Autenticado / Fleet Owner |
| Rental Management | `POST /rentals` | Solicitar el alquiler de una maquinaria. | Contractor |
| Rental Management | `PATCH /rentals/{rentalId}/status` | Confirmar, rechazar o cancelar una reserva. | Participante |
| Rental Management | `GET /rentals/my-reservations`, `GET /rentals/pending-requests`, `GET /rentals/fleet-rentals` | Consultar las reservas propias, las solicitudes pendientes y todos los alquileres de la flota. | Contractor / Fleet Owner |
| Rental Management | `GET /rentals/availability`, `GET /rentals/{rentalId}` | Verificar la disponibilidad de una maquinaria y consultar una reserva. | Autenticado / Participante |
| Maintenance Management | `GET`, `POST /maintenances`, `PATCH /maintenances/{maintenanceId}/status`, `GET /maintenances/pending`, `GET /maintenances/history` | Programar, iniciar, completar y cancelar mantenimientos y consultar los pendientes y el historial. | Fleet Owner |
| Maintenance Management | `POST`, `GET /breakdown-reports` | Reportar una avería en obra y consultar los reportes. | Contractor / Fleet Owner |
| Operations Management | `GET`, `POST /service-operations`, `PATCH /service-operations/{operationId}/status` | Iniciar, consultar y completar operaciones de servicio. | Participante |
| Operations Management | `POST /service-operations/{operationId}/worked-hours`, `PATCH /service-operations/{operationId}/worked-hours/{workedHoursId}/status` | Registrar horas trabajadas y validarlas o rechazarlas. | Contractor / Fleet Owner |
| Subscription Management | `GET /plans` | Consultar los planes Essential y Pro. | Autenticado |
| Subscription Management | `GET`, `POST /subscriptions`, `POST /subscriptions/{subscriptionId}/payments`, `PATCH /subscriptions/{subscriptionId}/status` | Suscribirse a un plan, registrar el pago de Mercado Pago y cancelar la suscripción. | Fleet Owner |
| Billing Management | `GET /invoices`, `GET /invoices/{invoiceId}`, `PATCH /invoices/{invoiceId}/status`, `GET /late-penalties` | Consultar y emitir facturas y consultar penalidades por mora. | Participante / Fleet Owner |

**Ejemplo de solicitud:** `POST /api/v1/rentals` con el encabezado `Authorization: Bearer <token>`

```json
{
  "machineryId": 1,
  "startDate": "2026-11-19",
  "endDate": "2026-11-21"
}
```

**Respuesta `201 Created`:**

```json
{
  "id": 1,
  "machineryId": 1,
  "contractorProfileId": 2,
  "period": { "startDate": "2026-11-19", "endDate": "2026-11-21" },
  "durationInDays": 3,
  "status": "REQUESTED",
  "totalAmount": { "amount": 20400.0, "currency": "PEN" },
  "cancellationReason": null,
  "requestedAt": "2026-11-13T04:50:29.750625",
  "confirmedAt": null,
  "cancelledAt": null
}
```

El monto total se calcula en el backend como tarifa por hora × 8 horas × días del periodo (S/ 850 × 8 × 3).

![Sprint 3 Swagger UI](assets/sprint-3-swagger-ui.png)

#### 5.2.3.7. Software Deployment Evidence for Sprint Review

La RESTful API se desplegó en Azure App Service con su base de datos en Azure Database for MySQL, y la aplicación web se volvió a publicar apuntando a ella, según la configuración descrita en el punto 5.1.4.

| Producto desplegado | Plataforma | Repositorio | URL pública | Versión |
|---|---|---|---|---|
| RESTful API | Azure App Service (contenedor Docker, JDK 27, Central US) | [maquicontrol-platform](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform) | [Swagger UI](https://maquicontrol-backend-cxhsd2a4apa8bjdy.centralus-01.azurewebsites.net/swagger-ui/index.html) | `v1.0.0` |
| Base de datos | Azure Database for MySQL - Servidor flexible (B1ms, Chile Central) | — | No pública | MySQL 8 |
| Frontend Web Application | Azure Static Web Apps (Free) | [maquicontrol-webapp](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp) | [Web Application](https://lemon-pebble-0a946d810.4.azurestaticapps.net) | `1.0.1` |
| Servicio de pagos | Azure App Service (F1, Central US) | [maquicontrol-platform-mock](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform-mock) | [Health](https://maquicontrol-mockapi-beaxb2dta0grcpcd.centralus-01.azurewebsites.net/api/v1/health) | — |
| Landing Page | GitHub Pages | [maquicontrol-website](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website) | [Landing Page](https://upc-pre-202620-1asi0729-7750-heavytech.github.io/maquicontrol-website/) | `v2.0.0` |

Durante el despliegue se resolvieron las siguientes incidencias:

- **Regiones permitidas:** la directiva de Azure for Students rechazó las regiones propuestas por defecto. Se consultó la directiva asignada a la suscripción, que solo admite `centralus`, `northcentralus`, `brazilsouth`, `chilecentral` y `westus`, y el servidor MySQL se creó en Chile Central.
- **Costo de la base de datos:** la carga de trabajo *Estándar* proponía un servidor de USD 290 a 587 al mes. Se eligió *Desarrollo/pruebas* con el nivel *Burstable* B1ms, que entra en el crédito de estudiante.
- **Credenciales del workflow:** el primer despliegue falló con `No credentials found`. Se habilitó la autenticación básica de SCM en el App Service, se descargó el perfil de publicación y se guardó en el secreto `AZURE_WEBAPP_PUBLISH_PROFILE`.

![Sprint 3 Deployment Evidence](assets/sprint-3-deployment-evidence.png)

#### 5.2.3.8. Team Collaboration Insights during Sprint

Durante el Sprint 3 el equipo repartió los Bounded Contexts de la RESTful API: Nicolas implementó Identity & Access Management; Mathias, Operations, Subscription y Billing; Wilmer, las pruebas de reglas de Fleet, Rental, IAM y Profiles; y Carlos, la base compartida, Profiles, Fleet, Rental, Maintenance, el despliegue y la integración de la aplicación web. Angiela corrigió las validaciones de reservas en la aplicación web. Se mantuvo GitFlow con ramas `feature`, Conventional Commits e integración sobre `develop`, y cada release en `main` dispara el despliegue automático.

Para el conteo se consideraron los commits desde el corte de TB1 (commit `dc3a8ea` del informe, 08/10/2026) hasta el 13/11/2026, se excluyeron los commits de merge y se normalizaron las identidades `Leikop` y `leikop`, que corresponden al mismo integrante. La Landing Page no tuvo cambios en este Sprint.

| Integrante / Identidad Git | Commits en el Informe | Commits en el Backend | Commits en el Frontend | Total identificado |
|---|---:|---:|---:|---:|
| Carlos Cespedes (`Leikop` / `leikop`) | 22 | 48 | 2 | 72 |
| Mathias Castillo (`mathias9939`) | 0 | 17 | 0 | 17 |
| Nicolas Tantalean (`NicolasTantalean`) | 0 | 13 | 0 | 13 |
| Wilmer Gutiérrez (`Wilmer Sebastián Gutiérrez Lizarbe`) | 0 | 6 | 0 | 6 |
| Angiela Fuentes (`angielafuentes`) | 0 | 0 | 2 | 2 |

Las cantidades representan la actividad registrada en los repositorios y no miden por sí solas la calidad o complejidad de cada aporte.

![Sprint 3 Backend Commits](assets/sprint-3-backend-commits.png)

### 5.2.4. Sprint 4

El incremento de catálogo del Sprint 4 facilita que los contratistas encuentren maquinaria por categoría y ubicación, revisen el historial mecánico de cada equipo antes de alquilarlo, y permite que los propietarios consulten el mismo catálogo con esos criterios. Comprende US-020, US-021 y US-033, implementadas en la aplicación web y verificadas con las cuentas de ambos segmentos conectadas a la RESTful API existente. El Sprint incluye además las correcciones del informe derivadas de la retroalimentación del AV2 y la alineación de los repositorios y de la versión de Java declarada por la plataforma.

#### 5.2.4.1. Sprint Planning 4

| Campo | Detalle |
|---|---|
| **Sprint #** | Sprint 4 |
| **Sprint Planning Background** | |
| Date | 2026-11-24, inicio del cronograma estimado. |
| Fecha de registro del incremento | 2026-11-26 |
| Fecha límite de entrega | 2026-11-27, 07:00, hora de Lima. |
| Prepared By | Salazar Marquina, Kevin Junior |
| Attendees (to planning meeting) | Castillo Guevara, Mathias Alejandro / Cespedes Lezcano, Carlos Gabriel / Salazar Marquina, Kevin Junior |
| Sprint 3 Review Summary | El incremento anterior incorporó la RESTful API y su integración con la aplicación web. El catálogo permite consultar maquinaria con su categoría, ubicación, tarifa y estado. |
| Sprint 3 Retrospective Summary | La retroalimentación del AV2 solicitó expresar los objetivos en términos de negocio, descomponer las historias en varias tareas y proporcionar cuentas de prueba por segmento. Estas correcciones orientan el registro del nuevo incremento. |
| **Sprint Goal & User Stories** | |
| Sprint 4 Goal | *Nuestro enfoque está en* que los contratistas encuentren equipos de la categoría y ubicación que necesitan, consulten su historial mecánico previo al alquiler, y que los propietarios puedan consultar el catálogo con los mismos criterios.<br>*Creemos que esto brinda* una búsqueda más directa, mayor confianza sobre el estado técnico de cada maquinaria y una mejor comprensión de las opciones disponibles *a* los contratistas y a los propietarios de maquinaria.<br>*Esto se confirmará cuando* ambos roles puedan combinar una categoría con un distrito o departamento, reconocer cuántos equipos coinciden, recuperar el catálogo completo al limpiar los filtros y abrir desde cada tarjeta el historial de mantenimientos registrados del equipo. |
| User Stories del incremento | US-020: Filtrar maquinaria por categoría.<br>US-021: Buscar maquinaria por ubicación.<br>US-033: Consultar historial mecánico. |
| Sum of Story Points | 5, según las estimaciones del Product Backlog: US-020 = 1, US-021 = 2 y US-033 = 2. |

Para este incremento, la búsqueda de US-021 corresponde al texto del distrito o departamento registrado en cada maquinaria; la categoría y la ubicación se combinan, y el cambio de un criterio actualiza los resultados inmediatamente. Por su parte, US-033 incorpora un botón por tarjeta del catálogo que abre un diálogo modal con el historial de mantenimientos consultado bajo demanda a `GET /api/v1/maintenances/history?machineryId={id}`, mostrando tipo, estado, fecha y descripción de cada mantenimiento o los estados de carga, error con reintento y ausencia de registros.

Las tareas del incremento web en `maquicontrol-webapp` suman **35 horas estimadas** (**16 horas** para los filtros de US-020/US-021 y **19 horas** para el historial mecánico de US-033), distribuidas entre el martes 24 y el jueves 26 de noviembre antes del cierre previo a la entrega del viernes a las 07:00. Este cronograma representa una distribución de las estimaciones; las fechas y horas reales de ejecución e integración se sustentan en los commits del 26/11/2026 (`18:38` en `bed98fa` y `19:45`–`20:31` en `2578ddd`).

| Fecha | Bloque estimado (hora de Lima) | Tarea | Horas estimadas |
|---|---|---|---:|
| 24/11/2026 | 09:00–13:00 | S4-T01: selector de categorías. | 4 |
| 25/11/2026 | 09:00–13:00 | S4-T02: verificación de categoría y combinación de criterios. | 4 |
| 26/11/2026 | 09:00–13:00 | S4-T03: búsqueda por distrito o departamento. | 4 |
| 26/11/2026 | 14:00–18:00 | S4-T04: contador, limpieza, mensajes, traducciones y verificación de filtros. | 4 |
| 25/11/2026 | 09:00–14:00 | S4-T05: consumo de `GET /maintenances/history` en `MaintenanceApiEndpoint` y `MaintenanceManagementApi`. | 5 |
| 25/11/2026 | 14:00–18:00 | S4-T06: gestión de señales y estado del historial en `MaintenanceManagementStore`. | 4 |
| 26/11/2026 | 14:00–20:00 | S4-T07: botón y diálogo modal en `MachineryList`, estilos y traducciones (`es-419` / `en`). | 6 |
| 26/11/2026 | 20:00–24:00 | S4-T08: pruebas unitarias del historial en `machinery-list.spec.ts`. | 4 |
| **Total** | | | **35** |

#### 5.2.4.2. Aspect Leaders and Collaborators

El equipo acordó separar el trabajo en ramas de funcionalidad, revisarlo antes de su integración a `develop` y mantener la integración final a `main` a cargo del líder. La siguiente matriz corresponde al incremento documentado en esta sección. Se utiliza `L` para responsable del aspecto y `C` para colaborador.

| Team Member | GitHub Username / Git Author | Catalog Filters | Mechanical History | Verification | Report Corrections | SCM & Release | Sprint Report |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Salazar Marquina, Kevin Junior | `AresSalamar` / `kevin` | L |  | L |  |  | L |
| Castillo Guevara, Mathias Alejandro | `mathias9939` |  | L | C | C |  | C |
| Cespedes Lezcano, Carlos Gabriel | `Leikop` / `leikop` |  |  | C | L | L | C |

#### 5.2.4.3. Sprint Backlog 4

Cada historia se descompone en tareas de implementación y verificación. Las estimaciones se documentan para el cierre del incremento; son estimaciones de esfuerzo y no un registro de horas efectivamente trabajadas. El estado `Done` corresponde a la implementación verificada e integrada en `develop` del frontend.

| Sprint | Story ID | Story Title | Task ID | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
|---|---|---|---|---|---|---:|---|---|
| Sprint 4 | US-020 | Filtrar maquinaria por categoría | S4-T01 | Incorporar el selector de categorías | Cargar las categorías existentes en el selector y actualizar el listado al elegir una categoría o la opción de todas las categorías. | 4 | Kevin Salazar | Done |
| Sprint 4 | US-020 | Filtrar maquinaria por categoría | S4-T02 | Verificar la selección y la combinación de criterios | Cubrir la selección por identificador de categoría, su combinación con ubicación y la conservación de las acciones de cada rol mediante pruebas del componente y revisión con ambas cuentas. | 4 | Kevin Salazar | Done |
| Sprint 4 | US-021 | Buscar maquinaria por ubicación | S4-T03 | Implementar la búsqueda por distrito o departamento | Filtrar por coincidencias parciales en la ubicación, ignorando mayúsculas, tildes y espacios al inicio o al final del texto. | 4 | Kevin Salazar | Done |
| Sprint 4 | US-021 | Buscar maquinaria por ubicación | S4-T04 | Incorporar y verificar la respuesta de la búsqueda | Agregar el contador de resultados, la acción de limpiar y el mensaje sin coincidencias; traducir los controles a español e inglés y verificar la actualización del catálogo, el teclado y la adaptación de los filtros a pantallas pequeñas. | 4 | Kevin Salazar | Done |
| Sprint 4 | US-033 | Consultar historial mecánico | S4-T05 | Consumir el historial de mantenimientos | Incorporar `getHistory(machineryId)` en `MaintenanceApiEndpoint` y exponer `getMaintenanceHistory(machineryId)` en `MaintenanceManagementApi` para consultar `GET /maintenances/history`, con manejo de errores. | 5 | Mathias Castillo | Done |
| Sprint 4 | US-033 | Consultar historial mecánico | S4-T06 | Gestionar el estado del historial | Desarrollar en `MaintenanceManagementStore` las señales `history`, `historyMachineryId`, `historyLoading` y `historyError`, los métodos `loadMaintenanceHistory` y `clearMaintenanceHistory` (con validación de petición vigente) y la limpieza al cerrar sesión. | 4 | Mathias Castillo | Done |
| Sprint 4 | US-033 | Consultar historial mecánico | S4-T07 | Presentar el historial en el catálogo | Incorporar en `MachineryList` (`machinery-list.ts`, `.html` y `.scss`) los manejadores `openHistory`, `retryHistory`, `closeHistory` y `maintenanceStatusClass`, el botón por tarjeta y el diálogo modal con tipo, estado, fecha y descripción, junto con sus traducciones en `es-419.json` y `en.json`. | 6 | Mathias Castillo | Done |
| Sprint 4 | US-033 | Consultar historial mecánico | S4-T08 | Verificar el historial | Cubrir con pruebas unitarias en `machinery-list.spec.ts` la presencia del botón en todas las tarjetas, la apertura del diálogo con los datos del mantenimiento y el cierre con limpieza de estado, además de verificar los estados de carga, error y sin mantenimientos registrados. | 4 | Mathias Castillo | Done |
| Sprint 4 | — | Corrección del informe según la retroalimentación del AV2 | S4-T09 | Corregir la carátula y los artefactos de Lean UX | Alinear la relación de integrantes en una tabla y reescribir el Problem Statement y los Hypothesis Statements en español con la plantilla del curso. | 5 | Carlos Cespedes | Done |
| Sprint 4 | — | Corrección del informe según la retroalimentación del AV2 | S4-T10 | Corregir los Sprint Goals y los Sprint Backlogs | Reescribir los Sprint Goals en español orientados al negocio y descomponer cada User Story de los Sprints 1 a 3 en engineering tasks de 4 a 8 horas. | 7 | Carlos Cespedes | Done |
| Sprint 4 | — | Corrección del informe según la retroalimentación del AV2 | S4-T11 | Completar anexos y entrevistas de validación | Incorporar el anexo de usuarios de prueba por segmento y registrar los hallazgos de las entrevistas con su heurística, severidad y alternativa de solución. | 5 | Carlos Cespedes | Done |
| Sprint 4 | — | Corrección del informe según la retroalimentación del AV2 | S4-T12 | Corregir la estructura y la redacción | Normalizar los niveles de títulos, reconstruir la tabla de contenidos, completar las conclusiones y recomendaciones y revisar la ortografía. | 6 | Carlos Cespedes | Done |
| Sprint 4 | — | Corrección del informe según la retroalimentación del AV2 | S4-T13 | Unificar la terminología y las versiones | Reemplazar *requerimientos* por *requisitos* según el Anexo E, corregir la versión de Spring Boot del Capítulo V y alinear la versión del despliegue de la RESTful API. | 4 | Mathias Castillo | Done |
| Sprint 4 | — | Alineación de los repositorios y de la plataforma | S4-T14 | Renombrar los repositorios de GitHub | Renombrar el repositorio de la Fake API a `maquicontrol-platform-mock` y el de la RESTful API a `maquicontrol-platform`, y actualizar las referencias del informe. | 4 | Carlos Cespedes | Done |
| Sprint 4 | — | Alineación de los repositorios y de la plataforma | S4-T15 | Declarar JDK 27 en la plataforma | Unificar el nombre del proyecto y la versión de Java en el `pom.xml`, el `Dockerfile` y la documentación de la RESTful API y del curso de Java. | 4 | Carlos Cespedes | Done |

La trazabilidad de estas tareas en `maquicontrol-webapp` se apoya en los [commits de `feature/sprint-4-catalog-filters`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/compare/7a7cbbc093684b8905dd85c0831d7a8164f5e3d9...1a0338a174b66ef4e98001bee810a638f8837c84) y el [pull request #3](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/pull/3) (integrado en `develop` mediante [`bed98fa`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/bed98fa)), junto con los [commits de `feature/sprint-4-mechanical-history`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/compare/bed98fa...2578ddd) integrados en `develop` mediante [`2578ddd`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/2578ddd) el 26/11/2026.

#### 5.2.4.4. Development Evidence for Sprint Review

Los cambios del incremento web se desarrollaron en dos ramas creadas desde `develop`:

- **`feature/sprint-4-catalog-filters` (US-020 y US-021):** modifica el componente de catálogo (`machinery-list.ts`), su plantilla, sus estilos y los diccionarios `en.json` y `es-419.json`, e incorpora las pruebas de filtros en `machinery-list.spec.ts`. Las tarjetas conservan su estructura y sus acciones por rol.
- **`feature/sprint-4-mechanical-history` (US-033):** modifica 9 archivos (`maintenance-api-endpoint.ts`, `maintenance-management-api.ts`, `maintenance-management-store.ts`, `machinery-list.ts`, `machinery-list.html`, `machinery-list.scss`, `es-419.json`, `en.json` y `machinery-list.spec.ts`), incorporando 375 líneas nuevas para consultar `GET /api/v1/maintenances/history?machineryId={id}`, gestionar las señales reactivas del historial en el store, renderizar el botón **Ver historial mecánico** y el diálogo modal accesible (`role="dialog" aria-modal="true"`) con estados de carga, error/reintento, vacío y listado de mantenimientos, traducir los textos y cubrir el flujo con prueba unitaria.

| Repository | Branch | Commit ID | Commit Message | Committed on |
|---|---|---|---|---|
| `maquicontrol-webapp` | `feature/sprint-4-catalog-filters` | [`d6f88eb`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/d6f88eb) | `feat(fleet): I filter the machinery catalog by category and location` | 26/11/2026 |
| `maquicontrol-webapp` | `feature/sprint-4-catalog-filters` | [`1a0338a`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/1a0338a) | `test(fleet): I verify catalog filters and preserve existing catalog states` | 26/11/2026 |
| `maquicontrol-webapp` | `develop` | [`bed98fa`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/bed98fa) | `Merge pull request #3 from upc-pre-202620-1asi0729-7750-heavytech/feature/sprint-4-catalog-filters` | 26/11/2026 |
| `maquicontrol-webapp` | `feature/sprint-4-mechanical-history` | [`d84f109`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/d84f109) | `feat(maintenance): add history endpoint call in MaintenanceApiEndpoint` | 26/11/2026 |
| `maquicontrol-webapp` | `feature/sprint-4-mechanical-history` | [`c2e3930`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/c2e3930) | `feat(maintenance): expose getMaintenanceHistory in MaintenanceManagementApi` | 26/11/2026 |
| `maquicontrol-webapp` | `feature/sprint-4-mechanical-history` | [`1f3b765`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/1f3b765) | `feat(maintenance): manage mechanical history state in MaintenanceManagementStore` | 26/11/2026 |
| `maquicontrol-webapp` | `feature/sprint-4-mechanical-history` | [`00a6d9b`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/00a6d9b) | `feat(fleet): add mechanical history handlers to MachineryList` | 26/11/2026 |
| `maquicontrol-webapp` | `feature/sprint-4-mechanical-history` | [`3def319`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/3def319) | `feat(fleet): add mechanical history button and modal to machinery cards` | 26/11/2026 |
| `maquicontrol-webapp` | `feature/sprint-4-mechanical-history` | [`e96b2a0`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/e96b2a0) | `style(fleet): style mechanical history button and modal dialog` | 26/11/2026 |
| `maquicontrol-webapp` | `feature/sprint-4-mechanical-history` | [`e9203d0`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/e9203d0) | `feat(i18n): add Spanish translations for mechanical history` | 26/11/2026 |
| `maquicontrol-webapp` | `feature/sprint-4-mechanical-history` | [`109e1a9`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/109e1a9) | `feat(i18n): add English translations for mechanical history` | 26/11/2026 |
| `maquicontrol-webapp` | `feature/sprint-4-mechanical-history` | [`e6d58fe`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/e6d58fe) | `test(fleet): add unit tests for machinery mechanical history` | 26/11/2026 |
| `maquicontrol-webapp` | `develop` | [`2578ddd`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/2578ddd) | `Merge remote-tracking branch 'origin/feature/sprint-4-mechanical-history' into develop` | 26/11/2026 |
| `maquicontrol-platform` | `develop` | [`2c06684`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform/commit/2c06684) | `chore: rename the project to maquicontrol-platform` | 24/11/2026 |
| `maquicontrol-report` | `develop` | `b69e2eb` … `ac4cedc` | Trece commits de las correcciones del AV2, integrados desde `feature/av2-feedback-corrections`. | 24/11/2026 |
| `maquicontrol-report` | `develop` | `d63e9c5` … `b909111` | Cuatro commits de unificación de terminología y de versiones. | 25/11/2026 |

La verificación se ejecutó localmente sobre las ramas de funcionalidad y tras su integración en `develop`:

| Comprobación | Resultado |
|---|---|
| `npm test -- --watch=false` | 23 pruebas aprobadas en 4 archivos (`app.spec.ts`: 2, `rental-management-store.spec.ts`: 3, `rental-period.value-object.spec.ts`: 6 y `machinery-list.spec.ts`: 12); las 12 pruebas nuevas en `machinery-list.spec.ts` corresponden 11 a los filtros del catálogo y 1 al historial mecánico. |
| `npm run build` | Compilación de producción completada. Se registraron avisos de tamaño del bundle inicial y de estilos de componentes. |
| Diferencia entre los incrementos verificados y `develop` después del merge | Sin diferencias en el contenido de los archivos de ambos incrementos (`bed98fa` y `2578ddd`). |

Las pruebas de `machinery-list.spec.ts` cubren categoría, coincidencias parciales de distrito, normalización del departamento, combinación de criterios, limpieza, ausencia de coincidencias, actualización del catálogo, conservación de los estados de carga, error y catálogo vacío y restricción de alquiler para equipos reservados. Adicionalmente, la prueba del historial mecánico verifica la presencia del botón `.history-action` en las cuatro tarjetas, la invocación a `loadMaintenanceHistory(101)` al abrirlo, el renderizado del diálogo modal `.history-dialog` con el nombre de la maquinaria, el tipo, el estado, la fecha formateada (`dd/MM/yyyy`) y la descripción del mantenimiento, y el llamado a `clearMaintenanceHistory()` al cerrar el diálogo.

**Términos del servicio y protección de datos:** en el cierre del Sprint 4 se agregó al footer del Landing Page el enlace **Terms of service / Términos del servicio** (claves i18n `footerTerms` en `en.json` y `es.json`), que abre la página pública `/terms` de la aplicación web. Así ambos productos exponen desde su footer los mismos términos, que incluyen las responsabilidades de dueños de flota y contratistas, las tarifas y pagos, el tratamiento de datos personales según la Ley N.° 29733, Ley de Protección de Datos Personales, y el compromiso con el Código de Ética de Ingeniería de Software de ACM/IEEE y el Código de Ética del CIP.

#### 5.2.4.5. Execution Evidence for Sprint Review

La revisión funcional del incremento se realizó con el frontend ejecutado localmente y conectado a la RESTful API publicada en Azure. Se utilizaron las cuentas de propietario y contratista incluidas en el Anexo de usuarios de prueba. El catálogo consultado contenía la maquinaria **Camion Rex**, de la categoría **camiones**, ubicada en **SJL, Lima**.

**Catálogo anterior al incremento:** listado de maquinaria en la aplicación pública consultada el 26/11/2026.

![Catálogo de maquinaria antes de incorporar los filtros del Sprint 4](assets/sprint-4-catalog-before.jpg)

**Catálogo con los filtros del Sprint 4:** ejecución local de la rama integrada en `develop`, conectada al mismo backend y revisada con la misma cuenta de contratista.

![Catálogo de maquinaria con filtros por categoría y ubicación del Sprint 4](assets/sprint-4-catalog-after.jpg)

| Caso | Resultado observado |
|---|---|
| Categoría `camiones` y departamento `Lima` | Se muestra Camion Rex y el contador indica una coincidencia. |
| Departamento escrito como `  lIMA  ` | Se obtiene la misma coincidencia al ignorar mayúsculas y espacios exteriores. |
| Distrito escrito como `sjl` | Se muestra el equipo ubicado en SJL. |
| Categoría `Excavadoras` o ubicación `Cusco` | Se muestran cero coincidencias, el mensaje correspondiente y los controles para cambiar o limpiar los criterios. |
| Limpiar filtros | Se vacían ambos controles y se recupera el catálogo completo. |
| Cambiar entre español e inglés | Los controles, el contador, las etiquetas del diálogo modal y los textos del historial mecánico (`es-419` / `en`) se muestran en el idioma seleccionado. |
| Ingresar como contratista o propietario | Ambos pueden filtrar y consultar el historial mecánico. Se conservan las opciones de alquilar para el contratista y de publicar maquinaria, editar/eliminar y gestionar categorías para el propietario. |
| Navegar con teclado y revisar los filtros a 390 px de ancho | Los controles mantienen etiquetas, foco visible y una distribución adaptable. |
| Abrir el historial mecánico de Camion Rex como contratista | Se muestra el diálogo modal con los mantenimientos del equipo, cada uno con su tipo, estado, fecha (`completedAt` o `scheduledDate`) y descripción. |
| Abrir el historial de una maquinaria sin mantenimientos | Se informa explícitamente que la maquinaria aún no tiene mantenimientos completados registrados, en lugar de un diálogo vacío. |
| Cerrar el diálogo de historial mecánico o reintentar ante error | El diálogo se cierra con el botón **Cerrar**, clic en el fondo o tecla `Escape` limpiando el estado del store; ante error de red se muestra el mensaje y el botón de reintento. |

**Historial mecánico (US-033):** ejecución local de `develop` con el merge `2578ddd`, conectada a la RESTful API publicada en Azure e iniciando sesión con la cuenta de contratista del Anexo de usuarios de prueba. Al pulsar **Ver historial mecánico** en la tarjeta de Camion Rex se abre el diálogo modal con sus mantenimientos preventivos completados, cada uno con su tipo, estado, descripción y fecha.

![Diálogo de historial mecánico de Camion Rex en el catálogo de maquinaria](assets/sprint-4-mechanical-history.jpg)

La revisión con datos reales se complementó con las pruebas del componente, que utilizan un catálogo de prueba con varias categorías, ubicaciones y registros de mantenimiento para comprobar combinaciones, cambios en la fuente de datos y apertura/cierre del diálogo de historial.

#### 5.2.4.6. Services Documentation Evidence for Sprint Review

Los filtros utilizan los recursos que ya consume el catálogo, mientras que el historial mecánico consulta bajo demanda el endpoint de historial de mantenimientos al abrir el diálogo de cada maquinaria. El frontend obtiene las maquinarias y las categorías para aplicar los filtros localmente mediante señales y valores calculados de Angular, y solicita el historial mediante `MaintenanceApiEndpoint.getHistory(machineryId)` y `MaintenanceManagementApi.getMaintenanceHistory(machineryId)`.

| Request | Uso en el incremento |
|---|---|
| `GET /api/v1/machinery` | Obtiene la maquinaria con `categoryId`, estado y ubicación. La búsqueda utiliza `location.district` y `location.department`. |
| `GET /api/v1/categories` | Obtiene los identificadores y nombres que se muestran en el selector de categorías. |
| `GET /api/v1/maintenances/history?machineryId={id}` | Obtiene el historial de mantenimientos de una maquinaria para el diálogo de historial mecánico (`MaintenanceApiEndpoint.getHistory`). A diferencia del resto de Maintenance Management, está disponible para cualquier usuario autenticado. |

**URL base:** `https://maquicontrol-backend-cxhsd2a4apa8bjdy.centralus-01.azurewebsites.net/api/v1`.

**Documentación de los servicios existentes:** [Swagger UI](https://maquicontrol-backend-cxhsd2a4apa8bjdy.centralus-01.azurewebsites.net/swagger-ui/index.html).

Seleccionar una categoría, escribir una ubicación o limpiar los criterios actualiza la vista sin efectuar nuevas solicitudes al servidor por cada cambio; por su parte, pulsar **Ver historial mecánico** ejecuta una consulta `GET` puntual por `machineryId`, controlando la respuesta vigente en `MaintenanceManagementStore` para evitar condiciones de carrera si el usuario cambia de maquinaria o cierra sesión. Este incremento conserva los contratos de la API y la estructura de la información almacenada.

#### 5.2.4.7. Software Deployment Evidence for Sprint Review

Los dos incrementos del Sprint 4 quedaron integrados en `develop` del frontend mediante los merges [`bed98fa`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/bed98fa) (filtros) y [`2578ddd`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/2578ddd) (historial mecánico). Para revisar el código con el backend publicado se ejecutó el siguiente comando:

```bash
npm start -- --configuration production --host 127.0.0.1 --port 4200
```

Esta configuración ejecuta el frontend en el equipo local y utiliza las URLs de Azure definidas en el entorno de producción. La configuración del entorno permanece igual que en el repositorio del equipo.

| Producto | Referencia del incremento | Estado al corte del 26/11/2026 |
|---|---|---|
| Frontend con filtros | [`develop`, commit `bed98fa`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/tree/bed98fa) | Integrado en `develop`; ejecución local en `http://127.0.0.1:4200/fleet/machinery` conectada al backend publicado. |
| Frontend con historial mecánico | [`develop`, commit `2578ddd`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/tree/2578ddd) (`feature/sprint-4-mechanical-history`, [`d84f109`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/d84f109)…[`e6d58fe`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/e6d58fe)) | Integrado en `develop` el 26/11/2026 tras verificar la compilación y las 23 pruebas unitarias. |
| RESTful API renombrada | [`maquicontrol-platform`, commit `2c06684`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform/commit/2c06684) | Repositorio renombrado y JDK 27 declarado en el `pom.xml`, el `Dockerfile` y la documentación. El App Service en Azure mantiene la imagen publicada. |
| RESTful API | [Swagger UI en Azure](https://maquicontrol-backend-cxhsd2a4apa8bjdy.centralus-01.azurewebsites.net/swagger-ui/index.html) | Servicio existente utilizado para la revisión con ambos roles. |
| Frontend público | [Azure Static Web Apps](https://lemon-pebble-0a946d810.4.azurestaticapps.net) | La publicación del incremento seguirá la integración de `develop` a `main` a cargo del líder. |

#### 5.2.4.8. Team Collaboration Insights during Sprint

El equipo distribuyó las mejoras del catálogo y acordó el flujo `feature` → `develop` → `main`. Kevin Salazar implementó los filtros de categoría y ubicación en `feature/sprint-4-catalog-filters`, registró el código y las pruebas en commits separados y abrió el pull request hacia `develop` ([PR #3](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/pull/3), integrado el 26/11/2026 a las 18:38, hora de Lima). Mathias Castillo implementó la consulta del historial mecánico en `feature/sprint-4-mechanical-history` mediante nueve commits atómicos siguiendo Conventional Commits (`19:45`), integrados en `develop` mediante el merge [`2578ddd`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/2578ddd) el 26/11/2026 a las 20:31, hora de Lima.

| Integrante / Identidad Git | Aporte documentado | Evidencia |
|---|---|---|
| Salazar Marquina, Kevin Junior (`AresSalamar` / `kevin`) | Implementación y traducción de los filtros del catálogo; pruebas del componente; revisión con las cuentas de ambos segmentos; documentación del incremento. | Commits [`d6f88eb`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/d6f88eb) y [`1a0338a`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/1a0338a), [PR #3 integrado](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/pull/3) y sección 5.2.4 del informe. |
| Castillo Guevara, Mathias Alejandro (`mathias9939`) | Consumo de `GET /maintenances/history`, gestión del estado en `MaintenanceManagementStore`, botón y diálogo modal en `MachineryList`, estilos, traducciones `es-419` / `en` y prueba unitaria del historial mecánico; unificación de terminología y de versiones en el informe. | Nueve commits de `feature/sprint-4-mechanical-history` ([`d84f109`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/d84f109)…[`e6d58fe`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/e6d58fe)), merge [`2578ddd`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/2578ddd) en `develop` y cuatro commits del informe del 25/11/2026. |
| Cespedes Lezcano, Carlos Gabriel (`Leikop` / `leikop`) | Correcciones del informe según la retroalimentación del AV2, renombrado de los repositorios de la organización, unificación de JDK 27 en la plataforma, integración de `feature/sprint-4-mechanical-history` en `develop` y registro de las cuentas de prueba en la aplicación desplegada. | Trece commits del informe del 24/11/2026, commit `2c06684` de la RESTful API y merge [`2578ddd`](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp/commit/2578ddd) en `maquicontrol-webapp`. |

El incremento conserva las acciones existentes en las tarjetas del catálogo y concentra los cambios en los controles de búsqueda, su respuesta y la acción de historial mecánico por equipo. La separación atómica de capas, estilos, traducciones y pruebas permite trazar cada cambio hacia las historias US-020, US-021 y US-033.

| Aspecto de revisión del incremento | Resultado |
|---|---|
| Objetivo de negocio | Ambos segmentos pueden acotar el catálogo por categoría y ubicación, reconocer la cantidad de coincidencias, recuperar la lista completa y consultar el historial mecánico de cada maquinaria. |
| Verificación técnica | Las 23 pruebas unitarias (12 en `machinery-list.spec.ts`) y la revisión con el backend publicado cubren los criterios de búsqueda, las opciones de cada rol y el diálogo de historial mecánico. |
| Continuidad de la integración | Ambos incrementos permanecen integrados en `develop` (`bed98fa` y `2578ddd`) hasta la integración final a `main` a cargo del líder. |

## 5.3. Validation Interviews

En el Sprint 3 se realizaron entrevistas de validación para comprobar si la aplicación web desplegada resuelve los problemas identificados en las entrevistas del Capítulo II. Cada entrevistado usó la aplicación conectada a la RESTful API y comentó su experiencia mientras completaba los flujos de su segmento.

### 5.3.1. Diseño de Entrevistas

Las entrevistas son individuales, duran entre 15 y 20 minutos y se graban por videollamada con el consentimiento del participante. Primero el entrevistado completa las tareas de su segmento en la aplicación desplegada y luego responde las preguntas.

**Segmento 1: Empresas de alquiler de maquinaria (Fleet Owner)**

Tareas: registrarse como propietario de flota, completar el perfil, registrar una maquinaria, confirmar una solicitud de alquiler, programar un mantenimiento y validar las horas trabajadas de una operación.

1. ¿Qué tan fácil le resultó registrar una maquinaria? ¿Faltó algún dato que normalmente maneja?
2. ¿La lista de reservas le permite saber rápidamente qué solicitudes debe atender y qué máquinas están alquiladas?
3. ¿Cómo compara confirmar o rechazar una reserva aquí con la forma en que lo hace hoy?
4. ¿La programación de mantenimientos le ayudaría a evitar que una máquina se alquile cuando está en taller?
5. ¿La validación de horas trabajadas le da confianza para cobrar al cliente? ¿Qué agregaría?
6. ¿Qué parte de la aplicación le pareció confusa o lenta?
7. ¿Pagaría por esta herramienta? ¿Qué plan elegiría y por qué?

**Segmento 2: Contratistas y responsables de obra (Contractor)**

Tareas: registrarse como contratista, completar el perfil, buscar una maquinaria en el catálogo, solicitar su alquiler, registrar las horas trabajadas y reportar una avería.

1. ¿Encontró fácilmente la maquinaria que necesitaba en el catálogo?
2. ¿La información de cada máquina (marca, modelo, tarifa y ubicación) es suficiente para decidir?
3. ¿Qué tan claro le resultó solicitar un alquiler y conocer el monto estimado?
4. ¿Saber el estado de su reserva desde la aplicación le ahorraría llamadas o mensajes con el proveedor?
5. ¿El registro de horas trabajadas refleja cómo controla hoy el uso de la maquinaria en obra?
6. ¿Reportar una avería desde la aplicación le parece útil? ¿Qué información debería incluir?
7. ¿Recomendaría MaquiControl a otros contratistas? ¿Qué cambiaría primero?

### 5.3.2. Registro de Entrevistas

| Segmento | Entrevistado | Entrevistador | Fecha | Video | Timing |
|---|---|---|---|---|---|
| Empresas de alquiler de maquinaria | Andrea López | Carlos Gabriel Cespedes Lezcano | 10/11/2026 | [Ver video](https://youtu.be/TXv-QAAzDJs?t=940) | 15:40 - 16:57 |
| Empresas de alquiler de maquinaria | Alejandro Guerra | Mathias Alejandro Castillo Guevara | 10/11/2026 | [Ver video](https://youtu.be/TXv-QAAzDJs?t=420) | 07:00 - 13:00 |
| Contratistas y responsables de obra | Daniel Contreras | Wilmer Sebastián Gutiérrez Lizarbe | 10/11/2026 | [Ver video](https://youtu.be/TXv-QAAzDJs?t=60) | 01:00 - 06:50 |

### 5.3.3. Evaluaciones según heurísticas

Las observaciones de las sesiones se clasificaron según las heurísticas de usabilidad de Nielsen. La severidad usa la escala de 0 a 4 (0: no es un problema; 1: cosmético; 2: menor; 3: mayor; 4: catastrófico). Las observaciones positivas se registran con severidad 0.

| # | Sesión (entrevistado) | Observación | Heurística | Severidad | Alternativa de solución |
|:---:|---|---|---|:---:|---|
| 1 | Alejandro Guerra y Andrea López | Valoraron ver en tiempo real las horas acumuladas y el estado operativo de cada máquina, lo que les permite anticipar mantenimientos y evitar sobrecostos. | Visibilidad del estado del sistema | 0 | Mantener el estado y las horas acumuladas visibles en la lista de maquinaria. |
| 2 | Los tres entrevistados | Reconocieron sin dificultad términos del rubro como horómetro, mantenimiento preventivo y disponibilidad. | Coincidencia entre el sistema y el mundo real | 0 | Conservar el vocabulario del rubro en las etiquetas y mensajes. |
| 3 | Alejandro Guerra y Andrea López | Tardaron en encontrar cómo modificar una reserva ya confirmada, porque no hay un botón de edición directo y deben entrar primero al detalle de la máquina. | Control y libertad del usuario | 3 | Agregar la acción de modificar o cancelar en cada fila de la lista de reservas. |
| 4 | Alejandro Guerra | Actualizar el estado operativo de una máquina y gestionar su calendario de reservas le parecieron dos flujos separados. | Consistencia y estándares | 2 | Mostrar el estado de la máquina y su calendario de reservas en una misma vista de detalle. |
| 5 | Alejandro Guerra | El formulario de registro de maquinaria no pide el horómetro inicial ni la fecha de vencimiento de pólizas y certificados de operatividad. | Prevención de errores | 3 | Agregar esos campos al formulario y alertar antes del vencimiento de cada documento. |
| 6 | Daniel Contreras | Buscó el historial de mantenimientos dentro de la ficha técnica del equipo y no en el módulo general de mantenimiento, lo que le tomó más tiempo. | Reconocimiento antes que recuerdo | 2 | Enlazar el historial de mantenimientos desde la ficha de cada maquinaria. |
| 7 | Alejandro Guerra | El registro como empresa y el alta de una máquina fueron rápidos y sin información innecesaria. | Flexibilidad y eficiencia de uso | 0 | Mantener el registro en pocos pasos. |
| 8 | Daniel Contreras | Calificó el diseño de la Landing Page como limpio, moderno y profesional. | Diseño estético y minimalista | 0 | Mantener la línea gráfica en la aplicación web. |
| 9 | Daniel Contreras | Al explorar el catálogo sin cuenta, el sistema lo bloqueó con un mensaje de error y no le ofreció continuar como invitado. | Ayuda a reconocer, diagnosticar y recuperarse de errores | 3 | Permitir ver el catálogo sin iniciar sesión y pedir la cuenta solo al solicitar un alquiler. |
| 10 | Daniel Contreras y Alejandro Guerra | Antes de confirmar una reserva quieren ver las condiciones de garantía, el tiempo mínimo de alquiler y las penalidades por incumplimiento. | Ayuda y documentación | 2 | Mostrar las condiciones del alquiler en el resumen previo a la confirmación. |

En general, los tres entrevistados calificaron entre 7 y 9 sobre 10 la probabilidad de usar MaquiControl en lugar de sus métodos actuales (llamadas telefónicas, WhatsApp o Excel). Las observaciones con severidad 2 o mayor se registran como insumos para el Product Backlog de las siguientes iteraciones.

## 5.4. Video About-the-Product

El Video About-the-Product presenta MaquiControl a los visitantes de la Landing Page y a los usuarios de la aplicación web. Con un tono promocional, resume el problema que enfrentan las pequeñas empresas de alquiler de maquinaria y los contratistas independientes, la propuesta de valor de la plataforma y sus principales funcionalidades, mostradas sobre la aplicación desplegada con las cuentas de prueba de cada segmento. Cierra con la opinión de un representante de cada segmento objetivo: Andrea López, del segmento de empresas de alquiler de maquinaria y participante de las entrevistas de validación, y Renzo Huamán, contratista independiente.

[![Video About-the-Product](assets/about-the-product-tb2.png)](https://youtu.be/ivCzd64wIjQ)

| Dato | Valor |
| :--- | :--- |
| Duración | 00:02:02 |
| Microsoft Stream | [Ver video en Microsoft Stream](https://upcedupe-my.sharepoint.com/personal/u202416147_upc_edu_pe/_layouts/15/stream.aspx?uniqueId=fd0aebf2-1556-4a42-a341-c713b4f1dda2) |
| YouTube | [https://youtu.be/ivCzd64wIjQ](https://youtu.be/ivCzd64wIjQ) |

**Pauta de secuencias**

| Inicio | Sección |
| :--- | :--- |
| 00:00:00 | Problema del alquiler de maquinaria y presentación de la Landing Page |
| 00:00:13 | Propuesta de valor de MaquiControl |
| 00:00:26 | Funcionalidades para el propietario de flota: catálogo, reservas y mantenimiento |
| 00:00:41 | Funcionalidades para el contratista: catálogo y solicitudes de alquiler |
| 00:00:55 | Planes de suscripción y pago con Mercado Pago |
| 00:01:04 | Cierre |
| 00:01:11 | Testimonio de Andrea López (Segmento 1: empresas de alquiler de maquinaria) |
| 00:01:41 | Testimonio de Renzo Huamán (Segmento 2: contratistas independientes) |

El video de YouTube se incluyó en la Landing Page junto con el Video About-the-Team.

# Conclusiones

## Conclusiones y recomendaciones

- El análisis realizado permitió identificar que la gestión y alquiler de maquinaria pesada presenta dificultades relacionadas con la disponibilidad de equipos, coordinación de reservas, seguimiento de mantenimientos y procesos administrativos, debido principalmente al uso de herramientas manuales y a la falta de información centralizada.

- MaquiControl plantea una solución digital orientada a centralizar la gestión de maquinaria pesada, permitiendo organizar las reservas, disponibilidad, mantenimiento, asignación de equipos y procesos de facturación desde una misma plataforma.

- La identificación de los principales actores involucrados, como proveedores, gestores de flota, contratistas, jefes de obra, técnicos de mantenimiento y personal administrativo, permitió establecer las necesidades de los diferentes usuarios que interactúan con el proceso de alquiler y gestión de maquinaria.

- El análisis de la problemática mediante las preguntas What, Who, Where, When, Why, How y How Much, junto con el proceso Lean UX, facilitó la identificación del problema, sus causas, los usuarios involucrados y el contexto en el que se presenta.

- La propuesta de valor de AndesHeavyTech busca mejorar la trazabilidad y eficiencia de las operaciones mediante una plataforma web adaptable a computadoras y dispositivos móviles, incorporando funcionalidades como catálogo de maquinaria, consulta de disponibilidad, reservas, alertas de mantenimiento y facturación electrónica.

- Durante el Sprint 2 el equipo implementó y desplegó la primera versión de la aplicación web en Angular, junto con una Fake API en json-server. Esto permitió validar los flujos principales de flota, alquileres, mantenimiento, operaciones y suscripciones antes de construir el backend definitivo.

- El despliegue en Azure Static Web Apps, Azure App Service y GitHub Pages, conectado a GitHub Actions, permitió publicar cada versión de forma automática a partir de la rama `main`, manteniendo la trazabilidad del flujo GitFlow.

- Alinear los diagramas de arquitectura con el código implementado ayudó a mantener la coherencia entre el diseño documentado y el producto real, y facilita la incorporación del backend con Spring Boot en los siguientes sprints.

- En el Sprint 3 la Fake API fue reemplazada por una RESTful API en Spring Boot que aplica en el servidor las reglas que antes solo validaba el navegador: autenticación con JWT, permisos por rol y por participante, disponibilidad sin superposiciones y cambios de estado de la maquinaria mediante eventos de integración.

- Organizar el backend por Bounded Contexts permitió que cada integrante desarrollara un contexto en paralelo, comunicándose con los demás solo mediante facades y eventos de integración, y mantener los mismos nombres de comandos y queries que el Capítulo IV.

- El despliegue de la API en Azure exigió adaptarse a las restricciones de la suscripción de estudiante (regiones permitidas y costo de la base de datos) y a separar las credenciales del código mediante variables de entorno y secretos de GitHub.

- En el Sprint 4 el equipo completó el catálogo con los criterios de búsqueda por categoría y ubicación y con la consulta del historial mecánico de cada maquinaria. Al estar ya disponibles los endpoints en la RESTful API, el incremento se resolvió en la aplicación web, lo que confirma que separar el backend por Bounded Contexts permite agregar funcionalidad al producto sin modificar el servidor ni la base de datos.

- Atender la retroalimentación del AV2 mostró que el informe debe escribirse pensando en quién lo lee: los Sprint Goals y los Hypothesis Statements se reescribieron en términos de negocio, mientras que las engineering tasks, los commits y los endpoints se mantuvieron como la evidencia técnica de cada incremento.

- La reducción del equipo durante el ciclo obligó a redistribuir el trabajo del Sprint 4 entre tres integrantes. Mantener el flujo GitFlow, con una rama `feature` por funcionalidad integrada en `develop` mediante merge commits y versiones etiquetadas en `main`, permitió que la integración siguiera siendo ordenada y trazable a pesar del cambio.

- Finalmente, MaquiControl busca contribuir a la transformación digital del sector de alquiler de maquinaria pesada, proporcionando una herramienta que permita mejorar la coordinación entre proveedores y contratistas, reducir problemas derivados de la falta de información y facilitar una gestión más organizada de las operaciones.

- **Sobre el equipo:** AndesHeavyTech está conformado por Mathias Alejandro Castillo Guevara, Carlos Gabriel Cespedes Lezcano y Kevin Junior Salazar Marquina. A lo largo de los Sprints el equipo mantuvo una distribución de Bounded Contexts por integrante, lo que permitió avanzar en paralelo en la RESTful API, la aplicación web y el informe sin perder coherencia entre los módulos. La comunicación constante sobre nombres de comandos, queries y eventos de integración facilitó que cada integrante entendiera cómo su Bounded Context se conectaba con los demás. El Video About-the-Team presenta al equipo y su forma de trabajo durante los cuatro Sprints.

**Recomendaciones**

- Registrar las engineering tasks y sus estimaciones en el tablero de GitHub Projects desde el Sprint Planning, para que el Sprint Backlog no tenga que reconstruirse al final del Sprint.
- Repartir el trabajo de cada Sprint de modo que todos los integrantes realicen commits en los repositorios de código y en el informe, usando ramas `feature` y pull requests revisados por otro integrante.
- Validar con usuarios reales de ambos segmentos cada incremento desplegado usando las cuentas del Anexo de usuarios de prueba, y registrar sus observaciones como nuevas User Stories o ajustes del Product Backlog.
- Revisar la ortografía, la gramática y la coherencia entre capítulos antes de cada entrega, contrastando el informe con la retroalimentación recibida en las entregas anteriores.

## Video About-the-Team

El video About-the-Team resume el proceso de trabajo de AndesHeavyTech durante los cuatro Sprints del proyecto. La primera parte es una retrospectiva grupal narrada en voz en off sobre imágenes de sesiones de trabajo reales del equipo y capturas del producto: presenta a los integrantes, el problema del sector de alquiler de maquinaria pesada que dio origen a MaquiControl, el trabajo con Scrum y GitFlow a lo largo de los Sprints y las dificultades superadas. La segunda parte reúne el testimonio ante cámara de cada integrante, quien describe las actividades que realizó, el logro del outcome y las competencias que desarrolló.

[![Video About-the-Team](assets/about-the-team-tb2.png)](https://youtu.be/UaqWhwljreY)

| Dato | Valor |
| :--- | :--- |
| Duración | 00:06:51 |
| Microsoft Stream | [Ver video en Microsoft Stream](https://upcedupe-my.sharepoint.com/personal/u202416147_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu202416147%5Fupc%5Fedu%5Fpe%2FDocuments%2Fupc%2Dpre%2D202620%2D1asi0729%2D7750%2Dandesheavytech%2Dabout%2Dthe%2Dteam%2Dsprint%2D4%2Emp4) |
| YouTube | [https://youtu.be/UaqWhwljreY](https://youtu.be/UaqWhwljreY) |

**Pauta de secuencias**

| Inicio | Sección |
| :--- | :--- |
| 00:00:00 | Presentación del equipo AndesHeavyTech |
| 00:00:09 | Integrantes del equipo |
| 00:00:28 | Problema del sector y origen de MaquiControl |
| 00:00:45 | Proceso de trabajo: Scrum en cuatro Sprints y GitFlow |
| 00:01:18 | Retrospectiva: dificultades superadas como equipo |
| 00:01:33 | Cierre de la retrospectiva |
| 00:01:41 | Testimonio de Cespedes Lezcano, Carlos Gabriel |
| 00:03:11 | Testimonio de Castillo Guevara, Mathias Alejandro |
| 00:04:56 | Testimonio de Salazar Marquina, Kevin Junior |
| 00:06:46 | Cierre |

El video de YouTube se incluyó en la Landing Page junto con el Video About-the-Product.

# Bibliografía
- Angular Team. (2024). *Angular coding style guide*. https://angular.dev/style-guide
- Angular Team. (2026). *Angular Material*. https://material.angular.dev/
- Association for Computing Machinery & IEEE Computer Society. (1999). *Software Engineering Code of Ethics and Professional Practice*. https://ethics.acm.org/code-of-ethics/software-engineering-code/
- Brown, S. (2018). *The C4 model for visualising software architecture*. https://c4model.com/
- Congreso de la República del Perú. (2011). *Ley N.° 29733, Ley de Protección de Datos Personales*. https://www.leyes.congreso.gob.pe/Documentos/Leyes/29733.pdf
- Conventional Commits. (2020). *Conventional Commits 1.0.0: A specification for adding human and machine readable meaning to commit messages*. https://www.conventionalcommits.org/
- Driessen, V. (2010). *A successful Git branching model*. https://nvie.com/posts/a-successful-git-branching-model/
- Evans, E. (2003). *Domain-Driven Design: Tackling complexity in the heart of software*. Addison-Wesley.
- GitHub. (2026). *GitHub Pages documentation*. https://docs.github.com/en/pages
- Google. (2023). *Google HTML/CSS Style Guide*. https://google.github.io/styleguide/htmlcssguide.html
- Google. (2023). *Google Java Style Guide*. https://google.github.io/styleguide/javaguide.html
- Google. (2023). *Google TypeScript Style Guide*. https://google.github.io/styleguide/tsguide.html
- Gothelf, J., & Seiden, J. (2021). *Lean UX: Creating great products with agile teams* (3rd ed.). O'Reilly Media.
- Jones, M., Bradley, J., & Sakimura, N. (2015). *JSON Web Token (JWT)* (RFC 7519). IETF. https://www.rfc-editor.org/rfc/rfc7519
- Mercado Pago. (2026). *Checkout Pro*. https://www.mercadopago.com.pe/developers/es/docs/checkout-pro/overview
- Microsoft. (2026). *Azure App Service documentation*. https://learn.microsoft.com/en-us/azure/app-service/
- Microsoft. (2026). *Azure Database for MySQL - Flexible Server documentation*. https://learn.microsoft.com/en-us/azure/mysql/flexible-server/
- Microsoft. (2026). *Azure Static Web Apps documentation*. https://learn.microsoft.com/en-us/azure/static-web-apps/
- ngx-translate. (2026). *ngx-translate documentation*. https://ngx-translate.org/
- Nielsen, J. (2024). *10 usability heuristics for user interface design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/
- Nottingham, M., Wilde, E., & Dalal, S. (2023). *Problem Details for HTTP APIs* (RFC 9457). IETF. https://www.rfc-editor.org/rfc/rfc9457
- Preston-Werner, T. (2013). *Semantic Versioning 2.0.0*. https://semver.org/
- Schwaber, K., & Sutherland, J. (2020). *The Scrum Guide*. https://scrumguides.org/scrum-guide.html
- SmartBear. (2023). *Gherkin Conventions for Readable Specifications*. https://specflow.org/gherkin/gherkin-conventions-for-readable-specifications/
- Spring. (2026). *Spring Security reference*. https://docs.spring.io/spring-security/reference/
- springdoc-openapi. (2026). *springdoc-openapi documentation*. https://springdoc.org/
- Typicode. (2024). *json-server*. https://github.com/typicode/json-server
- VMware Tanzu. (2024). *Spring Boot Features*. https://docs.spring.io/spring-boot/docs/current/reference/html/features.html
- W3Schools. (2024). *HTML Style Guide and Coding Conventions*. https://www.w3schools.com/html/html5_syntax.asp

# Anexos

## Anexo: Repositorios y productos desplegados

| Producto | Repositorio | URL desplegada |
| :--- | :--- | :--- |
| Informe del proyecto | [upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-report](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-report) | No aplica |
| Landing Page v4.0.1 | [upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-website) | [GitHub Pages](https://upc-pre-202620-1asi0729-7750-heavytech.github.io/maquicontrol-website/) |
| Frontend Web Application v3.0.0 | [upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-webapp) | [Azure Static Web Apps](https://lemon-pebble-0a946d810.4.azurestaticapps.net) |
| RESTful API (Web Services) v2.0.0 | [upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform) | [Azure App Service - Swagger UI](https://maquicontrol-backend-cxhsd2a4apa8bjdy.centralus-01.azurewebsites.net/swagger-ui/index.html) |
| Fake API (servicio de pagos) | [upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform-mock](https://github.com/upc-pre-202620-1asi0729-7750-heavytech/maquicontrol-platform-mock) | [Azure App Service](https://maquicontrol-mockapi-beaxb2dta0grcpcd.centralus-01.azurewebsites.net/api/v1/health) |

## Anexo: Usuarios de prueba

Para que el docente y los usuarios entrevistados puedan recorrer la [aplicación web desplegada](https://lemon-pebble-0a946d810.4.azurestaticapps.net) sin registrarse, se crearon las siguientes cuentas de prueba, una por cada segmento objetivo. Ambas usan la misma contraseña: `Prueba2026!`.

| Segmento | User Persona | Rol en MaquiControl | Correo | Qué puede probar |
| :--- | :--- | :--- | :--- | :--- |
| Segmento 1: Propietarios y administradores de pequeñas empresas de alquiler de maquinaria | Luis Herrera | Propietario de flota (`FLEET_OWNER`) | `propietario.prueba@maquicontrol.com` | Registrar y editar maquinaria y categorías, confirmar o rechazar solicitudes de alquiler, validar horas trabajadas, programar mantenimientos y contratar un plan de suscripción. |
| Segmento 2: Contratistas independientes y responsables de pequeñas obras de construcción | Renzo Huamán | Contratista (`CONTRACTOR`) | `contratista.prueba@maquicontrol.com` | Consultar el catálogo, solicitar y cancelar alquileres, consultar sus reservas y reportar averías. |

Los roles `FLEET_ADMINISTRATOR` y `OPERATOR` no se ofrecen en el registro público porque son roles internos que el propietario de la flota asigna al personal de su organización. Las cuentas solo contienen datos ficticios y no deben usarse para pagos reales; el pago de suscripciones funciona en el modo sandbox de Mercado Pago.

## Anexo: Videos del Producto y del Equipo

| Video | Enlace |
| :--- | :--- |
| About-the-Product | [YouTube](https://youtu.be/ivCzd64wIjQ) · [Microsoft Stream](https://upcedupe-my.sharepoint.com/personal/u202416147_upc_edu_pe/_layouts/15/stream.aspx?uniqueId=fd0aebf2-1556-4a42-a341-c713b4f1dda2) |
| About-the-Team | [YouTube](https://youtu.be/UaqWhwljreY) · [Microsoft Stream](https://upcedupe-my.sharepoint.com/personal/u202416147_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu202416147%5Fupc%5Fedu%5Fpe%2FDocuments%2Fupc%2Dpre%2D202620%2D1asi0729%2D7750%2Dandesheavytech%2Dabout%2Dthe%2Dteam%2Dsprint%2D4%2Emp4) |
| Entrevistas de validación | [https://youtu.be/TXv-QAAzDJs](https://youtu.be/TXv-QAAzDJs) |
