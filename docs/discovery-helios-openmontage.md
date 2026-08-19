# Discovery técnico — Plataforma agéntica para generación de videos educativos con Claude + OpenMontage + Helios-Distilled + Modal

**Fecha:** 18 de agosto de 2026  
**Estado:** Discovery / propuesta inicial  
**Objetivo:** Explorar una arquitectura agéntica para producir videos educativos personalizados en español, orientados a microempresarios y PYMEs que quieran aprender a adoptar Inteligencia Artificial en sus negocios.

---

## 1. Resumen ejecutivo

La propuesta consiste en construir una plataforma de generación de contenido educativo en la que **Claude actúe como instructor, guionista y director de producción**, utilizando **OpenMontage como framework de producción audiovisual**, **Helios-Distilled como motor de generación visual**, **Modal como infraestructura GPU serverless**, y herramientas deterministas como **Remotion, FFmpeg y capturas reales de interfaces** para las partes donde la precisión visual sea crítica.

La idea central no es construir simplemente un “generador de videos con IA”, sino un **AI Instructional Studio** capaz de:

- comprender el perfil y objetivo de aprendizaje de una PYME;
- generar una microlección adaptada a su rubro;
- decidir cómo explicar cada concepto;
- escoger automáticamente el mejor tipo de recurso visual;
- producir las escenas;
- generar narración en español;
- componer el video;
- revisar el resultado;
- entregar un video educativo personalizado.

La arquitectura propuesta separa claramente:

- **razonamiento y pedagogía** → Claude;
- **orquestación audiovisual** → OpenMontage;
- **video generativo** → Helios-Distilled;
- **GPU bajo demanda** → Modal;
- **UI, texto, diagramas y tutoriales exactos** → Remotion / screenshots;
- **voz** → TTS;
- **edición y render** → FFmpeg / Remotion.

---

# 2. Problema identificado

Los microempresarios y pequeñas empresas suelen recibir capacitaciones de IA demasiado genéricas.

Un curso típico puede enseñar:

> “Cómo usar ChatGPT para mejorar tu negocio.”

Pero esa explicación puede resultar abstracta para negocios muy diferentes entre sí.

Por ejemplo, la misma capacitación debería adaptarse de forma distinta para:

- una bodega;
- un restaurante;
- un salón de belleza;
- una tienda de ropa;
- una pequeña empresa de servicios;
- un taller automotriz;
- un emprendimiento de comercio electrónico.

La oportunidad está en transformar un curso genérico en una experiencia contextualizada.

Ejemplo:

```text
Curso base:
"Cómo usar IA para responder consultas de clientes"

                ↓ personalización

Bodega:
"¿Tienen leche?"
"¿Hasta qué hora atienden?"

Restaurante:
"¿Cuál es el menú?"
"¿Hacen delivery?"

Salón:
"¿Cuánto cuesta el corte?"
"¿Tienen cita a las 6?"
```

El objetivo es que el emprendedor sienta que el contenido fue creado específicamente para su negocio.

---

# 3. Hipótesis principal

La hipótesis del discovery es:

> Un agente educativo puede producir videos de capacitación personalizados para PYMEs si combina razonamiento pedagógico, generación audiovisual, recursos deterministas y generación de video bajo demanda.

La arquitectura no debe depender exclusivamente de un modelo de video.

Helios-Distilled debe funcionar como **una herramienta dentro de un sistema de producción**, no como el sistema completo.

---

# 4. Arquitectura conceptual

