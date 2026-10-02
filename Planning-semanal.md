*Redacción: Claude (IA), a partir de mis decisiones. Detalle en [Uso de IA](Uso-de-IA).*

> Guía semana a semana del proyecto, del 5 de octubre de 2026 al 4 de junio de 2027. Cada semana tiene entre 8 y 10 horas de tareas de las 12 que le dedico; el resto es margen. Marco cada tarea al terminarla (cambiando `[ ]` por `[x]`) y, al cerrar la semana, compruebo las dos líneas del final: cuándo la doy por cerrada y qué tengo que saber explicar sin mirar el código. Cada sesión de trabajo va al [Registro de desarrollo](Registro-de-desarrollo).

## Cómo trabajo con la IA

El proyecto es mío: lo diseño, lo programo y lo defiendo yo. Claude me ayuda como lo haría un compañero con más experiencia en C++, con estas reglas:

- Antes de empezar cada sistema, Claude me explica el concepto y me señala la documentación. El código lo escribo yo.
- Cuando me atasco, Claude me ayuda a encontrar el error con preguntas y revisando lo que he escrito antes de darme la solución.
- Claude revisa mis cambios antes de cada commit a `main` y me propone pruebas.
- Si Claude escribe código (configuración, un shader de ejemplo o un trozo que no me sale), va marcado con `<<hecho por IA>>`, lo apunto en el registro y no doy la tarea por cerrada hasta que lo sé explicar línea a línea.
- Lo que tengo que saber explicar de cada semana es mi repaso para la AE3.
- Las decisiones son mías y quedan en el Registro de desarrollo, con las horas y la ayuda que he tenido.

## Ritmo

- 12 horas a la semana. Las tareas suman entre 8 y 10, y menos en Navidad y Semana Santa.
- Si una semana se me va, no la recupero apretando la siguiente: lo que falte pasa a las semanas de colchón (25 y 26) o se recorta según su nivel (mínimo, objetivo o extra).
- El tablero de GitHub Projects lleva el mismo trabajo agrupado por iteraciones de dos semanas.
- Una tarea está hecha cuando compila sin avisos en release, pasa sus pruebas si es lógica pura, no se sale del presupuesto de 16,6 ms por frame y la sé explicar.
- Mido antes de optimizar: captura de Tracy antes y después de cada cambio de rendimiento.

## Hitos y puertas de decisión

| Fecha | Semana | Hito |
| --- | --- | --- |
| Vie 13 nov 2026 | 6 | AE2 · presentación del estado del proyecto |
| Vie 27 nov 2026 | 8 | Puerta de decisión 1 |
| Vie 15 ene 2027 | 15 | AE3 · examen individual de autoría |
| Vie 5 feb 2027 | 18 | Puerta de decisión 2 |
| Vie 5 mar 2027 | 22 | Hito interno: Melt the Deep jugable en un módulo |
| Vie 30 abr 2027 | 30 | Congelación de funciones |
| Vie 4 jun 2027 | 35 | AE4 · presentación y defensa |

- En la puerta 1, si la física y las escenas no están, dedico las semanas 9 y 10 a terminarlas, Piece by Piece empieza dos semanas tarde y el editor de economía pasa a nivel objetivo.
- En la puerta 2, si Piece by Piece no está completo en su nivel mínimo, lo termino antes de seguir, y Melt the Deep se queda en una escena técnica: hielo que se funde y bolitas que se fusionan, sin tienda ni ascensor.

## Iteración 1 · 5-18 oct · Arranque

<details>
<summary><b>Semana 1 · 5-11 oct</b> · El proyecto compila y abre una ventana</summary>

