# Game Systems - Technical Documentation

> **Engine:** Unity 6 · **Networking:** Netcode for GameObjects (NGO) · **Rendering:** URP

## Architecture
* The project uses a component-based architecture inherent to Unity.
* Communication between systems is mostly handled via Events to maintain loose coupling.

## Technical Choices
* ScriptableObjects: Used for data-driven design (e.g., Item data).
* Singleton Pattern: Used sparingly for global managers (e.g., Game Managers).
* Unity NGO: Used for Local Multiplayer.
* DoTween (pro): Used for simple animations & tweens (e.g., UI Animations).

## Table of Contents

### Multiplayer Networking Features
- [Connection Manager](#connection-manager)
- [UI Manager](#ui-manager)
- [QRCode Scanner](#qrcode-scanner)
- [QRCode Generator](#qrcode-generator)

### Camera Features
- [Player Network Setup](#player-network-setup)
- [Player Camera Manager](#player-camera-manager)
- [Wall Occlusion](#wall-occlusion)

### Item Features
- [Item System](#item-system)
  - [Save System](#save-system)
  - [ItemSO (ScriptableObject)](#itemso-scriptableobject)
  - [Item Spawner](#item-spawner)
  - [Inventory System](#inventory-system)
  - [Item Collection](#item-collection)
  - [Item Pickup](#item-pickup)

### Points System
- [Level Stars](#level-stars)

### Game Timer
- [Game Timer](#game-timer)
- [Day & Night Cycle](#day-and-night-cycle)

### Player Features
- [Player Controller](#player-controller)
- [Player Animation Controller](#player-animation-controller)

### Misc Features
- [Reset Zone](#reset-zone)
- [Quit Game](#quit-game)
- [Check First Pickup](#check-first-pickup)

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

```mermaid
flowchart TD
    A([Start]) --> B{UNITY_EDITOR?}
    B -- Yes --> C{Tag == Host?}
    C -- Yes --> D[StartHost]
    C -- No --> E[StartClient mode\nbegin ScanQRLoop]
    B -- No --> F{HOST_BUILD?}
    F -- Yes --> G[StartHost]
    F -- No --> H[StartClient mode\nbegin ScanQRLoop]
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

---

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

---

## ItemSO (ScriptableObject)

**Script:** `ItemSO.cs`  
**Type:** `ScriptableObject`  
**Menu path:** `Assets > Create > ScriptableObjects > Items`

`ItemSO` is a data container for a single item type. Create one asset per item type in the Project window and populate its fields. The `ItemSpawner` holds a list of these assets. Each `ItemSO` contains an `ItemData` instance holding the item's runtime values.

### Fields

| Field | Type | Description |
|---|---|---|
| `Rarity` | `Rarity` (enum) | The item's rarity tier |
| `Prefab` | `GameObject` | The networked prefab to instantiate in the world |
| `Value` | `float` | Monetary or score value of the item |
| `Weight` | `float` | Item weight (used for inventory constraints) |
| `Name` | `string` | Display name |

---

## Item Spawner

**Script:** `ItemSpawner.cs`
**Component type:** `MonoBehaviour`
**Attach to:** A manager GameObject in the gameplay scene
**Authority:** Server-only

`ItemSpawner` populates the world with networked item objects at game start and on round reset. It runs only on the server/host. Spawning respects per-rarity caps defined by `RaritySpawnRule` — once a rarity's cap is reached, no more items of that tier are placed even if spawn points remain.

### Serializable Types

#### `RaritySpawnRule`

Maps a rarity tier to a maximum spawn count for that tier per round.

| Field | Type | Description |
|---|---|---|
| `Rarity` | `Rarity` | The rarity tier this rule applies to |
| `MaxCount` | `int` | Maximum number of items of this rarity that may spawn |

### Inspector Fields

| Field | Type | Description |
|---|---|---|
| `_spawnPoints` | `GameObject[]` | World positions where items may spawn |
| `_itemLayer` | `LayerMask` | Layer used to detect already-present items |
| `_groundLayer` | `LayerMask` | Layer used to raycast for ground surface |
| `_rarityRules` | `RaritySpawnRule[]` | Per-rarity spawn caps |
| `AvailableItems` | `List<ItemSO>` | Pool of item types to choose from randomly |

### Spawn Logic

```mermaid
flowchart TD
    A([SpawnItems called]) --> B[Build spawnedCounts and maxCounts from rarityRules]
    B --> C[Next spawn point]
    C --> D{Affordable items left?}
    D -- No --> E([Stop])
    D -- Yes --> F{Item already at spawn point?}
    F -- Yes --> C
    F -- No --> G[Pick random item from affordable list]
    G --> H{Ground raycast hit?}
    H -- No --> C
    H -- Yes --> I[Instantiate prefab at hit point]
    I --> J[NetworkObject.Spawn]
    J --> K[Adjust Y by collider half height]
    K --> L[Increment counters]
    L --> C
```

The Y-position adjustment uses `item.Collider.bounds.extents.y`, so the item rests on the ground rather than clipping into it.

### Methods

#### `Initialize()`

Calls `ResetItems()` then `SpawnItems()`. Called automatically on `Start()` and can be called externally from a reset button to restart the round.

#### `ResetItems()`

Finds all `Item` objects in the scene, despawns and destroys each one, then resets `_currentItems` to zero. Only runs on the server.

### Server Authority

`SpawnItems()`, `ResetItems()`, and `Initialize()` all return early if `NetworkManager.Singleton.IsServer` is `false`. This ensures item state is only ever driven by the server.

## Inventory System

**Script:** `InventoryData.cs`  
**Type:** Plain C# singleton  
**Authority:** Host-only

`InventoryData` is a runtime inventory that organizes collected items by their `Rarity` tier. It is a plain C# singleton (not a `MonoBehaviour`) and lives entirely on the host, consistent with the project's controller-client architecture where clients send input only.

The inventory is pre-populated with a list for every `Rarity` value at construction, so lookups never require a key existence check on the caller's side.

### Properties

| Property | Type | Description |
|---|---|---|
| `Instance` | `InventoryData` | Global singleton accessor. Creates the instance on first access. |
| `ItemsByRarity` | `Dictionary<Rarity, List<ItemData>>` | Read-only view of all items grouped by rarity tier. |

### Events

| Event | Fired when |
|---|---|
| `OnItemAdded` | An item is added via `AddItem()` or the inventory is reset via `ResetInventory()` |

### Methods

#### `AddItem(ItemData item)`

Adds an item to the list matching its `Rarity`. Fires `OnItemAdded` after insertion. Null items are silently ignored.

#### `RemoveItem(ItemData item)`

Removes a specific `ItemData` instance from its rarity bucket. No event is fired on removal.

#### `ResetInventory()`

Clears all items across every rarity tier and fires `OnItemAdded` to notify listeners of the state change. Call this as part of a round reset flow (e.g. alongside `ItemSpawner.ResetItems()`).

### Relationship to ItemSO

Each `ItemSO` contains an `ItemData` instance that holds the item's runtime values. `InventoryData` stores and organizes these `ItemData` instances — `ItemSO` remains the authoring-time asset.

### Notes

- `RemoveItem()` does not fire `OnItemAdded`. If UI or other systems need to react to removals, subscribe to a separate event or extend the class.
- The singleton is not destroyed between scenes. If a fresh inventory is needed on game restart, call `ResetInventory()` rather than relying on reinitialization.

---

## Item Collection

**Script:** `ItemCollection.cs`  
**Component type:** `MonoBehaviour`  
**Attach to:** Drop box trigger zone

`ItemCollection` represents a drop box that players deliver items to. When a pickup enters its trigger volume, the item is registered in `InventoryData` and a receipt-style `TextMeshProUGUI` display is updated. A DOTween animation plays on the collected object before it is disabled.

### Inspector Fields

| Field | Type | Description |
|---|---|---|
| `_inventoryText` | `TextMeshProUGUI` | Receipt display that lists all collected items grouped by rarity |
| `_collider` | `Collider` | Reference to the trigger collider on this GameObject |
| `_tween` | `DOTweenAnimation` | Default tween reference; overwritten at runtime by the collected item's own `DOTweenAnimation` |

### Behavior

```mermaid
flowchart TD
    A([OnTriggerEnter]) --> B{Layer == PickUp?}
    B -- No --> C([Return])
    B -- Yes --> D[Get ItemData from Item component]
    D --> E{ItemData is null?}
    E -- Yes --> C
    E -- No --> F[InventoryData.Instance.AddItem]
    F --> G[UpdateInventoryText]
    G --> H[Grab DOTweenAnimation from object]
    H --> I[StartCoroutine Tween\nplay anim, wait, disable GameObject]
    I --> J[Destroy Item component]
```

Destruction and any further cleanup of the collected GameObject is handled externally.

### Methods

#### `UpdateInventoryText()`

Rebuilds the receipt text from scratch using `InventoryData.Instance.ItemsByRarity`, sorted by rarity tier in ascending enum order. Empty tiers are skipped. Each tier is rendered as a bold header followed by its item names. Text accumulates across all drops into the box for the duration of the round.

#### `Tween()` (coroutine)

Plays the collected item's `DOTweenAnimation`, waits for its duration, then disables the item's GameObject.

### Setup

1. Create a trigger collider on the drop box GameObject.
2. Attach `ItemCollection` and wire `_inventoryText` to a `TextMeshProUGUI` component.
3. Ensure pickup objects are on the `PickUp` layer and have both an `Item` component and a `DOTweenAnimation` component.

---

## Item Pickup

**Script:** `ItemPickUp.cs`  
**Component type:** `NetworkBehaviour`  
**Attach to:** Player prefab

`ItemPickUp` handles the full lifecycle of picking up, holding, and releasing or throwing networked items. Input and highlight logic run client-side on the owner; physics and item state changes are server-authoritative via ServerRpcs.

### Inspector Fields

| Field | Type | Description |
|---|---|---|
| `_onGrab` | `UnityEvent` | Fired when an item is picked up. Typically wired to `PlayerAnimationController.SetGrab(true)` |
| `_onRelease` | `UnityEvent` | Fired when an item is released. Typically wired to `PlayerAnimationController.SetGrab(false)` |
| `_inputActions` | `InputActionAsset` | Input asset containing the `PickUp` action |
| `_pickUpPoint` | `Transform` | The point the held item is snapped to each `FixedUpdate` |
| `_pickUpLayer` | `LayerMask` | Layer to scan for pickup candidates |
| `_highlightMaterial` | `Material` | Material appended to the closest item's renderer as a highlight |
| `_throwForce` | `float` | Impulse force applied when throwing |
| `_throwHoldTime` | `float` | Minimum hold duration in seconds to trigger a throw instead of a drop |
| `_pickUpRange` | `float` | Radius of the overlap sphere used for detection |
| `_pickUpOffset` | `float` | Forward offset of the overlap sphere center, preventing detection inside the player's own collider |

### Network State

| Variable | Type | Description |
|---|---|---|
| `_isHolding` | `NetworkVariable<bool>` | Server-write, everyone-read. Tracks whether this player is currently holding an item |

### State Machine

`ItemPickUp` uses a simple three-state machine to prevent input conflicts between pick up and release.

```
Empty
 └── interact pressed -> TryPickUpServerRpc() -> WaitingForRelease

WaitingForRelease
 └── interact released -> Holding

Holding
 ├── interact held    -> accumulate _holdTime
 └── interact released -> ReleaseItemServerRpc(_holdTime >= _throwHoldTime ? _holdTime : 0f) -> Empty
```

The `WaitingForRelease` state exists to prevent an immediate release being registered if the player holds the button down after picking up.

### Highlight System

`UpdateHighlight()` runs every `Update` for all clients. It casts an `OverlapSphere` offset forward from the player by `_pickUpOffset` and finds the closest `NetworkObject` on `_pickUpLayer` that is not the currently held item. The highlight material is appended to the closest renderer's materials array without replacing the originals. When the closest target changes, the previous renderer is restored before the new one is highlighted.

### Server Methods

#### `TryPickUpServerRpc()`

Runs the same overlap sphere as the highlight system on the server to find the closest valid item. Sets it as `_heldItem`, flags `_isHolding`, disables its collider, zeroes its velocity, and sets its `Rigidbody` to kinematic. Position is then locked to `_pickUpPoint` every `FixedUpdate`.

#### `ReleaseItemServerRpc(float holdTime)`

Re-enables physics on the held item and clears `_heldItem`. If `holdTime >= _throwHoldTime`, an impulse force is applied in the player's forward direction. Both RPCs use `RequireOwnership = false` so the server can process them regardless of which client owns the player object.

### Setup

1. Attach `ItemPickUp` to the player prefab alongside a `NetworkObject`.
2. Create a `Transform` child as the hold point and wire it to `_pickUpPoint`.
3. Assign an `InputActionAsset` with a `PickUp` action.
4. Wire `_onGrab` and `_onRelease` to `PlayerAnimationController.SetGrab()`.
5. Ensure pickup items are on the layer assigned to `_pickUpLayer` and have a `NetworkObject`, `Rigidbody`, and `Collider`.

---

## Level Stars

**Script:** `LevelStars.cs`  
**Component type:** `MonoBehaviour`  
**Attach to:** Host-side HUD GameObject

`LevelStars` is a screen-space UI system that visualizes player performance as a three-star rating. Stars fill progressively based on a configurable point total derived from collected items and their rarity. It subscribes to `InventoryData.OnItemAdded` and updates automatically whenever the inventory changes.

### Serializable Types

#### `RarityStarPoints`

A simple data container pairing a `Rarity` tier to an integer point value. Populate `_rarityStarPointsArray` with one entry per rarity tier.

| Field | Type | Description |
|---|---|---|
| `rarity` | `Rarity` | The rarity tier |
| `starPoints` | `int` | Points awarded per item of this rarity |

### Inspector Fields

| Field | Type | Description |
|---|---|---|
| `_rarityStarPointsArray` | `RarityStarPoints[]` | Maps each rarity to its point value |
| `_stars` | `Image[]` | The three star UI images, filled using Unity's built-in image fill |
| `_pointsForStar1` | `int` | Cumulative points required to fill the first star |
| `_pointsForStar2` | `int` | Cumulative points required to fill the second star |
| `_pointsForStar3` | `int` | Cumulative points required to fill the third star |
| `_fillDuration` | `float` | Base duration of the fill animation per star |
| `_delayBetweenStars` | `float` | Pause between sequential star animations |
| `_fillEase` | `Ease` | DOTween ease applied to fill animations |

### Behavior

On `OnEnable`, `LevelStars` subscribes to `InventoryData.OnItemAdded` and immediately calls `UpdateStars()` to sync with the current inventory state. On `OnDisable` it unsubscribes and kills any running DOTween sequence to prevent animation artifacts.

```
OnItemAdded ->  UpdateStars()
                 ├── GetTotalStarPoints()  -> sum (itemCount * rarityPoints) per tier
                 ├── AnimateStarVisuals()  -> DOTween sequence fills stars sequentially
                 └── CheckIfReachedThreeStars() -> sets _hasReachedThreeStars flag
```

### Star Fill Calculation

Points are accumulated cumulatively across stars. Each star's fill is calculated as the player's progress within that star's point band, clamped to 0-1. Stars only begin filling once the previous star is complete.

Fill animation duration scales proportionally with `Mathf.Abs(target - current)`, so stars that need to travel further animate longer, giving a natural feel to large point jumps.

### `ResetStars()`

Clears `_hasReachedThreeStars` and sets all star fill amounts to `0f` immediately without animation. Typically called alongside `InventoryData.ResetInventory()` at the start of a new round.

### Three Star Hook

When all three stars reach full fill, `_hasReachedThreeStars` is set to `true`. This flag is a designated hook for future behavior such as unlocks or sound effects.

### Setup

1. Create three `Image` components in the host HUD with **Image Type** set to **Filled**.
2. Attach `LevelStars` and wire the `_stars` array and `_rarityStarPointsArray`.
3. Tune `_pointsForStar1/2/3` and rarity point values to match your scoring goals.
4. Call `ResetStars()` alongside `InventoryData.ResetInventory()` on round reset.

---

## Game Timer

**Script:** `GameTimer.cs`  
**Component type:** `MonoBehaviour`  
**Attach to:** A host-side manager GameObject alongside `DayNightCycle`  
**Requires:** `DayNightCycle`

`GameTimer` runs a countdown that drives both a host-side hourglass UI and the `DayNightCycle`. When the timer expires, `OnGameLost` fires. The first item pickup acts as a start trigger, beginning the timer and cycle simultaneously.

### Inspector Fields

| Field | Type | Description |
|---|---|---|
| `_hourglassImage` | `Image` | Host-side HUD image filled inversely with remaining time |
| `_totalTime` | `float` | Total round duration in seconds (default: `20`) |
| `OnGameLost` | `UnityEvent` | Fired when the timer reaches zero. Typically wired to a game over screen displaying the final score |

### Behavior

```
StartTimerAndCycle()        <- called on first item pickup
 └── ResetTimer()
      └── StartCycleIEnumerator()
           ├── _timeRemaining -= deltaTime each frame
           ├── UpdateHourglass() -> fillAmount = remaining / total
           ├── DayNightCycle.ApplyCycle(1 - remaining / total)
           └── _timeRemaining <= 0 -> TriggerGameOver() -> OnGameLost
```

The hourglass fills from full to empty as time runs out. The day/night cycle progresses from `t = 0` (start of day) to `t = 1` (end of day) in sync with the timer.

### Methods

#### `StartTimerAndCycle()`

Resets the timer and starts the coroutine. Wire this to the first item pickup event to use it as a round start trigger.

#### `ResetTimer()`

Resets `_timeRemaining` to `_totalTime` and clears `_isGameOver`. Called as part of a round reset flow alongside `InventoryData.ResetInventory()` and `LevelStars.ResetStars()`.

### Setup

1. Attach `GameTimer` to a GameObject in the gameplay scene. `DayNightCycle` will be required automatically.
2. Wire `OnGameLost` to the game over screen.
3. Call `StartTimerAndCycle()` from the first item pickup event.
4. Tune `_totalTime` to match the intended round length.

---

## Day and Night Cycle

**Script:** `DayNightCycle.cs`  
**Component type:** `MonoBehaviour`  
**Attach to:** Directional light GameObject  
**Requires:** `Light`

`DayNightCycle` controls sun rotation, sun color, sun intensity, and ambient light based on a normalized time value `t` driven by `GameTimer`. All visual curves and gradients have sensible built-in defaults that are applied at runtime if none are configured in the Inspector.

### Inspector Fields

| Field | Type | Description |
|---|---|---|
| `_sunColor` | `Gradient` | Sun light color across the day cycle |
| `_sunIntensity` | `AnimationCurve` | Sun light intensity across the day cycle |
| `_ambientColor` | `Gradient` | Scene ambient light color across the day cycle |

### `ApplyCycle(float t)`

The sole public method, called every frame by `GameTimer`. `t` ranges from `0` to `1`.

| t | Time of day |
|---|---|
| `0.00` | Midnight |
| `0.25` | Sunrise |
| `0.50` | Noon |
| `0.75` | Sunset |
| `1.00` | Midnight |

Each call rotates the sun, evaluates the color and intensity gradients, updates `RenderSettings.ambientLight`, and calls `DynamicGI.UpdateEnvironment()`. This is acceptable for simple scenes.

### Default Values

If any gradient or curve is left unconfigured in the Inspector, `InitializeDefaults()` fills it at `Awake` with built-in values covering a full day arc from deep night through warm sunrise, bright noon, and orange sunset back to night.

### Setup

1. Attach `DayNightCycle` to your scene's Directional Light.
2. Optionally configure `_sunColor`, `_sunIntensity`, and `_ambientColor` in the Inspector. Defaults are applied automatically if left empty.
3. `GameTimer` drives `ApplyCycle()` automatically - no additional wiring needed.

---

## Player Controller

**Script:** `PlayerController.cs`  
**Component type:** `NetworkBehaviour`  
**Attach to:** Player prefab

`PlayerController` handles player movement and rotation. Input is received on the owning client and forwarded to the server via a ServerRpc. All physics are applied server-side using `Rigidbody.MovePosition` and `MoveRotation`. The resulting `MoveDirection` is exposed as a `NetworkVariable` for other systems such as `PlayerCameraManager` to consume.

### Inspector Fields

| Field | Type | Description |
|---|---|---|
| `StartMove` | `UnityEvent` | Fired when the player starts moving. Typically wired to `PlayerAnimationController.SetWalk(true)` |
| `stopMove` | `UnityEvent` | Fired when the player stops moving. Typically wired to `PlayerAnimationController.SetWalk(false)` |
| `_rb` | `Rigidbody` | The player's Rigidbody, used for physics-based movement |

### Network State

| Variable | Type | Description |
|---|---|---|
| `MoveDirection` | `NetworkVariable<Vector3>` | Server-write, everyone-read. The current smoothed movement direction, consumed by systems such as `PlayerCameraManager` |

### Public Fields

| Field | Type | Description |
|---|---|---|
| `Speed` | `float` | Movement speed in units per second |
| `RotationSpeed` | `float` | Rotation interpolation speed |
| `InputSmoothing` | `float` | Lerp factor (0-1) applied to raw input each `FixedUpdate`. Lower values feel smoother but more sluggish |

### Input Flow

```
OnMove() [owner client]
 └── SendMoveServerRpc(input)
      └── _move = input [server]
           └── FixedUpdate -> Lerp -> MovePlayer() [server]
```

`OnMove` is wired manually to the Input System and guards against non-owners via `IsOwner`. The ServerRpc uses `RequireOwnership = false` to ensure the server accepts the input regardless of ownership configuration.

### Movement

Every `FixedUpdate` on the server, raw input `_move` is smoothed toward via `Vector2.Lerp` using `InputSmoothing`. The smoothed value drives both `MovePosition` and a `Slerp` rotation toward the movement direction. A `sqrMagnitude` threshold of `0.001f` snaps near-zero input to zero, preventing drift.

`StartMove` and `stopMove` events are fired on transitions between moving and idle states using a `_wasMovingLastFrame` flag, avoiding per-frame event spam.

### Setup

1. Attach `PlayerController` to the player prefab alongside a `NetworkObject` and `Rigidbody`.
2. Wire `StartMove` and `stopMove` to `PlayerAnimationController.SetWalk()`.
3. Connect `OnMove` to the Input System's move action callback manually.

---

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

---

## Check First Pickup

**Script:** `CheckFirstPickup.cs`  
**Component type:** `MonoBehaviour`  
**Attach to:** A host-side manager GameObject

`CheckFirstPickup` detects when the first item is picked up and fires a `UnityEvent` in response. It does this by polling all `Item` colliders each frame and checking whether any have been disabled - which happens in `ItemPickUp.SetHeldState()` when an item is grabbed. Once triggered it disables itself to prevent repeat calls.

### Inspector Fields

| Field | Type | Description |
|---|---|---|
| `_onFirstPickUp` | `UnityEvent` | Fired once when the first item is picked up. Typically wired to `GameTimer.StartTimerAndCycle()` |

### Behavior

```
Start()
 └── FindObjectsByType<Item>() -> cache all item Colliders

Update()
 └── For each collider:
      ├── collider.enabled == true -> skip
      └── collider.enabled == false -> _onFirstPickUp.Invoke(), disable self
```

### Known Limitations

- Items spawned after `Start()` are not tracked. This is handled by setting `CheckFirstPickup` low in the Script Execution Order so `ItemSpawner` has completed before the collider list is built.
- Collider state is used as a proxy for pickup state rather than a direct event. This is a known workaround implemented under time constraints.

### Setup

1. Attach `CheckFirstPickup` to a host-side manager GameObject.
2. Wire `_onFirstPickUp` to `GameTimer.StartTimerAndCycle()`.
3. In **Edit > Project Settings > Script Execution Order**, ensure `CheckFirstPickup` runs after `ItemSpawner`.
