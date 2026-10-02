*Redacción: Claude (IA), a partir de mis decisiones, de los documentos de las dos propuestas y de la [Investigación de incrementales](Investigacion-de-incrementales). Lo reviso y lo corrijo en la semana 1. Detalle en [Uso de IA](Uso-de-IA).*

> Este documento describe qué hace el motor, qué mecánicas trae y cómo son sus demos. Las cifras (costes, tasas, tiempos) son valores de partida: las ajusto con el simulador de balance y cada cambio queda apuntado en la sección 25 del [TDD](TDD).

## 1. Concepto

El Motor de incrementales es un motor de juego en C++ hecho para un solo género. Un incremental se sostiene sobre las mismas piezas aunque el juego sea muy distinto: recursos que suben, mejoras que cuestan cada vez más, estadísticas que cambian al comprar, números que se salen de lo que cabe en un `double` y una curva de progreso que hay que ajustar a mano durante semanas. El motor trae todo eso resuelto y definido en datos, y añade lo que más tiempo me costó en mis dos propuestas: comprobar el ritmo del juego sin tener que jugarlo entero cada vez.

Para que no se quede en mis dos juegos, el motor sale de revisar los incrementales más jugados de 2025 y 2026 ([Investigación de incrementales](Investigacion-de-incrementales)). Casi todos se construyen con las mismas piezas: azar con suerte, árboles de mejoras, partidas que acaban cuando se agota algo, colecciones, ayudantes, terreno que se cava y montones de objetos que se recogen. El motor las trae como módulos que se configuran con datos, de forma que un concepto nuevo, como un juego de rascas o uno de limpiar hojas, se monta combinándolos.

No compite con Unity ni con Godot. Hace menos cosas, pero lo que necesita un incremental lo hace sin programarlo: la economía y las mecánicas se escriben en un JSON o se editan dentro del propio motor, se simulan en segundos y se prueban en el juego sin reiniciarlo.

## 2. Para quién es

- Para mí y para equipos pequeños que hacen incrementales, sobre todo los que mezclan la economía con una parte física en 3D.
- Dentro de un equipo hay dos usuarios. El programador hace la parte jugable propia de cada juego y usa la API del motor. El diseñador no programa: elige módulos, define recursos, mejoras, tablas de botín y árboles en el editor y ajusta la curva con el simulador.

## 3. Pilares

1. La economía es dato, no código. Ningún coste, premio ni efecto de mejora está escrito en C++; todo sale de `economy.json`.
2. Mecánicas probadas que se combinan. Cada módulo sale de juegos que funcionan hoy y se puede usar solo o junto a otros.
3. Equilibrar sin salir del motor. El simulador de balance responde en segundos a la pregunta de cuándo llega cada mejora.
4. Incrementales físicos a 60 FPS. Miles de objetos con física y render por instancias, porque los incrementales en 3D mueven muchos objetos a la vez.

## 4. Referencias

El detalle de cada juego está en la [Investigación de incrementales](Investigacion-de-incrementales).

| Referencia | Qué tomo |
| --- | --- |
| Cookie Clicker | El patrón clásico de generadores con coste ×1,15 por compra, que uso en la demo de prueba |
| Antimatter Dimensions | Números que pasan de 1e308 y obligan a tener un tipo propio de número grande |
| A Game About Digging A Hole | Terreno que se destruye con materiales por profundidad, inventario que obliga a subir a vender, batería que castiga si se agota |
| Leaf it Alone | Miles de objetos pequeños, herramientas de área, zonas con porcentaje y récords de tiempo |
| Needle In A Haystack Simulator | Cantidades enormes de objetos, herramientas que se mejoran hasta la clasificación automática y objetos perdidos que coleccionar |
| Scritchy Scratchy | Rascas con reglas propias, suerte que se mejora, premios con castigo y un robot que rasca solo |
| Gamblers Table | Azar, objetos con efectos distintos, ayudantes y un árbol de talentos enorme |
| Dwarf Eats Mountain | Trabajadores con oficios, transporte con tiempo, una amenaza que crece y artefactos con efectos |
| Nodebuster y To The Core | Partidas cortas limitadas por un recurso, árbol de mejoras y maestría por material |
| Nightwater | Cadenas de producción, hitos por recurso y épocas |
| Rusty's Retirement | Un incremental que vive en una franja del escritorio |
| Slime Rancher y PowerWash Simulator | La aspiradora y la satisfacción de limpiar por partes, en Melt the Deep |
| Anthony Pecorella, *The Math of Idle Games* | Las fórmulas de coste y de producción |
| Unity y Godot | Lo que no hago: un editor de escenas completo y un motor para cualquier género |

