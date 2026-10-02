*Documentación de la propuesta entregada en la AE1, pasada de Notion a GitHub tal como estaba el 2 de octubre de 2026. Redacción: Claude (IA), a partir de mis ideas y decisiones; ver [Uso de IA](Uso-de-IA). Volver a [Propuestas de la AE1](Propuestas-AE1).*

> Las cifras de este documento (tamaños, topes, presupuestos de milisegundos) son **valores iniciales de planificación**. Se ajustan con las medidas del primer prototipo y cada cambio queda anotado en el registro de medidas de la sección 21.

## 1. Objetivo técnico

Dos sistemas sostienen el proyecto: un **generador de piezas** que corta cualquier imagen en poliominós distintos en cada sesión, de forma reproducible con una semilla, y un **montón de unas 200 piezas con física** que va a 60 FPS en el PC de clase. Encima van la interacción de coger, girar y encajar, la economía incremental y la galería.

## 2. Plataforma y requisitos

| | |
| --- | --- |
| Plataforma | PC con Windows 10/11 de 64 bits |
| Resolución de referencia | 1920 × 1080 |
| Rendimiento objetivo | 60 FPS estables (16,6 ms por frame) con 200 piezas en el montón |
| Equipo de referencia | El PC de clase (por confirmar la primera semana). Se prueba ahí antes de cada hito |
| Entrada | Ratón y teclado |

### Presupuesto por frame (16,6 ms)

| Sistema | Presupuesto | Cómo se mide |
| --- | --- | --- |
| Render (URP) | 6,0 ms | Profiler (GPU) y Frame Debugger |
| Física del montón | 4,5 ms | Profiler: Physics.Simulate |
| Interacción, snap y gameplay | 2,0 ms | ProfilerMarker propio en GrabController y SnapValidator |
| UI y audio | 1,0 ms | Profiler: scripts |
| Margen | 3,1 ms | Picos, recolector de basura |

El generador y la construcción de mallas no cuentan en este presupuesto porque se ejecutan **al empezar un cuadro o una zona**, detrás de una transición, con un objetivo de menos de 1 segundo para 300 piezas.

## 3. Herramientas y paquetes

| Herramienta o paquete | Uso |
| --- | --- |
| Unity 6 LTS (versión exacta a confirmar en clase) | Motor |
| Universal Render Pipeline + Shader Graph | Render, shader de las piezas y resaltado de la lupa |
| Input System | Controles con acciones remapeables |
| TextMeshPro + UGUI | HUD, tienda y pantalla de cuadro nuevo |
| UnityStandaloneFileBrowser (código abierto, licencia a revisar antes de usarlo) | Selector de archivos para cargar imágenes propias |
| Unity Test Framework | Pruebas automáticas del generador y la economía |
| FMOD Studio + integración de Unity | Sonido con parámetros (racha) |
| Autodesk 3ds Max | Taller, mesa, tablero, bandeja y marcos de la galería, exportados en FBX |
| Visual Studio | IDE y depurador |
| Git + Git LFS en GitHub | Control de versiones |
| Hoja de cálculo | Balance de la economía y de la racha |
| Notion | Esta Wiki y el tablero de tareas |

## 4. Metodología

- **Iteraciones de dos semanas**, con 4 horas semanales en clase y una hora diaria en casa. Cada iteración termina con una build que se prueba en el PC de clase.
- **Primer hito:** sala vacía y un cubo que se coge, se gira y se suelta sin que nada explote. Nada de diseñar niveles hasta que eso esté sólido.
- **Todo en C#.** El tiempo va a diseño y optimización, no a pelearse con la herramienta.
- **Tablero Kanban** en Notion con columnas *Pendiente, En curso, En revisión, Hecho*; cada tarjeta enlaza con su apartado de esta Wiki.
- **Definición de hecho:** funciona en la build, no se sale del presupuesto de la sección 2, tiene su prueba si es lógica pura y está documentado aquí.

## 5. Estructura del proyecto

