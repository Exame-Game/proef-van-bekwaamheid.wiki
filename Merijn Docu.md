# Merijn's Documentation

> This is the documentation of the features & mechanics I have made for the project *Buggler*.

## Feature & Mechanic List
* **[Networking](#networking)**
	* **[Connection Manager](#connection-manager)**
	* **[Player Camera Manager & Network Setup](#player-camera-manager)**
* **[UI](#ui)**
	* **[UI Manager](#ui-manager)**
	* **[QR Code Scanner](#qr-code-scanner)**
	* **[QR Code Generator](#qr-code-generator)**
	* **[UI Slider](#ui-slider)**
	* **[Billboard](#billboard)**
* **[Items](#items)**
	* **[Item Spawner](#item-spawner)**
* **[Gameplay Mechanics](#gameplay-mechanics)**
	* **[Wall Occlusion](#wall-occlusion)**
	* **[Day Night Cycle](#day-night-cycle)**
	* **[Game Timer](#game-timer)**
	* **[Day Night Cycle](#day-night-cycle)**
	* **[Alarm Mode](#alarm-mode)**
	* **[Light FLicker](#light-flicker)**
* **[QoL Features](#qol-features)**
	* **[Restart Game](#restart-game)**
	* **[ResetZone](#resetzone)** 
	* **[QuitGame](#quitgame)**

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

### Notes
- APIPA addresses (`169.254.x.x`) will be returned by `GetLocalIPAddress()` if Wi-Fi is not the primary adapter - ensure phone and PC are on the same network.
- `_nextSpawnIndex` is never reset between sessions; call `InitializeHostAndClient()` to reset it indirectly by restarting.
- Manual IP fallback exists via `clientIpInputField` + `StartClient()` overload.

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

### Core Logic
`PlayerCameraManager` is a singleton. When a player spawns, `PlayerNetworkSetup.OnNetworkSpawn` calls `RegisterPlayer(transform)`, adding the player's transform to the `CinemachineTargetGroup` with weight 1 and radius 2. Cinemachine automatically adjusts the framing to include all members. On despawn, `UnregisterPlayer` removes the transform and the camera reframes to the remaining players.

---

### Networking Behaviour
- `PlayerNetworkSetup` extends `NetworkBehaviour`. It runs on all clients.
- Camera framing is local; no sync needed.

---

### UI
All features related to the UI, such as the QR code system, full UI tweens, and billboards.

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

### Core Logic
On `Start`, all panels are instantly moved to `hiddenOffset` and deactivated. Then the initial client and host states are applied. When `SetClientUIState` or `SetHostUIState` is called, it resolves the target panel from the enum, skips if it's already active, then slides out the previous panel. On slide-out complete, it slides in the next panel. `SlideIn` activates the GameObject, resets position to `hiddenOffset`, then tweens to `Vector2.zero`. `SlideOut` tweens to `hiddenOffset`, then deactivates on complete. All tweens use `SetUpdate(true)` to run during paused timescale.

---

### Events & Callbacks

| Event / Callback | Trigger | Listener |
|---|---|---|
| `SlideOut` OnComplete | Tween finishes | `SlideIn(next)` |
| `SetClientUIStateFromInt(int)` | UnityEvent (inspector) | Any UnityEvent caller |

---

### Notes
- `SetHostUIState` is private - only callable internally. Use `SetHostUIStateFromInt` for UnityEvents.
- Panels must have a `RectTransform`; missing one will cause a null-ref in `SlideIn`/`SlideOut`.
- `DontDestroyOnLoad` is set - only one instance survives scene reloads.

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

### Core Logic
On `Start` (client builds only), requests camera permission via coroutine. If denied, switches UI to `ManualConnection`. If granted, polls `WebCamTexture.devices` every 0.5s up to 5 seconds. On timeout with no device, also falls back to `ManualConnection`. Once set up, prefers the first rear-facing camera at 1080p/30fps. `Update` keeps the `RawImage` aspect ratio and rotation synced to the live feed. `Scan()` is called externally by `ConnectionManager`'s coroutine - it decodes a frame with ZXing, validates the result as a proper IPv4, and fires `OnIPDecoded` which hands the IP to `StartClient`.

---

### Events & Callbacks

| Event / Callback | Trigger | Listener |
|---|---|---|
| `OnIPDecoded` | Valid IP decoded | `ConnectionManager.StartClient` |

---

### Notes
- `Scan()` silently returns if camera is not ready - safe to call repeatedly.
- Editor builds check PlayMode tags to skip camera setup on the host player.
- `ValidateIPv4` uses `byte.TryParse` on each octet - rejects APIPA and malformed strings equally.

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

### Core Logic
On `Start`, allocates a 256×256 `Texture2D`. When `GenerateQRCode(ip)` is called, it passes the IP to `EncodeTextToQRCode`, which falls back to `"0.0.0.0"` if empty. ZXing's `BarcodeWriter` encodes the string into a `Color32[]` pixel array. That array is written into the texture via `SetPixels32` and applied. The texture is then assigned to the `RawImage`. The IP string is also displayed as text.

---

### Notes
- Texture is reused across calls - no GC allocations after `Start`.
- Fallback `"0.0.0.0"` produces a scannable QR that will fail `ValidateIPv4` on the client side.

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

### Core Logic
On `Awake`, sets `anchoredPosition` to `hiddenPosition`. `SlideIn` tweens to `visiblePosition`, `SlideOut` tweens to `hiddenPosition`. `Toggle` checks `_isVisible` and calls the appropriate method. All tweens use `SetUpdate(true)`.

---

### Notes
- Unlike `UIManager`, positions are set in the inspector - more flexible but requires manual configuration per panel.
- No `SetActive` toggling - panel stays active, just off-screen when hidden.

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

### Notes
- `Camera.main` lookup every `Update` is a minor perf cost - consider caching if many billboards exist.

### Items
All features related to the items in the game, such as the base item spawning.

## Item Spawner

### Gameplay Mechanics
All features related to the visual gameplay mechanics, such as the day night cycle, game timer, and alarm mode.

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

### Core Logic
In `LateUpdate`, casts `_heightSamples` rays from camera to evenly spaced points along the player's height. Any renderer on a wall object that intersects these rays is added to `_currentFrameHits`. Then the full `_rendererStates` dictionary is iterated: renderers present in current hits are faded out (material switched to transparent, alpha lerped toward `_fadeAlpha`); renderers absent are faded back in. Once alpha reaches 1, the material is restored to opaque mode and the renderer is removed from tracking. On `OnNetworkDespawn`, all tracked renderers are instantly restored to opaque and the dictionary is cleared.

---

### Networking Behaviour
- Runs on all clients (no host-only guard), but uses `Camera.main` so it naturally does nothing on a headless host.
- No RPCs or NetworkVariables - purely local visual effect.

---

### Notes
- Material mode switching targets the Standard shader; URP Lit shader uses different property names.
- `r.materials` returns instances - changes are per-object and don't affect the shared material asset.
- Null-check on renderer before access prevents errors when walls are destroyed mid-game.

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

### Core Logic
`GameTimer.StartTimerAndCycle` resets and starts a coroutine that decrements `_timeRemaining` each frame. It normalizes elapsed time to a 0–1 value and passes it to `DayNightCycle.ApplyCycle(t)`. That method maps `t` to a shifted value so midnight is at 0, noon at 0.5 - then rotates the directional light, evaluates sun color and intensity from their curves, and updates `RenderSettings.ambientLight`. When `_timeRemaining` hits zero, `OnGameLost` fires. The hourglass `fillAmount` is updated each frame via `InverseLerp`.

---

### Notes
- `DynamicGI.UpdateEnvironment()` called every frame is expensive - consider throttling.
- Default curves are built in code if inspector fields are left empty - the game works out of the box.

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

### Core Logic
On `Awake`, saves color, intensity, enabled state, and any existing `LightFlicker` settings for every registered light. `ActivateAlarmMode` adds a `LightFlicker` component if missing (or reuses the existing one), sets flicker speed to 10 and min intensity to 5, and sets light color to red. Static alarm lights are simply enabled and set to red. `DeactivateAlarmMode` restores each light to its saved state - if it originally had no `LightFlicker`, the component is destroyed; if it did, its parameters are restored.

`LightFlicker.Update` drives intensity via `Mathf.Sin(Time.time × speed)`, mapped to the `[minIntensity, maxIntensity]` range.

---

### Notes
- `LightFlicker` is a standalone component - can be placed on any light independently of `AlarmMode`.
- `hadFlicker` flag ensures pre-existing flicker components survive deactivation.

### QoL Features
All features related to the quality of life of the game, such as restarting the game, resetting the zone, and quitting the game.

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

### Core Logic
`RestartGameScene` starts a coroutine. On the server, all player `NetworkObject`s are despawned. Then `NetworkManager.Shutdown()` is called and the coroutine waits until `!IsListening`. Once clean, `InitializeHostAndClient` is called and the coroutine waits until `IsServer` before resetting items, inventory, and firing `_onGameReset`.

---

### Networking Behaviour
- Player despawn is server-only.
- Shutdown and reinit affect all connected clients indirectly via `ConnectionManager`.

---

### Notes
- The wait for `IsServer` assumes this always runs on the host build. Client builds should never call `RestartGameScene`.

## ResetZone
### Mechanic: Reset Zone

**Script:** `ResetZone.cs`
**Category:** `Gameplay`

---

### Overview
Teleports or destroys objects that fall into the trigger volume. Items are destroyed; other objects are repositioned to a random grid position at height 10.

---

### Core Logic
On `OnTriggerEnter`, if the collider's layer is `PickUp`, the object is destroyed. Otherwise the object is teleported to a random (x,z) within 0–2 at y=10.

---

### Notes
- `Random.Range(0,3)` gives 0–2 inclusive. Adjust range to match actual level bounds.

---

## QuitGame
### Mechanic: Quit Game

**Script:** `QuitGame.cs`
**Category:** `Manager`

---

### Overview
Exits the application. Handles both editor and build contexts.

---

### Core Logic
`Quit()` calls `EditorApplication.isPlaying = false` in the editor and `Application.Quit()` in builds. Attach to a button's `OnClick` event.
