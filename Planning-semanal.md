*Redacción: Claude (IA), a partir de mis decisiones. Detalle en [Uso de IA](Uso-de-IA).*

> Guía semana a semana del proyecto, del 5 de octubre de 2026 al 4 de junio de 2027. Cada semana tiene entre 8 y 10 horas de tareas de las 12 que le dedico (unas 294 de 420 en total); el resto es margen. Marco cada tarea al terminarla (cambiando `[ ]` por `[x]`) y, al cerrar la semana, compruebo las dos líneas del final: cuándo la doy por cerrada y qué tengo que saber explicar sin mirar el código. Cada sesión de trabajo va al [Registro de desarrollo](Registro-de-desarrollo). Las tareas que no son de nivel mínimo llevan su nivel al lado de las horas.

## Cómo trabajo con la IA

El proyecto es mío: lo diseño, lo programo y lo defiendo yo. Claude me ayuda como lo haría un compañero con más experiencia en C++, con estas reglas:

- Antes de empezar cada sistema, Claude me explica el concepto y me señala la documentación. El código lo escribo yo.
- Cuando me atasco, Claude me ayuda a encontrar el error con preguntas y revisando lo que he escrito antes de darme la solución.
- Claude revisa mis cambios antes de cada commit a `main` y me propone pruebas.
- Si Claude escribe código (configuración, un shader de ejemplo o un trozo que no me sale), va marcado con `<<hecho por IA>>`, lo apunto en el registro y no doy la tarea por cerrada hasta que lo sé explicar línea a línea.
- Lo que tengo que saber explicar de cada semana es mi repaso para la AE3.
- Las decisiones son mías y quedan en el Registro de desarrollo, con las horas y la ayuda que he tenido.

## Orden del trabajo

Primero la base del motor y la capa incremental (hasta la AE2), después la física y la escena, luego los módulos de mecánicas que salen de la [Investigación de incrementales](Investigacion-de-incrementales), cada uno con su muestra en el muestrario, y al final las dos demos montadas con esos módulos. Así, cuando llegan las demos, casi todo lo que necesitan ya está hecho y probado.

## Ritmo

- 12 horas a la semana. Las tareas suman entre 8 y 10, y menos en Navidad y Semana Santa.
- Si una semana se me va, no la recupero apretando la siguiente: lo que falte pasa a las semanas de colchón (25 y 26) o se recorta según su nivel. Primero caen las tareas extra, después las de objetivo.
- El tablero de GitHub Projects tiene exactamente estas tareas, con su semana, iteración, área, nivel y horas.
- Una tarea está hecha cuando compila sin avisos en release, pasa sus pruebas si es lógica pura, no se sale del presupuesto de 16,6 ms por frame y la sé explicar.
- Mido antes de optimizar: captura de Tracy antes y después de cada cambio de rendimiento.

## Hitos y puertas de decisión

| Fecha | Semana | Hito |
| --- | --- | --- |
| Vie 13 nov 2026 | 6 | AE2 · presentación del estado del proyecto |
| Vie 27 nov 2026 | 8 | Puerta de decisión 1 |
| Vie 15 ene 2027 | 15 | AE3 · examen individual de autoría |
| Vie 5 feb 2027 | 18 | Puerta de decisión 2 |
| Vie 19 feb 2027 | 20 | Hito interno: módulos del motor terminados y seis muestras en el muestrario |
| Vie 30 abr 2027 | 30 | Congelación de funciones |
| Vie 4 jun 2027 | 35 | AE4 · presentación y defensa |

- En la puerta 1, si la física y las escenas no están, dedico la semana 9 a terminarlas, los módulos de azar y progresión se comprimen en las semanas 10 a 13 y la vista gráfica del árbol de mejoras pasa a ser una lista.
- En la puerta 2, si el terreno no funciona o no se guarda, Melt the Deep pasa a usar un hielo de bloques sin marching cubes y la ventana de escritorio pasa a extra.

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
- [ ] `BigNumTests.cpp` con los casos de la sección 22 del TDD que ya se puedan probar (1 h)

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
<summary><b>Semana 5 · 2-8 nov</b> · La capa incremental básica para la AE2</summary>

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
- [ ] Primeras medidas con Tracy en la demo 0 y en la escena de cubos, apuntadas en la sección 21 del TDD (1 h)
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

