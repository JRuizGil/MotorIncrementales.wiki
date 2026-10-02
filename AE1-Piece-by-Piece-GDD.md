*Documentación de la propuesta entregada en la AE1, pasada de Notion a GitHub tal como estaba el 2 de octubre de 2026. Redacción: Claude (IA), a partir de mis ideas y decisiones; ver [Uso de IA](Uso-de-IA). Volver a [Propuestas de la AE1](Propuestas-AE1).*

## 1. Concepto

**Piece by Piece** es un incremental de ordenar en primera persona ambientado en el taller de restauración de un museo. Los cuadros llegan rotos en pedazos: un montón de piezas de puzzle en el suelo. Como en los juegos de ordenar una biblioteca, la gracia está en coger algo desordenado, ponerlo en su sitio y ver cómo el trabajo avanza cada vez más rápido gracias a las mejoras.

El puzzle **se corta distinto en cada sesión**, así que nunca se memoriza, y el jugador puede **traer sus propios cuadros**, es decir, usar sus propias imágenes.

## 2. Ambientación

- **El taller.** Soy restaurador en el taller de un museo. Cada cuadro que llega está hecho pedazos y amontonado en el suelo del taller.
- **Los cuadros.** El museo trae los suyos, y yo puedo traer los míos: cualquier imagen del ordenador se convierte en un cuadro para restaurar.
- **La galería.** Cada cuadro restaurado se cuelga en la galería del museo, que se va llenando a medida que juego.
- **Los encargos.** De vez en cuando el museo pide restaurar algo con prisa, a cambio de una recompensa mayor.

## 3. Pilares de diseño

1. **La física crea el problema y el snap lo resuelve.** Las piezas están amontonadas, apiladas y algunas boca abajo por la simulación; en el tablero encajan con precisión.
2. **Voltear importa.** Las piezas asimétricas no son iguales a su espejo, y la cara buena es la que lleva la imagen.
3. **Cada partida es distinta.** Cortes nuevos en cada sesión e imágenes elegidas por el jugador.

## 4. Bucle de juego

```mermaid
flowchart LR
    A["Ir al montón"] --> B["Coger piezas"]
    B --> C["Girar 90° y voltear"]
    C --> D["Encajar en el tablero"]
    D --> E["Moneda + racha"]
    E --> F["Comprar mejoras"]
    F --> G{"¿Zona completa?"}
    G -- No --> A
    G -- Sí --> H{"¿Cuadro completo?"}
    H -- No --> I["Se abre la siguiente zona"]
    I --> A
    H -- Sí --> J["Colgar en la galería y empezar otro cuadro"]
    J --> A
```

- **Bucle corto (segundos):** coger, orientar y encajar una pieza.
- **Bucle medio (minutos):** completar una zona del tablero y comprar mejoras.
- **Bucle largo (cuadros):** terminar un cuadro, colgarlo en la galería y empezar otro con más piezas y más zonas.

## 5. Mecánicas

### 5.1 Coger, orientar y soltar

- La pieza se sostiene **delante de la cámara**, como en Portal, para que se lea bien su orientación.
- **Se gira de 90 en 90 grados** con teclas, y se voltea con otra. Los ejes son **relativos a la cámara**, no al mundo, para que el jugador no se pierda al moverse.
- El HUD muestra el **eje activo**; no son botones que se pulsen.
- **Oriento, suelto y la física resuelve.** Mientras la sostengo la pieza no tiene física; al soltarla vuelve a tenerla. Si la dejo caer lejos del tablero, cae al montón.
- Si al girarla la pieza fuera a meterse en una pared, el giro se rechaza con un aviso.
- **Capacidad de carga.** Al principio llevo una pieza. Con mejoras puedo llevar varias, hasta unas diez, en una bandeja, y saco una cada vez para orientarla y encajarla.

### 5.2 El montón

Las piezas empiezan en un montón desordenado en el suelo del taller, simuladas, apiladas y algunas boca abajo. Ese desorden es el que obliga a buscar, girar y voltear.

### 5.3 Las piezas

- Son **poliominós de 2 a 5 casillas**, generados por el juego a partir de la rejilla del tablero.
- **Quiralidad.** Una pieza en L y su espejo no son la misma, así que voltear es obligatorio en muchas piezas.
- **Cara pintada.** La cara de arriba lleva su trozo de imagen y la de abajo es gris, para que se vea de un vistazo si está del revés.

### 5.4 Cortes distintos en cada sesión

