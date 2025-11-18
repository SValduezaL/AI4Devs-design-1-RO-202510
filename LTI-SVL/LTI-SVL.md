
# LTI-SVL — Diseño del Sistema ATS de LTI
*(Applicant-Tracking System del futuro)*

---

## 1. Visión general de LTI ATS

### 1.1. Descripción breve del software LTI

LTI es un Applicant-Tracking System (ATS) de nueva generación, diseñado para reclutamiento moderno, distribuido y intensivo en colaboración. Su foco principal es:

* **Aumentar drásticamente la eficiencia** de los equipos de RRHH y Talent Acquisition.
* **Mejorar la colaboración en tiempo real** entre reclutadores, hiring managers y otros stakeholders.
* **Automatizar tareas repetitivas** del proceso de selección de principio a fin.
* **Incorporar asistencia de IA** en las tareas de mayor carga cognitiva (redacción, cribado, decisión, reporting).

El mercado de ATS está creciendo de forma sostenida (+8 % anual aprox. hasta 2030) impulsado por la necesidad de procesos de contratación más rápidos, automatización y capacidades de IA ([MarketsandMarkets][1]). Al mismo tiempo, la mayoría de ATS ya ofrece lo básico (publicación de ofertas, base de datos de candidatos, automatizaciones simples) ([RecruitNicely][2]).

**LTI nace para ir un paso más allá:** convertir el ATS en un **“recruitment workspace colaborativo + copiloto de IA”** donde los equipos contratan más rápido, con menos sesgos y con mejor experiencia para el candidato.

---

### 1.2. Valor añadido y ventajas competitivas

**Dolores habituales del mercado:**

* Procesos lentos, con muchos pasos manuales y herramientas dispersas (correo, Excel, formularios, videollamadas, Slack, etc.) ([snsinsider.com][3]).
* Difícil coordinación entre RRHH y managers (feedback desestructurado, decisiones lentas, reprocesos) ([MokaHR][4]).
* Escasa automatización real: el ATS se usa como “repositorio” más que como motor del proceso ([introspectivemarketresearch.com][5]).
* Experiencia de candidato pobre: falta de comunicación, tiempos muertos, poca personalización ([MarketsandMarkets][1]).

**Propuesta de valor de LTI:**

1. **Workspace colaborativo en tiempo real**

   * Vista única por proceso de selección con comentarios tipo “@menciones”, hilos de discusión, acuerdos y decisiones visibles para todo el equipo ([MokaHR][4]).
   * Scorecards estructuradas y definidas por rol, integradas en el flujo (no documentos externos).
   * “Decision rooms”: espacios donde se agregan evidencias, feedback y recomendaciones finales para cerrar la vacante.

3. **Motor de automatización no-code para RRHH**

   * Constructor visual de “playbooks de selección” (p. ej. “cuando un candidato pasa a etapa X → enviar email Y + proponer horario entrevista + avisar al manager”).
   * Plantillas reutilizables por rol, por país y por tipo de proceso (masivo vs. especializado).
   * Ejecución de automatizaciones sobre múltiples vacantes y pipelines.

4. **Copiloto de IA especializado en recruiting**

   * Cribado de CVs con IA (con explicación de por qué un candidato encaja o no, no solo un “score”) ([marketgrowthreports.com][6]).
   * Redacción asistida de ofertas de empleo, correos a candidatos y mensajes de rechazo personalizados ([blogs.psico-smart.com][7]).
   * Sugerencias de talento interno/externo (match de candidatos pasivos, alumni y recomendaciones de empleados) ([blogs.psico-smart.com][7]).

5. **Datos accionables en tiempo real**

   * Paneles de time-to-hire, cost-per-hire, calidad de la contratación y funnels de conversión entre etapas ([technavio.com][8]).
   * Alertas inteligentes: procesos estancados, sesgos de género/edad en las decisiones, canales de sourcing con peor rendimiento.

6. **Arquitectura abierta y modular**

   * API pública orientada a integrarse fácilmente con HRIS/ERP, payroll, plataformas de evaluación técnica, herramientas de videoconferencia y job boards ([recruitee.com][9]).
   * Marketplace de integraciones y automatizaciones preconfiguradas.

**Ventaja competitiva clave:**
LTI no solo “gestiona candidatos”, sino que convierte el proceso de selección en un **flujo colaborativo, automatizado y asistido por IA**, diseñado para organizaciones donde el hiring es una actividad estratégica y continua.

---

## 2. Análisis de contexto y mercado

### 2.1. Problemas que resuelve LTI

* **Tiempos de contratación demasiado largos**

  * El mercado muestra que los ATS con IA pueden reducir significativamente el time-to-hire gracias al cribado automatizado y a la gestión centralizada de procesos ([marketgrowthreports.com][6]).

* **Carga operativa alta en RRHH**

  * RRHH dedica gran parte del tiempo a tareas mecánicas: revisar CVs, coordinar entrevistas, actualizar estados, enviar correos. LTI automatiza estas tareas para liberar tiempo hacia funciones estratégicas.

* **Falta de alineación entre reclutadores y managers**

  * Cada uno trabaja en herramientas distintas, los feedbacks se pierden en correos o chats, y las decisiones se retrasan. LTI centraliza el flujo en un único espacio, con trazabilidad total.

* **Experiencia de candidato deficiente**

  * Desinformación sobre el estado del proceso, largos silencios y respuestas genéricas afectan a la marca empleadora. LTI usa automatización + IA para mantener informados a los candidatos con mensajes claros y personalizados ([MarketsandMarkets][1]).

* **Falta de datos para mejorar el proceso**

  * Muchos ATS tienen reportes básicos; LTI pone el énfasis en métricas accionables y en recomendaciones generadas por IA para optimizar continuamente el funnel de selección ([technavio.com][8]).

---

### 2.2. Tendencias relevantes del mercado ATS

A partir de análisis recientes del mercado ATS: ([MarketsandMarkets][1]).

* **Crecimiento sostenido del mercado (≈8 % CAGR)**

  * Impulsado por la digitalización de RRHH, la contratación global y el trabajo remoto/híbrido.

* **Integración profunda de IA y automatización**

  * Alrededor de dos tercios de las plataformas ya incorporan herramientas de matching, cribado y automatización basadas en IA; la reducción de tiempo de contratación puede llegar al 50 % en comparación con métodos tradicionales ([marketgrowthreports.com][6]).

* **Colaborative hiring como estándar de facto**

  * Funcionalidades de colaboración (comentarios, puntuaciones compartidas, flujo estructurado de entrevistas) se están consolidando como requisito básico ([MokaHR][4]).

* **Mayor foco en candidate experience y reducción de sesgos**

  * Uso de procesos estandarizados, blind screening y paneles colaborativos para reducir sesgos y aumentar diversidad ([blogs.psico-smart.com][7]).

* **Soluciones cloud y API-first**

  * Preferencia clara por soluciones SaaS cloud, con integraciones fáciles con el ecosistema de HRIS, payroll y herramientas de productividad ([gminsights.com][10]).

**Conclusión de análisis:**
Para diferenciarse, LTI debe **elevar el listón** en tres ejes:

1. Calidad de la colaboración (no solo compartir CVs, sino decidir juntos).
2. Potencia y usabilidad del motor de automatización (no-code real para RRHH).
3. Profundidad y transparencia de la IA (explicabilidad, reducción de sesgos, recomendaciones accionables).

---

### 2.3. Segmentos de cliente objetivo (hipótesis inicial)

* **Mid-market y empresas en crecimiento (200–2.000 empleados)**

  * Contratan de forma recurrente, necesitan rapidez y colaboración entre muchos managers.
  * Ya tienen HRIS/payroll y herramientas de colaboración (Slack/Teams), buscan un ATS integrable y moderno.

* **Scale-ups tecnológicas / empresas digitales**

  * Altos volúmenes de selección, orientación clara a métricas (time-to-hire, quality-of-hire).
  * Sensibilidad fuerte a la experiencia del candidato y a la marca empleadora.

* **Empresas de servicios profesionales (consultoría, BPO, call centers especializados)**

  * Necesitan contratación continua, gestionan talento en múltiples localizaciones, y tienen necesidad de automatización en procesos masivos.

---

## 3. Personas clave y usuarios del sistema

*(Estas personas son base para los casos de uso que modelaremos en la Fase 2.)*

### 3.1. HR / Talent Acquisition Lead (Responsable de RRHH / TA)

* **Objetivos:**

  * Reducir el time-to-hire y el coste por contratación.
  * Estándarizar procesos entre equipos y países.
  * Garantizar cumplimiento normativo y reducción de sesgos.

* **Pains actuales:**

  * Demasiado tiempo invertido en operaciones manuales.
  * Falta de visibilidad del estado real de los procesos.
  * Dificultad para alinear a hiring managers con un proceso estructurado.

* **Cómo le ayuda LTI:**

  * Playbooks de selección reutilizables.
  * Paneles globales con métricas clave por equipo, país y área.
  * Herramientas de reporting y compliance centralizadas.

---

### 3.2. Recruiter / Talent Partner

* **Objetivos:**

  * Llevar múltiples procesos en paralelo sin perder el control.
  * Dar feedback rápido a candidatos y managers.
  * Priorizar las vacantes y candidatos con mayor impacto.

* **Pains actuales:**

  * Sobrecarga administrativa (emails, agendas, hojas de cálculo).
  * Descoordinación de entrevistas y feedback.
  * ATS poco amigables o pensados más para reporte que para el día a día.

* **Cómo le ayuda LTI:**

  * Vista de “bandeja de trabajo” con tareas pendientes y próximos hitos.
  * Automatizaciones de correos, recordatorios e invitaciones a entrevistas.
  * IA para cribado, mensajes y sugerencias de candidatos prioritarios.

