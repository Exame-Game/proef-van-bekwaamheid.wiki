# Technical Design
 
> **Engine:** Unity 6 · **Networking:** Netcode for GameObjects (NGO) · **Rendering:** URP
 
## Table of Contents
 
- [Architecture](#architecture)
- [Technology Choices](#technology-choices)
- [Connection Manager](#connection-manager)
- [UI Manager](#ui-manager)
- [Player Network Setup](#player-network-setup)
- [Player Camera Manager](#player-camera-manager)
- [Wall Occlusion](#wall-occlusion)
- [Item System](#item-system)
  - [ItemSO (ScriptableObject)](#itemso-scriptableobject)
  - [Item Spawner](#item-spawner)
- [Save System](#save-system)
- [Reset Zone](#reset-zone)
- [Quit Game](#quit-game)
- [Player Animation Controller](#player-animation-controller)
---
 
## Architecture
 
The project uses a **component-based architecture** inherent to Unity. Each system is a self-contained component with a single responsibility.
 
Communication between systems is handled via **C# Events** wherever possible. This keeps systems loosely coupled — a system can broadcast that something happened without needing a direct reference to whatever is listening.
 
**Global managers** that need to persist or be accessible project-wide use the **Singleton pattern**, applied sparingly. Examples include `UIManager` and `PlayerCameraManager`.
 
**ScriptableObjects** are used for data-driven design. Item definitions (`ItemSO`) live as project assets rather than being hardcoded, making it easy to add or modify items without touching code.
 
---
 
## Technology Choices
 
| Technology | Alternative considered | Decision |
|---|---|---|
| Netcode for GameObjects (NGO) | Photon, Mirror | NGO was chosen for its low setup overhead. With a 9-week deadline and a small team, it offered the fastest path to a working multiplayer session. |
| QR code connection | Manual IP input only | Scanning a QR code is significantly smoother UX than typing an IP address. Manual input is kept as a fallback for cases where scanning is not possible. |
| AES-256 CBC (save system) | Plain JSON, no encryption | Dual motivation: a technical learning goal and a design requirement at the time of implementation. Some features that depended heavily on the save system were later cut during scope reduction, but the encryption was retained. |
| Newtonsoft Json.NET | Unity's built-in JsonUtility | Json.NET supports complex types, nested objects, and dictionaries out of the box. JsonUtility does not. |
| Cinemachine target group | Manual camera script | Cinemachine handles framing of multiple players automatically. A manual script would require re-implementing the same framing logic with more maintenance overhead. |
 
---
 
## Connection Manager
 
**Script:** `ConnectionManager.cs` · **Type:** `MonoBehaviour` · **Scene:** Persistent/bootstrap
 
`ConnectionManager` is the central entry point for all network session management. It handles host startup, client connection via QR code or manual IP input, disconnection recovery, and graceful teardown. It bridges NGO's `NetworkManager`, `UnityTransport`, `QRCodeGenerator`, and `QRCodeScanner`.
 
A compile-time flag (`HOST_BUILD`) and Unity Multiplayer Play Mode tag (`Host`) automatically determine whether the running instance behaves as a host or client, removing manual configuration during development and in builds.
 
### Startup Flow
 
```
Start()
 ├── [UNITY_EDITOR] Read PlayMode tags
 │    ├── Tag == "Host"  -> StartHost()
 │    └── else           -> StartClient mode, begin ScanQRLoop()
 ├── [HOST_BUILD]        -> StartHost()
 └── [default / mobile] -> StartClient mode, begin ScanQRLoop()
```
 
On host startup, `StartHost()` also calls `QRCodeGenerator.GenerateQRCode(localIP)` so clients can scan immediately.
 
### Inspector Fields
 
| Field | Type | Description |
|---|---|---|
| `hostUI` | `GameObject` | UI root shown when running as host |
| `clientUI` | `GameObject` | UI root shown when running as client |
| `QRCodeGenerator` | `QRCodeGenerator` | Generates the QR code encoding the host IP |
| `QRCodeScanner` | `QRCodeScanner` | Scans QR codes from the device camera |
| `clientIpInputField` | `TMP_InputField` | Manual IP entry field for fallback connection |
 
### Key Methods
 
| Method | Description |
|---|---|
| `StartHost()` | Registers approval callback, starts NGO host, generates QR code from local LAN IP |
| `StartClient(string ip)` | Sets `UnityTransport` connection data, calls `NetworkManager.StartClient()` |
| `StartClient()` | Reads IP from `clientIpInputField` and delegates to `StartClient(string ip)` |
| `StopHost()` / `StopClient()` | Shut down the network session |
| `StartQRLoop()` | (Re)starts the QR scan coroutine — can be bound to a UI button |
 
### QR Scan Loop
 
`ScanQRLoop()` is a coroutine that calls `QRCodeScanner.Scan()` at the interval defined by `QRCodeScanner.scanInterval`. It stops when:
 
- `NetworkManager.Singleton.IsConnectedClient` becomes `true`
- `_isScanning` is set to `false` (e.g. when `StartClient` is called)
- The instance is a host
### Disconnection Recovery
 
`OnClientDisconnected(ulong clientId)` is subscribed to `NetworkManager.OnClientDisconnectCallback`. On disconnect it switches the UI back to the QR scanner state and restarts the scan loop.
 
> The callback is subscribed in `OnEnable` and unsubscribed in `OnDisable`. A null-check on `NetworkManager.Singleton` in `OnDisable` prevents errors during scene teardown.
 
> **Note:** `ApprovalCheck` always approves connections and sets `CreatePlayerObject = false`. Player spawning is handled separately — see [Player Network Setup](#player-network-setup).
 
---
 
## UI Manager
 
**Script:** `UIManager.cs` · **Type:** `MonoBehaviour` singleton (`DontDestroyOnLoad`) · **Scene:** Persistent/bootstrap
 
`UIManager` controls which UI panels are active at any given time. It manages two independent state machines — one for client UI and one for host UI — by toggling `GameObject.SetActive` on all registered panels when a state transition is requested.
 
A duplicate-instance guard in `Awake` destroys any extras created by scene loads.
 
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
 
### Client Panels
 
| Field | Shown when |
|---|---|
| `ClientMenuUI` | `ClientUIState.Menu` |
| `ClientQRScannerUI` | `ClientUIState.QRScanner` |
| `ClientManualConnectionUI` | `ClientUIState.ManualConnection` |
| `ClientDisconnectUI` | `ClientUIState.Disconnect` |
| `ClientControllerUI` | `ClientUIState.Controller` |
| `ClientSettingsUI` | `ClientUIState.Settings` |
| `ClientControlSettingsUI` | `ClientUIState.ControlSettings` |
 
### Host Panels
 
| Field | Shown when |
|---|---|
| `HostLobbyUI` | `HostUIState.Lobby` |
| `HostGameUI` | `HostUIState.Game` |
 
### Key Methods
 
| Method | Description |
|---|---|
| `SetClientUIState(ClientUIState state)` | Activates exactly one client panel, deactivates all others |
| `SetClientUIStateFromInt(int stateIndex)` | Casts int to `ClientUIState` — use for Unity Button `OnClick()` events |
| `SetHostUIStateFromInt(int stateIndex)` | Casts int to `HostUIState` — use for Unity Button `OnClick()` events |
 
---
 
## Player Network Setup
 
**Script:** `PlayerNetworkSetup.cs` · **Type:** `NetworkBehaviour` · **Attach to:** Player prefab
 
Lightweight `NetworkBehaviour` responsible for registering and deregistering the player's `Transform` with `PlayerCameraManager` on spawn and despawn. All camera logic lives in `PlayerCameraManager`.
 
| Event | Action |
|---|---|
| `OnNetworkSpawn` | `PlayerCameraManager.Instance.RegisterPlayer(transform)` |
| `OnNetworkDespawn` | `PlayerCameraManager.Instance.UnregisterPlayer(transform)` |
 
> Runs on all clients, not just the owner. The camera target group tracks all players regardless of ownership, which is correct for a shared-screen setup.
 
---
 
## Player Camera Manager
 
**Script:** `PlayerCameraManager.cs` · **Type:** `MonoBehaviour` singleton · **Scene:** Gameplay scene
 
Manages a Cinemachine `CinemachineTargetGroup`. When players join or leave, their transforms are added to or removed from the group. A Cinemachine camera pointed at this group automatically frames all active players.
 
### Inspector Fields
 
| Field | Type | Description |
|---|---|---|
| `targetGroup` | `CinemachineTargetGroup` | The Cinemachine group the camera follows |
 
### Key Methods
 
| Method | Description |
|---|---|
| `RegisterPlayer(Transform player)` | Adds player to target group with weight `1.0` and radius `2.0` |
| `UnregisterPlayer(Transform player)` | Removes player from target group; Cinemachine re-frames remaining players automatically |
 
### Setup
 
1. Add a `CinemachineTargetGroup` component to a GameObject in the gameplay scene.
2. Add a `CinemachineCamera` and set its **Follow** and **Look At** targets to the `CinemachineTargetGroup`.
3. Attach `PlayerCameraManager` to a persistent GameObject and wire the `targetGroup` reference.
---
 
## Wall Occlusion
 
**Script:** `WallOcclusion.cs` · **Type:** `NetworkBehaviour` · **Attach to:** Player prefab
 
Fades out walls or objects that come between the camera and the player, and fades them back in when line of sight is clear. Runs entirely client-side in `LateUpdate` using `Physics.RaycastAll`. Supports the Standard shader's `_Mode` and `_Surface` properties (URP compatible).
 
### Inspector Fields
 
| Field | Type | Default | Description |
|---|---|---|---|
| `_wallLayer` | `LayerMask` | — | Layers to test for occlusion |
| `_fadeAlpha` | `float` | `0.15` | Target alpha when occluding |
| `_fadeSpeed` | `float` | `8.0` | Alpha change rate per second |
 
### How It Works
 
Every `LateUpdate`, a ray is cast from the main camera toward the player. A `Dictionary<Renderer, bool>` (`_rendererStates`) tracks which renderers are currently occluding.
 
- **Occluding** — material switches to transparent mode, alpha moves toward `_fadeAlpha`
- **No longer occluding** — alpha moves back to `1.0`, then material switches back to opaque and renderer is removed from tracking
### Material Mode Switching
 
| State | `_Mode` | `_Surface` | Render Queue | ZWrite |
|---|---|---|---|---|
| Transparent | `3` | `1` | `3000` | `0` |
| Opaque | `0` | `0` | `-1` (default) | `1` |
 
`OnNetworkDespawn` restores all tracked renderers to fully opaque and clears the dictionary, preventing permanently transparent walls if the player object is destroyed mid-fade.
 
### Setup
 
1. Create a layer for walls (e.g. `Wall`) and assign it to all wall objects.
2. Set `_wallLayer` in the Inspector to include that layer.
3. Ensure wall colliders have `Renderer` components on themselves or their children.
---
 
## Item System
 
The item system consists of two parts: `ItemSO`, which defines an item's data, and `ItemSpawner`, which populates the world with items at runtime.
 
### ItemSO (ScriptableObject)
 
**Script:** `ItemSO.cs` · **Type:** `ScriptableObject` · **Menu path:** `Assets > Create > ScriptableObjects > Items`
 
Data container for a single item type. Create one asset per item type in the Project window.
 
| Field | Type | Description |
|---|---|---|
| `Rarity` | `Rarity` (enum) | The item's rarity tier |
| `Prefab` | `GameObject` | Networked prefab to instantiate in the world |
| `Value` | `float` | Monetary or score value |
| `Weight` | `float` | Item weight for inventory constraints |
| `Name` | `string` | Display name |
 
---
 
### Item Spawner
 
**Script:** `ItemManager.cs` (class: `ItemSpawner`) · **Type:** `MonoBehaviour` · **Authority:** Server only
 
Populates the world with networked item objects at game start. Runs only on the server/host.
 
### Inspector Fields
 
| Field | Type | Description |
|---|---|---|
| `_spawnPoints` | `GameObject[]` | World positions where items may spawn |
| `_itemLayer` | `LayerMask` | Layer used to detect already-present items |
| `_groundLayer` | `LayerMask` | Layer used to raycast for ground surface |
| `_maxItems` | `int` | Maximum total items in the world at once |
| `AvailableItems` | `List<ItemSO>` | Pool of item types to choose from randomly |
 
### Spawn Logic
 
```
SpawnItems()
 For each spawn point:
  1. Stop if _currentItems >= _maxItems
  2. OverlapSphere at spawn point on _itemLayer -> skip if item already present
  3. Pick a random ItemSO from AvailableItems
  4. Raycast downward from spawn point on _groundLayer
  5. Instantiate prefab at hit.point
  6. NetworkObject.Spawn() to replicate across all clients
  7. Adjust Y by half the item's collider height (so it sits on the surface)
  8. Increment _currentItems
```
 
### `ResetItems()`
 
Despawns and destroys all current `Item` objects, resets the counter, then calls `SpawnItems()` again. Can be called from a round-reset flow.
 
Both `SpawnItems()` and `ResetItems()` return early if `NetworkManager.Singleton.IsServer` is `false`.
 
---
 
## Save System
 
**Script:** `SaveSystem.cs` · **Type:** Static utility class
 
Handles saving and loading any serializable class to a `.sav` file on disk. Data is serialized to JSON via Newtonsoft Json.NET and encrypted with AES-256 CBC before writing.
 
### Why AES-256
 
The encryption was added for two reasons: as a technical learning goal and as a design requirement to prevent save file tampering. Some features that relied heavily on the save system were later cut during scope reduction, but the encryption was retained.
 
### How It Works
 
**Saving:**
1. Serialize object to JSON via `JsonConvert.SerializeObject`
2. Encrypt JSON string using AES-256 CBC (key and IV derived from configurable strings via MD5 hashing)
3. Base64-encode and write to `.sav` file in `Application.persistentDataPath`
**Loading** reverses this: read file → Base64-decode → decrypt → deserialize.
 
### Configuration
 
```csharp
private const string KEY = "your-32-char-key-here!!!!!!!!!!";
private const string IV  = "your-16-char-iv!";
```
 
These can be any length — they are hashed internally to the correct AES key size. **Change these before shipping.**
 
### Usage
 
```csharp
// Save
SaveSystem.Save<PlayerData>(data, "player");
 
// Load
PlayerData data = SaveSystem.Load<PlayerData>("player");
 
// Check existence
if (SaveSystem.Exists("player")) { }
 
// Delete
SaveSystem.Delete("player");
```
 
If no save file exists, `Load` returns a new instance with default values.
 
### Save File Locations
 
| Platform | Path |
|---|---|
| Windows | `%appdata%\..\LocalLow\<Company>\<Product>` |
| macOS | `~/Library/Application Support/<Company>/<Product>` |
| Android | `/storage/emulated/0/Android/data/<package>/files` |
| iOS | `/var/mobile/Containers/Data/Application/<guid>/Documents` |
 
### Known Limitations
 
- **Hardcoded key** — the encryption key lives in the compiled binary. Prevents casual save editing but is not secure against a determined attacker.
- **No versioning** — if a saved class structure changes between builds, loading an old file may produce missing or incorrect values.
---
 
## Reset Zone
 
**Script:** `ResetZone.cs` · **Type:** `MonoBehaviour` · **Attach to:** A trigger collider below the map
 
Kill/reset boundary. When any collider enters the trigger volume, it either destroys the object (pickup items) or teleports it back above the map.
 
```
OnTriggerEnter(Collider other)
 ├── Layer == "PickUp" -> Destroy(other.gameObject)
 └── else              -> teleport to (Random[0,3], 10, Random[0,3])
```
 
The teleport Y of `10` places objects above typical floor level so they fall back down naturally under gravity.
 
### Setup
 
1. Create a box collider covering the out-of-bounds area (e.g. below the floor).
2. Enable **Is Trigger** on the collider.
3. Attach `ResetZone` to the same GameObject.
4. Ensure player objects and pickups are on layers detectable by the trigger's collision matrix.
---
 
## Quit Game
 
**Script:** `QuitGame.cs` · **Type:** `MonoBehaviour` · **Attach to:** Any persistent UI GameObject
 
Provides a single `Quit()` method that correctly exits the application in both the Unity Editor and in builds.
 
```csharp
#if UNITY_EDITOR
    UnityEditor.EditorApplication.isPlaying = false;
#else
    Application.Quit();
#endif
```
 
Wire to a Quit button's `OnClick()` event in the Inspector.
 
---
 
## Player Animation Controller
 
**Script:** `PlayerAnimationController.cs` · **Type:** `MonoBehaviour` · **Attach to:** Player prefab
 
Drives player animations by syncing Unity Animator parameters with the player's runtime state. Handles walking, carrying, and a special idle animation that triggers automatically after the player has been idle for a random duration.
 
### Inspector Fields
 
| Field | Type | Description |
|---|---|---|
| `animator` | `Animator` | The Animator component to control |
| `_minWait` | `float` | Minimum seconds before special idle triggers |
| `_maxWait` | `float` | Maximum seconds before special idle triggers |
 
### Animator Parameters
 
| Parameter | Type | Set by |
|---|---|---|
| `walking` | Bool | `SetWalk()` |
| `carrying` | Bool | `SetGrab()` |
| `specialIdle` | Trigger | `DoSpecialIdle()` coroutine |
 
### Special Idle Behaviour
 
```
Update()
 ├── isIdle == false -> StopCoroutine if running, return
 └── isIdle == true  -> start DoSpecialIdle if not already running
 
DoSpecialIdle()
 1. Wait Random(_minWait, _maxWait) seconds
 2. Fire "specialIdle" trigger on Animator
 3. Reset coroutine ref -> cycle repeats on next Update
```
 
If the player moves or picks something up before the timer expires, the coroutine is cancelled and restarts from zero once the player goes idle again.
 
### Setup
 
1. Attach `PlayerAnimationController` alongside the player's `Animator` component.
2. Wire the `Animator` reference in the Inspector.
3. Ensure the Animator Controller has `walking` (Bool), `carrying` (Bool), and `specialIdle` (Trigger) parameters.
4. Set `_minWait` and `_maxWait` to control how often the special idle plays.
5. Call `SetWalk()` from the movement system and `SetGrab()` from the item system.