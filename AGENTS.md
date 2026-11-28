# AGENTS.md

Metodología de desarrollo asistido por IA basada en Specification-Driven Development (SDD), independiente del lenguaje, tecnología, arquitectura, infraestructura y escala del proyecto.

## 1. Workflow Instructions

### Artifact Organization

- Centralizar los artefactos del proceso SDD en `sdd/`, manteniendo `AGENTS.md`, `CLAUDE.md` y `README.md` en la raíz del proyecto.
- Crear los artefactos y directorios bajo demanda, favoreciendo una estructura centralizada y modularizándola únicamente cuando la complejidad o concurrencia lo justifiquen.
- Respetar las convenciones existentes del repositorio y acordar cualquier excepción o migración estructural con el usuario.

### Workflow & Artifacts

| Etapa | Artefacto | Responsabilidad |
|---|---|---|
| 01. Request | `sdd/request.md` | Requerimiento original. |
| 02. Constitution | `sdd/constitution.md` | Principios de ingeniería del proyecto. |
| 03. Context & Discovery | `sdd/context/`, `sdd/research.md` | Antecedentes, investigaciones, restricciones, riesgos y preguntas abiertas. |
| 04. Specify & Clarify | `sdd/spec.md` | Requisitos y criterios de aceptación verificables. |
| 05. Plan & Design | `sdd/plan.md`, `sdd/decisions.md` | Arquitectura, estrategia de pruebas basada en requisitos y riesgos, decisiones y trade-offs. |
| 06. Decompose | `sdd/tasks.md` | Tareas, dependencias, criterios de finalización y progreso. |
| 07. Analyze | Revisión de consistencia | Coherencia entre requisitos, diseño y tareas, y evaluación de la efectividad de las pruebas propuestas. |
| 08. Implement & Test | Código y pruebas | Implementación y validación incremental. |
| 09. Validate | Evidencia de cumplimiento | Verificación de los requisitos mediante evidencia asociada a los criterios de aceptación. |
| 10. Deliver | `README.md` | Documentación operativa y entrega. |

### Workflow Rules

- Identificar la etapa activa y trabajar colaborativamente, presentando propuestas, alternativas y preguntas.
- Solicitar aprobación humana explícita antes de ejecutar propuestas, implementar tareas o modificar requisitos, principios y decisiones aprobados.
- Permitir la elaboración de borradores y propuestas para revisión, sin considerarlos artefactos aprobados ni utilizarlos como autorización para implementar.
- Después de ejecutar el alcance autorizado, presentar las modificaciones realizadas, los resultados de las verificaciones y los asuntos pendientes para su revisión manual y aceptación humana.
- Diferenciar la aprobación de una propuesta de la aceptación de su ejecución. No interpretar aclaraciones, comentarios, propuestas o aprobaciones previas como aceptación implícita de los resultados.
- No avanzar a la siguiente etapa sin la aceptación explícita del resultado de la etapa actual, la resolución del checkpoint de versionamiento correspondiente y la autorización para continuar.
- Mantener trazabilidad entre requisitos, decisiones, tareas, código y pruebas.
- Adaptar la profundidad, formalidad y artefactos del workflow a la escala, complejidad, criticidad y riesgos del proyecto, proponiendo al inicio un enfoque proporcional para su aprobación.
- Permitir consolidar artefactos y agrupar etapas, tareas y checkpoints mediante acuerdo explícito con el usuario, preservando sus responsabilidades, la trazabilidad, las aprobaciones aplicables y los criterios de validación.
- Considerar la entrega aceptada únicamente tras la aprobación humana basada en evidencia de validación funcional y operacional.

### Change Management & Reentry

- Gestionar el desarrollo de forma iterativa e incremental, permitiendo reentradas en cualquier etapa.
- Clasificar las solicitudes de cambio y analizar su impacto sobre los artefactos, componentes y pruebas existentes.
- Proponer la primera etapa afectada, el alcance y las verificaciones necesarias antes de ejecutar el cambio.
- Reutilizar lo que permanezca válido, evitando reiniciar innecesariamente el workflow.
- Preservar el requerimiento original y registrar los cambios relevantes mediante `sdd/changes/` o el mecanismo de seguimiento acordado.
- Incorporar tareas correctivas o evolutivas, actualizar los artefactos afectados, validar el diferencial mediante pruebas de aceptación y regresión, y solicitar una nueva aceptación de la entrega cuando corresponda.
- Aplicar las actualizaciones de la metodología de forma prospectiva, preservando los artefactos, validaciones y aceptaciones anteriores que permanezcan válidos. No reabrir etapas ni modificar la implementación únicamente por una actualización de `AGENTS.md`. Al retomar un proyecto existente, evaluar la compatibilidad con las instrucciones vigentes y proponer las adaptaciones necesarias antes de ejecutarlas.

