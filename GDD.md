*Redacción: Claude (IA), a partir de mis decisiones y de los documentos de las dos propuestas. Lo reviso y lo corrijo en la semana 1. Detalle en [Uso de IA](Uso-de-IA).*

> Este documento describe qué hace el motor y cómo son sus tres demos. Las cifras (costes, tasas, tiempos) son valores de partida: las ajusto con el simulador de balance y cada cambio queda apuntado en la sección 23 del [TDD](TDD).

## 1. Concepto

El Motor de incrementales es un motor de juego en C++ hecho para un solo género. Un incremental se sostiene sobre las mismas piezas aunque el juego sea muy distinto: recursos que suben, mejoras que cuestan cada vez más, estadísticas que cambian al comprar, números que se salen de lo que cabe en un `double` y una curva de progreso que hay que ajustar a mano durante semanas. El motor trae todo eso resuelto y definido en datos, y añade lo que más tiempo me costó en mis dos propuestas: comprobar el ritmo del juego sin tener que jugarlo entero cada vez.

No compite con Unity ni con Godot. Hace menos cosas, pero lo que necesita un incremental lo hace sin programarlo: la economía se escribe en un JSON o se edita dentro del propio motor, se simula en segundos y se prueba en el juego sin reiniciarlo.

## 2. Para quién es

- Para mí y para equipos pequeños que hacen incrementales, sobre todo los que mezclan la economía con una parte física en 3D, como Melt the Deep o Piece by Piece.
- Dentro de un equipo hay dos usuarios. El programador hace la parte jugable de cada juego (el hielo, las piezas) y usa la API de la capa incremental. El diseñador no programa: define recursos, mejoras y desbloqueos en el editor y ajusta la curva con el simulador.

## 3. Pilares

1. La economía es dato, no código. Ningún coste ni efecto de mejora está escrito en C++; todo sale de `economy.json`.
2. Equilibrar sin salir del motor. El simulador de balance responde en segundos a la pregunta de cuándo llega cada mejora.
3. Incrementales físicos a 60 FPS. Cientos de objetos con física y render por instancias, porque los incrementales en 3D mueven muchos objetos a la vez.

## 4. Referencias

| Referencia | Qué tomo |
| --- | --- |
| Cookie Clicker | El patrón clásico de generadores con coste ×1,15 por compra, que uso en la demo de prueba |
| Antimatter Dimensions | Números que pasan de 1e308 y obligan a tener un tipo propio de número grande |
| A Game About Digging A Hole | El incremental físico en 3D de bajar, recoger, subir y mejorar |
| Slime Rancher y PowerWash Simulator | La aspiradora y la satisfacción de limpiar por partes, en Melt the Deep |
| Anthony Pecorella, *The Math of Idle Games* | Las fórmulas de coste y de producción |
| Unity y Godot | Lo que no hago: un editor de escenas completo y un motor para cualquier género |

## 5. Qué entiende el motor por un incremental

| Concepto | Qué es | En Piece by Piece | En Melt the Deep |
| --- | --- | --- | --- |
| Recurso | Una cantidad que sube y se gasta, y que puede llegar a ser enorme | Moneda | Dinero (el agua vendida) |
| Estadística | Un valor de juego con su base y sus límites, que cambian las mejoras | Velocidad al andar, huecos de la bandeja | Potencia del chorro, capacidad del tanque |
| Mejora | Algo que se compra por niveles, con coste creciente, y que cambia una o varias estadísticas | Correr, capacidad de carga | Potencia de presión, capacidad |
| Generador | Algo que produce un recurso por segundo sin que el jugador haga nada | El ayudante del taller (extra) | No hay en la demo |
| Ingreso activo | Recurso que gana el jugador al hacer algo; lo suma el código de la demo | Cada pieza encajada | Cada litro vendido |
| Desbloqueo | Una condición que hace aparecer una mejora o un generador | La pista aparece al ganar 300 monedas en total | La mejora del ascensor aparece al vender 2.000 L en total |
| Progreso offline | Lo que producen los generadores mientras el juego está cerrado | Lo que coloca el ayudante (extra) | No aplica |
| Prestigio (extra) | Reiniciar a cambio de un recurso que multiplica lo demás | No en la demo | No en la demo |

## 6. Cómo se hace un incremental con el motor

