> **Motor de incrementales** · proyecto de Proyectos IV. Motor de juego propio en C++ pensado solo para juegos incrementales, con Melt the Deep y Piece by Piece como demos.
>
> José Ramón Ruiz Gil · Grado en Diseño y Desarrollo de Videojuegos · EUNEIZ · curso 2026-27

*Redacción: Claude (IA), a partir de mis decisiones. Qué es mío y qué es de la IA está en [Uso de IA](Uso-de-IA).*

## Resumen

La idea salió de las dos propuestas que presenté el 2 de octubre de 2026. Al preparar sus prototipos vi que buena parte del trabajo era el mismo en los dos juegos: una moneda que sube, mejoras cuyo coste crece de forma exponencial, estadísticas que se recalculan al comprar, el guardado y una hoja de cálculo aparte para ajustar el ritmo. Los motores generalistas no traen nada de eso, y cada incremental lo vuelve a programar desde cero.

El proyecto es un motor propio en C++ dedicado a ese género. La base (ventana, render, física y sonido) se apoya en librerías abiertas y conocidas, y el trabajo propio está en la capa incremental: números enormes, economía definida en datos, mejoras, progreso offline, guardado y un simulador de balance dentro del editor que sustituye a la hoja de cálculo. Para que no se quede en mis dos juegos, revisé los incrementales más jugados de 2025 y 2026 ([Investigación de incrementales](Investigacion-de-incrementales)) y saqué las mecánicas que se repiten: azar con suerte, árboles de mejoras, partidas que acaban cuando se agota algo, colecciones, ayudantes, cadenas de producción, terreno que se cava, montones de objetos, superficies que se rascan. El motor las trae como módulos que se configuran con datos y se combinan para montar conceptos distintos. Lo demuestro con un muestrario de mecánicas, un clicker de prueba y versiones ligeras de Melt the Deep y de Piece by Piece.

Los prototipos en Unity que enseñé en la AE1 los programó la IA, así que solo los uso como referencia de cómo tiene que comportarse cada demo. El código del motor y de las demos lo escribo yo desde cero.

## Ficha

| | |
| --- | --- |
| Tipo de proyecto | Motor de juego propio con editor, módulos de mecánicas, un muestrario y tres demos jugables |
| Lenguaje | C++20 |
| Plataforma | PC con Windows 10/11 de 64 bits |
| Compilación | CMake y vcpkg, con Visual Studio 2022 |
| Render y física | OpenGL 4.6 y Jolt Physics |
| Demos | Un clicker de prueba, un muestrario con una muestra por mecánica, Melt the Deep (un módulo de la piscina con el ciclo entero) y Piece by Piece (taller, tablero y tienda) |
| Objetivo de la entrega final | El motor con sus módulos y su editor, el muestrario, las demos jugables y una guía para hacer un incremental nuevo combinando módulos |
| Dedicación | 12 horas por semana, unas 420 hasta la defensa |

## Documentación

- [Investigación de incrementales](Investigacion-de-incrementales): qué hacen los incrementales más jugados de ahora y qué mecánicas se repiten.
- [GDD · Documento de diseño](GDD): qué hace el motor, qué módulos trae y cómo son las demos y el muestrario.
- [TDD · Documento técnico](TDD): cómo está hecho el motor.
- [Planning semanal](Planning-semanal): qué hago cada semana, del 5 de octubre al 4 de junio.
- [Registro de desarrollo](Registro-de-desarrollo): lo que he hecho de verdad, con las horas y la ayuda que he tenido.
- [Uso de IA](Uso-de-IA): qué parte es mía y qué parte ha hecho la IA.

Documentación de las dos propuestas de la AE1, de las que salió el motor:

- [Propuestas de la AE1](Propuestas-AE1): Melt the Deep y Piece by Piece, cada una con su GDD y su TDD.

## Hitos

| Fecha | Hito | Qué tiene que estar |
| --- | --- | --- |
| 2 oct 2026 | AE1 · propuestas | Hecho. GDD, TDD y presentación de las dos propuestas |
| 13 nov 2026 | AE2 · estado del proyecto | Ventana, render con cámara, entrada, números grandes, recursos, mejoras, estadísticas y guardado, enseñado con el clicker de prueba y las primeras medidas de Tracy |
| 27 nov 2026 | Puerta de decisión 1 | Física con Jolt, entidades y escenas funcionando |
| 15 ene 2027 | AE3 · examen de autoría | Capa incremental con sus módulos (azar, colecciones, hitos, partidas, árbol, capacidad, ayudantes y recetas) probada, el editor en marcha y las primeras muestras |
| 5 feb 2027 | Puerta de decisión 2 | Terreno que se destruye funcionando y guardándose |
| 19 feb 2027 | Hito interno | Módulos del motor terminados y seis muestras en el muestrario |
| 30 abr 2027 | Congelación de funciones | A partir de aquí solo arreglo, pulo, mido y documento |
| 4 jun 2027 | AE4 · defensa | Motor con sus módulos, editor, muestrario, las dos demos y la documentación |

## Tablero de tareas

Las tareas están en el [tablero de GitHub Projects](https://github.com/users/JRuizGil/projects/2), con su semana, iteración, área, nivel y horas. El [Planning semanal](Planning-semanal) las baja a lo que hago cada semana.

## Fuentes principales

- Jason Gregory, *Game Engine Architecture*, 3.ª edición (CRC Press, 2018).
- Robert Nystrom, *Game Programming Patterns*: [gameprogrammingpatterns.com](https://gameprogrammingpatterns.com/)
- Glenn Fiedler, *Fix Your Timestep!*: [gafferongames.com](https://gafferongames.com/post/fix_your_timestep/)
- Joey de Vries, *LearnOpenGL*: [learnopengl.com](https://learnopengl.com/)
- Anthony Pecorella, *The Math of Idle Games* (Kongregate, 2016): [blog.kongregate.com](https://blog.kongregate.com/the-math-of-idle-games-part-i/)
- Patashu, *break_infinity.js*, números grandes para incrementales: [github.com/Patashu/break_infinity.js](https://github.com/Patashu/break_infinity.js)
- Jorrit Rouwe, *Jolt Physics*: [github.com/jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics)
- Paul Bourke, *Polygonising a scalar field*: [paulbourke.net/geometry/polygonise](https://paulbourke.net/geometry/polygonise/)
