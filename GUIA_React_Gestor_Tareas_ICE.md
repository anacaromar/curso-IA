# Guía de desarrollo ReactJS para el Gestor de Tareas ICE

## Propósito
Documento de control para implementar un MVP de gestor de tareas inteligente en React + TypeScript usando Material UI. Se enfoca en:
- estructuras y convenciones claras
- código limpio y mantenible
- uso mínimo de librerías adicionales
- diseño basado en Material Design

> Esta guía complementa el alcance funcional, y no debe repetir tareas de funcionalidad ya definidas en el documento de especificación.

## Principios de estilo y clean code
- Usar TypeScript con tipos claros y sin `any`.
- Preferir componentes puros y pequeñas funciones con responsabilidad única.
- Nombrar componentes en `PascalCase` y variables/funciones en `camelCase`.
- Usar exportaciones nombradas (`export const`) en lugar de `default` cuando sea posible.
- Evitar lógica compleja dentro del JSX; extraer a funciones o hooks.
- Mantener la estructura del proyecto simple: no dar bienvenida a librerías adicionales sin necesidad.

## Librerías permitidas
- React
- ReactDOM
- TypeScript
- @mui/material
- @mui/icons-material
- @emotion/react y @emotion/styled (dependencias de MUI v5)

### No incluir en MVP
- Redux / Zustand / MobX
- Formik / react-hook-form
- Axios (usar `fetch` nativo)
- Styled-components / Tailwind
- Librerías de animación pesadas
- Persistencia o backend adicional

## Estructura de carpetas recomendada

```
public/
src/
  assets/
  components/
    common/
    task/
  hooks/
  services/
  types/
  utils/
  App.tsx
  index.tsx
  theme.ts
  styles.css
```

### Descripción
- `assets/`: imágenes, iconos estáticos o archivos de diseño.
- `components/common/`: componentes reutilizables como `PageHeader`, `LoadingState`, `NotificationSnackbar`.
- `components/task/`: componentes específicos del gestor de tareas.
- `hooks/`: hooks personalizados como `useTaskManager` y `useIceCalculation`.
- `services/`: integración con API de IA y cualquier lógica de fetch.
- `types/`: definiciones de tipos de dominio, por ejemplo `Task`, `IceScore`, `TaskAction`.
- `utils/`: funciones auxiliares para validación, parseo y formato.
- `theme.ts`: configuración de tema MUI.

## División en componentes

### `App`
- Componente raíz.
- Mantiene el estado principal del conjunto de tareas.
- Define el layout principal con `Container`, `Grid`, `Paper`.
- Proporciona handlers a componentes hijos.

### `TaskForm`
- Formulario controlado para crear o editar tareas.
- Usa `TextField`, `Button`, `Stack` de MUI.
- Gestiona input local de `title` y `description`.
- Controla el flujo de `Calcular ICE`.
- Emite datos hacia `App` mediante callbacks.

### `TaskList`
- Lista de tareas ordenadas.
- Recibe tareas ya procesadas.
- Renderiza `TaskCard` para cada tarea.
- Puede incluir controles de ordenamiento simples.

### `TaskCard`
- Visualiza métrica de la tarea y botones de acción.
- Usa `Card`, `CardHeader`, `CardContent`, `CardActions`.
- Muestra `impact`, `confidence`, `ease`, `ice` y `description` resumida.
- Incluye botones `Editar` y `Eliminar`.

### `TaskEditorDialog`
- Modal sencillo para editar una tarea existente.
- Reutiliza componentes del formulario o pequeñas variantes.
- Usa `Dialog`, `DialogTitle`, `DialogContent`, `DialogActions`.

### `IceCalculationPanel` (opcional)
- Componente que encapsula la llamada a IA.
- Muestra `loading`, `error` y resultado provisional.
- No necesario si la lógica se queda dentro de `TaskForm`.

### `NotificationSnackbar`
- Mensajes breves de éxito, error o información.
- Usa `Snackbar` y `Alert` de MUI.

## Gestión del estado

### Estado principal
- Guardar el arreglo de tareas en `App` o en un hook personalizado `useTaskManager`.
- Usar `useState<Task[]>([])` o `useReducer` si se quiere más estructura.
- Mantener el estado de UI local en componentes específicos (`TaskForm`, `TaskEditorDialog`).

