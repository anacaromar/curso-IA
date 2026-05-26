# UX Guide: Gestor de Tareas ICE

## Objetivo
Describir el flujo de usuario y la estructura de pantallas para el MVP de Gestor de Tareas Inteligente con ICE. El diseño se basa en Material UI y en componentes React estándar.

## Flujo de usuario principal

### 1. Entrada a la aplicación
- El usuario abre la app y aterriza en la pantalla principal.
- La vista inicial muestra un `Navbar` superior con el nombre del proyecto y una acción secundaria para instrucciones breves.
- Debajo del `Navbar`, hay un área de bienvenida con un breve texto explicativo sobre el valor del modelo ICE.
- El layout principal se divide en dos columnas: formulario de nueva tarea y lista de tareas.

### 2. Creación de una tarea
- El usuario completa el campo `Título` y `Descripción` en el `TaskForm`.
- Dentro del mismo formulario, el usuario pulsa `Calcular ICE`.
- El sistema muestra un estado de carga (`CircularProgress`) junto al botón y deshabilita el envío temporalmente.
- El backend de IA (servicio) recibe la descripción y devuelve los valores `impact`, `confidence`, `ease`.
- El formulario muestra el resultado sugerido en un panel de resumen dentro de `TaskForm`.
- El usuario revisa el valor sugerido y pulsa `Confirmar tarea`.
- La tarea se agrega a la lista y la UI actualiza el orden según ICE descendente.

### 3. Confirmación y visualización del valor ICE
- Cuando la tarea es confirmada, `TaskCard` aparece en `TaskList` con:
  - título
  - resumen de descripción
  - valores ICE: `Impact`, `Confidence`, `Ease`
  - valor total `ICE`
- El valor total debe mostrarse con énfasis visual para resaltar la prioridad.
- La tarjeta incluye acciones secundarias: `Editar` y `Eliminar`.

### 4. Edición o eliminación de una tarea
- El usuario puede abrir el `PriorityModal` al pulsar `Editar`.
- El modal permite ajustar título, descripción y recalcular ICE si se desea.
- `Eliminar` borra la tarea de la lista inmediatamente y muestra un `Snackbar` de confirmación.

## Jerarquía de pantallas

### Pantalla principal
- `Navbar`
- `TaskForm` (crear/revisar tarea)
- `TaskList` (lista de tareas ordenada)
- `TaskCard` (cada tarea)
- `PriorityModal` (edición / confirmación)
- `NotificationSnackbar` (mensajes de estado)

### Pantalla secundaria (opcional)
- `HelpPanel` o `InfoSection` dentro de la misma pantalla principal para explicar ICE y el uso de la IA.

## Componentes principales

### `Navbar`
- Contiene el título de la aplicación.
- Incluye un botón de ayuda o ícono de información.
- Usa `AppBar`, `Toolbar`, `Typography`, `IconButton`.

### `TaskList`
- Componente de contenedor de tarjetas.
- Usa `Grid` o `Stack` para presentar las tareas.
- Recibe la lista de tareas ya ordenada.
- Puede mostrar un mensaje de estado cuando no hay tareas.

### `TaskCard`
- Representa una tarea individual.
- Usa `Card`, `CardHeader`, `CardContent`, `CardActions`.
- Incluye `Chip` o `Typography` para `impact`, `confidence`, `ease` y `ice`.
- Botones: `Editar`, `Eliminar`.

### `TaskForm`
- Formulario de creación de tareas.
- Usa `TextField` para `Título` y `Descripción`.
- Botones: `Calcular ICE` y `Confirmar tarea`.
- Muestra feedback de carga y error.
- Muestra un resumen de la sugerencia IA antes de confirmar.

### `PriorityModal`
- Modal para revisión o edición de una tarea existente.
- Usa `Dialog`, `DialogTitle`, `DialogContent`, `DialogActions`.
- Permite recalcular ICE con la misma lógica de IA.
- Incluye pulsadores `Guardar cambios` y `Cancelar`.

## Diagrama de flujo del proceso de crear tareas

1. `Inicio` -> 2. `Vista principal` -> 3. `Completar TaskForm` -> 4. `Pulsar Calcular ICE` -> 5. `Cargar IA` ->
  - si éxito -> 6. `Mostrar valores ICE` -> 7. `Confirmar tarea` -> 8. `Agregar TaskCard a TaskList`
  - si error -> 6b. `Mostrar mensaje de error` -> 7b. `Reintentar o crear sin ICE`

## Diagrama de flujo de navegación del usuario

- `Navbar` -> clic en `Info` -> `Mostrar HelpPanel`
- `TaskList` -> clic en `TaskCard.Editar` -> abrir `PriorityModal`
- `TaskCard.Eliminar` -> eliminar tarea -> `Snackbar`
- `TaskForm.Confirmar tarea` -> actualizar `TaskList`

## Aspecto visual basado en Material UI

- Layout general con `Container` y `Grid`.
- Formulario en un `Paper` con `Stack` de campos.
- Lista de tareas con `Grid` de tarjetas `Card`.
- Detalles de prioridad con `Chip` y `Typography` destacada.
- Modal con `Dialog` para edición.

---

## Resultado entregado
- Diagrama de flujo del proceso de crear tareas.
- Diagrama de flujo de navegación del usuario.
- Imagen PNG con las pantallas y controles MUI.

> La imagen se genera como wireframe visual y no incluye código React. Puedes usarla como referencia de diseño antes de comenzar la implementación.