## Iteración 5 · 30 nov-13 dic · Azar, colecciones y progresión

<details>
<summary><b>Semana 9 · 30 nov-6 dic</b> · El azar con suerte y las colecciones</summary>

- [ ] Tablas de botín: pesos, rarezas, semilla y garantía tras N intentos, con `LootTests.cpp` (4 h)
- [ ] Suerte como estadística que mueve los pesos, y premios con castigo (2 h)
- [ ] Colecciones: catálogo con rareza, contador y efecto opcional (2 h)
- [ ] Muestrario: el ejecutable con su menú y la muestra de tirada de premios (1 h)

*Cerrada cuando* cien mil tiradas salen con las frecuencias esperadas (menos de un 1 % de error) y la muestra enseña cómo cambian con la suerte.
*Tengo que saber explicar* cómo se elige un premio con pesos, cómo la suerte cambia esos pesos y cómo funciona la garantía.

</details>

<details>
<summary><b>Semana 10 · 7-13 dic</b> · Hitos y partidas limitadas</summary>

- [ ] Hitos y maestría: modificadores que crecen con lo ganado o lo encontrado (3 h)
- [ ] Partidas limitadas: recurso que se agota, fin con resumen, lo que se conserva y lo que se reinicia (4 h)
- [ ] `MilestoneTests.cpp` y `RunTests.cpp` (1 h)
- [ ] Muestra de partida corta con temporizador (1 h)

*Cerrada cuando* una partida de la muestra acaba al agotarse el tiempo, enseña el resumen y lo comprado entre partidas se mantiene.
*Tengo que saber explicar* de dónde sacan su nivel los modificadores de un hito y qué se guarda y qué se reinicia al acabar una partida.

</details>

## Iteración 6 · 14-27 dic · Árbol de mejoras e inventario (Navidad, menos carga)

<details>
<summary><b>Semana 11 · 14-20 dic</b> · El árbol de mejoras</summary>

- [ ] Árbol de mejoras en JSON: nodos con requisitos, posición y coste, y el cargador que detecta ciclos (4 h)
- [ ] Vista del árbol con ImGui: líneas, zoom, desplazamiento y estado de cada nodo (4 h)

*Cerrada cuando* en la muestra de partida corta se compra un árbol de 20 nodos y los nodos se abren al comprar sus vecinos.
*Tengo que saber explicar* cómo se comprueba que el árbol no tiene ciclos y cuándo está disponible un nodo.

</details>

<details>
<summary><b>Semana 12 · 21-27 dic</b> · Capacidad y viajes</summary>

- [ ] Inventario por volumen o peso, añadir parcial y aviso de lleno (2 h)
- [ ] Puntos de venta que vacían el inventario a cierto ritmo, con `InventoryTests.cpp` (2 h)

*Cerrada cuando* una prueba llena el inventario, vende a 25 unidades por segundo y cobra lo esperado.
*Tengo que saber explicar* qué pasa cuando se intenta meter algo que solo cabe en parte.

</details>

## Iteración 7 · 28 dic-10 ene · Automatización y repaso de autoría

<details>
<summary><b>Semana 13 · 28 dic-3 ene</b> · Ayudantes y cadenas de producción</summary>

- [ ] Ayudantes: repiten una acción (producir, tirar una tabla o fabricar) cada cierto tiempo (3 h)
- [ ] Cadenas de producción: recetas de entrada y salida por tiempo, con máquinas que se paran si falta algo (4 h · objetivo)
- [ ] Muestra de fábrica con ayudantes y recetas (1 h · objetivo)

*Cerrada cuando* la fábrica de la muestra produce sola y se para cuando le falta material.
*Tengo que saber explicar* cómo avanza una receta en cada paso fijo y cómo se calcula el progreso offline cuando hay recetas.

</details>

<details>
<summary><b>Semana 14 · 4-10 ene</b> · Eventos y repaso de autoría</summary>

- [ ] Eventos y amenaza: sucesos por tiempo o probabilidad y una presión que crece con el progreso (3 h · objetivo)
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
- [ ] Editor de economía: árbol de recursos, estadísticas, mejoras, tablas de botín y desbloqueos (3 h)

*Cerrada cuando* el examen está hecho y el editor muestra la economía, las tablas de botín y el árbol de la muestra.

