> **Motor de incrementales** · proyecto de Proyectos IV. Motor de juego propio en C++ pensado solo para juegos incrementales, con Melt the Deep y Piece by Piece como demos.
>
> José Ramón Ruiz Gil · Grado en Diseño y Desarrollo de Videojuegos · EUNEIZ · curso 2026-27

*Redacción: Claude (IA), a partir de mis decisiones. Qué es mío y qué es de la IA está en [Uso de IA](Uso-de-IA).*

## Resumen

La idea salió de las dos propuestas que presenté el 2 de octubre de 2026. Al preparar sus prototipos vi que buena parte del trabajo era el mismo en los dos juegos: una moneda que sube, mejoras cuyo coste crece de forma exponencial, estadísticas que se recalculan al comprar, el guardado y una hoja de cálculo aparte para ajustar el ritmo. Los motores generalistas no traen nada de eso, y cada incremental lo vuelve a programar desde cero.

El proyecto es un motor propio en C++ dedicado a ese género. La base (ventana, render, física y sonido) se apoya en librerías abiertas y conocidas, y el trabajo propio está en la capa incremental: números enormes, economía definida en datos, mejoras, progreso offline, guardado y un simulador de balance dentro del editor que sustituye a la hoja de cálculo. Para demostrar que sirve para más de un juego, hago encima un clicker de prueba y versiones reducidas de Melt the Deep y de Piece by Piece, dos incrementales que se parecen poco entre sí.

Los prototipos en Unity que enseñé en la AE1 los programó la IA, así que solo los uso como referencia de cómo tiene que comportarse cada demo. El código del motor y de las demos lo escribo yo desde cero.

## Ficha

| | |
| --- | --- |
| Tipo de proyecto | Motor de juego propio con editor y tres demos jugables |
| Lenguaje | C++20 |
| Plataforma | PC con Windows 10/11 de 64 bits |
| Compilación | CMake y vcpkg, con Visual Studio 2022 |
| Render y física | OpenGL 4.6 y Jolt Physics |
| Demos | Un clicker de prueba, Melt the Deep (un módulo de la piscina con el ciclo entero) y Piece by Piece (taller, tablero, tienda y galería) |
| Objetivo de la entrega final | El motor con su editor, las demos jugables y la documentación para hacer un incremental nuevo con él |
| Dedicación | 12 horas por semana, unas 420 hasta la defensa |

## Documentación

- [GDD · Documento de diseño](GDD): qué hace el motor y cómo son las demos.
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
| 15 ene 2027 | AE3 · examen de autoría | Piece by Piece jugable sobre el motor (generador, piezas, tablero, moneda, tienda y guardado) y el editor de economía en marcha |
| 5 feb 2027 | Puerta de decisión 2 | Piece by Piece completo en su nivel mínimo y el hielo de Melt the Deep fundiéndose |
| 5 mar 2027 | Hito interno | Melt the Deep jugable en un módulo, con venta, tienda y ascensor |
| 30 abr 2027 | Congelación de funciones | A partir de aquí solo arreglo, pulo, mido y documento |
| 4 jun 2027 | AE4 · defensa | Motor, editor, las demos y la documentación |

## Tablero de tareas

Las tareas, agrupadas por iteraciones de dos semanas, están en el tablero de GitHub Projects del repositorio. El [Planning semanal](Planning-semanal) las baja a lo que hago cada semana.

## Fuentes principales

- Jason Gregory, *Game Engine Architecture*, 3.ª edición (CRC Press, 2018).
- Robert Nystrom, *Game Programming Patterns*: [gameprogrammingpatterns.com](https://gameprogrammingpatterns.com/)
- Glenn Fiedler, *Fix Your Timestep!*: [gafferongames.com](https://gafferongames.com/post/fix_your_timestep/)
- Joey de Vries, *LearnOpenGL*: [learnopengl.com](https://learnopengl.com/)
- Anthony Pecorella, *The Math of Idle Games* (Kongregate, 2016): [blog.kongregate.com](https://blog.kongregate.com/the-math-of-idle-games-part-i/)
- Patashu, *break_infinity.js*, números grandes para incrementales: [github.com/Patashu/break_infinity.js](https://github.com/Patashu/break_infinity.js)
- Jorrit Rouwe, *Jolt Physics*: [github.com/jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics)
- Paul Bourke, *Polygonising a scalar field*: [paulbourke.net/geometry/polygonise](https://paulbourke.net/geometry/polygonise/)
