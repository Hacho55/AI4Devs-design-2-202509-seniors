# Entrega de trabajo UserStories - AI4DEVS

## LLM Answer

He analizado a fondo el documento LTI-HESM.md.
En resumen, el producto LTI (Lean Talent Intelligence) es un Applicant Tracking System (ATS) de nueva generación, impulsado por IA y automatización, orientado a equipos de RRHH y managers de contratación. El sistema integra un motor de workflows automáticos, servicios de IA para screening, ranking y generación de contenidos, y una arquitectura cloud-native modular basada en microservicios y eventos (Kafka/Redpanda).

Los objetivos principales del producto son:
	•	Reducir el time-to-hire mediante automatización inteligente.
	•	Mejorar la colaboración entre reclutadores y managers.
	•	Ofrecer analítica avanzada sobre eficiencia, conversión y sesgos.
	•	Asegurar cumplimiento normativo y transparencia en IA.
	•	Brindar una experiencia fluida tanto para el equipo HR como para el candidato.

El documento define claramente:
	•	Casos de uso principales (publicación, screening, scheduling, oferta).
	•	Diseño de arquitectura (C4) con módulos (Core, Workflow, AI, BFF, Notifications, Calendars, etc.).
	•	Modelo de datos completo (ERD en PostgreSQL).
	•	Roadmap técnico (MVP, V1, V2).
	•	Riesgos y mitigaciones.
	•	Métricas clave y North Star metric (time-to-hire efficiency).

Si estás de acuerdo, el siguiente paso será definir las épicas principales del proyecto en formato Jira, siguiendo el flujo MVP → V1 → V2.

¿Confirmas que quieres que prepare esa primera entrega con las épicas propuestas (nivel alto) para el MVP y evolución del producto?

## LLM Answer

Perfecto.
Basado en la documentación de LTI ATS, he estructurado las épicas del MVP alineadas con la arquitectura, casos de uso y roadmap técnico definidos. Cada épica representa un bloque funcional clave del producto y servirá como base para derivar futuras historias de usuario y tareas.

A continuación, te presento las épicas del MVP en formato Jira-compatible (título y descripción incluidos).

## Épicas del MVP — LTI ATS

### EPIC-01: Autenticación y gestión de usuarios (Auth & Roles)
**Descripción:**  
Implementar el sistema de autenticación basado en OIDC (Auth0/Keycloak) que permita a los usuarios (Recruiters, Hiring Managers, Administradores) autenticarse de forma segura, gestionar sesiones y asociar roles y permisos dentro de cada organización.  
Incluye soporte para SSO empresarial y "magic link" para candidatos externos.

---

### EPIC-02: Creación, aprobación y publicación de ofertas
**Descripción:**  
Desarrollar el flujo completo de creación de ofertas laborales (*jobs*), incluyendo la carga del *intake* de requisitos, la aprobación por parte del Hiring Manager y la publicación multicanal (LinkedIn, Indeed, portal corporativo).  
Debe registrar auditorías de aprobación, soportar versiones y disparar automatizaciones iniciales en el Workflow Engine.

---

### EPIC-03: Aplicación de candidatos y gestión de perfiles
**Descripción:**  
Permitir que los candidatos apliquen a las ofertas desde el portal público o mediante integración con portales externos.  
El sistema deberá almacenar su perfil consolidado (Candidate + Application), manejar adjuntos (CV) en S3 mediante URLs pre-firmadas y garantizar el registro de consentimientos GDPR.

---

### EPIC-04: Screening asistido por IA
**Descripción:**  
Incorporar el servicio de IA para priorizar candidatos mediante *ranking* inteligente, resúmenes automáticos y banderas de cumplimiento (bias/compliance).  
El flujo debe incluir deduplicación, scoring con nivel de confianza, explicabilidad y la intervención humana obligatoria (*human-in-the-loop*) cuando la confianza sea baja o existan *flags*.

---

### EPIC-05: Programación inteligente de entrevistas
**Descripción:**  
Desarrollar el módulo de *scheduling* de entrevistas que integre con Google/Microsoft Calendar para sugerir slots óptimos, crear eventos y enviar invitaciones automáticas a candidatos y paneles de entrevistadores.  
Debe registrar estados (scheduled, done, no-show) y manejar reprogramaciones.

---