```text
                    PYME / EMPRENDEDOR
                           │
                           │
              "Quiero aprender a usar IA
               para mejorar mis ventas"
                           │
                           ▼
                    CLAUDE / INSTRUCTOR
                           │
             ┌─────────────┼─────────────┐
             │             │             │
             ▼             ▼             ▼
        Perfil PYME   Objetivo       Nivel digital
             │          pedagógico
             └─────────────┬─────────────┘
                           ▼
                    Diseño de lección
                           │
                           ▼
                         Guion
                           │
                           ▼
                    Scene Planning
                           │
       ┌───────────────────┼───────────────────┐
       │                   │                   │
       ▼                   ▼                   ▼
     Helios              Remotion          Captura real
  Video generativo     UI / gráficos       de software
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
                           ▼
                        TTS ES
                           │
                           ▼
                      OpenMontage
                           │
                           ▼
                    FFmpeg / Render
                           │
                           ▼
                   VIDEO EDUCATIVO
```

---

# 5. Rol de Claude

Claude sería el componente de razonamiento principal.

No solo funcionaría como un LLM para generar texto.

Su rol sería:

```text
Claude
│
├── profesor
├── diseñador instruccional
├── investigador
├── guionista
├── director audiovisual
├── planner
├── evaluador
└── coordinador de tools
```

Claude recibe el objetivo general y convierte ese objetivo en una secuencia de decisiones.

Ejemplo:

```text
Usuario:

"Crea una microlección de cuatro minutos para
dueños de pequeñas bodegas peruanas sobre cómo
utilizar IA para responder preguntas frecuentes."
```

Claude podría ejecutar:

```text
1. Identificar audiencia.
2. Identificar nivel de conocimiento.
3. Definir objetivo pedagógico.
4. Seleccionar ejemplos relevantes.
5. Crear estructura de la lección.
6. Escribir guion.
7. Dividir el guion en escenas.
8. Clasificar cada escena.
9. Seleccionar herramienta audiovisual.
10. Generar assets.
11. Generar narración.
12. Componer.
13. Revisar.
14. Renderizar.
```

---

# 6. Por qué OpenMontage

OpenMontage es interesante porque permite tratar la producción audiovisual como un workflow agéntico.

En lugar de construir desde cero:

```text
LLM
↓
video
```

se puede trabajar con una estructura más rica:

```text
brief
↓
research
↓
script
↓
scene plan
↓
asset generation
↓
voice
↓
editing
↓
review
↓
render
```

Esto permite convertir Claude en un verdadero director de producción.

---

# 7. OpenMontage como “AI Instructional Studio”

La propuesta sería extender OpenMontage ligeramente.

No convertirlo en otro producto completamente distinto.

Añadiríamos principalmente:

```text
OpenMontage
│
├── capabilities existentes
│
├── education skills
│
└── Helios provider/tool
```

El objetivo es evolucionarlo conceptualmente de:

```text
AI Video Studio
```

a:

```text
AI Instructional Studio
```

---

# 8. Education Skills

Se podría crear un conjunto de skills específico para contenido educativo.

Ejemplo:

```text
skills/
└── education/
    ├── microlearning.md
    ├── pyme-persona.md
    ├── spanish-latam.md
    ├── learning-objectives.md
    ├── examples-first.md
    ├── assessment.md
    └── visual-pedagogy.md
```

---

## 8.1 microlearning.md

Principios:

- una lección debe tener un objetivo principal;
- introducir máximo 2–3 conceptos nuevos;
- comenzar con un problema real;
- explicar mediante ejemplos;
- evitar jerga innecesaria;
- incluir una aplicación concreta;
- cerrar con recapitulación;
- terminar con una acción que el estudiante pueda ejecutar.

---

## 8.2 pyme-persona.md

Claude debería considerar:

```text
tipo de negocio
ubicación
nivel digital
herramientas actuales
cantidad de empleados
canales de venta
problemas operativos
nivel de conocimiento de IA
```

Esto permite adaptar los ejemplos.

---

## 8.3 spanish-latam.md

El contenido debe estar:

- en español latinoamericano;
- con lenguaje sencillo;
- evitando traducciones literales de términos técnicos;
- usando analogías empresariales;
- explicando siglas;
- utilizando ejemplos cercanos a PYMEs.

---

# 9. Helios-Distilled

Helios-Distilled sería utilizado como motor visual generativo.

Su función no sería crear todo el video.

