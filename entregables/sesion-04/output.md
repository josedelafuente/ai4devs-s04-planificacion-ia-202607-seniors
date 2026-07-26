## Épica 1 — Autenticación y gestión de cuenta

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
- **Given** que estoy en el formulario de registro
  **When** envío un email con formato inválido como `ana@`
  **Then** el registro se rechaza con un mensaje comprensible sobre el formato del email *(asumido: el PRD exige errores de validación claros para "email inválido" pero no define la regla de formato)*.

**E1-02 · Inicio y cierre de sesión**

Como usuario registrado, quiero iniciar y cerrar sesión, para acceder a mis tareas y dejar la cuenta protegida cuando termino.

- **Given** que tengo una cuenta y mis credenciales son correctas
  **When** inicio sesión
  **Then** accedo a mi listado de tareas y la sesión queda establecida mediante un token de acceso.
- **Given** que introduzco un email o una contraseña incorrectos
  **When** intento iniciar sesión
  **Then** el acceso se rechaza con un mensaje que no revela cuál de los dos campos falló *(asumido: el PRD no especifica el contenido del mensaje de error de login)*.
- **Given** que tengo la sesión iniciada
  **When** cierro sesión
  **Then** vuelvo a la pantalla de acceso y el token deja de ser válido para nuevas peticiones *(asumido: el PRD no especifica si el token se invalida en servidor o solo se descarta en el cliente)*.
- **Given** que soy el usuario A con sesión iniciada
  **When** solicito mi listado de tareas
  **Then** veo únicamente tareas propias y ninguna del usuario B.

---

## Épica 2 — Gestión de tareas

**E2-01 · Crear una tarea**

Como usuario autenticado, quiero crear una tarea indicando al menos un título, para registrar un pendiente sin fricción.

- **Given** que estoy en el formulario de creación
  **When** guardo una tarea solo con el título `Enviar informe`
  **Then** la tarea se crea en estado `pending` y aparece en mi listado.
- **Given** que estoy en el formulario de creación
  **When** intento guardar sin título
  **Then** la creación se rechaza y veo un mensaje comprensible de campo obligatorio.
- **Given** que estoy en el formulario de creación
  **When** guardo una tarea con título, descripción y fecha límite
  **Then** los tres campos quedan persistidos y visibles al abrir la tarea.
- **Given** que tengo Google Calendar conectado
  **When** creo una tarea con fecha límite
  **Then** se dispara la sincronización descrita en E5-02.

**E2-02 · Ver el listado de mis tareas**

Como usuario autenticado, quiero ver el listado de mis tareas al entrar, para saber qué tengo pendiente sin tener que buscarlo.

- **Given** que tengo 12 tareas activas
  **When** abro el listado
  **Then** veo las 12 con su título, su estado y su fecha límite cuando la tengan.
- **Given** que no tengo ninguna tarea, por ser cuenta nueva o por tenerlas todas archivadas
  **When** abro el listado
  **Then** veo un estado vacío con una invitación a crear la primera tarea.
- **Given** que tengo 200 tareas
  **When** abro el listado
  **Then** se muestra completo en menos de 1 segundo.
- **Given** que tengo tareas con y sin fecha límite
  **When** abro el listado sin aplicar ningún filtro
  **Then** se ordenan por fecha límite ascendente y las tareas sin fecha aparecen al final *(asumido: el PRD delega el criterio exacto de ordenación al refinamiento)*.

**E2-03 · Editar una tarea, incluido su estado**

Como usuario autenticado, quiero editar cualquier campo de una tarea, incluido su estado, para mantenerla al día conforme avanzo.

- **Given** que tengo una tarea existente
  **When** modifico su título, su descripción o su fecha límite y guardo
  **Then** los cambios quedan persistidos y se reflejan en el listado.
- **Given** que tengo una tarea en estado `pending`
  **When** la marco como `completed`
  **Then** su estado cambia a `completed` y el listado lo refleja.
- **Given** que tengo una tarea con fecha límite y Google conectado
  **When** cambio su fecha límite
  **Then** el evento asociado se actualiza según E5-03.
- **Given** que tengo una tarea con fecha límite ya sincronizada
  **When** borro la fecha y la dejo vacía
  **Then** la tarea queda sin fecha límite y su evento se elimina del calendario *(asumido: el PRD no cubre el caso de retirar una fecha ya sincronizada)*.
- **Given** que tengo una tarea en `pending` o `completed`
  **When** la paso a `archived`
  **Then** deja de aparecer en el listado por defecto *(asumido: el PRD define el estado `archived` pero no describe cómo se llega a él ni su efecto sobre el listado)*.

**E2-04 · Borrar una tarea**

Como usuario autenticado, quiero borrar una tarea, para sacar del sistema lo que ya no aplica.

- **Given** que tengo una tarea existente
  **When** la borro y confirmo la acción
  **Then** desaparece de mi listado de forma permanente *(asumido: el PRD no menciona papelera, deshacer ni borrado lógico)*.
- **Given** que la tarea estaba sincronizada con Google Calendar
  **When** la borro
  **Then** su evento se elimina del calendario.
