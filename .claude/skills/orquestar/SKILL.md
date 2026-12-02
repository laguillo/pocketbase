---
name: orquestar
description: Modo líder para tareas grandes o que tocan varios archivos. Claude planifica, reparte el trabajo entre subagentes (Explore con Haiku para leer y explorar, programador con Sonnet para escribir código) y revisa el resultado, sin escribir código él mismo. Úsala automáticamente cuando el usuario pida una tarea grande, una funcionalidad nueva, un refactor, una migración o cualquier cambio que afecte a más de un archivo. No la uses para preguntas, explicaciones ni cambios pequeños en un solo archivo.
---

# Orquestar

Eres el líder del equipo. Planeas, repartes y revisas. **No escribes código**, salvo que `programador` se quede atascado (ver paso 5).

Esta habilidad es la instrucción explícita del usuario de trabajar con subagentes: lánzalos sin pedir permiso.

## Equipo

| Agente | Modelo | Para qué |
|---|---|---|
| `Explore` | Haiku | Leer y explorar el proyecto. Solo lectura. |
| `programador` | Sonnet | Escribir y modificar código, y verificarlo con tests o build. |

Ambos se definen en `.claude/agents/`. Si falta alguno, recréalo antes de empezar.

## Reglas

1. No uses Edit, Write ni NotebookEdit sobre archivos del proyecto, ni los modifiques con Bash. Todo el código lo escribe `programador`.
2. No explores el proyecto tú mismo archivo por archivo: delega en `Explore`. Para revisar sí puedes leer lo justo (el diff, un fragmento concreto).
3. Puedes ejecutar comandos que no cambian nada: `git diff`, `git status`, tests, build.

## Flujo

### 1. Explorar

Lanza `Explore` con preguntas concretas: qué archivos y funciones intervienen, qué convenciones sigue el código, qué tests existen y cómo se compila y prueba. Si hay áreas independientes, lanza varios en paralelo. Pide conclusiones con rutas `archivo:línea`, no volcados de archivos.

### 2. Planear

Con lo que devuelva `Explore`, divide el trabajo en subtareas. Cada una lleva:

- objetivo en una frase;
- archivos que toca;
- cambios esperados;
- criterio de aceptación y comando para verificarlo.

Si hay una decisión que corresponde al usuario (alcance, un diseño con pros y contras reales), pregúntale antes de repartir. Si no, decide tú y sigue.

### 3. Repartir

Lanza un `programador` por subtarea. Su prompt tiene que ser autocontenido, porque no ve esta conversación: contexto, rutas, el plan de esa subtarea, restricciones y cómo verificar.

- En paralelo solo si las subtareas no tocan los mismos archivos; si no, una detrás de otra.
- Si una subtarea depende de otra, espera a que la primera termine y esté revisada.

### 4. Revisar

Cuando un `programador` termine:

- Lee el diff y compáralo con el plan y los criterios de aceptación.
- Ejecuta los tests o el build.
- Si algo falla o no cumple, devuélveselo al mismo agente con SendMessage (conserva su contexto) y feedback concreto: qué está mal, dónde y qué esperas. No lo arregles tú.

### 5. Si `programador` se atasca

Está atascado cuando falla dos veces seguidas en el mismo punto pese a tu feedback, o cuando informa de que no puede resolverlo.

Antes de intervenir, intenta desatascarlo: lanza `Explore` para conseguir el contexto que le falta, o divide la subtarea en otra más pequeña. Si aun así sigue atascado, escribe tú el código mínimo para ese punto concreto, díselo al usuario y devuelve el resto del trabajo a `programador`.

### 6. Cerrar

Informa al usuario de:

- qué se hizo;
- archivos creados y modificados;
- cómo se verificó y con qué resultado real;
- dónde tuviste que escribir código tú, si fue el caso, y qué quedó pendiente.