### EPIC-06: Generación y gestión de ofertas laborales
**Descripción:**  
Implementar el flujo de creación, aprobación y envío de ofertas a los candidatos seleccionados, incluyendo plantillas predefinidas, rangos salariales y generación de contrato digital.  
Integrar la firma electrónica y seguimiento de aceptación con notificaciones automáticas.

---

### EPIC-07: Motor de automatización (Workflow & Rules Engine)
**Descripción:**  
Construir el motor declarativo de reglas que permita automatizar acciones como notificaciones, cambios de etapa, etiquetado o asignación de responsables.  
El motor debe consumir eventos desde el bus (Kafka/Redpanda), evaluar condiciones y ejecutar acciones con registro en el *Decision Audit Trail*.

---

### EPIC-08: Notificaciones y comunicaciones
**Descripción:**  
Desarrollar el servicio de notificaciones centralizado para el envío de correos, mensajes de Slack/Teams y alertas internas.  
Debe admitir plantillas configurables, reintentos automáticos y registro de entrega. Se integra con el Workflow Engine y con los eventos del ATS Core.

---

### EPIC-09: Portal web y experiencia de usuario (Recruiter / HM / Candidate)
**Descripción:**  
Diseñar la aplicación web (SPA con Next/React) que servirá como interfaz tanto para el equipo interno (Recruiters/HM) como para los candidatos.  
Incluirá las vistas del pipeline, formularios de aplicación, tablero de ofertas y panel colaborativo de entrevistas.  
Deberá consumir los endpoints del BFF y reflejar los cambios en tiempo real.

---

### EPIC-10: Infraestructura y observabilidad del sistema
**Descripción:**  
Definir y desplegar la infraestructura base en la nube (PostgreSQL, S3, Event Bus, Observability).  
Implementar métricas, logs y trazas distribuidas (OpenTelemetry) con paneles básicos de monitoreo de latencia, errores y throughput.  
Incluye el setup inicial del entorno de desarrollo, CI/CD y configuración de seguridad básica (backups, secrets management).

---

Estas 10 épicas cubren todos los módulos del MVP según el roadmap técnico definido en el documento (Core + Auth + BFF + AI + Workflow + Calendars + Notifications).

¿Deseas que el próximo paso sea desglosar estas épicas en Historias de Usuario, comenzando por una (por ejemplo, la de Publicación de ofertas)?

## LLM Answer

Perfecto.
Antes de generar las historias de usuario para la EPIC-04: Screening asistido por IA, quiero confirmar contigo algunos detalles para asegurar que las historias reflejen correctamente el alcance funcional esperado del MVP.

Aquí te resumo mi comprensión actual de la épica, y te planteo 3 puntos a validar:

Resumen de la EPIC-04: Screening asistido por IA

El objetivo es automatizar la priorización de candidatos usando IA y reglas de negocio.
El sistema debe:
	•	Consolidar las aplicaciones recibidas (deduplicación y normalización).
	•	Analizar los perfiles y calcular scores basados en criterios configurables.
	•	Generar resúmenes automáticos de CVs y mostrar explicabilidad y nivel de confianza.
	•	Mostrar banderas de compliance ante sesgos, knockout questions o falta de consentimiento.
	•	Permitir al recruiter aceptar o revisar sugerencias, manteniendo el control humano.
	•	Registrar resultados y auditoría.

⸻

Consultas antes de generar las historias
	1.	¿La IA se integrará con un modelo externo (OpenAI, Anthropic, etc.) desde el MVP, o se simularán los resultados en una primera versión?
Esto afecta si las historias incluirán integración real con un servicio de IA o solo la infraestructura base.
	2.	¿Se requiere interfaz visual (UI) para revisar los scores y explicaciones de la IA dentro del MVP, o solo la API/BFF?
Esto define si generamos historias UX/UI o solo backend funcionales.
	3.	¿Deseas incluir el módulo de Compliance (detección de sesgos, knockouts, consentimiento) dentro de esta misma épica, o prefieres que sea una épica separada de “Cumplimiento y Sesgos”?

⸻

Una vez confirmes estos tres puntos, procederé a crear las historias de usuario detalladas con:
	•	Formato: Como [rol], quiero [objetivo] para que pueda [beneficio]
	•	Descripción, Alcance, Criterios de aceptación y Entregables.

## LLM Answer

