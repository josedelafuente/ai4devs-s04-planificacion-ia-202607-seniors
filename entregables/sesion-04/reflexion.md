# Reflexión

- Esperaba que fallara inventando features, y no fue por ahí: el output se ciñó al PRD. Falló obedeciendo demasiado bien una restricción **mía** — el rango de 8-12 stories lo llevó a consolidar cinco veces y a decidir la granularidad del backlog en mi lugar. La restricción de formato terminó siendo una decisión de producto.
- El ejemplo funcionó al revés de lo que esperaba: lo copió como **contenido** y lo ignoró como **convención**. Reemitió E1-01 casi literal, pero al llegar al mismo escenario de error de login escribió "un mensaje que no revela cuál de los dos campos falló" en lugar del `401` + mensaje concreto que le había mostrado como AC válido — una formulación que ni siquiera es verificable en binario, que era el listón que yo puse. La causa está en mi prompt: el ejemplo enseñaba un código HTTP mientras los non-goals prohibían las "decisiones técnicas", y un código de estado estándar es vocabulario compartido y verificable, no una decisión de diseño. No hay un solo código de estado en las 50 AC. Marcó `(asumido)` sobre el conjunto, cuando lo asumible era solo el texto del mensaje.
- Inventó concreción en dos puntos que no están en el PRD: confirmación antes de borrar, y un mensaje de login que no revela qué campo falló. Salieron marcados, así que la instrucción de `(asumido)` fue lo que más rindió de todo el prompt: sin ella el backlog se leía completo.
- Donde el PRD delega explícitamente —el criterio de ordenación— inventó una respuesta en vez de negarse a escribir el AC. Marcarla no la hace correcta.
- Poke-holes sí encontró lo que yo no vi: que nadie cubre el caso de añadir una fecha a una tarea que no la tenía, siendo probablemente el camino más común, y que la story de editar no valida la propiedad del recurso mientras la de borrar sí. Ese segundo hallazgo no es un hueco del PRD: lo introdujo la propia IA entre dos stories escritas seguidas.
- Lo que me llevo: el prompt controla el formato, y por eso mismo el formato se te cuela como decisión de producto sin que lo notes.

---

## Nota sobre el método

El prompt de la Parte 1 lo redacté con Claude Code (Opus 5) y lo revisé contra los cinco requisitos del enunciado antes de ejecutarlo, decidiendo explícitamente qué entraba y qué no. Las decisiones de criterio son mías y quedan documentadas: no señalarle al modelo las tres zonas grises del PRD (ordenación, sincronización inversa, zonas horarias), para que el output revelara si las detectaba solo; absorber los requisitos no funcionales como criterios de aceptación en lugar de convertirlos en stories; y dar el rango 8-12 con una válvula de escape en vez de forzar el número. La elección de la story para poke-holes y el filtrado de los hallazgos —cinco retenidos, seis descartados por genéricos— también son míos.

La Parte 2 se ejecutó en main thread limpio, sin agentes ni skills, para que `prompt.md` sea autocontenido y reproducible por cualquiera sin mi configuración local.

---

## Verificación posterior

Después de entregar reejecuté el prompt en dos contextos limpios, cambiando una sola línea: el non-goal 3 pasó a admitir explícitamente los contratos observables ("un código de estado HTTP estándar es vocabulario compartido y verificable, no una decisión de diseño"). Con el prompt original salieron cero códigos de estado; con la línea desambiguada, siete, sin que se colara ni un endpoint ni una decisión de implementación. La ambigüedad era mía, no un sesgo del modelo.

Detalle secundario: la corrida limpia del prompt original sí escribió el mensaje de error concreto, así que esa parte de mi entrega fue ruido de una ejecución y no un patrón. Lo reproducible es únicamente la ausencia del código de estado.

`prompt.md` y `output.md` se dejan tal cual se entregaron. Corregir el prompt ahora falsearía la relación entre ambos, y la contradicción es el hallazgo, no un defecto a parchear.
