# SDD Development Template

Template reutilizable para el desarrollo de software asistido por inteligencia artificial, basado en Specification-Driven Development (SDD).

Su propósito es establecer un marco de colaboración entre humanos y agentes de IA que permita desarrollar software de manera estructurada, incremental, trazable y verificable, manteniendo el control humano sobre las decisiones de ingeniería.

La metodología es independiente del lenguaje de programación, tecnología, arquitectura, infraestructura, proveedor de IA y escala del proyecto.

## 1. Objetivos

- Priorizar la comprensión del problema antes de su implementación.
- Mantener el control humano sobre las decisiones de ingeniería.
- Aprovechar la autonomía operativa de los agentes de IA.
- Garantizar la trazabilidad entre requisitos, decisiones, implementación y pruebas.
- Gestionar eficientemente el contexto y el conocimiento del proyecto.
- Facilitar la continuidad del desarrollo entre sesiones.
- Promover la seguridad, calidad, simplicidad y mantenibilidad.
- Validar los resultados mediante evidencia verificable.
- Facilitar la evolución incremental de los proyectos.

## 2. Pilares de la metodología

La metodología organiza las instrucciones del agente en cuatro pilares fundamentales.

| Pilar | Pregunta fundamental | Responsabilidad |
|---|---|---|
| Workflow Instructions | ¿Cómo trabajamos? | Etapas, artefactos, aprobaciones y gestión de cambios. |
| Context Management | ¿Qué necesitamos conocer? | Gestión del contexto, conocimiento persistente y fuentes de información. |
| Engineering Guidelines | ¿Cómo aseguramos la calidad? | Diseño, implementación, seguridad, pruebas y control de versiones. |
| State Management | ¿Dónde estamos y cómo continuamos? | Progreso, decisiones, bloqueos y recuperación de sesiones. |

Estos pilares constituyen una organización propia de las responsabilidades del desarrollo asistido por IA, inspirada en los principios de SDD y las buenas prácticas de ingeniería de software.

## 3. Principios de colaboración

La metodología establece una separación explícita de responsabilidades entre el humano y el agente de IA.

### Humano

- Define las necesidades y objetivos del proyecto.
- Evalúa alternativas y toma decisiones.
- Autoriza las propuestas de trabajo.
- Revisa manualmente los resultados.
- Acepta o rechaza las entregas.
- Controla el versionamiento y la integración del código.

### Agente de IA

- Analiza requerimientos y contexto.
- Identifica riesgos, inconsistencias y preguntas abiertas.
- Investiga y propone alternativas.
- Justifica decisiones técnicas y trade-offs.
- Ejecuta el alcance autorizado.
- Desarrolla y ejecuta pruebas.
- Presenta evidencia de validación.
- Mantiene actualizados los artefactos y el estado del proyecto.

La IA actúa como colaborador de ingeniería, no como sustituto de la responsabilidad humana.

## 4. Workflow

El proceso se organiza en diez etapas con responsabilidades claramente diferenciadas.

| Etapa | Propósito |
|---|---|
| 01. Request | Capturar el requerimiento original. |
| 02. Constitution | Establecer los principios de ingeniería del proyecto. |
| 03. Context & Discovery | Investigar antecedentes, restricciones, riesgos y alternativas. |
| 04. Specify & Clarify | Definir requisitos y criterios de aceptación verificables. |
| 05. Plan & Design | Diseñar la solución, justificar decisiones y definir la estrategia de pruebas. |
| 06. Decompose | Descomponer el trabajo en tareas ejecutables y verificables. |
| 07. Analyze | Revisar la consistencia entre requisitos, diseño y tareas. |
| 08. Implement & Test | Implementar y validar incrementalmente la solución. |
| 09. Validate | Verificar el cumplimiento funcional y operacional. |
| 10. Deliver | Documentar, aceptar y entregar la solución. |

El workflow no constituye un proceso estrictamente lineal. Permite iteraciones, reentradas y agrupación de etapas según las necesidades del proyecto.

## 5. Ciclo de aprobación y validación

Cada etapa o incremento relevante sigue un ciclo de colaboración y control humano:

1. El agente presenta una propuesta.
2. El humano revisa y aprueba el alcance.
3. El agente ejecuta el trabajo autorizado.
4. El agente realiza las verificaciones correspondientes.
5. El humano revisa manualmente los resultados.
6. El humano acepta el resultado.
7. Se realiza el checkpoint de versionamiento.
8. Se autoriza la continuación del workflow.

La aprobación de una propuesta no implica la aceptación automática de su ejecución.

De igual manera, la aceptación de un resultado no constituye autorización implícita para ejecutar operaciones Git.

## 6. Estructura del template

La estructura inicial contiene únicamente los archivos necesarios para comenzar un proyecto.