---

### 3.3. Hiring Manager

* **Objetivos:**

  * Cubrir vacantes de su equipo con talento adecuado y a tiempo.
  * Tomar decisiones informadas sin perder demasiado tiempo en “papeles”.

* **Pains actuales:**

  * Demasiados canales: mails, chats, reuniones, documentos dispersos.
  * Falta de claridad sobre qué candidatos ya han sido evaluados y cómo.
  * Formularios de feedback largos o poco amigables.

* **Cómo le ayuda LTI:**

  * Interfaz simplificada: ver candidatos, scorecards y decisiones en un solo lugar.
  * Notificaciones sólo de lo relevante (p. ej. “3 candidatos listos para decisión final”).
  * Plantillas de feedback rápidas, estructuradas y adaptadas al rol.

---

### 3.4. Candidato

* **Objetivos:**

  * Postular fácilmente, con visibilidad del proceso.
  * Recibir feedback razonable en plazos aceptables.
  * Evitar entrevistas redundantes y procesos interminables.

* **Pains actuales:**

  * Falta de comunicación y de transparencia sobre el estado de la candidatura.
  * Formularios repetitivos y procesos largos.
  * Rechazos impersonales y sin explicación.

* **Cómo le ayuda LTI:**

  * Portal de candidato o enlaces de seguimiento del estado del proceso.
  * Comunicación automatizada y personalizada (emails, SMS, etc.).
  * Posibilidad de reutilizar su perfil/CV para múltiples procesos con la misma empresa.

*(El candidato no es “usuario interno” del sistema, pero es clave para el diseño de flujos y la experiencia global.)*

---

## 4. Objetivos de la primera versión (MVP v1)

### 4.1. Objetivos funcionales

1. **Gestionar procesos de selección de punta a punta**

   * Desde publicación de oferta hasta contratación/cierre, con pipeline visual.
2. **Soportar colaboración estructurada entre RRHH y hiring managers**

   * Comentarios en contexto, scorecards, decisiones conjuntas.
3. **Automatizar las tareas más repetitivas**

   * Emails estándar, cambios de estado, recordatorios de entrevistas.
4. **Introducir un primer nivel de IA útil y explicable**

   * Cribado básico de CVs y redacción asistida de ofertas/comunicaciones.

### 4.2. Objetivos medibles (hipótesis de KPIs)

Para un cliente tipo mid-market tras ~6 meses de uso:

* Reducir **time-to-hire en un 20–30 %** en vacantes prioritarias ([marketgrowthreports.com][6]).
* Reducir en **40–60 %** el tiempo administrativo dedicado a tareas de bajo valor (emails, actualización de estados) ([introspectivemarketresearch.com][5]).
* Aumentar la **tasa de respuesta de candidatos** en etapas críticas (entrevista, oferta) en un 15–25 % ([Klearskill][11]).
* Incrementar el **nivel de adopción interna**: >80 % de hiring managers activos por proceso (envían al menos un feedback por candidato) ([MokaHR][4]).

---

## 5. Alcance funcional de alto nivel (visión, no detalle)

*(Profundizaremos en la Fase 2 con casos de uso y diagramas específicos.)*

### 5.1. Gestión de vacantes y pipelines

* Crear, duplicar y archivar vacantes.
* Definir etapas del pipeline (sourcing, screening, entrevista 1, entrevista técnica, oferta, etc.).
* Ver candidatos por etapa en formato tablero / kanban.

### 5.2. Base de datos de candidatos

* Perfil unificado de candidato (datos personales, CV, historial de procesos).
* Búsqueda y filtrado avanzado (palabras clave, etiquetas, etapa, canal de origen).
* Reutilización de candidatos en nuevas vacantes.

### 5.3. Colaboración y evaluación

* Scorecards por rol y etapa.
* Comentarios en contexto en el perfil del candidato.
* Sistema de recomendaciones (“proponer avanzar / descartar / mantener en pool”).

### 5.4. Automatizaciones

* Reglas tipo “cuando pasa X → hacer Y”, configurables por RRHH.
* Plantillas de comunicaciones (emails, mensajes) asociadas a estado.
* Recordatorios para managers y candidatos.

### 5.5. Asistencia de IA

* Cribado inicial de CVs con ranking y explicación de criterios.
* Redacción asistida de ofertas de empleo.
* Sugerencias de mensajes para distintas situaciones (invitación, rechazo, follow-up).

### 5.6. Reporting y analítica

* Panel de métricas básicas (time-to-hire, volumen de candidatos por canal, drop-off por etapa).
* Exportación de datos e integración con herramientas externas de BI.

### 5.7. Integraciones

* Integración con job boards principales.
* Integración básica con calendarios (Google/Microsoft) para agendar entrevistas.
* API para integraciones internas (HRIS, payroll, etc.).

---

## 6. Suposiciones y restricciones iniciales (para orientar diseño)

* **Modelo SaaS cloud multi-tenant** desde el primer día.
* **Arquitectura API-first** para facilitar integraciones y extensibilidad.
* **Cumplimiento RGPD/privacidad** como requisito desde diseño (gestión de consentimientos, retención de datos).
* **Foco inicial en web (desktop)** para usuarios internos (RRHH y managers); versión móvil/optimización responsive progresiva.
* **Idioma base**: español, con soporte temprano a localización (EN/FR/DE, etc.) dependiendo de la estrategia de mercado.

Estas suposiciones guiarán las próximas fases (casos de uso, modelo de datos, diseño de arquitectura).

---

## 7. Lean Canvas de LTI ATS

### 7.1. Vista general (texto)

**Problema**

* Procesos de selección lentos, manuales y poco colaborativos.
* Falta de visibilidad y datos accionables para mejorar el funnel de contratación.
* Mala experiencia de candidato, que daña la marca empleadora.

**Segmentos de cliente**

* Empresas mid-market y scale-ups (200–2.000 empleados).
* Departamentos de RRHH/Talent Acquisition con múltiples stakeholders.
* Empresas con hiring continuo (tecnología, servicios profesionales, BPO, etc.).

**Propuesta de valor única (UVP)**

> “El ATS que convierte la contratación en un workspace colaborativo y automatizado, con un copiloto de IA que te ayuda a decidir mejor, más rápido y con mejor experiencia para el candidato.”

**Solución (a alto nivel)**

* Workspace colaborativo para RRHH y managers (comentarios, scorecards, decisión).
* Motor de automatización no-code para procesos de selección.
* IA para cribado, redacción y recomendaciones.
* Reporting accionable con insights de mejora.

**Canales**

* Ventas directas B2B (inside sales, demos).
* Partners de consultoría de RRHH/HR tech.
* Integraciones y marketplace en ecosistema HRIS/ATS/HR tech.
* Contenido especializado (blog, webinars, eventos de RRHH).

**Ingresos**

* Suscripción SaaS por organización (planes por nº de empleados / nº de vacantes activas / módulos).
* Posibles add-ons premium (IA avanzada, analítica avanzada, soporte enterprise, consultoría de implementación).

**Estructura de costes**

* Desarrollo y mantenimiento de producto (equipo tech + producto).
* Infraestructura cloud.
* Costes de IA (API de modelos, almacenamiento de datos).
* Ventas y marketing (equipo comercial, contenido, eventos).
* Soporte y Customer Success.

**Métricas clave**

* Nº de vacantes activas y completadas por mes.
* Time-to-hire medio.
* % de vacantes cubiertas en plazo objetivo.
* Adopción interna (usuarios activos, feedbacks por proceso).
* Satisfacción de candidatos (NPS, tiempos de respuesta).

**Ventaja injusta (unfair advantage)**

* Foco extremo en **colaboración estructurada + automatización no-code + IA explicable**, no solo en “almacenar CVs”.
* Roadmap orientado a **workspace de talento**, no solo ATS: posibilidad futura de movilidad interna, talent pools avanzados, etc.

---

### 7.2. Lean Canvas en formato tabla Markdown

```markdown
# Lean Canvas — LTI ATS

| Bloque                | Contenido                                                                                       |
|-----------------------|-------------------------------------------------------------------------------------------------|
| Problema              | Procesos de selección lentos, poco colaborativos, con mala visibilidad y mala candidate experience. |
| Segmentos de cliente  | Mid-market y scale-ups (200–2.000 empleados), RRHH/Talent Acquisition, empresas con hiring continuo. |
| Propuesta de valor    | ATS colaborativo + motor de automatización no-code + copiloto de IA para decidir mejor y más rápido. |
| Solución              | Workspace colaborativo, pipelines visuales, automatizaciones, IA para cribado/redacción, reporting accionable. |
| Canales               | Ventas directas B2B, partners HR tech, integraciones/marketplace, contenido especializado (blog/webinars). |
| Ingresos              | Suscripción SaaS por organización + add-ons premium (IA avanzada, analytics, soporte enterprise). |
| Costes                | Desarrollo producto, infraestructura cloud, costes IA, ventas/marketing, soporte y Customer Success. |
| Métricas clave        | Time-to-hire, vacantes cubiertas en plazo, adopción interna, NPS de candidatos, uso de automatizaciones. |
| Ventaja injusta       | Foco en colaboración estructurada, automatización no-code usable por RRHH y IA explicable centrada en talento. |
```

---

## 8. Fase 2 — Casos de uso principales

En esta fase definimos los **3 casos de uso núcleo del MVP de LTI**:

1. **CU1 — Crear y publicar una vacante**
2. **CU2 — Gestionar el pipeline de candidatos y la colaboración Recruiter↔Manager**
3. **CU3 — Evaluar candidatos, avanzar fases y disparar automatizaciones con apoyo de IA**

Cada caso de uso se documenta con: objetivo, actores, precondiciones, flujo principal, flujos alternativos, postcondiciones y un **diagrama de casos de uso** asociado.

