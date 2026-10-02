*Documentación de la propuesta entregada en la AE1, pasada de Notion a GitHub tal como estaba el 2 de octubre de 2026. Redacción: Claude (IA), a partir de mis ideas y decisiones; ver [Uso de IA](Uso-de-IA). Volver a [Propuestas de la AE1](Propuestas-AE1).*

> Las cifras de este documento (tamaños de chunk, topes, presupuestos de milisegundos) son **valores iniciales de planificación**. Se ajustan con las medidas del prototipo de octubre y cada cambio queda anotado en la sección 20.

## 1. Objetivo técnico

Construir un volumen de hielo que se **funde de forma gradual en tiempo real, con cuevas y colisiones**, y cientos de **bolitas de agua con física**, a **60 FPS en el PC de clase**, dejando cada optimización medida con el Profiler. Todo lo demás (pistola, tanques, tienda, catálogo) se construye sobre esos dos sistemas.

## 2. Plataforma y requisitos

| | |
| --- | --- |
| Plataforma | PC con Windows 10/11 de 64 bits |
| API gráfica | DirectX 11 o 12. Hacen falta compute shaders (Shader Model 5.0), que usa el sistema de hielo |
| Resolución de referencia | 1920 × 1080 |
| Rendimiento objetivo | 60 FPS estables (16,6 ms por frame) con los dos módulos del vertical slice abiertos |
| Equipo de referencia | El PC de clase (GPU y CPU por confirmar la primera semana). Se prueba ahí antes de cada hito |
| Entrada | Ratón y teclado |

### Presupuesto por frame (16,6 ms)

| Sistema | Presupuesto | Cómo se mide |
| --- | --- | --- |
| Render (URP) | 6,0 ms | Profiler (GPU) y Frame Debugger |
| Física (bolitas, objetos, jugador) | 4,0 ms | Profiler: Physics.Simulate |
| Hielo: fundido y remallado | 3,0 ms | ProfilerMarker propio en MeltSystem y ChunkMesher |
| Gameplay, UI y audio | 1,5 ms | Profiler: scripts |
| Margen | 2,1 ms | Picos, recolector de basura |

## 3. Herramientas y paquetes

| Herramienta o paquete | Uso |
| --- | --- |
| Unity 6 LTS (versión exacta a confirmar en clase) | Motor |
| Universal Render Pipeline + Shader Graph | Render y shaders del hielo y del agua |
| Input System | Controles con acciones remapeables |
| Splines | Carril del tanque con ruedas |
| TextMeshPro + UGUI | HUD y tienda |
| Unity Test Framework | Pruebas automáticas |
| FMOD Studio + integración de Unity | Sonido con parámetros (temperatura, succión) |
| Autodesk 3ds Max | Modelos: pistola, tanque, ascensor, tienda y objetos, exportados en FBX |
| Visual Studio | IDE y depurador |
| Git + Git LFS en GitHub | Control de versiones |
| Hoja de cálculo | Balance de la economía y simulación de tiempos |
| Notion | Esta Wiki y el tablero de tareas |

## 4. Metodología

- **Iteraciones de dos semanas**, con 4 horas semanales en clase y una hora diaria en casa. Cada iteración termina con una build que se prueba en el PC de clase.
- **Lo arriesgado primero.** El hielo y las bolitas se prototipan en escenas aisladas antes de la pistola, la tienda o la economía.
- **Tablero Kanban** en Notion con columnas *Pendiente, En curso, En revisión, Hecho*; cada tarjeta enlaza con su apartado de esta Wiki.
- **Definición de hecho:** funciona en la build, no se sale del presupuesto de la sección 2, tiene su prueba si es lógica pura, y está documentado aquí.
- **Medir antes de optimizar.** Captura del Profiler antes y después de cada cambio de rendimiento, guardada en la sección 20.

## 5. Estructura del proyecto