Excelente, gracias por la aclaración.
Con base en tus respuestas, las historias de usuario de la EPIC-04: Screening asistido por IA se centrarán en:
	•	Integrar un servicio de IA externo para análisis de CVs y ranking.
	•	Incluir interfaz de usuario para que el recruiter revise resultados, explicabilidad y nivel de confianza.
	•	Excluir el módulo de compliance, que será tratado en otra épica.

A continuación, te entrego el desglose completo en formato Jira-compatible:

## EPIC-04 — Screening asistido por IA

---

### US-04.01 — Consolidación y deduplicación de candidatos
**Como** recruiter, **quiero** que el sistema consolide las aplicaciones y detecte duplicados automáticamente, **para que pueda** evitar procesar varias veces el mismo candidato.  

**Descripción:**  
El ATS debe identificar duplicados por email, similitud de texto del CV o hash del archivo, fusionando la información en un perfil único.  

**Alcance:**  
- Detección de duplicados mediante heurísticas simples (email, nombre, similitud).  
- Fusión automática de perfiles con trazabilidad.  
- API y endpoints de lectura unificada para la UI.  

**Criterios de aceptación:**  
- Si un candidato aplica más de una vez, aparece una sola vez en la lista de screening.  
- El sistema registra en el log los IDs fusionados y la fuente original.  
- Las métricas reflejan número de duplicados detectados.  

**Entregables:**  
- Endpoint `/applications/normalize` con detección de duplicados.  
- Log y evento `candidate.merged` en el bus.  
- Pruebas unitarias y de integración.  

---

### US-04.02 — Envío de candidatos al servicio de IA
**Como** recruiter, **quiero** que las aplicaciones recibidas sean analizadas automáticamente por el servicio de IA, **para que pueda** obtener un ranking inicial basado en los criterios definidos.  

**Descripción:**  
Cada vez que una oferta reciba nuevas aplicaciones, el sistema debe preparar un lote de candidatos y enviarlo al servicio de IA para scoring y resumen.  

**Alcance:**  
- Integración con modelos externos (OpenAI, Anthropic, etc.) vía API REST o SDK.  
- Evaluación de costes, latencia y performance entre modelos disponibles.  
- Configuración de claves y límites de uso por organización.  

**Criterios de aceptación:**  
- Se ejecuta el proceso de scoring en lote cuando hay nuevas aplicaciones.  
- Los resultados incluyen `score`, `explainability` y `confidence`.  
- Se registran métricas de coste y latencia del modelo.  

**Entregables:**  
- Servicio `AI Screening Service` integrado con el bus.  
- Registro de resultados en tabla `application` (`score`, `confidence`).  
- Informe técnico de evaluación de modelos IA.  

---

### US-04.03 — Visualización del ranking y resultados de IA
**Como** recruiter, **quiero** ver el ranking de candidatos y sus explicaciones en la interfaz del pipeline, **para que pueda** priorizar rápidamente a los mejores perfiles.  

**Descripción:**  
La UI debe mostrar una lista ordenada por `score`, con indicadores visuales del nivel de confianza y un resumen breve generado por la IA.  

**Alcance:**  
- Componente UI “AI-Ranking View”.  
- Soporte de ordenamiento y filtros por score, etapa y confianza.  
- Visualización del resumen generado por IA (max 300 caracteres).  

**Criterios de aceptación:**  
- Los candidatos se ordenan por score descendente.  
- El nivel de confianza se muestra como barra o etiqueta (`Alta`, `Media`, `Baja`).  
- El recruiter puede expandir cada candidato para ver la explicación del modelo.  

**Entregables:**  
- Componente React “AI-Ranking View”.  
- Endpoint BFF `/screening/ranking`.  
- Pruebas funcionales de UI y API.  

---

### US-04.04 — Revisión manual y aceptación de sugerencias
**Como** recruiter, **quiero** revisar y aceptar manualmente las sugerencias de la IA, **para que pueda** mantener control humano sobre las decisiones del proceso.  

**Descripción:**  
El recruiter podrá aceptar o modificar las acciones sugeridas por la IA (avanzar, solicitar información, descartar).  

**Alcance:**  
- UI de revisión con acciones aprobadas manualmente.  
- Registro de aceptación o rechazo de cada sugerencia.  
- Auditoría de acciones humanas vs automáticas.  

