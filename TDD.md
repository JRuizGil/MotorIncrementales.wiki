*Redacción: Claude (IA), a partir de mis decisiones y de los documentos de las dos propuestas. Lo reviso y lo corrijo en la semana 1. Detalle en [Uso de IA](Uso-de-IA).*

> Este documento dice cómo está hecho el motor: módulos, interfaces, formatos de datos, algoritmos y presupuestos. Las interfaces en C++ son la forma prevista, no el código final: la implementación la escribo yo y cada diferencia queda en la sección 23. Las cifras son valores de partida que se ajustan con las medidas.

## 1. Objetivo técnico

Un motor en C++20 con tres capas (base, capa incremental y editor) sobre el que corren tres programas: la demo de prueba, Piece by Piece y Melt the Deep. Todo a 60 FPS en el PC de clase, con la capa incremental cubierta por pruebas automáticas y cada optimización medida con Tracy.

## 2. Plataforma y requisitos

| | |
| --- | --- |
| Plataforma | PC con Windows 10/11 de 64 bits |
| Compilador | MSVC de Visual Studio 2022, C++20 |
| API gráfica | OpenGL 4.6 core. Hace falta una GPU con drivers de OpenGL 4.6, que tiene cualquier NVIDIA, AMD o Intel de los últimos años |
| Resolución de referencia | 1920 × 1080, con la ventana redimensionable |
| Rendimiento objetivo | 60 FPS estables, 16,6 ms por frame |
| Equipo de referencia | El PC de clase. Se prueba allí la primera semana y antes de cada hito |
| Entrada | Teclado y ratón |

### Presupuesto por frame

| Sistema | Presupuesto | Zona de Tracy |
| --- | --- | --- |
| Render | 6,0 ms | `Render` |
| Física (Jolt) | 4,0 ms | `Physics.Step` |
| Juego de la demo, con el fundido y el remallado del hielo | 3,0 ms | `Game.FixedUpdate` y `Game.Update` |
| Capa incremental | 0,2 ms | `Economy.Tick` |
| Editor, solo con F1 abierto | 1,0 ms | `Editor` |
| Margen | 2,4 ms | |

## 3. Librerías y herramientas

| Librería | Puerto de vcpkg | Uso | Licencia |
| --- | --- | --- | --- |
| SDL3 | `sdl3` | Ventana, contexto de OpenGL, entrada, tiempo, rutas de guardado y diálogo de archivos | zlib |
| glad | `glad` | Cargar las funciones de OpenGL 4.6 core | MIT |
| glm | `glm` | Vectores, matrices y cuaterniones | MIT |
| Jolt Physics | `joltphysics` | Física | MIT |
| EnTT | `entt` | Entidades y componentes | MIT |
| Dear ImGui (rama docking) | `imgui` | Editor, HUD y menús | MIT |
| ImPlot | `implot` | Gráficas del simulador y del rendimiento | MIT |
| cgltf | `cgltf` | Modelos glTF 2.0 | MIT |
| stb | `stb` | Texturas con stb_image | Dominio público o MIT |
| nlohmann/json | `nlohmann-json` | JSON de datos, escenas y guardado | MIT |
| miniaudio | `miniaudio` | Sonido | Dominio público o MIT-0 |
| Tracy | `tracy` | Profiler por zonas | BSD-3 |
| doctest | `doctest` | Pruebas automáticas | MIT |

- Herramientas: Visual Studio 2022, CMake 3.25 o superior, vcpkg en modo manifiesto, Git con Git LFS, el visor de Tracy, RenderDoc para depurar el render, 3ds Max para los modelos y esta Wiki de GitHub.
- Las features de cada puerto (por ejemplo los backends de SDL3 y OpenGL de ImGui) y la línea base de vcpkg se fijan en la semana 1. Después no se cambian sin apuntarlo en la sección 23.

## 4. Estructura del repositorio

```text
MotorIncrementales/
  CMakeLists.txt  CMakePresets.json  vcpkg.json
  .clang-format  .gitignore  .gitattributes
  engine/
    core/        Application, Game, Engine, Time, Log, Assert, Id, EventBus
    platform/    Window (SDL3), Input
    render/      Renderer, Shader, Mesh, Texture, Material, Camera, InstanceBatch, DebugDraw
    physics/     PhysicsWorld, Layers, BodyHandle, ContactQueue
    scene/       Scene, Components, Systems, SceneSerializer, EntityPool
    assets/      AssetManager, GltfLoader, FileWatcher
    audio/       AudioSystem
    ui/          Hud (ImGui con las fuentes del juego)
    inc/         BigNum, Format, EconomyDefs, Economy, Stats, Unlocks, Offline, Prestige, EconomyLoader
    save/        SaveSystem, Migrations
  editor/        EditorLayer, EconomyPanel, LivePanel, SimulatorPanel, ScenePanel, PerfPanel, ConsolePanel
  tools/balance/ Simulator, PlayerModel, Policies, CsvExport
  demos/
    demo0_clicker/   main.cpp, data/
    piece_by_piece/  main.cpp, Generation/, Pieces/, Interaction/, Board/, Workshop/, data/
    melt_the_deep/   main.cpp, Ice/, Water/, Gun/, World/, data/
  assets/        shaders/, fonts/, meshes/, textures/, sounds/, paintings/
  tests/         una prueba por módulo (sección 20)
  docs/
```

### Objetivos de CMake

| Objetivo | Tipo | Contenido | Depende de |
| --- | --- | --- | --- |
| `motor` | Librería estática | `engine/` | Librerías de vcpkg |
| `motor_editor` | Librería estática | `editor/` y `tools/balance/` | `motor`, ImGui e ImPlot |
| `demo0` | Ejecutable | `demos/demo0_clicker` | `motor` y `motor_editor` |
| `piece_by_piece` | Ejecutable | `demos/piece_by_piece` | `motor` y `motor_editor` |
| `melt_the_deep` | Ejecutable | `demos/melt_the_deep` | `motor` y `motor_editor` |
| `tests` | Ejecutable | `tests/` | `motor`, el código puro de las demos y doctest |

Las dependencias van en un solo sentido. `engine/inc` no incluye nada de render, física ni escena, para poder probarla sola. `engine` nunca incluye nada de `demos`, y las demos solo usan la API pública del motor.

## 5. Normas de código y de autoría

