*Documentación de la propuesta entregada en la AE1, pasada de Notion a GitHub tal como estaba el 2 de octubre de 2026. Redacción: Claude (IA), a partir de mis ideas y decisiones; ver [Uso de IA](Uso-de-IA). Volver a [Propuestas de la AE1](Propuestas-AE1).*

## 1. Concepto

**Melt the Deep** es un incremental en 3D en primera persona donde el objetivo es derretir por completo una piscina congelada. El jugador baja al hielo con una pistola de agua, funde lo que tiene delante, aspira el agua que queda y sube a venderla y a mejorar el equipo. La progresión se nota en el cuerpo: lo que al principio cuesta un viaje entero, más adelante se deshace en segundos, pero el hielo de abajo es cada vez más duro.

Lo que busco es la mezcla de dos satisfacciones: la de limpiar algo pieza a pieza, como en PowerWash Simulator, y la de ver cómo los números suben y cada mejora cambia cómo juegas, como en cualquier incremental.

## 2. Historia y ambientación

- **El suceso.** La colisión de un asteroide ha alejado a la Tierra de su órbita. Es un futuro posterior al impacto y el planeta es ahora un mundo frío.
- **La piscina.** Está basada en la piscina más profunda del mundo, Deep Dive Dubai (60,02 m, récord Guinness desde 2021). Está dividida en módulos por profundidad.
- **El protagonista.** Un explorador que descubre que la piscina se usó como refugio de especies de agua dulce antes de congelarse.
- **El ADN.** Los peces que se encuentran congelados en el hielo son esas especies. Cada pez que aspiro queda registrado en el **catálogo de especies**, que es la barra de progreso de la historia.
- **Lo que trajo el asteroide.** El impacto levantó rocas, metales, fósiles y bolsas de petróleo y gas del subsuelo, que quedaron atrapados en el hielo. Por eso hay más y mejores cuanto más hondo.
- **El final.** Al fundir el último módulo, subo con el ADN de todas las especies a la superficie y una escena corta muestra la repoblación.

## 3. Pilares de diseño

1. **Derretir tiene que sentirse bien.** El hielo se funde poco a poco, no desaparece de golpe, y cada módulo terminado se celebra.
2. **Cada bajada es más rápida que la anterior.** Las mejoras se notan en el siguiente viaje, no en una cifra escondida.
3. **El ritmo lo marcan los dos tanques.** Uno se vacía y el otro se llena, y el jugador decide cuándo subir.

## 4. Bucle de juego

```mermaid
flowchart LR
    A["Bajar en el ascensor central"] --> B["Derretir hielo con el chorro"]
    B --> C["Aspirar bolitas, peces y objetos"]
    C --> D{"¿Algún tanque al límite?"}
    D -- No --> B
    D -- Sí --> E["Subir a la superficie"]
    E --> F["Vender el agua y recargar agua caliente"]
    F --> G["Tienda: mejoras"]
    G --> A
```

- **Bucle corto (minutos):** fundir, aspirar, repetir hasta que un tanque llega al límite.
- **Bucle medio (viajes):** subir, vender el agua, comprar mejoras y bajar más rápido.
- **Bucle largo (módulos):** completar un nivel de la piscina, que el ascensor baje uno más, encontrar mejores objetos y completar el catálogo de especies.

## 5. Mecánicas

### 5.1 La pistola de agua

Una sola pistola con dos modos. Los modos de disparo se compran en la tienda.

| Modo | Qué hace | Tanque |
| --- | --- | --- |
| Chorro | Expulsa agua caliente a presión y derrite el hielo hacia donde apunto | Gasta el tanque de agua caliente |
| Aspiradora | Recoge las bolitas de agua, los peces y los objetos. Está basada en la pistola de Slime Rancher | Llena el tanque de la aspiradora |

- **Chorro y temperatura.** La temperatura depende de la amplitud del chorro. Un chorro fino sale hirviendo; si lo abro, la temperatura baja. Hay una mejora para compensarlo.
- **Manguera.** La pistola va unida al tanque por una manguera, y el tanque se mueve sobre ruedas por un carril. Al principio la manguera solo llega a la mitad del diámetro del módulo (el radio) y con mejoras llega al diámetro entero.
- **Chorro contra bolitas.** El chorro empuja las bolitas y sirve para apartarlas, aunque si hay pendiente vuelven a rodar hacia abajo. Apartarlas **gasta agua caliente**, mientras que aspirarlas no gasta y además da agua para vender, así que aspirar siempre compensa.

### 5.2 El hielo

- Toda la piscina es hielo en 3D y **se pueden abrir cuevas**.
- El chorro funde el hielo **poco a poco** en la dirección en la que apunto: es el efecto de cavar de A Game About Digging A Hole, pero fundiendo en vez de excavar de golpe.
- **Cuanto más profundo, más duro está el hielo** y más tarda en derretirse. Esa dureza sigue una fórmula de incremental (ver el apartado 6).

### 5.3 Las bolitas de agua

- **El agua no se simula.** El hielo derretido se convierte en bolitas azules con física.
- **Fusión por color, como en Suika Game.** Cuando dos bolitas iguales se tocan se juntan en una de un **azul más oscuro** y algo más grande. Solo se juntan las del mismo tono. Así nunca hay demasiadas a la vez. El rojo y el naranja quedan reservados para la temperatura del chorro.
- **La acumulación frena.** Si dejo muchas bolitas sin recoger en una zona, el hielo que tienen debajo se derrite más despacio. Eso obliga a alternar chorro y aspiradora.

### 5.4 Los dos tanques y el ciclo

El tanque de agua caliente y el de la aspiradora son distintos: uno se vacía y el otro se llena. Cada vez que uno llega al límite hay que subir, vender el agua recogida, recargar el agua caliente y volver a bajar.