```text
sdd-development-template/
├── AGENTS.md
├── CLAUDE.md
├── README.md
└── sdd/
    └── request.md
```

### AGENTS.md

Fuente principal de instrucciones para los agentes de inteligencia artificial.

Define el workflow, las responsabilidades, las restricciones, los mecanismos de aprobación y las prácticas de ingeniería aplicables durante el desarrollo.

### CLAUDE.md

Archivo de integración con Claude Code, que referencia las instrucciones centrales de `AGENTS.md`.

Permite mantener una única fuente de instrucciones, evitando duplicaciones y divergencias entre agentes.

### README.md

Documentación del template y guía de utilización de la metodología.

Al utilizar el template en un proyecto, este archivo deberá evolucionar hacia la documentación propia del producto desarrollado.

### sdd/request.md

Punto de entrada para registrar el requerimiento original del proyecto.

Se proporciona vacío para evitar imponer requisitos, tecnologías o decisiones arquitectónicas anticipadas.

## 7. Artefactos del proyecto

Los artefactos SDD se generan bajo demanda durante el desarrollo.

Una estructura de referencia para un proyecto desarrollado mediante esta metodología es:

```text
project/
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── sdd/
│   ├── request.md
│   ├── constitution.md
│   ├── context/
│   ├── research.md
│   ├── spec.md
│   ├── plan.md
│   ├── decisions.md
│   ├── tasks.md
│   ├── status.md
│   └── changes/
│       ├── CHG-001.md
│       └── ...
└── ...
```

| Artefacto | Responsabilidad |
|---|---|
| `request.md` | Requerimiento original del proyecto. |
| `constitution.md` | Principios de ingeniería vigentes. |
| `context/` | Antecedentes y material de referencia. |
| `research.md` | Investigaciones, alternativas y hallazgos. |
| `spec.md` | Requisitos y criterios de aceptación vigentes. |
| `plan.md` | Arquitectura, diseño y estrategia de pruebas. |
| `decisions.md` | Decisiones técnicas y sus justificaciones. |
| `tasks.md` | Tareas, dependencias y progreso de implementación. |
| `status.md` | Estado general y continuidad del workflow. |
| `changes/` | Solicitudes de cambio y evolución del proyecto. |

No todos los proyectos requieren la totalidad de estos artefactos.

La metodología permite consolidar documentos y adaptar su organización según la complejidad, criticidad y riesgos del proyecto.

## 8. Getting Started

### 8.1. Crear un proyecto

Crear un nuevo repositorio utilizando este template o copiar sus archivos iniciales a un repositorio existente.

La estrategia de versionamiento y branching deberá acordarse al comenzar el proyecto.

### 8.2. Definir el requerimiento

Registrar en `sdd/request.md` la necesidad que se desea resolver.

Se recomienda utilizar lenguaje natural, describiendo:

- El problema que se desea resolver.
- Los objetivos esperados.
- Las funcionalidades conocidas.
- Las restricciones existentes.
- Las condiciones relevantes para la solución.

No es necesario definir anticipadamente la arquitectura, tecnologías o implementación, salvo que constituyan restricciones reales del proyecto.

### 8.3. Iniciar una sesión con el agente

Abrir el proyecto utilizando un agente de IA con capacidad de consultar y modificar los archivos del repositorio.

Verificar que el agente tenga acceso a las instrucciones de `AGENTS.md`.

Utilizar una instrucción inicial como la siguiente:

> Quiero desarrollar este proyecto siguiendo la metodología definida en AGENTS.md.
>
> El requerimiento original se encuentra en sdd/request.md.
>
> Revisa las instrucciones, analiza el estado inicial del proyecto y propón cómo comenzar el workflow, considerando su complejidad, riesgos y estrategia de versionamiento.
>
> No avances a etapas posteriores ni implementes código sin mi aprobación explícita.

### 8.4. Desarrollar colaborativamente

Participar activamente en las propuestas del agente, revisando requisitos, alternativas, decisiones técnicas y resultados.

Realizar las aprobaciones, revisiones manuales y checkpoints correspondientes antes de continuar con las siguientes etapas.

### 8.5. Validar y entregar

Verificar que la solución cumpla los requisitos acordados y que su instalación, ejecución, pruebas y operación puedan reproducirse mediante la documentación entregada.

La finalización del desarrollo requiere aceptación humana basada en evidencia.

## 9. Adaptabilidad

La metodología está diseñada para adaptarse a proyectos de diferentes características.

| Características del proyecto | Enfoque recomendado |
|---|---|
| Baja complejidad y riesgo | Artefactos consolidados y workflow ligero. |
| Complejidad intermedia | Artefactos diferenciados y validación incremental. |
| Alta complejidad o criticidad | Artefactos modulares, mayor trazabilidad y controles de validación adicionales. |