- **Given** que inicio el borrado de una tarea
  **When** todavía no he confirmado
  **Then** se me pide una confirmación explícita antes de ejecutar el borrado *(asumido: el PRD no exige confirmación)*.
- **Given** que soy el usuario A y la tarea pertenece al usuario B
  **When** intento borrarla
  **Then** la operación se rechaza y la tarea permanece intacta.

---

## Épica 3 — Organización y filtrado

**E3-01 · Filtrar mis tareas por estado**

Como usuario con varias tareas, quiero filtrar mis tareas por estado, para concentrarme solo en las que me interesan en ese momento.

- **Given** que tengo tareas en `pending`, `completed` y `archived`
  **When** filtro por `completed`
  **Then** el listado muestra únicamente las tareas en estado `completed`.
- **Given** que no aplico ningún filtro
  **When** abro el listado
  **Then** veo las tareas en `pending` y `completed`, pero no las `archived` *(asumido: el PRD no define el filtro por defecto)*.
- **Given** que tengo el filtro `archived` activo y ninguna tarea archivada
  **When** se muestra el listado
  **Then** veo un estado vacío propio del filtro, distinto del estado vacío de cuenta nueva *(asumido)*.
- **Given** que tengo el filtro `pending` activo
  **When** marco una de esas tareas como `completed`
  **Then** la tarea desaparece del listado filtrado y el filtro se mantiene aplicado *(asumido: el PRD no describe el comportamiento del filtro ante un cambio de estado)*.

---

## Épica 4 — Exportación

**E4-01 · Exportar mis tareas a CSV**

Como usuario, quiero exportar mis tareas a un archivo CSV, para poder llevarme mis datos fuera de FlowSync.

- **Given** que tengo 20 tareas
  **When** ejecuto la exportación
  **Then** descargo un archivo CSV con una fila por tarea y, como mínimo, las columnas título, descripción, estado y fecha límite.
- **Given** que tengo una tarea sin descripción y sin fecha límite
  **When** ejecuto la exportación
  **Then** esas celdas aparecen vacías, no con literales técnicos como `null` o `undefined` *(asumido)*.
- **Given** que tengo una tarea cuyo título contiene comas o comillas
  **When** abro el CSV exportado en una hoja de cálculo
  **Then** el título se muestra íntegro en una sola celda, sin romper las columnas *(asumido: el PRD no menciona escapado de caracteres)*.
- **Given** que tengo un filtro por estado activo
  **When** ejecuto la exportación
  **Then** se exportan todas mis tareas y no solo las visibles bajo el filtro *(asumido: el PRD no relaciona la exportación con los filtros)*.

---

## Épica 5 — Sincronización con Google Calendar

**E5-01 · Conectar y desconectar mi cuenta de Google**

Como usuario, quiero conectar mi cuenta de Google y poder desconectarla cuando quiera, para controlar si FlowSync escribe en mi calendario.

- **Given** que no tengo Google conectado
  **When** inicio la conexión y concedo la autorización en Google
  **Then** vuelvo a FlowSync con la conexión activa y un indicador visible de que el calendario está conectado.
- **Given** que estoy en la pantalla de autorización de Google
  **When** deniego el permiso
  **Then** vuelvo a FlowSync sin conexión activa, con un mensaje claro y sin haber perdido ninguna tarea.
- **Given** que tengo la conexión activa
  **When** la desconecto
  **Then** FlowSync deja de sincronizar y todas mis tareas se conservan intactas.
- **Given** que acabo de desconectar mi cuenta
  **When** reviso mi Google Calendar
  **Then** los eventos creados hasta ese momento siguen existiendo *(asumido: el PRD garantiza que no se borran las tareas, pero no define qué ocurre con los eventos ya creados)*.

**E5-02 · Ver mis tareas con fecha límite como eventos del calendario**

Como usuario con Google conectado, quiero que mis tareas con fecha límite aparezcan como eventos en mi calendario, para no tener que mirar dos sitios distintos.

- **Given** que tengo la conexión activa
  **When** creo una tarea con fecha límite `2026-08-14`
  **Then** aparece en mi Google Calendar un evento el `2026-08-14` con el título de la tarea.
- **Given** que tengo la conexión activa
  **When** creo una tarea sin fecha límite
  **Then** no se crea ningún evento en el calendario.
- **Given** que la fecha límite de una tarea no incluye hora
  **When** se genera su evento
  **Then** el evento se crea como evento de todo el día en la zona horaria del calendario del usuario *(asumido: el PRD señala las zonas horarias como riesgo pero no define la regla de conversión)*.
- **Given** que ya tenía tareas con fecha límite creadas antes de conectar Google
  **When** conecto la cuenta por primera vez
  **Then** esas tareas también se reflejan como eventos *(asumido: el PRD no indica si la sincronización inicial es retroactiva)*.

**E5-03 · Propagar al calendario los cambios de una tarea sincronizada**

Como usuario con Google conectado, quiero que los cambios que hago en una tarea se reflejen en su evento, para que la tarea y el calendario nunca se desalineen.