## 5. Qué entiende el motor por un incremental

Estos son los conceptos de la capa incremental, los que tiene cualquier juego hecho con el motor.

| Concepto | Qué es | En Piece by Piece | En Melt the Deep |
| --- | --- | --- | --- |
| Recurso | Una cantidad que sube y se gasta, y que puede llegar a ser enorme | Moneda | Dinero (el agua vendida) |
| Estadística | Un valor de juego con su base y sus límites, que cambian las mejoras | Velocidad al andar, huecos de la bandeja | Potencia del chorro, capacidad del tanque |
| Mejora | Algo que se compra por niveles, con coste creciente, y que cambia una o varias estadísticas | Correr, capacidad de carga | Potencia de presión, capacidad |
| Generador | Algo que produce un recurso por segundo sin que el jugador haga nada | El ayudante del taller (extra) | No hay en la demo |
| Ingreso activo | Recurso que gana el jugador al hacer algo; lo suma el código de la demo | Cada pieza encajada | Cada litro vendido |
| Desbloqueo | Una condición que hace aparecer una mejora o un generador | La pista aparece al ganar 300 monedas en total (extra) | La mejora del ascensor aparece al vender 2.000 L (extra) |
| Progreso offline | Lo que producen los generadores y ayudantes mientras el juego está cerrado | Lo que coloca el ayudante (extra) | No aplica |

## 6. Módulos de mecánicas

Además de la capa incremental, el motor trae estos módulos. Cada uno se configura con datos, se puede usar solo o junto a otros y tiene su muestra en el muestrario (sección 11).