El tablero se reparte en piezas nuevas cada vez que empiezo un cuadro. Las zonas del principio usan piezas pequeñas y simétricas; las de después, piezas más grandes y con más espejos.

### 5.5 Cuadros propios

Antes de empezar un cuadro puedo elegir una imagen de mi ordenador. El juego la adapta a la forma del tablero y la usa como cuadro. También hay cuadros del museo para quien no quiera usar los suyos.

### 5.6 El tablero por zonas

El tablero no se ve entero desde el principio. Al completar una zona se abre la siguiente, con piezas más difíciles. Sin esto la curva iría al revés: el trabajo total es fijo y cada mejora acortaría lo que queda, con lo que el final sería lo más aburrido.

### 5.7 Fallos y racha

- Si intento encajar una pieza donde no va, **rebota un poco con física y la racha vuelve a cero**.
- Cada pieza colocada seguida sin fallar **aumenta la racha** y la moneda que da la siguiente.

### 5.8 Encargos del museo

De vez en cuando llega un **encargo opcional**: restaurar una zona o un cuadro antes de un plazo, a cambio de más recompensa. Se puede aceptar o ignorar; el juego sigue siendo tranquilo.

### 5.9 La galería

Cada cuadro terminado se cuelga en la galería. El siguiente cuadro tiene más piezas y más zonas, y **las mejoras se mantienen**, así que se nota el progreso de un cuadro a otro.

## 6. Progresión y economía

**Moneda.** Cada pieza colocada da moneda, con un **extra por racha** si coloco varias seguidas sin fallar. Completar una zona da un bonus, y los encargos dan más.

**Curva.** Las primeras mejoras llegan muy seguidas y después se espacian. Los costes siguen el modelo habitual de los incrementales, `coste = base × tasa^nivel`, con tasas entre 1,07 y 1,15 (Pecorella, 2016).

| Mejora | Qué cambia |
| --- | --- |
| Correr | Menos tiempo entre el montón y el tablero |
| Capacidad de carga | De una pieza a unas diez, llevadas en una bandeja |
| Giro rápido | Orientar y voltear más deprisa |
| Valor por pieza | Más moneda por cada pieza colocada |
| Pista | Señala la región del tablero donde va la pieza, con tiempo de recarga, para que no juegue solo |
| Lupa | Al mirar el montón se ve qué piezas están boca abajo y un adelanto de su trozo de imagen |
| Mesa auxiliar | Huecos para dejar piezas apartadas y ordenadas, sin volver a buscarlas en el montón |
| Ayudante del taller | Un aprendiz que coloca piezas solo, despacio: el taller avanza aunque no esté encima |

## 7. Interfaz y controles

- **Cámara en primera persona.**
- **Controles (PC):** WASD y ratón para moverse, clic para coger y soltar, Q y E para girar, F para voltear, Tab para sacar la siguiente pieza de la bandeja y H para la pista.
- **HUD mínimo:** moneda, racha, eje de giro activo, piezas en la bandeja y progreso de la zona.
- **Pantalla de cuadro nuevo** para elegir una imagen propia o uno de los cuadros del museo.

## 8. Arte y sonido

- Taller cálido con luz de mesa sobre el tablero y el montón en penumbra, para que el tablero sea el foco.
- La galería es una sala más fría y limpia, donde los cuadros terminados destacan.
- Sonidos claros: el clic de una pieza que encaja, el golpe seco de un fallo y una subida de tono con la racha.

## 9. Alcance

**Vertical slice (defensa de junio):** el taller con el montón y un tablero de tres zonas, el generador funcionando con cualquier imagen, la galería con los cuadros terminados y cinco mejoras (correr, capacidad de carga, valor por pieza, pista y ayudante). La lupa, la mesa auxiliar, el giro rápido y los encargos entran si hay tiempo.

**Fuera de alcance:** multijugador y un editor de puzzles.

## 10. Riesgos de diseño

| Riesgo | Cómo lo controlo |
| --- | --- |
| Que la pista resuelva el puzzle sola | Que señale una región y no la casilla exacta, y que tenga recarga |
| Que el ayudante haga el trabajo del jugador | Que sea lento y que su ritmo quede siempre muy por debajo del del jugador |
| Que el montón deje demasiadas piezas boca abajo y frustre | Medir cuántas caen del revés antes de tocar la economía |
| Que una imagen del jugador sea mala para un puzzle (muy uniforme) | Cuadros del museo por defecto y aviso si la imagen tiene poco detalle |