```text
Assets/
  _Project/
    Scripts/
      Core/        eventos, servicios, arranque
      Generation/  PuzzleSession, PolyominoShape, PieceGenerator
      Pieces/      Piece, PieceMeshBuilder, PiecePile
      Interaction/ GrabController, CarryTray, AuxTable
      Board/       BoardZone, SnapValidator, ZoneRevealer
      Economy/     UpgradeDefinition, PlayerStats, StreakTracker, Wallet
      Workshop/    Assistant, CommissionSystem, Gallery, LensHighlighter
      Images/      ImageImporter, MuseumCatalog
      UI/          HUD, ShopUI, NewPaintingUI
      Save/        SaveSystem, SaveData
    Shaders/  ScriptableObjects/  Prefabs/  Materials/  Art/  Audio/
    Scenes/
  ThirdParty/
    StandaloneFileBrowser/
Tests/
  EditMode/  PlayMode/
```

- **Un Assembly Definition por carpeta de Scripts**, para que cambiar un sistema no recompile todo el proyecto. `Generation` no depende de nada de Unity salvo `Vector2Int`, así que se prueba sin escena.
- **Espacios de nombres** `PieceByPiece.Generation`, `PieceByPiece.Pieces`, etc.

### Escenas

| Escena | Para qué |
| --- | --- |
| `Boot` | Carga la partida y los datos, y abre `Workshop` |
| `Workshop` | El taller (montón, tablero, mesa auxiliar, tienda) y la galería contigua |
| `Sandbox_Grab` | Un cubo y paredes, para afinar coger, girar y soltar |
| `Sandbox_Generator` | Genera cortes con semillas distintas y los muestra en 2D, para depurar el algoritmo |

## 6. Arquitectura

**Principios:**

- **Lógica pura separada de Unity:** el generador trabaja con celdas y semillas, sin GameObjects; así se prueba rápido y es reproducible.
- **Datos en ScriptableObjects:** mejoras, zonas, cuadros del museo y encargos.
- **Comunicación por eventos** (`GameEvent`, `IntEvent`) para que la UI, el sonido y el guardado escuchen sin depender de los sistemas.
- **Cada pieza tiene un estado** (`InPile`, `InTray`, `Held`, `OnAuxTable`, `Placed`) y solo un sistema puede cambiarlo cada vez.

```mermaid
flowchart TB
    Img["ImageImporter / MuseumCatalog"] --> Session["PuzzleSession (semilla + imagen)"]
    Session --> Gen["PieceGenerator"]
    Gen --> Shape["PolyominoShape"]
    Shape --> Mesh["PieceMeshBuilder"]
    Mesh --> Pile["PiecePile"]
    Pile --> Grab["GrabController"]
    Grab --> Tray["CarryTray"]
    Grab --> Aux["AuxTable"]
    Grab --> Snap["SnapValidator"]
    Snap --> Zone["BoardZone"]
    Snap --> Streak["StreakTracker"]
    Streak --> Wallet["Wallet"]
    Zone --> Rev["ZoneRevealer"]
    Rev --> Gen
    Zone --> Gallery["Gallery"]
    Wallet --> Shop["UpgradeShop"]
    Shop --> Stats["PlayerStats"]
    Stats --> Grab
    Stats --> Assist["Assistant"]
    Assist --> Snap
    Comm["CommissionSystem"] --> Wallet
```

### Componentes

| Componente | Tipo | Responsabilidad |
| --- | --- | --- |
| `PuzzleSession` | Clase | Semilla, imagen, tamaño del tablero y lista de zonas del cuadro en curso |
| `PolyominoShape` | Struct | Celdas de una pieza, su forma canónica y si es quiral |
| `PieceGenerator` | Clase | Reparte la rejilla de una zona en poliominós de 2 a 5 casillas (sección 7) |
| `PieceMeshBuilder` | Clase | Extruye cada forma en una malla con grosor y UV de su trozo de imagen |
| `Piece` | MonoBehaviour | Rigidbody, colliders por casilla, estado, celda y giro objetivo, y cara hacia arriba |
| `PiecePile` | MonoBehaviour | Crea las piezas sobre la zona del montón y las asienta antes de mostrarlas |
| `GrabController` | MonoBehaviour | Coger, sostener, girar, voltear y soltar, con ejes relativos a la cámara |
| `CarryTray` | MonoBehaviour | Bandeja con hueco para N piezas (capacidad de carga); saca la siguiente a la mano |
| `AuxTable` | MonoBehaviour | Huecos fijos de la mesa auxiliar donde dejar piezas ordenadas |
| `SnapValidator` | MonoBehaviour | Comprueba posición, giro, cara y forma; encaja o hace rebotar |
| `BoardZone` / `ZoneRevealer` | MonoBehaviour | Estado de cada zona y apertura de la siguiente al completarla |
| `StreakTracker` / `Wallet` | Clase | Racha de aciertos seguidos y moneda |
| `UpgradeDefinition` / `UpgradeShop` / `PlayerStats` | ScriptableObject / MonoBehaviour / clase | Mejoras como datos, tienda y estadísticas calculadas |
| `Assistant` | MonoBehaviour | El aprendiz: coloca una pieza cada cierto tiempo según su mejora |
| `CommissionSystem` | MonoBehaviour | Ofrece encargos opcionales con plazo y recompensa |
| `LensHighlighter` | MonoBehaviour | La lupa: resalta las piezas boca abajo y muestra un adelanto de su imagen |
| `Gallery` | MonoBehaviour | Cuelga en marcos los cuadros terminados al cargar la escena |
| `ImageImporter` / `MuseumCatalog` | Clase / ScriptableObject | Carga y adapta imágenes propias; lista de cuadros incluidos |
| `SaveSystem` | Clase | Guarda y carga la partida (sección 16) |