- C++20 con MSVC y los avisos `/W4`, `/permissive-` y `/utf-8`. Los avisos son errores en mi código, no en el de terceros.
- Espacios de nombres `motor::core`, `motor::platform`, `motor::render`, `motor::physics`, `motor::scene`, `motor::assets`, `motor::audio`, `motor::inc`, `motor::save` y `motor::editor`, y `pbp` y `mtd` para las demos.
- Nombres como en C#, que es lo que uso en Unity: tipos y funciones en PascalCase, variables en camelCase, miembros privados con `m_` y constantes con `k` delante. Un `.h` y un `.cpp` por clase, con el nombre de la clase.
- Memoria sin `new` ni `delete` a mano: `std::unique_ptr` para lo que se posee, referencias o punteros sin propiedad para lo demás, y manejadores (`MeshHandle`, `BodyHandle`) para los recursos del motor.
- Sin excepciones en el bucle. Lo que puede fallar devuelve `bool` o `std::optional` y escribe el motivo en el log. `MOTOR_ASSERT` para lo que no debería pasar nunca, activo en Debug.
- Ninguna reserva de memoria por frame en los bucles calientes: vectores reservados al empezar y reutilizados. Se comprueba con Tracy.
- Formato con un `.clang-format` basado en el estilo de Microsoft, con 4 espacios y 120 columnas.
- El código lo escribo yo, desde cero. Los prototipos de Unity de la AE1 los programó la IA y solo sirven de referencia de comportamiento. Si un archivo lo ha escrito en buena parte la IA, empieza con `// <<hecho por IA>> AAAA-MM-DD · descripción`. Si es solo un bloque, va entre `// <<hecho por IA>> inicio` y `// <<hecho por IA>> fin`. Cada caso queda también en el [Registro de desarrollo](Registro-de-desarrollo) y en [Uso de IA](Uso-de-IA).

## 6. Arquitectura

```mermaid
flowchart TB
    subgraph Demos
        D0["demo0"]
        PBP["piece_by_piece"]
        MTD["melt_the_deep"]
    end
    subgraph Editor["motor_editor"]
        PAN["Paneles de ImGui"]
        SIM["Simulador de balance"]
    end
    subgraph Motor["motor"]
        CORE["core<br>Application · EventBus · Log · Id"]
        INC["inc<br>BigNum · Economy · Stats · Unlocks · Offline"]
        SAVE["save"]
        SCN["scene<br>EnTT"]
        REN["render<br>OpenGL 4.6"]
        PHY["physics<br>Jolt"]
        PLT["platform<br>SDL3"]
        AST["assets"]
        AUD["audio"]
    end
    D0 --> CORE
    PBP --> CORE
    MTD --> CORE
    D0 --> PAN
    PBP --> PAN
    MTD --> PAN
    PAN --> INC
    SIM --> INC
    CORE --> INC
    CORE --> SCN
    CORE --> PLT
    CORE --> AUD
    SAVE --> INC
    SCN --> REN
    SCN --> PHY
    REN --> AST
```

### 6.1 Ciclo de vida

Cada demo hereda de `Game` y su `main` llama a `RunGame`. El motor crea los sistemas, llama a la demo en cada fase y la destruye al salir.

```cpp
namespace motor::core {
class Game {
public:
    virtual ~Game() = default;
    virtual bool OnStart(Engine& engine) = 0;          // cargar escena, economía y partida
    virtual void OnFixedUpdate(Engine& engine, double dt) {}
    virtual void OnUpdate(Engine& engine, double dt) {}
    virtual void OnHud(Engine& engine) {}              // HUD con ImGui
    virtual void OnSave(nlohmann::json& gameData) const {}
    virtual void OnLoad(const nlohmann::json& gameData) {}
    virtual void OnShutdown(Engine& engine) {}
};

// Engine da acceso a Window, Input, Renderer, PhysicsWorld, Scene,
// AssetManager, AudioSystem, Economy, EventBus y SaveSystem.
int RunGame(std::unique_ptr<Game> game, const AppConfig& config);
}
```

## 7. Bucle principal

- La lógica va a 60 Hz fijos (`kFixedDt = 1/60 s`) con un acumulador, y el render interpola entre el estado anterior y el actual, como explica Fiedler.
- El tiempo de un frame se limita a 0,25 s, para que un tirón o un punto de ruptura del depurador no disparen cientos de pasos seguidos.
- Vsync activado por defecto.

```cpp
// Orden de cada frame (forma prevista)
input.BeginFrame();                              // eventos de SDL → estado de las acciones
accumulator += std::min(frameTime, 0.25);
while (accumulator >= kFixedDt) {
    scene.StorePreviousTransforms();
    game.OnFixedUpdate(engine, kFixedDt);        // jugador, pistola, coger piezas
    physics.Step(kFixedDt);                      // Jolt, un subpaso
    physics.DispatchContacts();                  // cola de contactos → eventos
    scene.SyncFromPhysics();                     // cuerpos → Transform
    economy.Tick(kFixedDt);                      // producción pasiva
    events.Flush();
    accumulator -= kFixedDt;
}
game.OnUpdate(engine, frameTime);
renderer.Render(scene, camera, accumulator / kFixedDt);   // interpolado
ui.Begin(); game.OnHud(engine); editor.Draw(engine); ui.End();
window.Swap();
```

## 8. Core

### 8.1 Id

- Todo lo que tiene nombre (recursos, mejoras, estadísticas, acciones) se identifica con un `Id`: un hash FNV-1a de 32 bits del texto, calculado al cargar. Comparar dos `Id` es comparar dos enteros.
- Hay un literal que se calcula al compilar: `"moneda"_id`.
- En Debug se guarda una tabla de `Id` a texto para el log y el editor, y se avisa si dos textos dan el mismo hash.

### 8.2 Bus de eventos

```cpp
namespace motor::core {
class EventBus {
public:
    template <class E> SubscriptionId Subscribe(std::function<void(const E&)> handler);
    void Unsubscribe(SubscriptionId id);
    template <class E> void Publish(const E& event);   // llama a los suscriptores ya
    template <class E> void Enqueue(E event);          // los guarda hasta Flush()
    void Flush();                                      // al final de cada paso fijo
};
}
```

| Evento | Campos | Lo publica |
| --- | --- | --- |
| `ResourceChanged` | recurso, cantidad nueva | `Economy` |
| `UpgradePurchased` | mejora, nivel nuevo | `Economy` |
| `StatChanged` | estadística, valor nuevo | `Economy` |
| `Unlocked` | lo desbloqueado | `Economy` |
| `EconomyReloaded` | sin campos | `EconomyLoader`, al recargar en caliente |
| `GameSaved` y `GameLoaded` | ruta del archivo | `SaveSystem` |
| `ContactBegan` | los dos cuerpos y el punto | `PhysicsWorld`, siempre encolado |

### 8.3 Log

Cuatro niveles (Trace, Info, Warn y Error). Escribe en la consola del editor, en la salida de Visual Studio y en `log.txt`, junto a la partida.

## 9. Plataforma y entrada

- SDL3 crea la ventana con un contexto OpenGL 4.6 core. En Debug el contexto lleva el flag de depuración y `glDebugMessageCallback` escribe los errores de OpenGL en el log.
- Rutas: `SDL_GetBasePath` para los recursos del juego y `SDL_GetPrefPath("BLGuyDev", nombre_del_juego)` para la partida y el log.
- La entrada va por acciones con nombre, definidas en `data/input.json` de cada demo. El juego pregunta `input.Held("Jet"_id)`, `input.Pressed("Grab"_id)` o `input.Axis("Look"_id)`, nunca por teclas concretas.

