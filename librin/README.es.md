[English](README.md) · **Español**

<p align="center"><img src="../assets/ficha.svg" alt="" width="100%"></p>

# N.º 04 · Librín

**Estado registrado:** ○ Por documentar · **Pilar:** Experiencia de usuario

> Asistente conversacional de servicios de la biblioteca digital, con interfaz web y servidor.

**Réplica interactiva:** [abrir la demostración](https://biblionova283-boop.github.io/user-experience/librin/demo/?lang=es&v=2) — un chat de demostración con respuestas de ejemplo (sin servidor ni datos reales), construido a partir de lo que registran la documentación y el tablero de planificación; incluye lo que falta para salir a producción, guía y cambio ES/EN.

## Para quién

Estudiantes, docentes, egresados y usuarios externos de la biblioteca digital (son los perfiles que el asistente distingue al guiar el acceso).

## Por qué se creó (según el registro)

Según sus rutas, permitir verificar, reservar, renovar y pedir préstamo o soporte desde un chat. La motivación formal no está documentada.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## Cómo se ve y cómo se comporta

- **Mascota:** Librín es un libro con cara amable (lomo naranja, tapa azul, etiqueta de clasificación); vive como una burbuja flotante con un saludo y abre una ventana de chat azul con un punto verde de estado.
- **Personalidad** (según su instrucción de sistema): amable, entusiasta, paciente y servicial; tono cálido y cercano, emojis con moderación, respuestas breves.
- **Dos modos:** conversación libre sobre la biblioteca y flujos guiados con botones: acceso a la biblioteca digital, reserva de espacios, préstamo, soporte, bases de datos y renovación de reserva.
- **Reglas que aparecen en el código:** cuatro tipos de espacio (individual, doble, grupal, sala interactiva), reservas de 45 minutos y una sola reserva activa por documento.
- **Réplica:** la demostración reproduce esa apariencia y esos flujos con respuestas de ejemplo y un catálogo ficticio que se consulta según lo que la persona pide (libros, espacios libres); no hay servidor ni datos reales.

## Panel de seguimiento de la biblioteca (corte 9 de octubre de 2026)

Medidas que reporta el equipo de la biblioteca en su panel de seguimiento. Son cifras reportadas por el equipo, no verificadas aquí.

Estado: **por documentar**, sin enlace publicado.

## Datos leídos

- **6** rutas de servicio
- **3** flujos externos nombrados
- **0** pruebas registradas (no encontrado o no probado)

- 6 rutas de servicio declaradas: /api/chat, /api/verify, /api/book, /api/renew, /api/loan, /api/support.
- El README nombra 3 flujos externos para esas 6 rutas; 3 dependencias declaradas; código revisado el 13 de noviembre de 2026.
- No hay pruebas ejecutadas registradas.

## Ruta de documentación

| Paso | Estado | Detalle |
| --- | --- | --- |
| 1 · El antes | ◌ Sin línea base | Por documentar: Alcance, funciones y público |
| 2 · Lo que existe hoy | ● Visto | README leído; código revisado el 13 nov 2026 |
| 3 · El después | ◌ Por validar | Sin comparación antes/después |
| 4 · La evidencia | ● Visto | Acceso: abierta |

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## Cómo se construyó (técnico)

Solo lo que registran las fuentes; no se infiere nada.

- ● Un repositorio de código público, leído sin iniciar sesión el 3 de diciembre de 2026: interfaz HTML y servidor Node.js/Express.
- ● Según su README, el servidor llama a la API de Groq con el modelo llama-3.3-70b-versatile; la clave se lee de una variable de entorno. La documentación anterior describía otro proveedor y no coincide con el servidor actual.
- ● Dependencias declaradas: express, cors y dotenv.
- ● Seis rutas POST: /api/chat, /api/verificar, /api/reserva, /api/renovar, /api/prestamo y /api/soporte.
- ● Las operaciones bibliotecarias dependen de flujos n8n fuera del repositorio (webhook local en el puerto 5678); el README nombra 3 rutas de flujo frente a las 6 rutas del servidor.
- ● El repositorio incluye además un conector PHP y archivos de otras propuestas.
- ● El README indica que no se ejecutaron las instrucciones durante la centralización y que no se probó la disponibilidad del proveedor ni del modelo. En esta revisión no se descargó ni ejecutó código.

**Aún sin documentar, por confirmar con quien lo gestiona:**

- ◌ Los flujos n8n y sus permisos
- ◌ Si está desplegado y qué implementación se mantiene (Express o el conector PHP)
- ◌ Autenticación, exposición de archivos y CORS antes de cualquier despliegue

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## Qué se vio, qué se declara y qué falta

**● Visto**

- README leído; código revisado el 13 nov 2026

**◐ Declarado**

- Las operaciones dependen de flujos fuera del repositorio

**◌ Por validar**

- Despliegue, autenticación y CORS; prueba con datos ficticios

---

Existir un servicio, un enlace o un formulario no se toma como prueba de resultados. Los conteos describen lo leído, no impacto.
