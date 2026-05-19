## Architecture
* The project uses a component-based architecture inherent to Unity.
* Communication between systems is mostly handled via Events to maintain loose coupling.

## Technical Choices
* ScriptableObjects: Used for data-driven design (e.g., Item data).
* Singleton Pattern: Used sparingly for global managers (e.g., Game Managers).
* Unity NGO: Used for Local Multiplayer.
* DoTween (pro): Used for simple animations & tweens (e.g., UI Animations).

## Table of Contents

- [Connection Manager](#connection-manager)
- [UI Manager](#ui-manager)
- [Player Network Setup](#player-network-setup)
- [Player Camera Manager](#player-camera-manager)
- [Wall Occlusion](#wall-occlusion)
- [Item System](#item-system)
  - [Save System](#save-system)
  - [ItemSO (ScriptableObject)](#itemso-scriptableobject)
  - [Item Spawner](#item-spawner)
- [Reset Zone](#reset-zone)
- [Quit Game](#quit-game)
- [Player Animation Controller](#player-animation-controller)


## New Table of Contents

### Camera Features
- [Player Camera Manager](#player-camera-manager)
- [Player network Setup](#player-network-setup)
- [Wall Occlusion](#wall-occlusion)

### Item Features
- [Item System](#item-system)
  - [Save System](#save-system)
  - [ItemSO (ScriptableObject)](#itemso-scriptableobject)
  - [Item Spawner](#item-spawner)
  - [Inventory System](#Inventory-System)

### Points System
- [Level Stars](#level-stars)

### Game Timer
- [Game Timer](#game-timer)
- [Day & Night Cycle](#day-and-night-cycle)

### Multiplayer Networking Features
- [Connection Manager](#connection-manager)
- [QRCode Scanner](#qrcode-scanner)
- [QRCode Generator](#qrcode-generator)
- [UI Manager](#ui-manager)

### Player Features
- [Player Controller](#player-controller)
- [Player Animation Controller](#player-animation-controller)

### UI Features
- [UI Manager](#ui-manager)

### Misc  Features
- [Reset Zone](#reset-zone)
- [Quit Game](#quit-game)

---

## Connection Manager

**Script:** `ConnectionManager.cs`  
**Component type:** `MonoBehaviour`  
**Scene:** Persistent/bootstrap scene



`ConnectionManager` is the central entry point for all network session management. It handles host startup, client connection via QR code or manual IP input, disconnection recovery, and graceful teardown. It bridges the `NetworkManager` (NGO), `UnityTransport`, `QRCodeGenerator`, and `QRCodeScanner` systems.

The script uses a compile-time flag (`HOST_BUILD`) and Unity Multiplayer Play Mode tags (`Host`) to automatically determine whether the running instance should behave as a host or a client, eliminating manual configuration during development and in production builds.

### Inspector Fields

| Field | Type | Description |
|---|---|---|
| `hostUI` | `GameObject` | UI root shown when running as host |
| `clientUI` | `GameObject` | UI root shown when running as client |
| `QRCodeGenerator` | `QRCodeGenerator` | Generates the QR code that encodes the host IP |
| `QRCodeScanner` | `QRCodeScanner` | Scans QR codes from the device camera |
| `clientIpInputField` | `TMP_InputField` | Manual IP entry field for fallback connection |

### Startup Flow

```
Start()
 ├── [UNITY_EDITOR] Read PlayMode tags
 │    ├── Tag == "Host"  -> StartHost()
 │    └── else           -> StartClient mode, begin ScanQRLoop()
 ├── [HOST_BUILD]        -> StartHost()
 └── [default / mobile] -> StartClient mode, begin ScanQRLoop()
```

On host startup, `StartHost()` also calls `QRCodeGenerator.GenerateQRCode(localIP)` so clients can scan the code immediately.

### Methods

#### `StartHost()`

Registers a connection approval callback, starts the NGO host, and generates a QR code encoding the local LAN IP address.

> **Note:** `ApprovalCheck` always approves connections and sets `CreatePlayerObject = false`. Player spawning is handled separately - see [Player Network Setup](#player-network-setup).

#### `StartClient(string ip)`

Sets the `UnityTransport` connection data to the given IP on port `7777`, then calls `NetworkManager.StartClient()`. Stops the QR scan loop before connecting to avoid race conditions.

#### `StartClient()` (overload)

Reads the IP from `clientIpInputField.text` and delegates to `StartClient(string ip)`. Bind this to the manual connect button in the UI.

#### `StopHost()` / `StopClient()`

Shut down the network session. `StopClient()` guards against accidental calls from a host instance.

#### `StartQRLoop()`

Public method to (re)start the QR scan coroutine. Can be called from UI buttons (e.g., a "Scan Again" button on the disconnect screen).

### QR Scan Loop

`ScanQRLoop()` is a coroutine that calls `QRCodeScanner.Scan()` at the interval defined by `QRCodeScanner.scanInterval`. It stops automatically when:

- `NetworkManager.Singleton.IsConnectedClient` becomes `true`
- `_isScanning` is set to `false` (e.g., when `StartClient` is called)
- The instance is a host

The loop yields one frame on startup to allow NGO to finish any prior cleanup before reading `IsConnectedClient`.

### Disconnection Recovery

`OnClientDisconnected(ulong clientId)` is subscribed to `NetworkManager.OnClientDisconnectCallback`. When a non-host client disconnects, it:

1. Switches the UI back to the QR scanner state
2. Stops any existing scan coroutine
3. Restarts the scan loop

### Event Subscription

The callback is subscribed in `OnEnable` and unsubscribed in `OnDisable`. The null-check on `NetworkManager.Singleton` in `OnDisable` prevents errors during scene teardown.

---

## UI Manager

**Script:** `UIManager.cs`  
**Component type:** `MonoBehaviour` (singleton, `DontDestroyOnLoad`)  
**Scene:** Persistent/bootstrap scene



`UIManager` is a singleton that controls which UI panels are active at any given time. It manages two independent state machines - one for the client-side UI and one for the host-side UI - by toggling `GameObject.SetActive` on all registered panels whenever a state transition is requested.

Because it calls `DontDestroyOnLoad`, one `UIManager` instance persists across scene loads. A duplicate-instance guard in `Awake` destroys any extras.

### Inspector Fields

#### Initial States

| Field | Type | Description |
|---|---|---|
| `initialState` | `ClientUIState` | Client panel shown on startup (default: `QRScanner`) |
| `initialHostState` | `HostUIState` | Host panel shown on startup (default: `Lobby`) |

#### Client Panels

| Field | Shown when |
|---|---|
| `ClientMenuUI` | `ClientUIState.Menu` |
| `ClientQRScannerUI` | `ClientUIState.QRScanner` |
| `ClientManualConnectionUI` | `ClientUIState.ManualConnection` |
| `ClientDisconnectUI` | `ClientUIState.Disconnect` |
| `ClientControllerUI` | `ClientUIState.Controller` |
| `ClientSettingsUI` | `ClientUIState.Settings` |
| `ClientControlSettingsUI` | `ClientUIState.ControlSettings` |

#### Host Panels

| Field | Shown when |
|---|---|
| `HostLobbyUI` | `HostUIState.Lobby` |
| `HostGameUI` | `HostUIState.Game` |

### Enums

```csharp
public enum ClientUIState
{
    Menu = 0,
    QRScanner = 1,
    ManualConnection = 2,
    Disconnect = 3,
    Controller = 4,
    Settings = 5,
    ControlSettings = 6
}

public enum HostUIState { Lobby, Game }
```

### Methods

#### `SetClientUIState(ClientUIState state)`

Activates exactly one client panel and deactivates all others. This is the primary method to call from other systems (e.g., `ConnectionManager`).

#### `SetClientUIStateFromInt(int stateIndex)` / `SetHostUIStateFromInt(int stateIndex)`

Convenience wrappers that cast an integer to the corresponding enum. These are intended for Unity UI Button `OnClick()` events, where enum values cannot be passed directly.

> **Usage tip:** In the Unity Inspector, wire Button `OnClick()` -> `UIManager.SetClientUIStateFromInt` and pass the integer value of the target `ClientUIState`.

---

## Player Network Setup

**Script:** `PlayerNetworkSetup.cs`  
**Component type:** `NetworkBehaviour`  
**Attach to:** Player prefab



`PlayerNetworkSetup` is a lightweight `NetworkBehaviour` whose sole responsibility is to register and deregister the player's `Transform` with the `PlayerCameraManager` when the network object spawns and despawns. It is intentionally minimal - all camera logic lives in `PlayerCameraManager`.

### Lifecycle

| Event | Action |
|---|---|
| `OnNetworkSpawn` | `PlayerCameraManager.Instance.RegisterPlayer(transform)` |
| `OnNetworkDespawn` | `PlayerCameraManager.Instance.UnregisterPlayer(transform)` |

> This runs on **all clients**, not just the owner. The camera target group tracks all players regardless of ownership, which is correct for a shared-screen or spectator camera setup.

---

## Player Camera Manager

**Script:** `PlayerCameraManager.cs`  
**Component type:** `MonoBehaviour` (singleton)  
**Scene:** Gameplay scene



`PlayerCameraManager` manages a Cinemachine `CinemachineTargetGroup`. When players join or leave, their transforms are added to or removed from the group. A Cinemachine camera pointed at this group will automatically frame all active players.

### Inspector Fields

| Field | Type | Description |
|---|---|---|
| `targetGroup` | `CinemachineTargetGroup` | The Cinemachine group that the camera follows |

### Methods

#### `RegisterPlayer(Transform player)`

Adds the player to the target group with a weight of `1.0` and a radius of `2.0`. The radius controls how much padding the camera gives around each player when framing.

#### `UnregisterPlayer(Transform player)`

Removes the player from the target group. Cinemachine will re-frame remaining players automatically.

### Setup

1. Add a `CinemachineTargetGroup` component to a GameObject in your gameplay scene.
2. Add a `CinemachineCamera` (or `CinemachineVirtualCamera`) to the scene and set its **Follow** and **Look At** targets to the `CinemachineTargetGroup`.
3. Attach `PlayerCameraManager` to a persistent GameObject and wire the `targetGroup` reference.

---

## Wall Occlusion

**Script:** `WallOcclusion.cs`  
**Component type:** `NetworkBehaviour`  
**Attach to:** Player prefab


`PlayerWallOcclusion` fades out any walls or objects that come between the camera and the player, and fades them back in when the line of sight is clear. It works entirely client-side in `LateUpdate`, using `Physics.RaycastAll` to find occluding geometry and modifying material alpha and render mode at runtime.

It supports the **Standard** shader's `_Mode` and `_Surface` properties (compatible with URP via the relevant keywords). Walls fade to a configurable alpha rather than disappearing entirely, keeping the scene readable.

### Inspector Fields

| Field | Type | Default | Description |
|---|---|---|---|
| `_wallLayer` | `LayerMask` | - | Layers to test for occlusion (assign your wall layer) |
| `_fadeAlpha` | `float` | `0.15` | Target alpha when occluding (0 = invisible, 1 = opaque) |
| `_fadeSpeed` | `float` | `8.0` | Alpha change rate per second (`Mathf.MoveTowards`) |

### How It Works

Every `LateUpdate`, the script casts a ray from the main camera toward the player. For each hit in `_wallLayer`, all child `Renderer` components on the hit collider are collected. The script maintains a `Dictionary<Renderer, bool>` (`_rendererStates`) tracking whether each renderer is currently occluding.

- **Occluding renderer** - `FadeOut()` is called: the material switches to transparent mode and alpha moves toward `_fadeAlpha`.
- **No longer occluding** - `FadeIn()` is called: alpha moves back to `1.0`. Once fully restored, the material is switched back to opaque mode and the renderer is removed from tracking.

Null renderer entries (e.g., destroyed objects) are cleaned up each frame.

### Material Mode Switching

| State | `_Mode` | `_Surface` | Render Queue | ZWrite |
|---|---|---|---|---|
| Transparent | `3` | `1` | `3000` | `0` |
| Opaque | `0` | `0` | `-1` (default) | `1` |

### Cleanup on Despawn

`OnNetworkDespawn` restores all tracked renderers to fully opaque and clears the dictionary. This prevents permanently transparent walls if the local player object is destroyed mid-fade.

### Setup

1. Create a Layer for your walls (e.g., `Wall`) and assign it to all wall objects.
2. Set `_wallLayer` in the Inspector to include that layer.
3. Ensure wall colliders have child (or self) `Renderer` components.

---

## Item System

The item system consists of two parts: the `ItemSO` ScriptableObject that defines an item's data, and the `ItemSpawner` MonoBehaviour that populates the world with items at runtime.

## Save System

The `SaveSystem` is a static utility class that handles saving and loading any serializable class to a `.sav` file on disk. Data is serialized to JSON using Newtonsoft Json.NET and encrypted using AES-256 CBC before being written, so save files are not human-readable.

### Files

| File | Description |
|---|---|
| `SaveSystem.cs` | Core save/load logic with AES encryption |
| `SaveSystemTest.cs` | MonoBehaviour for testing in-editor |

### How It Works

1. The target object is serialized to a JSON string via `JsonConvert.SerializeObject`.
2. The JSON string is encrypted using AES-256 CBC. The key and IV are derived from two configurable strings using MD5 hashing, ensuring they are always the correct byte length regardless of input.
3. The encrypted result is Base64-encoded and written to a `.sav` file in `Application.persistentDataPath`.

Loading reverses this process: the file is read, Base64-decoded, decrypted, and deserialized back into the target type.

### Configuration

At the top of `SaveSystem.cs`, two constants control the encryption:

```csharp
private const string KEY = "your-32-char-key-here!!!!!!!!!!";
private const string IV  = "your-16-char-iv!";
```

These can be any string of any length - they are hashed internally to the correct AES key size. Change these before shipping. Anyone with these values can decrypt your save files.

### Usage

#### 1. Create your data class

```csharp
public class PlayerData
{
    public string playerName;
    public int    score;
    public float  health;
}
```

#### 2. Save

```csharp
PlayerData data = new PlayerData
{
    playerName = "Florian",
    score      = 999,
    health     = 100f
};

SaveSystem.Save<PlayerData>(data, "player");
```

#### 3. Load

```csharp
PlayerData data = SaveSystem.Load<PlayerData>("player");
```

If no save file exists, a new instance of `PlayerData` is returned with default values.

#### 4. Check if a save exists

```csharp
if (SaveSystem.Exists("player"))
{
    // load it
}
```

#### 5. Delete a save

```csharp
SaveSystem.Delete("player");
```

### Save File Location

Files are saved to `Application.persistentDataPath` with a `.sav` extension.

| Platform | Path |
|---|---|
| Windows | `%appdata%\..\LocalLow\<Company>\<Product>` |
| macOS | `~/Library/Application Support/<Company>/<Product>` |
| Android | `/storage/emulated/0/Android/data/<package>/files` |
| iOS | `/var/mobile/Containers/Data/Application/<guid>/Documents` |

### Limitations

- **Hardcoded key** - the encryption key lives in the compiled binary. This prevents casual save editing but is not secure against a determined attacker.
- **No versioning** - if the structure of a saved class changes between builds, loading an old file may produce missing or incorrect values.


## Game Systems - Technical Documentation

> **Engine:** Unity 6 · **Networking:** Netcode for GameObjects (NGO) · **Rendering:** URP

---

### ItemSO (ScriptableObject)

**Script:** `ItemSO.cs`  
**Type:** `ScriptableObject`  
**Menu path:** `Assets > Create > ScriptableObjects > Items`

`ItemSO` is a data container for a single item type. Create one asset per item type in the Project window and populate its fields. The `ItemSpawner` holds a list of these assets.

#### Fields

| Field | Type | Description |
|---|---|---|
| `Rarity` | `Rarity` (enum) | The item's rarity tier |
| `Prefab` | `GameObject` | The networked prefab to instantiate in the world |
| `Value` | `float` | Monetary or score value of the item |
| `Weight` | `float` | Item weight (used for inventory constraints) |
| `Name` | `string` | Display name |

---

### Item Spawner

**Script:** `ItemManager.cs` (class: `ItemSpawner`)  
**Component type:** `MonoBehaviour`  
**Attach to:** A manager GameObject in the gameplay scene  
**Authority:** Server-only

`ItemSpawner` populates the world with networked item objects at game start. It runs only on the server/host. For each spawn point, it checks whether an item is already present (via an overlap sphere), picks a random `ItemSO` from its list, raycasts down to find the ground surface, and spawns the item's prefab using NGO's `NetworkObject.Spawn()`.

#### Inspector Fields

| Field | Type | Description |
|---|---|---|
| `_spawnPoints` | `GameObject[]` | World positions where items may spawn |
| `_itemLayer` | `LayerMask` | Layer used to detect already-present items |
| `_groundLayer` | `LayerMask` | Layer used to raycast for ground surface |
| `_maxItems` | `int` | Maximum total items in the world at once |
| `AvailableItems` | `List<ItemSO>` | Pool of item types to choose from randomly |

#### Spawn Logic

```
SpawnItems()
 For each spawn point:
  1. Stop if _currentItems >= _maxItems
  2. OverlapSphere at spawn point on _itemLayer -> skip if item already there
  3. Pick a random ItemSO from AvailableItems
  4. Raycast downward from spawn point on _groundLayer
  5. Instantiate prefab at hit.point
  6. NetworkObject.Spawn() to replicate across all clients
  7. Adjust Y position by half the item's collider height (so it sits on the surface)
  8. Increment _currentItems
```

The Y-position adjustment uses `item.Collider.bounds.extents.y`, so the item rests on the ground rather than clipping into it. The script assumes each item prefab has an `Item` component with a `Collider` field.

#### `ResetItems()`

Despawns and destroys all current `Item` objects in the scene, resets the counter, then calls `SpawnItems()` again. This can be called from a game-round-reset flow (e.g., tied to `ResetZone` or a round manager).

#### Server Authority

Both `SpawnItems()` and `ResetItems()` return early if `NetworkManager.Singleton.IsServer` is `false`. This ensures item state is only ever driven by the server.

---

## Reset Zone

**Script:** `ResetZone.cs`  
**Component type:** `MonoBehaviour`  
**Attach to:** A trigger collider (e.g., an invisible box below the map)

`ResetZone` is a kill/reset boundary. When any collider enters its trigger volume, it either destroys the object (if it's a pickup item) or teleports it to a random position above the map.

### Behavior

```
OnTriggerEnter(Collider other)
 ├── Layer == "PickUp" -> Destroy(other.gameObject)
 └── else -> teleport to (Random[0,3], 10, Random[0,3])
```

The teleport destination is a hardcoded Y of `10`, placing objects above typical floor level so they fall back down naturally (assuming gravity/physics is active). X and Z are randomized between 0 and 2 (inclusive - `Random.Range(int, int)` is exclusive on the upper bound).

### Setup

1. Create a box collider that covers the out-of-bounds area (e.g., below the floor).
2. Enable **Is Trigger** on the collider.
3. Attach `ResetZone` to the same GameObject.
4. Ensure player objects and pickups are on layers detectable by the trigger's collision matrix.

---

## Quit Game

**Script:** `QuitGame.cs`  
**Component type:** `MonoBehaviour`  
**Attach to:** Any persistent UI GameObject



`QuitGame` provides a single `Quit()` method that correctly exits the application in both the Unity Editor and in built players. Wire it to a Quit button's `OnClick()` event in the Inspector.

### Behavior

```csharp
#if UNITY_EDITOR
    UnityEditor.EditorApplication.isPlaying = false;  // stops Play mode
#else
    Application.Quit();  // exits the built application
#endif
```

The `#if UNITY_EDITOR` guard prevents `Application.Quit()` from being compiled into builds (it does nothing in the Editor), and prevents the Editor-only `UnityEditor` namespace from being included in builds.

### Setup

1. Attach `QuitGame` to a UI GameObject.
2. In the Inspector, wire a Button's `OnClick()` to `QuitGame.Quit()`.

## Player Animation Controller

**Script:** `PlayerAnimationController.cs`
**Component type:** `MonoBehaviour`
**Attach to:** Player prefab



`PlayerAnimationController` drives player animations by syncing Unity Animator parameters with the player's runtime state. It handles walking, carrying, and a **special idle** animation that triggers automatically after the player has been idle for a random duration.

### Inspector Fields

| Field | Type | Description |
|---|---|---|
| `animator` | `Animator` | The Animator component to control |
| `_minWait` | `float` | Minimum seconds to wait before the special idle triggers |
| `_maxWait` | `float` | Maximum seconds to wait before the special idle triggers |

### Animator Parameters

Ensure the following parameters exist in your Animator Controller asset with the correct types.

| Parameter Name | Type | Set By |
|---|---|---|
| `walking` | Bool | `SetWalk()` |
| `carrying` | Bool | `SetGrab()` |
| `specialIdle` | Trigger | `DoSpecialIdle()` coroutine |

### Methods

#### `SetWalk(bool walking)`

Updates the walking animation state. Call this from the movement system whenever the player starts or stops moving.

#### `SetGrab(bool grabbing)`

Updates the carrying animation state. Call this from the item system whenever the player picks up or drops an item.

### Special Idle Behaviour

When the player is neither walking nor carrying, a coroutine (`DoSpecialIdle`) starts and waits a random number of seconds between `_minWait` and `_maxWait`, then fires the `specialIdle` trigger.

After triggering, the coroutine resets so the cycle repeats. If the player moves or picks something up before the timer expires, the coroutine is cancelled and restarts from zero once the player goes idle again.
```
Update()
 ├── isIdle == false -> StopCoroutine if running, return
 └── isIdle == true  -> start DoSpecialIdle if not already running

DoSpecialIdle()
 1. Wait Random(_minWait, _maxWait) seconds
 2. Fire "specialIdle" trigger on Animator
 3. Reset coroutine ref -> cycle repeats on next Update
```
### Setup

1. Attach `PlayerAnimationController` to the player GameObject alongside its `Animator`.
2. Wire the `Animator` reference in the Inspector.
3. Ensure your Animator Controller has `walking` (Bool), `carrying` (Bool), and `specialIdle` (Trigger) parameters.
4. Set `_minWait` and `_maxWait` to control how often the special idle plays.
5. Call `SetWalk()` and `SetGrab()` from the relevant systems.