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

## Table of Contents

### Item Features
- **[Save System](#save-system)**
- **[ItemSO (ScriptableObject)](#itemso-scriptableobject)**
- **[Item Spawner](#item-spawner)**
- **[Inventory System](#inventory-system)**
- **[Item Collection](#item-collection)**
- **[Item Interaction](#item-interaction)**

### Networking & Camera
- **[Connection Manager](#connection-manager)**
- **[Player Camera Manager & Network Setup](#player-camera-manager)**

### Player Features
- **[Player Controller](#player-controller)**
- **[Player Animation Controller](#player-animation-controller)**
	
### UI
- **[UI Manager](#ui-manager)**
- **[QR Code Scanner](#qr-code-scanner)**
- **[QR Code Generator](#qr-code-generator)**
- **[UI Slider](#ui-slider)**
- **[Billboard](#billboard)**
	
### Gameplay Mechanics
- **[Wall Occlusion](#wall-occlusion)**
- **[Day Night Cycle & Game Timer](#day-night-cycle-game-timer)**
- **[Alarm Mode & Light Flicker](#alarm-mode-light-flicker)**
- **[Level Stars](#level-stars)**
- **[Check First Pickup](#check-first-pickup)**
	
### QoL Features
- **[Restart Game](#restart-game)**
- **[ResetZone](#reset-zone)** 
- **[QuitGame](#quit-game)**

---

### Networking
All features related to the multiplayer aspect of the game, such as player connection & networked camera setup.

## Connection Manager
### Mechanic: Connection Manager

**Script:** `ConnectionManager.cs`
**Category:** `Networking`
**Dependencies:** `NetworkManager`, `UnityTransport`, `QRCodeGenerator`, `QRCodeScanner`, `UIManager`

---

### Overview
Bootstraps the multiplayer session. Determines at startup whether this build runs as host or client, then either starts an NGO host and displays a QR code, or begins scanning for one. Also handles approval of incoming connections and reconnection after disconnect.

---

### Key Fields

| Field | Type | Description |
|---|---|---|
| `_scanCoroutine` | `Coroutine` | Reference to the active QR scan loop |
| `_isScanning` | `bool` | Guards the scan loop from double-starting |
| `_isHost` | `bool` | Editor-only flag set from PlayMode tags |
| `_nextSpawnIndex` | `int` | Round-robins clients across spawn points |
| `spawnPoints` | `Transform[]` | Ordered list of player spawn positions |

---

![img](./resources/connection_manager_flowchart.svg)

---

### Core Logic
On enable, waits for `NetworkManager.Singleton` to exist, then calls `InitializeHostAndClient()`.
That method first reverts any existing session (despawn players -> shutdown NGO -> unsubscribe scanner). <br>
It then branches by build type: `HOST_BUILD` macro or editor Host tag -> `StartHost()`, otherwise -> `ScanQRLoop()`. <br>
The host encodes its LAN IP into a QR code; the client polls the camera on a fixed interval until a valid IP is decoded, then calls `StartClient(ip)`. 
Connection approval on the host side decodes the role string from the payload - any connection claiming `"host"` is silently rejected (approved but no player object).  <br>
Valid clients get a spawn point from the round-robin index. 
If the client disconnects, `OnClientDisconnected` returns the UI to menu state and restarts the scan loop.

---

### Networking Behaviour
- Host runs `ConnectionApprovalCallback`, owns spawn assignment.
- Client sets `ConnectionData` to `"client"` before connecting.
- `#if HOST_BUILD` / `#if UNITY_EDITOR` compile out the opposite branch entirely.
- Transport address set via `UnityTransport.SetConnectionData(ip, 7777)`.

---

### Events & Callbacks

| Event / Callback | Trigger | Listener |
|---|---|---|
| `QRCodeScanner.OnIPDecoded` | Valid QR decoded | `StartClient(ip)` |
| `NetworkManager.OnClientDisconnectCallback` | Client dropped | `OnClientDisconnected` |
| `ConnectionApprovalCallback` | New client connects | `ApprovalCheck` |

---

## UI Manager
### Mechanic: UI Manager

**Script:** `UIManager.cs`
**Category:** `UI`
**Dependencies:** `DOTween`

---

### Overview
Singleton that manages all UI panels for both host and client. Panels slide in and out using DOTween tweens. Only one client panel and one host panel can be visible at a time.

---

### Key Fields

| Field | Type | Description |
|---|---|---|
| `_activeClientPanel` | `GameObject` | Currently visible client panel |
| `_activeHostPanel` | `GameObject` | Currently visible host panel |
| `hiddenOffset` | `Vector2` | Off-screen position panels tween from/to |
| `slideDuration` | `float` | Tween duration in seconds |
| `slideEase` | `Ease` | DOTween ease type for transitions |

---

![img](./resources/uimanager_flowchart.svg)

---

### Core Logic
On `Start`, all panels are instantly moved to `hiddenOffset` and deactivated. Then the initial client and host states are applied. When `SetClientUIState` or `SetHostUIState` is called, it resolves the target panel from the enum, skips if it's already active, then slides out the previous panel. On slide-out complete, it slides in the next panel. `SlideIn` activates the GameObject, resets position to `hiddenOffset`, then tweens to `Vector2.zero`. `SlideOut` tweens to `hiddenOffset`, then deactivates on complete. All tweens use `SetUpdate(true)` to run during paused timescale.

---

### Events & Callbacks

| Event / Callback | Trigger | Listener |
|---|---|---|
| `SlideOut` OnComplete | Tween finishes | `SlideIn(next)` |
| `SetClientUIStateFromInt(int)` | UnityEvent (inspector) | Any UnityEvent caller |

---

## QR Code Scanner
### Mechanic: QR Code Scanner

**Script:** `QRCodeScanner.cs`
**Category:** `Networking` / `Input`
**Dependencies:** `ZXing`, `UIManager`, `WebCamTexture`

---

### Overview
Handles camera permission, device setup, and per-interval QR code scanning on the client. Fires an event with the decoded IP address when a valid QR is found.

---

### Key Fields

| Field | Type | Description |
|---|---|---|
| `OnIPDecoded` | `Action<string>` | Fired when a valid IPv4 is decoded |
| `_camTexture` | `WebCamTexture` | Live camera feed |
| `_isCamAvailable` | `bool` | Guards scan and render paths |
| `scanInterval` | `float` | Seconds between scan attempts |
| `decodedIPAddress` | `string` | Last successfully decoded IP |

---

![img](./resources/qrcodescanner_flowchart.svg)

---

### Core Logic
On `Start` (client builds only), requests camera permission via coroutine. If denied, switches UI to `ManualConnection`. If granted, polls `WebCamTexture.devices` every 0.5s up to 5 seconds. On timeout with no device, also falls back to `ManualConnection`. Once set up, prefers the first rear-facing camera at 1080p/30fps. `Update` keeps the `RawImage` aspect ratio and rotation synced to the live feed. `Scan()` is called externally by `ConnectionManager`'s coroutine - it decodes a frame with ZXing, validates the result as a proper IPv4, and fires `OnIPDecoded` which hands the IP to `StartClient`.

---

### Events & Callbacks

| Event / Callback | Trigger | Listener |
|---|---|---|
| `OnIPDecoded` | Valid IP decoded | `ConnectionManager.StartClient` |

---

## QR Code Generator
### Mechanic: QR Code Generator

**Script:** `QRCodeGenerator.cs`
**Category:** `Networking` / `UI`
**Dependencies:** `ZXing`, `RawImage`, `TextMeshProUGUI`

---

### Overview
Encodes the host's local IP address into a 256×256 QR code texture and displays it on a `RawImage` for clients to scan.

---

### Key Fields

| Field | Type | Description |
|---|---|---|
| `_storeEncodedTexture` | `Texture2D` | Reused 256×256 texture for QR output |
| `rawImageReceiver` | `RawImage` | UI element displaying the QR code |
| `IPText` | `TextMeshProUGUI` | Displays the raw IP string alongside QR |

---

![img](./resources/qrcodegenerator_flowchart.svg)

---

### Core Logic
On `Start`, allocates a 256×256 `Texture2D`. When `GenerateQRCode(ip)` is called, it passes the IP to `EncodeTextToQRCode`, which falls back to `"0.0.0.0"` if empty. ZXing's `BarcodeWriter` encodes the string into a `Color32[]` pixel array. That array is written into the texture via `SetPixels32` and applied. The texture is then assigned to the `RawImage`. The IP string is also displayed as text.

---

## UI Slider
### Mechanic: UI Slider

**Script:** `UISlider.cs`
**Category:** `UI`
**Dependencies:** `DOTween`

---

### Overview
Lightweight DOTween utility for sliding any RectTransform between a hidden and visible anchored position. Used for individual panels that manage their own slide state.

---

### Key Fields

| Field | Type | Description |
|---|---|---|
| `hiddenPosition` | `Vector2` | Off-screen anchored position |
| `visiblePosition` | `Vector2` | On-screen anchored position |
| `_isVisible` | `bool` | Tracks current visible state |

---

![img](./resources/uislider.gif)

---

### Core Logic
On `Awake`, sets `anchoredPosition` to `hiddenPosition`. `SlideIn` tweens to `visiblePosition`, `SlideOut` tweens to `hiddenPosition`. `Toggle` checks `_isVisible` and calls the appropriate method. All tweens use `SetUpdate(true)`.

---

## Player Camera Manager
### Mechanic: Player Camera Manager

**Scripts:** `PlayerCameraManager.cs`, `PlayerNetworkSetup.cs`
**Category:** `Gameplay` / `Networking`
**Dependencies:** `CinemachineTargetGroup`, `NetworkBehaviour`

---

### Overview
Singleton that tracks all active player transforms in a Cinemachine target group, keeping the camera framed around all players at once.

---

### Key Fields

| Field | Type | Description |
|---|---|---|
| `targetGroup` | `CinemachineTargetGroup` | Cinemachine group that frames all players |

---

![img](./resources/playercameramanager_flowchart.svg)

---

### Core Logic
`PlayerCameraManager` is a singleton. When a player spawns, `PlayerNetworkSetup.OnNetworkSpawn` calls `RegisterPlayer(transform)`, adding the player's transform to the `CinemachineTargetGroup` with weight 1 and radius 2. Cinemachine automatically adjusts the framing to include all members. On despawn, `UnregisterPlayer` removes the transform and the camera reframes to the remaining players.

---

### Networking Behaviour
- `PlayerNetworkSetup` extends `NetworkBehaviour`. It runs on all clients.
- Camera framing is local; no sync needed.

---

## Billboard
### Mechanic: Billboard

**Script:** `Billboard.cs`
**Category:** `Gameplay`
**Dependencies:** `Camera.main`

---

### Overview
Makes any GameObject face the main camera every frame. Used for world-space UI or sprites that should always be visible regardless of camera angle.

---

### Core Logic
Every frame, calls `transform.LookAt(Camera.main.transform.position, Vector3.up)` to face the main camera.

---

## Alarm Mode & Light Flicker
### Mechanic: Alarm Mode + Light Flicker

**Scripts:** `AlarmMode.cs`, `LightFlicker.cs`
**Category:** `Gameplay`
**Dependencies:** `Light`, `LightFlicker`

---

### Overview
Switches scene lights to a red flickering alarm state and restores them cleanly on deactivation. Preserves pre-existing `LightFlicker` settings where applicable.

---

### Key Fields

| Field | Type | Description |
|---|---|---|
| `_lights` | `List<Light>` | Lights that flicker red in alarm mode |
| `_staticAlarmLights` | `List<Light>` | Lights that turn red but don't flicker |
| `_originalStates` | `Dictionary<Light, LightData>` | Snapshot of pre-alarm state |

---

![img](./resources/alarmmode_flowchart.svg)

---

### Core Logic
On `Awake`, saves color, intensity, enabled state, and any existing `LightFlicker` settings for every registered light. `ActivateAlarmMode` adds a `LightFlicker` component if missing (or reuses the existing one), sets flicker speed to 10 and min intensity to 5, and sets light color to red. Static alarm lights are simply enabled and set to red. `DeactivateAlarmMode` restores each light to its saved state - if it originally had no `LightFlicker`, the component is destroyed; if it did, its parameters are restored.

`LightFlicker.Update` drives intensity via `Mathf.Sin(Time.time × speed)`, mapped to the `[minIntensity, maxIntensity]` range.

---

## Wall Occlusion
### Mechanic: Player Wall Occlusion

**Script:** `PlayerWallOcclusion.cs`
**Category:** `Gameplay` / `Networking`
**Dependencies:** `NetworkBehaviour`, `Camera.main`

---

### Overview
Fades out wall renderers that are occluding the line of sight between the camera and the player. Uses multi-sample raycasting and smooth alpha transitions per material.

---

### Key Fields

| Field | Type | Description |
|---|---|---|
| `_wallLayer` | `LayerMask` | Layers considered occluding walls |
| `_fadeAlpha` | `float` | Target alpha when faded out |
| `_fadeSpeed` | `float` | `MoveTowards` speed per second |
| `_playerHeight` | `float` | Total height range for ray samples |
| `_heightSamples` | `int` | Number of rays cast per frame |
| `_rendererStates` | `Dictionary<Renderer, bool>` | True = currently occluding |
| `_currentFrameHits` | `HashSet<Renderer>` | Renderers hit this frame |

---

![img](./resources/playerwаllocclusion_flowchart.svg)

---

### Core Logic
In `LateUpdate`, casts `_heightSamples` rays from camera to evenly spaced points along the player's height. Any renderer on a wall object that intersects these rays is added to `_currentFrameHits`. Then the full `_rendererStates` dictionary is iterated: renderers present in current hits are faded out (material switched to transparent, alpha lerped toward `_fadeAlpha`); renderers absent are faded back in. Once alpha reaches 1, the material is restored to opaque mode and the renderer is removed from tracking. On `OnNetworkDespawn`, all tracked renderers are instantly restored to opaque and the dictionary is cleared.

---

### Networking Behaviour
- Runs on all clients (no host-only guard), but uses `Camera.main` so it naturally does nothing on a headless host.
- No RPCs or NetworkVariables - purely local visual effect.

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
##### Mechanic: Item Spawner

**Script:** `ItemSpawner.cs`
**Category:** `Gameplay` / `Networking`
**Dependencies:** `NetworkManager`, `NetworkObject`, `ItemSO`, `Item`

---

##### Overview
Server-only system that resets and respawns items across the map at defined spawn points, respecting per-rarity count caps and ground-flush placement.

---

##### Key Fields

| Field | Type | Description |
|---|---|---|
| `_spawnPoints` | `GameObject[]` | World positions to attempt spawns at |
| `_rarityRules` | `RaritySpawnRule[]` | Max count per rarity tier |
| `AvailableItems` | `List<ItemSO>` | Pool of spawnable item definitions |
| `_currentItems` | `int` | Running count of spawned items |

---

![img](./resources/itemspawner_flowchart.svg)

---

##### Core Logic
Server-only. `Initialize` calls `ResetItems` then `SpawnItems`. `ResetItems` finds all `Item` components in the scene, despawns their `NetworkObject`, and destroys them. `SpawnItems` iterates spawn points, skips any with an existing item in range (OverlapSphere), picks a random affordable item within rarity caps, raycasts down to find the ground, instantiates and network-spawns the prefab, then adjusts Y by the collider's half-height so it sits flush on the surface.

---

##### Networking Behaviour
- All logic guarded by `NetworkManager.Singleton.IsServer`.
- Items are spawned as `NetworkObject`s and visible to all clients.

---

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

## Item Interaction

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

<img alt="image" src="https://github.com/user-attachments/assets/a6d13817-8c85-4268-bb1a-1ee689907539" />

The `WaitingForRelease` state exists to prevent an immediate release being registered if the player holds the button down after picking up.

### Highlight System

`UpdateHighlight()` runs every `Update` for all clients. It casts an `OverlapSphere` offset forward from the player by `_pickUpOffset` and finds the closest `NetworkObject` on `_pickUpLayer` that is not the currently held item. The highlight material is appended to the closest renderer's materials array without replacing the originals. When the closest target changes, the previous renderer is restored before the new one is highlighted.

![img](./resources/highlightsystem-visualsheet.png)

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

<img alt="image" src="https://github.com/user-attachments/assets/f957a82b-a91a-496b-b031-3a4a10cabb36" />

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

## Day Night Cycle & Game Timer
### Mechanic: Day Night Cycle + Game Timer

**Scripts:** `DayNightCycle.cs`, `GameTimer.cs`
**Category:** `Gameplay`
**Dependencies:** `Light`, `RenderSettings`, `DynamicGI`, `UnityEvent`

---

### Overview
`GameTimer` counts down the match duration and drives `DayNightCycle` each frame. The sky transitions from midnight to noon and back as the game progresses. When time runs out, `OnGameLost` is fired.

---

### Key Fields

| Field | Type | Description |
|---|---|---|
| `_totalTime` | `float` | Match duration in seconds |
| `_timeRemaining` | `float` | Countdown value |
| `_hourglassImage` | `Image` | Fill-based timer display |
| `OnGameLost` | `UnityEvent` | Fired when timer reaches zero |
| `_sunColor` | `Gradient` | Sun color across the day cycle |
| `_sunIntensity` | `AnimationCurve` | Sun intensity curve |
| `_ambientColor` | `Gradient` | Ambient light color across the cycle |

---

![img](./resources/daynightcycle_gametimer_flowchart.svg)

---

### Core Logic
`GameTimer.StartTimerAndCycle` resets and starts a coroutine that decrements `_timeRemaining` each frame. It normalizes elapsed time to a 0–1 value and passes it to `DayNightCycle.ApplyCycle(t)`. That method maps `t` to a shifted value so midnight is at 0, noon at 0.5 - then rotates the directional light, evaluates sun color and intensity from their curves, and updates `RenderSettings.ambientLight`. When `_timeRemaining` hits zero, `OnGameLost` fires. The hourglass `fillAmount` is updated each frame via `InverseLerp`.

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

<img alt="image" src="https://github.com/user-attachments/assets/67213757-bf84-49c5-bd92-8b42ea715eab" />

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

<img alt="image" src="https://github.com/user-attachments/assets/2c7cacd3-a0ee-49d5-9f96-1c27abf17432" />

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

<img alt="image" src="https://github.com/user-attachments/assets/9317a24a-8089-4332-848c-c7499c853c77" />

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

## Restart Game
### Mechanic: Restart Game

**Script:** `RestartGame.cs`
**Category:** `Networking` / `Manager`
**Dependencies:** `NetworkManager`, `ConnectionManager`, `ItemSpawner`, `ItemCollection`, `InventoryData`

---

### Overview
Fully tears down the active multiplayer session and rebuilds it from scratch - despawning players, shutting down NGO, reinitializing connection, resetting items and inventory.

---

### Key Fields

| Field | Type | Description |
|---|---|---|
| `connectionManager` | `ConnectionManager` | Reinitializes the session |
| `itemSpawner` | `ItemSpawner` | Resets and respawns items |
| `itemCollection` | `ItemCollection` | Refreshes inventory display |
| `_onGameReset` | `UnityEvent` | Fired after full reset completes |

---

![img](./resources/restartgame_flowchart.svg)

---

### Core Logic
`RestartGameScene` starts a coroutine. On the server, all player `NetworkObject`s are despawned. Then `NetworkManager.Shutdown()` is called and the coroutine waits until `!IsListening`. Once clean, `InitializeHostAndClient` is called and the coroutine waits until `IsServer` before resetting items, inventory, and firing `_onGameReset`.

---

### Networking Behaviour
- Player despawn is server-only.
- Shutdown and reinit affect all connected clients indirectly via `ConnectionManager`.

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

<img alt="image" src="https://github.com/user-attachments/assets/e8775d10-bae4-4d63-af99-6bf93d1a39f1" />

### Known Limitations

- Items spawned after `Start()` are not tracked. This is handled by setting `CheckFirstPickup` low in the Script Execution Order so `ItemSpawner` has completed before the collider list is built.
- Collider state is used as a proxy for pickup state rather than a direct event. This is a known workaround implemented under time constraints.

### Setup

1. Attach `CheckFirstPickup` to a host-side manager GameObject.
2. Wire `_onFirstPickUp` to `GameTimer.StartTimerAndCycle()`.
3. In **Edit > Project Settings > Script Execution Order**, ensure `CheckFirstPickup` runs after `ItemSpawner`.
