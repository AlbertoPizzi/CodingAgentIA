# Guía de estudio — Coding Agent Avanzado (defensa oral)

> Guía preparada a partir de la implementación real del repositorio, auditada el
> 2026-07-15: **161 tests pasando** (`py -3.13 -m pytest tests/ -q`), CLI verificado en
> vivo (10 herramientas registradas), ingesta RAG real (28 archivos → 692 chunks) y una
> consulta `rag_search` y un turno LLM reales de punta a punta. Todo lo afirmado aquí
> proviene del código; al final se listan explícitamente los aspectos no verificados.

## Tabla de contenidos

1. [Resumen del proyecto](#1-resumen-del-proyecto)
2. [Arquitectura](#2-arquitectura)
3. [Funcionamiento paso a paso](#3-funcionamiento-paso-a-paso)
4. [Flujos importantes](#4-flujos-importantes)
5. [Componentes y clases clave](#5-componentes-y-clases-clave)
6. [Modelo de datos](#6-modelo-de-datos)
7. [Manejo de errores y seguridad](#7-manejo-de-errores-y-seguridad)
8. [Tests](#8-tests)
9. [Configuración y ejecución](#9-configuración-y-ejecución)
10. [Decisiones técnicas](#10-decisiones-técnicas)
11. [Preguntas posibles de defensa](#11-preguntas-posibles-de-defensa)
12. [Conceptos teóricos para estudiar](#12-conceptos-teóricos-para-estudiar)
13. [Happy path y escenarios alternativos](#13-happy-path-y-escenarios-alternativos)
14. [Limitaciones y mejoras futuras](#14-limitaciones-y-mejoras-futuras)

---

## 1. Resumen del proyecto

**Qué problema resuelve.** Construir un *coding agent* desde cero — un harness (bucle de
orquestación) que conecta un LLM con herramientas — **sin frameworks de orquestación**
(LangChain, CrewAI, etc. están prohibidos por la consigna; solo se permite el SDK crudo
del proveedor). El TP Final extiende el agente base de la clase con: arquitectura
multiagente, estado compartido, memoria persistente, RAG, políticas de permisos,
detección de bucles, compactación de contexto y observabilidad.

**Objetivo / caso de uso aprobado.** Analizar un proyecto real del ecosistema
**PHP/Laravel** — el repositorio
[HealthApi-AlbertoPizzi](https://github.com/AlbertoPizzi-lightit/HealthApi-AlbertoPizzi)
(Laravel 12 / PHP 8.4) — y producir un informe de arquitectura, dependencias, riesgos y
comandos, **citando fuentes** de un índice RAG construido sobre la documentación oficial
de Laravel (`docs_corpus/laravel/`, 28 archivos).

**Quién lo utiliza.** Un desarrollador, por terminal (`python -m coding_agent.cli.main`):
chat interactivo con comandos `/plan`, `/supervise`, `/state`, `/memory`, `/status`,
`/tools`, `/help`.

**Funcionalidades principales.**

- Orquestador (`main`) + **5 subagentes** (explorer, researcher, implementer, tester,
  reviewer) invocados por el propio LLM mediante la herramienta `delegate`.
- **10 herramientas**: `read_file`, `write_file`, `list_files`, `run_command`,
  `web_search`, `rag_search`, `remember`, `ask_user`, `count_lines` (plugin
  auto-descubierto) y `delegate`.
- **Estado compartido** (`TaskState`) con trazabilidad del origen de cada dato
  (`repo`/`memory`/`rag`/`web`/`inference`).
- **Memoria persistente** entre sesiones (`.agent/memory.json`): notas categorizadas +
  resumen automático de cada sesión al salir.
- **RAG** completo hecho a mano: chunking, embeddings (REST), vector store JSON con
  coseno en Python puro, CLI de ingesta y herramienta de búsqueda con fuentes.
- **Políticas** declarativas (`agent.config.json`): deny de lectura/escritura por glob,
  deny de comandos y comandos que exigen aprobación aunque la supervisión esté apagada.
- **Detección de bucles** (aviso a la 2.ª repetición idéntica, aborto a la 4.ª) y regla
  de "evidencia insuficiente" con la herramienta `ask_user`.
- **Compactación de contexto** cuando el historial supera 60 mensajes.
- **Observabilidad**: tokens, costo estimado, latencia y trazas; backend **Langfuse**
  opcional detrás de una ABC `Tracer`.

**Alcance actual y limitaciones (resumen).** Es un agente de terminal mono-usuario y
mono-proceso; el vector store es un JSON en memoria (adecuado para ~692 chunks, no para
corpus masivos); Langfuse es el único backend real de observabilidad; ver §14.

---

## 2. Arquitectura

**Estilo general.** Arquitectura en capas con **inversión de dependencias**: el paquete
`agent/` (el núcleo) no conoce OpenAI, Tavily, Langfuse ni la terminal — depende solo de
abstracciones (`LLMClient`, `Tool`, `AgentIO`, `Tracer`) y de los modelos. Todo el
cableado ocurre en un único **composition root** (`cli/main.py::build_app`) por
inyección de constructor.

```
coding_agent/
├── agent/          # Núcleo: harness, subagentes, planner, supervisor, memoria,
│                   # loop detector, compactación, prompts, ConversationHistory, AgentIO
├── llm/            # LLMClient ABC + OpenAIClient (ÚNICO módulo que importa `openai`)
│                   # + RetryingLLMClient (backoff) + factory
├── models/         # Dataclasses congeladas: Message, ToolCall/Result/Spec,
│                   # AssistantTurn, Usage, TaskState, SourceRecord, SubAgentReport
├── tools/          # Tool ABC + registry + herramientas + delegate + plugins/discovery
├── rag/            # chunking, embeddings (httpx REST), store JSON, ingesta CLI
├── config/         # Settings (.env), Guardrails (legacy), AgentPolicies (TP Final)
├── observability/  # Tracer ABC + NullTracer + TracingLLMClient + pricing +
│                   # LangfuseTracer (ÚNICO módulo que importa `langfuse`, lazy)
└── cli/            # main.py (composition root + bucle externo) + ConsoleIO
```

**Invariantes de dependencia** (verificadas en la auditoría):

- `agent/` importa solo `llm/base`, `tools/base`, `models`, `agent/io`,
  `observability/base` y `config`. Nunca `openai`, `httpx` ni `cli/`.
- `openai` se importa únicamente en `llm/openai_client.py`; `langfuse` únicamente en
  `observability/langfuse_tracer.py` (y de forma *lazy*, dentro del constructor);
  los embeddings de OpenAI se consumen vía **httpx REST** para preservar la cuarentena.
- Los errores nunca matan el bucle interno: toda falla se convierte en un `ToolResult`
  de error que el LLM ve y puede corregir.

**Tecnologías y propósito.** Python 3.13 (`StrEnum`, dataclasses congeladas, typing
moderno); `openai` (chat completions + tool calling); `httpx` (Tavily y embeddings);
`python-dotenv` (configuración); `pytest` (tests); `langfuse` (opcional, solo si
`OBSERVABILITY_PROVIDER=langfuse`). Sin ningún framework de agentes.

**Patrones de diseño presentes** (con su ubicación real): Dependency Inversion +
Injection (todo `build_app`), Strategy (ABCs `LLMClient`, `SearchProvider`,
`EmbeddingsProvider`, `Tracer`), **Decorator** (`RetryingLLMClient` y
`TracingLLMClient` envuelven un `LLMClient`), Factory (`llm/factory.py`,
`observability/factory.py`), Registry (`ToolRegistry`), Null Object (`NullTracer`,
`NullSearchProvider`, `NullEmbeddings`), Protocol/duck-typing para evitar imports
invertidos (`SubAgentDispatch`, `Questioner`, `MemoryStore` en `tools/`), y plugins por
auto-descubrimiento (`tools/discovery.py`).

**Trade-off central.** Máxima testeabilidad y sustituibilidad (todo el core se testea
con fakes, sin red) a cambio de más "cableado" explícito en el composition root — el
costo aceptado por la prohibición de frameworks.

```mermaid
flowchart TB
    subgraph CLI ["cli/ (bucle externo)"]
        MAIN["main.py<br/>composition root + /comandos"]
        CONSOLE["ConsoleIO<br/>implementa AgentIO"]
    end
    subgraph CORE ["agent/ (núcleo, sin dependencias concretas)"]
        HARNESS["AgentHarness<br/>bucle interno"]
        RUNNER["SubAgentRunner<br/>5 subagentes"]
        PLANNER["Planner"]
        SUPERVISOR["Supervisor"]
        LOOPDET["LoopDetector"]
        COMPACT["ContextCompactor"]
        MEMORY["ProjectMemory"]
        HISTORY["ConversationHistory"]
    end
    subgraph LLM ["llm/"]
        RETRY["RetryingLLMClient"]
        TRACING["TracingLLMClient"]
        OPENAI["OpenAIClient<br/>(único import de openai)"]
    end
    subgraph TOOLS ["tools/"]
        REGISTRY["ToolRegistry"]
        BUILTIN["read_file, write_file, list_files,<br/>run_command, web_search, rag_search,<br/>remember, ask_user, delegate"]
        PLUGINS["plugins/ + discovery.py<br/>count_lines"]
    end
    subgraph RAG ["rag/"]
        STORE["VectorStore (JSON + coseno)"]
        EMB["OpenAIEmbeddings (httpx REST)"]
    end
    subgraph OBS ["observability/"]
        TRACER["Tracer ABC / NullTracer"]
        LANGFUSE["LangfuseTracer<br/>(único import de langfuse, lazy)"]
    end
    subgraph CFG ["config/ y models/"]
        POLICIES["AgentPolicies<br/>agent.config.json"]
        GUARD["Guardrails<br/>guardrails.json"]
        STATE["TaskState (compartido)"]
    end
    MAIN --> HARNESS
    MAIN --> CONSOLE
    HARNESS --> RETRY --> TRACING --> OPENAI
    HARNESS --> REGISTRY --> BUILTIN
    REGISTRY --> PLUGINS
    HARNESS --> POLICIES
    HARNESS --> GUARD
    HARNESS --> SUPERVISOR
    HARNESS --> LOOPDET
    HARNESS --> COMPACT
    HARNESS --> STATE
    HARNESS --> TRACER
    BUILTIN --> RUNNER
    RUNNER --> HARNESS
    BUILTIN --> STORE
    BUILTIN --> EMB
    TRACER --> LANGFUSE
    MAIN --> MEMORY
    HARNESS --> HISTORY
```

---

## 3. Funcionamiento paso a paso

Flujo completo de un turno (desde la entrada del usuario hasta la respuesta):

1. **Entrada** — `run_conversation_loop` (`cli/main.py`) lee la línea. Si es
   `exit`/`quit`: guarda el resumen de sesión en memoria y hace `tracer.flush()`. Si
   empieza con `/`: la maneja `handle_command`. Si no, registra el pedido en
   `TaskState.record_request(line)` y llama a `harness.run_turn(line)`.
2. **Apertura del turno** (`AgentHarness.run_turn`) — agrega el mensaje del usuario al
   historial, abre la traza (`tracer.start_turn`), **compacta** el historial si supera
   `COMPACT_AFTER_MESSAGES` (60) y resetea el detector de bucles.
3. **Plan Mode (opcional)** — si está activo, `Planner.negotiate()` hace una llamada
   LLM **sin herramientas** (físicamente no puede ejecutar nada), muestra el plan
   numerado y pide `[a]probar / [m]odificar / [r]echazar`. Rechazo → el turno termina
   sin ejecutar nada.
4. **Bucle interno** (hasta `MAX_TOOL_ITERATIONS` = 30) — llama
   `llm.complete(historial, specs)`. La llamada pasa por `RetryingLLMClient`
   (backoff exponencial 1s, 2s… solo para errores `retryable`; máx. 3 intentos) y
   `TracingLLMClient` (registra modelo, tokens, costo estimado, latencia y errores por
   intento).
5. **Sin tool calls → fin** — el texto del asistente es la respuesta; se cierra la traza
   con las iteraciones usadas.
6. **Con tool calls → validación por llamada** (`_execute_call`), en este orden:
   1. `registry.get(name)` — herramienta desconocida → resultado de error.
   2. `guardrails.validate(...)` — guardrails legacy del TP base.
   3. `policies.validate(..., read_only=tool.read_only)` — deny de lectura/escritura
      por glob y deny de comandos de `agent.config.json`.
   4. `policies.approval_required(...)` + `supervisor.approve(tool, call, required=...)`
      — pregunta `[Y/n]` si la herramienta es mutante y la supervisión está activa, **o
      siempre** si el comando matchea `commands.require_approval` (la política le gana
      al toggle).
7. **Ejecución** — `tool.execute(arguments)`. Éxito → span en el tracer y, si la
   herramienta es mutante y tiene argumento `path`, se registra en
   `state.files_modified`. Cualquier `ToolError`/excepción → `ToolResult` de error
   (además queda como observación en el estado).
8. **Realimentación** — todos los resultados del lote se agregan al historial (siempre
   completos, para no romper el emparejamiento tool-call/tool-result de OpenAI); recién
   después, si hubo repetición idéntica, se inyecta el *nudge* del detector de bucles
   como mensaje de usuario; a la 4.ª repetición el turno aborta con un resumen
   estructurado de qué se intentó y qué falta.
9. **Persistencia** — el historial vive toda la sesión (append-only, con la única
   excepción documentada de `replace_span` para compactación). Al salir, un resumen de
   ≤5 líneas escrito por el LLM se agrega a `.agent/memory.json`.
10. **Respuesta** — el texto final se imprime vía `ConsoleIO.assistant(...)`.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant CLI as Bucle externo (cli/main.py)
    participant H as AgentHarness (bucle interno)
    participant L as LLM (retry + tracing + OpenAI)
    participant P as Políticas/Guardrails/Supervisor
    participant T as Herramienta

    U->>CLI: pedido en lenguaje natural
    CLI->>H: run_turn(línea)
    H->>H: compactar historial si &gt; 60 mensajes
    loop hasta 30 iteraciones
        H->>L: complete(historial, specs)
        L-->>H: AssistantTurn (texto o tool_calls + Usage)
        alt sin tool_calls
            H-->>CLI: texto final
            CLI-->>U: respuesta
        else con tool_calls
            H->>P: validar (registry → guardrails → policies → aprobación)
            alt bloqueado o denegado
                P-->>H: ToolResult de error (el LLM lo ve y corrige)
            else aprobado
                H->>T: execute(arguments)
                T-->>H: salida o ToolError
            end
            H->>H: agregar resultados + verificar bucles (nudge/abort)
        end
    end
```

---

## 4. Flujos importantes

### 4.1 Delegación multiagente

- **Inicio:** el LLM orquestador decide llamar `delegate {"agent": ..., "task": ...}`
  (el roster y la guía de delegación están en su system prompt).
- **Archivos:** `tools/delegate.py` (herramienta; usa el Protocol `SubAgentDispatch`),
  `agent/subagent.py` (`SubAgentSpec`, `default_specs()`, `SubAgentRunner`),
  `agent/prompts.py` (`build_subagent_prompt`).
- **Pasos:** `SubAgentRunner.run(agent, task)` crea un **`AgentHarness` nuevo** con
  historial propio, prompt de misión propio, `registry.subset(spec.tool_names)`
  (p. ej. el researcher solo ve `rag_search`, `web_search`, `read_file`),
  `LoopDetector` propio, planner deshabilitado y tope de **15 iteraciones**; comparte
  `TaskState`, políticas, supervisor y tracer con el orquestador.
- **Resultado:** el informe del subagente vuelve como resultado de la herramienta
  (`[explorer report] ...`), y se agrega a `state.reports` (truncado a 800 caracteres).
- **Errores:** agente desconocido → `ToolError` con la lista válida; `LLMError` dentro
  del subagente → `ToolError` (el orquestador sigue vivo).
- **Tests:** `tests/test_subagents.py` (specs, subset, runner con LLM falso guionado,
  DelegateTool, orquestación end-to-end).

### 4.2 RAG (ingesta y consulta)

- **Ingesta (offline, una vez):** `py -3.13 -m coding_agent.rag.ingest docs_corpus/laravel`
  → `chunk_text` divide por párrafos hasta 1.500 caracteres con solapamiento de 200
  (los párrafos gigantes se cortan con paso `max_chars - overlap`); embeddings por
  lotes de 64 vía POST a `/v1/embeddings` (`text-embedding-3-small`); se persiste
  `rag_index.json` (verificado: 28 archivos → 692 chunks).
- **Consulta:** `rag_search` (read-only) embebe la query, hace **similitud coseno en
  Python puro** contra todos los vectores y devuelve los top-k (1–10, default 4) como
  `N. [source: archivo.md#chunkI | relevance: 0.NN]` + texto. Registra cada fuente en
  `TaskState` con origen `rag` y emite `tracer.record_retrieval`.
- **Política RAG-first:** el prompt del researcher exige consultar el índice RAG
  primero y caer a `web_search` solo si falta evidencia, citando fuentes.
- **Errores:** índice inexistente → `ToolError` con el comando de ingesta; embeddings
  sin API key → `NullEmbeddings` falla con "not configured"; modelo del índice se
  guarda junto a los vectores.
- **Tests:** `tests/test_rag.py` (chunking con solapamiento verificado
  posicionalmente, store, ingesta, herramienta, errores).

### 4.3 Memoria persistente entre sesiones

- **Inicio:** el LLM llama `remember {"category", "note"}` durante la sesión, y el CLI
  guarda automáticamente un **resumen de sesión** al salir (`save_session_summary`:
  llamada LLM sin herramientas; se omite si no hubo turnos).
- **Archivos:** `agent/memory.py` (`ProjectMemory`), `tools/remember.py`, `cli/main.py`.
- **Pasos:** notas validadas contra 7 categorías (`architecture`, `key_files`,
  `dependencies`, `commands`, `conventions`, `decisions`, `bugs`), deduplicadas y
  persistidas en `.agent/memory.json`; se conservan las **últimas 10** sesiones. Al
  arrancar, `memory.render()` se inyecta en el system prompt del orquestador y de los
  subagentes → el agente responde "de memoria" sin re-explorar (evidencia: run 4).
- **Errores:** categoría inválida → `ToolError`; archivo corrupto → warning y memoria
  fresca (no crashea).
- **Tests:** `tests/test_memory.py`.

### 4.4 Políticas de permisos y supervisión

- **Inicio:** `agent.config.json` se carga al arrancar (`--config`); si falta, el
  agente corre permisivo con un warning.
- **Esquema real:** `workspace`, `permissions.read.deny` / `permissions.write.deny`
  (globs con `**`, traducidos a regex propio; patrones sin `/` matchean el nombre de
  archivo en cualquier lugar), `commands.deny` (subcadena, insensible a
  mayúsculas/espacios), `commands.require_approval`, `plugins.enabled` (allowlist de
  plugins; ausente = todos, lista vacía = ninguno).
- **Aplicación:** antes de **cada** llamada a herramienta, en el harness; los paths se
  resuelven (`.resolve()`) para atrapar escapes con `../`; salir del `workspace` es
  violación. `require_approval` pregunta **aunque la supervisión esté off**.
- **Resultado de un bloqueo:** `Blocked by policy: ...` como resultado de error — el
  agente sigue.
- **Tests:** `tests/test_policies.py` (globs, escape del workspace, deny de comandos,
  require_approval integrado al harness con supervisión apagada),
  `tests/test_guardrails.py` (capa legacy).

### 4.5 Detección de bucles y "pedir ayuda"

- **Inicio:** automático en cada turno; el fingerprint es
  `herramienta + argumentos ordenados + resultado (error + hash del contenido)`.
- **Pasos:** 2.ª repetición idéntica → se inyecta `NUDGE_MESSAGE` (cambiar estrategia,
  usar `ask_user` o parar) **después** de agregar todos los resultados del lote (para
  no romper el emparejamiento de mensajes de OpenAI); 4.ª → aborto del turno con
  resumen estructurado ("qué intenté / qué falta") y observación en el estado.
- **Complemento:** la regla `INSUFFICIENT_EVIDENCE_INSTRUCTION` del prompt ordena no
  inventar y usar `ask_user` cuando faltan datos (evidencia real: run 5, donde ambos
  mecanismos dispararon).
- **Tests:** `tests/test_loop_detector.py` (veredictos, nudge y aborto integrados al
  harness, `AskUserTool`).

### 4.6 Compactación de contexto

- **Inicio:** al comienzo de cada turno, si el historial supera 60 mensajes.
- **Pasos:** `ContextCompactor` elige un punto de corte que caiga en un mensaje de
  **usuario** (nunca separa un pedido de herramientas de sus resultados), pide al LLM
  un resumen **sin herramientas** del tramo viejo y lo reemplaza con
  `ConversationHistory.replace_span(start, end, resumen)` (start ≥ 1: el system prompt
  es intocable). Se conservan los **12** mensajes más recientes.
- **Tests:** `tests/test_compaction.py`.

### 4.7 Observabilidad

- **Cadena:** `RetryingLLMClient( TracingLLMClient( OpenAIClient ) )` — el tracing va
  **adentro** del retry para que cada intento (también los fallidos) quede registrado.
- **Qué se registra:** por turno (agente, input, output, iteraciones), por llamada LLM
  (modelo, cantidad de mensajes, latencia, `Usage` con tokens, costo estimado por la
  tabla de precios de `observability/pricing.py` — gpt-4o-mini: 0,15/0,60 USD por
  millón de tokens —, herramientas pedidas, error), por herramienta (argumentos,
  preview de salida de 500 caracteres, error, latencia) y por recuperación RAG (query
  y fuentes).
- **Langfuse:** `LangfuseTracer` mapea turno→trace (con pila para anidar
  main→subagente), llamada LLM→generation, herramienta/RAG→span. Contrato: **nunca
  lanza** — todo error del backend se degrada a `logger.warning`. El SDK se importa
  lazy solo si `OBSERVABILITY_PROVIDER=langfuse`.
- **Tests:** `tests/test_observability.py` y `tests/test_langfuse_tracer.py`
  (15 tests, 100 % offline con cliente falso inyectado).

### 4.8 Plugins auto-descubiertos

- `tools/discovery.py::discover_tools()` escanea `coding_agent/tools/plugins/`, instancia
  toda subclase concreta de `Tool` con constructor sin argumentos, respeta la allowlist
  `plugins.enabled` y **nunca** deja que un plugin roto tire abajo el agente (warning y
  skip). Plugin de muestra: `count_lines`. Colisión de nombre con una built-in →
  warning y skip en `build_registry`. Tests: `tests/test_discovery.py`.

### 4.9 Plan Mode (heredado del TP base)

- `/plan on` → antes de ejecutar, una llamada LLM con `tools=()` produce un plan
  numerado; el usuario aprueba/modifica/rechaza en un bucle de negociación; el rechazo
  queda registrado en el historial y no se ejecuta nada. Tests: `tests/test_planner.py`.

---

## 5. Componentes y clases clave

| Componente | Responsabilidad | Depende de | Entrada → Salida |
|---|---|---|---|
| `AgentHarness` (`agent/harness.py`) | Bucle interno: LLM ↔ herramientas con validación, aprobación, estado, trazas, bucles y compactación. Potencia al orquestador **y** a cada subagente. | `LLMClient`, `ToolRegistry`, `ConversationHistory`, `Guardrails`, `AgentPolicies`, `Supervisor`, `Planner`, `AgentIO`, `TaskState`, `Tracer`, `LoopDetector`, `ContextCompactor` | `run_turn(texto)` → texto final |
| `ConversationHistory` (`agent/conversation.py`) | Historial append-only de toda la sesión; única mutación permitida: `replace_span` (compactación, protege el system prompt). | `models` | mensajes tipados |
| `SubAgentRunner` + `SubAgentSpec` (`agent/subagent.py`) | Define los 5 subagentes (rol, misión, subset de herramientas, tope 15 iteraciones) y los ejecuta como harness frescos que comparten estado/políticas/tracer. | `AgentHarness`, `ToolRegistry.subset` | `run(agent, task)` → informe (str) |
| `DelegateTool` (`tools/delegate.py`) | Expone la delegación al LLM; el enum de agentes se genera dinámicamente del roster. `read_only=True` porque cada llamada interna del subagente se valida individualmente. | Protocol `SubAgentDispatch` | `{agent, task}` → `[X report] ...` |
| `Planner` (`agent/planner.py`) | Negociación de plan sin herramientas (aprobar/modificar/rechazar). | `LLMClient`, `AgentIO` | bool (ejecutar o no) |
| `Supervisor` (`agent/supervisor.py`) | Confirmación `[Y/n]` para herramientas mutantes; `required=True` (política) fuerza la pregunta siempre. | `AgentIO` | bool |
| `LoopDetector` (`agent/loop_detector.py`) | Fingerprint de (llamada, resultado); WARN en la 2.ª repetición, ABORT en la 4.ª; `abort_summary()` estructurado. | — | `LoopVerdict` |
| `ContextCompactor` (`agent/compaction.py`) | Resumir el tramo viejo del historial (>60 mensajes, conserva 12, corta solo en mensajes de usuario). | `LLMClient` | historial compactado in place |
| `ProjectMemory` (`agent/memory.py`) + `RememberTool` | Memoria JSON persistente: 7 categorías + últimas 10 sesiones; se inyecta al system prompt. | filesystem | `remember(cat, nota)`; `render()` |
| `TaskState` (`models/task_state.py`) | Estado mutable compartido: pedido original, progreso, informes, fuentes con origen, archivos modificados, observaciones. | — | `render()` / `to_json()` |
| `ToolRegistry` + `Tool` ABC (`tools/base.py`) | Contrato de herramienta (`name`, `description`, `parameters` JSON-schema, `read_only`, `execute → str` / `ToolError`) + lookup y `subset(names)`. | — | specs para el LLM |
| `VectorStore` (`rag/store.py`) | Persistencia JSON de chunks+vectores; búsqueda por coseno puro. | filesystem | `search(vector, k)` → `ScoredChunk` |
| `OpenAIEmbeddings` (`rag/embeddings.py`) | Embeddings vía httpx REST (sin SDK), batch, errores tipados. | `httpx` | `embed(textos)` → vectores |
| `OpenAIClient` (`llm/openai_client.py`) | Traducción Message/ToolSpec neutrales ↔ formato chat.completions; parsea `Usage`. | `openai` | `complete(...)` → `AssistantTurn` |
| `RetryingLLMClient` / `TracingLLMClient` | Decoradores: backoff exponencial de errores retryables / traza de cada intento. | `LLMClient`, `Tracer` | idem interfaz |
| `LangfuseTracer` (`observability/langfuse_tracer.py`) | Único importador (lazy) de `langfuse`; turnos→traces (pila para anidar), LLM→generations, tools/RAG→spans; jamás lanza. | `langfuse` (opcional) | efectos en el backend |
| `AgentPolicies` (`config/policies.py`) | Carga y aplica `agent.config.json`: deny por glob, deny/approval de comandos, workspace, allowlist de plugins. | filesystem | `validate(...)` / `approval_required(...)` |
| `build_app` (`cli/main.py`) | Composition root: crea e inyecta **todas** las dependencias; único lugar de cableado. | todo | `AgentApp` |
| `ConsoleIO` (`cli/console.py`) | Implementa `AgentIO`; todo `print`/`input` vive aquí; colores ANSI auto-desactivados sin TTY; previews de 200 caracteres. | terminal | I/O |

---

## 6. Modelo de datos

No hay base de datos: los datos viven en **dataclasses congeladas** en memoria y en
**tres archivos JSON** (memoria, índice RAG, y los dos archivos de configuración).

- **Mensajería (inmutable):** `Message(role, content, tool_calls?, tool_call_id?)` con
  `Role ∈ {system, user, assistant, tool}`; `AssistantTurn(text, tool_calls, usage)`;
  `ToolCall(id, name, arguments)`; `ToolResult(tool_call_id, content, is_error)`;
  `Usage(prompt_tokens, completion_tokens)`. La inmutabilidad garantiza que el
  historial solo crece de forma controlada.
- **Estado compartido (mutable, efímero por sesión):** `TaskState` con
  `original_request`, `progress[]`, `reports[]` (`SubAgentReport(agent, task, summary,
  success)`), `sources[]` (`SourceRecord(origin, reference, detail)` con
  `SourceOrigin ∈ {repo, memory, rag, web, inference}`), `files_modified[]`
  (deduplicado), `observations[]`.
- **Memoria persistente (`.agent/memory.json`):** `{"notes": {categoría: [nota,...]},
  "session_summaries": [texto,...]}` — verificado en la auditoría con una sesión real.
  Restricciones: categorías cerradas (7), notas deduplicadas, máx. 10 resúmenes.
- **Índice RAG (`rag_index.json`):** modelo de embeddings + lista de chunks
  `{text, source, index, vector}`; el `source` visible es `archivo.md#chunkN`.
- **Ciclo de vida:** historial y `TaskState` mueren con el proceso; memoria e índice
  RAG sobreviven; el índice se regenera con la ingesta cuando cambia el corpus.

```mermaid
erDiagram
    CONVERSATION_HISTORY ||--o{ MESSAGE : contiene
    MESSAGE ||--o{ TOOL_CALL : "pide (assistant)"
    TOOL_CALL ||--|| TOOL_RESULT : "se responde con"
    ASSISTANT_TURN ||--o| USAGE : "reporta tokens"
    TASK_STATE ||--o{ SUB_AGENT_REPORT : acumula
    TASK_STATE ||--o{ SOURCE_RECORD : acumula
    PROJECT_MEMORY ||--o{ NOTE : "notas por categoría"
    PROJECT_MEMORY ||--o{ SESSION_SUMMARY : "máx. 10"
    VECTOR_STORE ||--o{ CHUNK : persiste

    MESSAGE {
        enum role "system|user|assistant|tool"
        string content
    }
    TOOL_CALL {
        string id
        string name
        json arguments
    }
    TOOL_RESULT {
        string tool_call_id
        string content
        bool is_error
    }
    USAGE {
        int prompt_tokens
        int completion_tokens
    }
    SOURCE_RECORD {
        enum origin "repo|memory|rag|web|inference"
        string reference
        string detail
    }
    SUB_AGENT_REPORT {
        string agent
        string task
        string summary
        bool success
    }
    NOTE {
        enum category "architecture|key_files|dependencies|commands|conventions|decisions|bugs"
        string text
    }
    CHUNK {
        string text
        string source "archivo.md#chunkN"
        int index
        vector embedding
    }
```

---

## 7. Manejo de errores y seguridad

**Principio rector:** el bucle interno **nunca crashea** por una falla operativa.
Herramienta desconocida, bloqueo de política/guardrail, denegación del usuario,
`ToolError` y hasta excepciones inesperadas de una herramienta se convierten en
`ToolResult(is_error=True)` que el LLM ve (prefijado `ERROR:` en el historial) y puede
corregir en la siguiente iteración.

**Capas de defensa, en orden de ejecución por cada tool call:**

1. **Registry** — nombre desconocido → error.
2. **Guardrails** (`guardrails.json`, capa legacy del TP base) — directorios
   permitidos/bloqueados, archivos bloqueados, subcadenas de comandos bloqueadas; los
   paths se resuelven para atrapar `../`.
3. **Políticas** (`agent.config.json`, esquema del PDF) — deny de lectura para
   herramientas read-only y de escritura para mutantes (globs `**`), deny de comandos;
   escapar del `workspace` es violación. `PolicyViolation` hereda de
   `GuardrailViolation` y se captura **antes** (orden de `except` correcto).
4. **Supervisión humana** — `[Y/n]` para `write_file` y `run_command` (las únicas con
   `read_only=False`); `commands.require_approval` fuerza la pregunta incluso con
   `/supervise off`; la denegación produce "Denied by the user. Do not retry the same
   action."
5. **Límites de runtime** — tope de iteraciones (30 orquestador / 15 subagente),
   timeout de comandos (60 s), truncado de salidas (10.000 caracteres para comandos,
   50.000 para lectura de archivos), detector de bucles.

**Otras protecciones:** errores LLM reintentados solo si son transitorios (red, rate
limit, 5xx) y con backoff; `KeyboardInterrupt` cancela el turno, no el programa; el
tracer tiene contrato "nunca lanza"; los secretos viven en `.env` (gitignoreado, con
`.env.example` como plantilla) y `agent.config.json` niega leer `.env`, `**/*.pem` y
`secrets/**`, y escribir `.github/**`, `guardrails.json` y el propio
`agent.config.json` (el agente no puede autoexpandir sus permisos).

**Riesgos conocidos:** no hay autenticación/autorización (agente local mono-usuario);
`run_command` ejecuta shell real — la mitigación es supervisión + deny-list, no un
sandbox; el deny de comandos es por subcadena (evitable con ofuscación); ver §14.

---

## 8. Tests

**Estrategia.** Tests de integración del núcleo con **fakes guionados** en lugar de
mocks de red: `FakeLLMClient` (devuelve `AssistantTurn`s predefinidos y graba los
requests), `FakeIO` (respuestas de confirmación guionadas, graba lo mostrado),
`FakeTracer`, `FakeEmbeddings` (determinístico, bolsa de palabras con crc32, 32
dimensiones), `EchoTool`, `FakeSearchProvider` y el builder `make_harness()` — todos en
`tests/conftest.py`. **Ningún test necesita red ni API key.** El `LangfuseTracer` se
testea inyectando un cliente falso por constructor o un módulo `langfuse` falso en
`sys.modules` (el SDK real ni siquiera está instalado y la suite pasa).

**Resultado de la auditoría:** `py -3.13 -m pytest tests/ -q` → **161 passed** (~6 s),
dos veces (antes y después de la corrección del import circular). Cero fallos.

**Distribución real (por archivo):** harness 10, guardrails 12, policies 15,
subagents 10, task_state 6, memory 9, rag 13, loop_detector 11, compaction 7,
observability 8, langfuse_tracer 15, discovery 13, file_tools 12, run_command 5,
web_search 5, planner 7, llm_retry 3.

**Comportamientos cubiertos:** turnos multi-herramienta y realimentación de errores,
persistencia del historial, supervisión (aprobar/denegar), plan mode
(aprobar/modificar/rechazar), guardrails + políticas (incluido `require_approval` con
supervisión off, integrado al harness), reintentos, delegación end-to-end, estado
compartido, memoria (dedupe, corrupción, tope de sesiones), RAG (solapamiento
verificado posicionalmente, ranking por similitud, errores accionables), nudge y aborto
de bucles dentro del harness, compactación sin romper pares tool-call/result, tracing
de intentos exitosos y fallidos, descubrimiento de plugins y allowlist.

**Casos no cubiertos por tests automáticos:** el `OpenAIClient` real contra la API (se
valida con las corridas de evidencia y el smoke manual), el `ConsoleIO` interactivo
real, y el backend Langfuse real (cubierto por fakes + screenshots).

**Por qué justifican la calidad:** los 54 tests del TP base siguen pasando sin
modificaciones (compatibilidad hacia atrás real), y cada requisito del TP Final tiene
tests dedicados que ejercitan el harness completo, no unidades aisladas.

---

## 9. Configuración y ejecución

**Requisitos:** Python 3.12+ (desarrollado y auditado con 3.13). **Atención:** el
`venv/` del repo contiene un Python 3.9 roto — no usarlo; en Windows usar `py -3.13`.

```bash
pip install -r requirements.txt   # openai, httpx, python-dotenv, pytest (+ langfuse opcional)
cp .env.example .env              # completar OPENAI_API_KEY (obligatoria)

py -3.13 -m coding_agent.rag.ingest docs_corpus/laravel   # construir el índice RAG (una vez)
py -3.13 -m coding_agent.cli.main                          # ejecutar el agente
py -3.13 -m coding_agent.cli.main --verbose --config agent.config.json --guardrails guardrails.json
py -3.13 -m pytest tests/ -q                               # 161 tests, sin red
```

**Variables de entorno** (leídas por `Settings.from_env()` vía `.env`; las variables
reales del entorno ganan): `OPENAI_API_KEY` (**obligatoria**), `TAVILY_API_KEY`
(habilita `web_search`), `LLM_PROVIDER`/`OPENAI_MODEL` (default `openai`/`gpt-4o-mini`),
`EMBEDDINGS_MODEL` (`text-embedding-3-small`), `RAG_STORE_PATH` (`rag_index.json`),
`AGENT_MEMORY_FILE` (`.agent/memory.json`), `COMMAND_TIMEOUT_SECONDS` (60),
`MAX_TOOL_ITERATIONS` (30), `LLM_MAX_RETRIES` (3), `COMPACT_AFTER_MESSAGES` (60),
`AGENT_LOG_FILE` (`agent.log`), `OBSERVABILITY_PROVIDER` (`none`|`langfuse`) y, para
Langfuse, `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST`
(`LANGFUSE_BASE_URL` se acepta como alias; UE por defecto, US:
`https://us.cloud.langfuse.com`).

**Dependencias externas:** API de OpenAI (chat + embeddings), Tavily (opcional),
Langfuse (opcional). Sin ninguna de las opcionales el agente degrada con mensajes
claros ("not configured"), nunca crashea.

**Errores comunes al levantar:**

- `OPENAI_API_KEY is not set` → falta el `.env` (mensaje indica copiar el ejemplo).
- `ImportError: cannot import name 'StrEnum'` → se usó el `venv/` roto (Python 3.9).
- `rag_search` responde "index not found... run python -m coding_agent.rag.ingest" →
  falta la ingesta.
- `OBSERVABILITY_PROVIDER=langfuse` sin claves → `SettingsError` explícito al arrancar;
  además requiere `pip install langfuse` (import lazy: solo si se activa).
- Sin `agent.config.json`/`guardrails.json` → warning y modo permisivo (no crashea).

---

## 10. Decisiones técnicas

| Decisión | Problema | Alternativa considerada | Por qué así | Trade-off |
|---|---|---|---|---|
| Harness propio, sin frameworks | Consigna lo exige | LangChain/CrewAI (prohibidos) | Control total, transparencia para defensa | Más código propio que mantener |
| `delegate` como herramienta (delegación decidida por el LLM) | Cómo orquestar subagentes | Pipeline fijo programático | El LLM decide cuándo y a quién delegar con contexto; encaja en el mecanismo de tools existente sin tocar el harness | Menos determinismo; mitigado con misiones y subsets de herramientas |
| Subagentes = mismo `AgentHarness` con registry recortado | Evitar un segundo motor | Clase SubAgent aparte | Cero duplicación; toda mejora del harness aplica a todos | El harness gana parámetros opcionales |
| `TaskState` en `models/` + Protocols en `tools/` | `tools/` no puede importar `agent/` | Import directo (ciclo) | Mantiene la dirección de dependencias limpia | Un Protocol extra por herramienta que colabora |
| Vector store JSON + coseno en Python puro | Persistir embeddings | FAISS/Chroma/numpy | Cero dependencias nuevas; 692 chunks se buscan en milisegundos; formato inspeccionable | No escala a corpus masivos (búsqueda O(n)) |
| Embeddings por httpx REST | Usar embeddings sin romper la cuarentena del SDK | Usar el SDK `openai` en `rag/` | Preserva la invariante "solo `openai_client.py` importa openai" | Mantener el contrato REST a mano |
| Config de políticas en JSON | El PDF muestra ese esquema | YAML (PyYAML) | Sin dependencia nueva; stdlib | JSON no admite comentarios |
| `require_approval` le gana a `/supervise off` | ¿Quién manda? | Que gane el toggle | La política escrita es un contrato más fuerte que un toggle de sesión | Puede sorprender al usuario (documentado) |
| Nudge del loop detector después del lote completo | Inyectar un aviso a mitad de lote rompe el emparejamiento tool-call/result de OpenAI | Insertarlo inmediatamente | Historial siempre válido para la API | El aviso llega una iteración "tarde" |
| Compactar solo en fronteras de mensaje de usuario | No separar un tool request de sus resultados | Cortar por cantidad exacta | Correctitud del historial garantizada | Compactación menos agresiva |
| Tracing **dentro** del retry | ¿Se trazan los intentos fallidos? | Tracing por fuera (solo el resultado final) | Cada intento queda registrado con su error y latencia | Un decorador más en la cadena |
| Tracer con contrato "nunca lanza" + import lazy de langfuse | La observabilidad no puede tumbar al agente | Dejar propagar y capturar en el harness | Falla del backend = warning en el log, turno intacto; `langfuse` queda opcional | Errores de observabilidad solo visibles en logs |
| Costo estimado por tabla local de precios | La API no devuelve costo | Consultar precios online | Determinístico y offline | La tabla puede quedar desactualizada |
| Memoria = notas categorizadas + resumen LLM al salir | Qué persistir entre sesiones | Guardar transcripciones completas | Barato, legible, cabe en el system prompt | La riqueza depende de la calidad del resumen |
| **Mejoras posibles** | — | — | — | ver §14 |

---

## 11. Preguntas posibles de defensa

### Básicas

- **¿Qué es el "harness"?** El bucle de orquestación que conecta el LLM con las
  herramientas: `AgentHarness.run_turn` llama al LLM, ejecuta las tool calls que este
  pida (validadas y aprobadas), realimenta los resultados y repite hasta que el modelo
  responde sin herramientas (o se agotan 30 iteraciones).
- **¿Cuáles son los dos bucles y cómo se comunican?** El externo
  (`cli/main.py::run_conversation_loop`) lee input y muestra respuestas; el interno
  (`run_turn`) resuelve un turno. Son independientes: la única conexión es la llamada
  `run_turn()`; el historial persiste entre turnos.
- **¿Cómo sabe el LLM qué herramientas existen?** El registry genera las `ToolSpec`
  (nombre, descripción, JSON-schema de parámetros) que se envían en cada request; el
  modelo responde con `tool_calls` estructuradas.
- **¿Qué subagentes hay y qué hace cada uno?** explorer (entiende el repo), researcher
  (RAG primero, web como fallback, cita fuentes), implementer (propone/aplica cambios),
  tester (corre verificaciones), reviewer (revisa el diff contra el pedido). Cada uno
  con solo las herramientas de su rol y tope de 15 iteraciones.
- **¿Dónde se guarda la memoria y qué contiene?** `.agent/memory.json`: notas en 7
  categorías cerradas + resúmenes de las últimas 10 sesiones; se inyecta al system
  prompt al arrancar.

### Intermedias

- **¿Qué pasa exactamente cuando una herramienta falla?** Nunca se propaga la
  excepción: `_execute_call` la convierte en `ToolResult(is_error=True)`, se muestra,
  se traza, queda como observación en `TaskState` y el LLM la ve como `ERROR: ...` para
  corregir el rumbo.
- **¿Cómo funciona la delegación por dentro?** `delegate` llama a
  `SubAgentRunner.run`: historial nuevo con prompt de misión, `registry.subset(...)`,
  mismo `TaskState`/políticas/supervisor/tracer, planner off, `LoopDetector` propio; el
  informe vuelve como resultado de la herramienta y se acumula en `state.reports`.
- **¿Por qué `delegate` y `remember` son `read_only=True` si "hacen cosas"?**
  `delegate` no muta nada por sí mismo — cada llamada interna del subagente pasa
  individualmente por políticas y supervisión; `remember` solo escribe el archivo de
  memoria del propio agente, no el proyecto. Las únicas mutantes son `write_file` y
  `run_command`.
- **¿Cómo se etiqueta el origen de la información?** El system prompt exige etiquetas
  `[repo]/[memory]/[rag]/[web]/[inference]`; además `rag_search` y `web_search`
  registran `SourceRecord`s tipados en `TaskState` (visible con `/state`).
- **¿Qué hace la ingesta RAG?** Divide cada documento por párrafos hasta 1.500
  caracteres con 200 de solapamiento, embebe por lotes de 64 vía REST y guarda
  `rag_index.json` con el nombre del modelo; la búsqueda es coseno puro sobre los 692
  vectores.
- **¿Cómo se detecta un bucle?** Fingerprint de herramienta + argumentos ordenados +
  resultado; a la 2.ª repetición idéntica se inyecta un mensaje pidiendo cambiar de
  estrategia (después del lote completo, para no romper el protocolo de mensajes); a la
  4.ª se aborta el turno con un resumen "qué intenté / qué falta".

### Avanzadas

- **¿Por qué el nudge se inyecta después del lote y no inmediatamente?** OpenAI exige
  que cada mensaje assistant con `tool_calls` esté seguido por los resultados de *todas*
  esas llamadas; meter un mensaje de usuario en el medio rompería el request. Por eso
  `_run_tool_batch` agrega todos los resultados y recién entonces el nudge.
- **¿Cómo compacta el historial sin corromperlo?** Elige el índice de corte retrocediendo
  hasta un mensaje de rol USER (nunca entre un assistant-con-tools y sus resultados),
  resume ese tramo con una llamada sin herramientas y lo reemplaza con `replace_span`
  (que valida `start ≥ 1`, protegiendo el system prompt). Conserva los 12 más recientes.
- **¿Por qué el tracing está dentro del retry y no al revés?**
  `RetryingLLMClient(TracingLLMClient(OpenAIClient))`: así cada intento — incluidos los
  que fallan y se reintentan — genera su registro con error y latencia. Al revés solo
  se vería el resultado final.
- **¿Cómo mapea `LangfuseTracer` los eventos?** Turno → trace (una **pila** de traces
  permite anidar main → subagente: los eventos van al trace más interno), llamada LLM →
  generation (tokens, costo, nivel ERROR si falló), herramienta y retrieval → spans.
  Contrato: ningún método lanza; errores del backend → `logger.warning`.
- **¿Cómo funciona el traductor de globs de las políticas?** `**/` → `(?:.*/)?`, `**` →
  `.*`, `*` → `[^/]*`, `?` → `[^/]`; los patrones sin `/` también matchean el nombre de
  archivo suelto; los paths se resuelven contra el workspace y salir de él es violación.
- **¿Qué garantiza que un plugin roto no tumbe el agente?** `discover_tools` envuelve
  import e instanciación por módulo: excepción → warning y skip; constructor con
  argumentos → skip; nombre duplicado → skip; colisión con una built-in → warning en
  `build_registry`.

### Críticas / de diseño

- **¿Un subagente puede delegar a otro? ¿Por qué no?** No: `delegate` no está en ningún
  `tool_names` de los specs. Evita recursión/explosión de costos y mantiene una
  jerarquía de un nivel, suficiente para el caso de uso.
- **¿Qué impide que el agente se otorgue más permisos?** `agent.config.json` está en su
  propia write-deny (junto con `guardrails.json` y `.github/**`), y las políticas se
  cargan una sola vez al arrancar.
- **¿Por qué no hay paralelismo entre subagentes?** La ejecución es síncrona y
  secuencial por diseño: historial y `TaskState` no son thread-safe y la consigna no lo
  requiere. Paralelizar exigiría aislar estado o sincronizarlo (mejora futura).
- **¿Qué pasa si dos herramientas se llaman igual?** `ToolRegistry.register` lanza
  `ValueError`; para plugins, el composition root lo captura y avisa — la built-in gana.
- **¿El detector de bucles puede dar falsos positivos?** Solo si herramienta,
  argumentos *y* resultado son idénticos; una lectura repetida del mismo archivo sin
  cambios es exactamente el caso que se quiere frenar. El primer nivel es solo un aviso,
  no un corte.
- **¿Qué encontró la auditoría final?** Un import circular latente entre
  `coding_agent.llm` y `coding_agent.observability`: importar `observability` (o
  `tools.rag_search`) antes que `llm` fallaba, porque `llm/factory.py` importaba
  `TracingLLMClient` a nivel de módulo mientras `observability/__init__` importaba
  `llm.base`. Se corrigió difiriendo ese import al cuerpo de la función (y `Tracer` a
  `TYPE_CHECKING`); la suite completa se re-ejecutó: 161 pasando. También se corrigieron
  dos errores de documentación (README decía que `remember`/`delegate` pedían
  confirmación; el banner de CLAUDE.md estaba desactualizado).

---

## 12. Conceptos teóricos para estudiar

| Concepto | Definición breve | Dónde aparece | Posible pregunta |
|---|---|---|---|
| **Agente LLM / tool use (function calling)** | El modelo emite llamadas estructuradas a funciones descritas por JSON-schema; el runtime las ejecuta y realimenta | `ToolSpec`/`ToolCall`, `OpenAIClient`, harness | ¿Cómo viaja una tool call desde el modelo hasta `execute()`? |
| **Agentic loop** | Iterar LLM→herramientas→LLM hasta respuesta final, con tope | `run_turn` (30/15 iteraciones) | ¿Por qué hace falta un tope de iteraciones? |
| **Orquestación multiagente** | Descomponer la tarea en roles especializados con contexto y permisos propios | `SubAgentRunner`, `delegate` | ¿Qué comparte y qué no comparte un subagente? |
| **RAG** | Recuperar fragmentos relevantes de un corpus (por similitud de embeddings) e inyectarlos como contexto citable | paquete `rag/`, `rag_search` | ¿Por qué RAG en vez de meter toda la doc en el prompt? (costo/contexto/actualidad + fuentes citables) |
| **Embeddings y similitud coseno** | Vectores densos que representan significado; coseno mide cercanía semántica | `OpenAIEmbeddings`, `VectorStore.search` | ¿Por qué coseno y no distancia euclídea? (magnitud irrelevante, dirección semántica) |
| **Chunking con solapamiento** | Partir documentos en fragmentos con bordes repetidos para no cortar ideas | `chunk_text` (1500/200) | ¿Qué pasa sin solapamiento? |
| **Inversión de dependencias (DIP)** | El núcleo define interfaces; los detalles las implementan | `agent/` vs `llm/`/`cli/`/`observability/` | ¿Por qué `agent/` no importa `openai`? |
| **Composition root / DI** | Un único lugar construye e inyecta todo el grafo de objetos | `build_app` | ¿Qué hay que tocar para agregar una herramienta? (solo `build_registry` — o nada, si es plugin) |
| **Decorator** | Envolver una interfaz agregando comportamiento sin modificarla | `RetryingLLMClient`, `TracingLLMClient` | ¿Por qué importa el orden de los decoradores? |
| **Null Object** | Implementación inerte que evita `if x is not None` por todos lados | `NullTracer`, `NullEmbeddings`, `NullSearchProvider` | ¿Qué pasa sin TAVILY_API_KEY? |
| **Protocol (structural typing)** | Contrato por forma, sin herencia, útil para romper ciclos de imports | `SubAgentDispatch`, `Questioner`, `MemoryStore` | ¿Por qué `tools/delegate.py` no importa `SubAgentRunner`? |
| **Backoff exponencial** | Reintentos con espera creciente (1s, 2s, 4s…) solo ante fallas transitorias | `RetryingLLMClient` | ¿Qué errores NO se reintentan? (los no-retryables, p. ej. 401) |
| **Ventana de contexto / compactación** | El historial crece; se resume lo viejo para no degradar ni encarecer | `ContextCompactor` | ¿Dónde es seguro cortar el historial y por qué? |
| **Observabilidad de LLMs** | Trazas, tokens, costo y latencia por llamada para depurar y controlar gasto | `observability/`, Langfuse | ¿Cómo calculan el costo? (tabla local × Usage) |
| **Guardrails / políticas declarativas** | Restricciones externas al modelo, aplicadas por el runtime antes de ejecutar | `Guardrails`, `AgentPolicies` | ¿Diferencia entre pedirle al prompt que no borre archivos y bloquearlo por política? (el prompt es una sugerencia; la política es código que se ejecuta siempre) |
| **Human-in-the-loop** | Puntos de aprobación humana en acciones riesgosas | `Supervisor`, plan mode, `ask_user`, `require_approval` | ¿Cuándo pregunta aunque la supervisión esté off? |
| **Testing con fakes guionados** | Dobles de prueba deterministas en lugar de red/mocks frágiles | `tests/conftest.py` | ¿Cómo testean el harness sin API key? |

---

## 13. Happy path y escenarios alternativos

**Happy path principal (run 3, real):** el usuario pide analizar
`./HealthApi-AlbertoPizzi` → el orquestador delega en `explorer` (lista y lee
`composer.json`, estructura DDD `src/<Context>/{App,Domain}`) → delega en `researcher`
(6 consultas `rag_search`, respuestas con `[source: routing.md#chunk1 | relevance:
0.63]`, etc.) → sintetiza un informe de 4 secciones (arquitectura, dependencias,
riesgos, comandos) con fuentes → al salir, el resumen queda en memoria → en una sesión
nueva (run 4) el agente responde desde `[memory]` en 1 iteración, sin herramientas.

**Entradas inválidas y casos límite (comportamiento verificado):**

- Comando `/xyz` desconocido → "Unknown command — type /help"; línea vacía → se ignora.
- Herramienta inexistente pedida por el LLM → error realimentado, el turno sigue
  (test `test_error_tool_calls_are_recorded_as_errors`).
- Archivo inexistente → `ToolError: File not found` (visto en vivo en run 5).
- Categoría de memoria inválida → `ToolError: Unknown memory category`.
- Índice RAG ausente → error con la instrucción exacta de ingesta.
- Pregunta de `ask_user` sin respuesta → "The user did not answer...".
- `top_k` fuera de 1–10 → error de validación de la herramienta.

**Fallos esperables y recuperación:**

- Rate limit / 5xx / red → hasta 3 intentos con backoff; si persiste, error legible en
  el CLI y la conversación sigue (documentado también en la retrospectiva del TP base:
  un 401 real no mató la sesión).
- Bucle de repeticiones → nudge a la 2.ª, aborto explicativo a la 4.ª (run 5: el
  implementer dejó de reintentar un path inexistente y listó el directorio).
- Evidencia insuficiente → `ask_user` y enumeración de qué información falta (run 5).
- Bloqueo por política/guardrail → "Blocked by policy/guardrails: ..." y el agente
  busca otra vía.
- Denegación humana → "Denied by the user. Do not retry the same action."
- Turno colgado → `Ctrl+C` cancela el turno, no el programa; tope de 30 iteraciones
  como red final.
- Plugin roto o backend de observabilidad caído → warning y el agente sigue.

---

## 14. Limitaciones y mejoras futuras

**Limitaciones actuales (verificadas):**

- Vector store en JSON con búsqueda lineal O(n): perfecto para 692 chunks, inviable
  para corpus de cientos de miles.
- Ejecución estrictamente secuencial; no hay paralelismo entre subagentes.
- Un solo proveedor LLM implementado (`openai`) y un solo backend de observabilidad
  real (Langfuse), aunque ambos están detrás de ABCs con factory listos para extender.
- Los subagentes no pueden delegar entre sí (jerarquía de un nivel, por diseño).
- La tabla de precios (`pricing.py`) es estática y puede desactualizarse.
- La memoria crece solo por dedupe y tope de 10 resúmenes; no hay olvido selectivo ni
  búsqueda semántica sobre ella.
- El corpus RAG es una copia estática de la documentación de Laravel (28 archivos).

**Deuda técnica:**

- El `venv/` del repo es un Python 3.9 roto que se decidió no tocar (se usa `py -3.13`);
  lo correcto sería recrearlo.
- No hay linter ni type-checker configurados (no existen configs de ruff/mypy); el
  tipado fuerte es por convención y solo lo verifican los tests.
- `Guardrails` (TP base) y `AgentPolicies` (TP Final) coexisten como dos capas
  separadas; podrían unificarse.

**Cambios necesarios para producción:** sandbox real para `run_command` (contenedor),
autenticación/multiusuario si dejara de ser local, límites de presupuesto (cortar por
costo acumulado usando el `Usage` ya disponible), vector store real (pgvector/FAISS),
rotación/secreto seguro de claves, CI que ejecute la suite.

**Riesgos de escalabilidad/seguridad:** deny de comandos por subcadena (evadible con
ofuscación — la defensa real es la supervisión humana); el historial de un turno muy
largo se compacta pero el costo por turno sigue creciendo con herramientas verbosas;
inyección de prompt vía contenido de archivos leídos (mitigada por políticas y
supervisión, no eliminada).

**Mejoras posibles:** segundo proveedor LLM (la ABC ya lo permite), paralelismo de
subagentes con estado particionado, memoria con embeddings (reutilizando `rag/`),
re-ranking de resultados RAG, presupuesto de costo por sesión, y un modo no interactivo
(batch) para CI.

---

## Apéndice — Estado de verificación (auditoría 2026-07-15)

**Verificado ejecutando:** suite completa (161 passed, dos corridas), arranque real del
CLI con los 10 tools y comandos `/status`, `/state`, `/memory`, `/tools`, ingesta RAG
real (28 archivos → 692 chunks), consulta `rag_search` real con fuentes, un turno LLM
real de punta a punta con resumen de sesión persistido (y limpiado después de la
prueba), descubrimiento del plugin `count_lines`, y los imports en ambos órdenes tras
la corrección del ciclo.

**No verificado en esta auditoría (y por qué):** envío real de trazas a Langfuse (el
SDK no está instalado en el entorno local; se valida offline con 15 tests con cliente
falso y con los screenshots de run 3 en `examples/screenshots/`); re-ejecución de las
corridas 3–5 (el clon de HealthApi no está en esta máquina — los transcripts
committeados son la evidencia); comportamiento con modelos distintos de `gpt-4o-mini`.