Estos enfoques son orientativos y no representan perfiles obligatorios.

La profundidad del proceso debe ser proporcional a las necesidades reales del proyecto, evitando tanto la ausencia de controles como la burocracia innecesaria.

## 10. Contexto y continuidad

Los artefactos del proyecto constituyen su conocimiento persistente.

El desarrollo no debe depender exclusivamente del historial de conversaciones con un agente de IA.

El archivo `sdd/status.md` permite identificar:

- La etapa y tarea activa.
- El progreso del workflow.
- Las aprobaciones y aceptaciones pendientes.
- Los checkpoints de versionamiento.
- Los bloqueos existentes.
- La próxima acción.

Esto facilita continuar el desarrollo después de una interrupción, iniciar nuevas sesiones o trabajar con diferentes agentes.

Para retomar un proyecto, se puede utilizar la siguiente instrucción:

> Revisa AGENTS.md, sdd/status.md y README.md. Contrasta el estado documentado con el estado real del repositorio e identifica la próxima acción antes de continuar.

## 11. Control de versiones

Git forma parte de las prácticas de ingeniería de la metodología.

Se promueve el versionamiento de:

- Código fuente.
- Pruebas automatizadas.
- Artefactos SDD.
- Documentación.
- Configuraciones relevantes del proyecto.

Los checkpoints se realizan al finalizar cada etapa o incremento relevante, después de su validación y aceptación humana.

La estrategia de branching, commits, integración y publicación se define para cada proyecto.

Por defecto, el agente no está autorizado a ejecutar operaciones Git que modifiquen el repositorio sin aprobación explícita.

## 12. Gestión de cambios y reentradas

Los proyectos pueden evolucionar después de su entrega inicial.

Ante una nueva funcionalidad, corrección de requisitos, defecto o cambio arquitectónico, el agente deberá analizar su impacto y proponer el punto de reentrada apropiado.

El proceso busca:

- Preservar el requerimiento original.
- Reutilizar los artefactos y decisiones que permanezcan válidos.
- Actualizar únicamente los elementos afectados.
- Registrar los cambios relevantes.
- Validar el comportamiento modificado.
- Ejecutar las pruebas de regresión correspondientes.

Los cambios menores que no afecten requisitos, principios o decisiones aprobadas no requieren necesariamente una reentrada formal.

La validación deberá ser proporcional al impacto de cada modificación.

## 13. Compatibilidad con agentes de IA

El template utiliza archivos Markdown como mecanismo principal de persistencia de instrucciones y conocimiento.

Puede utilizarse con agentes de desarrollo que permitan consultar el repositorio y seguir instrucciones persistentes.

La integración concreta depende de las capacidades y convenciones de cada herramienta.

Para Claude Code se proporciona `CLAUDE.md` como archivo de referencia hacia `AGENTS.md`.

Para otros agentes, deberá verificarse su mecanismo de descubrimiento y carga de instrucciones.

No se requiere un framework SDD específico.

## 14. Evolución de la metodología

La metodología posee un ciclo de vida independiente de los proyectos que la utilizan.

Las mejoras realizadas en este template pueden incorporarse a proyectos existentes mediante la actualización de sus instrucciones.

Estas actualizaciones se aplican prospectivamente y no invalidan automáticamente los artefactos, decisiones, pruebas o entregas previamente aceptadas.

Al retomar un proyecto existente, se deberá evaluar su compatibilidad con la metodología vigente y acordar cualquier adaptación necesaria.

No se requiere reiniciar el workflow únicamente por actualizar `AGENTS.md`.

## 15. Alcance y limitaciones

Este template constituye un marco declarativo de colaboración y desarrollo asistido por IA.

No es un framework de ejecución, un motor de workflow ni una máquina de estados.

El cumplimiento de las instrucciones depende de las capacidades del agente y de la supervisión humana.

Cuando un control sea crítico y verificable, se recomienda evaluar mecanismos automatizados, tales como pruebas, validadores, análisis estático, políticas de seguridad o pipelines de integración continua.

La metodología complementa las buenas prácticas de ingeniería de software, pero no las reemplaza.

## 16. Versionamiento del template

El template se versiona independientemente de los productos desarrollados mediante su utilización.

Las nuevas versiones buscan incorporar mejoras identificadas durante su aplicación práctica, manteniendo la simplicidad, coherencia y adaptabilidad de la metodología.

Se recomienda consultar el historial de commits y los tags del repositorio para identificar las versiones disponibles.

## Filosofía

**La IA propone, ejecuta y verifica.**

**El humano decide, revisa, acepta y versiona.**

**Git conserva el historial del trabajo.**

**SDD mantiene la trazabilidad de las decisiones.**

## License

Este proyecto se distribuye bajo la licencia MIT.

Consulta el archivo [LICENSE](LICENSE) para obtener más información.