1. Copio la carpeta de la demo de prueba como plantilla y le cambio el nombre.
2. Defino los recursos, las estadísticas y las mejoras en el editor, o directamente en `economy.json`.
3. Programo la parte jugable. Donde el jugador gana algo, llamo a `Economy::Add`, y para saber el efecto de las mejoras solo pregunto `Economy::Stat`.
4. Le digo al simulador cuánto gana un jugador típico según sus estadísticas (sección 12) y simulo media hora de partida.
5. Ajusto costes y tasas hasta que se cumplen los objetivos de balance, y lo pruebo jugando con el editor abierto: cada cambio se recarga en caliente.
6. El guardado, el formato de los números y el progreso offline ya funcionan sin escribir nada más.

## 7. El editor

El editor no es una aplicación aparte: es una capa de ventanas que se abre con F1 encima del juego en marcha, como las herramientas de depuración de muchos juegos. Así no hace falta un modo de jugar y parar, y lo que cambio se ve al momento.

| Ventana | Para qué |
| --- | --- |
| Economía | Lista de recursos, estadísticas, mejoras, generadores y desbloqueos, con un inspector para editar cada campo. Guarda en `economy.json` y avisa de los errores (ids repetidos, referencias que no existen, tasas menores que 1) |
| Partida | Valores actuales: recursos, niveles de las mejoras y estadísticas finales. Permite darse recursos para probar |
| Simulador | Elegir estrategia y duración, simular y ver las gráficas y el informe con cada objetivo en verde o en rojo |
| Escena | Lista de entidades con su posición, rotación y escala, editables |
| Rendimiento | FPS y milisegundos por sistema, con el presupuesto marcado |
| Consola | Mensajes del log, filtrados por nivel |

Con el editor abierto el ratón queda libre y el juego sigue corriendo. F2 pausa la partida, F5 la guarda y F9 la carga.

## 8. Reglas comunes a todos los juegos

### 8.1 Números en pantalla

- Hasta 999.999 se muestran enteros con punto de miles, por ejemplo 12.345.
- Desde el millón, tres cifras significativas y un sufijo de la escala corta, la habitual en los incrementales: 1,23 M, 45,6 B, 789 T, y después Qa, Qi, Sx, Sp, Oc y No. La B son mil millones, no el billón español.
- A partir de 1e33, notación científica: 1,23e45.
- La coma es el separador decimal. En los ajustes se puede elegir notación científica para todo.

### 8.2 Costes y compra

- `coste(n) = base × tasa^n` para el nivel n. Las tasas van de 1,07 a 1,15 en los generadores y hasta 1,25 en mejoras con pocos niveles.
- Se puede comprar de uno en uno, de diez en diez o el máximo que se pueda pagar.

### 8.3 Progreso offline

- Por defecto, tope de 8 horas y 50 % de eficiencia, configurables en cada juego. Al volver, un panel dice cuánto se ha ganado.

### 8.4 Guardado

- Automático cada 30 segundos y al salir. Un archivo por juego; si se estropea, se carga la copia anterior.

## 9. Demo 0 · Clicker de prueba

Sirve para enseñar la capa incremental en la AE2 sin nada de 3D, y después como plantilla para empezar un juego nuevo. Todo son ventanas de ImGui.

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

## 10. Demo 1 · Piece by Piece

Incremental de ordenar en primera persona: restaurar cuadros en el taller de un museo colocando piezas de puzzle amontonadas. El diseño completo está en el [GDD de Piece by Piece de la AE1](AE1-Piece-by-Piece-GDD); aquí solo va la versión que hago sobre el motor.

### 10.1 Qué entra

| Nivel | Qué |
| --- | --- |
| Mínimo | Taller con el montón y la mesa del tablero, cuadros de tamaño creciente sin zonas, coger, girar, voltear y soltar, encaje y rebote, racha, bandeja, tienda con cuatro mejoras y guardado |
| Objetivo | Galería, pista, encargos con plazo y tablero por zonas |
| Extra | Ayudante del taller con progreso offline, cuadros propios, lupa y mesa auxiliar |

### 10.2 Bucle

- En segundos: buscar una pieza en el montón, cogerla, orientarla y encajarla.
- En minutos: terminar el cuadro y comprar mejoras.
- De un cuadro a otro: cada cuadro nuevo es más grande y las mejoras se mantienen.

### 10.3 Controles

WASD y ratón para moverse, clic izquierdo para coger y soltar, Q y E para girar 90°, F para voltear, Tab para sacar la siguiente pieza de la bandeja, H para la pista y F1 para el editor.

