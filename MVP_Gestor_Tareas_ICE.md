# MVP: Gestor de Tareas Inteligente (Modelo ICE)

## Resumen
Aplicación single-page en React (sin backend) para crear y priorizar tareas usando el modelo ICE (Impact, Confidence, Ease). El cálculo de ICE se obtiene a partir de la descripción de la tarea consultando una API de IA gratuita (ej. Hugging Face Inference API con modelo pequeño). Pensado como un proyecto sencillo para un curso de React.

## Objetivos
- Enseñar conceptos básicos de React (componentes, estado, props, hooks).
- Integrar una llamada a una API de IA para extraer puntuaciones numéricas desde una descripción libre.
- Mostrar cómo transformar la respuesta de la IA en una prioridad (ICE) y ordenar visualmente las tareas.

## Exclusiones (no incluye)
- Backend.
- Autenticación.
- Persistencia real (no se guarda en servidor; la app mantiene estado en memoria durante la sesión). 
- Paginación.
- Multiusuario.
- Tags.

> Nota: para demostraciones locales se puede usar `localStorage` opcionalmente como "persistencia de ejemplo", pero no es requisito ni parte del MVP.

## Requisitos funcionales (MVP)
- Crear tarea: formulario con campos `titulo` (string) y `descripcion` (texto libre).
- Calcular ICE: botón "Calcular ICE" que envía la `descripcion` a la API de IA y obtiene `impact`, `confidence`, `ease` (valores 1-10).
- Mostrar tarea: lista con `titulo`, `descripcion` (resumen), `impact`, `confidence`, `ease`, `ICE = (impact * confidence * ease) / 100` o alternativa 1-10 escala combinada (definir fórmulas exactas abajo).
- Ordenar: posibilidad de ordenar por `ICE` descendente (prioridad más alta primero).
- Editar / Eliminar: permitir editar o eliminar la tarea en memoria.
- Indicador de estado: mostrar feedback durante la llamada a la IA (loading, error si falla).
- Exportar/Importar JSON (opcional): botón para exportar la lista actual y volver a cargarla (útil en clase para simular persistencia).

## Interfaz propuesta
- Cabecera: título y breve instrucción.
- Panel izquierdo: formulario `Nueva Tarea` (titulo, descripcion, botones `Calcular ICE` y `Crear sin calcular`).
- Panel derecho: lista de tareas ordenables con fichas por tarea mostrando métricas y botones `Editar`, `Eliminar`.
- Modal o drawer para editar tareas.

## Componentes React (sugeridos)
- `App` — estructura general y estado principal (array de tareas).
- `NewTaskForm` — formulario para crear tareas y solicitar cálculo ICE.
- `TaskList` — lista ordenable, recibe tareas y callback de acciones.
- `TaskCard` — visualiza una tarea y acciones CRUD locales.
- `IAService` — módulo/fn que encapsula la llamada a la API de IA (fetch).
- `useTasks` (opcional) — custom hook para manejar operaciones sobre tareas.

## Modelo de datos (Task)
- id: string (UUID local)
- title: string
- description: string
- impact: number | null (1-10)
- confidence: number | null (1-10)
- ease: number | null (1-10)
- ice: number | null (calculado)
- createdAt: ISO string

## Cálculo ICE
- Definición: ICE = (Impact * Confidence * Ease) / 100
  - Impact, Confidence, Ease: escala 1-10. Multiplicando y dividiendo por 100 produce un resultado 0-10.
- Alternativa simple: ICE = (Impact + Confidence + Ease) / 3 (resultado 1-10). Elegir una fórmula y documentarla en el código.

## Integración con IA (flujo)
1. Usuario escribe la `descripcion` y pulsa `Calcular ICE`.
2. `IAService` envía la descripción a la API de IA y solicita 3 valores numéricos y una breve justificación.
3. La app parsea la respuesta y asigna `impact`, `confidence`, `ease` (enteros 1-10). Si falla el parseo, mostrar error y permitir reintento o crear la tarea sin valores.