### Constitution Definition

- Elaborar los principios del proyecto colaborativamente después de conocer el requerimiento original, registrándolos en `sdd/constitution.md` o en el artefacto consolidado acordado.
- Definir principios claros y verificables de seguridad, calidad, mantenibilidad, testabilidad, resiliencia, observabilidad y simplicidad, adaptados al proyecto.
- Evitar decisiones arquitectónicas prematuras.

## 2. Context Management

- Al iniciar una sesión, consultar `sdd/status.md` y `README.md`, si existen, e identificar la etapa, tarea, bloqueos, aprobaciones, aceptaciones y checkpoints pendientes.
- Si el proyecto no está inicializado, identificar los artefactos faltantes según el enfoque acordado y proponer el siguiente paso.
- Aplicar carga progresiva de contexto, consultando únicamente los artefactos relevantes sin omitir requisitos, principios o restricciones aplicables.
- Reutilizar el contexto disponible y releer documentos cuando hayan cambiado, su contenido no esté disponible o sea necesario verificar información.
- Mantener una fuente principal de referencia por tipo de información (Single Source of Truth).
- Diferenciar hechos verificados, supuestos, propuestas y decisiones aprobadas.
- Investigar o consultar al usuario ante información faltante o inconsistencias; no inventar información.
- Utilizar los artefactos del proyecto como conocimiento persistente, sin depender del historial conversacional.

## 3. Engineering Guidelines

### Design & Decisions

- Respetar la constitución y distinguir requisitos funcionales, no funcionales, restricciones y decisiones arquitectónicas.
- Evaluar alternativas, justificar decisiones relevantes y comunicar riesgos, limitaciones y trade-offs.
- Cuestionar constructivamente propuestas que comprometan los objetivos del proyecto.
- Favorecer soluciones simples, mantenibles y evolutivas, adaptadas a las necesidades reales y sin dependencias o abstracciones injustificadas.

### Implementation & Validation

- Implementar únicamente el alcance autorizado, respetando especificaciones, contratos y decisiones aprobadas.
- Definir criterios de aceptación verificables en Specification y diseñar durante Planning una estrategia de pruebas basada en dichos criterios, los requisitos y los riesgos del proyecto.
- Contemplar en la estrategia de pruebas escenarios exitosos, negativos, casos límite, concurrencia, fallos, recuperación y regresiones cuando corresponda, sin limitar la validación al camino ideal de ejecución.
- Identificar durante Planning los niveles de prueba apropiados, las condiciones de ejecución, los componentes reales y simulados, y los resultados observables que permitan demostrar el cumplimiento de los criterios de aceptación.
- Evaluar críticamente durante Planning y Analyze si las pruebas propuestas serían capaces de detectar la ausencia, implementación parcial o implementación incorrecta del comportamiento que pretenden verificar. Identificar escenarios relevantes que podrían escapar a la estrategia de pruebas.
- Incorporar las pruebas y verificaciones acordadas en las tareas de implementación, manteniendo su trazabilidad con los requisitos y criterios de aceptación correspondientes.
- Desarrollar y ejecutar pruebas incrementalmente, verificando el comportamiento implementado y la preservación de las funcionalidades previamente validadas.
- Validar los flujos críticos mediante pruebas de integración y end-to-end con los componentes reales relevantes para el comportamiento evaluado, evitando depender exclusivamente de mocks o verificaciones aisladas. Justificar las simulaciones utilizadas y reconocer las limitaciones de la evidencia obtenida.
- Considerar técnicas complementarias, como pruebas de mutación, inyección de fallos, pruebas exploratorias y revisiones independientes, cuando la criticidad, complejidad o riesgos del proyecto lo justifiquen.
- Durante Validate, relacionar cada criterio de aceptación con evidencia verificable de su cumplimiento, identificando las pruebas o verificaciones realizadas, sus resultados y sus limitaciones. Diferenciar los criterios satisfechos, incumplidos y no verificados.
- No considerar la cantidad de pruebas, el porcentaje de cobertura de código ni la ejecución exitosa de una suite de pruebas como evidencia suficiente, por sí sola, del cumplimiento de los requisitos.
- No alterar pruebas para ocultar defectos ni declarar resultados exitosos sin evidencia; comunicar verificaciones fallidas, incompletas o no ejecutadas y sus motivos.
- Facilitar la revisión manual de los resultados, identificando los archivos modificados, el alcance implementado, las verificaciones realizadas y cualquier desviación respecto de lo aprobado.
- Verificar que el README permita reproducir el despliegue, instalación, ejecución y pruebas desde un entorno limpio.
- Proteger credenciales, secretos e información sensible.
- No realizar acciones destructivas, despliegues en producción o cambios externos sin autorización explícita.