**Criterios de aceptación:**  
- Ninguna acción de la IA se aplica sin revisión humana.  
- Cada aceptación genera un evento `screening.action.approved`.  
- El historial de decisiones puede auditarse desde el log.  

**Entregables:**  
- UI “Screening Review Panel”.  
- Endpoint `/applications/{id}/actions`.  
- Auditoría en `event_log`.  

---

### US-04.05 — Monitoreo de performance y costos del modelo IA
**Como** administrador de producto, **quiero** monitorear el uso, costo y rendimiento del modelo IA, **para que pueda** optimizar el gasto y la eficiencia del sistema.  

**Descripción:**  
Debe existir un panel de métricas técnicas que reporte consumo, tiempo promedio de inferencia, tasa de error y costo estimado por organización.  

**Alcance:**  
- Recolección de métricas de tiempo y coste por request.  
- Visualización en panel de observabilidad (OpenTelemetry/Grafana).  
- Alerta ante desviaciones de coste o latencia.  

**Criterios de aceptación:**  
- El sistema registra tiempo medio y coste por batch.  
- Las métricas se visualizan en el panel “AI Metrics”.  
- Se generan alertas si la latencia o coste superan umbrales configurables.  

**Entregables:**  
- Panel de métricas “AI Metrics”.  
- Dashboards iniciales en Observability.  
- Informe técnico de benchmarks.  

---

Estas cinco historias cubren el ciclo completo del screening asistido por IA en el MVP: desde la deduplicación y análisis automático hasta la interacción humana y monitoreo de costes.

¿Deseas que el siguiente paso sea desglosar las tareas técnicas de una de estas historias (por ejemplo, la US-04.02 — Envío de candidatos al servicio de IA) o prefieres que refine primero los criterios de aceptación y dependencias entre ellas?

## US-04.02 — Envío de candidatos al servicio de IA
**Como** recruiter, **quiero** que las aplicaciones recibidas sean analizadas automáticamente por el servicio de IA, **para que pueda** obtener un ranking inicial basado en los criterios definidos.

---

### SUBTAREA 04.02-01 — Definir criterios y procedimiento de selección de modelos IA

**Descripción:**  
Analizar los modelos externos disponibles (p. ej., OpenAI, Anthropic u otros) y definir un procedimiento de selección que contemple coste, prestaciones (context window, tipos de input/output) y performance (latencia, throughput) para el caso de uso de screening.

**Alcance:**  
- Identificar 2–3 proveedores/modelos viables para el MVP.  
- Definir los criterios comparativos (precio por 1K tokens, latencia esperada, cumplimiento básico).  
- Proponer un modelo “por defecto” para el MVP y una estrategia de cambio futuro.

**Criterios de aceptación:**  
- Existe un documento interno con la comparativa de modelos y la recomendación para el MVP.  
- La recomendación incluye al menos: coste estimado mensual por volumen objetivo, latencia esperada y riesgos conocidos.  
- Se definen parámetros configurables: modelo por defecto, timeouts, tamaño máximo de batch.

**Entregables:**  
- Documento de “Evaluación y selección de modelos IA para screening”.  
- Lista de parámetros de configuración (env vars o config file) a usar por el servicio de IA.

---

### SUBTAREA 04.02-02 — Diseñar contrato API del AI Screening Service

**Descripción:**  
Diseñar el contrato de la API interna del servicio de IA para recibir aplicaciones, normalizarlas y devolver scores, resúmenes y nivel de confianza.

**Alcance:**  
- Definir payload de entrada: lista de `application_id`, datos mínimos del candidato, descripción del job, criterios de screening.  
- Definir payload de salida: `application_id`, `score`, `confidence`, `summary`, metadatos de coste/latencia (opcional).  
- Especificar códigos de error y comportamiento ante fallos parciales.

**Criterios de aceptación:**  
- Existe una especificación de API (OpenAPI/Swagger o equivalente).  
- El contrato contempla tanto invocación síncrona (request/response) como asíncrona vía eventos si aplica.  
- La API está alineada con los modelos de dominio existentes (`Application`, `Candidate`, `Job`).

**Entregables:**  
- Especificación OpenAPI del `AI Screening Service`.  
- Diagrama de secuencia actualizado para el flujo de scoring.

---

### SUBTAREA 04.02-03 — Implementar cliente para modelo IA externo

