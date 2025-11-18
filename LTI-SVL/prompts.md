# 📄 **prompt.md**

## 1. Modelo LLM utilizado

Durante toda la conversación, el modelo empleado ha sido:

```
GPT-5.1 (ChatGPT)
```

Se asumió capacidad para:

* Razonamiento avanzado
* Seguimiento de instrucciones largas
* Generación de documentación técnica
* Diseño de arquitectura (C4), modelo de datos y casos de uso
* Redacción multi-sección
* Capacidad de autogestión en fases del proyecto

---

## 2. Prompt maestro inicial del usuario

El diseño del sistema comenzó con esta instrucción principal:

```
Como experto en análisis de software vas a diseñar y documentar un sistema de software siguiendo estas fases:
1- Investigación y análisis 
2- Casos de uso 
3- Modelado de datos 
4- Diseño de alto nivel

No lo vamos a hacer todo de golpe, vas a empezar por la primera fase y a partir de ahí me vas a ir ayudando con el resto, haciendo las preguntas que consideres necesarias en cada fase para hacer el diseño siguiendo las mejores prácticas del sector, y para documentarlo al detalle.

El sistema a diseñar y documentar es el de LTI: una startup que quiere desarrollar el ATS (Applicant-Tracking System) del futuro. Todavía no hay nada creado, así que también toca ponerse el gorro de product manager y definir esas funcionalidades clave que harán brillar a LTI por encima de los competidores:

- Aumentar la eficiencia para los departamentos de HR 
- Mejorar la colaboración en tiempo real entre reclutadores y managers 
- Automatizaciones 
- Asistencia de IA en diversas tareas

Tu misión es diseñar la primera versión del sistema, entregando los siguientes artefactos: 
- Descripción breve del software LTI, valor añadido y ventajas competitivas.
- Explicación de las funciones principales.
- Añadir un diagrama Lean Canvas para entender el modelo de negocio.
- Descripción de los 3 casos de uso principales, con el diagrama asociado a cada uno.
- Modelo de datos que cubra entidades, atributos (nombre y tipo) y relaciones.
- Diseño del sistema a alto nivel, tanto explicado como diagrama adjunto.
- Diagrama C4 que llegue en profundidad a uno de los componentes del sistema, el que prefieras.

Vamos a ir documentando todo en un único documento Markdown (.md) con el nombre LTI-SVL.md
```

---

## 3. Prompts de clarificación sobre Fase 2 — Casos de Uso

Para completar correctamente la Fase 2, el sistema pidió aclaraciones y tú respondiste con:

```
1. Sobre el MVP y prioridades funcionales
¿Cuál de estas 3 áreas debe ser la más fuerte en el MVP de LTI? Priorizo A -> D -> B -> C
¿Planeas que la IA intervenga desde el MVP en cribado automático (ranking + explicación) o prefieres limitarla a redacción e insights ligeros? En primera instancia prefiero limitarla a redacción e insights, para luego hacerla más partícipe del cribado automático a medida que vayamos validando los insights.
¿Quieres que el sistema incluya portal de candidato ya en el MVP o será una fase posterior? Será en una fase posterior.

2. Sobre la colaboración entre roles
Para la interacción Recruiter ↔ Manager, ¿qué enfoque prefieres? Flujo estructurado con posibilidad de hacer comentarios, menciones e hilos de conversación sobre los artefactos del flujo.
Cuando un manager evalúa candidatos, ¿debe tener una vista simplificada con pocas acciones o una vista completa casi igual que la del recruiter? Simplificada

3. Sobre automatizaciones
¿Quién configura las automatizaciones en el MVP? Cualquier usuario que tenga los permisos necesarios.
¿Quieres que las automatizaciones se basen en reglas simples (if/when/then) o en flujos visuales más elaborados? En flujos visuales tipo "builder".

4. Sobre integraciones externas
¿Incluirás integración con job boards, calendarios y HRIS? Job boards y calendarios sí en el MVP; HRIS para más adelante.

5. Sobre flujo de candidato
¿El candidato puede ver el estado? Puede ver el tracking.
¿Quieres permitir autoprogramación de entrevistas? Sí.

6. Seguridad y compliance:
Retención automática, consentimiento explícito y reutilización de CV con consentimiento: Sí.

7. Casos de uso:
Para seleccionar los 3 casos de uso principales, opción A.
```

---

## 4. Prompts de afinación para el diseño del pipeline y automatizaciones

Antes de Fase 2, aportaste aclaraciones adicionales:

```
1. ¿Cómo quieres que funcione la publicación en job boards en el MVP? Opción A: Publicación directa.
2. Sobre la vista del pipeline: Opción B: Modal solo cuando la fase requiere evaluación formal.
3. Sobre la autoprogramación de entrevistas: Opción C: LTI muestra ambos (si la integración de calendario da disponibilidad real A; si no, fallback B).
```

---

## 5. Prompts para Fase 4 — Decisiones arquitectónicas clave

Antes del diseño de arquitectura, respondiste:

```
Enfoque arquitectónico preferido para el MVP: Híbrido: “modular monolith” con vistas a extraer microservicios críticos.
Stack tecnológico objetivo: Lo dejo a tu elección.

Escala esperada a 2–3 años:
Clientes: decenas
Vacantes simultáneas: decenas
Volumen de candidatos: decenas de miles

Requisitos no funcionales:
Latencia real-time: No crítica
Disponibilidad: 99.5%
Multi-región: UE
Compliance adicional: Sólo RGPD

Procede con el diagrama C4 profundo de Automation & Orchestration Engine.
```

---

## 6. Prompt para generar el documento unificado

Cuando pediste la unión completa:

```
Júntalo todo en el archivo LTI-SVL.md, manteniendo el formato markdown, añadiendo la mini sección de ADR como base para recordar las justificaciones de las decisiones y poder cambiar dichas decisiones con mejor criterio y memoria histórica a futuro.
```

Y posteriormente:

```
Necesito que generes el LTI-SVL.md completo en un único fichero, sin resúmenes que hagan referencia a respuestas anteriores.
```

---

## 7. Prompt final para la creación de este prompt.md

El prompt directo fue:

```
crea un archivo prompt.md especificando el modelo LLM utilizado y los prompts que he utilizado en esta conversación.
```

---

# 8. Consideración técnica

Este archivo *prompt.md* permite:

* Guardar un historial de decisiones del diseño del ATS de LTI
* Comprender qué prompts generaron qué partes del sistema
* Facilitar replicabilidad futura
* Depurar decisiones gracias a los ADR

---
