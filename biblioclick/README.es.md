[English](README.md) · **Español**

<p align="center"><img src="../assets/ficha.svg" alt="" width="100%"></p>

# N.º 02 · BiblioClick

**Estado:** ● En operación · **Pilar:** Experiencia de usuario · **Versión:** 1.0 · **Corte de datos:** 9 de octubre de 2026 (panel de seguimiento) y 4 de diciembre de 2026 (revisión)

> BiblioClick convierte la lista general de recursos suscritos en una portada con una entrada propia para cada facultad, para que cada persona llegue en pocos clics a los recursos de su disciplina.

**Ficha técnica completa:** [Google Docs](https://docs.google.com/document/d/13tOwSf59CVGVl88UiS_LogxeuUYG9vthbooi_v1ZEiY/preview) · **Réplica interactiva:** [abrir](https://biblionova283-boop.github.io/user-experience/biblioclick/demo/?lang=es)

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 1. Identificación de la iniciativa

| Campo | Información |
| --- | --- |
| Nombre | BiblioClick: portada de recursos digitales por facultad, programa y área de conocimiento. |
| Institución y unidad | Institución de Educación Superior - Área de Biblioteca. |
| Pilar en BiblioNova | Experiencia de usuario. |
| Estado | En operación. Portada pública y guía de búsqueda revisadas el 3 de diciembre de 2026. |
| Público | Estudiantes, docentes e investigadores de todas las facultades. |
| Equipo | Equipo de Bibliotecas. |
| Contacto | biblionova283@gmail.com |

## 2. Problema y oportunidad

Una biblioteca suscribe decenas de bases de datos, libros y revistas, y cada persona necesita llegar a las pertinentes para su disciplina sin recorrer un listado general.

La oportunidad es organizar la entrada por facultad, programa y área de conocimiento, de modo que la comunidad encuentre primero lo que le corresponde.

El diagnóstico de partida y la línea base de uso previa no están documentados; figuran en la sección 9.

## 3. Solución e innovación

BiblioClick es la portada pública de la biblioteca digital. Ofrece una entrada general y un «micromundo» por cada facultad (ocho facultades), más dos rutas complementarias (multidisciplinar y posgrados). Cada micromundo agrupa bases de datos, libros, revistas y recursos de acceso abierto de su área, y una guía de búsqueda enseña a construir ecuaciones con los operadores AND, OR y NOT.

**Qué lo diferencia**

- Una página por facultad, con tema visual propio, en lugar de un listado único para todos.
- Organización por programa y área de conocimiento dentro de cada micromundo.
- Guía de búsqueda integrada con ayuda opcional para armar la ecuación.
- Un panel de seguimiento que cuenta las vistas de cada micromundo, lo que permite ver dónde se usa.

**En una frase:** BiblioClick convierte la lista general de recursos suscritos en una portada con una entrada propia para cada facultad, para que cada persona llegue en pocos clics a los recursos de su disciplina.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 4. Funcionamiento y soporte tecnológico

La persona entra a la portada, elige su facultad (o la ruta multidisciplinar o de posgrados) y navega por bloques de bases de datos, libros, revistas y acceso abierto. Los recursos suscritos se abren con la cuenta institucional.

| Componente | Función | Soporte |
| --- | --- | --- |
| Portada general | Entrada con acceso a todas las facultades y a la guía de búsqueda. | Sitio WordPress con tema Divi y secciones de Elementor. |
| Micromundos por facultad | Nueve páginas (8 facultades y posgrados) más una ruta multidisciplinar. | Widgets HTML con CSS y JavaScript propios en cada página. |
| Guía de búsqueda | Operadores AND, OR, NOT y ayuda de ecuación. | Componente interactivo de la portada. |
| Acceso a recursos suscritos | Autenticación para bases de datos y libros. | Cuenta institucional (acceso restringido). |
| Estadísticas de visitas | Conteo de vistas por página. | Plugin de estadísticas del sitio; panel de seguimiento de la biblioteca. |

## 5. Resultados y cifras disponibles

| Dato | Valor | Fecha y fuente | Cómo leerlo |
| --- | --- | --- | --- |
| Vistas, últimos 12 meses | 486.504 | 10 oct 2025 – 9 oct 2026. 9 de octubre de 2026. Panel de seguimiento de la biblioteca. | Vistas de página, no personas. |
| Vistas en micromundos | 125.751 | Mismo periodo y fuente. | Suma de las nueve páginas por facultad. |
| Vistas en el portal general | 360.753 | Mismo periodo y fuente. | Entrada general. |
| Micromundo con más vistas | 64.970 | Ciencias de la Salud y del Deporte; mismo periodo. | Vistas de página. |
| Facultades y rutas | 8 + 2 | 3 de diciembre de 2026. Revisión de la portada. | Ocho facultades y dos rutas complementarias. |
| Operadores de búsqueda | 3 | 3 de diciembre de 2026. | AND, OR, NOT. |

Las cifras son vistas de página reportadas por el panel; una persona puede contarse varias veces. El panel guarda además un acumulado desde enero de 2021, anterior a los micromundos, por lo que no se usa como historia del servicio. No hay medición de pertinencia ni de éxito de tarea.

## 6. Impacto en estudiantes, docentes y gestión

| Grupo | Impacto esperado | Evidencia hasta hoy |
| --- | --- | --- |
| Estudiantes | Llegar a los recursos de su programa sin recorrer el catálogo completo. | Vistas por micromundo; sin medición de éxito de tarea. |
| Docentes | Encontrar bases, libros y revistas de su área y la guía de búsqueda. | Uso medido en vistas; sin valoración docente. |
| Gestión | Ver qué facultades usan la portada y orientar la difusión y la suscripción de recursos. | Panel de vistas por página, con corte al 9 de octubre de 2026. |

El uso medido es de visualización. La pertinencia de los recursos para cada disciplina aún no se ha puesto a prueba con estudiantes y docentes.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 7. Implementación, dificultades y continuidad

| Hito | Fecha | Estado |
| --- | --- | --- |
| Registro en el panel de seguimiento | 9 de octubre de 2026 | Operación, con vistas por micromundo. |
| Revisión de la portada y de la guía de búsqueda | 3 de diciembre de 2026 | Realizada. |
| Réplica anónima de la portada y de cada micromundo para la revisión ciega | Diciembre de 2026 | Publicada. |

**Dificultades**

- No hay línea base de cómo se llegaba antes a los recursos ni de cuánto se tardaba.
- El mantenimiento de las páginas por facultad y de las listas de recursos no está documentado.
- El acceso a los recursos depende de la cuenta institucional.

**Continuidad**

- **Próximos pasos:** probar la pertinencia con tareas reales (éxito, tiempo, valoración docente) y documentar cómo se actualizan las páginas.
- **Sostenibilidad:** definir responsables por facultad para actualizar listas de recursos.
- **Ampliación:** sumar programas y áreas dentro de cada micromundo.
- **Réplica:** la estructura de micromundo por facultad puede adoptarla otra biblioteca universitaria.

## 8. Evidencias para la postulación

| Cód. | Evidencia | Qué respalda | Acceso |
| --- | --- | --- | --- |
| E01 | Portada pública y micromundos, revisados el 3 de diciembre de 2026. | Estructura por facultad y guía de búsqueda. | Público. |
| E02 | Panel de vistas de los últimos 12 meses, corte 9 de octubre de 2026. | 486.504 vistas y desglose por micromundo. | Interno. |
| E03 | Réplica anónima de la portada y de las diez páginas. | Apariencia y recorrido. | Público. |

## 9. Datos pendientes de validación

- Diagnóstico de partida y línea base de acceso a recursos.
- Prueba de pertinencia: éxito de tarea, tiempo y valoración docente.
- Cómo se mantienen las páginas por facultad y cómo se configura el acceso a recursos suscritos.
- Qué registra exactamente el plugin de estadísticas y definición de «visitante».
- Código de la ficha, fecha de inicio, responsables, presupuesto y métricas de finalización.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 10. Narrativa de innovación para WURI

Una biblioteca universitaria suele ofrecer un único listado de recursos para toda la comunidad. BiblioClick parte de otra idea: que cada facultad tenga su propia portada, con los recursos, los libros y las revistas de su disciplina a pocos clics.

La innovación está en esa organización por micromundos y en una guía de búsqueda que enseña a construir ecuaciones, apoyadas en un panel que mide dónde se usa cada página.

Hoy opera y registra 486.504 vistas en doce meses. Lo que falta demostrar es si las personas encuentran más rápido lo que necesitan; esa prueba de pertinencia es el siguiente paso.

---

Todo lo que figura arriba procede de la ficha técnica vigente; lo marcado como pendiente no está verificado.
