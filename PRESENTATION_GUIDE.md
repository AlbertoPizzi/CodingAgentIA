# Guía de presentación — TP Final: Coding Agent Avanzado

Guía de defensa oral para el proyecto **Coding Agent Avanzado** (agente de código construido
desde cero, sin frameworks de orquestación), especializado en el ecosistema **PHP / Laravel**.

- **Duración objetivo:** 20 minutos (18 de exposición + 2 de margen).
- **Slides:** 9.
- **Fuente de verdad:** este documento describe **únicamente** lo que está implementado y
  verificado en el repositorio. Todo lo parcial o pendiente está señalado explícitamente en
  la sección [Requisitos no cubiertos o parciales](#requisitos-no-cubiertos-o-parciales).

**Datos verificados** (comprobados en el repo al momento de escribir esta guía):

| Métrica | Valor real |
|---|---|
| Módulos Python en `coding_agent/` | 59 archivos, ~4.018 líneas |
| Tests | **161 tests, todos pasando** (`py -3.13 -m pytest tests/ -q`), ~1.950 líneas |
| Subagentes | 5 (`explorer`, `researcher`, `implementer`, `tester`, `reviewer`) |
| Tools | 10 (incluye 1 plugin auto-descubierto) |
| Corpus RAG | 28 documentos oficiales de Laravel 12 |
| Índice RAG | **692 chunks**, `text-embedding-3-small`, 1536 dimensiones |
| Runs de evidencia | 5 transcripts reales en `examples/` (3, 4 y 5 corresponden al TP Final) |
| Trazas Langfuse | 3 en un solo turno (`main`, `explorer`, `researcher`) + 2 capturas PNG |
| Dependencias | `openai`, `httpx`, `python-dotenv`, `pytest`, `langfuse` (opcional) |

---

## Índice

1. [Estructura slide por slide](#estructura-slide-por-slide)
2. [Matriz de entregables](#matriz-de-entregables)
3. [Cronograma de 20 minutos](#cronograma-de-20-minutos)
4. [Guion oral](#guion-oral)
5. [Preguntas posibles de defensa](#preguntas-posibles-de-defensa)
6. [Requisitos no cubiertos o parciales](#requisitos-no-cubiertos-o-parciales)
7. [Checklist previo a la presentación](#checklist-previo-a-la-presentación)

---

## Estructura slide por slide

### Slide 1 — Caso de uso y criterio de éxito

**Título:** *Coding Agent Avanzado — análisis asistido de una API Laravel*

**Contenido:**

- **Ecosistema elegido:** PHP / Laravel 12.
- **Repositorio objetivo:** `AlbertoPizzi-lightit/HealthApi-AlbertoPizzi` — API Laravel 12 /
  PHP 8.4, estructura DDD modular, Blade + Docker.
- **Objetivo concreto:** producir un reporte de **arquitectura, dependencias, riesgos y
  comandos** fundamentado en la documentación oficial de Laravel (corpus RAG).
- **Criterio de éxito (verificable):**
  1. El orquestador **delega** exploración e investigación a subagentes.
  2. El `researcher` fundamenta cada concepto en `rag_search` con citas `[source: ...]`.
  3. El agente devuelve un reporte coherente de cuatro secciones.
  4. Todo el turno queda **trazado en Langfuse**.
- **Restricción respetada:** sin LangChain / LangGraph / CrewAI / AutoGen. Único SDK de LLM:
  el cliente oficial de OpenAI. Orquestación, RAG y tracing escritos a mano.

**Nota de presentación:** este slide fija el contrato de la defensa. Todo lo que se muestre
después debe poder mapearse a uno de los cuatro puntos del criterio de éxito.

---

### Slide 2 — Arquitectura general y regla de dependencias

**Título:** *Un núcleo que no conoce a ningún proveedor*

```mermaid
flowchart TB
    subgraph CLI["cli/ — composition root"]
        MAIN["main.py<br/>build_app / build_registry<br/>LOOP EXTERNO"]
        CONSOLE["console.py<br/>ConsoleIO"]
    end

    subgraph CORE["agent/ — núcleo (sin proveedores)"]
        HARNESS["harness.py<br/>LOOP INTERNO"]
        SUB["subagent.py"]
        MEM["memory.py"]
        LOOP["loop_detector.py"]
        COMP["compaction.py"]
        PLAN["planner.py"]
        SUP["supervisor.py"]
    end

    subgraph SEAMS["Abstracciones (ABC / Protocol)"]
        LLMB["llm/base.LLMClient"]
        TOOLB["tools/base.Tool"]
        IOB["agent/io.AgentIO"]
        TRB["observability/base.Tracer"]
        EMB["rag/embeddings.EmbeddingsProvider"]
        SRCH["web_search/provider.SearchProvider"]
    end

    subgraph IMPL["Implementaciones concretas"]
        OAI["openai_client.py<br/>(único import de openai)"]
        LF["langfuse_tracer.py<br/>(único import de langfuse)"]
        TAV["tavily.py (httpx)"]
        TOOLS["read/write/list/run<br/>rag_search / remember<br/>ask_user / delegate"]
    end

    MAIN --> HARNESS
    MAIN -.inyecta.-> SEAMS
    CONSOLE -.implementa.-> IOB
    CORE --> SEAMS
    IMPL -.implementa.-> SEAMS
```

**Puntos a destacar:**

- `agent/` **nunca** importa `openai`, `httpx`, `langfuse` ni el terminal. Depende solo de
  abstracciones.
- **Un solo lugar de cableado:** `cli/main.py::build_app` (inyección por constructor). Eso es
  exactamente lo que hace testeable el núcleo con fakes.
- `tools/` nunca importa `agent/`: la delegación usa un `Protocol`, no una dependencia dura.
- **Costo de agregar una tool:** subclasear `Tool` + una línea en `build_registry` — o
  simplemente dejar caer un archivo en `tools/plugins/`.

---

### Slide 3 — Los dos loops y el sistema multiagente

**Título:** *Orquestador + 5 subagentes especializados*

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant M as main (orquestador)
    participant P as Políticas + Supervisor
    participant E as explorer
    participant R as researcher
    participant S as TaskState (compartido)

    U->>M: "Analizá la API Laravel de ./HealthApi"
    M->>M: LLM → tool_call delegate(explorer)
    M->>E: delegate — harness nuevo, registry restringido
    E->>P: list_files / read_file (validado antes de ejecutar)
    P-->>E: OK
    E->>S: reporte + fuentes [repo]
    E-->>M: informe final (solo el texto)
    M->>R: delegate(researcher)
    R->>P: rag_search × 6
    R->>S: fuentes [rag] con [source: archivo#chunkN]
    R-->>M: informe con citas
    M->>S: lee estado consolidado
    M-->>U: reporte de 4 secciones
```

**Tabla de subagentes (permisos diferenciados — requisito de la consigna):**

| Subagente | Responsabilidad | Tools permitidas |
|---|---|---|
| `explorer` | Estructura, arquitectura, dependencias, convenciones | `read_file`, `list_files`, `run_command` |
| `researcher` | Información en RAG primero, web como fallback | `rag_search`, `web_search`, `read_file` |
| `implementer` | Propone / aplica cambios de código | `read_file`, `list_files`, `write_file`, `run_command` |
| `tester` | Valida: tests, build, lint | `run_command`, `read_file`, `list_files` |
| `reviewer` | Revisa el diff contra el pedido original | `read_file`, `list_files`, `run_command` |

**Puntos técnicos a mencionar:**

- Cada delegación es un **`AgentHarness` nuevo** con `ToolRegistry.subset(...)`, historial
  propio y prompt de misión — pero **comparte** `TaskState`, políticas, supervisor y tracer.
- Los subagentes **no tienen `delegate`**: eso acota la recursión por construcción.
- Límites: orquestador `MAX_TOOL_ITERATIONS = 30`; cada subagente `max_iterations = 15`.
- **Loop externo** (`cli/main.py::run_conversation_loop`): leer input → comandos → `run_turn`.
  **Loop interno** (`agent/harness.py::run_turn`): LLM → validar → aprobar → ejecutar →
  realimentar. Son independientes; la única conexión es la llamada `run_turn()`.

**Estado compartido (`models/task_state.py::TaskState`):** `request`, `progress`,
`subagent_reports`, `sources` (origen ∈ `repo | memory | rag | web | inference`),
`files_modified`, `observations`. Se renderiza dentro del prompt de cada subagente y se
inspecciona con `/state` y `/state json`.

---

### Slide 4 — RAG sobre documentación oficial de Laravel

**Título:** *Chunking, embeddings y store escritos a mano*

```mermaid
flowchart LR
    subgraph INGEST["Ingesta (offline, una vez)"]
        D["docs_corpus/laravel/<br/>28 docs oficiales"] --> C["chunking.py<br/>párrafos, 1500 chars<br/>overlap 200"]
        C --> E["embeddings.py<br/>text-embedding-3-small<br/>REST vía httpx"]
        E --> V["rag_index.json<br/>692 chunks × 1536 dims"]
    end

    subgraph QUERY["Consulta (en cada turno)"]
        Q["query del researcher"] --> QE["embedding de la query"]
        QE --> COS["store.py<br/>coseno en Python puro"]
        V --> COS
        COS --> TOP["top-k fragmentos<br/>[source: routing.md#chunk1 | relevance: 0.63]"]
        TOP --> TR["span rag_retrieval<br/>→ Langfuse"]
        TOP --> ST["TaskState.sources origin=rag"]
    end
```

**Decisiones a defender:**

- **Sin vector DB:** a 692 chunks, un escaneo coseno en Python puro es instantáneo. Meter
  Chroma/FAISS habría agregado una dependencia sin beneficio medible a esta escala.
- **Embeddings por REST (`httpx`), no por el SDK:** mantiene `openai` confinado a un solo
  módulo y demuestra que la capa es sustituible (`EmbeddingsProvider` es una ABC, con
  `NullEmbeddings` para tests sin red).
- **Trazabilidad de fuentes:** cada fragmento vuelve etiquetado
  `[source: <archivo>#chunkN | relevance: X]`, y el prompt obliga a etiquetar el origen de
  cada afirmación (`[repo] [memory] [rag] [web] [inference]` —
  `SOURCE_LABELING_INSTRUCTION` en `agent/prompts.py`).
- **RAG-first, web-fallback:** codificado en la misión del `researcher`, no confiado al azar
  del modelo.

**Comando de ingesta:** `python -m coding_agent.rag.ingest docs_corpus/laravel`

---

### Slide 5 — Memoria persistente y manejo de contexto

**Título:** *Que la próxima sesión no vuelva a empezar de cero*

```mermaid
flowchart TB
    subgraph SESION1["Sesión 1 (run 3)"]
        A1["Análisis del repo"] --> R1["remember tool<br/>(hechos duraderos)"]
        A1 --> X1["exit → resumen de sesión ≤5 líneas"]
    end

    R1 --> F[".agent/memory.json<br/>architecture, key_files,<br/>dependencies, commands,<br/>conventions, decisions, bugs<br/>+ session_summaries"]
    X1 --> F

    F --> P2["build_system_prompt(memory=...)<br/>al arrancar"]

    subgraph SESION2["Sesión 2 (run 4) — proceso nuevo"]
        P2 --> A2["Responde desde [memory]<br/>1 iteración, 0 tool calls"]
        CMD["/memory"] --> F
    end

    subgraph CTX["Manejo de contexto (dentro de una sesión)"]
        H["Historial > COMPACT_AFTER_MESSAGES (60)"] --> CO["compaction.py<br/>llamada LLM sin tools"]
        CO --> SU["resumen reemplaza el tramo viejo<br/>preserva system prompt + últimos 12<br/>nunca separa tool_call de su resultado"]
    end
```

**Puntos a destacar:**

- La memoria sobrevive al **límite del proceso**: run 4 es un proceso nuevo, historial vacío,
  y responde sin explorar el repositorio (**1 iteración del loop interno, 0 tool calls**).
- La compactación **nunca** rompe la integridad del historial: el punto de corte se ajusta
  para no separar una petición de tool de sus resultados (`_safe_split_index`).
- Esto responde el requisito explícito de la consigna: *"evitar enviar todo el repositorio o
  historial completo al modelo en cada turno"*.

> **Señalar en la defensa:** el archivo `.agent/memory.json` actual contiene **solo
> `session_summaries`**; las categorías (`architecture`, `dependencies`, …) están vacías
> porque en los runs grabados el modelo no invocó la tool `remember`. La funcionalidad está
> implementada y cubierta por 9 tests (`tests/test_memory.py`), pero la evidencia grabada
> demuestra el camino del resumen de sesión, no el de los hechos categorizados.

---

### Slide 6 — Seguridad y autocontrol: políticas, supervisión, loops

**Título:** *Cuatro capas antes de que una tool se ejecute*

```mermaid
flowchart TB
    LLM["LLM pide una tool"] --> REG{"¿Existe la tool<br/>en el registry?"}
    REG -->|no| ERR["ToolResult de error<br/>→ realimentado al LLM"]
    REG -->|sí| GR{"guardrails.json<br/>(capa legacy)"}
    GR -->|bloquea| ERR
    GR -->|ok| POL{"agent.config.json<br/>workspace / read.deny /<br/>write.deny / commands.deny"}
    POL -->|bloquea| ERR
    POL -->|ok| APR{"¿supervisión ON<br/>o require_approval?"}
    APR -->|usuario deniega| ERR
    APR -->|aprueba| EXEC["tool.execute()"]
    EXEC -->|ToolError o excepción| ERR
    EXEC -->|ok| OK["ToolResult + TaskState + span Langfuse"]
    OK --> LD["LoopDetector.record()"]
    ERR --> LD
    LD -->|2ª repetición| NUDGE["Nudge: cambiá de estrategia"]
    LD -->|4ª repetición| ABORT["Abortar turno con<br/>qué intenté / qué falta"]
```

**Puntos clave:**

- **Ningún fallo rompe el programa.** Tool inexistente, política violada, denegación del
  usuario, excepción de la tool: todo se convierte en un `ToolResult` de error que vuelve al
  LLM para que se adapte.
- **`agent.config.json`** valida **antes** de cada tool call: `workspace` (los paths se
  resuelven con `.resolve()`, así que `../` queda atrapado), globs de `read.deny` /
  `write.deny` con `**` cruzando separadores, `commands.deny` por substring normalizado, y
  `commands.require_approval` (`npm install`, `pip install`, `composer install`,
  `git commit`) que **siempre** pregunta, incluso con `/supervise off`.
- **Loop detector:** huella `(nombre + argumentos + is_error + hash del resultado)`.
  Umbrales: **nudge en la 2ª repetición, abort en la 4ª**.
- **Evidencia insuficiente:** `INSUFFICIENT_EVIDENCE_INSTRUCTION` + tool `ask_user` → el
  agente pregunta o se detiene y enumera qué le falta, en lugar de inventar.

---

### Slide 7 — Observabilidad con Langfuse

**Título:** *Cada turno, llamada, tool y recuperación, trazados*

```mermaid
flowchart LR
    subgraph SEAM["observability/ — seam agnóstico"]
        T["Tracer (ABC)"]
        N["NullTracer (no-op)"]
        L["LangfuseTracer"]
        TC["TracingLLMClient<br/>envuelve al LLMClient"]
        PR["pricing.py<br/>estimate_cost_usd"]
    end

    HAR["AgentHarness"] -->|start_turn / end_turn / record_tool_call| T
    TC -->|record_llm_call| T
    RAG["rag_search"] -->|record_retrieval| T
    T --- N
    T --- L
    TC --> PR

    L --> LF["Langfuse Cloud"]
    LF --> TR["trace = turno (nombre del agente)"]
    LF --> GEN["generation = llamada LLM<br/>modelo, tokens, costo, latencia, error"]
    LF --> SP["span = tool call"]
    LF --> RR["span rag_retrieval = query + fuentes"]
```

**Traza real capturada (run 3, un solo turno del usuario):**

| Traza | Qué cubre | Observaciones |
|---|---|---|
| `main` | El turno del orquestador (2 delegaciones) | 4 |
| `explorer` | `list_files` + `read_file` (composer.json) | 5 |
| `researcher` | 6 recuperaciones `rag_search` sobre los docs de Laravel | 14 |

**Capturas:** `examples/screenshots/run_3_trace_main.png` y `run_3_trace_researcher.png`.

**Detalle que vale mencionar:** `TracingLLMClient` envuelve al cliente LLM, de modo que
**incluso los reintentos fallidos** quedan registrados con su error y latencia. Y todo método
del tracer **traga** los errores del backend: la observabilidad nunca puede romper el loop del
agente.

**Se registra:** prompts, modelo, llamadas al LLM, tools invocadas, documentos recuperados,
búsquedas web, iteraciones, errores, latencia, tokens, costo estimado y resultado final.

---

### Slide 8 — Evidencia y validación

**Título:** *Tres runs reales + 161 tests*

**Runs de evidencia (transcripts verbatim en `examples/`):**

| Run | Qué demuestra | Resultado observable |
|---|---|---|
| **3 — RAG multiagente** | Delegación `explorer` → `researcher`; 6 `rag_search`; citas `[source: ...]`; 3 trazas Langfuse | Reporte de 4 secciones con dependencias reales (Sanctum, spatie/permission, Sentry, jwt-auth) |
| **4 — Memoria** | Proceso nuevo, historial vacío; `/memory` imprime el resumen de run 3 | Responde desde `[memory]` en **1 iteración, sin tools** |
| **5 — Cambio de estrategia** | Loop detector + `ask_user` en un mismo run | El agente deja de releer una ruta inexistente, lista el directorio y encuentra el archivo real; ante falta de datos **pregunta en vez de inventar** |

**Cómo se valida el código y el comportamiento:**

```mermaid
flowchart LR
    A["Cambio en el agente"] --> B["161 tests con fakes<br/>sin red ni API key"]
    B --> C["Runs reales contra<br/>OpenAI + Tavily + Langfuse"]
    C --> D["Trazas Langfuse<br/>verificadas vía API"]

    subgraph VAL["Validación del código que el agente genera"]
        E["supervisión [Y/n]<br/>antes de escribir/ejecutar"]
        F["subagente tester<br/>corre tests / build / lint"]
        G["subagente reviewer<br/>revisa el diff vs. el pedido"]
        H["TaskState.files_modified<br/>registra todo lo tocado"]
    end
```

**Distribución de los 161 tests** (fakes en `tests/conftest.py`: `FakeLLMClient`, `FakeIO`,
`FakeTracer`, `FakeEmbeddings`, `make_harness`):

`test_policies` 15 · `test_langfuse_tracer` 15 · `test_rag` 13 · `test_discovery` 13 ·
`test_guardrails` 12 · `test_file_tools` 12 · `test_loop_detector` 11 · `test_subagents` 10 ·
`test_harness` 10 · `test_memory` 9 · `test_observability` 8 · `test_planner` 7 ·
`test_compaction` 7 · `test_task_state` 6 · `test_web_search` 5 · `test_run_command` 5 ·
`test_llm_retry` 3.

> **Ser honesto en este punto:** el mecanismo de validación de código generado
> (`tester` + `reviewer` + supervisión) está **implementado y testeado unitariamente**, pero
> **no hay un run de evidencia grabado que lo ejercite de punta a punta**, porque los tres
> runs del TP Final son de análisis **read-only** (no se modificó ningún archivo del repo
> objetivo). Ver [Requisitos no cubiertos o parciales](#requisitos-no-cubiertos-o-parciales).

---

### Slide 9 — Reflexión y camino a producción

**Título:** *Qué funcionó, qué falló, qué cambiaría*

**Qué funcionó:**

- Las costuras de abstracción del TP en clase se pagaron solas: los subagentes son
  `AgentHarness` con `ToolRegistry.subset()`, y RAG + observabilidad entraron detrás de ABCs
  **sin tocar el loop central**.
- El `researcher` con RAG-first citó fuentes correctamente en el run real.
- Las defensas hicieron su trabajo en un caso real, no sintético (run 5).

**Qué falló (detectado en runs reales):**

- El modelo asumió repetidamente el layout clásico `app/` de Laravel, pero HealthApi usa una
  estructura DDD `src/<Context>/{App,Domain}` bajo el namespace `Lightit\` → varias rutas
  adivinadas dieron 404. **Ahí se activó el loop detector** y el agente se corrigió.
- Ante un pedido sin evidencia ("algo está roto en appointments"), el agente **no inventó un
  fix**: usó `ask_user` y enumeró qué necesitaba.
- `gpt-4o-mini` produjo reportes algo genéricos y una vez devolvió JSON malformado en un
  tool call (recuperado automáticamente por `RetryingLLMClient`).

**Qué mejoraría para producción:**

| Mejora | Motivo |
|---|---|
| Inyectar el árbol de directorios real en el primer prompt del `explorer` | Elimina de raíz el ciclo de adivinar el layout |
| Ampliar el corpus RAG con los paquetes específicos del target (Sanctum, spatie/permission, Scramble) | El corpus actual es Laravel core; las dependencias del repo no están cubiertas |
| Deduplicación de fuentes entre turnos en `TaskState` | Hoy las fuentes se acumulan sin consolidar |
| Índice vectorial real (o embeddings cacheados en disco por chunk) | El escaneo lineal deja de ser trivial más allá de unos pocos miles de chunks |
| Modelo más capaz para el orquestador, `mini` para los subagentes | Los reportes genéricos vienen de la capacidad del modelo, no del harness |
| Presupuesto de tokens/costo por turno con corte duro | Hoy el límite es por iteraciones, no por gasto |
| Ejecución de comandos en sandbox / contenedor | `run_command` corre en el shell del host; las políticas son denylist, no aislamiento |
| Persistir `TaskState` a disco | Hoy vive en memoria; se pierde al cerrar el proceso |

---

## Matriz de entregables

Mapeo de los 8 entregables de la consigna contra el estado real del repositorio.

| # | Entregable (consigna) | Dónde está | Estado |
|---|---|---|---|
| 1 | Código completo y funcionando, construido a partir del TP en clase | `coding_agent/` (59 módulos, ~4.018 líneas); base del TP preservada (harness, tools base, plan mode, supervisión, guardrails, reintentos, logging) | ✅ Completo |
| 2 | README con instalación, configuración y ejecución | `README.md` (tabla de variables `.env`, comandos de ingesta y ejecución, comandos in-chat) | ✅ Completo |
| 3 | Caso de uso: repositorio, objetivo y criterio de éxito | `README.md` § *Use case and success criterion*; slide 1 | ✅ Completo |
| 4 | Arquitectura: rol del agente principal, de cada subagente y estado compartido | `README.md` §§ *Architecture*, *Multi-agent orchestration*, *Shared task state*; `agent/subagent.py`, `models/task_state.py` | ✅ Completo |
| 5 | Documentación de la base RAG: fuentes, chunking, embeddings, almacenamiento | `README.md` § *RAG*; `docs_corpus/laravel/README.md`; `rag/{chunking,embeddings,store,ingest}.py` | ✅ Completo |
| 6 | Evidencia de ≥2 tareas ejecutadas sobre el caso de uso, con output, fuentes y explicación | `examples/run_3_rag_analysis.md`, `run_4_memory.md`, `run_5_loop_or_help.md` (3 runs; todos con sección *What it demonstrates* y *Notes*) | ✅ Completo (ver matiz ⚠️ abajo) |
| 7 | Capturas de la herramienta de observabilidad con al menos una traza completa | `examples/screenshots/run_3_trace_main.png`, `run_3_trace_researcher.png` (ambos versionados en git) | ⚠️ Completo con un enlace roto (ver gap G1) |
| 8 | Reflexión: qué funcionó, qué falló, loops / falta de evidencia detectados, mejoras | `README.md` § *Reflection*; `examples/retrospective.md` (TP base); slide 9 | ✅ Completo |

**Requisitos técnicos transversales:**

| Requisito | Implementación | Estado |
|---|---|---|
| Sin frameworks de orquestación | Solo `openai`, `httpx`, `python-dotenv`, `pytest`, `langfuse` | ✅ |
| Agente principal + 5 subagentes con responsabilidades y permisos distintos | `agent/subagent.py::default_specs()` + `tools/delegate.py` | ✅ |
| Estado compartido (pedido, avance, resultados, fuentes, archivos, observaciones) | `models/task_state.py::TaskState`; `/state`, `/state json` | ✅ |
| Memoria persistente por proyecto | `agent/memory.py` + tool `remember` + `.agent/memory.json`; `/memory` | ⚠️ Parcial (ver G3) |
| RAG: chunking + embeddings + almacenamiento vectorial | `rag/` (1500 chars, overlap 200, `text-embedding-3-small`, JSON + coseno) | ✅ |
| Mostrar fragmentos recuperados | `[source: archivo#chunkN | relevance: X]` en cada resultado | ✅ |
| Diferenciar repo / memoria / RAG / web / inferencia | `SOURCE_LABELING_INSTRUCTION` + `TaskState.sources` con `origin` | ✅ |
| RAG primero, web como fallback | Misión del `researcher` (`agent/subagent.py`) | ✅ |
| Manejo de contexto en tareas extensas | `agent/compaction.py` (umbral 60 mensajes, conserva 12 recientes) | ✅ |
| Detección de repetición sin avance | `agent/loop_detector.py` (nudge en 2, abort en 4) | ✅ |
| Reconocer evidencia insuficiente y pedir ayuda | `INSUFFICIENT_EVIDENCE_INSTRUCTION` + `tools/ask_user.py` | ✅ |
| Archivo de configuración validado antes de cada tool call | `config/policies.py` + `agent.config.json` | ✅ |
| Políticas de lectura / escritura / comandos / aprobación | Las cuatro presentes en `agent.config.json` | ✅ |
| Observabilidad integrada, usada en ≥1 prueba | `observability/` + `LangfuseTracer`; runs 3, 4 y 5 con `OBSERVABILITY_PROVIDER=langfuse` | ✅ |
| Tarea con RAG mostrando fuentes | Run 3 | ✅ |
| Tarea con memoria del proyecto | Run 4 | ✅ |
| Tarea donde cambia de estrategia / se detiene / pide ayuda | Run 5 | ✅ |
| **Extra opcional:** sistema de plugins con descubrimiento automático | `tools/discovery.py` (`pkgutil` + `importlib`) + `tools/plugins/count_lines.py` + allowlist `plugins.enabled` | ✅ |

---

## Cronograma de 20 minutos

| Bloque | Slide | Tiempo | Acumulado | Objetivo del bloque |
|---|---|---:|---:|---|
| Apertura | 1 | 1:30 | 1:30 | Fijar caso de uso y criterio de éxito verificable |
| Arquitectura | 2 | 2:00 | 3:30 | Demostrar disciplina de dependencias y ausencia de frameworks |
| Multiagente | 3 | 2:30 | 6:00 | Los 5 subagentes, permisos diferenciados, los dos loops |
| RAG | 4 | 2:30 | 8:30 | Chunking / embeddings / store propios + trazabilidad de fuentes |
| Memoria y contexto | 5 | 2:00 | 10:30 | Persistencia entre sesiones + compactación |
| Seguridad y autocontrol | 6 | 2:00 | 12:30 | Políticas, supervisión, loop detector, `ask_user` |
| Observabilidad | 7 | 2:00 | 14:30 | Mostrar la captura de Langfuse en vivo |
| Evidencia y validación | 8 | 2:00 | 16:30 | Los 3 runs + los 161 tests + lo que falta |
| Reflexión | 9 | 1:30 | 18:00 | Fallos reales detectados y mejoras para producción |
| **Margen / preguntas** | — | 2:00 | 20:00 | Buffer |

**Reglas de tiempo:**

- Si a los **9:00** no se terminó el slide 4, recortar el slide 5 a un solo punto (memoria
  sobrevive al proceso) y seguir.
- Los slides 2 y 4 son los más densos: **no leer los diagramas**, señalar solo la flecha que
  importa.
- El slide 8 es el que más peso tiene en la nota (evidencia): nunca sacrificarlo por tiempo.

---

## Guion oral

> Español formal. Los tiempos son orientativos. Lo entre corchetes son acciones, no texto.

### Slide 1 — Caso de uso (1:30)

"Buenas tardes. Presentamos el Coding Agent Avanzado, construido sobre el agente del TP en
clase, sin ningún framework de orquestación: el único SDK de LLM es el cliente de OpenAI, y
la orquestación multiagente, el RAG y el sistema de trazas están escritos a mano.

Elegimos el ecosistema **PHP / Laravel**, y el caso de uso concreto es analizar un repositorio
real: **HealthApi**, una API en Laravel 12 con PHP 8.4 y estructura DDD modular. El objetivo
no es demostrar que el agente funciona, sino producir un resultado verificable: un reporte de
arquitectura, dependencias, riesgos y comandos, fundamentado en la documentación oficial de
Laravel.

Fijamos cuatro condiciones de éxito: que el orquestador delegue de verdad, que el investigador
cite las fuentes recuperadas del RAG, que el reporte tenga las cuatro secciones pedidas, y que
todo el turno quede trazado en Langfuse. Las cuatro se cumplieron, y vamos a mostrar la
evidencia."

### Slide 2 — Arquitectura (2:00)

"La regla central del diseño es la dirección de las dependencias. El paquete `agent/`, que es
el núcleo, **no importa** `openai`, ni `httpx`, ni `langfuse`, ni nada del terminal: solo
depende de abstracciones — `LLMClient`, `Tool`, `AgentIO`, `Tracer`.

Las implementaciones concretas están confinadas: `openai` se importa en **un solo archivo**,
`langfuse` en un solo archivo y además de forma lazy, para que siga siendo una dependencia
opcional.

Todo el cableado ocurre en un único lugar, `cli/main.py::build_app`, por inyección de
constructor. Eso no es purismo: es exactamente lo que nos permite tener 161 tests del núcleo
completo con fakes, sin red y sin API key. Y agregar una tool nueva cuesta una subclase y una
línea — o directamente dejar caer un archivo en la carpeta de plugins."

### Slide 3 — Multiagente (2:30)

"El agente principal es un orquestador: recibe la tarea, mantiene el estado y delega con la
tool `delegate`. Tenemos los cinco subagentes que pide la consigna, y cada uno tiene un
conjunto de tools **distinto** — el `explorer` no puede escribir, el `researcher` solo consulta
RAG, web y lectura.

Técnicamente, cada delegación es un `AgentHarness` nuevo con un registry restringido por
`subset()`, historial propio y prompt de misión — pero comparte el estado de tarea, las
políticas, el supervisor y el tracer con el orquestador. Y ningún subagente tiene la tool
`delegate`, así que la recursión está acotada por construcción, no por una convención.

[Señalar el diagrama de secuencia] Este es el run real: el orquestador delega en el `explorer`,
que lee el `composer.json`; después en el `researcher`, que hace seis consultas al RAG; y los
dos escriben en el estado compartido, que incluye el pedido original, el avance, los reportes
de cada subagente, las fuentes consultadas con su origen, los archivos modificados y las
observaciones. Se puede inspeccionar en vivo con `/state`."

### Slide 4 — RAG (2:30)

"El RAG está escrito a mano, sin base vectorial. El corpus son 28 documentos oficiales de
Laravel 12. El chunking es consciente de párrafos, con un máximo de 1500 caracteres y 200 de
solapamiento; eso produce **692 chunks**. Los embeddings son `text-embedding-3-small`, 1536
dimensiones, llamados por REST con `httpx` — deliberadamente no por el SDK, para mantener la
capa sustituible detrás de la ABC `EmbeddingsProvider`.

El almacenamiento es un único JSON con un escaneo coseno en Python puro. Es una decisión
consciente: a 692 chunks la búsqueda es instantánea, y meter una base vectorial habría
agregado una dependencia sin beneficio medible. Lo digo como límite conocido, no como virtud:
más allá de unos miles de chunks habría que cambiarlo.

Lo importante para la consigna es la trazabilidad: cada fragmento vuelve etiquetado con su
archivo, su número de chunk y su relevancia, y el prompt del sistema **obliga** a etiquetar el
origen de cada afirmación — repositorio, memoria, RAG, web o inferencia propia. Además la
estrategia RAG-primero con web como fallback está codificada en la misión del `researcher`, no
librada al criterio del modelo."

### Slide 5 — Memoria y contexto (2:00)

"Hay dos mecanismos distintos, y conviene no confundirlos.

La **memoria persistente** vive en `.agent/memory.json`, fuera de la conversación, organizada
en categorías: arquitectura, archivos clave, dependencias, comandos, convenciones, decisiones y
bugs, más resúmenes de sesión. Al salir, el agente genera un resumen de hasta cinco líneas; al
arrancar, la memoria se inyecta en el prompt del sistema. El run 4 lo demuestra: proceso nuevo,
historial vacío, y responde en **una sola iteración sin usar ninguna tool**, etiquetando los
datos como provenientes de memoria.

[Si hay tiempo, ser explícito] Un matiz honesto: en los runs grabados el modelo no llegó a usar
la tool `remember`, así que el archivo tiene los resúmenes de sesión pero las categorías están
vacías. La funcionalidad está implementada y cubierta por nueve tests, pero la evidencia
grabada demuestra el camino del resumen, no el de los hechos categorizados.

El segundo mecanismo es la **compactación**: cuando el historial supera los 60 mensajes, se
resume el tramo viejo con una llamada al LLM sin tools y se lo reemplaza por un único mensaje,
preservando siempre el prompt del sistema y los últimos doce mensajes. El corte nunca separa
una petición de tool de sus resultados."

### Slide 6 — Seguridad y autocontrol (2:00)

"Antes de que una tool se ejecute, pasa por cuatro capas: existencia en el registry, guardrails
legacy, políticas del `agent.config.json`, y aprobación del supervisor.

Las políticas se validan **antes de cada tool call**: el `workspace` — y los paths se resuelven
primero, así que un `../` para escaparse queda atrapado —, los globs de denegación de lectura y
escritura, los comandos prohibidos, y los comandos que siempre requieren confirmación, como
`composer install` o `git commit`, incluso con la supervisión apagada.

Y la propiedad más importante del harness: **ningún fallo rompe el programa**. Tool inexistente,
política violada, denegación del usuario, excepción interna de una tool — todo se convierte en
un resultado de error que vuelve al LLM para que se adapte.

Encima de eso está el detector de loops: toma la huella del nombre de la tool, sus argumentos,
si falló y el hash del resultado. En la segunda repetición inyecta un mensaje pidiendo cambiar
de estrategia; en la cuarta aborta el turno con un resumen de qué intentó y qué le falta. Y la
regla de evidencia insuficiente, junto con la tool `ask_user`, le dice explícitamente que ante
un pedido ambiguo o un error sin diagnosticar, no adivine."

### Slide 7 — Observabilidad (2:00)

"La observabilidad también está detrás de una abstracción propia: la ABC `Tracer`, con un
`NullTracer` que no hace nada y el backend de Langfuse. El mapeo es: cada turno es una traza
nombrada con el agente, cada llamada al LLM es una `generation` con modelo, tokens, costo
estimado y latencia, cada tool call es un `span`, y cada recuperación del RAG es un span
específico que lleva las fuentes.

Un detalle de diseño: el `TracingLLMClient` envuelve al cliente, así que **incluso los
reintentos que fallan** quedan registrados con su error. Y todos los métodos del tracer tragan
los errores del backend, porque la observabilidad nunca puede romper el loop del agente.

[Mostrar la captura] Este es el run 3 en Langfuse: un solo turno del usuario generó **tres
trazas** — el orquestador con cuatro observaciones, el `explorer` con cinco, y el `researcher`
con catorce, correspondientes a sus seis consultas al RAG con sus fuentes."

### Slide 8 — Evidencia y validación (2:00)

"Tenemos tres runs de evidencia, con transcripts verbatim del terminal.

El **run 3** es el caso de uso principal: delegación, RAG con citas, y el reporte de cuatro
secciones que identifica las dependencias reales del repositorio — Sanctum, spatie/permission,
Sentry, jwt-auth.

El **run 4** demuestra la memoria cruzando el límite del proceso.

El **run 5** es el más interesante, porque las dos defensas se dispararon en un caso real: el
modelo asumió el layout clásico de Laravel, pero el repositorio usa una estructura DDD, así que
sus rutas adivinadas dieron 404. El detector de loops lo frenó, el agente listó el directorio y
encontró el archivo real. Y después, ante un pedido sin información — 'algo está roto en
appointments' —, en lugar de inventar un fix usó `ask_user` y enumeró exactamente qué
necesitaba.

Sobre validación: el sistema se valida en dos niveles. Los **161 tests** con fakes cubren el
harness, la delegación, las políticas, el RAG, la compactación, el detector de loops y el
tracer, sin red y sin API key. Y encima, los runs reales contra las APIs vivas, con las trazas
verificadas.

Para el código que el agente **genera**, los mecanismos son la supervisión con confirmación
antes de cualquier escritura o comando, el subagente `tester` que corre los checks del proyecto,
y el `reviewer` que revisa el diff contra el pedido original. Acá tengo que ser explícito:
esos tres mecanismos están implementados y testeados unitariamente, pero **no hay un run
grabado que los ejercite de punta a punta**, porque nuestros tres runs del TP Final son de
análisis de solo lectura. Es la brecha principal que reconocemos."

### Slide 9 — Reflexión (1:30)

"Qué funcionó: las costuras de abstracción del TP base se pagaron solas. Los subagentes son
literalmente el mismo harness con un registry restringido, y tanto el RAG como la
observabilidad entraron detrás de ABCs **sin tocar el loop central**.

Qué falló: el modelo asumió repetidamente el layout clásico de Laravel contra un repositorio
con estructura DDD. `gpt-4o-mini` produjo reportes algo genéricos, y una vez devolvió JSON
malformado en un tool call, recuperado automáticamente por la capa de reintentos. Lo relevante
es que los fallos fueron **detectados por el sistema**, no por nosotros leyendo el output.

Para producción, las tres cosas que cambiaría primero: inyectar el árbol de directorios real en
el primer prompt del `explorer`, para eliminar de raíz el ciclo de adivinar el layout; ampliar
el corpus RAG con los paquetes específicos del proyecto objetivo, porque hoy solo cubrimos
Laravel core; y ejecutar los comandos en un sandbox, porque hoy `run_command` corre en el shell
del host y las políticas son una lista de denegación, no aislamiento real.

Quedo a disposición para preguntas."

---

## Preguntas posibles de defensa

### Sobre la restricción de frameworks

**P: ¿Cómo demuestran que no usaron un framework de orquestación?**
`requirements.txt` tiene cinco entradas: `openai`, `httpx`, `python-dotenv`, `pytest` y
`langfuse` (opcional, solo para el backend de trazas). El loop de tool calling, la delegación
a subagentes, el chunking, los embeddings, la búsqueda por coseno y el sistema de trazas están
escritos a mano en `coding_agent/`.

**P: ¿`langfuse` no cuenta como framework?**
No orquesta nada: es un cliente de telemetría. Además está detrás de la ABC `Tracer` y se
importa de forma lazy en un solo módulo; con `OBSERVABILITY_PROVIDER=none` el proyecto corre
sin tenerlo instalado.

### Sobre la arquitectura multiagente

**P: ¿Un subagente puede delegar a otro? ¿Cómo evitan la recursión infinita?**
No puede: los `tool_names` de cada `SubAgentSpec` no incluyen `delegate`, así que la tool ni
siquiera aparece en su registry. La recursión está acotada por construcción. Además cada
subagente tiene su propio `max_iterations = 15`.

**P: ¿Cómo se comunican los subagentes entre sí?**
De dos formas. Directa: el reporte final del subagente vuelve al orquestador como resultado de
la tool `delegate`. Indirecta: el `TaskState` compartido se renderiza dentro del prompt de cada
subagente, así que el `researcher` ve lo que encontró el `explorer` sin que el orquestador se lo
reenvíe.

**P: ¿Por qué el orquestador también puede usar tools directamente?**
La consigna lo permite explícitamente, y evita el overhead de una delegación completa para
acciones triviales. El prompt del sistema le indica delegar el trabajo sustancial.

**P: ¿Los cinco subagentes se usaron en la evidencia?**
No. Los runs grabados ejercitan `explorer`, `researcher` e `implementer`. `tester` y `reviewer`
están implementados y cubiertos por tests, pero no aparecen en los transcripts porque los tres
runs son de análisis de solo lectura, donde no hay diff que revisar ni cambio que validar.
Es una brecha reconocida.

### Sobre el RAG

**P: ¿Por qué JSON y coseno en Python puro en vez de una base vectorial?**
Por proporcionalidad: 692 chunks de 1536 dimensiones se escanean instantáneamente. Una base
vectorial habría agregado una dependencia y un servicio sin beneficio medible a esta escala.
El límite es conocido: más allá de unos miles de chunks hay que cambiarlo, y está listado entre
las mejoras.

**P: ¿Por qué embeddings por REST y no por el SDK de OpenAI?**
Para mantener `openai` confinado a un único módulo y demostrar que la capa de embeddings es
sustituible. `EmbeddingsProvider` es una ABC con implementación OpenAI y una `Null` para tests.

**P: ¿Cómo garantizan que el agente consulte el RAG antes que la web?**
Está codificado en la misión del `researcher` y en la instrucción de etiquetado de fuentes del
prompt del sistema. No es una garantía dura, y conviene decirlo así: es una restricción de
prompt reforzada por el hecho de que el `researcher` es el único subagente con acceso a ambas
tools, y su misión dice explícitamente "RAG primero, web solo cuando la evidencia sea
insuficiente".

**P: ¿Cómo se distingue el RAG de la inferencia del modelo?**
El resultado de `rag_search` viene con `[source: archivo#chunkN | relevance: X]`, la
recuperación se registra como span en Langfuse con sus fuentes, y queda en `TaskState.sources`
con `origin="rag"`. Además el prompt obliga a etiquetar cada afirmación con su origen. En el
run 3 se ven las citas `[source: routing.md#chunk1]` en la respuesta final.

### Sobre seguridad y control

**P: ¿Qué pasa si el modelo pide leer `.env`?**
`agent.config.json` lo tiene en `permissions.read.deny`. La validación ocurre **antes** de
ejecutar; se lanza `PolicyViolation`, que el harness convierte en un resultado de error que
vuelve al LLM explicando el bloqueo. El agente sigue funcionando y se adapta.

**P: ¿Y si intenta salirse del workspace con `../../etc/passwd`?**
El path se resuelve con `.resolve()` **antes** de compararlo con el workspace, así que la
escapada queda atrapada y produce un `PolicyViolation`.

**P: ¿Las políticas son suficientes para producción?**
No, y es importante decirlo. Son una lista de denegación sobre un shell del host, no un
aislamiento. Para producción `run_command` debería correr en un contenedor. Está listado entre
las mejoras.

**P: ¿Cómo funciona exactamente el detector de loops?**
La huella es `nombre|argumentos ordenados|is_error|hash(contenido del resultado)`. Se cuenta por
turno. En la segunda repetición se inyecta un mensaje de usuario pidiendo cambiar de estrategia;
en la cuarta se aborta el turno con un resumen de las últimas ocho acciones y qué falta. En el
run 5 el nudge de la segunda repetición fue suficiente: el agente listó el directorio en lugar
de reintentar.

**P: ¿Qué pasa si el LLM devuelve JSON inválido en un tool call?**
`RetryingLLMClient` reintenta con backoff exponencial solo los errores marcados como
recuperables. Ocurrió realmente durante la captura de los runs y se recuperó solo.

### Sobre validación y calidad

**P: ¿Cómo validan el código que el agente genera?**
En capas: supervisión con `[Y/n]` antes de cualquier tool mutante; `commands.require_approval`
que fuerza confirmación en comandos sensibles aunque la supervisión esté apagada; el subagente
`tester` que corre los checks del proyecto y reporta cada comando con su exit code; el
`reviewer` que revisa el diff contra el pedido original; y `TaskState.files_modified` que
registra todo lo tocado. **Sin evidencia grabada de este ciclo completo** — es la brecha que
reconocemos.

**P: ¿Los 161 tests requieren API key o red?**
Ninguna de las dos. Todo el núcleo se testea con fakes (`FakeLLMClient` con turnos guionados,
`FakeIO`, `FakeTracer`, `FakeEmbeddings`). Incluso el tracer de Langfuse se testea con un
cliente falso inyectado.

**P: ¿Cómo controlan el costo?**
`pricing.py` estima el costo por llamada a partir de los tokens y una tabla de precios, y el
valor va a Langfuse en cada `generation`. El corte hoy es por iteraciones
(`MAX_TOOL_ITERATIONS = 30`), no por presupuesto — un presupuesto duro por turno está entre las
mejoras.

### Sobre el caso de uso

**P: ¿El reporte generado es correcto?**
Las dependencias y comandos sí: salen del `composer.json` real. La descripción de directorios
es parcialmente genérica: el modelo describió el layout clásico de Laravel, mientras que el
repositorio usa una estructura DDD `src/<Context>/{App,Domain}` bajo el namespace `Lightit\`.
Está documentado explícitamente en las notas del run 3 — no lo presentamos como un acierto.

**P: ¿Por qué eligieron un caso de análisis y no uno de implementación?**
Porque produce un resultado verificable contra una fuente objetiva (el `composer.json` y la
documentación oficial) y ejercita de forma natural el RAG, la delegación y la memoria. El costo
de esa elección es que el ciclo `implementer → tester → reviewer` no quedó grabado de punta a
punta.

---

## Requisitos no cubiertos o parciales

Brechas reales detectadas al contrastar la consigna con el repositorio. **Conviene mencionarlas
proactivamente**: son acotadas, y reconocerlas es más sólido que dejar que aparezcan en una
pregunta.

### G1 — Enlace roto a `examples/screenshots/README.md` *(cosmético, corregible en 2 minutos)*

`README.md` (§ Observabilidad) y `examples/run_3_rag_analysis.md` referencian
`examples/screenshots/README.md` con "instrucciones de captura e IDs de traza". **Ese archivo
no existe**: el directorio contiene únicamente los dos PNG.

- **Impacto en el entregable 7:** ninguno sustantivo — las capturas exigidas existen y están
  versionadas en git.
- **Recomendación:** crear ese README (con los IDs de traza y la fecha de captura) o quitar las
  dos referencias antes de entregar.

### G2 — `tester` y `reviewer` sin evidencia de ejecución

Ambos subagentes están implementados en `default_specs()` y cubiertos por
`tests/test_subagents.py`, pero **no aparecen en ningún transcript**. Los runs 3, 4 y 5 usan
`explorer`, `researcher` e `implementer`.

- **Causa:** los tres runs del TP Final son de análisis de solo lectura; no hubo cambios que
  validar ni diff que revisar.
- **Impacto:** la consigna pide que las pruebas "permitan observar el trabajo coordinado de los
  subagentes". Se observa coordinación real (orquestador → explorer → researcher), pero no de
  los cinco.
- **Mitigación posible antes de la defensa:** un cuarto run corto sobre `sample_project/`
  (re-sembrando el bug documentado en `CLAUDE.md`) que ejercite
  `implementer → tester → reviewer` con supervisión encendida cerraría esta brecha y la G4.

### G3 — Memoria persistente: categorías vacías

`.agent/memory.json` contiene únicamente `session_summaries`; las siete categorías
(`architecture`, `key_files`, `dependencies`, `commands`, `conventions`, `decisions`, `bugs`)
están vacías, porque en los runs grabados el modelo nunca invocó la tool `remember`.

- **Estado:** la funcionalidad está implementada y cubierta por 9 tests; el prompt del sistema
  instruye a usarla; el requisito de "memoria persistente por proyecto" se cumple vía resúmenes
  de sesión (demostrado en el run 4).
- **Impacto:** la evidencia demuestra la mitad menos rica del mecanismo.
- **Nota adicional:** `.agent/` está en `.gitignore`, así que la memoria no viaja con el repo —
  correcto por diseño, pero significa que el corrector no la verá salvo que reproduzca el run 3.

### G4 — Ningún run de evidencia modifica código

Los tres runs del TP Final usan exclusivamente tools de solo lectura. Nada se escribió ni se
ejecutó sobre el repositorio objetivo.

- **Impacto:** el entregable 6 pide "al menos dos tareas ejecutadas sobre el caso de uso" —
  cumplido con tres. Pero la ruta de escritura (supervisión → `write_file` →
  `TaskState.files_modified` → validación) no tiene evidencia de ejecución en el TP Final.
- **Matiz favorable:** el `run_1_bugfix.md` del TP en clase **sí** demuestra la ruta de
  escritura con supervisión encendida, aunque sobre `sample_project/` y no sobre el caso de uso
  elegido.

### G5 — Referencia a un archivo inexistente en `CLAUDE.md`

`CLAUDE.md` menciona `STUDY_GUIDE.md` como guía de defensa oral; ese archivo no está en el
repositorio. No afecta a ningún entregable de la consigna, pero conviene limpiarlo.

### Puntos que parecen brechas y no lo son

| Observación | Por qué no es una brecha |
|---|---|
| La consigna ejemplifica `agent.config.yaml`; usamos JSON | El texto dice "por ejemplo `agent.config.yaml` o `agent.config.json`" |
| Coexisten `guardrails.json` y `agent.config.json` | El primero es la capa del TP base, conservada; el segundo implementa el esquema del TP Final. Ambas se validan |
| Las búsquedas web se trazan como span de tool genérico, no como span dedicado | La consigna pide registrar las búsquedas web; quedan registradas con nombre, argumentos y resultado. Solo el RAG tiene span especializado (`rag_retrieval`), porque necesita llevar las fuentes |
| `rag_index.json` está en `.gitignore` | Es un artefacto derivado y reproducible con un comando documentado; el corpus fuente (28 archivos) sí está versionado |

---

## Checklist previo a la presentación

**Verificación técnica (correr antes de salir de casa):**

```bash
py -3.13 -m pytest tests/ -q          # debe mostrar: 161 passed
```

- [ ] Los 161 tests pasan. *(No usar `venv/`: es un Python 3.9 roto. Usar `py -3.13`.)*
- [ ] `rag_index.json` existe (22 MB, 692 entradas). Si no: reconstruir con
      `python -m coding_agent.rag.ingest docs_corpus/laravel` — **requiere `OPENAI_API_KEY` y
      tarda**; no dejarlo para el último momento.
- [ ] Las dos capturas de Langfuse abren correctamente.

**Material a tener abierto en pestañas separadas:**

- [ ] `examples/run_3_rag_analysis.md` — para mostrar las citas `[source: ...]` en vivo.
- [ ] `examples/run_5_loop_or_help.md` — para mostrar la línea
      `(loop detected — asked the agent to change strategy)`.
- [ ] `examples/screenshots/run_3_trace_main.png` — la traza de Langfuse.
- [ ] `agent.config.json` — cabe entero en pantalla; sirve si preguntan por políticas.

**Decisiones de discurso ya tomadas (no improvisar):**

- [ ] Mencionar G2 y G4 **proactivamente** en el slide 8, no esperar la pregunta.
- [ ] Presentar el JSON + coseno como decisión proporcionada **con su límite explícito**, no
      como virtud.
- [ ] Ante "¿el reporte es correcto?", conceder de entrada la parte genérica de la descripción
      de directorios: ya está documentada en las notas del run 3.

**Opcional, si hay tiempo antes de la entrega** (en orden de retorno sobre el esfuerzo):

- [ ] Crear `examples/screenshots/README.md` con IDs de traza → cierra G1.
- [ ] Grabar un run corto `implementer → tester → reviewer` sobre `sample_project/` → cierra
      G2 y G4 de una vez.
- [ ] Quitar la referencia a `STUDY_GUIDE.md` de `CLAUDE.md` → cierra G5.