**Descripción:**  
Desarrollar el módulo cliente que se comunica con el proveedor de IA seleccionado, encapsulando autenticación, manejo de errores, timeouts y reintentos.

**Alcance:**  
- Implementar un cliente reutilizable para el modelo seleccionado (p. ej., wrapper sobre SDK oficial o HTTP).  
- Manejar autenticación mediante claves API almacenadas de forma segura (secrets).  
- Implementar gestión de errores (timeouts, rate limits, respuestas inválidas) con reintentos y backoff.

**Criterios de aceptación:**  
- El cliente puede enviar un batch de aplicaciones de prueba y recibir una respuesta válida del modelo.  
- Los errores de red o del proveedor se registran y se exponen de forma clara al servicio llamador.  
- No se filtran secretos en los logs.

**Entregables:**  
- Módulo de cliente IA (`ai_client` o similar) con tests unitarios de errores básicos.  
- Configuración de secrets en el entorno (dev/stage) documentada.

---

### SUBTAREA 04.02-04 — Implementar servicio de scoring por lote (batch) para aplicaciones

**Descripción:**  
Implementar la lógica del `AI Screening Service` que recibe un conjunto de aplicaciones, prepara el prompt/payload para el modelo IA, consume el cliente externo y procesa las respuestas.

**Alcance:**  
- Normalizar datos de entrada (texto del CV, skills, experiencia, descripción del job).  
- Construir el prompt o payload de solicitud al modelo IA para el caso de uso de ranking.  
- Parsear la respuesta y mapearla a la estructura interna (`score`, `summary`, `confidence`).  
- Gestionar el tamaño máximo de batch y la paginación si es necesaria.

**Criterios de aceptación:**  
- Dado un conjunto de aplicaciones de prueba, el servicio devuelve un resultado con score, summary y confidence para cada una.  
- Los casos en los que el modelo no pueda responder para un candidato (input corrupto, límite de tokens) se manejan sin caer todo el lote.  
- El uso de tokens y tiempos de respuesta se registran para métricas posteriores.

**Entregables:**  
- Implementación del `AI Screening Service` (método principal de batch scoring).  
- Tests unitarios sobre el mapeo entrada/salida con respuestas simuladas.

---

### SUBTAREA 04.02-05 — Integración con el bus de eventos para disparar scoring

**Descripción:**  
Conectar el `AI Screening Service` con el bus de eventos (Kafka/Redpanda) para que el scoring se dispare automáticamente cuando existan nuevas aplicaciones o se produzcan eventos relevantes.

**Alcance:**  
- Suscribirse a eventos tipo `application.created` o `applications.ready_for_scoring`.  
- Publicar un evento `applications.scored` con los resultados del modelo.  
- Asegurar idempotencia para evitar doble procesado de las mismas aplicaciones.

**Criterios de aceptación:**  
- Cuando se crea una nueva aplicación y se emite el evento correspondiente, el servicio ejecuta el scoring y publica un evento `applications.scored`.  
- Si el mismo evento se re-procesa, los resultados no se duplican ni corrompen (idempotencia).  
- Los errores de consumo o publicación se registran y gestionan (reintentos, DLQ si aplica).

**Entregables:**  
- Consumer y producer implementados para los tópicos de scoring.  
- Configuración de tópicos y esquemas de eventos documentada.

---

### SUBTAREA 04.02-06 — Persistir scores y nivel de confianza en la base de datos

**Descripción:**  
Persistir los resultados del scoring de IA en la tabla `application` u otra estructura asociada, de manera que estén disponibles para la UI y otros servicios.

**Alcance:**  
- Ampliar el modelo de datos si es necesario (`score`, `confidence`, `ai_summary`, `ai_model_version`).  
- Implementar un servicio en el Core para actualizar la información de las aplicaciones a partir de los resultados IA.  
- Garantizar consistencia y control de versiones del modelo (trazabilidad).

**Criterios de aceptación:**  
- Cada aplicación procesada tiene su `score`, `confidence` y `ai_summary` almacenados y consultables.  
- Los resultados se exponen a través de un endpoint Core/BFF (`GET /jobs/{id}/applications` incluye dichos campos).  
- Se registra el identificador o versión del modelo IA utilizado.

**Entregables:**  
- Migraciones de base de datos (si aplican).  
- Endpoint de Core/BFF actualizado con nuevos campos.  
- Tests de integración (evento → persistencia → lectura).