```text
Assets/
  _Project/
    Scripts/
      Core/        eventos, servicios, arranque
      Ice/         IceVolume, IceChunk, MeltSystem, ChunkMesher
      Water/       WaterBall, WaterBallPool, AccumulationGrid
      Gun/         WaterGun, estados, Jet, Vacuum, Tanks, Hose
      World/       Elevator, ModuleTracker, Shop, Interactables
      Economy/     UpgradeDefinition, PlayerStats, WaterMarket
      Loot/        LootItem, LootDefinition, SpeciesCatalog
      UI/          HUD, ShopUI
      Save/        SaveSystem, SaveData
    Shaders/       compute shaders y Shader Graphs
    ScriptableObjects/  mejoras, módulos, objetos, especies
    Prefabs/  Materials/  Art/  Audio/
    Scenes/
  ThirdParty/
    Terraforming/  código original de Sebastian Lague con su LICENSE
Tests/
  EditMode/  PlayMode/
```

- **Un Assembly Definition por carpeta de Scripts**, para que cambiar un sistema no recompile todo el proyecto.
- **Espacios de nombres** `MeltTheDeep.Ice`, `MeltTheDeep.Water`, etc.
- El código de Terraforming **se queda en su carpeta de terceros**. Lo que cambio se hace en mis propias clases o en copias marcadas en `Ice/`, para que se vea qué es mío.

### Escenas

| Escena | Para qué |
| --- | --- |
| `Boot` | Carga la partida guardada y los datos, y abre `Game` |
| `Game` | La superficie (tienda, venta, ascensor) y la piscina con sus módulos |
| `Sandbox_Ice` | Un bloque de hielo y el chorro, para medir el fundido y el remallado |
| `Sandbox_Water` | Generador de bolitas y aspiradora, para medir la física |

## 6. Arquitectura

**Principios:**

- **Componentes pequeños** con una sola responsabilidad, en vez de un gestor gigante.
- **Datos en ScriptableObjects:** mejoras, módulos, objetos y especies se definen como assets, no en código.
- **Comunicación por eventos:** canales de eventos en ScriptableObjects (`GameEvent`, `FloatEvent`) para que la UI, el sonido y el guardado escuchen sin depender de los sistemas.
- **Las estadísticas no se leen de las mejoras:** `PlayerStats` las calcula a partir de los niveles comprados y el resto de sistemas solo leen `PlayerStats`.

```mermaid
flowchart TB
    Input["Input System"] --> Gun["WaterGun (FSM)"]
    Gun --> Jet["JetMode"]
    Gun --> Vac["VacuumMode"]
    Jet --> Melt["MeltSystem"]
    Melt --> Hard["HardnessProfile"]
    Melt --> Ice["IceVolume (densidad en GPU)"]
    Ice --> Mesher["ChunkMesher (marching cubes)"]
    Ice --> Pool["WaterBallPool"]
    Pool --> Ball["WaterBall"]
    Ball --> Grid["AccumulationGrid"]
    Grid --> Melt
    Vac --> Ball
    Vac --> Loot["LootItem"]
    Vac --> Tanks["Tanks"]
    Loot --> Catalog["SpeciesCatalog"]
    Ice --> Mod["ModuleTracker"]
    Mod --> Elev["Elevator"]
    Tanks --> Market["WaterMarket"]
    Market --> Shop["UpgradeShop"]
    Shop --> Stats["PlayerStats"]
    Stats --> Gun
```

### Componentes