- [ ] Leer el GDD y el TDD enteros y apuntar las dudas en el registro (1,5 h)
- [ ] Instalar Visual Studio 2022 con C++, CMake, vcpkg y Git LFS (1 h)
- [ ] Crear el repositorio del código con `.gitignore`, `.gitattributes`, `.clang-format` y las carpetas del TDD (1 h)
- [ ] `CMakeLists.txt`, `CMakePresets.json` (debug, release y profile) y `vcpkg.json` con SDL3, glad, glm y doctest; compila un main vacío (2,5 h)
- [ ] Ventana de SDL3 con contexto OpenGL 4.6 core que borra la pantalla a un color, con los errores de OpenGL en el log (2 h)
- [ ] Llevar la build al PC de clase y apuntar su GPU y su versión de OpenGL (0,5 h)

*Cerrada cuando* la ventana se abre en casa y en clase y el primer commit está en main.
*Tengo que saber explicar* qué hacen CMake y vcpkg, qué es un contexto de OpenGL y por qué hay que cargar sus funciones con glad.

</details>

<details>
<summary><b>Semana 2 · 12-18 oct</b> · Bucle de paso fijo, depuración y el primer número grande</summary>

- [ ] `Application`, `Game` y `Engine` (TDD 6.1) con el bucle de paso fijo, el acumulador y el tope de 0,25 s (2,5 h)
- [ ] Dear ImGui con los backends de SDL3 y OpenGL 3, y un panel con FPS y milisegundos por frame (1,5 h)
- [ ] Tracy en el preset profile, con `FrameMark` y zonas en el bucle (1 h)
- [ ] Añadir al `vcpkg.json` el resto de librerías y comprobar que todas compilan (1 h)
- [ ] `BigNum`: normalizar, suma, resta, multiplicación, división y comparación (3 h)
- [ ] `BigNumTests.cpp` con los casos de la sección 20 del TDD que ya se puedan probar (1 h)

*Cerrada cuando* las pruebas de BigNum pasan y Tracy enseña el frame dividido en zonas.
*Tengo que saber explicar* por qué la lógica va a paso fijo y el render interpola, cómo se normaliza un BigNum y por qué la suma ignora diferencias de más de 17 órdenes de magnitud.

</details>

## Iteración 2 · 19 oct-1 nov · Render y núcleo incremental

<details>
<summary><b>Semana 3 · 19-25 oct</b> · Dibujar algo en 3D y moverse por ello</summary>

- [ ] `Shader` con recarga al cambiar el archivo (2 h)
- [ ] `Mesh` con DSA y un cubo con normales (2 h)
- [ ] UBO de cámara y de luz, y Blinn-Phong con una luz direccional (1,5 h)
- [ ] Cámara libre y en primera persona con glm (2 h)
- [ ] `Input` por acciones desde `input.json` (2 h)

*Cerrada cuando* puedo moverme con WASD y ratón por una escena de cubos iluminados.
*Tengo que saber explicar* el camino de un vértice desde el VBO hasta la pantalla, las matrices de modelo, vista y proyección, y qué es un UBO.

</details>

<details>
<summary><b>Semana 4 · 26 oct-1 nov</b> · Modelos de verdad y el núcleo de la economía</summary>

- [ ] Cargar un `.glb` con cgltf y su textura con stb_image; probarlo con un modelo de 3ds Max exportado a glTF (3 h)
- [ ] `BigNum`: Log10, Pow, Parse y ToString, con pruebas (1,5 h)
- [ ] `Format` con sufijos y notación científica, y `FormatTests.cpp` (1,5 h)
- [ ] `Id` con FNV-1a y el literal `_id` (0,5 h)
- [ ] `EventBus` con Publish, Enqueue y Flush (1,5 h)
- [ ] Recursos y generadores con `Tick` y el ritmo en caché (2 h)

*Cerrada cuando* un modelo de 3ds Max se ve con su textura y una prueba confirma que 10 s de producción dan 10 veces el ritmo.
*Tengo que saber explicar* cómo se calcula la potencia de un BigNum con logaritmos, cómo funciona FNV-1a y la diferencia entre publicar un evento y encolarlo.

</details>

## Iteración 3 · 2-15 nov · Capa incremental y AE2