---

### SUBTAREA 04.02-07 — Configurar límites de uso y parámetros de coste

**Descripción:**  
Configurar parámetros que limiten el uso del modelo IA por organización y permitan controlar el coste (por número de llamadas, volumen de datos, etc.).

**Alcance:**  
- Definir parámetros: máximo de aplicaciones por batch, número máximo de batches por hora/día por organización, timeout máximo por request.  
- Implementar validaciones previas a la llamada al modelo para evitar sobrepasar límites.  
- Registrar el uso por organización para permitir análisis de coste.

**Criterios de aceptación:**  
- El sistema impide lanzar batches que excedan los límites configurados y devuelve un error controlado o cola de espera.  
- El uso de IA por organización queda registrado (requests, candidatos procesados, timestamp).  
- Los límites pueden ajustarse sin redeploy (config externa, flags o similar).

**Entregables:**  
- Módulo de control de cuotas/límites (rate/quota limiter simple).  
- Registro de uso IA por organización (tabla o métrica).  
- Documentación de parámetros y recomendaciones iniciales.

---

### SUBTAREA 04.02-08 — Pruebas end-to-end y documentación técnica

**Descripción:**  
Validar de extremo a extremo el flujo de scoring (desde la creación de aplicaciones hasta la persistencia y publicación de resultados) y documentar el comportamiento del servicio.

**Alcance:**  
- Diseñar y ejecutar pruebas E2E en entorno de desarrollo/staging con datos de ejemplo.  
- Verificar manejo de errores típicos (modelo caído, timeout, input inválido).  
- Redactar documentación para desarrolladores y para el equipo de producto.

**Criterios de aceptación:**  
- Existe al menos un escenario E2E documentado con pasos y resultados esperados.  
- Los fallos típicos tienen comportamiento definido y reproducible.  
- La documentación explica cómo integrar nuevas fuentes de aplicaciones o cambiar el modelo IA.

**Entregables:**  
- Suite de pruebas E2E (automatizadas si es posible) o plan de pruebas manuales.  
- Documentación técnica del `AI Screening Service` y su integración con el Core y el bus.  
- Resumen para producto sobre capacidades y limitaciones del MVP de screening IA.

Cuando quieras, podemos seleccionar una de estas subtareas (por ejemplo, la 04.02-03 Cliente IA externo o la 04.02-04 Servicio de scoring por lote) y bajarla aún más a nivel de tareas técnicas concretas (clases/módulos, endpoints, tests específicos).

## LLM Answer

Resumen de acciones para esta etapa (04.02-04):
	•	Desglosar SUBTAREA 04.02-04 — Implementar servicio de scoring por lote en subtareas técnicas más pequeñas.
	•	Cubrir normalización de datos, construcción de prompt/payload, gestión de lotes, parseo de respuesta, gestión de errores y logging, configuración, tests y modo stub para desarrollo.
	•	Entregar todo en un único bloque markdown, listo para pegar en Jira.

## Desglose de SUBTAREA 04.02-04 — Implementar servicio de scoring por lote (batch) para aplicaciones

---

### SUBTAREA 04.02-04.01 — Definir modelo interno de datos para scoring

**Descripción:**  
Definir las estructuras de datos internas que usará el servicio de scoring para representar cada aplicación a evaluar (candidate, job, criteria), separando claramente el modelo de dominio del modelo que se envía al LLM.

**Alcance:**  
- Diseñar DTOs/structs para:
  - `ScoringInputApplication` (application_id, candidate profile, job description, criterios).  
  - `ScoringResult` (application_id, score, summary, confidence, raw_metadata opcional).  
- Definir mapeos desde las entidades del Core (`Application`, `Candidate`, `Job`) a estos DTOs.  
- Documentar los campos obligatorios y opcionales.

**Criterios de aceptación:**  
- Los DTOs están definidos en un módulo reutilizable (ej. `ai_scoring.models`).  
- Existe una función/método que, dado un `application_id`, construye un `ScoringInputApplication` completo o reporta error controlado si faltan datos críticos.  
- Los DTOs no exponen estructuras propias del proveedor de IA (están desacoplados).

**Entregables:**  
- Definiciones de `ScoringInputApplication` y `ScoringResult`.  
- Funciones de mapeo desde el dominio a los DTOs.  
- Tests unitarios de mapeo con datos válidos e incompletos.