| Componente | Tipo | Responsabilidad |
| --- | --- | --- |
| `IceVolume` | MonoBehaviour | Es dueño de la densidad de un módulo (textura 3D en la GPU) y de sus chunks. Recibe peticiones de fundido y marca chunks sucios |
| `IceChunk` | MonoBehaviour | MeshFilter, MeshRenderer y MeshCollider de un trozo del volumen. Sabe si está vacío, sólido o con superficie |
| `ChunkMesher` | Clase | Lanza el compute shader de marching cubes para un chunk y construye la malla con la lectura asíncrona |
| `MeltSystem` | MonoBehaviour | Convierte los impactos del chorro en llamadas al compute shader de fundido, aplicando potencia, temperatura, dureza y freno por agua acumulada |
| `HardnessProfile` | ScriptableObject | AnimationCurve de profundidad a dureza, ajustable en el editor |
| `WaterBall` | MonoBehaviour | Rigidbody + SphereCollider. Nivel de fusión (0 a 3), volumen y lógica de fusión al chocar |
| `WaterBallPool` | MonoBehaviour | `ObjectPool<WaterBall>` con tope de activas; convierte litros fundidos en bolitas |
| `AccumulationGrid` | Clase | Litros de agua por celda de 1 m; da el multiplicador de freno del derretido |
| `WaterGun` | MonoBehaviour | Máquina de estados: Inactivo, Chorro, Aspirar. Lee la entrada y delega en el modo activo |
| `JetMode` | Clase | Rayo desde la boquilla, temperatura según amplitud, consumo de agua caliente y empuje de bolitas |
| `VacuumMode` | Clase | Atracción en cono, comprobación de apertura, atasco en la boca y parada con el tanque lleno |
| `HotWaterTank` / `CollectionTank` | MonoBehaviour | Litros disponibles o recogidos, y espacio ocupado por objetos. Emiten eventos de vacío y lleno |
| `HoseCart` | MonoBehaviour | Tanque con ruedas que sigue al jugador por el carril (Spline) y limita la distancia a la longitud de la manguera |
| `LootItem` / `LootDefinition` | MonoBehaviour / ScriptableObject | Objeto colocado en el hielo: tipo, tamaño (apertura), volumen (espacio en el tanque) y si es pieza de mejora o pez |
| `SpeciesDefinition` / `SpeciesCatalog` | ScriptableObject / MonoBehaviour | Especies y registro de las recuperadas; dispara el final al completarse |
| `ModuleDefinition` / `ModuleTracker` | ScriptableObject / MonoBehaviour | Rango de profundidad de cada módulo y su porcentaje fundido, con eventos al 90 % y al 100 % |
| `Elevator` | MonoBehaviour | Plataforma cinemática por niveles; comprueba que el hueco esté libre de hielo antes de bajar |
| `UpgradeDefinition` / `UpgradeShop` / `PlayerStats` | ScriptableObject / MonoBehaviour / clase | Mejoras como datos, tienda física y estadísticas calculadas |
| `WaterMarket` | MonoBehaviour | Vacía el tanque en la superficie y lo convierte en moneda |
| `SaveSystem` | Clase | Guarda y carga la partida (sección 15) |

## 7. Sistema de hielo

### 7.1 Representación

- **Campo de densidad por módulo:** un valor de 0 (vacío) a 1 (hielo sólido) en cada punto de una rejilla 3D. La superficie del hielo es donde la densidad vale 0,5.
- **Base de Terraforming (Sebastian Lague, licencia MIT):** marching cubes en compute shaders y edición del terreno también por compute shader (su proyecto incluye `MarchingCubes.compute` y `EditTexture.compute`). Lo porto a la versión de Unity de clase y lo adapto.
- **La densidad vive en la GPU**, en una `RenderTexture` 3D de un canal (`R16_SFloat`) por módulo, para no copiar el volumen entero a la CPU en cada edición.
- **Valores iniciales:** voxel de 0,25 m, chunks de 16 × 16 × 16 voxels (4 m de lado), módulo de unos 16 × 6 × 16 m, es decir 4 × 2 × 4 = 32 chunks por módulo.
- **Memoria:** 64 × 24 × 64 puntos × 2 bytes ≈ 0,2 MB de densidad por módulo, más las mallas.

### 7.2 Fundido, paso a paso

1. `JetMode` lanza un rayo desde la boquilla contra la capa `Ice` en cada FixedUpdate y obtiene el punto de impacto y la normal.
2. `MeltSystem` calcula la intensidad del frame: `intensidad = potencia × temperatura × Δt / (dureza(profundidad) × freno(agua))`.
3. Despacha el kernel `Melt` sobre la caja que rodea el impacto: resta densidad con caída suave (`smoothstep`) según la distancia al centro y el radio de la amplitud del chorro.
4. El mismo kernel suma en un `ComputeBuffer` cuánta densidad ha quitado (con `InterlockedAdd` sobre enteros escalados), para saber cuánta agua generar.
5. Marca como sucios los chunks que toca la caja.