---

### 8.1. CU1 — Crear y publicar una vacante

#### 8.1.1. Objetivo

Permitir que un **Recruiter** (o usuario con permisos adecuados) cree una nueva vacante, la configure (pipeline, permisos, automatizaciones básicas) y la publique tanto en la **página de ofertas de la empresa** como en **job boards externos** (p. ej., LinkedIn, Indeed) mediante **publicación directa**.

#### 8.1.2. Actores

* **Primario**

  * **Recruiter** (crea y configura la vacante)
* **Secundarios**

  * **Hiring Manager** (puede revisar y aprobar la vacante antes de publicar, según configuración)
  * **Administrador** (define plantillas, permisos, automatizaciones por defecto)
  * **Job Boards externos** (sistemas integrados vía API)

#### 8.1.3. Precondiciones

* El usuario ha iniciado sesión en LTI y posee permisos para **crear vacantes**.
* Existen **plantillas de vacantes** y **pipelines por defecto** (opcional pero recomendable).
* Las integraciones con **job boards** están configuradas (API keys, cuentas conectadas).
* La organización está correctamente configurada (datos de empresa, marca, idioma, etc.).

#### 8.1.4. Flujo principal

1. El Recruiter accede a la sección **“Vacantes”** y selecciona **“Crear nueva vacante”**.
2. LTI muestra un formulario con:

   * Título del puesto
   * Departamento / ubicación
   * Tipo de contrato / modalidad (full remote, híbrido, etc.)
   * Rango salarial (opcional / configurable)
   * Pipeline sugerido (etapas por defecto)
3. El Recruiter selecciona una **plantilla** o elige “desde cero”.
4. LTI ofrece la opción **“Redactar descripción con ayuda de IA”**:

   * El Recruiter da inputs básicos (nivel, stack, seniority, idioma, etc.).
   * La IA propone una descripción de la oferta estructurada (resumen, responsabilidades, requisitos, beneficios).
   * El Recruiter revisa y edita la propuesta.
5. El Recruiter define:

   * **Pipeline de selección** (añadir/quitar etapas, marcar cuáles requieren evaluación formal).
   * **Permisos de acceso** (qué managers participan, qué pueden hacer/ver).
6. El Recruiter configura la **publicación**:

   * Marca dónde publicar: página de carreras propia y/o job boards específicos.
   * Configura parámetros obligatorios para cada job board (categoría, localización, tipo de empleo, etc.).
7. El Recruiter guarda la vacante como **“Borrador”** o solicita **aprobación del Hiring Manager** (según política interna).
8. Una vez aprobada (si aplica), el Recruiter pulsa **“Publicar”**.
9. LTI:

   * Publica la vacante en la página de la empresa.
   * Llama a las APIs de los job boards seleccionados con los datos de la vacante.
   * Genera una **URL pública** de la vacante para compartir (correo, redes, etc.).
10. LTI muestra un resumen:

    * Estado de publicación por canal (OK / error).
    * Fecha de publicación.
    * Enlaces directos a las ofertas en cada job board (cuando estén disponibles).

#### 8.1.5. Flujos alternativos

* **FA1 — Integración con job board falla**

  1. La llamada a la API del job board devuelve error.
  2. LTI registra el fallo, lo muestra al Recruiter y propone:

     * Reintentar publicación.
     * Exportar la oferta en formato estándar (p. ej. URL/JSON) para publicación manual.

* **FA2 — Hiring Manager debe aprobar la vacante**

  1. Tras crear la vacante, el Recruiter la guarda como “Pendiente de aprobación”.
  2. El Hiring Manager recibe una notificación.
  3. El Manager revisa la vacante y puede:

     * Aprobarla (pasa a “Lista para publicar”).
     * Solicitar cambios (comentarios en la vacante).
  4. El Recruiter aplica cambios si es necesario y envía de nuevo a aprobación o publica directamente (según permisos).

#### 8.1.6. Postcondiciones

* La vacante queda creada en LTI con su **pipeline configurado**.
* La vacante se publica en:

  * Portal de carreras de la empresa.
  * Job boards seleccionados (si la publicación tiene éxito).
* LTI queda listo para:

  * Recibir candidaturas.
  * Iniciar automatizaciones vinculadas al **inicio del proceso**.

#### 8.1.7. Diagrama de caso de uso (CU1)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    Recruiter(("👤 Recruiter"))
    HM(("👤 Hiring Manager"))
    Admin(("👤 Administrador"))
    JobBoard(("🌐 Job Board Externo"))

    subgraph LTI [Crear y Publicar una Vacante]
        UC11["CU1.1 Crear vacante"]
        UC12["CU1.2 Redactar oferta con IA"]
        UC13["CU1.3 Configurar pipeline y permisos"]
        UC14["CU1.4 Publicar en portal y job boards"]
        UC15["CU1.5 Aprobar vacante"]
    end

    Recruiter --> UC11
    Recruiter --> UC12
    Recruiter --> UC13
    Recruiter --> UC14
    HM --> UC15
    Admin --> UC13

    UC14 -->|API publicación| JobBoard
    UC15 -.->|Incluye si aprobada| UC14
    UC11 -.->|Extiende| UC13
    UC11 -.->|Opcional| UC12
```

---

### 8.2. CU2 — Gestionar el pipeline de candidatos y la colaboración Recruiter↔Manager

#### 8.2.1. Objetivo

Permitir que el **Recruiter** gestione el pipeline de candidatos de una vacante y que tanto Recruiter como Hiring Manager puedan **colaborar en tiempo real** sobre los candidatos mediante:

* Cambios de etapa en el pipeline.
* Comentarios, menciones y hilos.
* Uso de scorecards y decisiones estructuradas en etapas formales.

#### 8.2.2. Actores

* **Primarios**

  * **Recruiter**
  * **Hiring Manager**
* **Secundarios**

  * **Administrador** (define plantillas de scorecards y permisos)
  * **Candidato** (aparece en el pipeline, aunque la interacción principal es interna)

#### 8.2.3. Precondiciones

* Existe al menos una vacante activa con pipeline configurado.
* Existen candidatos que han aplicado o han sido añadidos al pipeline.
* El Hiring Manager tiene permisos para acceder a la vacante y sus candidatos.
* Se han configurado qué etapas del pipeline requieren **evaluación formal** (scorecard/decisión).

#### 8.2.4. Flujo principal

1. El Recruiter accede a la vacante y ve el **pipeline visual (kanban)** con candidatos por etapa.
2. El Recruiter selecciona un candidato para revisar su perfil:

   * Datos básicos, CV, historial de comunicaciones.
   * Notas internas previas (si las hubiera).
3. El Recruiter puede:

   * Añadir comentarios internos.
   * Mencionar a otros usuarios (`@Manager`, `@HRLead`).
   * Crear hilos de discusión sobre el candidato.
4. Cuando el candidato debe **pasar a una etapa con evaluación formal** (por ejemplo, “Entrevista con Manager”):

   * El Recruiter arrastra al candidato a la nueva etapa.
   * LTI abre un **modal de cambio de etapa** que incluye:

     * Resumen de la etapa.
     * Posibilidad de añadir nota del Recruiter.
     * Opción de asignar responsables (p. ej., “Manager X evaluará este candidato”).
5. LTI notifica al Hiring Manager:

   * Nuevo candidato pendiente de evaluación.
   * Enlace directo a la ficha del candidato y a la scorecard correspondiente.
6. El Hiring Manager abre la ficha del candidato desde su **vista simplificada**:

   * Información relevante (resumen, puntos clave del CV, etapa actual).
   * Scorecard a rellenar (puntuaciones + comentarios).
   * Botones de decisión simplificados:

     * “Recomendar avanzar”
     * “Recomendar descartar”
     * “Mantener en consideración”
7. El Manager completa la scorecard y envía su recomendación.
8. LTI:

   * Registra la evaluación del Manager.
   * Actualiza el hilo de discusión con un resumen de la decisión.
   * Notifica al Recruiter (y, según configuración, a otros stakeholders).
9. El Recruiter revisa el feedback y decide:

   * Avanzar al candidato a la siguiente etapa.
   * Mantenerlo en la etapa actual.
   * Marcarlo como “Descartado” o “En Pool de Talento”.

#### 8.2.5. Flujos alternativos

* **FA1 — El Manager no responde en un plazo definido**

  1. LTI detecta que ha pasado un tiempo límite sin evaluación (p. ej., 48h/72h).
  2. Se dispara una **automatización**:

     * Recordatorio al Manager.
     * Opcional: escalado al HR Lead.

* **FA2 — Conflicto de opiniones entre varios evaluadores**

  1. Más de un Manager u otros evaluadores completan scorecards con recomendaciones diferentes.
  2. LTI muestra un **resumen de diferencias** en la ficha del candidato.
  3. El Recruiter convoca (opcionalmente) una **“decision room”**:

     * Espacio con resumen de evaluaciones.
     * Comentarios adicionales.
     * Registro de la decisión final tomada (por quién y cuándo).

#### 8.2.6. Postcondiciones

* Las evaluaciones y decisiones quedan registradas en el historial del candidato.
* La etapa actual del candidato refleja la última decisión tomada.
* Hay trazabilidad completa de quién hizo qué (comentarios, scorecards, decisiones).

#### 8.2.7. Diagrama de caso de uso (CU2)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    Recruiter(("👤 Recruiter"))
    HM(("👤 Hiring Manager"))
    Admin(("👤 Administrador"))

    subgraph LTI [Pipeline Candidatos y Colaboración Recruiter - Manager]
        UC21["CU2.1 Ver pipeline de candidatos"]
        UC22["CU2.2 Cambiar etapa de candidato"]
        UC23["CU2.3 Comentar y mencionar usuarios"]
        UC24["CU2.4 Evaluar candidato con scorecard"]
        UC25["CU2.5 Registrar decisión y trazabilidad"]
    end

    Recruiter --> UC21
    Recruiter --> UC22
    Recruiter --> UC23
    Recruiter --> UC25

    HM --> UC23
    HM --> UC24
    HM --> UC25

    Admin -->|Define plantillas| UC24

    UC22 -->|si etapa requiere evaluación formal| UC24
    UC24 -.->|incluye| UC25
    UC23 -.->|contexto de decisión| UC25

```