</details>

<details>
<summary><b>Semana 16 · 18-24 ene</b> · Editar sin reiniciar y récords</summary>

- [ ] Inspector del editor que edita y guarda `economy.json`, con validación (3 h)
- [ ] `FileWatcher` y recarga en caliente de `economy.json`, shaders e `input.json` (3 h · objetivo)
- [ ] Ventana de partida y ventana de botín con las probabilidades actuales (1 h)
- [ ] Récords y logros: cronómetro, mejores tiempos y logros locales (2 h · objetivo)

*Cerrada cuando* cambio un coste en el editor y la muestra lo usa sin reiniciar.
*Tengo que saber explicar* cómo se conserva el estado al recargar y dónde se guardan los récords para que sobrevivan a una partida nueva.

</details>

## Iteración 9 · 25 ene-7 feb · Terreno que se destruye

<details>
<summary><b>Semana 17 · 25-31 ene</b> · El terreno como módulo del motor</summary>

- [ ] Campo de densidad por chunks y marching cubes en la CPU con las tablas de Paul Bourke (5 h)
- [ ] Capas por profundidad con dureza y tabla de botín (2 h)
- [ ] `DensityFieldTests.cpp`: un campo esférico da una malla cerrada (1 h)
- [ ] Muestra de cavar: cursor que quita terreno y mochila que se llena (1 h)

*Cerrada cuando* en la muestra se cava un hoyo y cada capa da su material.
*Tengo que saber explicar* cómo elige marching cubes los triángulos de cada celda y cómo se decide qué material sale.

</details>

<details>
<summary><b>Semana 18 · 1-7 feb</b> · Cavar, remallar y guardar el terreno</summary>

- [ ] Herramienta de terreno: quitar densidad en una esfera con smoothstep y devolver el volumen exacto (3 h)
- [ ] Remallado repartido entre frames y `SetShape` de la malla en Jolt (3 h)
- [ ] RLE propia para guardar la densidad, con prueba de ida y vuelta (2 h)
- [ ] Medir `World.Terrain` y puerta de decisión 2 el viernes 5 (1 h)

*Cerrada cuando* cavo un túnel en la muestra, puedo andar por él y se guarda y se carga igual.
*Tengo que saber explicar* cómo se reparte lo que se quita para que el volumen salga exacto y por qué el terreno comprime tan bien con RLE.

</details>

## Iteración 10 · 8-21 feb · Montones de objetos y superficie

<details>
<summary><b>Semana 19 · 8-14 feb</b> · Montones de objetos y herramientas de área</summary>

- [ ] Montones de objetos: miles de objetos por instancias, con física solo en una burbuja alrededor del jugador (4 h)
- [ ] Herramientas de área: radio y cono para atraer, empujar y recoger (3 h)
- [ ] Muestra de hojas con soplador y rastrillo, zonas con porcentaje y cronómetro (2 h)

*Cerrada cuando* la muestra mueve 50.000 hojas a 60 FPS.
*Tengo que saber explicar* cómo entra y sale un objeto de la burbuja de física sin que se note.

</details>

> **Hito interno · módulos del motor terminados y seis muestras en el muestrario · viernes 19 de febrero.**

<details>
<summary><b>Semana 20 · 15-21 feb</b> · Superficie que se descubre y ventana de escritorio</summary>

- [ ] Superficie que se descubre: máscara en una textura que se pinta con un pincel y porcentaje descubierto (4 h)
- [ ] Muestra de rasca con premios de la tabla de botín y un robot que rasca solo (2 h)
- [ ] Ventana de escritorio: franja sin bordes, transparente y siempre encima, probada con la demo 0 (3 h · objetivo)

*Cerrada cuando* la rasca se descubre con el ratón, da su premio al pasar del 60 % y la demo 0 funciona en una franja del escritorio.
*Tengo que saber explicar* cómo se sabe qué porcentaje de la máscara está descubierto sin leer la textura entera.

</details>

## Iteración 11 · 22 feb-7 mar · Piece by Piece

<details>
<summary><b>Semana 21 · 22-28 feb</b> · Generador de piezas y sus mallas</summary>

- [ ] Generador de poliominós con semilla, unión de huérfanas, forma canónica y quiralidad, con `PolyominoTests.cpp` (5 h)
- [ ] Mallas de pieza con la cara pintada y su shader (4 h)

