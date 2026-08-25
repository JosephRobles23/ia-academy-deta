# Research: stack y arquitectura para un SaaS agéntico basado en OpenMontage

**Fecha:** 2026-08-24  
**Alcance:** viabilidad técnica, límites del stack propuesto y recomendación de arquitectura. No constituye asesoría legal.

## Conclusión ejecutiva

El stack es viable, pero no como una sola aplicación “Next con Python” ni con Prisma y FastAPI compartiendo las mismas tablas. La opción más sólida es un **monorepo poliglota** con un frontend Next.js/TypeScript, un backend FastAPI/Python que sea dueño del dominio de producción, y workers Python/Node separados. Los procesos se despliegan de forma independiente aunque compartan repositorio, contratos y CI.

La recomendación concreta es:

- **Next.js + TypeScript + shadcn/ui/Radix:** sí, para la experiencia web. El canvas y la timeline necesitarán además un motor de edición especializado; shadcn/Radix no los resuelven.
- **FastAPI + Python:** sí, como API de dominio y capa de aplicación alrededor de herramientas de media y agentes.
- **PostgreSQL en Cloud SQL:** sí, como fuente transaccional de verdad. GCS debe contener imágenes, audio, video y renders; Postgres solo metadatos, estados y referencias.
- **Prisma:** no como ORM del backend FastAPI. Si se conserva, debe tener ownership exclusivo de un bounded context TypeScript —por ejemplo identidad, planes o billing— y nunca compartir tablas con el ORM Python. Para reducir complejidad, la recomendación inicial es **FastAPI + SQLAlchemy 2 + Alembic** y eliminar Prisma del camino crítico.
- **LangGraph:** sí merece un spike para el flujo agéntico, porque sus capacidades declaradas de persistencia, ejecución durable, streaming e interrupciones encajan directamente con HITL. **LangChain completo no es necesario** para el MVP; LangGraph puede usarse de manera independiente y los proveedores pueden entrar mediante puertos propios.
- **Vitest:** sí para TypeScript, componentes, librerías y contratos del frontend. No sustituye `pytest` en Python ni una suite E2E real.
- **`antigravity-preview-05-2026`:** existe oficialmente y aporta un sandbox administrado con ejecución de código, archivos, búsqueda web, herramientas personalizadas/MCP, hooks y ejecución en background. Aporta valor como **agente delegado opcional para tareas abiertas**, no como orquestador canónico del pipeline. Debe quedar detrás de un adapter y feature flag por ser preview y por su perfil autónomo, costoso y menos determinista.
- **OpenMontage:** no conviene incorporar el repositorio completo sin decidir antes la estrategia AGPL. Para un SaaS propietario, las rutas limpias son obtener una licencia comercial o hacer una reimplementación independiente. “Destilar” copiando y refactorizando código, skills o prompts no elimina por sí solo el riesgo de obra derivada.

## Arquitectura recomendada

### Forma del sistema

Empezaría con un **monolito modular distribuido en tres deployables**, no con microservicios finos:

```text
apps/
  web/                    Next.js: UI, canvas, chat, Backlot
  api/                    FastAPI: dominio, comandos, queries, authz
  worker/                 Python: pasos agénticos y proveedores de media
  render-worker/          Node/Remotion: previews y renders

packages/
  ui/                     shadcn/Radix + design tokens Xertica
  contracts/              OpenAPI generado, JSON Schema, eventos
  editor/                 SceneDocument, canvas, timeline, undo/redo
  observability/          convenciones de traces y eventos

python/
  production_core/        dominio/aplicación/puertos/adaptadores Python
  provider_adapters/      TTS, imagen, video, LLM, storage

infra/
  terraform/              Cloud Run, Cloud SQL, GCS, IAM, secretos
```