Sería especialmente útil para:

```text
storytelling
+
B-roll
+
situaciones empresariales
+
escenas humanas
+
contextualización
```

Ejemplos:

```text
- dueña de una bodega atendiendo clientes;
- emprendedor revisando pedidos;
- restaurante recibiendo reservas;
- trabajador revisando inventario;
- dueño de negocio organizando información;
- equipo pequeño utilizando herramientas digitales.
```

---

# 10. Lo que NO debería generar Helios

Helios no debería utilizarse para contenido donde la precisión sea esencial.

Evitar:

```text
interfaces exactas
texto
menús
botones
tablas
dashboards
diagramas
tutoriales paso a paso
capturas de ChatGPT
interfaces de CRM
```

Un modelo generativo puede inventar:

- botones;
- nombres;
- texto ilegible;
- posiciones incorrectas;
- elementos que no existen.

En educación esto puede generar desinformación.

---

# 11. Clasificador de escenas

Claude debería clasificar cada escena antes de producirla.

Arquitectura:

```text
                     Scene
                       │
             ┌─────────┼─────────┐
             │         │         │
             ▼         ▼         ▼
        storytelling tutorial   conceptual
             │         │         │
             ▼         ▼         ▼
          Helios     Capture   Remotion
```

Política más detallada:

```text
Si la escena muestra:
personas
emociones
negocios
contexto
storytelling
B-roll

→ Helios


Si la escena muestra:
ChatGPT
WhatsApp
CRM
ERP
Google Sheets
pantalla real

→ browser / screenshot / screen capture


Si la escena muestra:
workflow
conceptos
cifras
diagramas
texto
comparaciones

→ Remotion


Si necesita ambientación genérica:

→ stock footage
```

---

# 12. Ejemplo completo de una lección

## Curso

**IA para aumentar las ventas de tu negocio**

## Lección

**Cómo utilizar IA para responder consultas de clientes**

---

## Escena 1 — Problema

Narración:

> Muchos pequeños negocios pierden varias horas al día respondiendo las mismas preguntas.

Visual:

```text
HELlOS
```

Prompt interno:

```text
Small Peruvian neighborhood store.
The owner is serving customers while receiving
many customer inquiries on her phone.
Natural documentary style.
```

---

## Escena 2 — Ejemplo

Narración:

> Preguntas como “¿hasta qué hora atienden?”, “¿tienen este producto?” o “¿cuánto cuesta?” pueden repetirse muchas veces.

Visual:

```text
Remotion
```

Mostrar:

```text
Cliente
 ↓
WhatsApp
 ↓
Pregunta
 ↓
Negocio
```

---

## Escena 3 — Concepto

Narración:

> Una herramienta de IA puede ayudarte a preparar respuestas basadas en información real de tu negocio.

Visual:

```text
Remotion
```

Workflow:

```text
Consulta cliente
       ↓
Información negocio
       ↓
       IA
       ↓
Respuesta sugerida
       ↓
Emprendedor revisa
```

---

## Escena 4 — Tutorial

Narración:

> Veamos cómo crear un asistente sencillo usando ChatGPT.

Visual:

```text
captura real de ChatGPT
```

Pasos:

```text
Crear proyecto
↓
Agregar información del negocio
↓
Crear instrucciones
↓
Probar preguntas
```

---

## Escena 5 — Resultado

Narración:

> Ahora puedes responder más rápido y dedicar más tiempo a vender y atender a tus clientes.

Visual:

```text
Helios
```

Mismo personaje del inicio trabajando con menos interrupciones.

---

# 13. Personalización por rubro

Una de las oportunidades más importantes es reutilizar una misma estructura pedagógica.

```text
                CURSO BASE
                   │
         "IA para ventas"
                   │
         ┌─────────┼─────────┐
         ▼         ▼         ▼
      Bodega    Restaurante  Salón
         │         │         │
      ejemplos  ejemplos   ejemplos
         │         │         │
      visuales  visuales   visuales
         └─────────┼─────────┘
                   ▼
               Render
```

