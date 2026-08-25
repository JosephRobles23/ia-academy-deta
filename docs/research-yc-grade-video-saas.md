# Veredicto y arquitectura propuesta para un SaaS agéntico de video a nivel YC

**Fecha del research:** 24 de agosto de 2026  
**Alcance:** producto web multi-tenant para ideación, generación, edición, aprobación y render de videos; evolución o destilación de OpenMontage.  
**Método:** documentación oficial, repositorios originales y fuentes primarias. Las estrellas son una fotografía aproximada de GitHub en esta fecha: muestran atención, no seguridad, calidad, ajuste al producto ni capacidad de operar un SaaS.

## Resumen ejecutivo

La arquitectura anterior tiene una base sensata —monorepo, Next.js, FastAPI, PostgreSQL, arquitectura hexagonal, proveedores intercambiables y artefactos versionados—, pero todavía es una **arquitectura de plataforma**, no una arquitectura de producto de video excelente.

Como juez, la calificaría con **6.8/10**. No falla por elegir malas tecnologías; falla porque deja sin dueño explícito las tres cosas que determinan si el producto gana:

1. un modelo editable común entre agente, canvas y render final;
2. un sistema medible de calidad audiovisual y continuidad;
3. una ejecución durable capaz de sobrevivir esperas humanas, reintentos, despliegues y proveedores lentos.

La propuesta superior es un **modular monolith con dos planos claramente separados**:

- **Control plane:** dominio, permisos, versiones, aprobaciones, costos y políticas en FastAPI + PostgreSQL.
- **Media plane:** generación y render asíncronos mediante Temporal, workers aislados, Remotion y adaptadores de proveedores.

El centro no debe ser OpenMontage, LangChain, Hermes, Temporal ni Remotion. Debe ser un contrato propio, versionado y renderer-agnostic llamado aquí **`SceneDocument`**, acompañado por un protocolo de comandos **`SceneCommand`**. La web, el agente y los renderers consumen esa misma semántica.

Elección recomendada:

- **Next.js + React + shadcn/ui/Radix** para el producto web.
- **Canvas propio sobre PixiJS** o un spike controlado de OpenVideo para interacción; Remotion Player para preview de fidelidad y **Remotion licenciado** para render determinista.
- **FastAPI + Pydantic + SQLAlchemy 2 + Alembic** como único dueño del modelo transaccional.
- **Temporal Cloud** para el pipeline durable; Hatchet es el único challenger que merece un spike.
- **PydanticAI** como adapter agéntico tipado; no LangChain por defecto.
- **Hermes Agent** como referencia de UX, skills y memoria procedural, no como runtime SaaS.
- **GCP:** Cloud Run, Cloud SQL PostgreSQL, GCS, Secret Manager, Pub/Sub mediante transactional outbox, BigQuery y Cloud Logging/Trace; Modal permanece como media compute especializado para Helios.
- **OpenTelemetry + Langfuse** para trazas/evals del agente y una suite propia de video basada parcialmente en VBench.
- **Vitest + pytest + Playwright**, tests de replay de workflows, golden frames y evals audiovisuales.

La recomendación empresarial es **greenfield core + adapter de compatibilidad con OpenMontage**, no un fork profundo, salvo que exista una licencia comercial y una ventaja demostrable en mantenerlo.

---

## 1. Fallo del jurado sobre la arquitectura anterior

### Scorecard

| Criterio | Peso | Arquitectura anterior | Propuesta revisada | Fallo |
|---|---:|---:|---:|---|
| Calidad de generación del video | 25% | 5.5/10 | 8.8/10 | Faltaban continuidad, best-of-N, evaluación y un quality gate verificable |
| UX moderna y amigable | 20% | 6.5/10 | 8.7/10 | “Chat + editor” era correcto pero insuficiente como interacción de producto |
| Escalabilidad | 15% | 7.0/10 | 8.8/10 | Buenos servicios GCP, pero no había una autoridad durable inequívoca |
| Robustez | 15% | 6.5/10 | 9.0/10 | Faltaban idempotencia, outbox, compensaciones, hashes y replay |
| Buenas prácticas de desarrollo | 10% | 8.0/10 | 9.0/10 | La base hexagonal y el testing eran buenos; faltaban enforcement y test de contratos |
| Patrones y modularidad | 10% | 7.5/10 | 9.0/10 | Buenos ports, pero riesgo de frameworks compitiendo por el estado |
| Diseño de sistemas | 5% | 7.0/10 | 8.8/10 | Faltaban separación control/media plane y estrategia explícita de consistencia |
| **Total ponderado** | **100%** | **6.8/10** | **8.9/10 de diseño objetivo** | La ejecución real debe demostrar el segundo puntaje |

### Calidad de video: culpable de asumir que un buen modelo produce un buen producto

Un video profesional no es una suma de llamadas a modelos. Depende de:

- claridad narrativa y ritmo;
- continuidad de personas, productos, paleta y dirección de arte;
- sincronía entre voz, subtítulos, música y visuales;
- layout, tipografía y safe areas deterministas;
- selección entre varias alternativas;
- controles técnicos antes del render final.

La propuesta anterior enrutaba proveedores, pero no cerraba el loop entre generación, evaluación, edición y aprendizaje. Añadir Veo, Helios o el modelo más reciente mejora un shot; no garantiza un video coherente de diez minutos.

### UX: culpable de diseñar pantallas antes que el bucle creativo

La experiencia no debe parecer “Backlot con un chat añadido”. El bucle principal es:

```text
intención → propuesta visible → ajuste directo o conversacional
          → comparación → aprobación → propagación controlada
```

El usuario debe poder señalar un objeto o rango temporal, decir qué está mal, ver alternativas lado a lado y conocer el efecto en guion, duración y costo antes de aplicar un cambio. La aprobación debe vivir en contexto, no en una página administrativa separada.

### Escalabilidad y robustez: absuelta parcialmente

Cloud Run, Cloud SQL, GCS y providers detrás de ports son buenas decisiones. El problema era usar potencialmente PostgreSQL, LangGraph y otro workflow engine como tres historias de ejecución. Un SaaS de generación necesita una única respuesta a: “¿qué paso debe ocurrir ahora después de un deploy, un timeout y dos días esperando aprobación?”.

### Patrones: buena intención, frontera incompleta

La arquitectura hexagonal es adecuada si protege el dominio de SDKs externos. Se vuelve ceremonial si las entidades terminan importando conceptos de LangGraph, Temporal, Vertex, Prisma o Remotion. La propuesta revisada establece autoridades explícitas:

- PostgreSQL: verdad del negocio.
- Temporal: verdad de ejecución.
- GCS: verdad de los blobs.
- `SceneDocument`: verdad creativa editable.
- Agente: propone decisiones; nunca es autoridad.

---

## 2. Landscape tecnológico

## 2.1 Editores, canvas y render