## 7. Generador de piezas

### 7.1 Datos

- El tablero de cada cuadro es una **rejilla de W × H casillas**, dividida en zonas (por ejemplo tres zonas en el vertical slice). Cada casilla corresponde a un trozo rectangular de la imagen.
- Un cuadro de 300 piezas con una media de 3,5 casillas por pieza son unas 1.050 casillas, por ejemplo una rejilla de 42 × 25.

### 7.2 Algoritmo

1. **Semilla:** `System.Random` con una semilla nueva por sesión (se guarda con la partida).
2. **Orden:** se barajan las casillas libres de la zona.
3. **Crecimiento:** desde la primera casilla libre se elige un tamaño objetivo de 2 a 5 según la distribución de la zona y se hace crecer la región por casillas vecinas libres elegidas al azar (búsqueda en anchura aleatoria).
4. **Huérfanas:** si una región no llega a 2 casillas porque no hay vecinas libres, se une a una pieza vecina que tenga menos de 5; si todas tienen 5, se parte una vecina en dos.
5. **Validación:** toda pieza es conexa (se comprueba con una búsqueda en anchura), tiene de 2 a 5 casillas y todas las casillas de la zona pertenecen a una sola pieza.
6. **Coste:** lineal en el número de casillas, O(W × H).

### 7.3 Quiralidad

- Para cada pieza se calculan sus **4 giros** y los **4 giros de su espejo**, normalizados a la esquina (0, 0) y ordenados.
- La **forma canónica** es el menor de esos 8 conjuntos. La pieza es **quiral** si ninguno de sus 4 giros coincide con alguno de los giros de su espejo.
- Eso sirve para saber qué piezas obligan a voltear y para contar cuántas hay de cada tipo.

### 7.4 Dificultad por zona

| Parámetro | Zona 1 | Zona 2 | Zona 3 |
| --- | --- | --- | --- |
| Tamaños más frecuentes | 2 y 3 | 3 y 4 | 4 y 5 |
| Piezas quirales (objetivo) | 20 % | 40 % | 60 % |
| Piezas que empiezan boca abajo | 10 % | 25 % | 40 % |

Si el corte generado se aleja más de un 10 % del objetivo de quirales, se regenera con la semilla siguiente, hasta un máximo de 5 intentos.

### 7.5 Reproducibilidad

Con la misma semilla y el mismo tablero sale **siempre el mismo corte**. Por eso para guardar la partida basta con la semilla y la lista de piezas colocadas, y hay pruebas automáticas que lo comprueban (sección 18).

## 8. Mallas de las piezas

- **Extrusión:** por cada casilla, un quad arriba y otro abajo; las paredes laterales solo en los bordes de la pieza, así no hay caras interiores. Grosor inicial: 2 cm para piezas de 6 cm de lado.
- **Dos submallas:** la cara de arriba con el material de la imagen y la de abajo y los laterales con un material gris.
- **UV:** la cara de arriba de cada casilla recibe las coordenadas de su trozo de imagen (columna / W, fila / H).
- **Colliders:** un `BoxCollider` por casilla, todos bajo el mismo Rigidbody. Es más barato y estable que un `MeshCollider` convexo.
- **Masa** proporcional al número de casillas.
- Todas las piezas comparten material y textura, así que el **SRP Batcher** las agrupa aunque cada una tenga su propia malla. No se usa `MaterialPropertyBlock`, porque las propiedades por objeto sacan a los objetos del SRP Batcher.