### 10.4 Cuadros

| Cuadro | Tablero (casillas) | Piezas aproximadas |
| --- | --- | --- |
| 1 | 8 × 6 | 14 |
| 2 | 10 × 7 | 20 |
| 3 | 12 × 8 | 28 |
| 4 y siguientes | Dos columnas y una fila más cada vez | Unas 8 más cada vez |

Casillas de 6 cm. Piezas de 2 a 5 casillas con pesos de 15, 40, 30 y 15 %, lo que da una media de 3,45 casillas por pieza. En el montón, el 10 % empieza boca abajo.

### 10.5 Economía

- Moneda por pieza: `10 × valor_pieza × (1 + 0,05 × racha)`, con la racha limitada a 20, así que como mucho se dobla.
- Si la pieza no va ahí, rebota y la racha vuelve a 0.
- Al terminar un cuadro: bonus de `5 × piezas del cuadro × valor_pieza`.

| Mejora | Estadística | Inicial | Por nivel | Niveles | Coste base | Tasa | Nivel de alcance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Giro rápido | `duracion_giro` | 0,25 s | ×0,9 | 12 | 40 | 1,10 | Mínimo |
| Correr | `velocidad` | 3,5 m/s | +0,25 m/s | 10 | 50 | 1,15 | Mínimo |
| Valor por pieza | `valor_pieza` | ×1 | +0,25 | 16 | 80 | 1,12 | Mínimo |
| Capacidad de carga | `huecos_bandeja` | 1 | +1 | 9 | 150 | 1,20 | Mínimo |
| Pista | `recarga_pista` | 60 s | −5 s | 8 | 200 | 1,12 | Objetivo; aparece al ganar 300 monedas en total |
| Ayudante | `piezas_minuto_ayudante` | 0 | +0,5 | 12 | 1.000 | 1,15 | Extra |

### 10.6 HUD

Moneda, racha con su multiplicador, eje de giro activo, huecos de la bandeja, progreso del cuadro y recarga de la pista.

## 11. Demo 2 · Melt the Deep

Incremental en 3D en primera persona: derretir una piscina congelada con una pistola de agua caliente y aspirar el agua para venderla. El diseño completo está en el [GDD de Melt the Deep de la AE1](AE1-Melt-the-Deep-GDD); aquí solo va la versión que hago sobre el motor.

### 11.1 Qué entra

| Nivel | Qué |
| --- | --- |
| Mínimo | Un módulo de hielo de 16 × 6 × 16 m bajo la superficie, chorro que funde poco a poco con dureza por profundidad, bolitas con fusión, aspiradora, tanque de recogida, venta del agua, tienda con cuatro mejoras, ascensor entre la superficie y el módulo, y guardado |
| Objetivo | Tanque de agua caliente y temperatura del chorro, peces y catálogo de especies, objetos atrapados en el hielo, freno por acumulación de bolitas y mejora del ascensor |
| Extra | Manguera y carril, apertura y atascos, segundo módulo, cuevas generadas por procedimiento y hielo calculado en la GPU |

### 11.2 Bucle

- En minutos: fundir y aspirar hasta llenar el tanque.
- En viajes: subir, vender, comprar y volver a bajar más rápido.
- En el módulo: fundirlo entero, que en la demo es el final.

### 11.3 Controles

WASD y ratón, clic izquierdo para el chorro, clic derecho para aspirar, rueda para la amplitud (objetivo, junto con la temperatura), E para el ascensor, la venta y la tienda, y F1 para el editor.

### 11.4 Hielo y agua

- Dureza: `dureza(p) = 1,08^p`, con p la profundidad en metros. Vale 1 arriba y unos 1,6 en el fondo del módulo.
- Un punto de hielo sólido (voxel de 0,25 m de lado) son 15,6 L de agua.
- Una bolita de nivel 0 son 2 L. Al fusionarse dos iguales salen bolitas de 4, 8 y 16 L, cada vez más grandes y de un azul más oscuro.

### 11.5 Economía

- Precio: 1 de dinero por litro vendido. El tanque se vacía arriba a 25 L/s.
- Completar el módulo da un bonus de 5.000.