<details>
<summary><b>Semana 5 · 2-8 nov</b> · La capa incremental completa para la AE2</summary>

- [ ] Mejoras: coste(n), coste de k niveles y máximo asequible, con `CostTests.cpp` (3 h)
- [ ] Estadísticas con modificadores de suma y producto, límites y `StatChanged` (2 h)
- [ ] Desbloqueos por condición (1 h)
- [ ] `EconomyLoader` con validación y `LoaderTests.cpp` (2 h)
- [ ] `SaveSystem` con escritura segura, copia `.bak`, autoguardado y `SaveTests.cpp` (2 h)

*Cerrada cuando* todas las pruebas de la capa incremental pasan.
*Tengo que saber explicar* de dónde sale la fórmula del máximo asequible (la suma de una serie geométrica), por qué las estadísticas no leen las mejoras y cómo evita la escritura segura perder la partida.

</details>

> **AE2 · presentación del estado del proyecto · viernes 13 de noviembre.** Enseño la demo 0, la escena de cubos, las pruebas en verde y las primeras medidas de Tracy.

<details>
<summary><b>Semana 6 · 9-15 nov</b> · Demo 0 y presentación de la AE2</summary>

- [ ] Demo 0 con el `economy.json` del TDD (14.4) y ventanas de ImGui (3 h)
- [ ] Primeras medidas con Tracy en la demo 0 y en la escena de cubos, apuntadas en la sección 19 del TDD (1 h)
- [ ] Congelar la build el miércoles 11 y probarla en clase (0,5 h)
- [ ] Diapositivas y vídeo de la AE2 (3,5 h)
- [ ] Presentar la AE2 el viernes 13 (1 h)

*Cerrada cuando* la AE2 está presentada y la etiqueta `ae2` está en Git.
*Tengo que saber explicar* toda la capa incremental de memoria, con la demo 0 abierta.

</details>

## Iteración 4 · 16-29 nov · Física y escena

<details>
<summary><b>Semana 7 · 16-22 nov</b> · Jolt integrado detrás de mi propia capa</summary>

- [ ] Compilar y leer el ejemplo HelloWorld de Jolt: capas, BodyInterface y JobSystem (2 h)
- [ ] `PhysicsWorld`: Init, capas del TDD (11.3), CreateBody, DestroyBody y Step (3 h)
- [ ] Raycast, OverlapSphere y CollidesWith (2 h)
- [ ] Cola de contactos y `DispatchContacts` (1 h)
- [ ] Escena de prueba con cubos que caen sobre un suelo (1 h)

*Cerrada cuando* 100 cubos caen, chocan y se duermen sin errores.
*Tengo que saber explicar* las capas de objeto y de broad phase, por qué los contactos llegan desde otros hilos y qué hace la cola.

</details>

<details>
<summary><b>Semana 8 · 23-29 nov</b> · Escena con entidades y cientos de objetos</summary>

- [ ] `Scene` con EnTT, los componentes del TDD (12) y los sistemas de sincronización e interpolación (3 h)
- [ ] Cargar y guardar escenas en JSON (2 h)
- [ ] `EntityPool` e `InstanceBatch` con SSBO (2,5 h)
- [ ] Prueba de 500 esferas: medir física y render con Tracy (1 h)
- [ ] Puerta de decisión 1 el viernes 27 (0,5 h)

*Cerrada cuando* 500 esferas van a 60 FPS y una escena se guarda y se carga igual.
*Tengo que saber explicar* qué es un ECS, por qué EnTT guarda juntos los componentes del mismo tipo y cómo funciona el render por instancias.

</details>

## Iteración 5 · 30 nov-13 dic · Piece by Piece I

<details>
<summary><b>Semana 9 · 30 nov-6 dic</b> · Generador de piezas y sus mallas</summary>