### 7.3 Remallado

- Como máximo **2 chunks por frame** (valor inicial), por orden de cercanía a la cámara, para repartir el coste.
- `ChunkMesher` lanza `MarchingCubes.compute`, que escribe triángulos en un `AppendBuffer`, y los lee con `AsyncGPUReadback` para no bloquear el hilo principal.
- Con los datos se rellena la malla con `Mesh.SetVertices` y `Mesh.SetIndices`, reutilizando la misma instancia de `Mesh` del chunk.
- **Chunks vacíos o completamente sólidos no generan malla**, porque no tienen superficie.
- **Chunks ocultos de más abajo no se generan hasta que son visibles**, y los alejados se generan con prioridad baja.

### 7.4 Colisiones

- Cada chunk con superficie tiene su `MeshCollider`. Cuando cambia la malla, el collider se hornea en un Job con `Physics.BakeMesh` y se asigna al terminar; mientras tanto sigue el collider anterior.
- Las bolitas usan colisión discreta y los objetos grandes, continua, para que no atraviesen paredes finas.

### 7.5 Dureza por profundidad

- `HardnessProfile.Evaluate(profundidad)` lee una `AnimationCurve`, así que la dificultad se ajusta en el editor sin tocar código.
- Cada `ModuleDefinition` tiene su tramo de profundidad, y el primer módulo empieza con dureza 1.

### 7.6 Porcentaje de cada módulo

- Un kernel de reducción cuenta los puntos sólidos del módulo **una vez por segundo** y `ModuleTracker` calcula el porcentaje fundido.
- Al 90 % se sube el parámetro `_RemainingHighlight` del material del hielo, para que lo que queda se vea mejor. Al 100 %: paredes relucientes, recompensa y apertura del nivel de abajo.

### 7.7 Objetos atrapados

- Los `LootItem` empiezan cinemáticos y sin colisión con el jugador. Un kernel `SampleDensity` mide la densidad en la posición de cada objeto cercano (lectura asíncrona, cada 0,25 s).
- Cuando la densidad alrededor baja de 0,5, el objeto se libera y pasa a tener física para poder aspirarlo.

### 7.8 Aspecto del hielo

- Las mallas de marching cubes no tienen UV, así que el shader (Shader Graph) usa **proyección triplanar** para las texturas.
- Translúcido con fresnel, color según profundidad y un tono más oscuro y húmedo donde se ha fundido hace poco.

## 8. Bolitas de agua

- **Volumen abstracto:** cada bolita de nivel 0 son 2 litros (valor inicial). Cada nivel de fusión duplica el volumen: 2, 4, 8 y 16 litros. El radio crece con la raíz cúbica del volumen.
- **Generación:** `WaterBallPool` convierte los litros fundidos del paso 7.2 en bolitas y las suelta junto al punto de impacto.
- **Pool:** `ObjectPool<WaterBall>` con 600 instancias y un **tope de 400 activas** (valores iniciales). Si se alcanza el tope, en vez de crear bolitas nuevas se suma el volumen a la bolita más cercana del mismo nivel.
- **Fusión:** en `OnCollisionEnter`, si las dos bolitas tienen el mismo nivel y no son del nivel máximo, sobrevive la de menor `GetInstanceID()` (así no se fusionan dos veces), sube de nivel y la otra vuelve al pool.
- **Colores sin romper el batching:** un material por nivel (cuatro azules, de claro a oscuro) en vez de `MaterialPropertyBlock`, porque las propiedades por objeto sacan a los objetos del SRP Batcher.
- **Cuerpos dormidos:** se ajusta `sleepThreshold` para que las bolitas quietas duerman pronto.
- **Matriz de colisiones:** `Water` choca con `Water`, `Ice` y `Loot`; con el jugador solo por disparador, para que no lo empujen.
- **Acumulación:** cada bolita dormida suma su volumen a su celda en `AccumulationGrid` (celdas de 1 m). El freno es `1 / (1 + k × litros_en_la_celda)`, con `k` ajustable.
- **Empuje del chorro:** `JetMode` aplica fuerza a las bolitas dentro del cono del chorro con `Physics.OverlapCapsuleNonAlloc`, y eso gasta agua caliente igual que fundir.