### Recomendación mínima
- `App`:
  - `const [tasks, setTasks] = useState<Task[]>([]);`
  - `const [selectedTask, setSelectedTask] = useState<Task | null>(null);`
  - `const [notification, setNotification] = useState<Notification | null>(null);`

- `TaskForm`:
  - `const [title, setTitle] = useState('');`
  - `const [description, setDescription] = useState('');`
  - `const [loading, setLoading] = useState(false);`
  - `const [error, setError] = useState<string | null>(null);`

### ¿Usar `useReducer`?
- Útil si las acciones sobre tareas crecen y se quiere mantener lógica clara.
- Ejemplo de acciones: `addTask`, `updateTask`, `removeTask`, `setTasks`.
- No es obligatorio; `useState` es suficiente en un MVP simple.

### Estado derivado
- Calcular la lista ordenada con `useMemo`:
  - `const sortedTasks = useMemo(() => [...tasks].sort(...), [tasks]);`
- Evitar almacenar valores derivados si se pueden recomputar.

### Manejo de eventos y callbacks
- Pasar handlers a hijos con `useCallback` cuando sea relevante.
- Ejemplo: `const handleDelete = useCallback((id: string) => { ... }, [tasks]);`
- No usar `useCallback` de forma prematura; solo cuando hay re-render recurrente.

## Tipos y estructura de datos

### `src/types/task.ts`
- `Task`:
  - `id: string`
  - `title: string`
  - `description: string`
  - `impact: number | null`
  - `confidence: number | null`
  - `ease: number | null`
  - `ice: number | null`
  - `createdAt: string`
- `IceScore`:
  - `impact: number`
  - `confidence: number`
  - `ease: number`
  - `justification?: string`

## Servicios e integración IA

### `src/services/iaService.ts`
- Centralizar la llamada a la API de IA.
- Usar `fetch` con un request simple.
- Validar la respuesta con un parseo tipo-safe.
- Retornar solo `IceScore` o lanzar error.

### Seguridad y simplicidad
- No sumar librerías de validación externas.
- Usar una función local para validar JSON antes de usarlo.
- Mantener la integración lo más simple posible para un curso.

## Diseño Material

### Tema global MUI
- Definir `theme.ts` con palette primaria/ secundaria.
- Usar `CssBaseline` en `App`.
- Opcional: modo claro (default) solo para mantener enfoque.

### Componentes MUI básicos
- Layout: `Container`, `Grid`, `Paper`, `Box`, `Stack`.
- Formulario: `TextField`, `Button`, `CircularProgress`.
- Tarjetas: `Card`, `CardContent`, `Chip`.
- Diálogos: `Dialog`, `DialogContent`, `DialogActions`.
- Feedback: `Snackbar`, `Alert`, `LinearProgress`.

### Reglas de estilo
- Preferir `sx={{}}` para estilos simples.
- Evitar CSS complejo; usar `theme.spacing()` y `sx` en lugar de clases personalizadas.
- Mantener estilos locales dentro de componentes.
- Los colores y tipografías deben venir del tema.

## Alcance y simplificación
- El MVP debe centrarse en: formulario de tarea, cálculo ICE, lista de tareas, edición/borrado básico.
- No ampliar en exceso con características extra como filtros avanzados, paginación, multiusuario o etiquetas.
- No agregar librerías solo para salvar un caso de uso. Si algo puede hacerse con React nativo + MUI, no traer dependencia nueva.
- Si se necesita persistencia local, usar `localStorage` como demo opcional solo después de completar la funcionalidad principal.

## Buenas prácticas adicionales
- Documentar en el README cómo obtener el token de la API de IA y dónde colocarlo.
- Mantener el componente `App` como centro de orquestación, no como contenedor de lógica pesada.
- Escribir funciones pequeñas y reutilizables en `utils/`.
- Comprobar el flujo de datos: componentes hijos reciben props, actúan y notifican por callbacks.

## Nota final
Esta guía no debe replicar el listado exacto de tareas del documento funcional; su objetivo es ser el patrón de arquitectura y estilo para la implementación React del proyecto. 