- **Given** que tengo una tarea sincronizada
  **When** cambio su fecha límite
  **Then** el evento se mueve a la nueva fecha y no queda ningún evento en la fecha anterior.
- **Given** que tengo una tarea sincronizada
  **When** la marco como `completed`
  **Then** su evento se elimina del calendario *(asumido: el PRD dice "se elimina o se marca según corresponda" sin definir cuál de las dos)*.
- **Given** que tengo una tarea sincronizada
  **When** la borro
  **Then** su evento se elimina del calendario.
- **Given** que tengo una tarea sincronizada
  **When** cambio únicamente su título
  **Then** el título del evento se actualiza en el calendario *(asumido: el PRD solo menciona la propagación de cambios de fecha, completado y borrado)*.

**E5-04 · No perder trabajo cuando Google falla**

Como usuario con Google conectado, quiero que mis tareas se guarden aunque la sincronización falle, para no depender de que la API de Google esté disponible.

- **Given** que la API de Google no está disponible
  **When** creo una tarea con fecha límite
  **Then** la tarea se guarda en FlowSync y su sincronización queda marcada como pendiente *(asumido: el PRD no indica si ese estado es visible para el usuario)*.
- **Given** que una operación de sincronización falló
  **When** la API de Google vuelve a estar disponible
  **Then** la operación se reintenta y el evento acaba creado sin que yo tenga que hacer nada.
- **Given** que una operación de sincronización falla
  **When** se revisan los registros del sistema
  **Then** existe una entrada de log que permite diagnosticar el fallo.
- **Given** que una operación agota sus reintentos
  **When** se abandona definitivamente
  **Then** queda registrada como fallo no recuperable y deja de reintentarse *(asumido: el PRD no define número de reintentos, espaciado ni criterio de abandono)*.

---

## Preguntas abiertas para refinamiento

1. **Ordenación por defecto**: ¿cuál es el criterio exacto? El PRD pide que "las más relevantes para hoy" salgan primero, lo que admite al menos tres lecturas distintas (fecha límite ascendente, vencidas primero, o fecha límite igual a hoy destacada aparte). Sin esta decisión, E2-02 no es verificable.
2. **Hora del evento y zona horaria**: si la fecha límite de una tarea no lleva hora, ¿el evento es de todo el día o se fija una hora convenida? ¿Se usa la zona horaria del calendario de Google, la del navegador, o una guardada en el perfil? El PRD marca esto como riesgo pero no lo resuelve.
3. **Dirección de la sincronización**: la sección 1 afirma que "los cambios fluyen en ambas direcciones" y el glosario indica que la autorización permite leer y escribir; la nota de producto de la sección 3.5 acota el MVP a FlowSync → Google y deja la inversa pendiente de un spike. ¿Cuál de las dos gobierna el alcance comprometido? Este backlog asume la segunda.
4. **Completar una tarea**: ¿el evento se elimina o se conserva marcado de algún modo? Si se conserva, ¿con qué señal visible (prefijo en el título, cambio de color, otra)?
5. **Desconexión de Google**: ¿los eventos ya creados se conservan, se borran, o se le pregunta al usuario? ¿Y si vuelve a conectar más tarde, se recrean o se reutilizan los existentes?
6. **Sincronización retroactiva**: al conectar la cuenta por primera vez, ¿se sincronizan las tareas con fecha límite que ya existían, o solo las posteriores a la conexión?
7. **Estado `archived`**: el PRD lo define pero no dice cómo se llega a él, si aparece en el listado por defecto, si se incluye en la exportación, ni qué pasa con su evento de calendario.
8. **Política de reintentos**: ¿cuántos intentos, con qué espaciado, y qué se le comunica al usuario cuando una sincronización se abandona como no recuperable? El criterio de éxito exige medir el porcentaje de fallos no recuperables, así que hace falta una definición operativa de "no recuperable".
9. **Alcance de la exportación**: ¿respeta los filtros activos? ¿Incluye las tareas archivadas?
10. **Duración de la sesión**: ¿cuánto vive el token de acceso y qué ve el usuario cuando expira? El PRD descarta "recordar contraseña" pero no fija la caducidad.

---

## Notas de alcance

**Consolidaciones aplicadas para caber en el rango de 8-12 stories.** Con una story por operación descrita en la sección 3, el backlog sale de unas 17. Se agruparon: el onboarding de bienvenida dentro de E1-01; inicio y cierre de sesión en E1-02; el cambio de estado dentro de E2-03; el estado vacío dentro de E2-02; y conectar y desconectar Google en E5-01. Si el equipo prefiere granularidad de una story por operación, estas cinco se desdoblan sin más análisis.

**Requisitos no funcionales (sección 4).** Privacidad quedó como AC en E1-02 y E2-04; rendimiento en E2-02; errores claros en E1-01, E1-02 y E2-01; observabilidad en E5-04. **Responsive no encontró alojamiento**: no es verificable dentro de ninguna story funcional concreta sin convertirla en una story de UI transversal, que sería inventar alcance. Queda declarado aquí y debería tratarse como criterio de Definition of Done del MVP, no como story.