*Cerrada cuando* las pruebas pasan y un cuadro de 8 × 6 se ve cortado en piezas.
*Tengo que saber explicar* el crecimiento por anchura aleatoria y cómo se decide si una pieza es quiral.

</details>

<details>
<summary><b>Semana 22 · 1-7 mar</b> · El taller y coger piezas</summary>

- [ ] Taller en una escena JSON, jugador con `CharacterVirtual` y montón asentado con 120 pasos de física (4 h)
- [ ] Coger, girar, voltear y soltar, con el giro rechazado si choca (4 h)

*Cerrada cuando* cojo, giro, volteo y suelto piezas sin que atraviesen paredes.
*Tengo que saber explicar* por qué la pieza sostenida es cinemática y cómo se comprueba un giro antes de hacerlo.

</details>

## Iteración 12 · 8-21 mar · Piece by Piece y Melt the Deep

<details>
<summary><b>Semana 23 · 8-14 mar</b> · Piece by Piece de principio a fin</summary>

- [ ] Tablero: encaje, rebote, progreso y cuadro siguiente (5 h)
- [ ] Moneda con racha, tienda con `economy.json` y bandeja con el módulo de capacidad (3,5 h)
- [ ] Guardado de Piece by Piece (1 h)

*Cerrada cuando* Piece by Piece se juega de principio a fin en su nivel mínimo.
*Tengo que saber explicar* cómo usa la demo los módulos del motor sin saber qué mejora hay detrás.

</details>

<details>
<summary><b>Semana 24 · 15-21 mar</b> · Melt the Deep montado con los módulos</summary>

- [ ] Melt the Deep: escena, hielo con el terreno del motor y chorro como herramienta de terreno (3 h)
- [ ] Bolitas con el módulo de montones y fusión por niveles desde la cola de contactos, con `MergeTests.cpp` (4 h)
- [ ] Aspiradora con la herramienta de área y tanque con el módulo de capacidad (2,5 h)

*Cerrada cuando* fundo hielo, las bolitas se fusionan y la aspiradora llena el tanque.
*Tengo que saber explicar* por qué la fusión se hace después del paso de física y cómo se evita fusionar una bolita dos veces.

</details>

## Iteración 13 · 22 mar-4 abr · Colchón (Semana Santa)

<details>
<summary><b>Semana 25 · 22-28 mar</b> · Recuperar retrasos</summary>

- [ ] Terminar lo que vaya con retraso del nivel mínimo (hasta 6 h) (6 h)

*Cerrada cuando* no queda ninguna tarea mínima atrasada.

</details>

<details>
<summary><b>Semana 26 · 29 mar-4 abr</b> · Retrasos o extras</summary>

- [ ] Seguir con los retrasos o, si voy al día, uno de la reserva (prestigio, cuevas, galería...) (4 h · extra)
- [ ] Comparar las horas del registro con las estimadas y corregir las estimaciones que quedan (1 h)

*Cerrada cuando* el planning de abril y mayo es realista con lo que he medido.

</details>

## Iteración 14 · 5-18 abr · Melt the Deep y balance

<details>
<summary><b>Semana 27 · 5-11 abr</b> · Melt the Deep de principio a fin</summary>

- [ ] Venta en la superficie, tienda y ascensor cinemático con la comprobación del hueco (5 h)
- [ ] Guardado y HUD de Melt the Deep (3 h)
- [ ] Porcentaje del módulo con una zona y bonus al completarlo (1,5 h)

*Cerrada cuando* Melt the Deep se juega de principio a fin en un módulo.
*Tengo que saber explicar* cómo se mueve un cuerpo cinemático y cómo lleva al jugador encima.

</details>

<details>
<summary><b>Semana 28 · 12-18 abr</b> · Simulador de balance y progreso offline</summary>

- [ ] Simulador con jugador modelo y estrategias Cheapest, BestRatio y RoundRobin, con `SimulatorTests.cpp` (4 h · objetivo)
- [ ] Gráficas con ImPlot, informe con los objetivos y exportación a CSV (3 h · objetivo)
- [ ] Progreso offline con panel de bienvenida y `OfflineTests.cpp` (2 h · objetivo)