```json
{
  "actions": {
    "MoveForward": ["W"], "MoveBack": ["S"], "MoveLeft": ["A"], "MoveRight": ["D"],
    "Grab": ["MouseLeft"], "RotateLeft": ["Q"], "RotateRight": ["E"], "Flip": ["F"],
    "NextFromTray": ["Tab"], "Hint": ["H"],
    "ToggleEditor": ["F1"], "Pause": ["F2"], "QuickSave": ["F5"], "QuickLoad": ["F9"]
  },
  "axes": { "Look": "MouseDelta", "Wheel": "MouseWheel" },
  "mouseSensitivity": 0.12
}
```

- El ratón queda capturado en modo relativo mientras se juega y se libera con el editor abierto.

## 10. Render

### 10.1 Bases

- OpenGL 4.6 core con acceso directo a los objetos (DSA: `glCreateBuffers`, `glNamedBufferStorage`, `glCreateVertexArrays`), sin el estado global del OpenGL antiguo.
- Mano derecha, Y hacia arriba y 1 unidad = 1 metro, igual que glTF.
- Render hacia delante: una luz direccional con Blinn-Phong, luz ambiente y niebla. Las sombras son extra.

### 10.2 Datos en la GPU

| Binding | Tipo | Contenido |
| --- | --- | --- |
| 0 | UBO | Cámara: vista, proyección y posición |
| 1 | UBO | Luz: dirección, color, ambiente y niebla |
| 2 | SSBO | Matrices de modelo de un lote de instancias |

Formato de vértice: posición (vec3), normal (vec3), UV (vec2) y un entero de flags (por ejemplo, la cara pintada de las piezas).

### 10.3 Clases

| Clase | Responsabilidad |
| --- | --- |
| `Shader` | Compila y enlaza un `.vert` y un `.frag` de `assets/shaders`, guarda las ubicaciones de los uniforms y se recarga si cambia el archivo |
| `Mesh` | VAO, VBO y EBO. Se crea desde datos en CPU o desde un glTF, y se puede actualizar (chunks de hielo) |
| `Texture` | Textura 2D con mipmaps, cargada con stb_image |
| `Material` | Shader más parámetros (color, textura, brillo), definido en un JSON |
| `Camera` | Posición y orientación, FOV de 70° y planos a 0,05 y 500 m |
| `InstanceBatch` | Matrices de muchos objetos con el mismo Mesh y Material; se suben a un SSBO y se dibujan con una sola llamada a `glDrawElementsInstanced` |
| `DebugDraw` | Líneas y cajas para ver colisiones y rayos |
| `Renderer` | Recorre la escena, agrupa por material y dibuja en el orden de 10.4 |

### 10.4 Orden de dibujo

1. Opacos, agrupados por shader y material, de delante a atrás.
2. Lotes de instancias.
3. Transparentes (agua y hielo translúcido), de atrás a delante.
4. `DebugDraw`.
5. ImGui (HUD y editor).

### 10.5 Culling

Frustum culling con la caja envolvente de cada objeto, en la semana 31. Antes mido cuántos objetos quedan fuera de cámara para saber si merece la pena.

## 11. Física

### 11.1 PhysicsWorld

Envuelve Jolt. El resto del motor y las demos usan `BodyHandle` y estas funciones, nunca tipos de Jolt, así que cambiar de librería no tocaría las demos.

```cpp
namespace motor::physics {
struct BodyDesc {
    ShapeDesc shape;                   // caja, esfera, cápsula, compuesta o malla
    MotionType motion;                 // Static, Kinematic o Dynamic
    Layer layer;
    glm::vec3 position{};
    glm::quat rotation{1, 0, 0, 0};
    float mass = 1.0f, friction = 0.6f, restitution = 0.0f;
    float linearDamping = 0.05f, angularDamping = 0.05f;
    bool continuous = false;           // colisión continua (EMotionQuality::LinearCast)
    entt::entity entity = entt::null;  // se guarda en el userData del cuerpo
};

class PhysicsWorld {
public:
    bool Init(const PhysicsConfig& config);
    BodyHandle CreateBody(const BodyDesc& desc, bool active = true);
    void DestroyBody(BodyHandle body);
    void SetActive(BodyHandle body, bool active);           // para los pools
    void SetMotionType(BodyHandle body, MotionType type);
    void MoveKinematic(BodyHandle body, glm::vec3 pos, glm::quat rot, float dt);
    void SetShape(BodyHandle body, const ShapeDesc& shape); // remallado del hielo
    void SetLinearVelocity(BodyHandle body, glm::vec3 velocity);
    void AddImpulse(BodyHandle body, glm::vec3 impulse);

    std::optional<RayHit> Raycast(glm::vec3 origin, glm::vec3 dir, float maxDistance, LayerMask mask) const;
    int OverlapSphere(glm::vec3 center, float radius, LayerMask mask, std::span<BodyHandle> out) const;
    bool CollidesWith(const ShapeDesc& shape, glm::vec3 pos, glm::quat rot, LayerMask mask, BodyHandle ignore) const;

    void Step(float dt);
    void DispatchContacts();           // vacía la cola de contactos en el EventBus
};
}
```

### 11.2 Configuración

- Hasta 4.096 cuerpos, 4.096 pares y 4.096 contactos. Asignador temporal de 16 MB y `JobSystemThreadPool` con los hilos del procesador menos uno.
- Gravedad de 9,81 m/s² hacia abajo y un paso de colisión por cada paso fijo de 1/60 s.

### 11.3 Capas

| Capa | Qué es | Choca con |
| --- | --- | --- |
| `Static` | Suelo, paredes y mesas | Player, Pieces, Water y Loot |
| `Player` | El personaje | Static e Ice |
| `Pieces` | Piezas sueltas de Piece by Piece | Static, Pieces y Board |
| `Board` | Piezas ya colocadas | Pieces |
| `Water` | Bolitas de agua | Static, Ice, Water y Loot |
| `Ice` | Mallas de los chunks de hielo | Player, Water y Loot |
| `Loot` | Peces y objetos atrapados en el hielo | Static, Ice, Water y Loot |
| `Trigger` | Zonas de interacción | Solo detecta al Player |

El jugador no choca con las piezas ni con las bolitas: en los prototipos, la pieza sostenida frenaba al jugador y las bolitas lo empujaban. En la broad phase hay dos capas, `NonMoving` (Static, Board e Ice) y `Moving` (el resto).

### 11.4 Contactos