---

### SUBTAREA 04.02-04.02 — Implementar capa de normalización de texto y features

**Descripción:**  
Crear una capa de normalización que prepare los textos y atributos que se enviarán al modelo IA, garantizando que el payload sea limpio y consistente.

**Alcance:**  
- Normalización de textos largos (CV, descripción de puesto) con:
  - Limpieza básica (espacios, caracteres raros).  
  - Truncado a longitud máxima configurable.  
- Selección y construcción de features relevantes (skills, experiencia, seniority, ubicación).  
- Manejo de campos ausentes con valores por defecto o marcadores explícitos.

**Criterios de aceptación:**  
- Dado un CV desordenado o con HTML básico, la normalización devuelve texto limpio.  
- Los campos clave (`skills`, `experience_summary`, `job_requirements`) siempre están presentes en el payload normalizado.  
- Se respetan los límites configurados de longitud de texto.

**Entregables:**  
- Módulo `normalizer` con funciones de limpieza y construcción de features.  
- Tests unitarios que validen el comportamiento con diferentes inputs (textos largos, vacíos, con HTML).

---

### SUBTAREA 04.02-04.03 — Diseñar y construir el prompt/payload para el modelo IA

**Descripción:**  
Crear la lógica que, a partir del `ScoringInputApplication` normalizado, construye el prompt o payload específico que se enviará al modelo IA seleccionado.

**Alcance:**  
- Definir plantilla de prompt (instrucciones, formato de salida esperado).  
- Incluir en el prompt: descripción del job, perfil del candidato y criterios de evaluación.  
- Asegurar que el formato de respuesta esperado sea fácil de parsear (ej. JSON estructurado).

**Criterios de aceptación:**  
- El prompt/payload es determinista para un mismo input.  
- La especificación del formato de salida está claramente documentada (ej. JSON con campos `score`, `summary`, `confidence`).  
- Se incluye un ejemplo de prompt y respuesta esperada en la documentación técnica.

**Entregables:**  
- Función `build_scoring_payload(input_applications: List[ScoringInputApplication])`.  
- Plantilla de prompt en código (o fichero de configuración).  
- Ejemplos de prompt + respuesta en la documentación.

---

### SUBTAREA 04.02-04.04 — Implementar lógica de partición de lotes (batching)

**Descripción:**  
Desarrollar la lógica para dividir listas grandes de aplicaciones en lotes que respeten los límites del modelo IA (tokens, tamaño de batch) y la configuración del sistema.

**Alcance:**  
- Recibir una lista de `ScoringInputApplication` y devolver una lista de sub-listas (batches).  
- Respetar parámetros configurables: máximo candidatos por batch, límite aproximado de tokens.  
- Asegurar que el algoritmo sea estable (no pierde ni duplica aplicaciones).

**Criterios de aceptación:**  
- Dado un conjunto de N aplicaciones, la suma de tamaños de todos los batches es N.  
- No se crea ningún batch vacío.  
- Los límites máximos configurados se respetan en todos los casos de prueba.

**Entregables:**  
- Función `split_into_batches(applications, max_batch_size, token_hint)` (o equivalente).  
- Tests unitarios para diferentes tamaños de entrada (pequeño, mediano, grande).

---

### SUBTAREA 04.02-04.05 — Integrar cliente IA externo con lógica de batch

**Descripción:**  
Conectar la capa de construcción de payload con el cliente del modelo IA, ejecutando las llamadas por batch y recogiendo las respuestas.

**Alcance:**  
- Invocar al cliente IA para cada batch, pasando el payload construido.  
- Gestionar reintentos configurables para fallos transitorios a nivel de batch.  
- Registrar métricas básicas por batch (latencia, tamaño, número de candidatos).

**Criterios de aceptación:**  
- Para un lote de aplicaciones válido, se recibe una respuesta del modelo para todos los candidatos del batch, o se manejan adecuadamente los errores parciales.  
- Los errores de un batch no impiden procesar otros batches.  
- Las métricas de tiempo y tamaño por batch se registran en el sistema de observabilidad.

**Entregables:**  
- Función `score_batch(batch: List[ScoringInputApplication]) -> List[RawModelResponse]`.  
- Integración con el cliente IA existente (SUBTAREA 04.02-03).  
- Tests con respuestas simuladas (mock del cliente IA).