- **Con el tanque de la aspiradora lleno, la aspiradora deja de aspirar** y su indicador parpadea.

### 5.5 El ascensor central

Se sube y se baja por un ascensor central que también se mejora para ir más rápido. Para poder bajar al siguiente nivel, primero hay que librarle el camino fundiendo el hielo que lo bloquea.

### 5.6 Peces y objetos en el hielo

- **Peces.** Son las especies del refugio. Al aspirarlos se registran en el catálogo de especies; no se venden.
- **Objetos del asteroide.** Rocas, metales, fósiles, petróleo y gas. Sirven como **piezas para las mejoras** de la pistola, el ascensor y el resto del equipo.
- Están **siempre en el mismo sitio** en todas las partidas, y **cuanto más abajo, mejores** son.
- **Ocupan espacio en el tanque.** Si un objeto es grande, hay que mejorar la aspiradora para transportarlo, y a veces hace falta un viaje solo para un objeto.
- **Apertura.** Según su tamaño, un objeto solo entra si la aspiradora tiene la apertura suficiente. Si no entra, **se queda atascado en la boca**, como un slime en Slime Rancher. Ese atasco solo significa "no cabe por la apertura", porque con el tanque lleno la aspiradora directamente no aspira.

### 5.7 Módulos

- Cada módulo es **un nivel de profundidad** de la piscina. Completarlo abre el de abajo y el ascensor baja un nivel más.
- Cuando a un módulo le falta un 10 % por derretir, **sube la opacidad** de lo que queda para que se vea mejor.
- Al completarlo sale una **animación de paredes relucientes** y se da una recompensa extra.

## 6. Progresión y economía

**Recursos.**

- **Agua:** el agua que vacío en la superficie se vende. Es la moneda principal, así que aspirar siempre da algo.
- **Piezas:** los objetos del asteroide, que piden las mejoras más avanzadas.
- **Catálogo de especies:** los peces, que no se gastan; marcan el avance de la historia.

**Curva.** Las primeras mejoras llegan muy seguidas, en uno o dos minutos, para enganchar, y después se van espaciando. La sensación de ir cada vez más rápido viene de las mejoras, mientras la dureza del hielo sube con la profundidad para que el juego no se vacíe al final.

**Fórmulas de partida.** Los costes siguen el modelo habitual de los incrementales, `coste = base × tasa^nivel`, con tasas entre 1,07 y 1,15 (Pecorella, 2016). La dureza del hielo es una curva por profundidad que se ajusta desde el editor.

### Mejoras

| Parte | Mejora | Qué cambia |
| --- | --- | --- |
| Chorro | Boquilla / amplitud | El radio del chorro |
| Chorro | Temperatura máxima | Lo caliente que puede salir el agua (°C) |
| Chorro | Potencia de presión | Lo rápido que funde el hielo al que apunto |
| Chorro | Capacidad del tanque | Cuánta agua caliente llevo |
| Chorro | Calentador | Lo rápido que se calienta el agua del tanque |
| Chorro | Estabilizador de temperatura | Que el agua no se enfríe al abrir el chorro |
| Chorro | Manguera | Alcance: del radio del módulo al diámetro entero |
| Aspiradora | Capacidad | Cuántas bolitas y objetos caben |
| Aspiradora | Velocidad de aspirado | Lo rápido que entran las bolitas (m³/s) |
| Aspiradora | Alcance y radio | Hasta dónde llega y qué área cubre |
| Aspiradora | Apertura | Qué tamaño de objeto puede entrar |
| Aspiradora | Vaciado | Lo rápido que se vacía y se vende el tanque arriba |
| Aspiradora | Reciclado | Parte del agua recogida se reaprovecha para el chorro |
| Ascensor | Velocidad | Lo que tarda cada subida y bajada |

## 7. Interfaz y controles

- **Cámara en primera persona.**
- **HUD mínimo:** el nivel de los dos tanques, la temperatura del chorro, el porcentaje del módulo actual y las especies del catálogo.
- **Controles (PC):** WASD para moverse, ratón para apuntar, clic izquierdo para el chorro, clic derecho para aspirar, rueda del ratón para la amplitud y E para interactuar con el ascensor y la tienda.
- **La tienda es un sitio físico** en la zona superior de la piscina, no un menú.

## 8. Arte y sonido

- Hielo translúcido que se vuelve más oscuro y húmedo a medida que se funde, con vapor donde da el chorro.
- Bolitas azules que se oscurecen al fusionarse. Naranja y rojo solo para el calor.
- Sonidos claros para cada acción: el chorro, el hielo crujiendo, las bolitas al juntarse, un pez registrado en el catálogo y una señal de módulo completado.

## 9. Alcance

**Vertical slice (defensa de junio):** los **dos primeros módulos** de la piscina, con el ciclo entero (bajar, fundir, aspirar, subir, vender y comprar), el ascensor bajando un nivel, el hielo más duro abajo y cuatro o cinco mejoras. No apunto a una hora de juego, sino a que los diez primeros minutos estén muy bien.

**Fuera de alcance:** multijugador, el resto de módulos y la escena final completa.

## 10. Riesgos de diseño

| Riesgo | Cómo lo controlo |
| --- | --- |
| Que un tanque se agote siempre antes que el otro y sus mejoras no se noten | Balancear las capacidades en una hoja de cálculo para que cada tanque sea el límite en momentos distintos |
| Que el jugador aparte las bolitas a chorro en vez de aspirarlas | Apartar gasta agua caliente y aspirar da agua para vender |
| Que el final se vacíe porque las mejoras lo hacen todo trivial | Dureza creciente con la profundidad |
| Que los primeros minutos no enganchen | Primera mejora en uno o dos minutos |