| Grupo | Módulo | Para qué sirve | Ejemplo | Nivel |
| --- | --- | --- | --- | --- |
| Azar y colecciones | Tablas de botín y suerte | Sacar premios de una tabla con pesos y rarezas. La suerte es una estadística que favorece lo raro, y una garantía asegura algo raro tras N intentos sin suerte | Lo que da una rasca, un cofre o una capa de tierra | Mínimo |
| Azar y colecciones | Riesgo y castigo | Entradas de una tabla que quitan en vez de dar, para premios grandes con peligro | La rasca que te quita la mitad del dinero | Mínimo |
| Azar y colecciones | Colecciones | Catálogo de objetos que se encuentran, con rareza, contador y un efecto opcional al tenerlos | Los 34 objetos perdidos del pajar, las especies de Melt the Deep | Mínimo |
| Progresión | Árbol de mejoras | Mejoras conectadas con requisitos y posición, que se abren al comprar sus vecinas | El árbol de talentos de Gamblers Table | Mínimo |
| Progresión | Partidas limitadas | Una partida acaba cuando se agota algo (tiempo, combustible, batería), enseña un resumen y lo comprado con la moneda permanente se mantiene | Las rondas de Nodebuster, la batería de Digging A Hole | Mínimo |
| Progresión | Hitos y maestría | Bonificaciones que crecen con lo ganado o lo encontrado de algo | Cada 100 de piedra, un 2 % más rápido picando | Mínimo |
| Progresión | Prestigio por capas | Reiniciar a cambio de una moneda que multiplica lo demás | Las chispas de la demo 0 | Extra |
| Automatización | Ayudantes | Algo que repite una acción solo cada cierto tiempo: producir, tirar una tabla de botín o fabricar | El robot de las rascas, los porteadores de los enanos | Mínimo |
| Automatización | Cadenas de producción | Recetas que convierten unos recursos en otros con tiempo, en máquinas que se paran si les falta material | Los hornos de Nightwater | Objetivo |
| Mundo físico | Terreno que se destruye | Un volumen en 3D que se cava, se perfora o se funde, con capas por profundidad que tienen su dureza y su tabla de botín | El agujero de Digging A Hole, el hielo de Melt the Deep | Mínimo |
| Mundo físico | Montones de objetos | Miles de objetos pequeños dibujados por instancias, con física solo cerca del jugador | Las hojas de Leaf it Alone, las bolitas de Melt the Deep | Mínimo |
| Mundo físico | Herramientas de área | Algo que actúa en un radio o un cono para atraer, empujar o recoger | Soplador, rastrillo, aspiradora | Mínimo |
| Mundo físico | Superficie que se descubre | Una capa que se raspa o se limpia con el ratón y dice qué porcentaje está descubierto | Una rasca | Mínimo |
| Mundo físico | Capacidad y viajes | Inventario por volumen o peso y puntos de venta que lo vacían | La mochila de Digging A Hole, el tanque de Melt the Deep, la bandeja de Piece by Piece | Mínimo |
| Mundo físico | Zonas con porcentaje | Áreas que se completan y avisan al 90 % y al 100 % | El jardín de Leaf it Alone, el módulo de Melt the Deep | Mínimo |
| Extras pequeños | Eventos y amenaza | Sucesos por tiempo o probabilidad y una presión que crece con el progreso | La montaña que contraataca en Dwarf Eats Mountain | Objetivo |
| Extras pequeños | Récords y logros | Cronómetro de partida, mejores tiempos y logros locales | Los marcadores de Leaf it Alone | Objetivo |
| Extras pequeños | Ventana de escritorio | El juego en una franja de la pantalla, sin bordes y siempre encima | Rusty's Retirement | Objetivo |

### 6.1 Cómo se combinan

Un concepto nuevo se monta eligiendo módulos. Por ejemplo:

- Un juego de rascas usa las tablas de botín con riesgo, la superficie que se descubre, los ayudantes (el robot) y el árbol de mejoras.
- Uno de limpiar hojas usa los montones de objetos, las herramientas de área, las zonas con porcentaje y los récords.
- Uno de cavar usa el terreno con capas y botín, la capacidad y viajes, las partidas limitadas (la batería) y las colecciones.
- Uno de fábrica usa los ayudantes, las cadenas de producción, los hitos y los eventos.

## 7. Cómo se hace un incremental con el motor

1. Copio la carpeta de la demo de prueba como plantilla y le cambio el nombre.
2. Elijo los módulos que necesita mi concepto (sección 6.1) y los defino en el editor o en `economy.json`: recursos, estadísticas, mejoras, tablas de botín, árbol, partidas, inventarios, ayudantes.
3. Programo solo la parte jugable propia del juego. Donde el jugador gana algo, llamo a `Economy::Add` o tiro una tabla de botín, y para saber el efecto de las mejoras solo pregunto `Economy::Stat`.
4. Le digo al simulador cuánto gana un jugador típico según sus estadísticas (sección 14) y simulo media hora de partida.
5. Ajusto costes, tasas y pesos hasta que se cumplen los objetivos de balance, y lo pruebo jugando con el editor abierto: cada cambio se recarga en caliente.
6. El guardado, el formato de los números, los récords y el progreso offline ya funcionan sin escribir nada más.

## 8. El editor

El editor no es una aplicación aparte: es una capa de ventanas que se abre con F1 encima del juego en marcha, como las herramientas de depuración de muchos juegos. Así no hace falta un modo de jugar y parar, y lo que cambio se ve al momento.