Esto permite producir variaciones sin rediseñar el curso desde cero.

---

# 14. Idioma español

El idioma del curso final debe ser español.

Sin embargo, no es necesario que todas las herramientas internas trabajen en español.

Pipeline:

```text
Usuario
ESPAÑOL
   ↓
Claude
guion en español
   ↓
Claude
visual prompts en inglés
   ↓
Helios
   ↓
video
```

La narración permanece en español.

Esto permite desacoplar:

```text
idioma pedagógico
≠
idioma óptimo del modelo visual
```

---

# 15. TTS

La voz debería ser un componente separado.

Pipeline:

```text
Guion
 ↓
TTS
 ↓
audio.wav
```

El TTS debería permitir:

- español latino;
- velocidad natural;
- múltiples voces;
- tono pedagógico;
- pronunciación controlada;
- generación por escenas.

Idealmente:

```text
Narración
+
timestamps
+
subtítulos
```

---

# 16. Subtítulos

Los subtítulos deberían ser obligatorios.

Razones:

- accesibilidad;
- comprensión;
- reproducción sin sonido;
- refuerzo pedagógico;
- consumo desde dispositivos móviles.

Formato:

```text
SRT / VTT
```

o renderizados directamente mediante Remotion.

---

# 17. Modal como infraestructura

Modal sería responsable de ejecutar Helios-Distilled en GPU bajo demanda.

Arquitectura:

```text
OpenMontage
     │
     ▼
Helios Tool
     │
     ▼
Modal API
     │
     ▼
GPU
     │
     ▼
Helios-Distilled
     │
     ▼
scene.mp4
```

La ventaja fundamental:

```text
request
 ↓
GPU ON
 ↓
generation
 ↓
GPU OFF
```

No sería necesario mantener una H100 encendida permanentemente.

---

# 18. Configuración computacional inicial

Configuración recomendada para pruebas de calidad:

```text
GPU:
H100 80 GB

RAM:
32–64 GB

CPU:
4–8 cores

dtype:
BF16

Storage:
Modal Volume / cache del modelo
```

Alternativa para benchmark de costo:

```text
L40S
48 GB VRAM
```

La decisión debería basarse en mediciones reales de:

```text
costo
latencia
calidad
FPS generados
cold start
```

---

# 19. Helios Tool

La integración con OpenMontage debería ser pequeña.

Ejemplo conceptual:

```text
tools/
└── helios_video.py
```

Interfaz:

```python
generate_video(
    prompt,
    duration,
    aspect_ratio,
    seed,
    reference_image=None
)
```

Claude no debería preocuparse por:

```text
CUDA
VRAM
workers
GPU
container
weights
```

Para Claude simplemente existiría:

```text
generate_video(...)
```

---

# 20. Arquitectura desacoplada

```text
                  CLAUDE
                     │
            Scene Planner
                     │
      ┌──────────────┼──────────────┐
      │              │              │
      ▼              ▼              ▼
HeliosTool      RemotionTool    CaptureTool
      │              │              │
      ▼              ▼              ▼
   Modal          Node.js        Browser
      │
      ▼
 Helios GPU
      │
      └──────────────┬──────────────┘
                     ▼
                  Assets
                     │
                     ▼
                OpenMontage
                     │
                     ▼
                 FFmpeg
                     │
                     ▼
                 Final.mp4
```

---

# 21. Uso de Claude Code

Para este proyecto, Claude Code tiene ventajas frente a una sesión puramente conversacional.

Claude Code puede:

- leer el repositorio;
- crear archivos;
- ejecutar Python;
- lanzar scripts;
- ejecutar FFmpeg;
- ejecutar Remotion;
- llamar APIs;
- revisar outputs;
- mantener contexto del proyecto;
- utilizar skills;
- seguir instrucciones de `CLAUDE.md`.

---

# 22. CLAUDE.md

El proyecto debería definir claramente la política audiovisual.

