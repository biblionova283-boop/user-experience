[English](README.md) · **Español**

<p align="center"><img src="../assets/ficha.svg" alt="" width="100%"></p>

# N.º 04 · Librín

**Estado:** ◌ Por documentar · **Pilar:** Experiencia de usuario · **Versión:** 1.0 · **Corte de datos:** 13 de noviembre de 2026 (revisión del código); panel de seguimiento al 9 de octubre de 2026

**Fecha de corte de datos: 7 de diciembre de 2026 (hoja de estadística del equipo)**

> Librín reúne en un solo chat la conversación libre y los trámites guiados con botones para resolver, desde un único lugar, las consultas y gestiones de la biblioteca.

**Ficha técnica completa:** [Google Docs](https://docs.google.com/document/d/10f7DAwfGbnIZg0RLPc6vW-mZJm-iae2ym1nHu7Gylws/preview) · **Réplica interactiva:** [abrir](https://biblionova283-boop.github.io/user-experience/librin/demo/?lang=es)

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 1. Identificación de la iniciativa

| Campo | Información |
| --- | --- |
| Nombre | Librín: asistente conversacional de la biblioteca digital. |
| Institución y unidad | Institución de Educación Superior - Área de Biblioteca. |
| Pilar en BiblioNova | Experiencia de usuario. |
| Estado | Por documentar en el panel de seguimiento. Código y documentación revisados; sin pruebas registradas ni enlace publicado. |
| Público | Estudiantes, docentes, egresados y usuarios externos de la biblioteca digital. |
| Equipo | Equipo de Bibliotecas. |
| Contacto | biblionova283@gmail.com |

## 2. Problema y oportunidad

Las consultas más frecuentes de una biblioteca digital (cómo entrar, cómo reservar un espacio, cómo pedir o renovar un préstamo, a quién acudir cuando algo falla) suelen resolverse en el mostrador o por teléfono, y dependen de que alguien esté disponible.

La oportunidad es atenderlas a cualquier hora desde un chat que además se conecta con el sistema de la biblioteca. Con la conexión a Koha, el asistente podrá renovar préstamos, buscar un libro físico y dar información de la biblioteca desde la conversación.

La motivación formal del proyecto no está documentada; figura en la sección 9.

## 3. Solución e innovación

Librín es la mascota y asistente virtual de la biblioteca digital: un libro con cara amable que vive como burbuja flotante en el sitio y abre una ventana de chat. Conversa libremente sobre la biblioteca y guía con botones los trámites.

**Qué lo diferencia**

- **Dos modos en uno:** conversación libre y flujos guiados con botones para acceso, reserva de espacios, préstamo, soporte, bases de datos y renovación de reserva.
- **Conectado al sistema de la biblioteca:** con Koha podrá renovar, buscar un libro físico y brindar información precisa, no solo respuestas generales.
- **Personalidad cuidada:** tono amable, cercano y breve, definido en su instrucción de sistema.
- **Reglas de servicio incorporadas:** cuatro tipos de espacio, reservas de 45 minutos y una sola reserva activa por documento.

**En una frase:** Librín reúne en un solo chat la conversación libre y los trámites guiados con botones para resolver, desde un único lugar, las consultas y gestiones de la biblioteca.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 4. Funcionamiento y soporte tecnológico

La persona abre la burbuja, escribe o elige un botón, y el asistente responde o inicia el trámite. Las operaciones se ejecutan en un servidor con seis rutas de servicio; tres flujos externos al repositorio resuelven parte de ellas.

| Ruta | Función | Estado |
| --- | --- | --- |
| /api/chat | Conversación libre sobre la biblioteca. | Declarada en el código. |
| /api/verify | Verificar a la persona y guiar el acceso. | Declarada en el código. |
| /api/book | Reservar espacios. | Declarada en el código. |
| /api/renew | Renovar una reserva. | Declarada en el código. |
| /api/loan | Pedir un préstamo. | Declarada en el código. |
| /api/support | Canalizar solicitudes de soporte. | Declarada en el código. |

| Componente | Detalle |
| --- | --- |
| Interfaz | Sitio web con burbuja flotante y ventana de chat. |
| Servidor | Seis rutas de servicio, revisadas en el código el 13 de noviembre de 2026. |
| Flujos externos | Tres, nombrados en el README; los sistemas que conectan están por precisar. |
| Integración prevista | Koha, para renovar, buscar libros físicos y dar información. |

## 5. Resultados y cifras disponibles

| Dato | Valor | Fecha y fuente | Cómo leerlo |
| --- | --- | --- | --- |
| Rutas de servicio | 6 | 13 de noviembre de 2026. Código y README. | Declaradas, no probadas en operación. |
| Flujos externos nombrados | 3 | 13 de noviembre de 2026. README. | Dependencias fuera del repositorio. |
| Pruebas registradas | 0 | 13 de noviembre de 2026. | No se encontraron pruebas ejecutadas. |
| Estado en el panel | Por documentar | 9 de octubre de 2026. Panel de seguimiento. | Sin enlace publicado. |
| Estado en la hoja de estadística | En desarrollo | 7 de diciembre de 2026. Reportado en la hoja de estadística del equipo. | La hoja no trae cifras de uso para Librín. |
| Usuarios alcanzados y solicitudes | Sin cifras | 7 de diciembre de 2026. Hoja de estadística del equipo; sin periodo informado. | No hay dato que mostrar. |

Librín todavía no tiene cifras de uso: no hay conversaciones, trámites ni satisfacción medidos. Esta ficha no las supone.

## 6. Impacto en estudiantes, docentes y gestión

| Grupo | Impacto esperado | Evidencia hasta hoy |
| --- | --- | --- |
| Estudiantes | Resolver a cualquier hora cómo acceder, reservar y renovar, sin esperar a una persona. | Ninguna medición; descripción de funciones. |
| Docentes | Consultar servicios y bases de datos desde un solo canal. | Ninguna medición; descripción de funciones. |
| Gestión | Descargar consultas repetitivas de la atención y concentrar los trámites en un canal. | Ninguna medición. |

Los impactos son expectativas de diseño. Se confirmarán cuando el asistente opere y existan registros de uso.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 7. Implementación, dificultades y continuidad

| Hito | Fecha | Estado |
| --- | --- | --- |
| Registro del asistente en el panel de seguimiento | 9 de octubre de 2026 | Por documentar. |
| Revisión del código y del README | 13 de noviembre de 2026 | Realizada. |
| Demostración con datos ficticios para la revisión ciega | Diciembre de 2026 | Publicada. |

**Dificultades**

- Las operaciones dependen de flujos fuera del repositorio.
- No hay pruebas ejecutadas registradas.
- No consta despliegue público ni quién lo sostiene.

**Continuidad**

- **Próximos pasos:** documentar alcance, funciones y público; confirmar despliegue, autenticación y CORS; identificar los tres flujos externos y sus responsables; conectar con Koha; probar con datos ficticios y definir indicadores de uso y resolución.
- **Sostenibilidad:** definir quién aloja, actualiza y atiende el asistente.
- **Ampliación:** sumar rutas y servicios una vez probadas las existentes.
- **Réplica:** la interfaz puede reutilizarse en otros portales de biblioteca.

## 8. Evidencias para la postulación

| Cód. | Evidencia | Qué respalda | Acceso |
| --- | --- | --- | --- |
| E01 | README y código del asistente, revisados el 13 de noviembre de 2026. | Funciones, rutas y reglas. | Interno. |
| E02 | Registro del panel de seguimiento, 9 de octubre de 2026. | Estado «por documentar». | Interno. |
| E03 | Demostración con datos ficticios. | Apariencia y flujos del chat. | Público. |

## 9. Datos pendientes de validación

- Código de la ficha, fecha de inicio y responsables.
- Motivación formal y línea base de atención antes del asistente.
- Alcance, funciones y público aprobados.
- Detalle de la integración con Koha: qué operaciones, con qué permisos y desde cuándo.
- Identificación de los tres flujos externos, sus propietarios y su estado.
- Despliegue público, autenticación y quién sostiene el servicio.
- Pruebas de extremo a extremo con datos ficticios.
- Indicadores de uso: conversaciones, trámites completados, consultas resueltas sin intervención humana y satisfacción.
- Presupuesto, costos y dedicación del equipo.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 10. Narrativa de innovación para WURI

Una biblioteca digital está abierta a toda hora, pero su atención suele depender del horario del personal. Librín propone un asistente que conversa con calidez y, al conectarse con el sistema de la biblioteca, resuelve gestiones reales: renovar, reservar, buscar un libro físico.

La innovación está en juntar dos cosas que casi siempre van separadas: la conversación libre y los trámites guiados con botones, con reglas de servicio incorporadas y una mascota que hace amable el primer contacto.

Hoy es una iniciativa en documentación: el código existe y se revisó, pero aún no hay pruebas ni cifras de uso. La ficha lo presenta así, como una promesa de diseño con su camino de validación claro.

---

Todo lo que figura arriba procede de la ficha técnica vigente; lo marcado como pendiente no está verificado.
