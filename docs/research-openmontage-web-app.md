# Research: evolución de OpenMontage a aplicación web

**Fecha de corte:** 24 de agosto de 2026  
**Alcance:** arquitectura y estrategia de producto para satisfacer los ocho requisitos indicados. No incluye implementación.  
**Fuentes:** código y documentación local de OpenMontage, más documentación oficial de ElevenLabs, Google Cloud, Modal, Remotion y Konva.

## Resumen ejecutivo

La mejor evolución no es reescribir OpenMontage ni publicar el Backlot local tal cual. La recomendación es construir un **modular monolith web con workers**, preservando OpenMontage como motor de producción detrás de interfaces estables:

- una aplicación React/Next.js para proyectos, conversación, Backlot, editor visual y configuración;
- una API FastAPI para identidad, permisos, artefactos, aprobaciones, proveedores y eventos;
- un orquestador durable que adapte el protocolo de checkpoints existente a ejecuciones web persistentes;
- workers separados para agente, composición/render y generaciones externas;
- PostgreSQL para estado transaccional y auditoría, y object storage para imágenes, audio, snapshots y videos;
- un **Scene Document** versionado como única fuente semántica del editor y del renderer;
- adaptadores de proveedor asíncronos para TTS y video, entre ellos ElevenLabs, Helios sobre Modal y Veo sobre Vertex AI.

La decisión arquitectónica más importante es esta:

> Un snapshot raster es una previsualización, no un documento editable. Para mover títulos, cambiar fuentes o editar texto de manera confiable, cada escena debe existir como datos estructurados y renderizarse tanto en la web como en el video final.

Hay además un gate previo de negocio: el repositorio local declara **AGPL-3.0** ([`OpenMontage/LICENSE`](../OpenMontage/LICENSE)). La sección 13 trata expresamente la interacción remota por red. Antes de ofrecer un SaaS cerrado se debe decidir entre cumplir las obligaciones aplicables, conseguir otra licencia del titular o delimitar jurídicamente una integración; la separación técnica por procesos ayuda a mantener módulos claros, pero no resuelve por sí sola el análisis de licencia. Esto requiere revisión legal, no solo una decisión de ingeniería.

## 1. Qué existe hoy y cuánto se puede reutilizar

### Backlot

Backlot ya aporta una buena proyección de lectura del pipeline:

- es un board local de solo lectura;
- deriva el estado desde `projects/<id>/`, checkpoints, artefactos, eventos y renders;
- observa cambios con `watchfiles`, emite avisos por SSE y hace que el navegador recargue el estado;
- expone biblioteca, estado de proyecto, eventos, thumbnails y media mediante FastAPI.

Fuentes locales: [`backlot/README.md`](../OpenMontage/backlot/README.md), [`backlot/server.py`](../OpenMontage/backlot/server.py) y [`backlot/state.py`](../OpenMontage/backlot/state.py).

Esto permite **conservar la identidad visual y el contrato de lectura de Backlot**, pero no convertirlo directamente en editor: el servidor declara que no escribe en los proyectos, no hay autenticación ni tenancy, y la UI actual indica que las aprobaciones se contestan “en chat”.

### HITL y pipeline

OpenMontage ya contiene una semilla sólida para HITL:

- estados `in_progress`, `awaiting_human`, `completed` y `failed`;
- `human_approval_required` y `human_approved`;
- políticas `guided`, `manual_all` y `auto_noncreative`;
- gates por stage y sub-stage en los manifests;
- validación que impide avanzar sobre un predecessor no aprobado.

Fuentes locales: [`checkpoint.schema.json`](../OpenMontage/schemas/checkpoints/checkpoint.schema.json), [`pipeline_manifest.schema.json`](../OpenMontage/schemas/pipelines/pipeline_manifest.schema.json) y [`lib/checkpoint.py`](../OpenMontage/lib/checkpoint.py).

No obstante, un booleano dentro de un JSON no basta para una aplicación multiusuario. La web necesita registrar **quién aprobó qué versión, cuándo, con qué comentario y bajo qué política**, además de prevenir que una aprobación antigua se aplique a un artefacto nuevo.