| Ventana | Para qué |
| --- | --- |
| Economía | Lista de recursos, estadísticas, mejoras, generadores, desbloqueos, tablas de botín, colecciones, inventarios, ayudantes y recetas, con un inspector para editar cada campo. Guarda en `economy.json` y avisa de los errores (ids repetidos, referencias que no existen, tasas menores que 1, ciclos en el árbol) |
| Árbol de mejoras | El árbol dibujado con sus nodos y líneas, para moverlos, conectarlos y probar compras |
| Botín | Las probabilidades reales de cada tabla con la suerte actual, y un botón para tirar 1.000 veces y ver qué sale |
| Partida | Valores actuales: recursos, niveles, estadísticas finales, colecciones e inventarios. Permite darse recursos para probar |
| Simulador | Elegir estrategia y duración, simular y ver las gráficas y el informe con cada objetivo en verde o en rojo |
| Escena | Lista de entidades con su posición, rotación y escala, editables |
| Rendimiento | FPS y milisegundos por sistema, con el presupuesto marcado |
| Consola | Mensajes del log, filtrados por nivel |

Con el editor abierto el ratón queda libre y el juego sigue corriendo. F2 pausa la partida, F5 la guarda, F9 la carga y F10 cambia a la ventana de escritorio.

## 9. Reglas comunes a todos los juegos

### 9.1 Números en pantalla

- Hasta 999.999 se muestran enteros con punto de miles, por ejemplo 12.345.
- Desde el millón, tres cifras significativas y un sufijo de la escala corta, la habitual en los incrementales: 1,23 M, 45,6 B, 789 T, y después Qa, Qi, Sx, Sp, Oc y No. La B son mil millones, no el billón español.
- A partir de 1e33, notación científica: 1,23e45.
- La coma es el separador decimal. En los ajustes se puede elegir notación científica para todo.

### 9.2 Costes y compra

- `coste(n) = base × tasa^n` para el nivel n. Las tasas van de 1,07 a 1,15 en los generadores y hasta 1,25 en mejoras con pocos niveles.
- Se puede comprar de uno en uno, de diez en diez o el máximo que se pueda pagar.

### 9.3 Azar

- Todo el azar sale de una semilla que se guarda con la partida, así que cargar una partida no cambia lo que va a salir y las pruebas son repetibles.
- La suerte multiplica el peso de cada premio según su rareza: con suerte 1 las probabilidades son las de la tabla, y con suerte 2 un premio de rareza 3 pesa 8 veces más.

### 9.4 Progreso offline

- Por defecto, tope de 8 horas y 50 % de eficiencia, configurables en cada juego. Al volver, un panel dice cuánto se ha ganado.

### 9.5 Guardado

- Automático cada 30 segundos y al salir. Un archivo por juego; si se estropea, se carga la copia anterior. Los récords van en un archivo aparte, para que sobrevivan a una partida nueva.

## 10. Demo 0 · Clicker de prueba

Sirve para enseñar la capa incremental en la AE2 sin nada de 3D, después como plantilla para empezar un juego nuevo y también para probar la ventana de escritorio. Todo son ventanas de ImGui.

- Un recurso, la energía. El botón de generar da 1 por clic (estadística `energia_por_clic`).
- Cuatro generadores y cuatro mejoras de un solo nivel, que aparecen al cumplir su condición.

| Generador | Coste base | Tasa | Produce cada uno |
| --- | --- | --- | --- |
| Panel solar | 15 | 1,15 | 0,1 por segundo |
| Turbina | 100 | 1,15 | 1 por segundo |
| Reactor | 1.100 | 1,15 | 8 por segundo |
| Fusión | 12.000 | 1,15 | 47 por segundo |

| Mejora | Coste | Efecto | Aparece |
| --- | --- | --- | --- |
| Guantes | 100 | ×2 energía por clic | Al ganar 50 de energía en total |
| Paneles limpios | 1.000 | ×2 a los paneles solares | Con 10 paneles |
| Turbinas engrasadas | 10.000 | ×2 a las turbinas | Con 10 turbinas |
| Red eficiente | 100.000 | ×1,5 a toda la producción | Al ganar 50.000 de energía en total |