## 9. La pistola

### 9.1 Estados y controles

| Acción (Input System) | Tecla | Efecto |
| --- | --- | --- |
| `Jet` | Clic izquierdo | Estado Chorro mientras se mantiene |
| `Vacuum` | Clic derecho | Estado Aspirar mientras se mantiene |
| `Amplitude` | Rueda del ratón | Abre o cierra el chorro |
| `Interact` | E | Ascensor, tienda y venta |

### 9.2 Chorro

- **Temperatura:** `T = Tmax × (1 - p × amplitud) + estabilizador`, donde `p` es cuánto se enfría al abrir y el estabilizador es la mejora que lo compensa.
- **Consumo:** litros por segundo proporcionales a la potencia. Con el tanque vacío, el chorro se corta.
- Las partículas del chorro son solo visuales; la lógica usa el rayo, no las colisiones de partículas.

### 9.3 Aspiradora

- Busca candidatos con `Physics.OverlapSphereNonAlloc` y filtra los que están dentro del cono (ángulo y alcance de las mejoras).
- Aplica una fuerza hacia la boca proporcional a la potencia y al inverso de la distancia.
- En la boca: bolita → suma litros al tanque y vuelve al pool; pez → se registra en el catálogo; objeto → si su tamaño supera la apertura, se queda sujeto en la boca (sigue a un punto de la pistola) y se muestra el aviso de "no cabe"; si cabe y hay espacio, entra al tanque.
- **Con el tanque lleno, no aplica fuerza** y el indicador parpadea.

### 9.4 Manguera y carril

- El tanque va en un carro que recorre un `Spline` (paquete Splines) por el borde del módulo y se coloca en el punto del carril más cercano al jugador.
- Si la distancia entre el jugador y el carro supera la longitud de la manguera, el movimiento del jugador se limita a ese radio.
- La manguera se dibuja con un `LineRenderer` con una curva de catenaria aproximada.

## 10. Mundo

- **Módulos por profundidad:** cada `ModuleDefinition` guarda su rango de profundidad, su tramo de la curva de dureza, sus objetos y sus especies.
- **Ascensor:** plataforma cinemática que se mueve con `Rigidbody.MovePosition` entre las paradas de cada módulo. Antes de bajar, `SampleDensity` comprueba unos puntos del hueco; si hay hielo, se avisa de que hay que librarle el camino.
- **Interactuables:** interfaz `IInteractable` para el ascensor, la tienda y el punto de venta, detectados con un rayo desde la cámara.

## 11. Economía y progresión

- `UpgradeDefinition`: id, nombre, estadística que cambia, coste base, tasa de crecimiento, nivel máximo, piezas necesarias (tipo y cantidad) y valor por nivel.
- **Coste:** `coste(n) = redondear(base × tasa^n)`, con tasas entre 1,07 y 1,15.
- `PlayerStats`: se recalcula al comprar y emite un evento; nadie lee las mejoras directamente.
- `WaterMarket`: precio fijo por litro; el tiempo de vaciado depende de la mejora de vaciado.
- **Hoja de balance:** simula minuto a minuto los litros fundidos, las ventas y las compras para comprobar que la **primera mejora llega antes de dos minutos** y que ningún tanque es siempre el que se agota antes.

## 12. Objetos y catálogo

- **Colocados a mano en el editor**, porque son fijos en todas las partidas. Una herramienta de editor sencilla los reparte por módulo y comprueba que estén dentro del hielo.
- **Peces:** `LootItem` con una `SpeciesDefinition`. Al aspirarlos no ocupan tanque: se registran en el catálogo.
- **Objetos del asteroide:** rocas, metales, fósiles, petróleo y gas, con tamaño y volumen. Se guardan como piezas para las mejoras.

## 13. Interfaz