### Proveedores

La arquitectura de tools ya agrupa por `capability` y `provider`, y el selector de TTS descubre proveedores registrados. Esto favorece una UI de configuración sin acoplarla a clases concretas. Fuentes locales: [`tools/base_tool.py`](../OpenMontage/tools/base_tool.py), [`tools/tool_registry.py`](../OpenMontage/tools/tool_registry.py) y [`tools/audio/tts_selector.py`](../OpenMontage/tools/audio/tts_selector.py).

También existen piezas útiles:

- adaptador ElevenLabs directo mediante `ELEVENLABS_API_KEY`: [`elevenlabs_tts.py`](../OpenMontage/tools/audio/elevenlabs_tts.py);
- adaptador Veo con backend Google y backend fal.ai: [`veo_video.py`](../OpenMontage/tools/video/veo_video.py);
- patrón de endpoint Modal para LTX: [`ltx_video_modal.py`](../OpenMontage/tools/video/ltx_video_modal.py).

El último **no es Helios**. El discovery describe una interfaz conceptual, pero el repositorio inspeccionado no contiene implementación, despliegue, pesos ni contrato operativo de Helios. Por tanto, Helios debe tratarse como una integración nueva y experimental, no como una opción ya disponible.

### Render y edición

El composer de Remotion ya acepta propiedades como texto, color, `fontSize`, fondos, timings y cierta posición/escala en sus `Cut`, pero esas propiedades están acopladas a componentes y no forman todavía un modelo de edición general. Fuente local: [`remotion-composer/src/Explainer.tsx`](../OpenMontage/remotion-composer/src/Explainer.tsx).