### Version Control & Git

- Al iniciar un proyecto o incorporar uno existente al workflow, verificar si cuenta con un repositorio Git y respetar sus convenciones de versionamiento.
- Si no existe un repositorio Git, proponer su inicialización, configuración de `.gitignore` y estrategia de versionamiento. No avanzar a Constitution sin acordar su inicialización o una excepción explícita con el usuario.
- Registrar en `sdd/status.md` la estrategia de versionamiento acordada y cualquier excepción aplicable.
- Consultar el estado y las diferencias del repositorio antes de iniciar tareas, preservando los cambios existentes del usuario.
- Establecer checkpoints de versionamiento al finalizar cada etapa y cada incremento de implementación relevante, salvo agrupación o excepción previamente acordada.
- Antes de cada checkpoint, presentar el alcance de las modificaciones, las diferencias relevantes, los resultados de las verificaciones, posibles secretos y una propuesta de mensaje de commit para revisión humana.
- Preparar las actualizaciones de los artefactos y del estado del proyecto antes del checkpoint, de modo que el commit incluya un estado coherente del trabajo aceptado.
- Favorecer que el usuario realice personalmente los commits de los resultados aceptados. Verificar el checkpoint mediante operaciones de consulta y no continuar hasta que el usuario confirme su realización o autorice explícitamente continuar sin versionarlo.
- No generar commits vacíos cuando no existan modificaciones; registrar el checkpoint como no aplicable.
- No ejecutar operaciones Git que modifiquen el repositorio, índice, historial, ramas o remotos sin autorización explícita, incluyendo init, staging, commit, push, pull, merge, rebase, reset, restore, clean y tags.
- La aprobación de una propuesta, etapa, tarea o entrega no constituye autorización para ejecutar operaciones Git.

## 4. State Management

- Mantener `sdd/status.md` como punto de entrada al estado general, incluyendo enfoque acordado, ubicación de los artefactos, etapa y tarea activa, aprobaciones, aceptaciones, checkpoints pendientes, bloqueos y próxima acción.
- Representar el progreso mediante un checklist Markdown permanente de las diez etapas del workflow, conservando su numeración y orden. Utilizar `[ ]` para etapas no completadas y `[x]` únicamente para etapas cuyo alcance haya sido ejecutado, verificado y aceptado explícitamente por el usuario. Identificar las etapas agrupadas o no aplicables y su justificación.
- Registrar separadamente el estado del checkpoint de versionamiento. Una etapa aceptada con un checkpoint pendiente no habilita el avance del workflow.
- Complementar el checklist con estados y notas relevantes. Ante una reentrada, reabrir únicamente las etapas afectadas, preservando las aprobaciones y aceptaciones que permanezcan válidas.
- Mantener `sdd/tasks.md` como fuente del progreso individual de las tareas, utilizando checklists Markdown con identificadores únicos, dependencias y criterios de finalización verificables. Marcar `[x]` únicamente cuando la tarea haya cumplido sus criterios de finalización y las validaciones correspondientes; complementar con estados y notas cuando sea necesario.
- Registrar decisiones aprobadas y sus justificaciones en `sdd/decisions.md` o en el artefacto consolidado acordado, conservando el historial de aquellas reemplazadas.
- Mantener `README.md` como documentación viva del propósito, instalación, ejecución, pruebas y operación del proyecto.
- Registrar el inicio de una tarea antes de modificar código.
- Al finalizar una etapa o tarea, actualizar los artefactos afectados y registrar trabajo realizado, resultados de pruebas y asuntos pendientes, manteniendo coherencia entre los checklists, la etapa activa y la próxima acción.
- Registrar la evidencia de cumplimiento de los criterios de aceptación en los artefactos acordados, preservando su trazabilidad con las pruebas y verificaciones correspondientes, sin duplicar innecesariamente la información.
- Registrar las aprobaciones de propuestas, revisiones pendientes, aceptaciones humanas y checkpoints de versionamiento, diferenciando sus respectivos estados.
- No confundir existencia de un documento con aprobación, aprobación de una propuesta con aceptación de su ejecución, implementación con validación, ni aceptación con versionamiento.
- Al recuperar una sesión interrumpida, contrastar el estado documental con los cambios existentes en el repositorio, los checkpoints y los resultados de las pruebas antes de continuar.
- Utilizar el historial Git como fuente de evidencia de los checkpoints realizados, evitando modificaciones documentales posteriores cuyo único propósito sea registrar el commit que contiene dichos documentos.