- **HUD con UGUI y TextMeshPro:** dos barras de tanque, indicador de temperatura (naranja a rojo), porcentaje del módulo y contador de especies.
- **Tienda física:** una pantalla en el mundo (Canvas en World Space) junto al ascensor.
- La UI solo escucha eventos; no consulta los sistemas en cada frame.

## 14. Sonido

- **FMOD Studio:** eventos para el chorro (parámetro de temperatura), la aspiradora (parámetro de succión), el hielo crujiendo, la fusión de bolitas, el pez registrado y el módulo completado.
- Los eventos de sonido se disparan desde los canales de eventos, sin referencias directas desde el gameplay.

## 15. Guardado

- **Cuándo:** al subir a la superficie. Guardar solo arriba simplifica mucho: no hay bolitas activas que guardar.
- **Qué:** densidad de los chunks modificados (leída de la GPU y comprimida con GZip), mejoras compradas, moneda, piezas, especies del catálogo, objetos recogidos y módulos completados.
- **Formato:** JSON para los datos de partida y un binario comprimido para la densidad, en `Application.persistentDataPath`, con un número de versión para poder migrar partidas.

## 16. Rendimiento

- **Marcadores propios** con `ProfilerMarker` en `MeltSystem.Apply`, `ChunkMesher.Build`, `WaterBallPool.Spawn` y `VacuumMode.Tick`.
- **Escenario de prueba fijo** en `Sandbox_Ice` y `Sandbox_Water`: el mismo recorrido de chorro y el mismo número de bolitas, para comparar antes y después con los mismos datos.
- **Cero asignaciones por frame** en los bucles calientes: consultas físicas `NonAlloc`, buffers reutilizados y nada de LINQ en `Update`.
- Registro de milisegundos por sistema en un CSV durante las pruebas, para las gráficas de la memoria.

## 17. Pruebas

- **EditMode (Unity Test Framework):** fórmula de costes, curva de dureza, freno por agua, recálculo de `PlayerStats` y guardado y carga de datos.
- **PlayMode:** fusión de bolitas (dos iguales dan una de nivel superior y nunca se fusionan dos veces), aspiradora con el tanque lleno y objeto demasiado grande para la apertura.
- **Pruebas manuales** con una lista de comprobación antes de cada hito, en el PC de clase.

## 18. Control de versiones

- **Ramas:** `main` (siempre jugable), `dev` y `feature/<sistema>`. Etiqueta en cada hito (`ae2`, `ae3`, `ae4`).
- **Primer commit con Terraforming original y su licencia MIT** en `ThirdParty/`, para que quede claro qué es código de partida y qué es mío.
- **Git LFS** para `*.fbx`, `*.png`, `*.psd`, `*.wav` y `*.bank`.
- **Asset Serialization en Force Text** y UnityYAMLMerge configurado para escenas y prefabs.
- `.gitignore` de Unity: `Library/`, `Temp/`, `Obj/`, `Build/`, `Builds/`, `Logs/`, `UserSettings/`.
- Pull al empezar cada sesión y push al terminarla.

## 19. Riesgos técnicos

| Riesgo | Señal de alarma | Plan |
| --- | --- | --- |
| El remallado supera su presupuesto | Más de 3 ms en `ChunkMesher` | Menos chunks por frame, chunks más pequeños o voxel más grande |
| El horneado de colliders provoca tirones | Picos en `Physics.BakeMesh` | Hornear en Job y retrasar la asignación un frame |
| Demasiadas bolitas activas | Física por encima de 4 ms | Bajar el tope, subir los litros por bolita y dormir antes |
| Terraforming no funciona en la versión de clase | Errores de compilación de shaders al portarlo | Portarlo la primera semana; si falla, reescribir los kernels sobre la misma idea |
| El PC de clase no soporta bien los compute shaders | Rendimiento muy distinto al de casa | Probar allí la primera build y ajustar la resolución del voxel |
| Objetos que atraviesan el hielo al liberarse | Objetos que caen fuera del módulo | Colisión continua y liberar solo con el collider del chunk ya actualizado |

## 20. Planificación