Remotion permite incrustar una composición en una aplicación React y cambiar su contenido en runtime mediante `@remotion/player`, lo cual encaja con una previsualización WYSIWYG ([documentación oficial de Remotion Player](https://www.remotion.dev/docs/player)). Debe revisarse también su licencia comercial vigente: la licencia oficial distingue entre uso gratuito elegible y organizaciones que requieren Company License ([licencia oficial de Remotion](https://www.remotion.dev/license)).

## 2. Arquitectura recomendada

### Enfoque: modular monolith, no microservicios desde el día uno

Una primera versión debería desplegar pocos componentes, pero con seams internos explícitos:

```text
Browser
  |
  +-- Web app (React/Next.js)
  |     +-- Chat / grill-me
  |     +-- Backlot
  |     +-- Scene editor
  |     +-- Settings
  |
  +-- API (FastAPI)
        +-- Projects / assets / artifacts
        +-- Runs / approvals / policies
        +-- Conversations / tool calls
        +-- Provider configuration
        +-- SSE event stream
        |
        +-- PostgreSQL
        +-- Object storage
        +-- Job queue
              |
              +-- Agent/orchestration worker
              +-- Remotion/render worker
              +-- Provider jobs
                    +-- ElevenLabs / otros TTS
                    +-- Helios on Modal
                    +-- Veo on Vertex AI
```

La API y el worker pueden vivir inicialmente en el mismo repositorio y compartir dominio. Separarlos en servicios independientes solo es necesario cuando carga, seguridad o despliegue lo justifiquen.

### Estructura de módulos sugerida

```text
apps/
  web/                 # React/Next.js
  api/                 # FastAPI
workers/
  orchestration/
  rendering/
packages/
  scene-schema/        # schema + migraciones + validadores
  scene-renderer/      # componentes React/Remotion compartidos
  provider-contracts/  # TTS, image, video, LLM
openmontage_adapter/
  artifact_repository/
  pipeline_runner/
  backlot_projection/
```

`openmontage_adapter` es una frontera anticorrupción: la aplicación no debería depender de rutas locales o formas internas en todos sus módulos.

### Persistencia

- **PostgreSQL:** usuarios, workspaces, proyectos, conversaciones, runs, stage runs, artefactos/versiones, aprobaciones, provider configs, feature flags, jobs y ledger de costos.
- **Object storage S3/GCS-compatible:** uploads, referencias, snapshots, audio, clips, renders y bundles.
- **Queue:** ejecución fuera del request HTTP. Redis puede iniciar como transporte, pero PostgreSQL debe seguir siendo la fuente de verdad.
- **Workspace materializado:** cuando un worker ejecuta OpenMontage, construye temporalmente el árbol `projects/<id>/` esperado y sincroniza resultados mediante `ArtifactRepository`.
- **Outbox + SSE:** toda transición transaccional genera un evento; el cliente actualiza Backlot sin hacer polling agresivo. WebSocket solo es necesario más adelante para colaboración simultánea o edición multi-cursor.

## 3. Respuesta a los ocho requisitos

### R1. Mantener la experiencia Backlot

Usar una migración tipo *strangler*:

1. montar la UI Backlot actual dentro del shell autenticado, conservando temporalmente sus endpoints;
2. estabilizar un contrato `BoardState v1` compatible con la respuesta actual;
3. cambiar la fuente desde filesystem a una `BacklotProjection` que combine base de datos y artefactos;
4. reimplementar progresivamente la UI en React, manteniendo rail, filmstrip, gates, actividad, costo y renders;
5. agregar acciones de edición y aprobación sin mezclarlas con el proyector de lectura.

Así se conserva “la misma web” visual y funcional, pero se evita hacer escribible una API diseñada para ser read-only.

### R2. Editor de snapshots de alta calidad

Introducir `SceneDocument v1`, por ejemplo:

```json
{
  "id": "scene-03",
  "canvas": { "width": 1920, "height": 1080, "fps": 30 },
  "durationFrames": 240,
  "nodes": [
    {
      "id": "title-1",
      "type": "text",
      "text": "La IA escribe por ti",
      "frame": { "x": 128, "y": 96, "w": 900, "h": 180 },
      "style": { "fontFamily": "...", "fontSize": 72, "color": "#..." },
      "timing": { "from": 0, "duration": 150 }
    }
  ]
}
```

El editor modifica ese documento mediante comandos (`MoveNode`, `SetText`, `SetFill`, `ResizeNode`, `ReorderNode`) y guarda cada cambio como una revisión. El renderer de Remotion consume exactamente el mismo documento. El PNG sigue existiendo, pero como thumbnail/cache de una revisión.

Para manipulación directa 2D, React-Konva soporta drag, resize/rotate mediante Transformer y persistencia de posición en el estado de la aplicación ([drag](https://konvajs.org/docs/react/Drag_And_Drop.html), [transformer](https://konvajs.org/docs/react/Transformer.html)). Una implementación aconsejable combina:

- `Remotion Player` como preview temporal;
- una capa de interacción alineada al canvas para selección, guides, snapping y handles;
- inspector lateral para texto, tipografía, colores, capas, posición, timing y animaciones;
- command log para undo/redo, autosave y auditoría;
- coordenadas canónicas del video, no píxeles CSS del viewport.

Limitación que debe explicitar el producto: en una imagen raster arbitraria no se puede editar semánticamente el texto original. Solo escenas creadas desde `SceneDocument` serán plenamente editables; un raster importado admite crop, máscara, posición, filtros o reemplazo.

### R3. Regenerar una escena apuntada y sincronizar guion

La selección visual debe producir una solicitud estructurada:

```text
RegenerationRequest
  target: scene_id + optional node_id
  instruction: texto del usuario
  invariants: elementos que no deben cambiar
  provider policy: imagen/video/layout
  script sync: visual_only | propose_script_patch | cascade
```

Flujo recomendado:

1. clonar la revisión aceptada en una rama de escena;
2. mostrar instrucción, proveedor elegido, costo estimado e impacto;
3. generar assets y/o un patch validado contra `SceneDocument`;
4. renderizar preview;
5. mostrar comparación antes/después y, si corresponde, diff de guion;
6. aprobar para promover la revisión; rechazar conserva la versión anterior;
7. si cambia narración, invalidar de forma explícita TTS, timings, subtítulos, scene plan y renders dependientes.

El modo por defecto debe ser `visual_only`. “Actualizar el guion” sin control puede cambiar duración, voz y todas las escenas posteriores. `propose_script_patch` cumple el requisito de sincronización sin aplicar silenciosamente una cascada costosa; `cascade` puede quedar disponible en auto-mode bajo límites de costo.

La IA nunca debería escribir TSX arbitrario. Debe devolver un patch o un documento que pase esquema, reglas de marca, contraste, safe areas y validación de assets.

### R4. ElevenLabs y otros proveedores de voz

Definir un contrato común:

```text
TtsProvider
  listVoices(filters)
  previewVoice(voiceId, sampleText, settings)
  synthesize(sceneText, voiceId, model, settings)
  capabilities()
  estimateCost(text)
  healthCheck()
```

ElevenLabs expone listado paginado/buscable de voces en `GET /v2/voices` ([API oficial](https://elevenlabs.io/docs/api-reference/voices/search?explorer=true)) y TTS en `POST /v1/text-to-speech/:voice_id`, con modelo, voice settings, formato, seed y contexto de segmentos ([API oficial](https://elevenlabs.io/docs/api-reference/text-to-speech/convert)). Esto permite una configuración con búsqueda de voz, preview, modelo, estabilidad, similitud, estilo, velocidad y formato. Para narración por escenas, `previous_text`, `next_text` o request IDs pueden mejorar continuidad al regenerar un segmento.

La sección Settings debería separar:

- habilitado/deshabilitado;
- credencial y estado de verificación;
- modelos permitidos;
- voz por defecto y overrides por proyecto/personaje;
- parámetros de calidad;
- presupuesto/límites;
- política de fallback.

Las claves nunca deben viajar de vuelta al navegador ni almacenarse en texto plano. La UI escribe a un vault/secret manager y recibe solo `configured`, últimos cuatro caracteres o identificador de secreto.

### R5. Upload de imágenes

El upload debe ser directo a object storage mediante URL prefirmada y convertirse en un `Asset` con ownership, checksum, MIME, dimensiones, estado de procesamiento y lineage.

Al adjuntarlo, el usuario elige su rol:

- `must_include`: debe aparecer;
- `reference_subject`: conserva persona/producto;
- `style_reference`: guía estética;
- `first_frame` / `last_frame`;
- `context_only`: la IA puede analizarla pero no mostrarla;
- `logo_brand_asset`.

El guion y scene plan deben referenciar `asset_id`, nunca una ruta local. El pipeline de ingestión debe validar tipo/tamaño, extraer metadata, generar thumbnails y aplicar las políticas de seguridad correspondientes. El usuario debe poder ver en qué escenas se usa el asset y revocar su uso antes de aprobar.

### R6. Conversación tipo ChatGPT y grill-me

Modelar conversación y producción como dos dominios conectados, no como un único transcript:

- `Conversation`, `Message`, `ToolCall` y `ToolResult` mantienen la interacción;
- `ProjectCommand` traduce una intención en operaciones idempotentes;
- el agente solo modifica estado a través de comandos autorizados;
- cada respuesta puede enlazar artefactos, escenas, aprobaciones y jobs;
- el chat recibe streaming y eventos, pero una reconexión reconstruye el estado desde la base.

`grill-me` debe ser un **modo de conversación** con su propia política: detectar supuestos, hacer preguntas de una en una, registrar decisiones y no iniciar generaciones pagadas hasta cerrar los campos obligatorios. El resultado no es solo texto; actualiza un `CreativeBrief` versionado. Conviene exponer los modos `brainstorm`, `grill`, `plan`, `produce` y `review` sobre el mismo agente y las mismas tools.

### R7. HITL por stage y auto-mode

Crear una entidad de aprobación, no reutilizar únicamente `human_approved`:

```text
Approval
  id
  run_id / stage_run_id
  artifact_version_id
  artifact_digest
  decision: approved | changes_requested | rejected
  actor_id
  comment
  created_at
  source: human | auto_policy
```

El pipeline entra a `waiting_for_approval` y libera el worker; no debe mantener un proceso o request bloqueado. Al aprobar, se emite un comando idempotente de resume que verifica que el digest aún coincide.

El botón auto-mode selecciona una **política por run**, no un bypass global. Debe permitir configurar:

- stages auto-aprobables;
- máximo por generación y por run;
- proveedores/modelos permitidos;
- cantidad máxima de revisiones;
- detenerse ante cambio de guion, QA fallido, drift de presupuesto, datos sensibles o proveedor no saludable;
- revisión humana obligatoria antes de publicar.

Las políticas actuales (`guided`, `manual_all`, `auto_noncreative`) pueden mapearse a presets, manteniendo compatibilidad con checkpoints.

### R8. Helios/Modal y Veo/Vertex AI con feature flags

No implementar dos caminos especiales. Introducir un contrato asíncrono:

```text
VideoGenerationProvider
  capabilities()
  estimate(request)
  submit(request) -> external_job_id
  getStatus(external_job_id)
  cancel(external_job_id)
  collect(external_job_id) -> artifact(s)
```

Implementaciones iniciales:

- `HeliosModalProvider`;
- `GoogleVeoProvider`;
- adaptador de compatibilidad para los generadores actuales de OpenMontage.

Google documenta Veo como una operación de larga duración que se consulta hasta completarse y cuyo resultado puede escribirse en Cloud Storage ([ejemplo oficial image-to-video](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/samples/googlegenaisdk-videogen-with-img)). Veo 3.1 soporta combinaciones de text-to-video, image-to-video y first/last frame según variante, con límites de duración, resolución, ratio y cuota que deben descubrirse por modelo, no codificarse como si fueran permanentes ([ficha oficial de Veo 3.1](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/veo/3-1-generate)). Por eso la UI debe leer `capabilities()` y deshabilitar inputs incompatibles.

Para Helios, el documento [`discovery-helios-openmontage.md`](discovery-helios-openmontage.md) propone GPU serverless, cache de pesos, H100/L40S y una interfaz `generate_video`. Antes de integrarlo faltan cuatro comprobaciones: repositorio/pesos exactos, licencia comercial, contrato de inferencia reproducible y benchmark de costo/latencia/calidad.

Modal permite publicar funciones HTTP/FastAPI y escalar contenedores bajo demanda, pero sus Web Functions están expuestas públicamente por defecto salvo que se active proxy authentication ([Web Functions oficiales](https://modal.com/docs/guide/webhooks)). Los secretos deben montarse como Modal Secrets ([documentación oficial](https://modal.com/docs/guide/secrets)) y los pesos son un caso natural para Volumes de lectura frecuente ([documentación oficial](https://modal.com/docs/guide/volumes)). La aplicación web no debe llamar Modal desde el browser: el backend envía el job con credenciales server-side.

Feature flags y routing deben ser conceptos separados:

```text
FeatureFlag: video.helios.enabled
FeatureFlag: video.veo.enabled
ProviderConfig: enabled, credentials_ref, allowed_models, defaults
RoutingPolicy: ordered providers, quality tier, budget ceiling, fallback
```

Activar una feature no implica que la credencial sea válida ni que el proveedor sea el default. Settings debe mostrar las tres condiciones por separado.

## 4. Modelo de dominio mínimo

| Entidad | Responsabilidad |
|---|---|
| Workspace / Membership | tenancy y permisos |
| Project | brief, configuración y producción |
| Conversation / Message | experiencia agéntica persistente |
| PipelineRun / StageRun | ejecución durable y estado |
| Artifact / ArtifactVersion | guion, scene plan, scene document, audio, render |
| SceneDocument / SceneRevision | contenido editable y lineage |
| Asset | upload o output de proveedor |
| Approval | gate ligado a versión/digest |
| GenerationJob | lifecycle externo, reintentos y cancelación |
| ProviderConfig / CredentialRef | configuración sin exponer secretos |
| FeatureFlag / RoutingPolicy | disponibilidad y elección de proveedores |
| CostEntry / BudgetReservation | costo estimado, reservado y real |

Todo artefacto generado debe registrar `provider`, `model`, parámetros, seed cuando exista, inputs, costo, timestamps y artefactos padres. Esto habilita auditoría y regeneración selectiva.

## 5. API de producto sugerida

No es una especificación completa, pero muestra las fronteras:

```text
POST   /api/projects
GET    /api/projects/:id/board
GET    /api/projects/:id/events              # SSE

POST   /api/projects/:id/assets/upload-url
POST   /api/projects/:id/assets/:assetId/attach

GET    /api/scenes/:id/revisions/:rev
POST   /api/scenes/:id/commands               # edición determinista
POST   /api/scenes/:id/regenerations
POST   /api/scenes/:id/revisions/:rev/promote

POST   /api/runs
POST   /api/runs/:id/stages/:stage/approve
POST   /api/runs/:id/stages/:stage/request-changes
PUT    /api/runs/:id/approval-policy

POST   /api/conversations/:id/messages        # streaming

GET    /api/providers
PUT    /api/provider-configs/:provider
POST   /api/provider-configs/:provider/test
GET    /api/provider-configs/elevenlabs/voices
```

Mutaciones deben aceptar `Idempotency-Key` y optimistic concurrency (`expected_revision` o ETag).

## 6. Seguridad y operación

- autenticación y RBAC por workspace/proyecto;
- tenant ID en cada fila y comprobación también al resolver object keys;
- URLs de assets firmadas y con expiración;
- secretos en KMS/Secret Manager, nunca en logs, prompts, eventos o respuestas;
- allowlist de MIME, límites y análisis de uploads;
- protección CSRF/CORS/rate limit según despliegue;
- auditoría de tool calls, aprobaciones, cambios de policy y acceso a credenciales;
- límites de gasto duros antes de `submit`, además de estimaciones;
- callbacks de proveedores firmados o polling server-side;
- reintentos idempotentes y reconciliador de jobs huérfanos;
- backups de base y lifecycle de object storage.

Una credencial que haya sido compartida en un transcript o pegada en una UI no diseñada para secretos debe rotarse y reemplazarse por un `CredentialRef` administrado.

## 7. Riesgos principales

| Riesgo | Impacto | Mitigación recomendada |
|---|---|---|
| AGPL de OpenMontage | puede condicionar distribución/servicio de modificaciones | decisión legal antes del build; licencia alternativa o estrategia explícita de cumplimiento |
| Licencia de Remotion | posible Company License | validar entidad/uso con términos vigentes |
| “Editar snapshot” entendido como editar píxeles | promesa técnicamente falsa | definir SceneDocument y marcar escenas raster como edición limitada |
| Regeneración cambia guion y duración | cascadas costosas y resultados obsoletos | diff, invalidación de dependencias, aprobación y presupuesto previo |
| Jobs de video duran más que HTTP | timeouts y duplicados | job lifecycle persistente, polling/callback, idempotencia |
| Modelos/capabilities cambian | formularios y routing quedan obsoletos | capability discovery por provider/model y feature flags |
| Helios aún es conceptual | retraso, licencia o calidad incierta | spike aislado y benchmark antes de prometerlo como producción |
| Secretos en browser/logs | compromiso de cuentas y gasto | secret manager, redacción y backend-only calls |
| Auto-mode sin límites | gasto o publicación incorrecta | policy por run, stop conditions y gate de publish |
| Paridad editor-render | preview diferente al MP4 | renderer y schema compartidos, tests visuales por revisión |

## 8. Roadmap recomendado

### Fase 0 — decisiones y contratos (1–2 semanas)

- resolver postura de licencias OpenMontage/Remotion/Helios;
- decidir single-tenant vs SaaS multi-tenant;
- congelar `BoardState v1`, `SceneDocument v1` y provider contracts;
- hacer spike Helios sobre Modal y verificar Veo/ElevenLabs con credenciales de prueba;
- definir SLO, presupuesto y políticas de datos.

**Exit criteria:** decisiones de licencia, ADRs y prototipo de una escena estructurada reproducible en Player y render.

### Fase 1 — web shell + Backlot escribible por comandos (3–5 semanas)

- auth, workspaces, projects;
- API, Postgres, object storage y SSE;
- Backlot dentro del nuevo shell conservando su experiencia;
- runs, stage runs, approvals y presets de auto-mode;
- chat persistente básico que emite comandos.

**Exit criteria:** un run existente se ve en Backlot, se pausa, se aprueba desde web y se reanuda sin proceso bloqueado.

### Fase 2 — editor semántico (5–8 semanas)

- SceneDocument y migraciones;
- Player + canvas de selección + inspector;
- texto/color/tipografía/mover/resize/capas/timing;
- undo/redo, autosave, revisions, before/after y visual regression tests;
- upload de imágenes con roles.

**Exit criteria:** una escena se edita en web, se vuelve a renderizar y el MP4 coincide con la previsualización dentro de tolerancias definidas.

### Fase 3 — regeneración agéntica y sincronización (3–5 semanas)

- selección de escena/nodo;
- patches validados, invariants y diff;
- modos `visual_only`, `propose_script_patch`, `cascade`;
- invalidación de dependencias y aprobación por versión;
- grill-me y modos de conversación.

**Exit criteria:** regenerar una escena no destruye la versión aprobada y una modificación de guion deja trazabilidad completa de la cascada.

### Fase 4 — provider hub y hardening (4–7 semanas)

- Settings/vault, voice browser y previews ElevenLabs;
- Helios Modal provider y Veo Vertex provider asíncronos;
- capability discovery, feature flags, routing/fallback y cost ledger;
- reconciliación, rate limits, observabilidad, backups y QA de seguridad.

**Exit criteria:** proveedores se habilitan/deshabilitan sin deploy, secretos no salen del backend y los jobs sobreviven reinicios.

Las duraciones son rangos de discovery, no compromisos: dependen principalmente de tenancy, alcance del editor y madurez real de Helios.

## 9. Decisiones que deben tomarse en el brainstorming

1. **Producto:** ¿SaaS multiusuario, instancia privada por cliente o herramienta interna? Es la decisión con mayor impacto en auth, tenancy, licencia y operación.
2. **Licencia:** ¿se puede publicar las modificaciones exigibles, se buscará licencia comercial/alternativa o se cambiará el motor?
3. **Editor:** ¿solo escenas generadas desde templates/SceneDocument o también se promete editar cualquier snapshot? Se recomienda lo primero.
4. **Paridad:** ¿el editor controla layout solamente o también keyframes, easing y timeline? Para MVP: layout + estilos + timings simples.
5. **Agente:** ¿provider-neutral o ligado a un único LLM? Se recomienda contrato neutral y skills versionadas.
6. **Auto-mode:** ¿qué gates nunca se saltan? Recomendación inicial: publish y aumentos de presupuesto siempre requieren humano.
7. **Datos:** ¿los uploads pueden contener material confidencial de clientes? Esto define región, retención y proveedores permitidos.
8. **Helios:** ¿hay repositorio, pesos y licencia verificables? Sin esos datos no debe entrar en el camino crítico del MVP.

## Recomendación final

Construir **OpenMontage Studio Web** como control plane y editor sobre el motor existente, no como fork indiscriminado ni como exposición pública del servidor local. Mantener Backlot como una proyección reconocible; hacer que todas las mutaciones pasen por servicios de aplicación; elevar los artefactos del filesystem a versiones persistentes; convertir escenas en documentos estructurados; y tratar TTS/video como jobs de proveedores intercambiables.

El orden óptimo es:

1. licencia y modo de despliegue;
2. contratos (`SceneDocument`, jobs, approvals, provider capabilities);
3. web shell + Backlot + HITL;
4. editor semántico;
5. regeneración con IA;
6. Helios/Veo/ElevenLabs y auto-mode avanzado.

Empezar por Helios o por un canvas visual sin resolver los contratos de escena, artefactos y aprobación produciría una demo atractiva pero una plataforma difícil de mantener.