## 9. Imágenes

- **Selector de archivos:** Unity no trae uno en tiempo de ejecución para escritorio, así que se usa UnityStandaloneFileBrowser con filtros PNG y JPG.
- **Carga:** `File.ReadAllBytes` y `ImageConversion.LoadImage` en una `Texture2D`.
- **Adaptación:** recorte centrado a la proporción del tablero y reducción a un máximo de 2048 px de lado con `Graphics.Blit` sobre una `RenderTexture`, con mipmaps.
- **Aviso de poco detalle:** se reduce la imagen a 64 × 64 y se mide la varianza de la luminancia; por debajo de un umbral, se avisa de que el puzzle será muy difícil de leer.
- **Copia local:** la imagen adaptada se guarda en `Application.persistentDataPath/Paintings/` para la galería y para cargar la partida aunque el archivo original se borre.
- **Cuadros del museo:** `MuseumCatalog` con imágenes incluidas en el juego, de dominio público.

## 10. Interacción

### 10.1 Controles

| Acción (Input System) | Tecla | Efecto |
| --- | --- | --- |
| `Grab` | Clic izquierdo | Coger o soltar la pieza apuntada |
| `RotateLeft` / `RotateRight` | Q / E | Girar 90° sobre el eje vertical de la cámara |
| `Flip` | F | Voltear la pieza |
| `NextFromTray` | Tab | Guardar la pieza en la bandeja y sacar la siguiente |
| `Hint` | H | Usar la pista |

### 10.2 Sostener, girar y soltar

- **Coger:** rayo desde la cámara contra la capa `Pieces`. La pieza pasa a `isKinematic = true` y a estado `Held`.
- **Sostener:** en cada FixedUpdate se mueve hacia un punto delante de la cámara con `Rigidbody.MovePosition` y `MoveRotation`, suavizado, sin emparentarla a la cámara.
- **Girar:** los ejes de la cámara se redondean al eje del mundo más cercano y el giro objetivo cambia 90° de golpe; la pieza interpola hacia él en unas décimas de segundo.
- **Barrido previo:** antes de aplicar un giro, `Rigidbody.SweepTest` comprueba el volumen de la pieza en la nueva orientación. Si choca con una pared, el giro se rechaza con un sonido y un pequeño temblor.
- **Soltar:** `isKinematic = false` y la velocidad se limita a un máximo, para que no salga disparada.

### 10.3 Bandeja y mesa auxiliar

- La **bandeja** (`CarryTray`) guarda hasta N piezas según la mejora de capacidad de carga (de 1 a unas 10). Las piezas guardadas se desactivan y se muestran como iconos en el HUD.
- La **mesa auxiliar** (`AuxTable`) tiene huecos fijos donde dejar piezas ordenadas; allí se quedan cinemáticas y no forman parte del montón.

## 11. Snap y validación

- Cada pieza guarda su **celda de origen**, su **giro objetivo** (0, 90, 180 o 270) y qué cara debe quedar arriba.
- Al sostenerla sobre el tablero se proyecta a la rejilla. Si está a menos de 0,15 m de su sitio, con el giro y la cara correctos, se muestra una silueta de encaje.
- **Piezas con la misma forma:** dos piezas pueden tener la misma forma y distinto trozo de imagen, así que se valida por identidad de pieza, no solo por forma.
- **Acierto:** la pieza se desliza a su sitio, queda cinemática en la capa `Board` y se suma a la racha.
- **Fallo:** impulso hacia arriba y hacia fuera, sonido de fallo y la racha vuelve a cero.

## 12. El montón

- **Creación:** las piezas se colocan con posición y giro aleatorios (según la semilla) encima de la zona del montón. El porcentaje de la zona que debe empezar boca abajo se aplica en ese momento.
- **Asentado previo:** con `Physics.simulationMode = SimulationMode.Script` se ejecutan unos 120 pasos de `Physics.Simulate` durante la transición de carga, y así el montón aparece ya quieto, sin cascadas al empezar.
- **Cuerpos dormidos:** `sleepThreshold` ajustado y un número de iteraciones del solver moderado para las pilas.
- **Métrica de dificultad:** al asentar se cuentan las piezas que han quedado boca abajo y se registran, para ajustar los porcentajes de la tabla 7.4.