---

### 8.3. CU3 — Evaluar candidatos, avanzar fases y disparar automatizaciones con apoyo de IA

#### 8.3.1. Objetivo

Permitir que, durante la evaluación de candidatos y el avance entre etapas, LTI:

* **Aplique automatizaciones** configuradas mediante un **builder visual** (tipo flujo).
* Ofrezca **asistencia de IA** para redacción de comunicaciones y generación de insights (pero **sin cribado automático fuerte aún**).
* Soporte **autoprogramación de entrevistas** por parte del candidato, usando disponibilidad de calendario o rangos definidos.

#### 8.3.2. Actores

* **Primarios**

  * **Recruiter**
  * **Hiring Manager**
  * **Candidato**
* **Secundarios**

  * **Administrador** (configura automatizaciones y permisos)
  * **Servicios externos** de calendario (Google/Microsoft)
  * **Job Boards** (como fuentes de candidatos ya en el pipeline, aunque no son el foco de este CU)

#### 8.3.3. Precondiciones

* Existen automatizaciones definidas para ciertas transiciones de etapa (p. ej., “cuando un candidato pasa a ‘Invitar a entrevista’, enviar email + link de agenda”).
* La integración con calendarios está configurada.
* Para etapas específicas, se ha marcado si se habilita **autoprogramación**.
* El módulo de IA básico está activo para ayudar con **redacción e insights**.

#### 8.3.4. Flujo principal

1. El Recruiter revisa un candidato en una etapa determinada (p. ej., “Cribado inicial”).
2. El Recruiter decide avanzar al candidato a una etapa siguiente (p. ej., “Entrevista con recruiter”):

   * Si la etapa **no requiere evaluación formal**, el cambio puede ser directo.
   * Si la etapa **requiere evaluación formal**, se sigue el flujo de CU2 (scorecards, etc.) y luego se avanza.
3. Al confirmar el cambio de etapa, LTI:

   * Evalúa las **reglas de automatización** asociadas a esta transición.
   * Si hay un flujo configurado, lo ejecuta (builder visual → nodos tipo “Enviar email”, “Crear tarea”, “Esperar X”, etc.).
4. Ejemplo: avance a etapa de **invitar a entrevista**:

   1. LTI muestra sugerencias de mensaje al candidato (generadas por IA) para:

      * Invitarle a entrevista.
      * Explicar el formato y duración.
   2. El Recruiter revisa/edita el mensaje sugerido.
   3. LTI adjunta un **link de autoprogramación**:

      * Intenta obtener disponibilidad real del calendario del entrevistador (Recruiter/Manager).
      * Si la integración funciona, ofrece **slots concretos**.
      * Si no está disponible, utiliza **rangos definidos manualmente** (fallback).
   4. El mensaje se envía al candidato (email u otro canal).
5. El Candidato recibe el mensaje y accede al **mini-portal de cita/tracking**:

   * Ve el **estado actual de su candidatura**.
   * Accede a la **agenda** para reservar un hueco de entrevista.
6. El Candidato selecciona un hueco:

   * LTI bloquea ese hueco en el calendario del entrevistador (si la integración lo permite).
   * LTI confirma la cita al candidato y al entrevistador.
7. Al completarse la ejecución de la automatización (envío de mensaje, reserva de hueco, creación de tareas internas, etc.), LTI:

   * Registra los eventos en el historial del candidato.
   * Marca tareas pendientes (p. ej., “Realizar entrevista el día X”).

#### 8.3.5. Flujos alternativos

* **FA1 — La integración de calendario falla**

  1. LTI intenta recuperar disponibilidad y no puede.
  2. La automatización activa el **fallback**:

     * Usa rangos de disponibilidad preconfigurados (p. ej., “Mañanas de 9 a 12, tardes de 15 a 18”).
     * Ofrece esos rangos al candidato para elegir.
  3. El Recruiter puede recibir una alerta para verificar manualmente las citas si es necesario.

* **FA2 — El candidato no selecciona slot en un plazo definido**

  1. Pasa el tiempo límite sin reserva de slot.
  2. La automatización dispara:

     * Recordatorio al candidato para reservar.
     * Opcionalmente, recordatorio interno al Recruiter para revisar el estado.

* **FA3 — El Recruiter adapta el flujo de automatización para un caso concreto**

  1. El Recruiter, con permisos, edita el flujo de automatización para esa vacante.
  2. Ajusta nodos (p. ej., añadirse un “Crear tarea en herramienta X” o “Añadir etiqueta Y al candidato”).
  3. Guarda una versión nueva del flujo que se aplicará a futuras transiciones.

#### 8.3.6. Postcondiciones

* La transición de etapa se ha completado y las automatizaciones asociadas han sido ejecutadas (o fallado con logs).
* El candidato ha sido informado con comunicaciones coherentes y revisadas (posiblemente generadas con apoyo de IA).
* Las entrevistas se han agendado (o se ha gestionado el fallback).
* La trazabilidad de acciones (mensajes enviados, citas, tareas) queda registrada en el sistema.

#### 8.3.7. Diagrama de caso de uso (CU3)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    Recruiter(("👤 Recruiter"))
    HM(("👤 Hiring Manager"))
    Candidate(("👤 Candidato"))
    Calendar(("🗓️ Servicio Candidato / Calendario"))

    subgraph LTI [Pipeline Candidatos y Colaboración Recruiter - Manager]
        UC31["CU3.1 Ver pipeline de candidatos"]
        UC32["CU3.2 Cambiar etapa de candidato"]
        UC33["CU3.3 Comentar y mencionar usuarios"]
        UC34["CU3.4 Evaluar candidato con scorecard"]
        UC35["CU3.5 Registrar decisión y trazabilidad"]
    end

    Recruiter --> UC31
    Recruiter --> UC32
    Recruiter --> UC33

    HM --> UC31

    Candidate --> UC34

    UC32 -.->|usa IA para redacción| UC33
    UC32 -.->|invita a reservar entrevista| UC34
    UC34 -->|consultar slots / reservar| Calendar

    UC31 -.->|dispara al cambiar etapa| UC35
    UC32 -.->|registra eventos| UC35
    UC34 -.->|registra cita| UC35