### Recomendación de API gratuita
- Opción práctica: Hugging Face Inference API con un modelo pequeño tipo `google/flan-t5-small` o `bigscience/bloomz-small` (requiere token, hay plan gratuito). Otra alternativa es usar modelos comunitarios auto-hospedados si el curso lo permite.
- Alternativa offline: usar un heurístico (palabras clave) cuando no haya token disponible.

### Prompt (plantilla) — enviar al modelo de instrucciones
"Devuelve un JSON con las claves `impact`, `confidence`, `ease` (enteros 1-10) y `justification` (texto corto) para la siguiente descripción de tarea. No envíes texto adicional.

Descripcion: \"<DESCRIPCION_AQUI>\"\n
Ejemplo de salida:
{\n  \"impact\": 8,\n  \"confidence\": 6,\n  \"ease\": 7,\n  \"justification\": \"Aumenta retención de usuarios; requiere trabajo moderado.\"\n}
"

### Ejemplo de fetch (pseudo-ejemplo, adaptar según API)
```js
// Requiere variable HF_API_TOKEN en entorno del desarrollador (no es parte del MVP)
const resp = await fetch('https://api-inference.huggingface.co/models/google/flan-t5-small', {
  method: 'POST',
  headers: { 'Authorization': `Bearer ${HF_API_TOKEN}`, 'Content-Type': 'application/json' },
  body: JSON.stringify({ inputs: prompt })
});
const text = await resp.text();
// parsear `text` buscando el JSON devuelto por el modelo
```

> Nota: documentar en el código dónde colocar el token y cómo obtener uno gratuito (Hugging Face ofrece un plan sin costo inicial). Para clases, se puede suministrar un token de ejemplo o ejecutar con heurístico.

## Fallback heurístico (si la API no está disponible)
- Implementar función que busque palabras clave en la descripción y asigne puntajes aproximados:
  - Impact alto (8-10): "incrementar ventas", "retención", "ahorro".
  - Impact medio (4-7): "mejora", "optimizar".
  - Ease alto (8-10): palabras como "ajustar UI", "texto", "pequeño cambio".
  - Confidence alto si los términos son concretos y claros; bajo si la descripción es vaga.
- Usar este heurístico como modo "demo" y explicar en la documentación del proyecto.

## Criterios de aceptación (tests manuales sencillos)
- Crear tarea y calcular ICE devuelve números en rango 1-10.
- La lista ordena tareas por ICE descendentemente.
- La UI muestra estados `loading` y `error` correctamente.
- Editar y eliminar tareas funcionan en memoria.

## Entregables para el curso
- Código React (create-react-app o Vite) con componentes listados.
- Archivo `MVP_Gestor_Tareas_ICE.md` (este documento).
- Instrucciones para ejecutar localmente (npm install, npm run dev).
- Ejemplo de token y guía rápida para obtener token de Hugging Face (o instrucción para usar heurístico).

## Estimación de tiempo (sugerida para el curso)
- Setup del proyecto: 30–60 min
- UI básico y formularios: 2–3 horas
- Integración IA + parsing + fallback: 1.5–3 horas
- Tests manuales y ajustes: 1 hora
- Total aproximado: 5–8 horas (puede hacerse en 2 sesiones de clase).

## Extensiones posibles (fuera del alcance del MVP)
- Guardado en servidor / sincronización multiusuario.
- Autenticación y perfiles.
- Tags, filtros avanzados y búsqueda.
- Persistencia real con base de datos.
- Historial de cambios y métricas.

---

Si quieres, puedo: 
- generar la estructura inicial del proyecto (Vite + React) con los componentes básicos, 
- o crear un ejemplo de `IAService` con el prompt y el parseo de respuesta.

Indica qué prefieres que haga a continuación.