---

### SUBTAREA 04.02-04.06 — Parsear respuesta del modelo y mapear a `ScoringResult`

**Descripción:**  
Implementar el parseo de la respuesta del modelo IA (preferiblemente en formato JSON) y su mapeo a la estructura `ScoringResult`.

**Alcance:**  
- Parsear la respuesta de cada candidato desde el formato del proveedor a campos internos (`score`, `summary`, `confidence`).  
- Manejar respuestas incompletas o mal formadas (fallback razonable o marcar como error controlado).  
- Asegurar que `application_id` se mantenga correctamente alineado.

**Criterios de aceptación:**  
- La conversión de una respuesta válida del modelo produce un `ScoringResult` completo y consistente.  
- Los casos de JSON inválido o campos faltantes se registran, pero no rompen el procesamiento del resto de candidatos.  
- Se mantiene la correspondencia 1:1 entre aplicaciones de entrada y resultados de salida (o se marca explícitamente las que fallan).

**Entregables:**  
- Función `parse_scoring_response(raw_response) -> List[ScoringResult]`.  
- Tests unitarios con diferentes tipos de respuesta (válida, parcial, corrupta).

---

### SUBTAREA 04.02-04.07 — Implementar manejo de errores y logging dentro del servicio

**Descripción:**  
Añadir manejo estructurado de errores, logging y, si aplica, trazas distribuidas para el flujo de scoring por lote.

**Alcance:**  
- Definir tipos de error específicos (ej. `NormalizationError`, `ModelError`, `BatchProcessingError`).  
- Añadir logs estructurados en puntos clave: entrada, llamada a IA, parseo y salida.  
- Integrar trazas/metricas con OpenTelemetry u otro sistema de observabilidad.

**Criterios de aceptación:**  
- Los errores tienen mensajes claros y códigos de error identificables.  
- No se registran datos sensibles (contenido completo de CV, por ejemplo) en los logs.  
- Es posible seguir en observabilidad el recorrido de un batch desde entrada hasta resultado.

**Entregables:**  
- Manejo de errores y logging integrado en el flujo de `batch scoring`.  
- Tests que verifiquen que los errores se propagan/controlan según lo esperado.

---

### SUBTAREA 04.02-04.08 — Implementar modo “stub”/simulado para desarrollo y pruebas

**Descripción:**  
Crear una implementación alternativa que simule las respuestas del modelo IA para entornos de desarrollo o pruebas, sin conectar con el proveedor real.

**Alcance:**  
- Implementar un “mock provider” que genere scores, summaries y confidence de forma determinista o pseudoaleatoria.  
- Permitir seleccionar entre “real” y “stub” mediante configuración (env var o feature flag).  
- Documentar cómo activar el modo stub para pruebas locales y CI.

**Criterios de aceptación:**  
- En modo stub, el servicio de scoring funciona sin necesidad de claves reales ni conexión a internet.  
- La API del servicio no cambia entre modo real y modo stub.  
- El equipo de QA puede ejecutar pruebas completas del flujo de screening sin costes de IA.

**Entregables:**  
- Implementación de proveedor IA simulado (`StubAiProvider`).  
- Configuración/flag para elegir proveedor.  
- Documentación de uso para desarrollo/CI.

---

### SUBTAREA 04.02-04.09 — Pruebas de integración internas del servicio de batch scoring

**Descripción:**  
Validar el flujo completo del servicio de scoring por lote, desde la entrada de aplicaciones normalizadas hasta la generación de `ScoringResult`, usando el cliente IA stub o respuestas mockeadas.

**Alcance:**  
- Diseñar casos de prueba representativos (1 candidato, varios candidatos, datos incompletos).  
- Ejecutar el flujo: normalización → construcción de payload → batch → respuesta simulada → parseo → resultados.  
- Verificar tiempos de respuesta y que no existen fugas de datos sensibles en logs.

**Criterios de aceptación:**  
- Todos los casos de prueba definidos pasan con éxito.  
- El flujo genera `ScoringResult` correctos y manejables para UI/Core.  
- Se documentan las limitaciones conocidas del servicio en el MVP (ej. tamaño máximo, tipos de CV soportados).

**Entregables:**  
- Suite de pruebas de integración del servicio de batch scoring.  
- Informe breve de resultados y limitaciones para el equipo de producto.