Jolt avisa de los contactos desde sus hilos de trabajo, dentro de `Update`. Mi `ContactListener` solo añade el par de cuerpos y el punto a un vector protegido por un mutex. Después del paso, `DispatchContacts` lo vacía en el hilo principal como eventos `ContactBegan`. Dentro del callback nunca se crea ni se destruye un cuerpo.

### 11.5 Personaje

`JPH::CharacterVirtual` con una cápsula de 1,8 m de alto y 0,3 m de radio, pendiente máxima de 45° y la velocidad que diga la estadística de la demo. La cámara va a 1,65 m del suelo.

## 12. Escena y entidades

`Scene` contiene un `entt::registry`. Una entidad es solo un número, los datos van en componentes y los sistemas son funciones que recorren vistas, por ejemplo `registry.view<Transform, RigidBody>()`.

| Componente | Datos |
| --- | --- |
| `Transform` | Posición, rotación (cuaternión) y escala |
| `PreviousTransform` | Copia del paso anterior, para interpolar al dibujar |
| `Name` | Texto para el editor |
| `MeshRenderer` | `MeshHandle` y `MaterialHandle` |
| `Instanced` | El `InstanceBatch` en el que se dibuja |
| `RigidBody` | `BodyHandle` y si la física se copia al Transform |
| `CameraComponent` | FOV y planos |
| `DirectionalLight` | Dirección, color e intensidad |
| `Pooled` | Pool al que pertenece y si está activa |

Cada demo añade los suyos (`pbp::Piece`, `mtd::WaterBall`, `mtd::IceChunk`, etc.).

### 12.1 Escenas en JSON

```json
{
  "entities": [
    {
      "name": "Suelo",
      "transform": { "position": [0, -0.1, 0], "rotation": [0, 0, 0, 1], "scale": [20, 0.2, 20] },
      "mesh": "meshes/cube.glb",
      "material": "materials/floor.json",
      "body": { "motion": "static", "shape": "box", "layer": "Static" }
    }
  ]
}
```

### 12.2 Pool de entidades

`EntityPool` crea N entidades al empezar, con su cuerpo de Jolt ya creado e inactivo, y las presta y devuelve sin crear ni destruir nada durante la partida.

## 13. Recursos y recarga en caliente

- `AssetManager` carga cada archivo una sola vez y devuelve un manejador. Las rutas son relativas a `assets/` o a `data/` de la demo.
- Modelos en glTF 2.0 (`.glb`) con cgltf: se leen posiciones, normales, UV e índices de cada malla. Los modelos de 3ds Max se exportan a glTF con la escala en metros.
- `FileWatcher` mira cada 0,5 s la fecha de los archivos vigilados. Se recargan en caliente los shaders, los materiales, `economy.json`, `input.json` y los ajustes de las demos. Si el archivo nuevo tiene un error, se mantiene la versión anterior y se avisa en la consola.

## 14. Capa incremental

Es la parte propia del motor y la que tiene que estar mejor probada. No depende de render, física ni escena: solo de la librería estándar y de nlohmann/json.

### 14.1 BigNum

```cpp
namespace motor::inc {
struct BigNum {
    double mantissa = 0.0;   // 0, o un valor con 1 <= |mantissa| < 10
    int64_t exponent = 0;    // valor = mantissa × 10^exponent

    static BigNum FromDouble(double value);
    static std::optional<BigNum> Parse(std::string_view text);   // "12345" o "1.5e300"
    std::string ToString() const;                                // ida y vuelta sin perder precisión
    double ToDouble() const;                                     // infinito si no cabe en un double
    double Log10() const;
    static BigNum Pow(const BigNum& base, double power);
    static BigNum Floor(const BigNum& value);
};
BigNum operator+(const BigNum& a, const BigNum& b);   // y también -, *, /, ==, <, <=, >, >=
}
```

| Operación | Cómo se hace |
| --- | --- |
| Normalizar | Si la mantisa es 0, el exponente pasa a 0. Si no, `k = floor(log10(abs(m)))`, la mantisa se divide entre `10^k` y se suma k al exponente; si por redondeo la mantisa queda en 10, se corrige otra vez |
| Suma | Se alinea al exponente mayor. Si los exponentes se separan más de 17, el pequeño no cambia nada y se devuelve el grande. Si no, `m = m1 + m2 × 10^(e2 − e1)` y se normaliza |
| Resta | Como la suma con el signo cambiado. Si sale 0, se deja en 0 exacto |
| Multiplicación | `m = m1 × m2`, `e = e1 + e2` y normalizar |
| División | `m = m1 / m2`, `e = e1 − e2` y normalizar. Dividir entre 0 es un assert |
| Log10 | `log10(m) + e` |
| Potencia | `L = Log10(base) × p`, `e = floor(L)` y `m = 10^(L − e)`. Solo para bases mayores que 0 |
| Comparación | Primero el signo, luego el exponente y luego la mantisa |
| Suelo | Si el exponente pasa de 15 el número ya es entero a efectos prácticos; si no, `floor` del double |

- La precisión es de unas 15 cifras significativas. Por encima de 1e15 no se distingue x de x + 1, y en un incremental no importa.
- Se guarda como texto con 17 cifras significativas usando `std::to_chars`, que hace la ida y vuelta del double exacta.

### 14.2 Formato

```cpp
struct NumberFormat {
    enum class Notation { Short, Scientific } notation = Notation::Short;
    char decimalSeparator = ',';
    char thousandsSeparator = '.';
    int significantDigits = 3;
};
std::string Format(const BigNum& value, const NumberFormat& format);   // "1,23 M"
```

- Por debajo de 1e6: entero con separador de miles.
- De 1e6 a 1e33: tres cifras significativas y el sufijo de `exponente / 3`: K, M, B, T, Qa, Qi, Sx, Sp, Oc y No. Por ejemplo 1,23 M, 12,3 M y 123 M.
- Desde 1e33, o siempre en modo científico: `1,23e45`.

### 14.3 Definiciones y estado

Las definiciones salen del JSON y no cambian en la partida; el estado cambia y es lo que se guarda.

```cpp
struct CostDef      { Id resource; BigNum base; double rate; };
struct ModifierDef  { Id stat; ModOp op; double perLevel; };              // op: Add o Mul
struct StatDef      { Id id; double base, min, max; };
struct ResourceDef  { Id id; std::string name; BigNum start; bool resetOnPrestige; };
struct UpgradeDef   { Id id; std::string name, description; CostDef cost; int maxLevel;
                      std::vector<ModifierDef> modifiers; };
struct GeneratorDef { Id id; std::string name; CostDef cost; Id produces; BigNum ratePerUnit;
                      std::vector<Id> multiplierStats; };
struct UnlockDef    { Id target; Condition when; };

struct EconomyDefs  { /* vectores de todo lo anterior, más NumberFormat y OfflineConfig */ };
struct EconomyState { /* cantidad y total ganado de cada recurso, niveles, generadores, desbloqueos y flags */ };
```

