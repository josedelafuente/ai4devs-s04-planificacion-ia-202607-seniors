# Poke-holes · E2-03 — Editar una tarea, incluido su estado

Story elegida: la de criterios de aceptación más completos del output (5 AC) entre las generadas por la IA. Se descartó E1-01, que también tiene 5, porque era el ejemplo escrito a mano dentro del prompt: criticarla no habría dicho nada sobre la calidad del output.

## Prompt de crítica

```
Aquí tienes esta user story con sus criterios de aceptación:

[E2-03 pegada literal, con sus 5 AC]

Tu tarea: identifica edge cases, supuestos implícitos,
escenarios faltantes, y dependencias o riesgos no
mencionados. No reescribas la story, solo lista lo
que falta o lo que asumiste.
```

---

## Hallazgos retenidos

### 1. El grafo de transiciones de estado está incompleto: solo se describen los caminos de ida

Los AC cubren `pending → completed` y `pending|completed → archived`. Nada dice si existen los caminos de vuelta: desmarcar una tarea completada, o desarchivar una archivada. El PRD tampoco los menciona — se limita a enumerar los tres estados.

No es una omisión cosmética: desmarcar una tarea es una acción cotidiana (te equivocaste al marcar), y si el camino de vuelta existe, arrastra una consecuencia en el calendario. Al completar una tarea, E5-03 elimina su evento; si luego la desmarco, ¿se recrea el evento? ¿Con qué fecha, si la original ya pasó?

**Decisión pendiente**: definir el grafo completo de transiciones válidas y, para cada retorno, su efecto sobre el evento.

### 2. Nadie es dueño del caso "añadir fecha límite a una tarea que no la tenía"

El AC 4 cubre el caso de **quitar** una fecha ya sincronizada. El inverso no aparece en ninguna story del backlog: E5-02 sincroniza al **crear** una tarea con fecha, y E2-03 solo contempla **modificar** una fecha existente (AC 3).

El hueco es real y frecuente: la tarea nace sin fecha —el PRD dice explícitamente que la fecha es opcional— y se la pongo después. Es probablemente el camino más común hacia una tarea con fecha, y ninguna story lo cubre. Un equipo trabajando de este backlog lo implementaría por accidente o no lo implementaría en absoluto.

**Decisión pendiente**: asignar el caso a E2-03 o a E5-02, con su AC correspondiente.

### 3. Archivar es el único cambio de estado cuyo efecto sobre el calendario no define ninguna story

El AC 5 dice que archivar saca la tarea del listado por defecto. Guarda silencio sobre el evento. Y E5-03, que es donde vive la propagación al calendario, solo contempla tres disparadores: cambio de fecha, completado y borrado. Archivar no está en ninguna de las dos.

Queda un comportamiento indefinido con tres respuestas defendibles: conservar el evento (la tarea sigue existiendo), eliminarlo (ya no la estoy gestionando), o marcarlo. La ausencia es más peligrosa que una decisión mala, porque nadie la va a notar hasta que un usuario vea eventos fantasma de tareas que archivó.

**Decisión pendiente**: definir el efecto de `archived` sobre el evento y añadirlo como disparador explícito en E5-03.

### 4. La story hermana valida la propiedad del recurso y esta no

E2-04 (borrar) incluye un AC explícito: si el usuario A intenta borrar una tarea del usuario B, la operación se rechaza. E2-03 (editar) no tiene el equivalente, pese a que el PRD abre la sección de autenticación afirmando que los datos de un usuario nunca son visibles para otro, y que la privacidad es el primer requisito no funcional.

Es una inconsistencia entre stories hermanas escritas en la misma tanda: la misma garantía se exige para borrar y se olvida para editar. Es justo el tipo de asimetría que sobrevive a una lectura rápida del backlog y se convierte después en un hallazgo de auditoría.

**Decisión pendiente**: replicar el AC de autorización en E2-03, o extraerlo como criterio transversal aplicable a toda operación sobre una tarea.

### 5. Dos ediciones seguidas de la fecha, con un reintento en vuelo, pueden dejar el evento en la fecha equivocada

E5-04 establece que si la API de Google falla, la tarea se guarda igual y la sincronización se reintenta más tarde. E2-03 asume que cambiar la fecha actualiza el evento, sin más.

Combinadas, dejan un escenario sin cubrir: cambio la fecha de una tarea, la sincronización falla y queda encolada para reintento; antes de que se reintente, vuelvo a cambiar la fecha. Si el reintento aplica el primer cambio después del segundo, el evento acaba en una fecha que ya no es la de la tarea — y el sistema lo reporta como sincronización exitosa. El criterio de éxito del MVP mide fallos de sincronización, no divergencias silenciosas, así que esto no aparecería en ninguna métrica.

No hace falta concurrencia entre usuarios ni entre pestañas para reproducirlo: basta un usuario editando dos veces con la API degradada.

**Decisión pendiente**: definir si las operaciones de sincronización de una misma tarea se serializan, se descartan las obsoletas, o el reintento recalcula desde el estado actual de la tarea en lugar de replicar la operación encolada.

---

## Hallazgo menor, no retenido

Al editar, el AC 1 permite modificar el título pero ninguno cubre qué pasa si lo dejo vacío. E2-01 sí valida que el título es obligatorio al crear. Es un gap real pero de resolución obvia (se hereda la validación de creación), así que no llega a hallazgo.

## Ruido descartado

La crítica también devolvió estos, que se descartaron por genéricos o por caer fuera del PRD: falta de historial o auditoría de cambios, ausencia de límites de longitud en los campos, falta de consideraciones de accesibilidad, ausencia de tests asociados, no definir la interacción concreta de edición (modal contra página), y edición concurrente desde dos dispositivos. El último se descartó como tal, pero apuntaba en la dirección del hallazgo 5, que sí es reproducible por un solo usuario.
