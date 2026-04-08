# 1. Save System

The `SaveSystem` is a static utility class that handles saving and loading any serializable class to a `.sav` file on disk. Data is serialized to JSON using Newtonsoft Json.NET and encrypted using AES-256 CBC before being written, so save files are not human-readable.

## Files

| File | Description |
|---|---|
| `SaveSystem.cs` | Core save/load logic with AES encryption |
| `SaveSystemTest.cs` | MonoBehaviour for testing in-editor |

## How It Works

1. The target object is serialized to a JSON string via `JsonConvert.SerializeObject`.
2. The JSON string is encrypted using AES-256 CBC. The key and IV are derived from two configurable strings using MD5 hashing, ensuring they are always the correct byte length regardless of input.
3. The encrypted result is Base64-encoded and written to a `.sav` file in `Application.persistentDataPath`.

Loading reverses this process: the file is read, Base64-decoded, decrypted, and deserialized back into the target type.

## Configuration

At the top of `SaveSystem.cs`, two constants control the encryption:

```csharp
private const string KEY = "your-32-char-key-here!!!!!!!!!!";
private const string IV  = "your-16-char-iv!";
```

These can be any string of any length — they are hashed internally to the correct AES key size. Change these before shipping. Anyone with these values can decrypt your save files.

## Usage

### 1. Mark your class as serializable

```csharp
using System;

[Serializable]
public class PlayerData
{
    public string playerName;
    public int    score;
    public float  health;
}
```

> `JsonUtility` requires the `[Serializable]` attribute. It does not support dictionaries, properties, or private fields without `[SerializeField]`.

### 2. Save

```csharp
PlayerData data = new PlayerData
{
    playerName = "Florian",
    score      = 999,
    health     = 100f
};

SaveSystem.Save<PlayerData>(data, "player");
```

### 3. Load

```csharp
PlayerData data = SaveSystem.Load<PlayerData>("player");
```

If no save file exists, a new instance of `PlayerData` is returned with default values.

### 4. Check if a save exists

```csharp
if (SaveSystem.Exists("player"))
{
    // load it
}
```

### 5. Delete a save

```csharp
SaveSystem.Delete("player");
```

## Save File Location

Files are saved to `Application.persistentDataPath` with a `.sav` extension.

| Platform | Path |
|---|---|
| Windows | `%appdata%\..\LocalLow\<Company>\<Product>` |
| macOS | `~/Library/Application Support/<Company>/<Product>` |
| Android | `/storage/emulated/0/Android/data/<package>/files` |
| iOS | `/var/mobile/Containers/Data/Application/<guid>/Documents` |

## Limitations

- **`JsonUtility` only** - does not support dictionaries, interfaces, or polymorphic types. For those, swap `JsonUtility` for Newtonsoft Json.NET while keeping the encryption logic unchanged.
- **Hardcoded key** - the encryption key lives in the compiled binary. This prevents casual save editing but is not secure against a determined attacker.
- **No versioning** - if the structure of a saved class changes between builds, loading an old file may produce missing or incorrect values.