- [ ] Generador de poliominós en C++: semilla, pesos 15/40/30/15 y unión de huérfanas (3 h)
- [ ] Forma canónica y quiralidad (1 h)
- [ ] `PolyominoTests.cpp` con 1.000 semillas en cuatro tableros (1 h)
- [ ] Malla de pieza con el flag de cara pintada y la UV de su trozo de imagen (3 h)
- [ ] Shader de las piezas que elige imagen o gris según el flag (1 h)

*Cerrada cuando* las pruebas pasan y un cuadro de 8 × 6 se ve cortado en piezas sobre una mesa.
*Tengo que saber explicar* el crecimiento por anchura aleatoria y cómo se decide si una pieza es quiral.

</details>

<details>
<summary><b>Semana 10 · 7-13 dic</b> · El taller y coger piezas</summary>

- [ ] Taller en una escena JSON: sala, mesa del montón y mesa del tablero (2 h)
- [ ] Jugador con `CharacterVirtual` y cámara en primera persona (2 h)
- [ ] Cuerpo compuesto por casillas y montón asentado con 120 pasos de física (2 h)
- [ ] Coger y soltar con `MoveKinematic` (2 h)
- [ ] Girar, voltear y rechazar el giro con `CollidesWith` (2 h)

*Cerrada cuando* cojo, giro, volteo y suelto piezas sin que atraviesen paredes.
*Tengo que saber explicar* por qué la pieza sostenida es cinemática y cómo se comprueba un giro antes de hacerlo.

</details>

## Iteración 6 · 14-27 dic · Piece by Piece II (Navidad, menos carga)

<details>
<summary><b>Semana 11 · 14-20 dic</b> · El tablero</summary>

- [ ] Encaje por celda, giro y cara a menos de 0,15 m, y paso a la capa Board (3 h)
- [ ] Rebote al fallar (1 h)
- [ ] Progreso del cuadro y cuadro terminado, con el siguiente más grande (2 h)

*Cerrada cuando* termino un cuadro de 8 × 6 y empieza uno de 10 × 7.
*Tengo que saber explicar* cómo se valida una pieza por su identidad y no solo por su forma.

</details>

<details>
<summary><b>Semana 12 · 21-27 dic</b> · Moneda y racha</summary>

- [ ] Moneda por pieza con racha, llamando a `Economy::Add` (2 h)
- [ ] HUD con ImGui: moneda, racha, eje de giro y progreso (2 h)

*Cerrada cuando* encajar seguido sube la racha y la moneda en pantalla.
*Tengo que saber explicar* la fórmula de la moneda con racha y su tope.

</details>

## Iteración 7 · 28 dic-10 ene · Piece by Piece III

<details>
<summary><b>Semana 13 · 28 dic-3 ene</b> · Tienda, bandeja y guardado</summary>

- [ ] `economy.json` de Piece by Piece con las mejoras del GDD (10.5) (1 h)
- [ ] Tienda en ImGui con compra de uno y del máximo (2 h)
- [ ] Bandeja con `huecos_bandeja` y Tab (2 h)
- [ ] Guardado de la partida en `gameData` (2 h)

*Cerrada cuando* compro mejoras, se notan al jugar y siguen ahí al cerrar y abrir.
*Tengo que saber explicar* cómo lee la demo el efecto de una mejora sin saber qué mejora es.

</details>

<details>
<summary><b>Semana 14 · 4-10 ene</b> · Galería y repaso de autoría</summary>

- [ ] Galería de cuadros terminados (objetivo) (3 h)
- [ ] Escribir en la Wiki, con mis palabras, cómo funciona cada módulo del motor (4 h)
- [ ] Build estable con la etiqueta `ae3` preparada (0,5 h)

*Cerrada cuando* cada módulo tiene su explicación en la Wiki.
*Tengo que saber explicar* todo lo de las semanas 1 a 13.

</details>

## Iteración 8 · 11-24 ene · AE3 y editor

> **AE3 · examen individual de autoría · viernes 15 de enero.**