## 13. Economía y progresión

- **Moneda por pieza:** `moneda = base × valor_por_pieza × (1 + 0,05 × racha)`, con la racha limitada a 20 (valores iniciales).
- **Bonus por zona y por encargo**, definidos en sus ScriptableObjects.
- `UpgradeDefinition`: id, nombre, estadística que cambia, coste base, tasa de crecimiento, nivel máximo y valor por nivel.
- **Coste:** `coste(n) = redondear(base × tasa^n)`, con tasas entre 1,07 y 1,15.
- `PlayerStats`: se recalcula al comprar y emite un evento; nadie lee las mejoras directamente.

| Mejora | Estadística | Rango inicial |
| --- | --- | --- |
| Correr | Velocidad de movimiento | De 3,5 a 6 m/s |
| Capacidad de carga | Huecos de la bandeja | De 1 a 10 |
| Giro rápido | Duración de la animación de giro | De 0,25 a 0,08 s |
| Valor por pieza | Multiplicador de moneda | De ×1 a ×5 |
| Pista | Recarga | De 60 a 20 s |
| Lupa | Alcance del resaltado | De 1,5 a 4 m |
| Mesa auxiliar | Huecos de la mesa | De 4 a 16 |
| Ayudante del taller | Piezas por minuto | De 1 a 6 |

**Hoja de balance:** simula el tiempo por pieza del jugador y el ritmo del ayudante para comprobar que la **primera mejora llega antes de dos minutos** y que el ayudante nunca supera un tercio del ritmo del jugador.

## 14. Taller

- **Ayudante:** cada `60 / piezas_por_minuto` segundos elige una pieza pendiente de la zona abierta, la anima hasta su sitio y la marca como colocada. No da racha, solo la moneda base.
- **Encargos:** cada 5 a 8 minutos `CommissionSystem` ofrece uno en el tablón del taller (por ejemplo, terminar la zona actual en 4 minutos). Se acepta con E; si se cumple, multiplica la recompensa de esa zona.
- **Lupa:** las piezas dentro del alcance cuya cara de imagen apunta hacia abajo (producto escalar entre su normal y el eje vertical menor que 0) reciben un contorno con un shader, y la apuntada muestra una miniatura de su trozo de imagen en el HUD.
- **Galería:** al completar un cuadro se guarda una entrada (ruta de la imagen, semilla, número de piezas y tiempo) y `Gallery` crea sus marcos al cargar la escena.

## 15. Interfaz y sonido

- **HUD con UGUI y TextMeshPro:** moneda, racha, eje activo, iconos de la bandeja, progreso de la zona y recarga de la pista.
- **Pantalla de cuadro nuevo:** elegir entre los cuadros del museo o cargar uno propio, con la vista previa del recorte.
- **FMOD:** clic al encajar, golpe al fallar, tono que sube con la racha (parámetro `Streak`) y campana al completar una zona.

## 16. Guardado

- **Qué:** semilla y datos del cuadro en curso, ruta de la copia local de la imagen, identificadores de las piezas colocadas, contenido de la bandeja y de la mesa, mejoras, moneda, encargo activo y entradas de la galería.
- **Qué no:** la posición exacta de cada pieza del montón. Al cargar, las piezas pendientes se vuelven a crear y asentar, porque la física no es determinista entre ejecuciones.
- **Formato:** JSON en `Application.persistentDataPath`, con un número de versión para poder migrar partidas.

## 17. Rendimiento

- **Marcadores propios** con `ProfilerMarker` en `PieceGenerator.Generate`, `PieceMeshBuilder.Build`, `PiecePile.Settle`, `GrabController.Tick` y `SnapValidator.Check`.
- **Escenario de prueba fijo:** la misma semilla y el mismo tablero de 300 piezas, para comparar antes y después con los mismos datos.
- **Cero asignaciones por frame** en los bucles calientes: consultas físicas `NonAlloc`, listas reutilizadas y nada de LINQ en `Update`.
- Registro de milisegundos por sistema en un CSV durante las pruebas, para las gráficas de la memoria.