| Periodo | Entregables | Hito |
| --- | --- | --- |
| Octubre (iteraciones 1-2) | Terraforming portado; `Sandbox_Ice` con fundido gradual y dureza; `Sandbox_Water` con pool y fusión; primeras medidas | Presentación de propuestas (2 oct) |
| Noviembre (3-4) | Pistola con los dos modos, tanques, manguera y ciclo de subir y bajar en `Game` | AE2 · estado del proyecto (13 nov) |
| Diciembre – enero (5-7) | Venta del agua, tienda, mejoras, objetos, catálogo de especies y módulos con ascensor | AE3 · examen de autoría (15 ene) |
| Febrero – marzo (8-11) | Balance con la hoja de cálculo, HUD y guardado | |
| Abril – mayo (12-15) | Arte, sonido con FMOD, pulido y optimización final con capturas | |
| Junio | Vertical slice: los dos primeros módulos | AE4 · defensa (4 jun) |

### Registro de medidas

*(Se rellena con cada captura del Profiler: fecha, cambio, milisegundos antes y después.)*

### Cambios respecto a este documento

El primer prototipo (escena `Prototype_Core`, 2 de octubre de 2026) se aparta del plan en estos puntos. Lo apunto para decidir en noviembre qué se queda y qué vuelve a lo previsto.

| Qué decía el TDD | Qué hace el prototipo | Por qué |
| --- | --- | --- |
| Densidad del hielo y marching cubes en la GPU con compute shaders (7.1 y 7.3) | Todo en la CPU: la densidad es un array y la malla se genera en C# | Para la primera demo era más rápido de montar y de depurar. Pasarlo a la GPU queda pendiente de medir si la CPU aguanta |
| Escenas `Sandbox_Ice` y `Sandbox_Water` por separado y un Assembly Definition por carpeta (5) | Una sola escena con todo y sin Assembly Definitions | Quería ver el ciclo completo de fundir, fusionar y aspirar en un mismo sitio |
| `WaterGun` como máquina de estados que delega en `JetMode` y `VacuumMode` (6 y 9) | `Jet` y `Vacuum` son dos componentes independientes | Con solo dos modos no hacía falta todavía. La máquina de estados entra con la pistola completa en noviembre |
| Fusión solo en `OnCollisionEnter` (8) | También en `OnCollisionStay` | Si dos bolitas ya se tocaban cuando una sube de nivel, el contacto no vuelve a disparar `Enter` y no se fusionaban |
| Colisión discreta en las bolitas (7.4) | Colisión continua | Para que las bolitas no atraviesen las paredes finas de la malla del hielo. Hay que medir lo que cuesta en física |
| Con 400 bolitas activas, el volumen nuevo se suma a la bolita más cercana del mismo nivel (8) | Al llegar al tope, el agua sobrante se pierde | Es más sencillo para el prototipo. Hay que corregirlo antes de que el agua cuente para la economía |
| 2 litros por bolita de nivel 0 (8) | Una bolita por cada 10 litros de hielo fundido, ajustable en el Inspector | Es un valor provisional para la demo. El definitivo sale de la hoja de balance |

## 21. Referencias técnicas

- Sebastian Lague, *Terraforming* (MIT): [github.com/SebLague/Terraforming](https://github.com/SebLague/Terraforming)
- Sebastian Lague, *Coding Adventure: Terraforming*: [youtu.be/vTMEdHcKgM4](https://youtu.be/vTMEdHcKgM4)
- Paul Bourke, *Polygonising a scalar field*: [paulbourke.net/geometry/polygonise](https://paulbourke.net/geometry/polygonise/)
- Anthony Pecorella, *The Math of Idle Games* (Kongregate, 2016): [blog.kongregate.com](https://blog.kongregate.com/the-math-of-idle-games-part-i/)
- Unity Manual y Scripting API: `ObjectPool`, `AsyncGPUReadback`, `Physics.BakeMesh`, `ProfilerMarker`, SRP Batcher y paquete Splines: [docs.unity3d.com](https://docs.unity3d.com/Manual/index.html)