<details>
<summary><b>Semana 15 · 11-17 ene</b> · Examen de autoría y primer panel del editor</summary>

- [ ] Repasar el código con la lista de lo que tengo que saber explicar (3 h)
- [ ] Examen de autoría el viernes 15 (2 h)
- [ ] Editor de economía: árbol de recursos, estadísticas, mejoras y desbloqueos (3 h)

*Cerrada cuando* el examen está hecho y el árbol del editor muestra la economía de Piece by Piece.

</details>

<details>
<summary><b>Semana 16 · 18-24 ene</b> · Editar la economía sin reiniciar</summary>

- [ ] Inspector del editor que edita y guarda `economy.json`, con validación (3 h)
- [ ] `FileWatcher` y recarga en caliente de `economy.json`, shaders e `input.json` (3 h)
- [ ] Ventana de partida con los valores actuales y la opción de darse recursos (1 h)
- [ ] Encargos con plazo (objetivo) (2 h)

*Cerrada cuando* cambio el coste de una mejora en el editor y la tienda lo muestra sin reiniciar.
*Tengo que saber explicar* cómo se conserva el estado al recargar las definiciones.

</details>

## Iteración 9 · 25 ene-7 feb · Melt the Deep I

<details>
<summary><b>Semana 17 · 25-31 ene</b> · El hielo</summary>

- [ ] Volumen de densidad y chunks (TDD 18.3) (2 h)
- [ ] Marching cubes en la CPU con las tablas de Paul Bourke y normales por gradiente (4 h)
- [ ] Escena con la superficie, el hueco del ascensor y el módulo de hielo (2 h)
- [ ] `IceTests.cpp`: un campo esférico da una malla cerrada (1 h)

*Cerrada cuando* se ve el módulo de hielo entero y la prueba pasa.
*Tengo que saber explicar* cómo elige marching cubes los triángulos de cada celda con las tablas.

</details>

<details>
<summary><b>Semana 18 · 1-7 feb</b> · Fundir el hielo</summary>

- [ ] Chorro: Raycast contra Ice y fundido repartido con smoothstep (3 h)
- [ ] Dureza por profundidad y litros fundidos (1 h)
- [ ] Remallado de 2 chunks por frame y `SetShape` de la malla en Jolt (3 h)
- [ ] Medir `MtD.Melt`, `MtD.Remesh` y `MtD.SetShape` (1 h)
- [ ] Puerta de decisión 2 el viernes 5 (0,5 h)

*Cerrada cuando* fundo un túnel y puedo andar por él.
*Tengo que saber explicar* cómo se reparte el fundido para que salgan justo los litros pedidos.

</details>

## Iteración 10 · 8-21 feb · Melt the Deep II

<details>
<summary><b>Semana 19 · 8-14 feb</b> · Bolitas y fusión</summary>

- [ ] Pool de 600 bolitas con cuerpos inactivos y tope de 400 activas (2 h)
- [ ] Soltar una bolita por cada 2 L fundidos (1 h)
- [ ] Un `InstanceBatch` por nivel (1,5 h)
- [ ] Fusión desde la cola de contactos, con `MergeTests.cpp` (3,5 h)

*Cerrada cuando* las bolitas se fusionan en cadena sin perder litros.
*Tengo que saber explicar* por qué la fusión se hace después del paso de física y cómo se evita fusionar una bolita dos veces.

</details>

<details>
<summary><b>Semana 20 · 15-21 feb</b> · Aspiradora</summary>

- [ ] Aspiradora con OverlapSphere, cono y control de velocidad (3 h)
- [ ] Tanque de recogida y parada con el tanque lleno (1,5 h)
- [ ] Medir con 400 bolitas y ajustar amortiguación y colisión continua (1,5 h)
- [ ] Peces y objetos que se liberan al fundir (objetivo) (3 h)

*Cerrada cuando* la física con 400 bolitas está por debajo de 4 ms.
*Tengo que saber explicar* cómo se elige qué bolitas entran en el cono de la aspiradora.

