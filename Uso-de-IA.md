La asignatura permite usar IA generativa como apoyo y pide citar dónde y qué se ha hecho con ella. En esta página dejo claro qué parte del proyecto es mía y qué parte ha hecho la IA. La herramienta que uso es **Claude** (Anthropic), a través de Claude Code. En la entrega de la AE1 no lo indiqué; lo corrijo aquí.

## Resumen

Las ideas de los juegos, las decisiones de diseño y la dirección del proyecto son mías. La redacción de los documentos, las presentaciones de la AE1 y los dos prototipos en Unity los hizo la IA siguiendo mis instrucciones. A partir de la AE1 cambio la forma de trabajar: el código del motor y de sus demos lo escribo yo, y la IA me explica, me revisa y me ayuda a depurar. Lo que escriba la IA va marcado y apuntado en el [Registro de desarrollo](Registro-de-desarrollo).

## Propuestas de la AE1 (Melt the Deep y Piece by Piece)

Los documentos están en [Propuestas de la AE1](Propuestas-AE1).


| Parte | Lo que hice yo | Lo que hizo la IA (fuente: Claude) |
| --- | --- | --- |
| Idea de Melt the Deep | La idea entera, en mis apuntes a mano, de OneNote y de la tablet: derretir una piscina congelada con una pistola de agua y una aspiradora, el agua en bolitas que se fusionan como en Suika y con pooling para no simular el agua, las cuevas, la dureza por profundidad, los objetos en el hielo, el bucle de subir y bajar y las mejoras. También encontré el proyecto Terraforming de Sebastian Lague y los vídeos de marching cubes | Ordenó mis notas en Obsidian, me avisó de lo que tenía poco sentido y me propuso varias formas de representar el hielo y la dureza, entre las que elegí yo |
| Idea de Piece by Piece | La idea de un incremental de ordenar con piezas de puzzle amontonadas, cortes distintos en cada sesión e imágenes propias, que ya tenía escrita en un documento mío para Proyectos IV | La ordenó en un documento para Unity y me planteó opciones de diseño |
| Decisiones de diseño | Elegí los títulos, el final, el ADN como catálogo, la economía, el ritmo, la cámara, los módulos, la ambientación del museo, la racha, las mejoras y los encargos | Me planteó las preguntas y las opciones, con una recomendada en cada una |
| Wikis de la AE1 (GDD y TDD) | Revisé el contenido y lo di por bueno | Redactó los GDD y los TDD completos en Notion, incluidos la arquitectura, los algoritmos, los presupuestos de rendimiento, las pruebas y la planificación |
| Presentaciones | Las revisé y las presenté el 2 de octubre | Generó las dos presentaciones con código (pptxgenjs), con las notas para el orador |
| Prototipos en Unity | Creé los dos proyectos en Unity Hub, pedí el de Melt the Deep fase a fase, probé cada fase, ajusté los valores del chorro y de las bolitas, y grabé los vídeos | Escribió el código de los dos prototipos: Melt the Deep fase a fase con mis pruebas, y Piece by Piece de principio a fin. Todos sus scripts llevan la cabecera `<<hecho por IA>>` |
| Fuentes | Los vídeos de referencia y el proyecto de Sebastian Lague | Buscó y comprobó el resto de la bibliografía |

## Motor de incrementales

| Parte | Lo que hago yo | Lo que hace la IA (fuente: Claude) |
| --- | --- | --- |
| Elección del proyecto | Elegí el motor entre las dos opciones que me dieron los profesores, y decidí hacerlo en C++, con las dos propuestas como demos y con 12 horas a la semana | Me recomendó el motor y me planteó las opciones técnicas |
| [Investigación de incrementales](Investigacion-de-incrementales) | Elegí los juegos de partida (el pajar, Leaf it Alone, Scritchy Scratchy, Nightwater, A Game About Digging A Hole) y decidí qué módulos entran en el motor, los extras y que las demos sean más ligeras | Buscó información de esos juegos y de los incrementales más jugados de 2025 y 2026, sacó las mecánicas que se repiten y propuso los módulos con sus horas |
| [GDD](GDD), [TDD](TDD), [Planning semanal](Planning-semanal) y tablero | Decidí el alcance y los reviso y corrijo en la semana 1 | Los redactó a partir de mis decisiones, de los documentos de las propuestas y de la investigación: arquitectura, módulos, interfaces previstas, formatos de datos, fórmulas, valores iniciales, librerías y el plan de 35 semanas |
| Esta Wiki en GitHub | Decidí pasarla de Notion a GitHub, como pide la asignatura | Convirtió los documentos de Notion al formato de la Wiki y redactó esta página con lo que le indiqué |
| Código del motor y de las demos | Lo escribo yo, desde cero. Los prototipos de Unity solo sirven de referencia de cómo tiene que comportarse cada demo | Me explica cada concepto antes de empezar, me ayuda a encontrar errores con preguntas antes de darme la solución y revisa mis cambios antes de cada commit |
| Arte | Los modelos, en 3ds Max | Nada |

## Cómo lo marco a partir de ahora

- En el código, un archivo escrito en buena parte por la IA empieza con `// <<hecho por IA>> AAAA-MM-DD · descripción`, y si es solo un bloque, va entre `// <<hecho por IA>> inicio` y `// <<hecho por IA>> fin`. No doy por cerrada ninguna tarea con código de la IA hasta que lo sé explicar línea a línea.
- En la documentación, cada página redactada por la IA lo dice al principio. Cuando reescriba una sección con mis palabras, lo cambio.
- En el [Registro de desarrollo](Registro-de-desarrollo), cada sesión dice qué ayuda he tenido y qué código es de la IA.