Por dentro, cada cosa recibe un índice al cargarse y el estado vive en vectores con ese índice. El `Id` solo se traduce a índice al entrar por la API, con un mapa que se construye al cargar.

### 14.4 Formato de economy.json

Ejemplo completo, el de la demo 0. Piece by Piece y Melt the Deep usan el mismo formato con los valores de las secciones 10.5 y 11.5 del [GDD](GDD).

```json
{
  "version": 1,
  "format": { "notation": "short", "decimal": ",", "thousands": "." },
  "offline": { "maxHours": 8, "efficiency": 0.5 },
  "resources": [
    { "id": "energia", "name": "Energía", "start": 0 }
  ],
  "stats": [
    { "id": "energia_por_clic", "base": 1 },
    { "id": "mult_paneles", "base": 1 },
    { "id": "mult_turbinas", "base": 1 },
    { "id": "mult_global", "base": 1 }
  ],
  "generators": [
    { "id": "panel", "name": "Panel solar", "cost": { "resource": "energia", "base": 15, "rate": 1.15 },
      "produces": "energia", "ratePerUnit": 0.1, "multipliers": ["mult_paneles", "mult_global"] },
    { "id": "turbina", "name": "Turbina", "cost": { "resource": "energia", "base": 100, "rate": 1.15 },
      "produces": "energia", "ratePerUnit": 1, "multipliers": ["mult_turbinas", "mult_global"] },
    { "id": "reactor", "name": "Reactor", "cost": { "resource": "energia", "base": 1100, "rate": 1.15 },
      "produces": "energia", "ratePerUnit": 8, "multipliers": ["mult_global"] },
    { "id": "fusion", "name": "Fusión", "cost": { "resource": "energia", "base": 12000, "rate": 1.15 },
      "produces": "energia", "ratePerUnit": 47, "multipliers": ["mult_global"] }
  ],
  "upgrades": [
    { "id": "guantes", "name": "Guantes", "maxLevel": 1,
      "cost": { "resource": "energia", "base": 100, "rate": 1 },
      "modifiers": [ { "stat": "energia_por_clic", "op": "mul", "perLevel": 2 } ] },
    { "id": "paneles_limpios", "name": "Paneles limpios", "maxLevel": 1,
      "cost": { "resource": "energia", "base": 1000, "rate": 1 },
      "modifiers": [ { "stat": "mult_paneles", "op": "mul", "perLevel": 2 } ] },
    { "id": "turbinas_engrasadas", "name": "Turbinas engrasadas", "maxLevel": 1,
      "cost": { "resource": "energia", "base": 10000, "rate": 1 },
      "modifiers": [ { "stat": "mult_turbinas", "op": "mul", "perLevel": 2 } ] },
    { "id": "red_eficiente", "name": "Red eficiente", "maxLevel": 1,
      "cost": { "resource": "energia", "base": 100000, "rate": 1 },
      "modifiers": [ { "stat": "mult_global", "op": "mul", "perLevel": 1.5 } ] }
  ],
  "unlocks": [
    { "target": "guantes", "when": { "type": "totalEarned", "resource": "energia", "atLeast": 50 } },
    { "target": "paneles_limpios", "when": { "type": "generatorOwned", "generator": "panel", "atLeast": 10 } },
    { "target": "turbinas_engrasadas", "when": { "type": "generatorOwned", "generator": "turbina", "atLeast": 10 } },
    { "target": "red_eficiente", "when": { "type": "totalEarned", "resource": "energia", "atLeast": 50000 } }
  ]
}
```

Lo que no tiene una condición en `unlocks` está visible desde el principio.

### 14.5 Costes y compra

```text
coste(n)              = base × tasa^n
coste de k desde n    = base × tasa^n × (tasa^k − 1) / (tasa − 1)        si tasa = 1: base × k
máximo asequible      = floor( log10( dinero × (tasa − 1) / (base × tasa^n) + 1 ) / log10(tasa) )
```

- El máximo asequible se limita a `maxLevel − n` y después se comprueba que de verdad se puede pagar; si el redondeo se pasa, se quita uno.
- Los costes por debajo de 1e15 se redondean hacia arriba a un entero.
- `TryBuyUpgrade` comprueba que esté desbloqueada, que no esté al máximo y que llegue el dinero; gasta, sube el nivel, marca las estadísticas afectadas como sucias y publica `UpgradePurchased`.

### 14.6 Estadísticas

```text
valor = limitar( (base + suma de los Add) × producto de los Mul, min, max )
Add de una mejora en el nivel L:  perLevel × L
Mul de una mejora en el nivel L:  perLevel ^ L
```

- Solo se recalculan las estadísticas que toca la mejora comprada, y `StatChanged` se publica solo si el valor cambia.
- Las estadísticas son `double`, no `BigNum`: son valores de juego (metros por segundo, litros), no cantidades que se disparan.

### 14.7 Producción

- El ritmo de un generador es `ratePerUnit × unidades compradas × producto de sus estadísticas multiplicadoras`. Se guarda en caché y solo se recalcula cuando cambia algo.
- `Tick(dt)` suma ritmo × dt a cada recurso: un bucle sobre los generadores, sin reservar memoria.
- `totalEarned` acumula todo lo ganado de cada recurso y no baja al gastar. Lo usan los desbloqueos y el prestigio.

### 14.8 Desbloqueos

| Tipo de condición | Campos |
| --- | --- |
| `totalEarned` | recurso y cantidad mínima ganada en total |
| `amount` | recurso y cantidad mínima que se tiene ahora |
| `upgradeLevel` | mejora y nivel mínimo |
| `generatorOwned` | generador y unidades mínimas |
| `flag` | nombre de una marca que activa la demo con `SetFlag` |

Se evalúan al recibir `ResourceChanged`, `UpgradePurchased` o una marca nueva, como mucho cada 0,25 s. Lo desbloqueado no se vuelve a bloquear.

### 14.9 Progreso offline

- Al cargar, los segundos fuera son `ahora − savedAtUnix`, entre 0 y `maxHours × 3600`. Si el reloj del sistema ha ido hacia atrás, se ignora.
- Lo ganado es `ritmo × segundos × efficiency` por cada recurso. Es exacto, porque sin compras el ritmo no cambia.
- Si se ha ganado algo, `ApplyOffline` lo devuelve y la demo enseña el panel de bienvenida.

### 14.10 Prestigio (extra)

- `ganancia = floor((totalEarned de la partida / umbral)^exponente)`, con umbral 1e6 y exponente 0,5 por defecto.
- Reinicia los recursos, mejoras y generadores marcados con `resetOnPrestige` y suma el recurso de prestigio. Su efecto se define como cualquier otra estadística.

### 14.11 API pública