</details>

## Iteración 11 · 22 feb-7 mar · Melt the Deep III

<details>
<summary><b>Semana 21 · 22-28 feb</b> · El ciclo de bajar y subir</summary>

- [ ] Venta en la superficie a 25 L/s con `Economy::Add` (1,5 h)
- [ ] `economy.json` de Melt the Deep y su tienda (2 h)
- [ ] Ascensor cinemático con la comprobación del hueco (3 h)
- [ ] Tanque de agua caliente (objetivo) (2 h)

*Cerrada cuando* hago el ciclo entero: bajar, fundir, aspirar, subir, vender y comprar.
*Tengo que saber explicar* cómo se mueve un cuerpo cinemático y cómo lleva al jugador encima.

</details>

<details>
<summary><b>Semana 22 · 1-7 mar</b> · Guardado del hielo y demo jugable de principio a fin</summary>

- [ ] RLE propia para la densidad, con prueba de ida y vuelta (2 h)
- [ ] Guardado de Melt the Deep: `ice.bin` y `gameData` (2 h)
- [ ] Porcentaje fundido del módulo y bonus al completarlo (1,5 h)
- [ ] HUD de Melt the Deep (1,5 h)
- [ ] Catálogo de especies (objetivo) (2 h)

*Cerrada*, para el hito interno del viernes 5, cuando Melt the Deep se juega de principio a fin en un módulo.
*Tengo que saber explicar* cómo funciona la RLE y por qué el hielo comprime tan bien.

</details>

## Iteración 12 · 8-21 mar · Balance y offline

<details>
<summary><b>Semana 23 · 8-14 mar</b> · El simulador de balance</summary>

- [ ] Simulador con paso de 1 s y las estrategias Cheapest, BestRatio y RoundRobin (4 h)
- [ ] Jugadores modelo de las tres demos (GDD 12) (2 h)
- [ ] Gráficas con ImPlot e informe con los objetivos (3 h)

*Cerrada cuando* el simulador dice en qué segundo llega cada mejora de las tres demos.
*Tengo que saber explicar* cómo decide BestRatio qué comprar.

</details>

<details>
<summary><b>Semana 24 · 15-21 mar</b> · Equilibrar y progreso offline</summary>

- [ ] `SimulatorTests.cpp` y exportación a CSV (1,5 h)
- [ ] Progreso offline y panel de bienvenida, con `OfflineTests.cpp` (2,5 h)
- [ ] Equilibrar Piece by Piece hasta cumplir sus objetivos (2 h)
- [ ] Equilibrar Melt the Deep hasta cumplir sus objetivos (2 h)

*Cerrada cuando* los objetivos de las dos demos salen en verde.
*Tengo que saber explicar* por qué el cálculo offline es exacto si no hay compras.

</details>

## Iteración 13 · 22 mar-4 abr · Colchón (Semana Santa)

<details>
<summary><b>Semana 25 · 22-28 mar</b> · Recuperar retrasos</summary>

- [ ] Terminar lo que vaya con retraso del nivel mínimo (hasta 6 h)

*Cerrada cuando* no queda ninguna tarea mínima atrasada.

</details>

<details>
<summary><b>Semana 26 · 29 mar-4 abr</b> · Retrasos o extras</summary>

- [ ] Seguir con los retrasos o, si voy al día, prestigio por capas o cuevas generadas (extra) (4 h)
- [ ] Comparar las horas del registro con las estimadas y corregir las estimaciones que quedan (1 h)

*Cerrada cuando* el planning de abril y mayo es realista con lo que he medido.

</details>

## Iteración 14 · 5-18 abr · Sonido, menús y jugadores

<details>
<summary><b>Semana 27 · 5-11 abr</b> · Sonido y menús</summary>

- [ ] `AudioSystem` con miniaudio: efectos y música (3 h)
- [ ] Sonidos de las demos: encaje, fallo, racha, chorro, aspiradora y fusión (1,5 h)
- [ ] Menús de inicio, pausa y ajustes (volumen, sensibilidad y formato de los números) (4 h)