```

---

## 9. Fase 3 — Modelo de datos

En esta fase definimos el **modelo de datos conceptual** del sistema LTI ATS, alineado con los casos de uso descritos:

* CU1 — Crear y publicar una vacante
* CU2 — Gestionar pipeline y colaboración Recruiter↔Manager
* CU3 — Evaluar candidatos, avanzar fases y disparar automatizaciones con apoyo de IA

El modelo está pensado para un **SaaS multi-tenant**, API-first y extensible. No es aún un modelo físico de base de datos, pero se aproxima bastante (tipos de datos genéricos: `UUID`, `string`, `text`, `boolean`, `datetime`, `int`, `enum`, `json`).

### 9.1. Principios de diseño del modelo de datos

* **Multi-tenant:** casi todas las entidades de negocio se asocian a una `Organization`.
* **Auditabilidad:** acciones clave (cambios de etapa, evaluaciones, automatizaciones) se registran como eventos.
* **Extensibilidad:** se usan campos `json` donde es previsible que el modelo evolucione (por ejemplo, payloads de integraciones).
* **Separación de preocupaciones:**

  * Dominio “Recruiting”: vacantes, candidatos, pipeline, evaluaciones.
  * Dominio “Colaboración”: comentarios, menciones.
  * Dominio “Automatización”: flujos, nodos, ejecuciones.
  * Dominio “Integraciones”: job boards, calendarios.
  * Dominio “Compliance”: consentimiento, retención de datos.

---

### 9.2. Entidades núcleo de Organización y Usuarios

#### 9.2.1. Organization

Representa a una empresa cliente de LTI.

| Campo          | Tipo     | Descripción                            |
| -------------- | -------- | -------------------------------------- |
| id             | UUID     | Identificador único de la organización |
| name           | string   | Nombre legal/comercial                 |
| domain         | string   | Dominio principal (p.ej. lti.com)      |
| locale_default | string   | Idioma por defecto (ej. `en`, `es-ES`) |
| timezone       | string   | Zona horaria por defecto               |
| created_at     | datetime | Fecha de creación                      |
| updated_at     | datetime | Fecha de última actualización          |
| settings       | json     | Configuración general (branding, etc.) |

---

#### 9.2.2. User

Usuario interno (Recruiter, Hiring Manager, Admin, HR Lead, etc.).

| Campo           | Tipo     | Descripción                                     |
| --------------- | -------- | ----------------------------------------------- |
| id              | UUID     | Identificador único de usuario                  |
| organization_id | UUID     | FK → Organization                               |
| email           | string   | Email de login                                  |
| password_hash   | string   | Hash de contraseña (o referencia a IdP externo) |
| first_name      | string   | Nombre                                          |
| last_name       | string   | Apellidos                                       |
| status          | enum     | `active`, `invited`, `inactive`                 |
| locale          | string   | Idioma preferido del usuario                    |
| last_login_at   | datetime | Último acceso                                   |
| created_at      | datetime | Alta en el sistema                              |
| updated_at      | datetime | Última actualización                            |

---

#### 9.2.3. Role

Rol lógico para permisos (Admin, Recruiter, Hiring Manager, etc.).

| Campo           | Tipo     | Descripción                       |
| --------------- | -------- | --------------------------------- |
| id              | UUID     | Identificador único de rol        |
| organization_id | UUID     | FK → Organization                 |
| name            | string   | Nombre interno (Admin, Recruiter) |
| description     | text     | Descripción del rol               |
| created_at      | datetime | Fecha de creación                 |
| updated_at      | datetime | Última actualización              |

---

#### 9.2.4. Permission

Permiso granular (ej.: “crear_vacante”, “configurar_automatizaciones”, etc.).

| Campo       | Tipo     | Descripción                         |
| ----------- | -------- | ----------------------------------- |
| id          | UUID     | Identificador único de permiso      |
| code        | string   | Código único (ej. `CREATE_VACANCY`) |
| description | text     | Descripción funcional               |
| created_at  | datetime | Fecha de creación                   |

> **Nota:** los `Permission` pueden ser globales (no multi-tenant) y luego asignarse a roles por organización.

---

#### 9.2.5. RolePermission (relación N:N)

Asocia roles a permisos.

| Campo         | Tipo | Descripción     |
| ------------- | ---- | --------------- |
| role_id       | UUID | FK → Role       |
| permission_id | UUID | FK → Permission |

---

#### 9.2.6. UserRole (relación N:N)

Asocia usuarios a roles.

| Campo   | Tipo | Descripción |
| ------- | ---- | ----------- |
| user_id | UUID | FK → User   |
| role_id | UUID | FK → Role   |

---

### 9.3. Entidades de Recruiting (vacantes, pipeline, candidatos)

#### 9.3.1. Vacancy

Vacante / puesto ofertado.

| Campo               | Tipo     | Descripción                                             |
| ------------------- | -------- | ------------------------------------------------------- |
| id                  | UUID     | Identificador único de vacante                          |
| organization_id     | UUID     | FK → Organization                                       |
| title               | string   | Título del puesto                                       |
| department          | string   | Departamento / área                                     |
| location            | string   | Localización (ciudad / país / remoto)                   |
| employment_type     | enum     | `full_time`, `part_time`, `contract`, `internship`      |
| work_mode           | enum     | `onsite`, `remote`, `hybrid`                            |
| description         | text     | Descripción de la oferta                                |
| requirements        | text     | Requisitos (puede integrarse en description)            |
| benefits            | text     | Beneficios                                              |
| salary_range_min    | int      | Rango salarial mínimo (opcional)                        |
| salary_range_max    | int      | Rango salarial máximo (opcional)                        |
| currency            | string   | Moneda (ej. `EUR`, `USD`)                               |
| status              | enum     | `draft`, `pending_approval`, `open`, `paused`, `closed` |
| published_at        | datetime | Fecha/hora de publicación                               |
| closed_at           | datetime | Fecha de cierre                                         |
| created_by_user_id  | UUID     | FK → User (creador)                                     |
| approved_by_user_id | UUID     | FK → User (aprobador, opcional)                         |
| settings            | json     | Config extra (idiomas, plantillas asociadas, etc.)      |
| created_at          | datetime | Fecha de creación                                       |
| updated_at          | datetime | Última actualización                                    |

---

#### 9.3.2. VacancyStage

Configuración de etapas del pipeline para una vacante.

| Campo               | Tipo     | Descripción                              |
| ------------------- | -------- | ---------------------------------------- |
| id                  | UUID     | Identificador de la etapa                |
| vacancy_id          | UUID     | FK → Vacancy                             |
| name                | string   | Nombre de la etapa (Cribado, etc.)       |
| order_index         | int      | Orden en el pipeline                     |
| requires_evaluation | boolean  | ¿Requiere evaluación formal?             |
| is_terminal         | boolean  | ¿Es etapa final (ej. contrata/descarta)? |
| settings            | json     | Config (automatizaciones, SLA, etc.)     |
| created_at          | datetime |                                          |
| updated_at          | datetime |                                          |

> El pipeline es específico de cada vacante; podríamos extraer “plantillas de pipeline” en una entidad adicional si se desea reutilizar.

---

#### 9.3.3. VacancyAssignment

Qué usuarios están asociados a una vacante y con qué rol (recruiter principal, hiring manager, etc.).

| Campo           | Tipo     | Descripción                                           |
| --------------- | -------- | ----------------------------------------------------- |
| id              | UUID     | Identificador                                         |
| vacancy_id      | UUID     | FK → Vacancy                                          |
| user_id         | UUID     | FK → User                                             |
| role_in_vacancy | enum     | `owner`, `recruiter`, `hiring_manager`, `interviewer` |
| created_at      | datetime |                                                       |

---

#### 9.3.4. Candidate

Representa a una persona candidata (nivel organización).

| Campo            | Tipo     | Descripción                               |
| ---------------- | -------- | ----------------------------------------- |
| id               | UUID     | Identificador único de candidato          |
| organization_id  | UUID     | FK → Organization                         |
| first_name       | string   | Nombre                                    |
| last_name        | string   | Apellidos                                 |
| email            | string   | Email principal                           |
| phone            | string   | Teléfono (opcional)                       |
| current_location | string   | Localización actual                       |
| linkedin_url     | string   | Enlace LinkedIn (opcional)                |
| cv_url           | string   | URL del CV almacenado                     |
| source           | string   | Canal de origen (LinkedIn, Referal, etc.) |
| tags             | json     | Etiquetas (skills, seniority, etc.)       |
| created_at       | datetime | Fecha alta del candidato                  |
| updated_at       | datetime | Última actualización                      |

> El candidato es único dentro de una organización; **las aplicaciones** a vacantes se modelan aparte.

---

#### 9.3.5. CandidateApplication

Aplicación de un candidate a una vacancy (o incorporación manual al proceso).

| Campo            | Tipo     | Descripción                                                   |
| ---------------- | -------- | ------------------------------------------------------------- |
| id               | UUID     | Identificador único de la aplicación                          |
| candidate_id     | UUID     | FK → Candidate                                                |
| vacancy_id       | UUID     | FK → Vacancy                                                  |
| current_stage_id | UUID     | FK → VacancyStage                                             |
| status           | enum     | `in_process`, `hired`, `rejected`, `withdrawn`, `talent_pool` |
| applied_at       | datetime | Fecha de inicio de la candidatura                             |
| hired_at         | datetime | Fecha de contratación (si aplica)                             |
| rejected_at      | datetime | Fecha de rechazo (si aplica)                                  |
| rejection_reason | text     | Motivo de rechazo (opcional)                                  |
| metadata         | json     | Datos adicionales (ID externo, referidos, etc.)               |
| created_at       | datetime |                                                               |
| updated_at       | datetime |                                                               |

---

#### 9.3.6. ApplicationStageTransition

Histórico de cambios de etapa para una candidatura.

| Campo                 | Tipo     | Descripción                                     |
| --------------------- | -------- | ----------------------------------------------- |
| id                    | UUID     | Identificador transición                        |
| application_id        | UUID     | FK → CandidateApplication                       |
| from_stage_id         | UUID     | FK → VacancyStage (puede ser `null` si primera) |
| to_stage_id           | UUID     | FK → VacancyStage                               |
| changed_by_user_id    | UUID     | FK → User (quien hizo el cambio)                |
| changed_at            | datetime | Momento del cambio                              |
| note                  | text     | Nota asociada (opcional)                        |
| automation_trigger_id | UUID     | FK → AutomationTrigger (si disparó reglas)      |

---

### 9.4. Evaluaciones, scorecards y colaboración

#### 9.4.1. ScorecardTemplate

Plantilla de evaluación para un tipo de rol/etapa.

| Campo              | Tipo     | Descripción                                        |
| ------------------ | -------- | -------------------------------------------------- |
| id                 | UUID     | Identificador                                      |
| organization_id    | UUID     | FK → Organization                                  |
| name               | string   | Nombre (ej. “Backend Senior – Entrevista técnica”) |
| description        | text     | Descripción general                                |
| created_by_user_id | UUID     | FK → User                                          |
| structure          | json     | Definición de secciones, criterios, escala, pesos  |
| created_at         | datetime |                                                    |
| updated_at         | datetime |                                                    |

---

#### 9.4.2. ApplicationEvaluation

Evaluación concreta de un candidate en una application (scorecard rellena).

| Campo                  | Tipo     | Descripción                            |
| ---------------------- | -------- | -------------------------------------- |
| id                     | UUID     | Identificador                          |
| application_id         | UUID     | FK → CandidateApplication              |
| stage_id               | UUID     | FK → VacancyStage                      |
| evaluator_user_id      | UUID     | FK → User (ej. Hiring Manager)         |
| scorecard_template_id  | UUID     | FK → ScorecardTemplate                 |
| scores                 | json     | Respuestas / puntuaciones por criterio |
| overall_recommendation | enum     | `advance`, `reject`, `consider`        |
| comments               | text     | Comentarios libres                     |
| created_at             | datetime | Fecha de creación                      |
| updated_at             | datetime | Última modificación                    |

---

#### 9.4.3. Comment

Comentarios internos en contexto (sobre candidato, aplicación, vacante, etc.).

| Campo           | Tipo     | Descripción                                         |
| --------------- | -------- | --------------------------------------------------- |
| id              | UUID     | Identificador                                       |
| organization_id | UUID     | FK → Organization                                   |
| author_user_id  | UUID     | FK → User                                           |
| entity_type     | enum     | `vacancy`, `application`, `candidate`, `evaluation` |
| entity_id       | UUID     | ID de la entidad sobre la que se comenta            |
| content         | text     | Texto del comentario                                |
| thread_id       | UUID     | ID de hilo (para agrupar comentarios)               |
| created_at      | datetime | Fecha de creación                                   |

---

#### 9.4.4. Mention

Menciones dentro de un comentario (`@usuario`).

| Campo             | Tipo | Descripción   |
| ----------------- | ---- | ------------- |
| id                | UUID | Identificador |
| comment_id        | UUID | FK → Comment  |
| mentioned_user_id | UUID | FK → User     |

---

### 9.5. Automatizaciones (builder visual)

#### 9.5.1. AutomationFlow

Flujo de automatización configurable.

| Campo              | Tipo     | Descripción                                                |
| ------------------ | -------- | ---------------------------------------------------------- |
| id                 | UUID     | Identificador                                              |
| organization_id    | UUID     | FK → Organization                                          |
| name               | string   | Nombre del flujo (ej. “Invitar a entrevista”)              |
| description        | text     | Descripción funcional                                      |
| is_active          | boolean  | Si está activo                                             |
| scope              | enum     | `vacancy`, `organization` (aplicable global o por vacante) |
| created_by_user_id | UUID     | FK → User                                                  |
| graph_definition   | json     | Definición del flujo (nodos, conexiones, etc.)             |
| created_at         | datetime |                                                            |
| updated_at         | datetime |                                                            |

---

#### 9.5.2. AutomationTrigger

Condición que dispara un flujo (ej. “al cambiar a etapa X”).

| Campo              | Tipo     | Descripción                                             |
| ------------------ | -------- | ------------------------------------------------------- |
| id                 | UUID     | Identificador                                           |
| organization_id    | UUID     | FK → Organization                                       |
| automation_flow_id | UUID     | FK → AutomationFlow                                     |
| event_type         | enum     | `stage_changed`, `time_elapsed`, `status_changed`, etc. |
| conditions         | json     | Condiciones adicionales (p. ej., “to_stage=Entrevista”) |
| is_active          | boolean  | Si está activo                                          |
| created_at         | datetime |                                                         |

---

#### 9.5.3. AutomationRun

Ejecución concreta de un flujo sobre una entidad (aplicación, vacante...).

| Campo                 | Tipo     | Descripción                                 |
| --------------------- | -------- | ------------------------------------------- |
| id                    | UUID     | Identificador                               |
| automation_flow_id    | UUID     | FK → AutomationFlow                         |
| triggered_by_event_id | UUID     | FK → DomainEvent (opcional)                 |
| target_entity_type    | enum     | `application`, `vacancy`, `candidate`       |
| target_entity_id      | UUID     | ID de la entidad                            |
| status                | enum     | `pending`, `running`, `completed`, `failed` |
| started_at            | datetime | Inicio de ejecución                         |
| finished_at           | datetime | Fin de ejecución                            |
| log                   | json     | Detalles de pasos ejecutados, errores, etc. |

---

### 9.6. Integraciones (job boards y calendarios)

#### 9.6.1. JobBoardIntegration

Configuración de integración de una organización con un job board.

| Campo           | Tipo     | Descripción                           |
| --------------- | -------- | ------------------------------------- |
| id              | UUID     | Identificador                         |
| organization_id | UUID     | FK → Organization                     |
| provider        | enum     | `linkedin`, `indeed`, `infojobs`, ... |
| api_key         | string   | Credencial (en vault seguro)          |
| settings        | json     | Config específicas de proveedor       |
| is_active       | boolean  | Activo/inactivo                       |
| created_at      | datetime |                                       |
| updated_at      | datetime |                                       |

---

#### 9.6.2. JobBoardPosting

Publicación de una vacancy en un job board concreto.

| Campo                    | Tipo     | Descripción                                  |
| ------------------------ | -------- | -------------------------------------------- |
| id                       | UUID     | Identificador                                |
| vacancy_id               | UUID     | FK → Vacancy                                 |
| job_board_integration_id | UUID     | FK → JobBoardIntegration                     |
| external_job_id          | string   | ID de la oferta en el job board              |
| url                      | string   | URL pública de la oferta                     |
| status                   | enum     | `pending`, `published`, `failed`, `archived` |
| error_message            | text     | Detalles en caso de fallo                    |
| created_at               | datetime |                                              |
| updated_at               | datetime |                                              |

---

#### 9.6.3. CalendarIntegration

Conexión con calendarios externos (Google Calendar, MS Outlook).

| Campo           | Tipo     | Descripción                              |
| --------------- | -------- | ---------------------------------------- |
| id              | UUID     | Identificador                            |
| organization_id | UUID     | FK → Organization                        |
| user_id         | UUID     | FK → User al que pertenece el calendario |
| provider        | enum     | `google`, `microsoft`                    |
| access_token    | string   | Token (gestionado en vault)              |
| refresh_token   | string   | Refresh token (opcional)                 |
| settings        | json     | Config extra (calendario por defecto…)   |
| is_active       | boolean  |                                          |
| created_at      | datetime |                                          |
| updated_at      | datetime |                                          |

---

#### 9.6.4. InterviewAppointment

Cita de entrevista agendada (por recruiter o autoprogramada por el candidato).

| Campo               | Tipo     | Descripción                                          |
| ------------------- | -------- | ---------------------------------------------------- |
| id                  | UUID     | Identificador                                        |
| application_id      | UUID     | FK → CandidateApplication                            |
| interviewer_user_id | UUID     | FK → User (entrevistador principal)                  |
| start_time          | datetime | Inicio de la entrevista                              |
| end_time            | datetime | Fin de la entrevista                                 |
| location            | string   | URL videollamada o sala física                       |
| source              | enum     | `manual`, `self_service`                             |
| status              | enum     | `scheduled`, `rescheduled`, `cancelled`, `completed` |
| calendar_event_id   | string   | ID evento en calendario externo                      |
| created_at          | datetime |                                                      |
| updated_at          | datetime |                                                      |

---

### 9.7. Mensajes, IA y tracking de candidatura

#### 9.7.1. MessageTemplate

Plantillas de mensaje (emails, notificaciones) con soporte de IA.

| Campo              | Tipo     | Descripción              |
| ------------------ | -------- | ------------------------ |
| id                 | UUID     | Identificador            |
| organization_id    | UUID     | FK → Organization        |
| name               | string   | Nombre plantilla         |
| channel            | enum     | `email`, `sms`, `in_app` |
| subject            | string   | Asunto (si aplica)       |
| body               | text     | Texto con placeholders   |
| created_by_user_id | UUID     | FK → User                |
| created_at         | datetime |                          |
| updated_at         | datetime |                          |

---

#### 9.7.2. Message

Mensaje concreto enviado a un candidato o usuario interno.

| Campo           | Tipo     | Descripción                          |
| --------------- | -------- | ------------------------------------ |
| id              | UUID     | Identificador                        |
| organization_id | UUID     | FK → Organization                    |
| application_id  | UUID     | FK → CandidateApplication (opcional) |
| to_email        | string   | Destinatario (email)                 |
| to_user_id      | UUID     | FK → User (si es interno)            |
| channel         | enum     | `email`, `sms`, `in_app`             |
| subject         | string   | Asunto                               |
| body            | text     | Contenido final enviado              |
| sent_at         | datetime | Fecha/hora envío                     |
| status          | enum     | `pending`, `sent`, `failed`          |
| error_message   | text     | Detalle en caso de fallo             |

---

#### 9.7.3. CandidatePortalSession

Sesiones del candidato para ver tracking/autoprogramar (cuando el portal esté más desarrollado).

| Campo          | Tipo     | Descripción               |
| -------------- | -------- | ------------------------- |
| id             | UUID     | Identificador             |
| application_id | UUID     | FK → CandidateApplication |
| access_token   | string   | Token temporal de acceso  |
| expires_at     | datetime | Expiración del token      |
| created_at     | datetime |                           |

---

### 9.8. Cumplimiento y privacidad (RGPD)

#### 9.8.1. CandidateConsent

Registro de consentimientos del candidato.

| Campo           | Tipo     | Descripción                                |
| --------------- | -------- | ------------------------------------------ |
| id              | UUID     | Identificador                              |
| candidate_id    | UUID     | FK → Candidate                             |
| organization_id | UUID     | FK → Organization                          |
| consent_type    | enum     | `data_processing`, `cv_reuse`, `marketing` |
| granted         | boolean  | `true` = aceptado, `false` = revocado      |
| granted_at      | datetime | Fecha de otorgamiento/revocación           |
| source          | string   | Origen (portal, email, etc.)               |

---

#### 9.8.2. DataRetentionPolicy

Políticas de retención de datos por organización.

| Campo                   | Tipo     | Descripción                                 |
| ----------------------- | -------- | ------------------------------------------- |
| id                      | UUID     | Identificador                               |
| organization_id         | UUID     | FK → Organization                           |
| entity_type             | enum     | `candidate`, `application`, `message`, etc. |
| retention_period_months | int      | Meses de retención                          |
| created_at              | datetime |                                             |
| updated_at              | datetime |                                             |

---

#### 9.8.3. DataRetentionJob (ejecuciones)

Ejecuciones de borrado/anonimización programadas.

| Campo           | Tipo     | Descripción                             |
| --------------- | -------- | --------------------------------------- |
| id              | UUID     | Identificador                           |
| organization_id | UUID     | FK → Organization                       |
| entity_type     | enum     | Entidad afectada                        |
| run_at          | datetime | Momento de la ejecución                 |
| items_affected  | int      | Registros procesados                    |
| details         | json     | Info adicional (IDs anonimizadas, etc.) |

---

### 9.9. Eventos de dominio / auditoría

#### 9.9.1. DomainEvent

Registro genérico de eventos clave (para auditoría y debugging).

| Campo           | Tipo     | Descripción                                      |
| --------------- | -------- | ------------------------------------------------ |
| id              | UUID     | Identificador                                    |
| organization_id | UUID     | FK → Organization                                |
| event_type      | string   | Tipo de evento (ej. `APPLICATION_STAGE_CHANGED`) |
| entity_type     | string   | Tipo entidad principal                           |
| entity_id       | UUID     | ID entidad principal                             |
| payload         | json     | Datos contextuales                               |
| created_at      | datetime | Momento del evento                               |

---

### 9.10. Diagrama ER (Mermaid)

Representación simplificada del modelo de datos (principales entidades y relaciones).

```mermaid
erDiagram
  ORGANIZATION ||--o{ USER : has
  ORGANIZATION ||--o{ VACANCY : has
  ORGANIZATION ||--o{ CANDIDATE : has
  ORGANIZATION ||--o{ AUTOMATIONFLOW : has
  ORGANIZATION ||--o{ JOBBOARDINTEGRATION : has

  USER }o--o{ ROLE : "has"
  ROLE }o--o{ PERMISSION : "grants"

  VACANCY ||--o{ VACANCYSTAGE : "defines pipeline"
  VACANCY ||--o{ VACANCYASSIGNMENT : "assigned users"
  VACANCY ||--o{ JOBBOARDPOSTING : "published as"

  CANDIDATE ||--o{ CANDIDATEAPPLICATION : "applies to"
  VACANCY ||--o{ CANDIDATEAPPLICATION : "receives"

  CANDIDATEAPPLICATION ||--o{ APPLICATIONSTAGETRANSITION : "changes stage"
  CANDIDATEAPPLICATION ||--o{ APPLICATIONEVALUATION : "has evaluations"
  CANDIDATEAPPLICATION ||--o{ INTERVIEWAPPOINTMENT : "has interviews"
  CANDIDATEAPPLICATION ||--o{ MESSAGE : "gets messages"

  SCORECARDTEMPLATE ||--o{ APPLICATIONEVALUATION : "used in"

  COMMENT }o--|| USER : "authored by"
  COMMENT }o--|| ORGANIZATION : "belongs to"

  AUTOMATIONFLOW ||--o{ AUTOMATIONTRIGGER : "has"
  AUTOMATIONFLOW ||--o{ AUTOMATIONRUN : "runs"

  JOBBOARDINTEGRATION ||--o{ JOBBOARDPOSTING : "creates"

  ORGANIZATION ||--o{ CANDIDATECONSENT : "stores consents"
  ORGANIZATION ||--o{ DATARETENTIONPOLICY : "has policies"
```

---

## 10. Fase 4 — Diseño de alto nivel del sistema

### 10.1. Principios arquitectónicos

* **Modular monolith**:

  * Un solo backend desplegable, pero **modularizado por dominios** (Recruitment Core, Collaboration, Automation, Integrations, etc.).
  * Con la vista puesta en poder extraer, en el futuro, microservicios críticos (por ejemplo, el Automation Engine o Integrations).

* **API-first / web-first**:

  * Un **Backend API REST/GraphQL** consumido por la web app, y abierto a integraciones futuras (HRIS, partners, etc.).

* **Stack propuesto (sugerencia base)**

  * **Backend:** Node.js + **NestJS** (TypeScript, modular, ideal para modular monolith).
  * **Frontend:** React + **Next.js** (SSR, SEO para ofertas públicas, buen DX).
  * **BBDD principal:** **PostgreSQL** (relacional, potente para reporting básico).
  * **Cola / mensajería:** Redis / RabbitMQ (para ejecuciones de automatizaciones y tareas async).
  * **Cache:** Redis (opcional, para algunas lecturas intensivas).
  * **Infra:** Docker + contenedor (Kubernetes / ECS / Cloud Run en una fase posterior).

* **Requisitos no funcionales integrados en el diseño:**

  * Disponibilidad objetivo ≈ **99.5%** (SLA razonable para MVP).
  * Latencia “humana razonable”, pero **no real time estricto** (los eventos pueden procesarse en background).
  * Datos alojados en la **UE** y cumplimiento RGPD (consentimientos, retención, borrado/anonimización).

---

### 10.2. Módulos lógicos principales

Dentro del backend modular monolith (LTI Core API) planteamos los siguientes módulos:

1. **Recruitment Core Module**

   * Gestiona: `Organization`, `User`, `Vacancy`, `VacancyStage`, `Candidate`, `CandidateApplication`, `ApplicationStageTransition`, `InterviewAppointment`.
   * Es el **sistema de registro** del ATS.

2. **Collaboration & Evaluation Module**

   * Gestiona: `ScorecardTemplate`, `ApplicationEvaluation`, `Comment`, `Mention`, “decision rooms”.
   * Implementa la lógica de colaboración Recruiter↔Manager.

3. **Automation & Orchestration Engine [FOCO C4]**

   * Gestiona: `AutomationFlow`, `AutomationTrigger`, `AutomationRun`.
   * Orquesta ejecuciones async (envío de mensajes, recordatorios, autoprogramación, etc.).
   * Se apoya en una cola de tareas y workers.

4. **Messaging & Notification Module**

   * Gestiona: `MessageTemplate`, `Message`.
   * Encapsula la integración con proveedores de email/SMS y notificaciones internas.

5. **Integrations Module**

   * Submódulos:

     * Job Boards: `JobBoardIntegration`, `JobBoardPosting`.
     * Calendarios: `CalendarIntegration`.
   * Da servicios a Recruitment Core y al Automation Engine.

6. **Compliance & Audit Module**

   * Gestiona: `CandidateConsent`, `DataRetentionPolicy`, `DataRetentionJob`, `DomainEvent`.
   * Se integra con todos los demás para logging y retención.

---

### 10.3. C4 — Nivel 1 (Context Diagram)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR

  %% Usuarios
  subgraph Users [Usuarios]
    HR["HR / Talent Lead"]
    R["Recruiter"]
    HM["Hiring Manager"]
    C["Candidate"]
  end

  %% Sistema principal
  LTI["LTI ATS<br/>(Sistema principal)"]

  %% Sistemas externos
  subgraph ExternalSystems ["Sistemas Externos"]
    JB["Job Boards<br/>(LinkedIn, Indeed...)"]
    CAL["Calendar Providers<br/>(Google, Microsoft)"]
    MAIL["Email/SMS Provider"]
    HRIS["HRIS / Payroll<br/>(fase futura)"]
  end

  %% Relaciones Usuario → LTI
  HR --> LTI
  R --> LTI
  HM --> LTI
  C --> LTI

  %% Relaciones LTI → Sistemas externos
  LTI --> JB
  LTI --> CAL
  LTI --> MAIL
  LTI --> HRIS
```

**Idea clave:**
Todos los usuarios internos (HR, Recruiter, Hiring Manager) trabajan en LTI ATS. El candidato interactúa con LTI vía formularios de oferta, tracking de candidatura y autoprogramación. LTI se integra con job boards, calendarios y proveedores de mensajería; HRIS queda para fases posteriores.

---

### 10.4. C4 — Nivel 2 (Container Diagram)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB

  %% CLIENT
  subgraph ClientSide ["Client Side"]
    WebApp["Web App<br/>React + Next.js"]
  end

  %% SERVER
  subgraph ServerSide ["Server Side"]
    subgraph LTIAPI ["LTI Core API<br/>(NestJS Modular Monolith)"]
      RecruitmentCore["Recruitment Core Module"]
      Collaboration["Collaboration & Evaluation Module"]
      AutomationEngine["Automation & Orchestration Engine"]
      Messaging["Messaging & Notification Module"]
      Integrations["Integrations Module"]
      Compliance["Compliance & Audit Module"]
    end

    Worker["Background Worker(s)<br/>Automation Runner"]
  end

  %% DATA
  subgraph DataLayer ["Data Layer"]
    DB[(PostgreSQL)]
    Cache[(Redis Cache)]
    Queue[(Redis/RabbitMQ Queue)]
  end

  %% EXTERNAL
  subgraph External ["External Services"]
    JobBoards["Job Boards APIs"]
    Calendars["Calendar APIs"]
    EmailSMS["Email/SMS Provider"]
  end

  %% Connections
  WebApp --> LTIAPI

  RecruitmentCore --> DB
  Collaboration --> DB
  AutomationEngine --> DB
  Messaging --> DB
  Integrations --> DB
  Compliance --> DB

  AutomationEngine --> Queue
  Worker --> Queue
  Worker --> DB

  Integrations --> JobBoards
  Integrations --> Calendars
  Messaging --> EmailSMS

  Cache --> WebApp
```

**Notas:**

* El **Automation Engine** vive como módulo dentro de LTI Core API (para configuración, lectura de dominio, etc.), pero su ejecución pesada se hace en uno o varios **Background Workers** que leen de la cola (`Queue`).
* El **Recruitment Core** es el dueño de la lógica de negocio “pura ATS” (candidaturas, vacantes, etc.).
* El **Automation Engine** nunca manipula datos de dominio “a lo loco”; se apoya en servicios/Repos del Core para cambiar estados.

---

## 11. C4 — Profundizando en el Automation & Orchestration Engine

Ahora bajamos a **Nivel 3 (Componentes)** dentro del contenedor **Automation & Orchestration Engine**.

### 11.1. Objetivos del Automation Engine

* Permitir a usuarios con permisos definir **flujos visuales** que reaccionan a eventos del ATS (cambio de etapa, tiempo transcurrido, etc.).
* Ejecutar esos flujos de forma **asíncrona**, fiable y multi-tenant:

  * Enviar mensajes a candidatos/usuarios.
  * Crear recordatorios y tareas.
  * Lanzar integraciones (job boards, calendarios).
* Mantener **trazabilidad y logs** de cada ejecución (para debugging y compliance).
* Integrarse con componentes de IA para:

  * Redactar textos sugeridos (ofertas, emails).
  * Generar insights ligeros (p.ej. “este candidato encaja por X/Y”).

---

### 11.2. Componentes internos (Nivel 3)

Componentes lógicos dentro del módulo **Automation & Orchestration Engine**:

1. **Automation Flow Manager**

   * CRUD de `AutomationFlow` (diseño de flujos) y `AutomationTrigger`.
   * Valida la estructura del grafo (nodos, conexiones, tipos de nodo, etc.).
   * Expone API al frontend para el **builder visual**.

2. **Trigger Listener & Event Dispatcher**

   * Escucha eventos del dominio (por ejemplo, `APPLICATION_STAGE_CHANGED`, `INTERVIEW_NO_SLOT_SELECTED`…).
   * Evalúa los `AutomationTrigger` que aplican a ese evento (condiciones).
   * Cuando procede, crea un `AutomationRun` y lo encola en `Queue`.

3. **Automation Runtime (Engine de ejecución)**

   * Lógica central que procesa un `AutomationRun`:

     * Carga el `AutomationFlow`.
     * Ejecuta nodos paso a paso.
     * Mantiene estado de la ejecución (para pausas, esperas, reintentos).
   * Vive principalmente dentro de los **Background Workers**.

4. **Node Handlers**

   * Conjunto de componentes especializados para cada tipo de nodo:

     * `MessagingNodeHandler` (enviar email/SMS/notificación).
     * `CalendarNodeHandler` (crear/actualizar citas de entrevista).
     * `DelayNodeHandler` (esperar X tiempo).
     * `ConditionNodeHandler` (evaluar condiciones: stage, score, etc.).
     * `WebhooksNodeHandler` (futuro).

5. **Rule & Condition Evaluator**

   * Interpreta condiciones definidas en triggers y nodos (ej. JSON de reglas).
   * Se apoya en datos del **Recruitment Core** (via servicios/repos) para tomar decisiones (“si stage=Entrevista con Manager y score>=4 → rama A”).

6. **Integration Adapter Layer**

   * Adapta peticiones del Engine hacia:

     * Módulo `Messaging` (para envío de mensajes).
     * Módulo `Integrations` (Job Boards, Calendars).
     * Servicios de IA (para generar texto sugerido).
   * Aísla el Engine de detalles de APIs externas.

7. **Automation Logger & Monitor**

   * Registra logs detallados en `AutomationRun.log` y `DomainEvent`.
   * Ofrece vistas para:

     * Estado de ejecuciones (pending/running/completed/failed).
     * Reintentos y errores.
   * Base para un futuro panel de observabilidad.

---

### 11.3. C4 Nivel 3 — Diagrama de componentes del Automation Engine

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR

  subgraph LTIAPI[LTI Core API]
    subgraph RecruitmentCore[Recruitment Core Module]
      RCService[Application & Vacancy Services]
    end
    subgraph MessagingModule[Messaging Module]
      MsgService[Messaging Service]
    end
    subgraph IntegrationsModule[Integrations Module]
      JobBoardSvc[Job Board Service]
      CalendarSvc[Calendar Service]
    end
    subgraph AutomationModule[Automation & Orchestration Engine]
      FlowMgr[Automation Flow Manager]
      TriggerListener[Trigger Listener & Event Dispatcher]
      Runtime[Automation Runtime]
      RuleEval[Rule & Condition Evaluator]
      NodeHandlers[Node Handlers<br/>Messaging, Calendar, Delay...]
      IntAdapter[Integration Adapter Layer]
      AutoLogger[Automation Logger & Monitor]
    end
  end

  subgraph WorkerSide[Background Workers]
    WorkerRuntime[Automation Runtime Worker]
  end

  Queue[(Queue)]
  DB[(DB - Automation Tables)]
  EmailSMS[Email/SMS Provider]
  Calendars[Calendar APIs]

  %% Relaciones

  RCService -->|Publica DomainEvents| TriggerListener
  TriggerListener -->|Consulta triggers activos| FlowMgr
  TriggerListener -->|Crea AutomationRun| DB
  TriggerListener -->|Encola ejecución| Queue

  Queue --> WorkerRuntime
  WorkerRuntime --> Runtime

  Runtime -->|Lee definición de flow| FlowMgr
  Runtime -->|Evalúa condiciones| RuleEval
  Runtime -->|Ejecuta nodos| NodeHandlers
  Runtime -->|Registra estado| AutoLogger
  AutoLogger --> DB

  NodeHandlers --> IntAdapter
  IntAdapter --> MsgService
  IntAdapter --> JobBoardSvc
  IntAdapter --> CalendarSvc

  MsgService --> EmailSMS
  CalendarSvc --> Calendars
  FlowMgr --> DB
  TriggerListener --> DB
  Runtime --> DB
```

**Lectura rápida del diagrama:**

* El **Recruitment Core** emite eventos de dominio (p.ej. cuando cambia la etapa de una candidatura).
* El **Trigger Listener** detecta esos eventos, comprueba si hay triggers configurados y, si toca, crea un `AutomationRun` y lo encola.
* Un **Background Worker** recoge el `AutomationRun`, invoca al **Automation Runtime**, que:

  * Carga el flujo (`Flow Manager` + DB).
  * Evalúa condiciones (`Rule Evaluator`).
  * Ejecuta nodos (`Node Handlers`).
  * Para los nodos que interactúan con el exterior, usa el `Integration Adapter` hacia `Messaging` / `Integrations`.
* Todo se va registrando en `Automation Logger` para permitir trazabilidad, reintentos, debugging y métricas.

---

### 11.4. Nivel 4 (esbozo) — Ejemplo de flujo típico

No dibujo un L4 completo (clases concretas), pero dejo un ejemplo de **flujo de automatización** típico en términos del Engine:

**Caso:** “Cuando un candidato pasa a etapa ‘Invitar a entrevista’ → enviar email de invitación + link de autoprogramación + recordar si no responde en 48h”

1. `APPLICATION_STAGE_CHANGED` (de etapa “Cribado” a “Invitar a entrevista”)
2. `TriggerListener` encuentra un `AutomationTrigger`:

   * `event_type = stage_changed`
   * `conditions.to_stage = Invitación a entrevista`
3. Se crea `AutomationRun` con `target_entity_type = application`, `target_entity_id = X`.
4. `WorkerRuntime` procesa el run:

   * NODO 1 (`MessagingNodeHandler`):

     * Pide a IA un texto base de invitación (opcional).
     * Construye mensaje final con plantilla + texto IA.
     * Llama a `MessagingService` → Email al candidato.
   * NODO 2 (`CalendarNodeHandler`):

     * Pide slots disponibles a `CalendarService` (o usa fallback).
     * Genera link de autoprogramación.
     * Añade el link al mensaje (ya enviado o en uno nuevo).
   * NODO 3 (`DelayNodeHandler`):

     * Espera 48h.
   * NODO 4 (`ConditionNodeHandler`):

     * Comprueba si la `InterviewAppointment` existe para esa aplicación.
     * Si NO: vuelve a NODO 1 con un mensaje de recordatorio.
5. `AutomationLogger` deja toda la trazabilidad disponible para el Recruiter.

---

## Referencias

1. [Applicant Tracking System Market Size, Share][1]  
2. [Complete ATS Software Feature List | RecruitNicely][2]  
3. [Applicant Tracking System Market Trends & Growth Analysis][3]  
4. [The Best Collaborative Hiring Platform ATS of 2025][4]  
5. [Applicant Tracking Systems Software Market 2024-2032][5]  
6. [Applicant Tracking (ATS) Software Market Size & Share][6]  
7. [Most innovative features of modern ATS][7]  
8. [Applicant Tracking System (ATS) Market Growth Analysis][8]  
9. [Recruitee ATS][9]  
10. [Applicant Tracking System Market Size, Forecasts][10]  
11. [7 Best ATS for 2025][11]

[1]: https://www.marketsandmarkets.com/Market-Reports/applicant-tracking-system-market-27004100.html?utm_source=chatgpt.com "Applicant Tracking System Market Size, Share"
[2]: https://recruitnicely.com/features?utm_source=chatgpt.com "Complete ATS Software Feature List | RecruitNicely"
[3]: https://www.snsinsider.com/reports/applicant-tracking-system-market-3184?utm_source=chatgpt.com "Applicant Tracking System Market Trends & Growth Analysis"
[4]: https://www.mokahr.io/articles/en/the-best-collaborative-hiring-platform-ats?utm_source=chatgpt.com "The Best Collaborative Hiring Platform ATS of 2025"
[5]: https://introspectivemarketresearch.com/reports/applicant-tracking-systems-software-market/?utm_source=chatgpt.com "Applicant Tracking Systems Software Market 2024-2032"
[6]: https://www.marketgrowthreports.com/market-reports/applicant-tracking-ats-software-market-103324?utm_source=chatgpt.com "Applicant Tracking (ATS) Software Market Size & Share ..."
[7]: https://blogs.psico-smart.com/blog-what-are-the-most-innovative-features-of-modern-ats-platforms-that-can-189303?utm_source=chatgpt.com "What are the most innovative features of modern ATS ..."
[8]: https://www.technavio.com/report/applicant-tracking-systems-market-industry-analysis?utm_source=chatgpt.com "Applicant Tracking System (ATS) Market Growth Analysis"
[9]: https://recruitee.com/?utm_source=chatgpt.com "Recruitee: Modern ATS & collaborative recruitment software"
[10]: https://www.gminsights.com/industry-analysis/applicant-tracking-system-market?utm_source=chatgpt.com "Applicant Tracking System Market Size, Forecasts 2025-2034"
[11]: https://www.klearskill.com/blog-post/best-ats?utm_source=chatgpt.com "7 Best ATS for Streamlining Hiring in 2025"