```cpp
namespace motor::inc {
class Economy {
public:
    bool Load(const EconomyDefs& defs);
    void Tick(double dt);                                 // producción pasiva

    BigNum Get(Id resource) const;
    BigNum TotalEarned(Id resource) const;
    void   Add(Id resource, const BigNum& amount);        // ingreso activo de la demo
    bool   Spend(Id resource, const BigNum& amount);

    BigNum UpgradeCost(Id upgrade, int count = 1) const;
    int    MaxAffordable(Id upgrade) const;
    bool   TryBuyUpgrade(Id upgrade, int count = 1);
    int    Level(Id upgrade) const;

    BigNum GeneratorCost(Id generator, int count = 1) const;
    bool   TryBuyGenerator(Id generator, int count = 1);
    int64_t Owned(Id generator) const;
    BigNum RatePerSecond(Id resource) const;

    double Stat(Id stat) const;                           // valor final ya calculado
    bool   IsUnlocked(Id target) const;
    void   SetFlag(Id flag);

    std::vector<BigNum> ApplyOffline(double secondsAway); // lo ganado por recurso

    void Save(nlohmann::json& out) const;
    bool Load(const nlohmann::json& in);
};
}
```

### 14.12 Carga y validación

- `EconomyLoader` lee el JSON y comprueba que los ids no se repiten, que toda referencia existe, que las bases son mayores que 0, que las tasas son al menos 1 (y mayores que 1 si hay más de un nivel) y que `min <= base <= max`.
- Si algo falla, devuelve la lista de errores con la ruta del campo, por ejemplo `upgrades[2].cost.rate`, y no carga nada.
- Al recargar en caliente se cargan las definiciones nuevas, el estado se conserva por `Id` (lo que ya no existe se descarta) y se recalculan las estadísticas.

## 15. Guardado

- Un archivo por juego en `<PrefPath>/save.json`, más la copia anterior en `save.bak.json`.
- Escritura segura: se escribe `save.tmp.json`, la partida actual pasa a `.bak` y el temporal pasa a `save.json`. Si `save.json` no se puede leer al cargar, se carga la copia.
- Guardado automático cada 30 s y al salir, y manual con F5.

```json
{
  "saveVersion": 1,
  "game": "piece_by_piece",
  "savedAtUnix": 1791000000,
  "economy": {
    "resources": { "moneda": { "amount": "1.2345e3", "totalEarned": "5.6e3" } },
    "upgrades": { "correr": 3, "capacidad_carga": 1 },
    "generators": {},
    "unlocked": ["pista"],
    "flags": []
  },
  "gameData": { "seed": 1234, "painting": 2, "placedPieces": [0, 3, 4, 7] }
}
```

- `Migrations` es una lista de funciones que pasan de la versión N a la N + 1 y se aplican en orden al cargar una partida antigua.
- `gameData` es lo que guarda cada demo con `OnSave`. Melt the Deep, además, escribe `ice.bin` con la densidad del hielo (sección 18.3).

## 16. Editor

- `EditorLayer` usa ImGui con docking. F1 lo abre y lo cierra, el ratón se libera mientras está abierto y F2 pausa el paso fijo.
- Las ventanas son las de la sección 7 del [GDD](GDD). La de economía escribe `economy.json` con sangría de 2 espacios y el mismo orden que tenía, y antes de escribir guarda una copia `.bak`. No hay deshacer.
- La ventana de rendimiento usa mis propios temporizadores por sistema, para no depender del visor de Tracy en el PC de clase, y puede exportar un CSV.
- El HUD y los menús de las demos también son ImGui: ventanas sin decoración ni fondo, con las fuentes TTF del juego. Así no escribo un sistema de texto propio, que quedaría como extra.

## 17. Simulador de balance

No ejecuta el juego en 3D. Usa la misma clase `Economy` con un jugador modelo que dice cuánto gana el jugador activo según sus estadísticas.

```cpp
namespace motor::tools {
struct PlayerModel {
    Id incomeResource;
    std::function<double(const inc::Economy&)> activeIncomePerSecond;
};
enum class Policy { Cheapest, BestRatio, RoundRobin };
struct SimConfig { double durationSeconds = 1800.0; double step = 1.0; Policy policy = Policy::BestRatio; };
struct SimResult { std::vector<Sample> samples; std::vector<Purchase> purchases; Report report; };

SimResult Simulate(const inc::EconomyDefs& defs, const PlayerModel& player, const SimConfig& config);
}
```

1. Empieza con una economía limpia, en su estado inicial.
2. En cada paso de 1 s suma el ingreso activo del jugador modelo y la producción pasiva.
3. Elige qué comprar según la estrategia y lo compra si le llega. `Cheapest` compra lo más barato que esté visible. `BestRatio` prueba cada compra en una copia y elige la que más sube el ingreso por segundo por cada unidad de coste. `RoundRobin` compra por turnos.
4. Guarda una muestra por paso (tiempo, recurso e ingreso por segundo) y cada compra (tiempo, mejora y nivel).

- El informe da el tiempo hasta la primera compra, el hueco máximo entre compras en los 10 primeros minutos, el nivel de cada mejora a los 10 y a los 30 minutos, y cada objetivo de la sección 12 del [GDD](GDD) en verde o en rojo.
- Las gráficas, con ImPlot: recurso en el tiempo con escala logarítmica, ingreso por segundo y marcas en cada compra.
- Exporta a CSV en `tools/balance/out/` para las gráficas de la memoria.
- Media hora con paso de 1 s son 1.800 pasos y tiene que tardar menos de 50 ms con `BestRatio`.
- Los jugadores modelo de cada demo son las fórmulas de la sección 12 del [GDD](GDD), escritas como funciones de C++ en el código de cada demo.

## 18. Demos

### 18.1 Demo 0

Solo ImGui y ninguna escena 3D: el recurso y su ritmo, el botón de generar, la lista de generadores con compra de 1, de 10 y el máximo, y las mejoras visibles. Usa el `economy.json` de la sección 14.4.

### 18.2 Piece by Piece

El diseño de partida es el [TDD de Piece by Piece de la AE1](AE1-Piece-by-Piece-TDD) (secciones 7 a 16). Aquí solo va cómo se hace en mi motor; el código es nuevo.

