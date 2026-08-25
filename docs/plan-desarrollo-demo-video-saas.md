# Plan de desarrollo por fases — Demo de SaaS agéntico de video

**Fecha:** 24 de agosto de 2026  
**Estado:** propuesta inicial para aprobación  
**Documento relacionado:** [research-yc-grade-video-saas.md](./research-yc-grade-video-saas.md)

## 1. Objetivo

Construir una demo convincente de un SaaS agéntico que lleve al usuario desde un brief conversacional hasta un video educativo de marca, editable y publicable, con una experiencia moderna de conversación, edición directa, comparación y aprobación.

La demo debe demostrar dos ventajas difíciles de conseguir usando por separado un chatbot y un editor tradicional:

1. **Calidad audiovisual coherente:** guion, imágenes, branding, voz, subtítulos y ritmo se sienten como una sola producción.
2. **Corrección localizada:** el usuario puede señalar qué no le gusta y modificarlo o regenerarlo sin destruir el resto del video.

El objetivo no es construir inicialmente un reemplazo completo de CapCut o Canva. El objetivo es resolver extraordinariamente bien un flujo delimitado:

> De un brief aprobado a un video educativo de marca de 5–10 minutos, editable y listo para publicar, en menos de 30 minutos de tiempo de producción y con menos de 10 minutos de intervención humana.

## 2. Supuestos de capacidad

Para dimensionar la primera versión se asume:

- 30 usuarios registrados mediante invitación.
- 5–10 usuarios concurrentes en picos.
- Hasta 5 producciones activas simultáneamente.
- Videos de 5–10 minutos, principalmente compuestos por imágenes, texto, voz, subtítulos y movimiento determinista.
- Generación de clips premium solo como feature flag y para escenas puntuales.
- Un máximo inicial configurable de 2 renders finales concurrentes.
- Archivos subidos directamente a GCS mediante URLs firmadas; no atraviesan Vercel ni FastAPI.

La arquitectura no debe necesitar un rediseño para pasar de 30 a varios cientos de usuarios. La expansión se realizará aumentando workers, colas y cuotas, no separando prematuramente el dominio en microservicios.

## 3. Definición de éxito de la demo

La demo se considera exitosa solo si cumple conjuntamente los siguientes criterios.

### 3.1 Calidad del video

- Exportación Full HD 1920×1080, H.264 y audio AAC.
- Sin frames negros, media faltante, texto cortado ni elementos fuera de safe areas.
- Branding consistente en todas las escenas.
- Voz cálida y natural, con diccionario de pronunciación por proyecto.
- Subtítulos sincronizados y legibles.
- Cobertura completa del guion aprobado.
- Ritmo visual suficiente: ningún visual estático permanece demasiado tiempo sin intención narrativa.
- Las escenas clave pueden generar dos alternativas y compararse antes de pagar el render final.
- Preview y render final mantienen paridad visual dentro de una tolerancia definida por golden frames.

### 3.2 Experiencia de usuario

- El usuario entiende qué hacer sin capacitación formal.
- El primer feedback visual aparece antes de intentar producir el video completo.
- Cada operación costosa muestra costo y tiempo estimados.
- Seleccionar una escena u objeto contextualiza automáticamente la conversación.
- Undo/redo local responde en menos de 100 ms.
- El canvas mantiene una interacción fluida en el proyecto de referencia.
- Las aprobaciones aparecen dentro del contexto creativo, no en un panel administrativo separado.
- Los fallos indican causa, etapa afectada y acción posible; no muestran únicamente un error genérico.

### 3.3 Confiabilidad

- Una recarga del navegador no pierde ediciones confirmadas.
- Un deploy no pierde una producción en curso.
- Una aprobación duplicada no ejecuta dos veces la siguiente etapa.
- Un retry de proveedor no produce doble facturación lógica.
- Una escena puede regenerarse sin volver a ejecutar escenas no afectadas.
- El usuario puede cancelar una producción o rama pendiente.
- Cada artefacto conserva modelo, versión, prompt compilado, parámetros, costo y artefacto padre.