- Prestigio (extra): reiniciar a cambio de chispas, `chispas = suelo((energía total / 1e6)^0,5)`, y cada chispa da un 2 % más de producción.

## 11. Muestrario de mecánicas

Un programa aparte con un menú y una muestra por mecánica. Cada muestra es pequeña a propósito: dura uno o dos minutos, usa primitivas en vez de arte y solo enseña que el módulo funciona fuera de las demos y que se combina con otros. En la defensa es la prueba de que el motor sirve para conceptos distintos.

| Muestra | Módulos que usa | Inspirada en | Semana |
| --- | --- | --- | --- |
| Tirada de premios | Tablas de botín, suerte, riesgo y colecciones | Gamblers Table | 9 |
| Partida corta | Partidas limitadas, hitos y maestría, árbol de mejoras | Nodebuster, To The Core | 10-11 |
| Fábrica | Ayudantes y cadenas de producción | Nightwater | 13 |
| Cavar | Terreno que se destruye con capas y botín, capacidad y viajes | A Game About Digging A Hole | 17 |
| Hojas | Montones de objetos, herramientas de área, zonas con porcentaje y récords | Leaf it Alone | 19 |
| Rasca | Superficie que se descubre, tablas de botín con riesgo y un ayudante que rasca | Scritchy Scratchy | 20 |
| Escritorio | La demo 0 en la ventana de escritorio | Rusty's Retirement | 20 |

## 12. Demo 1 · Piece by Piece

Incremental de ordenar en primera persona: restaurar cuadros en el taller de un museo colocando piezas de puzzle amontonadas. El diseño completo está en el [GDD de Piece by Piece de la AE1](AE1-Piece-by-Piece-GDD); aquí solo va la versión ligera que hago sobre el motor.

### 12.1 Qué entra

| Nivel | Qué |
| --- | --- |
| Mínimo | Taller con el montón y la mesa del tablero, cuadros de tamaño creciente sin zonas, coger, girar, voltear y soltar, encaje y rebote, racha, bandeja (módulo de capacidad), tienda con cuatro mejoras y guardado |
| Extra | Galería (módulo de colecciones), pista, encargos con plazo, tablero por zonas, ayudante del taller (módulo de ayudantes) con progreso offline, cuadros propios, lupa y mesa auxiliar |

### 12.2 Bucle

- En segundos: buscar una pieza en el montón, cogerla, orientarla y encajarla.
- En minutos: terminar el cuadro y comprar mejoras.
- De un cuadro a otro: cada cuadro nuevo es más grande y las mejoras se mantienen.

### 12.3 Controles

WASD y ratón para moverse, clic izquierdo para coger y soltar, Q y E para girar 90°, F para voltear, Tab para sacar la siguiente pieza de la bandeja y F1 para el editor.

### 12.4 Cuadros

| Cuadro | Tablero (casillas) | Piezas aproximadas |
| --- | --- | --- |
| 1 | 8 × 6 | 14 |
| 2 | 10 × 7 | 20 |
| 3 | 12 × 8 | 28 |
| 4 y siguientes | Dos columnas y una fila más cada vez | Unas 8 más cada vez |

Casillas de 6 cm. Piezas de 2 a 5 casillas con pesos de 15, 40, 30 y 15 %, lo que da una media de 3,45 casillas por pieza. En el montón, el 10 % empieza boca abajo.

### 12.5 Economía

- Moneda por pieza: `10 × valor_pieza × (1 + 0,05 × racha)`, con la racha limitada a 20, así que como mucho se dobla.
- Si la pieza no va ahí, rebota y la racha vuelve a 0.
- Al terminar un cuadro: bonus de `5 × piezas del cuadro × valor_pieza`.