| Mejora | Estadística | Inicial | Por nivel | Niveles | Coste base | Tasa | Nivel de alcance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Potencia de presión | `potencia` | 5 L/s fundidos con dureza 1 | ×1,25 | 15 | 100 | 1,15 | Mínimo |
| Boquilla | `radio_chorro` | 0,5 m | +0,1 m | 10 | 80 | 1,12 | Mínimo |
| Capacidad | `capacidad_tanque` | 100 L | +50 L | 20 | 120 | 1,12 | Mínimo |
| Succión | `fuerza_succion` | ×1 | +0,15 | 10 | 90 | 1,12 | Mínimo |
| Ascensor | `velocidad_ascensor` | 1 m/s | +0,25 m/s | 8 | 150 | 1,12 | Objetivo; aparece al vender 2.000 L en total |
| Tanque de agua caliente | `capacidad_caliente` | 200 L | +50 L | 15 | 150 | 1,12 | Objetivo |

### 11.6 HUD

Nivel del tanque de recogida (y del de agua caliente en el nivel objetivo), dinero, porcentaje fundido del módulo y especies del catálogo.

## 12. Objetivos de balance

El simulador comprueba estos objetivos con un jugador modelo (sección 17 del [TDD](TDD)). Si uno sale en rojo, toco costes y tasas, no el código.

| Objetivo | Demo 0 | Piece by Piece | Melt the Deep |
| --- | --- | --- | --- |
| Primera compra | Antes de 30 s | Antes de 2 min | Antes de 2 min |
| Hueco máximo entre compras en los 10 primeros minutos | 1 min | 2 min | 3 min |
| Duración de la demo jugada sin prisa | 15 min | 20 min | 20 min |

- En Melt the Deep, con el tanque de agua caliente (objetivo), ningún tanque puede ser siempre el primero en llegar al límite.
- En Piece by Piece, con el ayudante (extra), su ritmo nunca pasa de un tercio del del jugador.

### Jugador modelo

- Piece by Piece: `tiempo_por_pieza = 4 × (3,5 / velocidad) / huecos_bandeja + 3 × (duracion_giro / 0,25) + 2` segundos, con una racha media de 5. Con los valores iniciales sale una pieza cada 9 s y la primera mejora llega hacia los 30 s.
- Melt the Deep: `tiempo_por_viaje = capacidad × 1,3 / potencia + capacidad / (4 × fuerza_succion) + 12 / velocidad_ascensor + capacidad / 25` segundos, donde 1,3 es la dureza media del módulo. Con los valores iniciales un viaje dura unos 67 s y da 100 de dinero, así que la primera mejora llega tras el primer viaje.
- Demo 0: tres clics por segundo.
- Las constantes del jugador modelo las compruebo con las pruebas con jugadores de abril y las corrijo si no se parecen.

## 13. Alcance del proyecto por niveles

| Nivel | Qué entra |
| --- | --- |
| Mínimo | Base del motor (bucle, render, física, escena, recursos y entrada), capa incremental sin offline ni prestigio, guardado, editor de economía, demo 0, y Piece by Piece y Melt the Deep en su nivel mínimo |
| Objetivo | Simulador de balance, progreso offline, recarga en caliente, sonido, menús, arte propio y los diez primeros minutos de cada demo pulidos |
| Extra | Prestigio por capas, hielo en la GPU con compute shaders, cuevas generadas por procedimiento en Melt the Deep, editor de escenas con gizmos, versión web con Emscripten, el ayudante del taller y los cuadros propios |

## 14. Fuera de alcance

Multijugador, consolas y móvil, scripting con otro lenguaje como Lua, editor visual de nodos, editor de escenas completo (solo se mueven, giran y escalan entidades), sombras dinámicas y animación esquelética, que ninguna demo necesita.

## 15. Riesgos de diseño

| Riesgo | Cómo lo controlo |
| --- | --- |
| Que el motor solo sirva para estas demos | La demo 0 es un incremental clásico sin física. Si los tres juegos usan la misma capa incremental sin tocarla, es genérica |
| Que el simulador no se parezca a jugar | Comparo el tiempo de la primera mejora del simulador con el de las pruebas con jugadores y ajusto el jugador modelo |
| Que las demos reducidas pierdan lo que las hacía buenas | Mantengo el pilar de cada una: el fundido gradual y la fusión de bolitas en Melt the Deep, y voltear y encajar en Piece by Piece |
| Que el editor solo lo sepa usar yo | En las pruebas de abril, un compañero crea una mejora nueva en el editor sin ayuda y apunto dónde se atasca |