| Sistema | Cómo va en el motor |
| --- | --- |
| Generador | Crecimiento por anchura aleatoria, unión de huérfanas, forma canónica y quiralidad, en C++ puro con `std::mt19937` y la semilla de la sesión. Pesos de 15, 40, 30 y 15 % para 2, 3, 4 y 5 casillas. Solo depende de `glm::ivec2` |
| Malla | Un Mesh por pieza: la tapa de arriba con la UV de su trozo de imagen y el flag de cara pintada, y la tapa de abajo y los laterales (solo en el borde) sin él. Un único material para todas las piezas; el shader elige imagen o gris según el flag. Casillas de 6 cm y 2 cm de grosor |
| Cuerpo | `StaticCompoundShape` de Jolt con una caja por casilla (medias medidas 0,03 × 0,01 × 0,03 m) y masa proporcional al número de casillas |
| Montón | Las piezas se crean encima de la zona del montón con la posición y el giro que da la semilla, con el 10 % boca abajo, y se dan 120 pasos de física antes de mostrarlo |
| Coger | Raycast contra la capa Pieces. La pieza pasa a Kinematic y en cada paso fijo `MoveKinematic` la lleva a un punto 0,6 m delante de la cámara |
| Girar y voltear | El giro objetivo cambia 90° de golpe y la pieza interpola hasta él en `duracion_giro` segundos. Antes, `CollidesWith` con la forma girada en el punto de sujeción contra Static; si choca, el giro se rechaza |
| Soltar | La pieza vuelve a Dynamic con la velocidad limitada a 3 m/s |
| Bandeja | Hasta `huecos_bandeja` piezas guardadas, con el cuerpo inactivo. Tab guarda la de la mano y saca la siguiente |
| Encaje | Celda de origen, giro y cara correctos y a menos de 0,15 m. Si acierta, la pieza se desliza a su sitio y pasa a Static en la capa Board; si no, impulso hacia arriba y hacia fuera y la racha a 0 |
| Economía | `economy.json` con las mejoras de la sección 10.5 del GDD. La demo llama a `Add("moneda"_id, ...)` al encajar y lee `Stat("velocidad"_id)`, `Stat("huecos_bandeja"_id)` y el resto |
| Guardado | En `gameData`: semilla, número de cuadro, ids de las piezas colocadas y contenido de la bandeja. El montón se vuelve a crear y a asentar al cargar |
| Imágenes | Cuadros del museo de dominio público en `assets/paintings`, cargados con stb_image, con recorte centrado a la proporción del tablero y un máximo de 2048 px |

### 18.3 Melt the Deep

El diseño de partida es el [TDD de Melt the Deep de la AE1](AE1-Melt-the-Deep-TDD). Aquí solo va cómo se hace en mi motor; el código es nuevo.

| Sistema | Cómo va en el motor |
| --- | --- |
| Volumen | Módulo de 16 × 6 × 16 m con voxel de 0,25 m: 65 × 25 × 65 puntos de densidad en `float`, de 0 a 1, con la superficie en 0,5. Unos 0,4 MB |
| Chunks | 16 × 16 × 16 celdas (4 m de lado): 4 × 2 × 4 = 32 chunks, cada uno con su Mesh y su cuerpo Static en la capa Ice |
| Malla | Marching cubes en la CPU con las tablas de Paul Bourke y normales sacadas del gradiente de la densidad (diferencias centrales). Los chunks vacíos o macizos no generan malla |
| Fundido | Con el chorro activo, cada paso fijo hace un Raycast contra Ice desde la boquilla. A los puntos dentro de una esfera de radio `radio_chorro` se les da un peso `w = smoothstep(radio, 0, distancia)`. Hay que quitar `potencia × dt / dureza(p) / 15,6` unidades de densidad en total, y a cada punto le toca su parte proporcional a w, sin bajar de 0. Los litros fundidos son lo quitado de verdad × 15,6 |
| Remallado | Los chunks tocados se marcan sucios. Como mucho 2 por frame, primero los más cercanos a la cámara, y al acabar `SetShape` con una `MeshShape` nueva |
| Bolitas | Pool de 600 cuerpos esfera en la capa Water con colisión continua y amortiguación de 0,5 lineal y 3 angular, con un tope de 400 activas. Una bolita de nivel 0 por cada 2 L fundidos, soltada en el impacto apartada según la normal. Radios de 0,1, 0,126, 0,159 y 0,2 m. Un `InstanceBatch` por nivel |
| Fusión | Se procesa tras el paso de física con los `ContactBegan` entre dos bolitas del mismo nivel (y no del último). Sobrevive la de menor entidad, sube de nivel y va al punto medio con la velocidad media; la otra vuelve al pool. Si alguna ya se ha fusionado en ese paso, el par se descarta |
| Aspiradora | Con el clic derecho, `OverlapSphere` de 3 m sobre Water y Loot y solo lo que cae en un cono de 30°. Velocidad hacia la boca con tope y aceleración inversa a la distancia, multiplicada por `fuerza_succion`. A menos de 0,3 m de la boca, la bolita suma sus litros al tanque y vuelve al pool. Con el tanque lleno no hay fuerza |
| Tanque y venta | `capacidad_tanque` litros. En la superficie, E vacía el tanque a 25 L/s y cada litro es `Add("dinero"_id, 1)` |
| Ascensor | Plataforma Kinematic entre la superficie (y = 0) y el fondo del módulo (y = −6) a `velocidad_ascensor`. Antes de bajar mira 5 puntos del hueco y solo baja si todos tienen densidad menor que 0,5 |
| Porcentaje | Cada segundo se cuentan los puntos del módulo con densidad mayor que 0,5 |
| Guardado | La densidad de los chunks tocados se guarda en `ice.bin`, cuantizada a 8 bits (0 a 255) y comprimida con una RLE propia: el hielo es casi todo 255 o 0 y comprime muy bien. El resto va en `gameData` |
| Peces y objetos (objetivo) | Entidades Loot cinemáticas dentro del hielo. Cada 0,25 s se mira la densidad en su posición y, por debajo de 0,5, pasan a Dynamic |
| Cuevas generadas (extra) | Antes de empezar la partida, se vacían túneles en la densidad con ruido 3D, para que el módulo no sea un bloque macizo |

## 19. Rendimiento

| Zonas de Tracy | Dónde |
| --- | --- |
| `Input`, `FixedUpdate`, `Physics.Step`, `Physics.Contacts`, `Economy.Tick`, `Render`, `Render.Instances`, `Editor` y `FrameMark` | Motor |
| `PbP.Generate`, `PbP.BuildMeshes`, `PbP.Settle`, `PbP.Grab` y `PbP.Snap` | Piece by Piece |
| `MtD.Melt`, `MtD.Remesh`, `MtD.SetShape`, `MtD.Merge` y `MtD.Vacuum` | Melt the Deep |

- Tracy solo se compila en el preset `profile`.
- Escenarios fijos para comparar antes y después con los mismos datos: en Piece by Piece, el cuadro 4 con la semilla 1234; en Melt the Deep, 400 bolitas cayendo y un chorro automático que recorre una espiral fija durante 30 s.

### Registro de medidas

| Fecha | Escenario | Cambio | Antes (ms) | Después (ms) |
| --- | --- | --- | --- | --- |
| | | | | |

## 20. Pruebas