Ejemplo conceptual:

```md
# Educational Video Production Rules

Claude acts as both instructional designer and production director.

## Pedagogy

Every lesson must:
- have one primary learning objective;
- introduce no more than three new concepts;
- use simple Spanish;
- use examples relevant to SMEs;
- include one practical demonstration;
- end with a recap and actionable next step.

## Scene selection

Use Helios for:
- storytelling;
- business scenarios;
- people;
- B-roll;
- contextual scenes.

Use screenshots or browser capture for:
- software tutorials;
- exact UI;
- ChatGPT workflows;
- CRM or ERP screens.

Use Remotion for:
- diagrams;
- charts;
- text;
- workflows;
- comparisons.

Do not generate UI tutorials with diffusion models.

## Tool routing

Do not call multiple asset-generation tools for the same scene unless the first result is inadequate.
```

---

# 23. Flujo completo

```text
USER
 │
 │ "Quiero aprender IA para ventas"
 ▼
CLAUDE
 │
 ├── identifica audiencia
 ├── identifica problema
 └── define objetivo
 │
 ▼
COURSE PLAN
 │
 ▼
SCRIPT
 │
 ▼
SCENE PLAN
 │
 ├───────────────┬──────────────┬──────────────┐
 ▼               ▼              ▼              ▼
Helios         Remotion       Capture         Stock
 │               │              │              │
 └───────────────┴───────┬──────┴──────────────┘
                         ▼
                       ASSETS
                         │
                         ▼
                        TTS
                         │
                         ▼
                     SUBTITLES
                         │
                         ▼
                    OPENMONTAGE
                         │
                         ▼
                       REVIEW
                         │
                         ▼
                      RENDER
                         │
                         ▼
                   VIDEO FINAL
```

---

# 24. QA agéntico

Una ventaja importante sería permitir que Claude revise el video antes de declararlo terminado.

Claude puede validar:

```text
¿El video cumple el objetivo?
¿La narración corresponde a las escenas?
¿Las interfaces son correctas?
¿Hay texto ilegible?
¿El español es natural?
¿El contenido es demasiado técnico?
¿El ejemplo es relevante?
¿Existen afirmaciones incorrectas?
```

Pipeline:

```text
Render
  ↓
Review Agent
  ↓
PASS / FAIL
       │
       ▼
correcciones
       │
       ▼
nuevo render
```

---

# 25. Artefactos del pipeline

Cada producción debería dejar artefactos reproducibles.

Ejemplo:

```text
project/
│
├── brief.yaml
├── learning_objectives.yaml
├── script.md
├── scenes.yaml
├── assets.yaml
├── narration/
├── video/
├── screenshots/
├── subtitles/
├── render/
└── review.md
```

Esto permite:

- auditar;
- modificar;
- regenerar;
- mantener versiones;
- reutilizar assets;
- revisar errores.

---

# 26. Ventajas del enfoque

## 26.1 Personalización

El contenido puede adaptarse a:

```text
rubro
país
nivel digital
objetivo
herramientas
problema
```

---

## 26.2 Producción bajo demanda

No se necesita producir previamente cientos de variantes.

```text
curso base
+
perfil
+
generación
=
curso personalizado
```

---

## 26.3 Costos variables

La GPU se utiliza únicamente cuando hay generaciones.

---

## 26.4 Mayor precisión

Las interfaces no son generadas por difusión.

---

## 26.5 Reutilización

Un módulo educativo puede servir para múltiples industrias.

---

# 27. Riesgos

## 27.1 Calidad inconsistente de video generativo

Helios puede producir:

- artefactos;
- personas inconsistentes;
- objetos extraños;
- movimientos incorrectos.

Mitigación:

```text
reference images
seed control
QA
regeneración selectiva
```

---

## 27.2 Alucinaciones pedagógicas

Claude podría generar explicaciones incorrectas.

Mitigación:

```text
sources
RAG
review
fact checking
```

---