| Mejora | Estadística | Inicial | Por nivel | Niveles | Coste base | Tasa | Nivel de alcance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Giro rápido | `duracion_giro` | 0,25 s | ×0,9 | 12 | 40 | 1,10 | Mínimo |
| Correr | `velocidad` | 3,5 m/s | +0,25 m/s | 10 | 50 | 1,15 | Mínimo |
| Valor por pieza | `valor_pieza` | ×1 | +0,25 | 16 | 80 | 1,12 | Mínimo |
| Capacidad de carga | `huecos_bandeja` | 1 | +1 | 9 | 150 | 1,20 | Mínimo |
| Pista | `recarga_pista` | 60 s | −5 s | 8 | 200 | 1,12 | Extra; aparece al ganar 300 monedas en total |
| Ayudante | `piezas_minuto_ayudante` | 0 | +0,5 | 12 | 1.000 | 1,15 | Extra |

### 12.6 HUD

Moneda, racha con su multiplicador, eje de giro activo, huecos de la bandeja y progreso del cuadro.

## 13. Demo 2 · Melt the Deep

Incremental en 3D en primera persona: derretir una piscina congelada con una pistola de agua caliente y aspirar el agua para venderla. El diseño completo está en el [GDD de Melt the Deep de la AE1](AE1-Melt-the-Deep-GDD); aquí solo va la versión ligera, que se monta casi entera con los módulos del motor.

### 13.1 Qué entra

| Nivel | Qué |
| --- | --- |
| Mínimo | Un módulo de hielo de 16 × 6 × 16 m (terreno que se destruye), chorro que funde poco a poco con dureza por profundidad (herramienta de terreno), bolitas con fusión (montones de objetos), aspiradora (herramienta de área), tanque de recogida y venta (capacidad y viajes), tienda con cuatro mejoras, ascensor entre la superficie y el módulo, porcentaje fundido (zona) y guardado |
| Extra | Tanque de agua caliente y temperatura del chorro, peces y catálogo de especies (colecciones), objetos atrapados en el hielo, freno por acumulación de bolitas, mejora del ascensor, manguera y carril, apertura y atascos, segundo módulo, cuevas generadas, shader triplanar del hielo y terreno en la GPU |

### 13.2 Bucle

- En minutos: fundir y aspirar hasta llenar el tanque.
- En viajes: subir, vender, comprar y volver a bajar más rápido.
- En el módulo: fundirlo entero, que en la demo es el final.

### 13.3 Controles

WASD y ratón, clic izquierdo para el chorro, clic derecho para aspirar, E para el ascensor, la venta y la tienda, y F1 para el editor.

### 13.4 Hielo y agua

- Dureza: `dureza(p) = 1,08^p`, con p la profundidad en metros. Vale 1 arriba y unos 1,6 en el fondo del módulo.
- Un punto de hielo sólido (voxel de 0,25 m de lado) son 15,6 L de agua.
- Una bolita de nivel 0 son 2 L. Al fusionarse dos iguales salen bolitas de 4, 8 y 16 L, cada vez más grandes y de un azul más oscuro. La fusión es lo único de las bolitas que es propio de la demo.

### 13.5 Economía

- Precio: 1 de dinero por litro vendido. El tanque se vacía arriba a 25 L/s.
- Completar el módulo da un bonus de 5.000.

| Mejora | Estadística | Inicial | Por nivel | Niveles | Coste base | Tasa | Nivel de alcance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Potencia de presión | `potencia` | 5 L/s fundidos con dureza 1 | ×1,25 | 15 | 100 | 1,15 | Mínimo |
| Boquilla | `radio_chorro` | 0,5 m | +0,1 m | 10 | 80 | 1,12 | Mínimo |
| Capacidad | `capacidad_tanque` | 100 L | +50 L | 20 | 120 | 1,12 | Mínimo |
| Succión | `fuerza_succion` | ×1 | +0,15 | 10 | 90 | 1,12 | Mínimo |
| Ascensor | `velocidad_ascensor` | 1 m/s | +0,25 m/s | 8 | 150 | 1,12 | Extra; aparece al vender 2.000 L en total |
| Tanque de agua caliente | `capacidad_caliente` | 200 L | +50 L | 15 | 150 | 1,12 | Extra |