## 4. Arquitectura de despliegue

```text
                         Internet
                            │
                            ▼
                ┌───────────────────────┐
                │ Vercel                │
                │ Next.js Workbench     │
                │ CDN · SSR · streaming │
                └───────────┬───────────┘
                            │ HTTPS/SSE
                            ▼
                ┌───────────────────────┐
                │ FastAPI — Cloud Run   │
                │ Control plane         │
                └─────┬─────────┬───────┘
                      │         │
              ┌───────▼───┐ ┌──▼────────────┐
              │ Cloud SQL │ │ Temporal Cloud │
              │ Postgres  │ │ execution      │
              └───────────┘ └──────┬─────────┘
                                   │ task queues
                 ┌─────────────────┼──────────────────┐
                 ▼                 ▼                  ▼
          Python workers    Remotion renderer    Modal / providers
            Cloud Run          Cloud Run          Helios, Veo,
                                                 ElevenLabs, imagen
                 │                 │                  │
                 └─────────────────┴──────────────────┘
                                   │
                                   ▼
                               GCS + CDN
                         artefactos y proxies
```

### 4.1 Responsabilidad de Vercel

Vercel será exclusivamente el **experience plane**:

- aplicación Next.js;
- SSR, React Server Components y distribución estática;
- autenticación y sesión web;
- shell del Creative Workbench;
- streaming de respuestas conversacionales y estado;
- feature flags ligeros y analytics del frontend;
- preview mediante Remotion Player en el navegador.

