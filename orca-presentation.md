# Orquestación Multiagente con Orca: Caso práctico con VideoFactory

**Duración total:** 60 minutos  
**Formato:** Charla técnica + Demo en vivo interactiva (sin diapositivas durante la demo)  
**Stack de la demo:** React, Remotion, FFmpeg/ffprobe, Whisper Flow, Python y Skills

---

## 1. Agenda de la charla (60 minutos)

| Bloque | Tiempo | Duración | Contenido principal |
| :--- | :--- | :--- | :--- |
| **1. Intro y el problema** | 00:00 – 05:00 | 5 min | Por qué un solo agente se queda corto y qué veremos en vivo. |
| **2. Conceptos clave y arquitectura** | 05:00 – 17:00 | 12 min | Qué es Orca, sus funciones básicas y la diferencia entre Agentes, Contratos por archivos y Bots (`SOUL.md`). |
| **3. Demo en vivo interactiva** | 17:00 – 42:00 | 25 min | Ejecución real con **VideoFactory**, interacción con el público y un ajuste en vivo. |
| **4. Lecciones aprendidas y cierre** | 42:00 – 50:00 | 8 min | Pros y contras: Flujo directo vs. Orca. |
| **5. Preguntas y respuestas (Q&A)** | 50:00 – 60:00 | 10 min | Cierre y colchón de tiempo. |

---

## 2. El problema: ¿Por qué un solo agente no alcanza?

* **Saturación y pérdida de contexto (*Context Bloat*):** En un solo chat se mezclan arquitectura, código, logs y errores; el modelo termina olvidando reglas iniciales.
* **Mezcla de roles y "ceguera de autor":** El mismo agente que escribe el código tiende a validar sus propias suposiciones.
* **Ejecución secuencial lenta:** Todo corre en fila india; no se aprovecha el paralelismo.
* **Un solo modelo no es óptimo para todo:** Usar un modelo pesado para tareas mecánicas desperdicia cuota; usar uno ligero para decisiones complejas baja la calidad.
* **Riesgo de sobrescritura:** Sin fronteras claras, un agente puede romper archivos de otra capa del proyecto.
* **Falta de memoria transversal:** En cada proyecto nuevo hay que repetir reglas, estilo y estándares de calidad.

---

## 3. ¿Qué es Orca y qué funciones básicas tiene?

**Orca** es un entorno y centro de control para **orquestar múltiples agentes de IA en paralelo** dentro de un mismo proyecto o repositorio, integrando distintos proveedores y modelos en un solo lugar.

### Funciones básicas
* **Múltiples proveedores y modelos:** Conecta herramientas como **Antigravity** (`Gemini Helium`, `Gemini Hydrogen`) y **OpenCode** (`DeepSeek V4.1 Flash`), permitiendo lanzar varias instancias con modelos distintos.
* **Workspaces y sesiones en paralelo:** Pestañas/terminales independientes trabajando a la vez con estado en tiempo real en la barra lateral (trabajando, terminado, esperando atención).
* **Lanzamiento por UI o CLI:** Inicio manual desde la interfaz o automatizado por script (ej. `orca agent launch`).
* **Explorador y coordinación por archivos:** Ideal para trabajar con contratos compartidos (`AGENTS.md`, `API.md`, `plan.md`, `STATUS.md`).
* **Bots persistentes (`SOUL.md`):** Sección dedicada para roles fijos con memoria y reglas propias entre proyectos.
* **Control de permisos por agente:** Permite limitar la autonomía (ej. *Aceptar ediciones* vs. *Acceso total*).

---

## 4. Tres conceptos clave: Agentes vs. Contratos vs. Bots

> **Analogía para la charla:** Una productora audiovisual.  
> **Agentes** = ejecutores por proyecto | **Contratos** = guion técnico / pizarra | **Bots** = staff fijo con criterio propio.

| Concepto | ¿Qué es? | Alcance | Dónde vive | Ejemplo en VideoFactory |
| :--- | :--- | :--- | :--- | :--- |
| **Agentes (Workers)** | Sesiones de LLM que ejecutan tareas puntuales en paralelo. | **Temporal** (dura lo que la tarea o rama). | Pestañas/sesiones de Orca (`Antigravity`, `OpenCode`). | Workers de análisis visual, guion, FFmpeg/Whisper o validación. |
| **Contratos por archivos** | Documentos compartidos que evitan que los agentes se pisen. | **De proyecto** (raíz o `/docs`). | `AGENTS.md`, `plan.md`, `timeline.json`, `STATUS.md`. | `plan.md` (guion aprobado), `timeline.json` (contrato técnico), `STATUS.md` (progreso). |
| **Bots** | Agentes persistentes con identidad, memoria y reglas reutilizables. | **Permanente** (cruza proyectos). | Sección **Bots** en Orca (`SOUL.md`). | `BotDirector`, `BotQA`, `BotProducer`. |

---

## 5. Arquitectura de la Demo: VideoFactory

**VideoFactory** automatiza videos para redes sociales combinando **React**, **Remotion**, **FFmpeg/ffprobe**, **Whisper Flow**, **Python** y **Skills**.

