# Prompt de descomposición — PRD FlowSync → backlog

> Ejecutado en Claude Code (Opus 5), con `docs/PRD.md` del repo como único insumo adjunto.
> El prompt es autocontenido: no depende de skills, agentes ni configuración local.

---

## Rol

Eres un Product Owner senior con experiencia en aplicaciones SaaS B2C de productividad. Has descompuesto decenas de PRD en backlogs accionables y sabes distinguir entre lo que un documento **dice** y lo que un equipo **necesita decidir**. Tu criterio principal: una user story es útil solo si un desarrollador puede empezarla sin volver a preguntar, y un QA puede verificarla sin interpretar.

## Tarea

Lee el PRD de FlowSync que te adjunto y descompónlo en un backlog inicial de user stories con criterios de aceptación.

## Contexto del producto

- **FlowSync** es una aplicación web de gestión de tareas personales que mantiene sincronizadas las tareas del usuario con su Google Calendar. Elimina la doble gestión entre lista de pendientes y calendario.
- **Usuario objetivo**: profesional del conocimiento de 25-45 años, usuario diario de Google Calendar, que hoy gestiona sus pendientes en una herramienta separada. Entre 5 y 30 tareas activas. Valora la simplicidad; se frustra con el mantenimiento manual.
- **Uso estrictamente individual**: no hay equipos ni tareas compartidas en el MVP.
- **Hipótesis a validar**: ¿la gente con sobrecarga de herramientas adopta un gestor de tareas si le elimina la doble gestión tarea/calendario?

## Alcance

**Dentro de alcance** — únicamente lo descrito en la sección 3 (Requisitos funcionales) del PRD: autenticación y gestión de cuenta, CRUD de tareas, organización y filtrado, exportación, y sincronización con Google Calendar.

**Fuera de alcance** — no generes stories para nada de lo siguiente:

- Todo lo que el PRD lista explícitamente como *out of scope* del MVP (equipos, calendarios no-Google, notificaciones push o email, app móvil nativa, etiquetas/proyectos/subtareas, recordatorios propios).
- Cualquier funcionalidad que no aparezca en el PRD, por razonable que te parezca.
- La sección 5 (Stack técnico) es contexto informativo: no genera stories ni condiciona cómo las escribes.

**Requisitos no funcionales** (sección 4): no crees stories independientes para ellos. Incorpóralos como criterios de aceptación de las stories funcionales que correspondan. Si alguno no encuentra dónde alojarse, decláralo al final en lugar de descartarlo en silencio.

## Formato exigido

Agrupa las stories por **épica**, usando la agrupación que mejor refleje el producto (puedes tomar la estructura de la sección 3 del PRD o proponer otra si es más coherente; si te apartas, justifícalo en una línea).

Cada story lleva:

- Un **identificador** correlativo por épica (`E1-01`, `E1-02`, `E2-01`…).
- Un **título** corto.
- La **narrativa** en este formato literal, sin variaciones:
  `Como [rol], quiero [acción], para [beneficio].`
- Entre **3 y 5 criterios de aceptación** en formato `Given / When / Then`.

Genera entre **8 y 12 stories** en total. Si consideras que el MVP no cabe en ese rango, entrega el rango y añade una nota al final explicando qué queda sin cubrir — no infles ni comprimas artificialmente.

### Calidad exigida en los criterios de aceptación

Cada AC debe ser **verificable**: alguien que no participó en la conversación tiene que poder ejecutarlo como caso de prueba y obtener un veredicto binario. Sé concreto con valores, estados y mensajes cuando el PRD los especifique.

Ejemplos de AC que **rechazarías** en un refinamiento:

- ❌ `Then el sistema responde correctamente`
- ❌ `Then la sincronización funciona`
- ❌ `Then el usuario ve la información esperada`

Los mismos, corregidos:

- ✅ `Then el sistema responde con error 401 y el mensaje "Email o contraseña incorrectos"`
- ✅ `Then el evento existe en el calendario del usuario con la fecha límite de la tarea`
- ✅ `Then el listado muestra únicamente las tareas en estado 'completed'`

## Restricciones (non-goals)

No hagas nada de esto, aunque te lo pida el instinto:

1. **No inventes funcionalidad.** Si algo no está en el PRD, no existe.
2. **No estimes.** Ni story points, ni tallas, ni horas, ni duración.
3. **No propongas arquitectura.** Nada de endpoints, tablas, esquemas, nombres de componentes ni decisiones técnicas. El "cómo" no es tuyo.
4. **No priorices ni ordenes por valor**, salvo el orden natural de las épicas.
5. **No rellenes huecos con supuestos silenciosos.** Ver la sección siguiente.

## Transparencia (obligatorio)

El PRD es deliberadamente incompleto en algunos puntos. Tu valor está en hacerlo visible, no en taparlo.

- Marca con **`(asumido)`**, en línea y justo donde ocurra, cualquier cosa que hayas inferido y que no esté literal en el PRD. Aplica tanto a narrativas como a criterios de aceptación.
- No es un defecto asumir: es un defecto asumir sin decirlo. Prefiero un backlog con quince marcas `(asumido)` a uno impecable que esconda tres decisiones que nadie tomó.
- Cierra el entregable con una sección **`## Preguntas abiertas para refinamiento`**: los puntos donde el PRD no alcanza para escribir un AC verificable y hace falta una decisión de producto. Formula cada uno como pregunta concreta, no como observación genérica.

## Ejemplo del formato esperado

Este es el estándar de calidad y forma. Es una story real del MVP: puedes reemitirla, corregirla o desdoblarla si tu descomposición lo requiere.

---

### Épica 1 — Autenticación y gestión de cuenta

**E1-01 · Registro con email y contraseña**

Como visitante sin cuenta, quiero registrarme con mi email y una contraseña, para tener un espacio propio donde gestionar mis tareas.

- **Given** que estoy en el formulario de registro y el email `ana@ejemplo.com` no está registrado
  **When** envío el formulario con ese email y una contraseña de 8 caracteres o más
  **Then** la cuenta queda creada y accedo a la pantalla de bienvenida.
- **Given** que estoy en el formulario de registro
  **When** envío una contraseña de menos de 8 caracteres
  **Then** el registro se rechaza y veo un mensaje que indica el mínimo de 8 caracteres, sin lenguaje técnico.
- **Given** que el email `ana@ejemplo.com` ya está registrado
  **When** intento registrarme con ese mismo email
  **Then** veo un aviso de que el email ya existe y un acceso directo al inicio de sesión.
- **Given** que acabo de completar el registro
  **When** llego a la pantalla de bienvenida
  **Then** veo una frase que explica qué hace FlowSync y una invitación a crear mi primera tarea.

---

## Salida

Devuelve únicamente el backlog en Markdown, siguiendo la estructura del ejemplo, seguido de la sección de preguntas abiertas. Sin resumen introductorio, sin comentarios sobre tu proceso, sin ofrecerte a continuar.