Vercel soporta streaming en proyectos Next.js y escalado automático de SSR. Véase [Next.js on Vercel](https://vercel.com/docs/frameworks/full-stack/nextjs).

Vercel no será responsable de:

- renders finales;
- generación de imágenes o video;
- ejecución del pipeline;
- procesamiento prolongado de media;
- almacenamiento canónico de proyectos;
- uploads de media pasando por Vercel Functions.

Aunque Vercel ofrece funciones prolongadas, apoyarse en ellas para render o workflows mezclaría el frontend con el media plane y complicaría cancelación, retries y portabilidad.

### 4.2 Comunicación frontend–backend

- El navegador consume directamente `api.<dominio>` alojado en Cloud Run.
- FastAPI publica OpenAPI; el cliente TypeScript se genera automáticamente.
- Estado de trabajos mediante SSE inicialmente; polling con backoff como fallback.
- El frontend nunca recibe secretos de proveedores.
- Upload: `web → FastAPI solicita URL firmada → browser → GCS`.
- Download/preview: URL firmada o CDN con autorización según sensibilidad.
- Vercel Preview Deployments apuntan a un environment de staging aislado.

No se usará Vercel como proxy permanente de FastAPI o GCS. Esto evita duplicar transferencia, límites y puntos de fallo.

## 5. Módulos estratégicos

La arquitectura será un modular monolith con módulos profundos. Cada módulo concentra comportamiento detrás de una interface pequeña y estable.

### 5.1 `SceneDocument`

Interface canónica entre agente, canvas, timeline y renderer:

```text
validate(document) → ValidationResult
apply(document, commands, baseVersion) → SceneDocumentVersion
compile(document, target) → RenderPlan
```

Oculta migraciones de schema, invariantes temporales, safe areas, referencias de assets, branding y provenance.

### 5.2 `CreativeDirector`

```text
propose(context, selection, intent) → CreativeProposal
```

La propuesta contiene comandos tipados, explicación, impacto, costo estimado y requisitos de aprobación. PydanticAI es un adapter; el dominio no conoce el framework.

### 5.3 `ProductionWorkflow`

```text
start(projectVersion, policy) → RunId
signal(runId, decision) → RunStatus
cancel(runId) → RunStatus
```

Temporal será el adapter inicial. La interface oculta retries, signals, child workflows, compensaciones y versionado de ejecuciones.

### 5.4 `GenerationBroker`

```text
estimate(request, policy) → GenerationEstimate
submit(request, idempotencyKey) → GenerationJob
collect(jobId) → GeneratedArtifact
```

Concentra selección de proveedor, cuotas, circuit breakers, presupuesto, capabilities y fallback.

### 5.5 `QualityGate`

```text
evaluate(artifactVersion, qualityPolicy) → QualityReport
```

Combina validaciones deterministas, evaluadores multimodales y criterios humanos. Ningún score único puede aprobar automáticamente todos los aspectos del video.

### 5.6 `ArtifactStore`

```text
put(content, metadata) → ArtifactRef
derive(parentRef, content, provenance) → ArtifactVersion
resolve(ref) → SignedArtifactLocation
```

Es responsable de hashes, deduplicación, lineage, retención y localización en GCS.

## 6. Alcance funcional de la demo

### Incluido

- Registro por invitación y login Google.
- Organización/proyecto básico con aislamiento de tenant.
- Brief conversacional y modo `grill-me`.
- Guion estructurado con edición y aprobación.
- Plan de escenas y filmstrip.
- `SceneDocument` versionado.
- Canvas para seleccionar, mover, redimensionar y editar texto/imagen.
- Inspector de texto, color, tipografía, posición y branding.
- Timeline simple de escenas, narración y subtítulos.
- Upload de logos e imágenes propias.
- Regeneración localizada de una imagen o escena.
- Propuesta opcional de cambio de guion antes de hacer cascade.
- Comparación A/B.
- ElevenLabs como voz principal y un adapter alternativo de prueba.
- Un proveedor administrado de imagen.
- Veo y Helios detrás de feature flags, no necesarios para el golden path.
- HITL por etapa y auto-mode limitado por presupuesto.
- Preview Remotion y render final.
- Export MP4 y paquete de subtítulos.
- Cost ledger, audit trail y observabilidad.

### Fuera de alcance inicial

- Editor móvil completo.
- Edición frame-by-frame profesional.
- Multiplayer en tiempo real y CRDT.
- Marketplace de plugins o skills.
- Agente Hermes ejecutándose dentro del SaaS.
- Skills que se auto-modifican.
- Más de tres proveedores por capability.
- Fine-tuning de modelos.
- Render 4K.
- Música comercial integrada sin resolver derechos.
- Microservicio por bounded context.

## 7. Plan por fases

La duración supone un equipo de 3–5 personas con al menos una persona fuerte en frontend/editor, una en backend/workflows y una en IA/media. Con menos capacidad deben reducirse integraciones, no los quality gates.

### Fase 0 — Riesgos fundamentales y baseline

**Duración:** 2 semanas.  
**Objetivo:** eliminar las decisiones que podrían invalidar el producto antes de construir pantallas completas.

Entregables:

- ADR de Vercel para el frontend y GCP para control/media plane.
- Revisión legal de OpenMontage, Remotion, OpenVideo, fuentes y assets.
- Dataset dorado de 10 briefs y 3 videos de referencia terminados manualmente.
- `SceneDocument v0` con migración y 15–20 comandos.
- Spike PixiJS propio vs. OpenVideo.
- Spike Temporal Cloud vs. Hatchet.
- Composición Remotion que renderice texto, imagen, audio y subtítulos.
- Prueba de upload directo a GCS desde un Vercel Preview Deployment.
- Primer presupuesto de costo por video.

Criterios de salida:

- Un documento se edita, persiste, recarga y renderiza sin perder semántica.
- Preview y frame renderizado no presentan diferencias estructurales.
- El workflow se suspende, recibe una aprobación y continúa después de reiniciarse.
- Las licencias elegidas son compatibles con laboratorio y piloto comercial.
- Existe un benchmark de calidad y no solo una demo visual subjetiva.

### Fase 1 — Fundación de producto y tenancy

**Duración:** 2 semanas.  
**Objetivo:** disponer de un esqueleto desplegado y observable sobre el cual el equipo pueda trabajar en paralelo.

Entregables:

- Monorepo pnpm + uv con CI.
- Next.js desplegado en Vercel con preview por pull request.
- FastAPI y workers desplegados en Cloud Run.
- Cloud SQL PostgreSQL, GCS y Secret Manager.
- Login Google por invitación y tenants/proyectos.
- OpenAPI y cliente TS generado.
- ArtifactStore con URLs firmadas.
- Temporal namespace, task queues y workflow mínimo.
- OpenTelemetry con correlación `requestId`, `tenantId`, `projectId` y `runId`.
- Feature flags para Veo, Helios y providers experimentales.
- Presupuesto y cuotas iniciales por tenant.

Criterios de salida:

- Un usuario invitado crea un proyecto y sube un asset sin pasar por servidores frontend/backend.
- Ningún usuario puede consultar proyectos de otro tenant.
- Un job puede seguir ejecutándose con el navegador cerrado.
- Staging y producción usan secretos, buckets y bases separados.
- CI bloquea cambios que rompen OpenAPI, migraciones o reglas de dependencias.

### Fase 2 — Golden path de producción

**Duración:** 3 semanas.  
**Objetivo:** producir el primer video completo de referencia sin depender todavía de un editor sofisticado.

Entregables:

- Conversación para brief y `grill-me`.
- Generación estructurada de guion.
- Editor de guion con diff y aprobación.
- Shot plan y filmstrip de baja resolución.
- BrandKit y StyleBible por proyecto.
- Generación de imágenes con provenance.
- Narración ElevenLabs y diccionario de pronunciación.
- Forced alignment para subtítulos y timing.
- Composición Remotion y export Full HD.
- HITL en guion, filmstrip y render final.
- Auto-mode con costo máximo y stop conditions.
- Estado de progreso en tiempo real y recuperación de errores.

Criterios de salida:

- Un brief produce un video de 5–10 minutos de extremo a extremo.
- Cada etapa puede reanudarse sin repetir trabajo aceptado.
- El video cumple QC técnico básico automáticamente.
- El costo real queda asociado a proyecto, escena, provider y artefacto.
- El tiempo hasta filmstrip visible es menor de 5 minutos en el caso dorado.
- El tiempo total hasta primer corte es menor de 30 minutos, excluyendo una cola externa degradada.

### Fase 3 — Creative Workbench y UX diferenciada

**Duración:** 3 semanas.  
**Objetivo:** demostrar que editar con conversación y manipulación directa es más rápido que rehacer prompts completos.

Entregables:

- Layout Chat + Canvas + Inspector + Timeline.
- Selección contextual de escena, elemento o rango temporal.
- Move, resize, rotate, snap, keyboard nudging y edición inline.
- Inspector de texto, color, tipografía, alineación, asset y timing.
- Undo/redo basado en `SceneCommand`.
- Autosave, optimistic concurrency y recuperación de conflicto.
- Point-to-regenerate.
- Opciones `visual only`, `propose script change` y `cascade`.
- Comparación A/B y diff semántico.
- Command palette y shortcuts.
- Aprobaciones inline y vista de costo/tiempo antes de aplicar.
- Estados de loading, empty, partial failure y retry diseñados.

Criterios de salida:

- Un usuario nuevo corrige texto, layout e imagen sin asistencia del equipo.
- Regenerar una escena no modifica escenas no seleccionadas.
- Undo mezcla correctamente comandos humanos y propuestas del agente.
- El proyecto de referencia conserva interacción fluida con 100+ elementos.
- Cinco pruebas moderadas de usabilidad completan las tareas críticas sin bloqueo.
- Al menos 80% de participantes entiende la diferencia entre cambio visual y cascade.

### Fase 4 — Quality loop audiovisual

**Duración:** 3 semanas.  
**Objetivo:** pasar de “video generado correctamente” a “video que el usuario desea publicar”.

Entregables:

- `QualityPolicy` versionada.
- Validaciones de codec, duración, resolución, audio y frames corruptos.
- Validaciones de safe areas, overflow, contraste, logo y subtítulos.
- Cobertura de guion, repetición visual y ritmo.
- ContinuityBible para sujetos, locaciones, producto, vestuario, paleta y estilo.
- Best-of-N solamente en escenas clave o rechazadas.
- Evaluación multimodal con findings explicables.
- Comparación humana pairwise integrada.
- Quality dashboard interno con costo, latencia y aceptación por provider.
- Shadow evaluation para modelos nuevos.
- Golden frames y regresión visual en CI.

Criterios de salida:

- Cero fallos técnicos conocidos en los videos dorados.
- Más de 70% de escenas aceptadas sin regeneración en el dataset inicial.
- El render final no introduce regresiones respecto al preview aprobado.
- Un proveedor nuevo puede evaluarse sin cambiar el dominio.
- Los findings indican elemento, instante y acción sugerida.
- Una revisión humana ciega prefiere la salida del sistema frente al baseline manual acordado en una mayoría práctica de casos.

### Fase 5 — Hardening y demo con 30 usuarios

**Duración:** 2 semanas.  
**Objetivo:** ejecutar la demo sin intervención operativa constante y obtener evidencia para decidir el siguiente ciclo.

Entregables:

- Pruebas E2E de los tres journeys principales.
- Workflow replay tests y compatibilidad de deploys.
- Fault injection sobre retries, duplicados, cancelación y cuotas.
- Load test de 30 usuarios registrados, 10 sesiones concurrentes y 5 producciones activas.
- Provider queues, rate limits y circuit breakers.
- Runbooks de incidentes y dashboard operativo.
- Onboarding de menos de 3 minutos.
- Proyecto demo cuidadosamente producido y tres briefs alternativos.
- Feedback in-product y analytics de funnel.
- Política de retención/borrado y audit log.
- Go/no-go de licencias Remotion y herramientas comerciales antes del piloto.

Criterios de salida:

- 95% de acciones interactivas no generativas responde por debajo de 500 ms en p95.
- 99% de comandos aceptados no se pierden.
- Más de 95% de renders termina sin intervención manual de ingeniería.
- El sistema absorbe la carga prevista sin incumplir cuotas o presupuesto.
- Un fallo de provider queda aislado y permite retry o alternativa.
- Al menos 20 de los 30 usuarios invitados completan el journey principal.
- Al menos 10 producen un video que declaran utilizable o publicable con cambios menores.

## 8. Calidad: estrategia práctica para una demo excelente

La demo no debe intentar maximizar la cantidad de contenido generado. Debe concentrar presupuesto y atención en las escenas que más afectan la percepción.

### Niveles de producción por escena

1. Texto, diagramas y formas deterministas.
2. Imagen propia o stock con movimiento de cámara determinista.
3. Imagen generada consistente con BrandKit y ContinuityBible.
4. Dos candidatos para una escena clave.
5. Clip Veo/Helios únicamente cuando el movimiento sea narrativamente necesario.

### Video insignia

Antes de abrir la demo a usuarios se producirá un video insignia de 7–10 minutos que recorra todas las capacidades:

- introducción potente;
- identidad visual consistente;
- fotografías realistas;
- diagramas y cifras legibles;
- voz y subtítulos de alta calidad;
- una escena regenerada visualmente;
- una propuesta de cambio de guion;
- comparación A/B;
- aprobación y export final.

Este video será parte del dataset dorado. No debe depender de hacks que no funcionen con los otros briefs de prueba.

## 9. Testing obligatorio

```text
TypeScript     Vitest + fast-check
React/editor   Vitest Browser + Testing Library
Python         pytest + Hypothesis
Contracts      OpenAPI + Schemathesis
Database       Testcontainers PostgreSQL
Workflow       Temporal test server + replay
E2E            Playwright
Visual         golden frames + SSIM/LPIPS
Providers      fakes + contract tests + live canary presupuestado
Video/AI       dataset versionado + pairwise humano + métricas técnicas
Load           k6 o equivalente
```

Las reglas de dependencias del monorepo deben comprobarse automáticamente. El dominio no puede importar Vercel, Temporal, Remotion, Vertex, ElevenLabs ni SDKs de almacenamiento.

## 10. Estrategia de escalamiento

### De 30 a 300 usuarios

- Aumentar réplicas de FastAPI y workers.
- Separar task queues por capability y proveedor.
- Autoscaling por backlog, no solo por CPU.
- Límites de concurrencia por proveedor y tenant.
- Proxies de baja resolución para edición.
- Cache por hash de contenido y deduplicación.
- Pooling controlado de Cloud SQL.
- Continuar como modular monolith.

### De 300 a 3,000 usuarios

- Separar renderer y GPU workers por región/capability.
- Read replicas o proyecciones para dashboards.
- CDN y lifecycle policies de artefactos.
- Reservations y warm pools solo donde las métricas lo justifiquen.
- Extraer un módulo únicamente cuando tenga una necesidad independiente de escalado, ownership o aislamiento.
- Introducir colaboración Yjs si existe demanda real.

### Señales para extraer un módulo

- Necesita escalar 10× de forma independiente.
- Tiene un perfil de seguridad o datos diferente.
- Sus fallos degradan partes no relacionadas del producto.
- Un equipo separado necesita ownership y cadence propios.
- La interface ya es estable y existen al menos dos adapters o consumidores reales.

## 11. Métricas de decisión

### North Star

**Tiempo humano hasta el primer corte publicable.**

### Métricas primarias

- Tiempo hasta filmstrip.
- Tiempo hasta primer corte editable.
- Porcentaje de escenas aceptadas al primer intento.
- Costo por minuto aprobado.
- Tiempo humano de corrección.
- Ratio de propuestas del agente aceptadas, editadas y revertidas.
- Porcentaje de videos exportados/publicados.

### Guardrails

- Tasa de fallos de render.
- Costo máximo por proyecto.
- Cascadas inesperadas por edición.
- Latencia p95 del editor y del control plane.
- Incidentes de aislamiento de tenant: objetivo cero.
- Calidad preferida frente al baseline.

## 12. Riesgos y mitigaciones

| Riesgo | Impacto | Mitigación |
|---|---|---|
| Preview y render divergen | Alto | Remotion Player, renderer conformance y golden frames desde Fase 0 |
| El editor consume todo el calendario | Alto | Scope delimitado y spike OpenVideo/PixiJS con kill criteria |
| La calidad depende de prompts frágiles | Alto | BrandKit, ContinuityBible, dataset, best-of-N y evals |
| Costos de providers crecen sin control | Alto | Estimate, budgets, reservas, idempotencia y cost ledger |
| Workflow duplica trabajo | Alto | Temporal, keys idempotentes, hashes y reconciliación |
| Vercel se usa como backend multimedia | Medio | Límite arquitectónico explícito y uploads directos a GCS |
| Licencias bloquean el piloto | Alto | Revisión en Fase 0 y gate comercial en Fase 5 |
| Se construye para escala hipotética | Medio | Modular monolith y extracción guiada por métricas |
| 30 usuarios no representan PMF | Alto | Instrumentar aceptación, publicación y recurrencia desde la demo |

## 13. Secuencia crítica y decisión final

```text
SceneDocument + renderer parity
            ↓
workflow durable + artifacts
            ↓
golden path de video completo
            ↓
edición localizada y UX
            ↓
quality loop
            ↓
hardening + demo de 30 usuarios
```

La secuencia no debe invertirse. Construir una UI visualmente completa antes de validar `SceneDocument`, render parity y workflows produciría un prototipo atractivo pero difícil de convertir en producto.

La demo estará lista cuando el sistema demuestre repetibilidad, no cuando un único video cuidadosamente preparado se vea bien. El estándar mínimo son tres videos distintos, producidos desde briefs nuevos, que mantengan calidad, editabilidad y trazabilidad con el mismo flujo.