Turborepo/pnpm puede coordinar los workspaces JavaScript. `uv` debe manejar los paquetes Python. El pipeline raíz de CI compone ambos toolchains, pero no intenta convertir Python en un workspace npm. pnpm ofrece workspaces y referencias locales mediante `workspace:` ([pnpm](https://pnpm.io/workspaces)); uv también soporta varios paquetes Python con un lockfile común ([uv workspaces](https://docs.astral.sh/uv/concepts/projects/workspaces/)).

### Hexagonal por bounded context

La arquitectura hexagonal debe aplicarse por dominio, no como cuatro carpetas globales llenas de abstracciones. Los contextos iniciales serían:

- **Productions:** proyecto, brief, guion, escenas, revisiones y estados.
- **Pipeline Runs:** etapas, ejecución, reintentos, checkpoints y gates.
- **Assets:** uploads, versiones, provenance, almacenamiento y derivados.
- **Generations:** requests, proveedor, modelo, costo, job remoto y resultados.
- **Approvals:** política HITL, decisión, aprobador, versión aprobada y auto-mode.
- **Conversations:** threads, mensajes, modos como `grill-me` y tool calls.
- **Provider Configuration:** capabilities habilitadas, secretos, health y límites.

Ejemplo dentro de un contexto Python:

```text
production/
  domain/          entidades, value objects, invariantes, eventos
  application/     commands, queries, use cases
  ports/           repositorios, event bus, storage, agent, providers
  adapters/        postgres, GCS, Vertex, ElevenLabs, Modal
  entrypoints/     FastAPI, consumers, Cloud Run jobs
```

FastAPI, Prisma, LangGraph, GCS, Modal y cualquier SDK son adaptadores. Ninguno debe aparecer dentro del dominio.

### Contratos entre TypeScript y Python

No se puede compartir directamente un modelo de dominio ejecutable entre ambos lenguajes. La frontera debe ser explícita:

1. FastAPI publica OpenAPI para comandos y queries.
2. CI genera un cliente TypeScript para `apps/web`.
3. `SceneDocument`, eventos y payloads durables tienen JSON Schema versionado.
4. Los consumidores rechazan versiones incompatibles; los eventos incluyen `schema_version`, `tenant_id`, `correlation_id` e `idempotency_key`.

Next puede ofrecer un BFF ligero, pero no debe duplicar reglas del dominio ni mutar la base de datos directamente si FastAPI es el dueño del dominio.

## Evaluación del stack

| Tecnología | Veredicto | Uso recomendado | Riesgo principal |
|---|---|---|---|
| Next.js App Router | Adoptar | shell SaaS, Backlot, chat, settings y editor | convertir todo el editor en Server Components; canvas/timeline serán Client Components |
| FastAPI | Adoptar | API, autorización, streaming y adapters Python | ejecutar renders o loops largos dentro del request |
| PostgreSQL / Cloud SQL | Adoptar | source of truth, auditoría, checkpoints y tenancy | exceso de conexiones desde instancias autoscaladas |
| Prisma ORM | Condicional / descartar inicialmente | solo contextos cuyo runtime y owner sean TypeScript | doble ownership y migraciones conflictivas con Python |
| shadcn/ui + Radix | Adoptar | design system, accesibilidad, comandos, paneles y formularios | no es motor de canvas ni timeline |
| LangGraph Python | Spike y probablemente adoptar | conversación stateful, streaming, HITL y ejecución reanudable | acoplar todo el pipeline o depender de estado en memoria |
| LangChain | No por defecto | integraciones puntuales que reduzcan código real | abstracción, dependencia y cambios sin beneficio medido |
| Vitest | Adoptar en TS | unit, component, contract y Browser Mode selectivo | no prueba FastAPI ni reemplaza E2E |
| Antigravity managed agent | Adapter experimental | investigación, análisis de referencias, generación de artefactos y tareas abiertas | preview, autonomía, costo y determinismo |
| GCP Workflows | Evaluar, no duplicar orquestadores al inicio | procesos infra cross-service o HITL simple basado en callbacks | tener dos máquinas de estado compitiendo con LangGraph |

Next App Router usa Server Components por defecto y Client Components para estado, eventos y APIs del navegador; eso encaja con un shell mayormente server-rendered y un editor interactivo aislado como cliente ([Next.js](https://nextjs.org/docs/app/getting-started/server-and-client-components)). shadcn entrega el código de los componentes para poder modificarlo y ya soporta monorepos con un paquete `ui` compartido ([introducción](https://ui.shadcn.com/docs), [monorepo](https://ui.shadcn.com/docs/monorepo)). Radix aporta primitivas sin estilo con manejo de roles, foco y teclado, aunque el producto sigue siendo responsable de etiquetas y del flujo accesible final ([Radix Accessibility](https://www.radix-ui.com/primitives/docs/overview/accessibility)). Desde julio de 2026, shadcn usa Base UI por defecto en proyectos nuevos; Radix sigue soportado, pero hay que fijarlo explícitamente con `shadcn init -b radix` ([changelog oficial](https://ui.shadcn.com/docs/changelog/2026-07-base-ui-default)). Conviene hacer un spike Radix vs Base UI antes de congelar el design system, aunque Radix sigue siendo una elección válida.

FastAPI soporta WebSockets y dispone de testing sobre HTTPX/pytest ([WebSockets](https://fastapi.tiangolo.com/advanced/websockets/), [testing](https://fastapi.tiangolo.com/tutorial/testing/)). Para actualizaciones del pipeline favorecería **SSE reanudable** para eventos servidor→cliente y HTTP para comandos; WebSocket se reservaría para colaboración bidireccional o presencia. Cloud Run admite WebSockets, pero están sujetos al timeout del request y los clientes deben reconectar; además, una reconexión puede caer en otra instancia ([Cloud Run WebSockets](https://docs.cloud.google.com/run/docs/triggering/websockets)).

Tampoco usaría `FastAPI.BackgroundTasks` para renders o agentes largos. La documentación de FastAPI remite el cómputo pesado a procesos y herramientas separadas ([Background Tasks](https://fastapi.tiangolo.com/tutorial/background-tasks/)).

Vitest ofrece proyectos múltiples especialmente útiles en monorepos y Browser Mode ejecutado en navegadores reales mediante Playwright/WebDriver ([test projects](https://main.vitest.dev/guide/projects), [Browser Mode](https://vitest.dev/guide/browser/)). La matriz mínima debe ser:

- TypeScript unit/component/contract: Vitest.
- Python unit/integration/architecture tests: pytest + HTTPX.
- E2E del journey completo y manipulación del canvas: Playwright.
- provider adapters: contract tests con fakes y una suite live separada, con presupuesto.
- pipeline: tests de reanudación, idempotencia, invalidación de aprobaciones y replay de eventos.
- render: fixtures deterministas, frames de referencia y validación audiovisual.

## Prisma y FastAPI: el conflicto de ownership

La documentación oficial de Prisma genera un cliente para un proyecto TypeScript y muestra Prisma Client sobre drivers JavaScript como `pg` ([Prisma + PostgreSQL](https://www.prisma.io/docs/prisma-orm/quickstart/postgresql)). Por tanto, Prisma no es el ORM natural de FastAPI/Python.

No deben coexistir así:

```text
Next/Prisma ─┐
             ├── mismas tablas de Production  ← evitar
FastAPI/ORM ─┘
```

Eso crea dos modelos de invariantes, dos sistemas de migración y carreras de despliegue. Las alternativas sanas son:

1. **Recomendada:** FastAPI es dueño de toda la base operacional mediante SQLAlchemy/Alembic. Next llama la API. No Prisma.
2. **Aceptable con más costo:** Prisma posee tablas de un bounded context TypeScript separado; FastAPI posee otros schemas mediante SQLAlchemy. No hay escrituras cruzadas ni foreign keys entre owners; se integran por API/eventos.
3. **Cambio radical:** TypeScript/Prisma posee todo el dominio transaccional y Python queda como servicio de cómputo sin acceso directo a esas tablas. Esto desaprovecha FastAPI como backend de dominio y añade viajes de red al pipeline.

Cloud SQL conecta con Cloud Run y ofrece pooling administrado para absorber picos y reutilizar conexiones ([conexión desde Cloud Run](https://docs.cloud.google.com/sql/docs/postgres/connect-instance-cloud-run), [pooling](https://docs.cloud.google.com/sql/docs/postgres/managed-connection-pooling)). Independientemente del ORM, cada deployable debe tener límites pequeños de pool y backpressure.

## Orquestación durable, HITL y auto-mode

OpenMontage declara explícitamente que hoy **no tiene un orquestador de código**: el coding agent es el orquestador. Sus manifests YAML, herramientas `BaseTool`, checkpoints JSON, historial, gates y Backlot son una fuente valiosa de requisitos, pero esa forma de ejecución no es adecuada como control plane multi-tenant.

LangGraph declara ejecución durable, streaming, HITL y persistencia; puede utilizarse sin LangChain ([overview](https://docs.langchain.com/oss/python/langgraph/overview)). Su checkpointer conserva estado por paso y permite recuperación, memoria, time travel y tolerancia a fallos ([persistence](https://docs.langchain.com/oss/python/langgraph/persistence)). `interrupt()` guarda estado y espera indefinidamente una reanudación externa, que corresponde directamente con las aprobaciones requeridas ([interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)).

Por eso haría un spike acotado de LangGraph para:

- chat y `grill-me`;
- propuesta → guion → escenas → assets → composición → publicación;
- gates dinámicos y reanudación;
- streaming de tool calls y estado;
- ramas de regeneración y replay.

No delegaría en LangGraph las invariantes finales. Cada aprobación debe existir también como registro de dominio con `artifact_version_id`, digest, actor, decisión, comentario y timestamp. Aprobar una versión no aprueba una regeneración posterior.

`auto-mode` debe ser una política, no ausencia de gates:

```text
AutoModePolicy
  allowed_stages
  allowed_providers
  max_total_cost
  max_step_cost
  max_regenerations
  minimum_quality_score
  stop_on_provider_fallback
  require_human_before_publish
```

Los efectos externos deben ser idempotentes y registrarse antes/después de ejecutarse. LangGraph advierte que efectos previos a una interrupción deben ser idempotentes; el mismo principio aplica a retries de colas y jobs.

GCP Workflows también soporta callbacks que suspenden una ejecución y la reanudan sin polling, incluyendo un tutorial oficial HITL ([callbacks](https://docs.cloud.google.com/workflows/docs/creating-callback-endpoints), [tutorial HITL](https://docs.cloud.google.com/workflows/docs/tutorials/callbacks-firestore)). Es una alternativa válida si se quiere una máquina de estados gestionada. Sin embargo, no usaría Workflows y LangGraph como dos orquestadores del mismo pipeline. Inicialmente elegiría LangGraph para el flujo creativo y usaría Cloud Tasks/Pub/Sub/Cloud Run Jobs solo como transporte y ejecución de trabajos pesados.

## GCP: topología viable

```text
Global Load Balancer / Cloud Armor
  ├── Next.js                  Cloud Run service
  └── FastAPI                  Cloud Run service
         ├── Cloud SQL PostgreSQL
         ├── GCS assets/renders
         ├── Secret Manager
         ├── Pub/Sub / Cloud Tasks
         └── Workers
              ├── agent-step   Cloud Run o GKE
              ├── Remotion     Cloud Run Job
              ├── media CPU    Cloud Run Job
              └── GPU/Helios   Modal adapter
```

Cloud Run services deben responder rápido y publicar trabajo; no deben mantener un render dentro de una petición. Los services tienen timeout máximo y Google recomienda idempotencia/reconexión para requests largos ([request timeout](https://docs.cloud.google.com/run/docs/configuring/request-timeout)). Cloud Run Jobs permite retries y tareas de hasta siete días, aunque las tareas con GPU tienen un máximo menor ([jobs](https://cloud.google.com/run/docs/create-jobs)). Para uploads y previews, el navegador debe enviar directamente a GCS usando acceso temporal; las signed URLs conceden permiso limitado en tiempo y operación ([GCS signed URLs](https://docs.cloud.google.com/storage/docs/access-control/signed-urls)).

Para un MVP puede usarse Cloud Run para API y steps durables disparados por cola. Si se adopta un Agent Server que depende de procesos residentes, la documentación de LangSmith desaconseja su standalone server en serverless porque scale-to-zero puede perder tareas; en ese caso GKE es la opción segura ([self-hosted LangSmith](https://docs.langchain.com/langsmith/self-hosted)). Esto no impide usar la librería LangGraph desde workers stateless con un checkpointer durable; esa topología debe verificarse en el spike.

## Viabilidad de `antigravity-preview-05-2026`

El identificador sí existe en documentación oficial. Google define Antigravity Agent como un agente gestionado de propósito general, servido por Gemini API/AI Studio, que crea un sandbox Linux y ejecuta un loop con código, archivos, búsqueda y URL context. Admite funciones propias, servidores MCP, hooks, skills/`AGENTS.md`, entornos persistentes, background, streaming, cancelación y límites de tokens ([Antigravity Agent](https://ai.google.dev/gemini-api/docs/antigravity-agent), [background execution](https://ai.google.dev/gemini-api/docs/background-execution)).

### Dónde aporta valor real

- research de referencias y competencia;
- inspección o transformación de paquetes de archivos aportados por el usuario;
- tareas abiertas que combinen navegación, código y creación de un artefacto;
- QA exploratorio de un proyecto o bundle generado;
- prototipos y operaciones internas supervisadas.

### Dónde no lo usaría

- fuente de verdad del estado del pipeline;
- aprobación o invalidación de artifacts;
- selección financiera sin límites externos;
- ejecución directa de herramientas con efectos irreversibles;
- pasos visuales repetibles donde una llamada estructurada a modelo + herramienta determinista sea suficiente.

Su valor diferencial es el harness administrado, no un supuesto aumento universal de calidad. Para este SaaS, gran parte del pipeline ya conoce sus herramientas y etapas; pagar un loop autónomo con shell/web en cada paso añade superficie de fallo y costo. Debe integrarse como `DelegatedAgentPort`, con `max_total_tokens`, allowlist de tools, hooks, timeout, cancel, telemetry y feature flag por tenant. La documentación encontrada lo presenta en Gemini API/AI Studio; no se debe asumir disponibilidad, SLA, residencia o contrato equivalente en Vertex AI sin una fuente específica.

El repositorio ya contiene pruebas locales que invocan exactamente ese ID y muestran un problema práctico: el agente produjo un PDF y luego otros scripts intentaron recuperarlo del sandbox por chunks base64. Es evidencia de que puede generar archivos, pero también de que el transporte de artefactos y la confiabilidad deben abstraerse y probarse; una prueba local no reemplaza documentación ni un SLO.

## Fork, destilación o reimplementación

El repositorio local declara GNU AGPLv3 en `OpenMontage/LICENSE` y en su README. La sección 13 del archivo local exige que una versión modificada utilizada por usuarios a través de una red ofrezca el Corresponding Source. Por ello:

### Opción A: fork AGPL y SaaS open source

- velocidad máxima;
- conserva tools, manifests, prompts, checkpoints, Backlot y provider registry;
- requiere diseñar el cumplimiento AGPL y publicar el código cubierto/modificado a usuarios remotos.

### Opción B: licencia comercial del titular

- mejor ruta si el producto será propietario y se quiere reutilizar extensamente la implementación;
- requiere negociar titularidad, marcas, contribuciones y dependencias antes de comprometer arquitectura.

### Opción C: reimplementación independiente

- usar necesidades funcionales y conceptos generales, pero escribir dominio, contratos, UI y orquestador nuevos;
- no copiar código, texto de skills/prompts, esquemas expresivos ni assets sin permiso;
- documentar provenance y decisiones; idealmente separar el estudio del original y la implementación;
- mayor costo inicial, menor acoplamiento técnico y potencialmente jurídico.

“Destilar” no es una categoría de licencia. Si significa copiar, traducir, resumir o refactorizar partes protegidas, puede seguir siendo una modificación/derivación. La decisión debe cerrarse con el titular y asesoría legal antes del primer commit de producto.

Técnicamente, incluso con licencia, no haría un fork como núcleo permanente. Extraería mediante strangler pattern:

1. encapsular tools existentes detrás de ports;
2. importar manifests como fixtures/especificaciones versionadas;
3. persistir nuevos runs en Postgres y proyectar una vista compatible para Backlot;
4. reemplazar checkpoints de archivos por `PipelineRun`, `StageRun`, `ArtifactVersion` y `Approval`;
5. reemplazar gradualmente UI vanilla por Next;
6. retirar el coding-agent-as-orchestrator en favor de casos de uso y un runtime durable.

## Recomendación de decisión

### Stack objetivo

- pnpm + Turborepo para TypeScript; uv para Python.
- Next.js/TypeScript, shadcn/ui, Radix, Tailwind y un editor/canvas dedicado.
- FastAPI/Python con dominio hexagonal, Pydantic en los bordes y SQLAlchemy/Alembic en infraestructura.
- Cloud SQL PostgreSQL, GCS, Secret Manager, Pub/Sub/Cloud Tasks y Cloud Run Jobs.
- LangGraph Python para un spike de orquestación; LangChain solo cuando una integración concreta ahorre código y pase una prueba de sustitución.
- Vitest + pytest + Playwright, contract tests y provider live tests presupuestados.
- OpenTelemetry/Cloud Trace y un `CostLedger` propio; LangSmith es opcional, no parte del dominio.
- Antigravity, Helios/Modal, Veo, ElevenLabs y futuros proveedores detrás de ports y feature flags.

### Spikes que deben preceder al diseño definitivo

1. **Licencia:** licencia comercial vs AGPL/open source vs clean-room.
2. **SceneDocument:** editar una escena, renderizar preview y producir el mismo resultado en Remotion.
3. **LangGraph:** pausar en un gate, reiniciar el worker, aprobar y reanudar sin repetir un side effect.
4. **DB ownership:** generar cliente TS desde OpenAPI y demostrar que Next no necesita Prisma para el dominio.
5. **Cloud Run:** SSE con reconexión/cursor y job idempotente con artifact en GCS.
6. **Antigravity:** comparar 20 tareas reales contra una llamada Gemini estructurada midiendo éxito, latencia, costo, control y recuperación de artifacts.

La decisión inicial recomendada es **reimplementación hexagonal nueva inspirada en los requisitos de OpenMontage**, reutilizando código solo después de resolver licencia. Esto permite que Backlot sea una proyección del nuevo dominio, que el agente sea un adapter sustituible y que el pipeline sea auditable y operable como SaaS multi-tenant.