## 18. Pruebas

- **EditMode (Unity Test Framework), generador:** con 1.000 semillas distintas, toda casilla pertenece a una sola pieza, toda pieza es conexa y tiene de 2 a 5 casillas, y la misma semilla produce el mismo corte.
- **EditMode, quiralidad:** la L y la J se detectan como quirales y espejo una de otra; la T, el cuadrado y la barra, como no quirales.
- **EditMode, economía:** fórmula de costes, moneda con racha y límite de la racha.
- **PlayMode:** una pieza con el giro correcto encaja y una con el giro incorrecto rebota y corta la racha; el giro contra una pared se rechaza.
- **Pruebas manuales** con una lista de comprobación antes de cada hito, en el PC de clase.

## 19. Control de versiones

- **Ramas:** `main` (siempre jugable), `dev` y `feature/<sistema>`. Etiqueta en cada hito (`ae2`, `ae3`, `ae4`).
- **Git LFS** para `*.fbx`, `*.png`, `*.jpg`, `*.psd`, `*.wav` y `*.bank`.
- **Asset Serialization en Force Text** y UnityYAMLMerge configurado para escenas y prefabs.
- `.gitignore` de Unity: `Library/`, `Temp/`, `Obj/`, `Build/`, `Builds/`, `Logs/`, `UserSettings/`.
- Pull al empezar cada sesión y push al terminarla, siempre.

## 20. Riesgos técnicos

| Riesgo | Señal de alarma | Plan |
| --- | --- | --- |
| El generador deja casillas imposibles de cubrir | Falla la prueba de las 1.000 semillas | Regla de unión y de partición de piezas vecinas (7.2, paso 4) |
| Piezas que atraviesan paredes al girar | Piezas fuera del taller | SweepTest previo y rechazo del giro |
| El montón baja de 60 FPS | Física por encima de 4,5 ms | Colliders de caja, cuerpos dormidos antes y menos iteraciones del solver |
| Pilas inestables que tiemblan | Piezas que nunca duermen | Más amortiguación, fricción mayor y asentado previo más largo |
| Imágenes enormes del jugador | Tirón al cargar o mucha memoria | Reducción a 2048 px al importar |
| El selector de archivos falla en la build | No se abre fuera del editor | Probarlo en la primera build; plan B: carpeta fija de imágenes en `persistentDataPath` |

## 21. Planificación

| Periodo | Entregables | Hito |
| --- | --- | --- |
| Octubre (iteraciones 1-2) | `Sandbox_Grab` con coger, girar, voltear y soltar sin fallos; primer `PieceGenerator` con sus pruebas | Presentación de propuestas (2 oct) |
| Noviembre (3-4) | Mallas de las piezas, montón con asentado previo y snap con racha | AE2 · estado del proyecto (13 nov) |
| Diciembre – enero (5-7) | Imágenes propias, zonas con dificultad, bandeja y galería | AE3 · examen de autoría (15 ene) |
| Febrero – marzo (8-11) | Economía, tienda, ayudante, pista y guardado; lupa, mesa y encargos si hay tiempo | |
| Abril – mayo (12-15) | Arte del taller, sonido con FMOD, pulido y optimización del montón con capturas | |
| Junio | Vertical slice: taller, tres zonas, galería y cinco mejoras | AE4 · defensa (4 jun) |

### Registro de medidas

*(Se rellena con cada captura del Profiler: fecha, cambio, milisegundos antes y después.)*

## 22. Referencias técnicas

- Solomon W. Golomb, *Polyominoes* (1965): forma canónica, giros y espejos de los poliominós.
- Anthony Pecorella, *The Math of Idle Games* (Kongregate, 2016): [blog.kongregate.com](https://blog.kongregate.com/the-math-of-idle-games-part-i/)
- UnityStandaloneFileBrowser: [github.com/gkngkc/UnityStandaloneFileBrowser](https://github.com/gkngkc/UnityStandaloneFileBrowser)
- Unity Manual y Scripting API: `Rigidbody.SweepTest`, `Physics.Simulate`, `ImageConversion.LoadImage`, `ProfilerMarker` y SRP Batcher: [docs.unity3d.com](https://docs.unity3d.com/Manual/index.html)