### 13.6 HUD

Nivel del tanque de recogida, dinero y porcentaje fundido del módulo.

## 14. Objetivos de balance

El simulador comprueba estos objetivos con un jugador modelo (sección 19 del [TDD](TDD)). Si uno sale en rojo, toco costes, tasas y pesos, no el código.

| Objetivo | Demo 0 | Piece by Piece | Melt the Deep |
| --- | --- | --- | --- |
| Primera compra | Antes de 30 s | Antes de 2 min | Antes de 2 min |
| Hueco máximo entre compras en los 10 primeros minutos | 1 min | 2 min | 3 min |
| Duración de la demo jugada sin prisa | 15 min | 20 min | 20 min |

### Jugador modelo

- Piece by Piece: `tiempo_por_pieza = 4 × (3,5 / velocidad) / huecos_bandeja + 3 × (duracion_giro / 0,25) + 2` segundos, con una racha media de 5. Con los valores iniciales sale una pieza cada 9 s y la primera mejora llega hacia los 30 s.
- Melt the Deep: `tiempo_por_viaje = capacidad × 1,3 / potencia + capacidad / (4 × fuerza_succion) + 12 / velocidad_ascensor + capacidad / 25` segundos, donde 1,3 es la dureza media del módulo. Con los valores iniciales un viaje dura unos 67 s y da 100 de dinero, así que la primera mejora llega tras el primer viaje.
- Demo 0: tres clics por segundo.
- Las constantes del jugador modelo las compruebo con las pruebas con jugadores y las corrijo si no se parecen.

## 15. Alcance del proyecto por niveles

| Nivel | Qué entra |
| --- | --- |
| Mínimo | Base del motor (bucle, render, física, escena, recursos y entrada), capa incremental sin offline ni prestigio, guardado, los módulos de nivel mínimo de la sección 6, editor de economía con la vista del árbol, demo 0, muestrario con al menos cinco muestras, y Piece by Piece y Melt the Deep en su nivel mínimo |
| Objetivo | Cadenas de producción, eventos y amenaza, récords y logros, ventana de escritorio, simulador de balance, progreso offline, recarga en caliente, sonido, menús, arte sencillo y los diez primeros minutos de cada demo pulidos |
| Extra | Prestigio por capas, todo lo extra de las demos (galería, pista, encargos, zonas, ayudante, catálogo de especies, tanque de agua caliente...), cuevas generadas, terreno en la GPU, editor de escenas con gizmos, versión web y grabar y repetir lo que hace el jugador |

## 16. Fuera de alcance

Multijugador y cooperativo en línea, automatizar escribiendo código (un lenguaje propio como el de The Farmer Was Replaced), consolas y móvil, scripting con Lua, editor visual de nodos, editor de escenas completo (solo se mueven, giran y escalan entidades), sombras dinámicas y animación esquelética.

## 17. Riesgos de diseño

| Riesgo | Cómo lo controlo |
| --- | --- |
| Que los módulos sean genéricos de nombre pero solo encajen en mis demos | Cada módulo tiene una muestra en el muestrario que no usa nada de las demos, y la guía final monta un concepto nuevo combinándolos |
| Demasiados módulos y ninguno terminado | Cada módulo tiene sus pruebas antes de empezar el siguiente, las muestras son pequeñas y sin arte, y los de nivel objetivo se recortan primero |
| Que el simulador no se parezca a jugar | Comparo el tiempo de la primera mejora del simulador con el de las pruebas con jugadores y ajusto el jugador modelo |
| Que las demos ligeras pierdan lo que las hacía buenas | Mantengo el pilar de cada una: el fundido gradual y la fusión de bolitas en Melt the Deep, y voltear y encajar en Piece by Piece |
| Que el editor solo lo sepa usar yo | En las pruebas con jugadores, un compañero crea una mejora nueva en el editor sin ayuda y apunto dónde se atasca |
