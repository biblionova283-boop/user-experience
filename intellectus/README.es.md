[English](README.md) · **Español**

<p align="center"><img src="../assets/ficha.svg" alt="" width="100%"></p>

# N.º 03 · Intellectus

**Estado registrado:** ● En operación · **Pilar:** Experiencia de usuario

> Suite de agentes de inteligencia artificial (Gems) entrenados con una metodología propia, para que buscar, citar e investigar con IA sea más amigable.

**Réplica interactiva:** [abrir la demostración](https://biblionova283-boop.github.io/user-experience/intellectus/demo/?lang=es&v=2) — la página de la suite tal como la ve la comunidad (ocho Gems de Gemini), sin logos, nombres, lugares ni enlaces a los Gems, con guía y cambio ES/EN. «Abrir en Gemini» muestra un aviso de «hasta aquí».

## Para quién

Estudiantes, docentes e investigadores.

## Por qué se creó (según el registro)

Acompañar la búsqueda, la citación, la investigación, la ciencia abierta y la consulta jurídica.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## Panel de seguimiento de la biblioteca (corte 9 de octubre de 2026)

Medidas que reporta el equipo de la biblioteca en su panel de seguimiento. Son cifras reportadas por el equipo, no verificadas aquí.

- **8** asistentes en operación, cada uno con enlace publicado:

- **Astra_Biblio** — búsqueda académica
- **MentorMind** — mentor de investigación
- **LexBot Constitucional** — asistente jurídico
- **Asesor de Ciencia Abierta** — ciencia y publicación
- **ATLAS** — bibliometría e impacto
- **Google Scholar** — formación investigativa
- **Normas APA 7** — citación y estilo
- **Estilo Vancouver** — citación en ciencias de la salud

- Se agrupan bajo Intellectus porque coinciden con los 8 de su propia página; por confirmar con quien lo gestiona.

## Datos leídos

- **5** en el registro histórico
- **8** en la página actual

- Fuente A, registro histórico: 5 asistentes (búsqueda académica, mentor de investigación, jurídico constitucional, ciencia abierta, publicación en acceso abierto).
- Fuente B, documentación del responsable: 8 asistentes, listados en la sección técnica de abajo.
- Son dos fuentes con fechas distintas: no forman una serie y no se infiere crecimiento ni uso.

## Ruta de documentación

| Paso | Estado | Detalle |
| --- | --- | --- |
| 1 · El antes | ◐ Dato histórico | Registro histórico de 5 asistentes: dato de otra fuente, no el proceso previo |
| 2 · Lo que existe hoy | ● Visto | Página propia con 8 asistentes (auditoría previa, no releída) |
| 3 · El después | ◌ Por validar | Sin comparación antes/después |
| 4 · La evidencia | ● Visto | Acceso: abierta |

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## Cómo se construyó (técnico)

Solo lo que registran las fuentes; no se infiere nada.

- ◐ Según la documentación del responsable (8 formatos con fecha 5 de noviembre de 2026, leídos localmente el 3 de diciembre de 2026), la suite tiene 8 agentes de IA, cada uno creado como un Gem en Google Gemini y publicado en la página propia del proyecto.
- ◐ Los 5 agentes del registro anterior (búsqueda académica, mentor de investigación, jurídico constitucional, ciencia abierta, publicación en acceso abierto) coinciden en tema con los agentes 01 a 05; los agentes 06 a 08 (matemáticas, entrenamiento de fútbol, Git) son adicionales.
- ◐ Cada agente tiene instrucciones escritas (de 4.000 a 11.800 caracteres) y una base de conocimiento con documentos, que se listan abajo. El texto de las instrucciones no se leyó; solo se registran su tamaño y los archivos.
- ◐ El repositorio público del hub menciona una carpeta con estos Gems en la ruta de este proyecto.

| Agente | Qué hace | Base de conocimiento | Instrucciones (caracteres) |
| --- | --- | --- | --- |
| 01 Astra Biblio | Convierte un tema o palabras clave en ecuaciones de búsqueda booleanas listas para pegar en el portal y en las bases suscritas, y orienta la citación en APA 7, Vancouver, IEEE y una norma nacional. No entrega resultados: enseña a encontrarlos. | Manual del portal, cuatro guías de citación, guía de operadores, 3 archivos ASTRA (recursos, palabras clave, portal) | 10,800 |
| 02 MentorMind | Mentor que guía tesis, monografías, artículos y anteproyectos paso a paso, del problema y la pregunta a los objetivos y el diseño metodológico, revisando la coherencia. Se fundamenta en tres autores de metodología; comandos /pregunta, /objetivos y /diseno. No construye el proyecto: enseña a pensar como investigador. Se conecta con Astra Biblio para buscar fuentes. | Marco teórico, plantilla de investigación, tipos de investigación, guía de normas, documentos de metodología y un archivo de conocimiento (8 archivos) | 6,100 |
| 03 ATLAS | Guía para publicar en acceso abierto sin asumir el costo del artículo: indica si la revista está cubierta por los acuerdos del consorcio nacional y acompaña en cinco fases. | Infografía, guía de acuerdos transformativos, listado de revistas 2026 (hoja de cálculo), carpeta de listados de revistas, archivo de conocimiento | 11,800 |
| 04 Eccar, open-science advisor | Orienta sobre la estrategia de ciencia abierta de la universidad: sus cuatro pilares, el plan de implementación 2026–2028 y la infraestructura de apoyo, en línea con la Recomendación UNESCO 2021, la política nacional de ciencia abierta y los principios FAIR. | Carpeta de ciencia abierta y un archivo de conocimiento | 5,300 |
| 05 LexBot Constitucional | Apoya el estudio del derecho constitucional: estructura del Estado, derechos, acciones constitucionales, control constitucional y jurisprudencia. Enseña a verificar en la Constitución, la relatoría de la corte y las bases jurídicas. No es asesoría jurídica. | PDF académicos (incluye material sobre una acción constitucional) y un archivo de conocimiento con fuentes oficiales | 4,900 |
| 06 El Piloso | Asistente de matemáticas que explica conceptos y resuelve ejercicios paso a paso con el método de Pólya, de la aritmética al cálculo, la estadística y las matemáticas financieras. Revisa el procedimiento del estudiante, da pistas en lugar de solo respuestas y recomienda libros gratuitos. | Un PDF de matemáticas y un archivo de conocimiento | 4,000 |
| 07 ProCoach Fútbol | Planificación táctica y metodología del entrenamiento para fútbol de adultos: diseña sesiones, microciclos, sistemas de juego y tareas (objetivo, organización, carga, variantes), combinando periodización táctica, entrenamiento estructurado y periodización clásica. | Un archivo de conocimiento | 4,500 |
| 08 Asesor de Git | Enseña Git y control de versiones de forma progresiva, con un libro gratuito como fuente principal: ruta de 6 niveles, de los primeros commits a ramas, GitHub y flujos de trabajo, con retos prácticos y advertencias antes de comandos que pueden hacer perder trabajo. | 7 archivos: apuntes de Git, hoja de referencia, buenas prácticas, ramas, git-flow, el libro y un archivo de conocimiento | 4,300 |

**Aún sin documentar, por confirmar con quien lo gestiona:**

- ◌ El texto completo de las instrucciones de cada agente (solo se registra el tamaño)
- ◌ El uso de cada agente, con definición y periodo

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## Qué se vio, qué se declara y qué falta

**● Visto**

- Página propia con 8 asistentes (auditoría previa, no releída)

**◐ Declarado**

- Registro histórico con 5 asistentes

**◌ Por validar**

- Cifra vigente con fecha y métricas de uso

---

Existir un servicio, un enlace o un formulario no se toma como prueba de resultados. Los conteos describen lo leído, no impacto.