| Proyecto | Engagement aprox. | Lo valioso | Riesgo / licencia | Decisión |
|---|---:|---|---|---|
| [Remotion](https://github.com/remotion-dev/remotion) | 56.9k ⭐, 4.3k forks, 35k+ commits | Render React determinista, Player, ecosistema maduro y excelente composición programática | Source-available/comercial: productos automatizados pagan por render y Editor Starter es parte de Enterprise; [pricing oficial](https://www.remotion.dev/) | **Sí**, como renderer y preview de fidelidad, presupuestando licencia |
| [OpenCut](https://github.com/OpenCut-app/OpenCut) | 85.7k ⭐, 8.5k forks | MIT; visión de editor API, plugins, Rust core, MCP y headless | El repositorio declara que se está reescribiendo, no acepta aún contribuciones y remite al classic para uso actual | **Estudiar, no basar el MVP**; estrellas no equivalen a API estable |
| [OpenVideo / React Video Editor](https://github.com/openvideodev/react-video-editor) | 1.8k ⭐, 414 forks, solo ~34 commits en el starter | Core command-driven, timeline en microsegundos, PixiJS, WebCodecs, canvas moderno; su [documentación](https://docs.openvideo.dev/core/00-getting-started) está muy alineada con edición agéntica | Licencia comercial requerida para organizaciones de más de tres personas; menor historial y bus factor desconocido | **Spike serio de 2 semanas**, no dependencia irreversible |
| [tldraw](https://github.com/tldraw/tldraw) | ~47k ⭐, 3.3k forks | Canvas y direct manipulation excelentes | Es whiteboard, no timeline; el SDK requiere [licencia comercial en producción](https://tldraw.dev/community/license) | Inspiración/prototipo, **no motor de video** |
| [Yjs](https://github.com/yjs/yjs) | 22.7k ⭐, 796 forks | CRDT, offline, snapshots, undo/redo, cursores y transporte agnóstico; MIT | Orden y semántica temporal colaborativa siguen siendo responsabilidad del producto | Preparar IDs/ops compatibles; **deferir realtime multiuser** hasta validarlo |
| [Mediabunny](https://github.com/Vanilagy/mediabunny) | 7.0k ⭐, 290 forks | Toolkit TypeScript/WebCodecs para leer, convertir y transmitir media, precisión de microsegundos | MPL-2.0; WebCodecs y diferencias de navegador | **Sí** para metadata, thumbnails, waveform, proxies y fast preview; no como único render canónico |
| [Konva](https://github.com/konvajs/konva) | proyecto maduro, 4k+ commits | Direct manipulation 2D, transforms y React binding; MIT | Es un primitive: timeline, texto rico, video y paridad de render se construyen encima | Alternativa si PixiJS/OpenVideo no supera el spike |

### Decisión de editor

No conviene forkar un editor completo solo porque luce terminado. El editor es una de las principales ventajas del producto y debe controlar su modelo de documento.

Recomiendo:

1. diseñar primero `SceneDocument` y `SceneCommand`;
2. comprar/licenciar Remotion para render y preview de fidelidad;
3. ejecutar un spike comparativo **OpenVideo vs. PixiJS propio** con cinco tareas reales;
4. reutilizar únicamente los primitives que superen el benchmark.

Los cinco casos del spike:

- mover/redimensionar texto con snap y keyboard nudging;
- editar tipografía y wrap sin drift entre preview y render;
- trim/split de audio y ajuste de duración de escena;
- undo/redo de un patch del agente mezclado con edición humana;
- proyecto de 10 minutos con 100+ elementos manteniendo interacción fluida.

OpenCut debe usarse como catálogo de decisiones e interacción, no como fundamento todavía. Su propia página dice que el core está en reescritura y que el classic es el usable hoy.

## 2.2 Orquestación durable

| Proyecto | Engagement aprox. | Fortalezas | Riesgos | Juicio |
|---|---:|---|---|---|
| [Temporal](https://github.com/temporalio/temporal) | 21.7k ⭐, 171 releases | Workflows largos, signals, retries, child workflows, versioning y SDK Python/TS; MIT | Curva de aprendizaje y disciplina de determinismo | **Ganador para el pipeline canónico** |
| [Hatchet](https://github.com/hatchet-dev/hatchet) | 7.2k ⭐ | Queue + DAG + durable tasks, Python/TS, fairness y rate limits; MIT | Menor madurez e historial que Temporal | **Challenger pragmático** para un spike |
| [Restate](https://github.com/restatedev/restate) | 3.9k ⭐ | Durable promises, timers, virtual objects y external events ideales para HITL | BSL 1.1 y menor madurez | Interesante, no primera elección |
| [Trigger.dev](https://github.com/triggerdotdev/trigger.dev) | 15.1k ⭐ | DX TypeScript, tareas largas y realtime | Introduce un segundo plano TS en un core Python | No junto a Temporal |
| [Inngest](https://github.com/inngest/inngest) | 5.4k ⭐ | Buen DX serverless, wait-for-event y flow control | Licencia de servidor y ejecución HTTP por steps | No justifica fragmentar el stack |

**Temporal Cloud** es la elección robusta. El pipeline puede esperar días por una aprobación, reintentar una generación y sobrevivir un deploy sin inventar un scheduler propio. Temporal documenta la recuperación durable de workflows en su [documentación oficial](https://docs.temporal.io/).

Antes de comprometerse, un spike Temporal vs. Hatchet debe medir:

- suspensión y reanudación por aprobación;
- cancelación de una rama de cinco escenas;
- redeploy en mitad de una generación;
- retries sin doble facturación;
- versionado de workflows con ejecuciones viejas activas;
- experiencia de debugging para un equipo de 3–6 ingenieros.

La hipótesis inicial es Temporal. Hatchet solo gana si reduce de forma material el tiempo operativo sin sacrificar esos casos.

## 2.3 Runtimes agénticos

| Proyecto | Engagement aprox. | Lo valioso | Riesgo | Decisión |
|---|---:|---|---|---|
| [PydanticAI](https://github.com/pydantic/pydantic-ai) | 19.5k ⭐, 2.6k forks | Outputs, deps y tools tipados; neutralidad de modelo; OTel; integración oficial con Temporal | Proyecto joven y rápido; el dominio igual debe validar todo | **Elegido como adapter** |
| [LangGraph](https://github.com/langchain-ai/langgraph) | 37.4k ⭐ | Checkpoints, interrupts, replay y branching | Se solapa con Temporal y puede crear una segunda autoridad de ejecución | No inicialmente; benchmark futuro |
| [Google ADK](https://github.com/google/adk-python) | 19.9k ⭐, 62 releases | Tool confirmation, sessions, evals, A2A y despliegue en Cloud Run/Agent Engine | Churn y lock-in conceptual a Google; incidentes de seguridad/HITL deben vigilarse | Adapter experimental |
| [Mastra](https://github.com/mastra-ai/mastra) | 24.4k ⭐ | Gran DX TypeScript, workflows, suspend/resume y afinidad con Next.js | Segundo core agéntico cuando el dominio es Python; core Apache con módulos enterprise | No para esta arquitectura |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | ~194k ⭐, ~34k forks | Skills autoevolutivos, memoria, subagentes, sandboxes, mensajería y UX visible | Loop personal, archivos/SQLite local y confianza single-tenant; comportamiento mutable | **Inspiración de producto, nunca control plane** |

PydanticAI encaja especialmente bien porque su [integración durable con Temporal](https://pydantic.dev/docs/ai/capabilities/durable_execution/temporal/) convierte llamadas de modelo y herramientas en actividades durables, sin imponer sus objetos dentro del dominio. Las salidas tipadas reducen el espacio entre una intención del LLM y un comando válido.

No usaría LangChain. Tampoco comenzaría con LangGraph. La regla debe ser:

```text
LLM → propuesta tipada → policy/authorization → comando de aplicación
    → nueva ArtifactVersion → evento/auditoría
```

El agente nunca ejecuta SQL, modifica blobs canónicos ni aprueba su propia salida.

### Juicio específico de Hermes Agent

Hermes tiene ideas extraordinarias para la experiencia: skills portables, memoria procedural, subagentes visibles, compresión de contexto, tool results ricos y persistencia entre sesiones. Sus [documentos oficiales](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/index.mdx) lo presentan como un agente personal que aprende y se modifica; su layout documentado usa estado SQLite local.

Eso es precisamente lo que no se desea en un SaaS multi-tenant regulado por presupuesto:

- memoria personal no equivale a memoria aislada por tenant y proyecto;
- skills que se reescriben destruyen reproducibilidad;
- un cron local no es un workflow durable;
- terminal y filesystem no son una frontera segura para miles de usuarios;
- no existe una garantía intrínseca de idempotencia, autorización ni cost ledger.

La idea rescatable es **SkillProposal**: el agente propone una nueva skill o mejora, se evalúa contra un dataset, se versiona y un humano la promueve. Nunca auto-muta producción silenciosamente.

## 2.4 Observabilidad, evaluación y calidad

| Proyecto | Engagement aprox. | Uso recomendado |
|---|---:|---|
| [Langfuse](https://github.com/langfuse/langfuse) | 33.6k ⭐, 3.6k forks | Trazas multimodales, prompts, datasets, métricas y evals; MIT salvo carpetas `ee` |
| [Phoenix](https://github.com/Arize-ai/phoenix) | 11.2k ⭐, 1.1k forks | Challenger Python/OTel para observabilidad y evals; no operar ambos inicialmente |
| [VBench](https://github.com/Vchitect/VBench) | 1.7k ⭐ | Benchmark offline multidimensional para modelos de video; Apache-2.0 |

La base debe ser **OpenTelemetry**, no un SDK propietario. Langfuse resulta atractivo por su cobertura de prompts, datasets, costos y media, según su [documentación oficial](https://github.com/langfuse/langfuse/blob/main/README.md). Se debe iniciar con Langfuse Cloud o un deployment simple; autoalojarlo con su stack completo antes de PMF no añade valor.

VBench evalúa dimensiones de generación de video, pero no reemplaza una evaluación del producto. El quality gate propio debe combinar:

- validación técnica: codec, resolución, FPS, duración, audio, black frames y corrupción;
- layout: overflow, contraste, safe areas, logo y subtítulos;
- narrativa: cobertura del guion, repetición y ritmo;
- continuidad: sujetos, productos, vestuario, locación, estilo y color;
- audiovisual: pronunciación, silencios, loudness y alineación palabra/escena;
- estética: VBench o métricas similares como señal, no como juez único;
- evaluación humana pairwise sobre un dataset estable.

## 2.5 Generación multimedia OSS

| Proyecto | Engagement aprox. | Valor | Riesgo / decisión |
|---|---:|---|---|
| [ComfyUI](https://github.com/comfy-org/ComfyUI) | ~121k ⭐, 14.2k forks | Workflows nodales, API y gran ecosistema de modelos | GPL-3.0 y superficie operativa enorme; usar como laboratorio interno o servicio aislado con revisión legal, no como core |
| [Wan 2.2](https://github.com/Wan-Video/Wan2.2) | ~16k ⭐ | T2V/I2V, modelo 5B 720p/24fps y variantes mayores; Apache-2.0 | GPU/costo y consistencia; candidato para benchmark, no default sin evaluación |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | 10.7k ⭐ | Control models, fine-tuning y velocidad; Apache-2.0 | Calidad depende de variante y hardware; Helios destilado debe medirse contra el mismo set |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | 12.2k ⭐ | Alta calidad e I2V; ecosistema de optimizaciones | Modelos grandes: el repo reporta 45–60 GB VRAM para configuraciones originales |

Estos proyectos sirven para construir un **model lab** y una ruta de costo/calidad, no para llenar producción de providers. Modal es adecuado para workloads GPU especializados: documenta [autoscaling, scale-to-zero y límites](https://modal.com/docs/guide/scale), además de un patrón de [job queue asíncrono](https://modal.com/docs/guide/job-queue). Helios debe estar detrás de un adapter con límites de concurrencia, timeout, cancelación y provenance.

Veo debe mantenerse como provider administrado, no codificarse en el dominio. La documentación oficial de [Veo 3](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/veo/3-0-generate-001) muestra límites y capacidades por modelo —duraciones, resolución, cuota y soporte T2V/I2V— que cambian entre versiones; el adapter debe exponer capabilities dinámicas.

---

## 3. La arquitectura propuesta

## 3.1 Principios

1. **Producto antes que plataforma:** optimizar tiempo hasta el primer corte editable y porcentaje de escenas aceptadas.
2. **Determinismo alrededor de la creatividad:** modelos generan propuestas; dominio, layout, timing y render final son reproducibles.
3. **Una autoridad por tipo de estado.**
4. **Versionar todo lo costoso:** prompt compilado, modelo, seed, inputs, hashes, voz, assets y scene patch.
5. **No microservicios antes de PMF:** deployables mínimos, bounded contexts internos fuertes.
6. **Ports basados en capacidades, no en nombres de vendors.**
7. **Aprobación autenticada y presupuestada:** HITL es una política de negocio.
8. **Calidad medible:** ningún provider se promueve por demos o estrellas.

## 3.2 Vista de alto nivel

```text
                         ┌────────────────────────────┐
                         │ Next.js Creative Workbench │
                         │ chat · canvas · timeline   │
                         │ compare · approve · cost   │
                         └─────────────┬──────────────┘
                              HTTP/SSE │ WebSocket* 
                                      ▼
┌──────────────────────────────────────────────────────────────────┐
│ FastAPI modular monolith — CONTROL PLANE                         │
│ Identity/Tenant · Projects · Scenes · Assets · Approvals         │
│ Conversations · Provider Policy · Cost Ledger · Quality Policy   │
│                                                                  │
│ Domain ← Application use cases ← inbound/outbound ports          │
└───────────┬──────────────────────┬───────────────────────┬───────┘
            │                      │                       │
            ▼                      ▼                       ▼
 Cloud SQL PostgreSQL        Temporal Cloud        GCS + CDN/proxies
 business truth + outbox     execution truth        artifact/blob truth
            │                      │
            │                      ▼
            │           ┌─────────────────────────────┐
            │           │ MEDIA / AGENT WORKERS       │
            │           │ PydanticAI · Remotion       │
            │           │ Veo · ElevenLabs            │
            │           │ Helios/Modal · FFmpeg       │
            │           │ Quality gates               │
            │           └──────────────┬──────────────┘
            └── outbox → Pub/Sub ──────┴→ BigQuery / notifications

* WebSocket/Yjs solo cuando colaboración simultánea sea requisito validado.
```

### Deployables iniciales

Solo cuatro:

1. `web`: Next.js en Cloud Run.
2. `api`: FastAPI en Cloud Run.
3. `worker`: Temporal/PydanticAI/provider workers.
4. `renderer`: Node/Remotion aislado y escalable.

No separar cada bounded context en un servicio. Los límites internos permiten extraerlos cuando métricas reales lo justifiquen.

Cloud Run ofrece services, jobs y worker pools; los worker pools están pensados para pull workloads continuos, pero no autoescalan por sí solos, según la [documentación oficial](https://docs.cloud.google.com/run/docs/overview/what-is-cloud-run). Para un equipo pequeño se recomienda Temporal Cloud y workers con mínimo conocido; si la carga continua o el autoscaling del worker se vuelve central, evaluar GKE Autopilot o un autoscaler explícito. No autohospedar Temporal inicialmente.

## 3.3 `SceneDocument`: la pieza estratégica

El PNG no es editable y el TSX generado libremente no es un contrato estable. El documento debe ser declarativo:

```text
SceneDocument
├── schemaVersion
├── canvas: width, height, fps, duration
├── tracks[]
│   └── elements[]
│       ├── stableId, type, zIndex
│       ├── timeRange
│       ├── transform
│       ├── style/typography
│       ├── assetRef
│       └── animation/effects
├── narrationRef / captionsRef
├── brandConstraints
├── continuityRefs
└── provenance
```

Toda mutación se realiza mediante comandos validados:

```text
MoveElement | ResizeElement | SetText | SetStyle | ReplaceAsset
SplitScene | ChangeDuration | RegenerateAsset | ApplyScenePatch
```

El agente devuelve una lista tipada de comandos más `impact_summary`, `estimated_cost` y `requires_approval`. El application layer valida tenant, versión base, invariantes y presupuesto. Después crea una nueva `ArtifactVersion`.

Esto habilita:

- undo/redo y comparación;
- regeneración localizada;
- renderers sustituibles;
- colaboración futura;
- tests de propiedad;
- paridad entre edición manual y agéntica;
- migraciones de schema explícitas.

## 3.4 Calidad como pipeline, no postprocesado

```text
CreativeBrief
 → Script + pronunciation lexicon
 → ShotPlan + continuity bible
 → low-cost storyboard / keyframes
 → HITL o policy gate
 → best-of-N por escena
 → automatic quality gate
 → selección / regeneración localizada
 → voz + forced alignment
 → composición determinista
 → technical QC + visual QC
 → final approval
 → render/export
```

### Estrategia de calidad/costo

Cada escena elige el nivel mínimo capaz de comunicar la idea:

1. composición determinista de texto/gráficos;
2. upload o stock;
3. imagen generada con movimiento de cámara determinista;
4. clip generativo premium;
5. modelo OSS especializado en Modal.

No todo debe ser video generativo. Para videos educativos largos, tipografía, fotos, diagramas, ritmo y voz consistentes suelen producir más calidad percibida que diez minutos de clips generados independientemente.

El model router usa un **ModelCapabilityRegistry** con:

- modalidades y controles admitidos;
- SLA y health;
- costo estimado y observado;
- licencia/usage rights;
- score por tipo de shot en el benchmark interno;
- región y data-retention;
- versión y fecha de deprecación.

Un modelo nuevo entra en shadow mode, corre contra el dataset y solo se promueve si mejora calidad/costo/latencia con significancia práctica.

## 3.5 HITL y auto-mode

La aprobación no es un booleano:

```text
Approval
├── tenantId / projectId / runId
├── stage
├── artifactVersionId + contentDigest
├── decision: approved | rejected | changes_requested
├── actorId + role
├── comment / annotations
└── timestamp
```

Flujo seguro:

```text
usuario aprueba
 → FastAPI autentica tenant/rol
 → verifica version + digest
 → transacción Approval + Outbox
 → dispatcher envía Signal a Temporal
 → workflow revalida version
 → continúa
```

`AutoModePolicy` es una entidad versionada:

- máximo costo total y por etapa;
- providers/modelos permitidos;
- máximo de regeneraciones;
- umbrales de calidad;
- etapas que siempre requieren humano;
- acciones prohibidas;
- stop conditions.

La aprobación incorporada en un framework agéntico no es una frontera de autorización. PydanticAI también advierte que la aprobación del cliente debe ser validada por la aplicación; por eso el control permanece en el dominio.

## 3.6 UX del Creative Workbench

La UI debe tener cuatro superficies coordinadas, no cuatro aplicaciones:

```text
┌───────────────┬───────────────────────────┬───────────────────┐
│ Chat / Agent  │ Canvas / Preview          │ Inspector         │
│ plan, tools,  │ select, move, resize,     │ style, text, AI,  │
│ grill-me      │ point-to-regenerate       │ versions, cost    │
├───────────────┴───────────────────────────┴───────────────────┤
│ Storyline / timeline / audio / approvals / progress          │
└───────────────────────────────────────────────────────────────┘
```

Interacciones fundamentales:

- seleccionar objeto, escena o rango temporal y conversar sobre esa selección;
- command palette para acciones rápidas;
- “regenerate” abre opciones visual-only, script proposal o cascade;
- comparación A/B con scrub sincronizado;
- diff semántico de guion y scene commands;
- undo humano y revert de versión del agente;
- costo y tiempo estimados antes de una operación pagada;
- progreso con etapa, intentos y causa de espera;
- aprobaciones inline;
- modo básico por defecto y controles avanzados progresivos.

shadcn/ui y Radix son correctos para el shell, accesibilidad, inspector y diálogos. No resuelven canvas ni timeline. XState puede modelar interacciones complejas del editor —idle/selecting/dragging/trimming/commenting—, pero no debe duplicar el estado del pipeline.

Yjs se introduce solo si usuarios reales necesitan coedición simultánea. Primero usar versiones optimistas, presence simple y locks por escena. El schema debe emplear IDs estables y comandos para no bloquear la migración futura a CRDT.

## 3.7 Monorepo y hexágonos

```text
apps/
├── web/                       # Next.js product
├── api/                       # FastAPI composition root
├── worker/                    # Temporal + agent/media activities
└── renderer/                  # Node + Remotion

packages/ts/
├── ui/
├── editor-core/               # commands, history, selection, no React
├── editor-react/              # canvas/timeline adapters
├── scene-contracts/           # generated JSON Schema/types
├── remotion-runtime/
└── api-client/                # generated from OpenAPI

packages/python/
├── production-domain/
├── production-application/
├── agent-runtime/
├── provider-adapters/
└── openmontage-adapter/

tests/
├── e2e/
├── contracts/
├── visual-goldens/
├── workflow-replay/
└── evals/

infra/terraform/
```

Cada bounded context Python sigue:

```text
context/
├── domain/          # entities, value objects, policies, events
├── application/     # commands, queries, use cases
├── ports/           # repositories, workflow, providers
└── adapters/        # postgres, gcs, temporal, vertex, modal...
```

En TypeScript, `editor-core` también debe ser un módulo profundo independiente de React, PixiJS y Remotion. El canvas y el renderer son adapters del modelo común.

### Prisma

No se recomienda Prisma si FastAPI es dueño del dominio. Dos ORMs y dos sistemas de migraciones sobre las mismas tablas son una fuente de incidentes. Usar:

- SQLAlchemy 2 + Alembic en el write model;
- OpenAPI/client generado para Next.js;
- SQL o vistas/materialized projections para lecturas exigentes;
- Prisma únicamente si se crea un control plane TypeScript separado con ownership exclusivo de su schema, algo innecesario antes de PMF.

### Consistencia y eventos

No adoptar event sourcing completo. Usar:

- estado transaccional actual en PostgreSQL;
- `ArtifactVersion` append-only;
- transactional outbox para eventos;
- idempotency keys por comando y provider request;
- optimistic concurrency mediante `base_version`;
- Pub/Sub para proyecciones, notificaciones y analytics, nunca como autoridad del pipeline.

Los workflows de Temporal guardan IDs, hashes y URIs, no guiones enormes, imágenes ni videos en history.

## 3.8 Seguridad y tenancy

- `tenant_id` obligatorio en entidades, índices, eventos, rutas GCS y trazas.
- autorización por proyecto y rol en application layer; RLS como defensa adicional, no única.
- secretos de providers en Secret Manager, jamás en el navegador ni en filas sin cifrar.
- service accounts separadas y mínimo privilegio.
- URLs firmadas y uploads resumibles: GCS recomienda [resumable uploads](https://docs.cloud.google.com/storage/docs/resumable-uploads) para archivos grandes.
- checksum, antivirus/moderación y metadata extraction antes de publicar un asset.
- sandbox aislado para cualquier tool de código o filesystem.
- audit log inmutable de comandos, herramientas, costos y approvals.
- data retention y borrado por tenant/proveedor.

---

## 4. Testing y evals

## Pirámide

| Capa | Herramientas | Qué protege |
|---|---|---|
| Dominio TS | Vitest + fast-check | comandos, historia, timing, migraciones de SceneDocument |
| UI | Vitest Browser/Testing Library | inspector, shortcuts, keyboard/a11y y estados del editor |
| Dominio Python | pytest + Hypothesis | políticas, aprobaciones, presupuesto e invariantes |
| API | pytest/httpx + Schemathesis | OpenAPI, auth, tenancy, idempotencia |
| Integración | Testcontainers | PostgreSQL, outbox y adapters |
| Workflows | Temporal test server + replay | retries, signals, cancelación y compatibilidad de deploys |
| E2E | Playwright | brief → edición → aprobación → export |
| Visual | golden frames + tolerancia SSIM/LPIPS | paridad preview/render, fuentes y layouts |
| Providers | fakes + contract tests + live canary presupuestado | schema drift, errores, cuotas y billing |
| AI/video | datasets + human pairwise + VBench parcial | calidad, continuidad, costo y regresión |

Casos obligatorios de chaos/fault injection:

- timeout después de cobrar el provider pero antes de guardar resultado;
- señal de aprobación duplicada;
- webhook tardío de una generación cancelada;
- deploy con workflows viejos activos;
- asset eliminado mientras un render está en cola;
- misma edición concurrente desde dos tabs;
- quota exhaustion y fallback sin exceder presupuesto;
- render parcial/corrupto;
- cambio de proveedor que altera duración de voz.

## Métricas de producto y calidad

Evitar medir “cantidad de videos generados” como North Star. Medir:

- tiempo hasta el primer corte editable;
- porcentaje de escenas aceptadas sin regeneración;
- tiempo humano hasta publicación;
- costo por minuto aprobado, no generado;
- renders exitosos en primer intento;
- número de cascadas causadas por una edición;
- ratio de propuestas del agente aceptadas/revertidas;
- CSAT por video y preferencia pairwise;
- retención semanal de creadores/equipos.

---

## 5. ADRs recomendados

### ADR-001 — Greenfield core con adapter OpenMontage

**Estado:** propuesto.  
**Decisión:** reimplementar contratos y dominio propios; mantener OpenMontage como adapter transitorio/importador.  
**Razón:** evitar que filesystem, checkpoints, prompts y licencia determinen el SaaS.  
**Consecuencia:** mayor inversión inicial en contracts; menor deuda y riesgo de derivación. Si el OpenMontage usado está bajo AGPL, revisión legal antes de copiar código, prompts o schemas.

### ADR-002 — `SceneDocument` como contrato canónico

**Estado:** aceptarlo antes del editor.  
**Decisión:** documento declarativo versionado + comandos; PNG y TSX son proyecciones.  
**Consecuencia:** requiere migrations y renderer conformance, pero habilita edición, agentes y testing.

### ADR-003 — Temporal como workflow engine único

**Estado:** propuesto con spike contra Hatchet.  
**Decisión:** Temporal controla ejecución; PostgreSQL conserva negocio.  
**Consecuencia:** equipo debe aprender determinismo/versioning; se elimina lógica casera de recuperación.

### ADR-004 — PydanticAI, no LangChain/LangGraph inicialmente

**Estado:** propuesto.  
**Decisión:** `AgentRuntimePort` + PydanticAI adapter para outputs/tools tipados.  
**Consecuencia:** menos abstracción y ecosistema que LangChain; mayor control y encaje con FastAPI. LangGraph solo entra mediante benchmark.

### ADR-005 — Remotion licenciado + editor controlado por el producto

**Estado:** propuesto.  
**Decisión:** Remotion para render/preview; spike OpenVideo vs PixiJS para canvas/timeline.  
**Consecuencia:** costo de licencia explícito; se evita acoplar el modelo a un starter o editor en reescritura.

### ADR-006 — Un solo ORM y dueño transaccional

**Estado:** propuesto.  
**Decisión:** FastAPI + SQLAlchemy/Alembic; no Prisma sobre las mismas tablas.  
**Consecuencia:** Next consume APIs y contratos generados; menos DX de queries directas, más integridad.

### ADR-007 — Colaboración realtime diferida

**Estado:** propuesto.  
**Decisión:** diseñar commands e IDs compatibles; no operar Yjs hasta validar coedición simultánea.  
**Consecuencia:** MVP más simple; presencia y locks preceden al CRDT.

### ADR-008 — OTel como capa neutral de observabilidad

**Estado:** propuesto.  
**Decisión:** trazas correlacionadas en web/API/workflow/provider; Langfuse como backend AI inicial.  
**Consecuencia:** instrumentation discipline; capacidad de cambiar backend.

---

## 6. Roadmap pragmático

## Fase 0 — Dos semanas: kill the riskiest assumptions

- spike Temporal vs Hatchet;
- spike OpenVideo vs PixiJS + Remotion;
- `SceneDocument v0` y 15–20 comandos;
- prueba de paridad de texto, imagen, audio y timing;
- benchmark de 20 briefs reales para PydanticAI vs alternativa mínima;
- revisión de licencias OpenMontage, Remotion, OpenVideo y modelos.

**Kill criteria:** no escoger una tecnología si no puede serializar/reanudar el flujo, preservar fidelidad o cumplir licencia.

## Fase 1 — 6–8 semanas: wedge funcional

- proyectos multi-tenant;
- brief conversacional + grill-me;
- guion, storyboard y filmstrip;
- editor de texto/imagen/layout y timeline básica;
- ElevenLabs, Veo y un provider de imagen;
- HITL por etapa + auto-mode presupuestado;
- render determinista Remotion;
- trazas, cost ledger y golden eval set.

No incluir Yjs, Hermes runtime, múltiples frameworks agénticos, marketplace de skills ni más de tres providers por capability.

## Fase 2 — 6–10 semanas: diferenciación

- point-to-regenerate con mask/selection;
- script-aware patches y cascade preview;
- continuidad visual y pronunciation lexicon;
- best-of-N y quality gates;
- Helios/Modal detrás de feature flag;
- compare/revert y analytics de aceptación;
- plantillas vertical/horizontal y brand kit.

## Fase 3 — después de uso real

- colaboración Yjs si existe demanda;
- model lab y routing adaptativo;
- skills versionadas/evaluadas inspiradas en Hermes;
- render parallelism y warm pools según métricas;
- extraer servicios solo donde haya hot spots;
- enterprise controls, SSO y data residency.

---

## 7. Qué no construir

- Un fork profundo de OpenMontage antes de resolver licencia y bounded contexts.
- Un “agente autónomo” con acceso directo a DB, filesystem y billing.
- Temporal + LangGraph + PostgreSQL como tres máquinas de estado del mismo pipeline.
- Prisma y SQLAlchemy sobre las mismas tablas.
- Kubernetes y microservicios por aspiración de escala.
- Colaboración CRDT antes de tener equipos que editen simultáneamente.
- Un editor basado en editar píxeles de snapshots.
- Diez providers sin benchmark, circuit breakers ni soporte operativo.
- Un quality score puramente LLM que oculte evaluación humana.
- Skills que se auto-modifican en producción.

---

## Conclusión del juez

La propuesta anterior es una buena base de ingeniería, pero no está todavía a la altura de un producto YC porque su mayor riesgo no es “escalar FastAPI”; es conseguir que un usuario produzca un video excelente más rápido y con menos frustración que usando ChatGPT + Canva/CapCut por separado.

La arquitectura ganadora no es la que acumula más proyectos novedosos. Es la que vuelve sustituibles a modelos y proveedores mientras hace propietarias cuatro piezas:

1. `SceneDocument` y el protocolo de edición;
2. el Creative Workbench conversacional y directo;
3. el dataset/quality loop de video;
4. la continuidad entre brief, guion, assets, voz y composición.

Por eso el fallo final es:

- **Sí** a arquitectura hexagonal, monorepo, Next.js, FastAPI, PostgreSQL y GCP.
- **Sí** a Temporal Cloud y PydanticAI.
- **Sí** a Remotion con licencia y a un canvas bajo control del producto.
- **No** a Prisma compartiendo ownership con Python.
- **No** a LangChain por defecto.
- **No** a Hermes como runtime; **sí** a destilar sus ideas de skills y UX bajo gobernanza.
- **No** a un fork profundo de OpenMontage; **sí** a un adapter transitorio y destilación funcional limpia.

La siguiente decisión no debería ser otra tecnología. Debe ser definir el **wedge inicial** y escribir el `SceneDocument v0` alrededor de diez videos reales de ese segmento. Esa prueba determina el editor, el pipeline y la ventaja del producto con mucha más precisión que otra ronda de arquitectura abstracta.