## 27.3 Costo por regeneraciones

Una escena puede necesitar varias generaciones.

Debe medirse:

```text
cost per accepted scene
```

y no solamente:

```text
cost per generation
```

---

## 27.4 Cold starts

Modal puede requerir cargar pesos grandes.

Mitigaciones:

- volumes;
- caching;
- warm containers;
- batching.

---

## 27.5 Consistencia visual

Mantener el mismo personaje durante varias escenas puede ser difícil.

Mitigación:

```text
I2V
reference image
style guide
character assets
```

---

# 28. Métricas que deberían medirse

## Infraestructura

```text
GPU seconds
cold start
generation latency
FPS
VRAM
RAM
```

## Producto

```text
cost/video
cost/minute
cost/accepted scene
render time
regeneration rate
```

## Calidad

```text
visual quality
temporal consistency
instruction accuracy
audio quality
subtitle accuracy
```

## Educación

```text
completion rate
quiz score
knowledge gain
user satisfaction
task completion
```

---

# 29. MVP propuesto

No empezar intentando construir la plataforma completa.

El MVP podría generar una única microlección.

Ejemplo:

```text
Tema:
"Cómo utilizar IA para responder preguntas frecuentes"

Industria:
Bodega

Duración:
2–4 minutos

Idioma:
Español
```

Pipeline MVP:

```text
Claude
 ↓
script
 ↓
scene planner
 ↓
2 escenas Helios
+
2 escenas Remotion
+
1 captura real
 ↓
TTS
 ↓
FFmpeg
 ↓
video
```

---

# 30. Experimento 1 — Helios Provider

Objetivo:

> comprobar que OpenMontage puede invocar Helios sobre Modal.

Crear:

```text
helios_video.py
```

Input:

```json
{
  "prompt": "...",
  "duration": 5,
  "aspect_ratio": "16:9"
}
```

Output:

```text
scene_001.mp4
```

---

# 31. Experimento 2 — Scene Router

Crear una skill que reciba una escena y devuelva:

```text
HELIOS
REMOTION
CAPTURE
STOCK
```

Ejemplo:

```text
"Emprendedora atendiendo clientes"
→ HELIOS

"Diagrama de flujo de automatización"
→ REMOTION

"Configurar ChatGPT"
→ CAPTURE
```

---

# 32. Experimento 3 — Education Skill

Implementar reglas pedagógicas básicas.

Validar:

```text
claridad
duración
nivel técnico
ejemplos
objetivo
recap
```

---

# 33. Experimento 4 — H100 vs L40S

Benchmark:

```text
misma escena
mismo prompt
mismo seed
mismos frames
```

Medir:

| Métrica | L40S | H100 |
|---|---:|---:|
| Tiempo | | |
| FPS | | |
| GPU cost | | |
| Costo escena | | |
| Calidad | | |

El objetivo no es obtener el máximo FPS.

El objetivo es optimizar:

```text
calidad / costo / latencia
```

---

# 34. Experimento 5 — Curso personalizado

Generar tres variantes de la misma lección:

```text
Bodega
Restaurante
Salón
```

Comparar:

- tiempo de generación;
- costo;
- cantidad de assets reutilizados;
- percepción de personalización.

---

# 35. Decisión arquitectónica inicial

No forkear agresivamente OpenMontage.

Primera iteración:

```text
OpenMontage original
       +
education skill
       +
Helios tool/provider
```

Solo después de validar utilidad:

```text
custom educational pipelines
```

por ejemplo:

```text
pipelines/
└── pyme_microlearning.yaml
```

---

# 36. Visión de producto

La propuesta podría evolucionar desde:

```text
Generador de videos educativos
```

hacia:

```text
AI Instructor para PYMEs
```

El producto recibiría:

```text
Quién eres
Qué negocio tienes
Qué quieres aprender
Qué herramientas utilizas
```

y generaría:

```text
curso
+
video
+
ejemplos
+
ejercicio
+
evaluación
```