| Archivo | Qué comprueba |
| --- | --- |
| `BigNumTests.cpp` | Normalización (0, negativos y un 9,9999999 que redondea a 10), suma con exponentes separados más de 17, resta que da 0 exacto, multiplicación y división, potencia y Log10 contra double en el rango normal, comparación con signos e ida y vuelta a texto |
| `FormatTests.cpp` | 999 da «999», 12345 da «12.345», 1234567 da «1,23 M», 45600000000 da «45,6 B», 1e33 da «1,00e33», y el modo científico |
| `CostTests.cpp` | coste(0) = base; el coste de k niveles es igual a la suma en bucle; máximo asequible justo en el límite y con una unidad menos; tasa 1 |
| `StatsTests.cpp` | Suma y producto, límites, recálculo al comprar y `StatChanged` solo si el valor cambia |
| `EconomyTests.cpp` | 10 s de producción dan 10 × ritmo; `totalEarned` no baja al gastar; un desbloqueo salta al cruzar el umbral y solo una vez |
| `OfflineTests.cpp` | Tope de 8 h, eficiencia del 50 % y reloj que va hacia atrás |
| `LoaderTests.cpp` | Un id repetido, una referencia que no existe y una tasa menor que 1 dan error con la ruta del campo |
| `SaveTests.cpp` | Guardar y cargar deja el mismo estado; migración de la versión 1 a la 2; un `save.json` roto carga la copia |
| `SimulatorTests.cpp` | Con una economía de prueba, la primera compra cae en el segundo calculado a mano |
| `PolyominoTests.cpp` | 1.000 semillas en cuatro tableros (cada casilla en una sola pieza, piezas conexas de 2 a 5 casillas); misma semilla, mismo corte; L y J quirales; T, cuadrado y barra no |
| `IceTests.cpp` | Un campo esférico da una malla cerrada; fundir quita densidad y devuelve los litros pedidos; la RLE hace la ida y vuelta |
| `MergeTests.cpp` | Dos bolitas de nivel 0 dan una de nivel 1 con los litros conservados; una bolita no se fusiona dos veces en el mismo paso |

- Las pruebas se pasan antes de cada commit a `main` y en la integración continua.
- Antes de cada hito, prueba manual con una lista de comprobación en el PC de clase.

## 21. Compilación y control de versiones

- `CMakePresets.json` con tres presets: `debug` (sin optimizar y con AddressSanitizer opcional), `release` (`/O2`) y `profile` (release con símbolos y Tracy activo).
- vcpkg en modo manifiesto con la línea base fijada en `vcpkg.json`.
- Ramas: `main` siempre compila y pasa las pruebas, `dev` para el día a día y `feature/<sistema>` para lo grande. Etiquetas `ae2`, `ae3` y `ae4`.
- Git LFS para `*.glb`, `*.bin`, `*.png`, `*.jpg`, `*.wav`, `*.ogg`, `*.ttf` y `*.max`.
- `.gitignore` con `build/`, `out/`, `.vs/`, `CMakeUserPresets.json` y `*.user`.
- Commits pequeños, en español y en imperativo, por ejemplo «Añade la suma de BigNum».
- Integración continua (objetivo): GitHub Actions en `windows-latest` que configura, compila en release y pasa las pruebas en cada push.
- Repositorio y Wiki en GitHub, en la cuenta de la universidad.

## 22. Riesgos técnicos

| Riesgo | Señal de alarma | Plan |
| --- | --- | --- |
| El alcance no cabe en el curso | Dos semanas seguidas sin cerrar sus tareas de nivel mínimo | Recortar por niveles y usar las puertas de decisión; las semanas 25 y 26 son colchón |
| Errores de memoria y cierres inesperados | Fallos que no siempre se reproducen | AddressSanitizer en el preset debug, punteros inteligentes y pruebas de la capa incremental |
| CMake y vcpkg se comen tiempo | Más de una tarde peleando con la compilación | Dejarlo resuelto en la semana 1 y no tocarlo después |
| Jolt tiene su curva de aprendizaje | Las piezas o las bolitas no se comportan como en Unity | Empezar por sus ejemplos oficiales y dejarlo detrás de `PhysicsWorld` |
| Los contactos llegan desde otros hilos | Cierres o datos corruptos al fusionar bolitas | Solo encolar dentro del callback y procesar tras el paso (11.4) |
| Remallar el hielo da tirones | `MtD.Remesh` más `MtD.SetShape` pasan de 3 ms | Menos chunks por frame, chunks de 8 celdas o el marching cubes en otro hilo |
| El PC de clase no ejecuta las builds | Errores de drivers de OpenGL o DLLs que faltan | Llevar una build la semana 1 y repetirlo antes de cada hito |
| En la AE3 me preguntan por código que no domino | Partes que no sabría explicar sin mirarlas | Lo escribo yo, lo de la IA va marcado y en el registro, y cada semana tiene su lista de lo que tengo que saber explicar |
| Los modelos de 3ds Max no cargan bien | Normales invertidas o escalas raras | Exportar a glTF desde la primera prueba y fijar 1 unidad = 1 metro |
| Un HUD hecho con ImGui parece una herramienta | Las demos no parecen juegos | Fuentes propias, ventanas sin decoración y los colores de cada juego; texto propio con stb_truetype solo si sobra tiempo |

## 23. Cambios respecto a este documento

| Fecha | Qué decía | Qué hice | Por qué |
| --- | --- | --- | --- |
| | | | |

## 24. Referencias técnicas

- Jason Gregory, *Game Engine Architecture*, 3.ª edición (CRC Press, 2018): bucle, subsistemas y gestión de recursos.
- Robert Nystrom, *Game Programming Patterns*, capítulos Game Loop, Component, Event Queue y Object Pool: [gameprogrammingpatterns.com](https://gameprogrammingpatterns.com/)
- Glenn Fiedler, *Fix Your Timestep!*: [gafferongames.com](https://gafferongames.com/post/fix_your_timestep/)
- Joey de Vries, *LearnOpenGL*: [learnopengl.com](https://learnopengl.com/)
- Khronos, páginas de referencia de OpenGL 4: [registry.khronos.org](https://registry.khronos.org/OpenGL-Refpages/gl4/)
- Documentación de Jolt Physics: [jrouwe.github.io/JoltPhysics](https://jrouwe.github.io/JoltPhysics/)
- Wiki de EnTT: [github.com/skypjack/entt/wiki](https://github.com/skypjack/entt/wiki)
- Wiki de SDL3: [wiki.libsdl.org/SDL3](https://wiki.libsdl.org/SDL3/)
- Dear ImGui: [github.com/ocornut/imgui](https://github.com/ocornut/imgui)
- Patashu, *break_infinity.js*: [github.com/Patashu/break_infinity.js](https://github.com/Patashu/break_infinity.js)
- Anthony Pecorella, *The Math of Idle Games* (Kongregate, 2016): [blog.kongregate.com](https://blog.kongregate.com/the-math-of-idle-games-part-i/)
- Paul Bourke, *Polygonising a scalar field*: [paulbourke.net/geometry/polygonise](https://paulbourke.net/geometry/polygonise/)
- Solomon W. Golomb, *Polyominoes* (1965): forma canónica, giros y espejos.