*Cerrada cuando* las dos demos tienen sonido y se pueden jugar desde el menú de inicio.
*Tengo que saber explicar* cómo se reproducen los sonidos sin parar el bucle.

</details>

<details>
<summary><b>Semana 28 · 12-18 abr</b> · HUD definitivo y pruebas con jugadores</summary>

- [ ] HUD definitivo de Piece by Piece (2 h)
- [ ] HUD definitivo de Melt the Deep (2 h)
- [ ] Pruebas con compañeros: tiempo hasta la primera mejora, dónde se atascan, y un compañero que crea una mejora en el editor sin ayuda (3 h)
- [ ] Ajustar los jugadores modelo con lo medido (1 h)

*Cerrada cuando* tengo las notas de al menos tres jugadores.

</details>

## Iteración 15 · 19 abr-2 may · Arte y pulido

<details>
<summary><b>Semana 29 · 19-25 abr</b> · Arte</summary>

- [ ] Taller, mesas y bandeja en 3ds Max, exportados a glTF (4 h)
- [ ] Pistola, tanque, ascensor y piscina en 3ds Max (5 h)

*Cerrada cuando* las dos demos usan sus modelos.

</details>

<details>
<summary><b>Semana 30 · 26 abr-2 may</b> · Pulido y congelación</summary>

- [ ] Shader del hielo con proyección triplanar y translucidez, y material del agua (4 h)
- [ ] Pulir los diez primeros minutos de cada demo (4 h)
- [ ] Congelación de funciones el viernes 30 (0,5 h)

*Cerrada cuando* no queda ninguna función nueva por empezar.
*Tengo que saber explicar* qué es la proyección triplanar y por qué la necesita el hielo.

</details>

## Iteración 16 · 3-16 may · Optimización y pruebas

<details>
<summary><b>Semana 31 · 3-9 may</b> · Optimización medida</summary>

- [ ] Escenarios fijos de medida y capturas antes de optimizar (2 h)
- [ ] Frustum culling y agrupar llamadas de dibujo (5 h)
- [ ] Capturas después y tabla de antes y después en la sección 19 del TDD (2 h)

*Cerrada cuando* cada demo va a 60 FPS en su escenario fijo.
*Tengo que saber explicar* cómo se comprueba si una caja está dentro del frustum.

</details>

<details>
<summary><b>Semana 32 · 10-16 may</b> · Pruebas y errores</summary>

- [ ] Pruebas en el PC de clase con la lista de comprobación (2 h)
- [ ] Corregir los errores encontrados (4 h)
- [ ] Completar las pruebas automáticas que falten (3 h)

*Cerrada cuando* no queda ningún error que rompa una partida.

</details>

## Iteración 17 · 17-30 may · Documentación y defensa

<details>
<summary><b>Semana 33 · 17-23 may</b> · Documentación y builds</summary>

- [ ] Guía para hacer un incremental con el motor, paso a paso con la demo 0 (6 h)
- [ ] Builds finales de las tres demos con la etiqueta `ae4` preparada (2 h)

*Cerrada cuando* alguien podría seguir la guía sin preguntarme.

</details>

<details>
<summary><b>Semana 34 · 24-30 may</b> · Vídeo y presentación</summary>

- [ ] Vídeo de las demos (3 h)
- [ ] Presentación de la defensa (5 h)

*Cerrada cuando* la presentación está entera y cabe en el tiempo.

</details>

> **AE4 · presentación y defensa · viernes 4 de junio.**

## Iteración 18 · 31 may-4 jun · Defensa

<details>
<summary><b>Semana 35 · 31 may-4 jun</b> · Ensayo y defensa</summary>

- [ ] Ensayo de la defensa con el tiempo cronometrado (2 h)
- [ ] Defensa el viernes 4 (1 h)

</details>