| Capa / Tipo | Rol | Herramienta / Modelo | Responsabilidad |
| :--- | :--- | :--- | :--- |
| **Orquestador (Skill)** | `orca-video-orchestrator` | **Antigravity** (`Gemini Helium`) | Coordina Fase 1 y Fase 2, supervisa hasta 3 workspaces y actualiza `plan.md` / `STATUS.md`. |
| **Workers Cognitivos** | Análisis visual, guion y UI | **Antigravity** (`Gemini Helium` / `Hydrogen`) | Redactan escaleta (`plan.md`), definen `timeline.json` y ajustan React/Remotion. |
| **Workers CLI Rápidos** | Procesamiento y validación | **OpenCode** (`DeepSeek V4.1 Flash`) | Inventario, FFmpeg/ffprobe, silencios, Whisper Flow y `validar_timeline.py`. |
| **Bots Persistentes** | `BotDirector`, `BotQA`, `BotProducer` | Mixto (`SOUL.md`) | Estilo de edición, checklist editorial previo a `preview_540p.mp4` y seguimiento de carpetas. |

### Contratos clave del repositorio
* `plan.md`: Fuente de verdad creativa (escaleta y guion).
* `timeline.json`: Contrato técnico entre Python/FFmpeg/Whisper y la composición en React/Remotion.
* `insumos/<proyecto>/` y `STATUS.md`: Aislamiento de archivos y estado por etapa.

---

## 6. Guion de la Demo en Vivo Interactiva (25 min — sin slides)

1. **Min 00–05 | Arranque + Interacción #1 (Input del público):**
   * Abrir workspace de `VideoFactory` y lanzar `orca-video-orchestrator`.
   * Preguntar al público el tono o gancho deseado antes de aprobar `plan.md`.
2. **Min 05–17 | Procesamiento paralelo + Interacción #2 (Micro-Q&A):**
   * Mientras corren los workers CLI (FFmpeg, silencios, Whisper, `validar_timeline.py`), mostrar la barra lateral de estados.
   * Responder dudas sobre la marcha y explicar `BotDirector`, `BotQA` y `BotProducer` (`SOUL.md`).
3. **Min 17–25 | Preview + Interacción #3 (Ajuste en vivo):**
   * Mostrar `preview_540p.mp4` / vista en React + Remotion y la validación técnica.
   * Pedir un ajuste concreto a la audiencia (ritmo, texto, subtítulo o zoom) y re-ejecutar solo la parte afectada.

---

## 7. Flujo Directo vs. Orca (Pros y Contras)

### Pros de Orca
* **Independencia de contexto:** Cada worker mantiene una ventana limpia y enfocada.
* **Tareas y procesos paralelos:** Reducción real de tiempos en flujos multicapa.
* **`git worktree` e independencia:** Aislamiento de ramas/carpetas para evitar colisiones.
* **Posibilidad de usar contenedores:** Entornos reproducibles para herramientas CLI (FFmpeg, Python, tests).
* **Mix de modelos (costo/calidad):** Modelos potentes para dirección/UI y modelos rápidos/gratuitos para CLI y QA.
* **Revisión sin "ceguera de autor":** Quien construye no es quien valida.
* **Memoria reutilizable:** Roles persistentes mediante Bots (`SOUL.md`).

### Contras de Orca
* **Complejidad inicial:** Requiere diseñar roles, contratos (`AGENTS.md`, `plan.md`, `timeline.json`) y `SOUL.md`.
* **Innecesario para trabajos simples:** En cambios pequeños, el flujo directo es más rápido.
* **Mayor consumo de tokens:** Por lectura repetida de contratos/handoffs y por *tool schemas* si se conectan servidores MCP.
* **Tiempo de arranque (*overhead*):** Preparar sesiones y contratos solo se amortiza en tareas medianas o grandes.
* **Riesgo de sobrescritura:** Si los contratos no son claros o los permisos son demasiado abiertos.
* **Depuración distribuida:** Hay que revisar varios logs/estados (`STATUS.md`) en vez de un único historial lineal.

### Tabla comparativa rápida

| Criterio | Flujo directo (1 agente) | Orca (Multiagente) |
| :--- | :--- | :--- |
| **Mejor para…** | Fixes rápidos, tareas simples | Proyectos multicapa (`VideoFactory`, Full-Stack) |
| **Contexto** | Se satura y mezcla roles | Limpio e independiente por sesión |
| **Ejecución** | Secuencial | Paralela (`worktrees` / contenedores) |
| **Modelos** | Uno solo para todo | Mix por rol (`Gemini` + `OpenCode DeepSeek`) |
| **Costo / Tokens** | Bajo en tareas cortas | Mayor por contratos/MCP (optimizable con modelos free) |
| **Complejidad** | Mínima | Media / Alta |

---

## 8. Cierre y mensaje final

* **No uses multiagentes por moda:** Úsalo cuando el contexto, el paralelismo o la separación entre *creador* y *validador* te ahorren tiempo y errores.
* **El secreto está en los contratos por archivos:** `AGENTS.md`, `plan.md`, `timeline.json` y `STATUS.md` son lo que convierte a varios agentes en un equipo real.