*Cerrada cuando* el simulador dice en qué segundo llega cada mejora de las tres demos.
*Tengo que saber explicar* cómo decide BestRatio qué comprar y por qué el cálculo offline es exacto si no hay compras.

</details>

## Iteración 15 · 19 abr-2 may · Balance, sonido y pulido

<details>
<summary><b>Semana 29 · 19-25 abr</b> · Equilibrar, sonido y menús</summary>

- [ ] Equilibrar las dos demos con el simulador hasta cumplir sus objetivos (3 h · objetivo)
- [ ] `AudioSystem` con miniaudio y los sonidos de las demos y las muestras (3 h · objetivo)
- [ ] Menús de inicio, pausa y ajustes (volumen, sensibilidad y formato de los números) (3 h · objetivo)

*Cerrada cuando* los objetivos de balance salen en verde y las demos se juegan desde el menú de inicio.
*Tengo que saber explicar* cómo se reproducen los sonidos sin parar el bucle.

</details>

<details>
<summary><b>Semana 30 · 26 abr-2 may</b> · Jugadores, pulido y congelación</summary>

- [ ] Pruebas con compañeros, incluido uno que crea una mejora en el editor sin ayuda (3 h · objetivo)
- [ ] Pulir los diez primeros minutos de las dos demos (3 h · objetivo)
- [ ] Arte sencillo de 3ds Max para las dos demos, exportado a glTF (2,5 h · objetivo)
- [ ] Congelación de funciones el viernes 30 (0,5 h)

*Cerrada cuando* tengo las notas de al menos tres jugadores y no queda ninguna función nueva por empezar.

</details>

## Iteración 16 · 3-16 may · Optimización y pruebas

<details>
<summary><b>Semana 31 · 3-9 may</b> · Optimización medida</summary>

- [ ] Escenarios fijos de medida y capturas antes de optimizar (2 h)
- [ ] Frustum culling y agrupar llamadas de dibujo (5 h · objetivo)
- [ ] Capturas después y tabla de antes y después en la sección 21 del TDD (2 h)

*Cerrada cuando* cada demo y cada muestra van a 60 FPS en su escenario fijo.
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

- [ ] Guía para hacer un incremental nuevo con el motor combinando módulos, paso a paso (6 h)
- [ ] Builds finales de la demo 0, el muestrario y las dos demos, con la etiqueta `ae4` preparada (2 h)

*Cerrada cuando* alguien podría seguir la guía sin preguntarme.

</details>

<details>
<summary><b>Semana 34 · 24-30 may</b> · Vídeo y presentación</summary>

- [ ] Vídeo de las demos y del muestrario (3 h)
- [ ] Presentación de la defensa (5 h)

*Cerrada cuando* la presentación está entera y cabe en el tiempo.

</details>

## Iteración 18 · 31 may-4 jun · Defensa

> **AE4 · presentación y defensa · viernes 4 de junio.**

<details>
<summary><b>Semana 35 · 31 may-4 jun</b> · Ensayo y defensa</summary>

- [ ] Ensayo de la defensa con el tiempo cronometrado (2 h)
- [ ] Defensa el viernes 4 (1 h)


</details>

## Reserva (extra)

Tareas que solo entran si sobra tiempo, en este orden de preferencia:

- [ ] Prestigio por capas (4 h)
- [ ] Galería de cuadros terminados (3 h)
- [ ] Pista de Piece by Piece (2 h)
- [ ] Encargos con plazo (3 h)
- [ ] Tablero por zonas (3 h)
- [ ] Ayudante del taller con el módulo de ayudantes (2 h)
- [ ] Cuadros propios con imágenes del jugador (3 h)
- [ ] Tanque de agua caliente y temperatura del chorro (3 h)
- [ ] Peces y catálogo de especies con el módulo de colecciones (3 h)
- [ ] Objetos atrapados que se liberan al fundir (3 h)
- [ ] Cuevas generadas por procedimiento en el terreno (6 h)
- [ ] Shader del hielo con proyección triplanar y del agua (4 h)
- [ ] Terreno calculado en la GPU con compute shaders (8 h)
- [ ] Editor de escenas con gizmos (8 h)
- [ ] Versión web con Emscripten (8 h)
- [ ] Grabar y repetir lo que hace el jugador como automatización (6 h)