adaptados al usuario.

---

# 37. Arquitectura futura

```text
                       SME PROFILE
                            │
                            ▼
                      EDUCATION AGENT
                            │
          ┌─────────────────┼─────────────────┐
          ▼                 ▼                 ▼
       Research          Curriculum        Assessment
          │                 │                 │
          └─────────────────┼─────────────────┘
                            ▼
                        Script Agent
                            │
                            ▼
                       OpenMontage
                            │
       ┌────────────────────┼────────────────────┐
       ▼                    ▼                    ▼
     Helios             Remotion              Capture
      Modal
       │                    │                    │
       └────────────────────┼────────────────────┘
                            ▼
                           TTS
                            │
                            ▼
                        Composer
                            │
                            ▼
                         QA Agent
                            │
                            ▼
                     Personalized Video
```

---

# 38. Insight principal del discovery

La oportunidad no está principalmente en Helios.

Helios es una pieza intercambiable.

La ventaja del sistema estaría en:

```text
PEDAGOGY
+
PERSONALIZATION
+
AGENTIC ORCHESTRATION
+
MULTI-MODAL PRODUCTION
```

Es decir:

> Claude decide qué enseñar y cómo enseñarlo; OpenMontage coordina la producción; Helios genera únicamente las escenas donde la generación visual aporta valor.

Esto hace que la arquitectura pueda sobrevivir incluso si aparece un modelo de video mejor.

Se podría reemplazar:

```text
Helios
```

por:

```text
nuevo video model
```

sin rediseñar todo el producto.

---

# 39. Principio de diseño

```text
MODEL-AGNOSTIC
```

La plataforma no debería estar acoplada a Helios.

OpenMontage debería consumir una interfaz genérica:

```text
VideoGenerationProvider
```

Implementaciones:

```text
HeliosProvider
FutureModelProvider
CommercialAPIProvider
```

Esto evita lock-in tecnológico.

---

# 40. Recomendación actual

La arquitectura propuesta para el siguiente experimento sería:

```text
Claude Code
      │
      ▼
OpenMontage
      │
      ├── education skills
      │
      ├── scene router
      │
      ├── Helios provider
      │       │
      │       ▼
      │     Modal
      │       │
      │       ▼
      │   Helios-Distilled
      │
      ├── Remotion
      │
      ├── browser capture
      │
      ├── TTS
      │
      └── FFmpeg
              │
              ▼
       educational video
```

La primera validación no debería preguntarse:

> “¿Podemos generar un video?”

Eso ya es técnicamente posible.

La pregunta correcta debería ser:

> **¿Podemos generar una microlección personalizada que sea pedagógicamente clara, visualmente consistente y suficientemente barata como para producirse a escala?**

Esa debería ser la hipótesis central del MVP.

---

# 41. Próximos pasos sugeridos

1. Clonar / preparar OpenMontage.
2. Revisar el flujo exacto de tools y skills.
3. Crear `education/` skills.
4. Crear un `Scene Router`.
5. Implementar `HeliosProvider`.
6. Desplegar Helios-Distilled en Modal.
7. Crear cache del modelo.
8. Medir H100.
9. Medir L40S.
10. Integrar TTS español.
11. Crear una primera lección de 2–4 minutos.
12. Ejecutar QA con Claude.
13. Medir costo real por video.
14. Generar la misma lección para tres tipos de negocio.
15. Validar el contenido con microempresarios reales.

---

# 42. Resultado esperado del discovery

Si los experimentos funcionan, la arquitectura tendría potencial para producir:

```text
contenido educativo
+
personalización
+
generación bajo demanda
+
costos variables
+
orquestación agéntica
```

sin necesitar construir manualmente cada video.

La propuesta final podría describirse como:

> **Una plataforma agéntica de generación de microlearning personalizado para PYMEs, donde Claude funciona como instructor y director, OpenMontage como sistema de producción, y modelos generativos como Helios funcionan como herramientas audiovisuales bajo demanda.**
