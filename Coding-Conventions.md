# Unity C# Coding Conventions

This guide outlines the standard C# coding conventions for Unity development.

---

## 1. Naming Conventions (Casing)

| Element                        | Casing     | Example              |
| ------------------------------ | ---------- | -------------------- |
| Classes & Structs              | PascalCase | `PlayerController`   |
| Interfaces                     | `I` prefix + PascalCase | `IDamageable` |
| Methods                        | PascalCase (verb first) | `CalculateDamage` |
| Public Fields & Properties     | PascalCase | `MaxHealth`          |
| Enums (name & values)          | PascalCase | `GameState.Playing`  |
| Private Fields                 | `_` prefix + camelCase  | `_currentHealth` |
| Local Variables & Parameters   | camelCase  | `totalDamage`        |

### Examples

```csharp
// Classes and Structs
public class PlayerController : MonoBehaviour { }
public struct HitResult { }

// Interfaces
public interface IDamageable
{
    void TakeDamage(float amount);
}

// Methods — start with a verb
public void CalculateDamage() { }
private bool CheckLineOfSight() { }

// Public fields and properties
public float MaxHealth;
public int Score { get; private set; }

// Enums
public enum GameState
{
    MainMenu,
    Playing,
    Paused,
    GameOver
}

// Private fields
private float _currentHealth;
private bool _isGrounded;

// Local variables and parameters
public void ApplyDamage(float incomingDamage)
{
    float totalDamage = incomingDamage * _damageMultiplier;
}
```

---

## 2. Variables and Fields

- Use **nouns** for variable names, except for booleans.
- Prefix **booleans** with a verb (`is`, `has`, `can`, `should`, etc.).
- Avoid abbreviations unless used in math or loops (`i`, `j`).
- **One declaration per line** for readability.
- **Constants** use a `k_` prefix with PascalCase.
- **Statics** use an `s_` prefix.

### Examples

```csharp
public class Player : MonoBehaviour
{
    // Nouns for regular variables
    private float _health;
    private int _ammoCount;
    private Vector3 _spawnPosition;

    // Booleans prefixed with a verb
    private bool _isDead;
    private bool _hasDamageMultiplier;
    private bool _canJump;
    private bool _shouldRespawn;

    // Constants with k_ prefix
    private const float k_Gravity = -9.81f;
    private const int k_MaxRetries = 3;

    // Statics with s_ prefix
    private static int s_PlayerCount;
    private static Player s_ActivePlayer;

    // One declaration per line
    // Good
    private float _moveSpeed;
    private float _rotationSpeed;
    private float _jumpForce;

    // Bad — avoid this
    // private float _moveSpeed, _rotationSpeed, _jumpForce;

    // Avoid abbreviations
    // Good
    private float _horizontalVelocity;
    // Bad
    // private float _hVel;

    // Exception: math and loop variables
    public Vector3 CalculateTrajectory()
    {
        for (int i = 0; i < 10; i++)
            float t = i / 10f;

        return Vector3.zero;
    }
}
```

---

## 3. Formatting and Structure

### Allman Style Braces

Braces always go on a **new line**, aligned with the parent statement. Every script always ends with a blank line.

```csharp
// Good — Allman style
public class EnemyAI : MonoBehaviour
{
    public void Patrol()
    {
        if (_hasTarget)
            Chase();
    }
}

// Bad — K&R style (do not use)
// public class EnemyAI : MonoBehaviour {
//     public void Patrol() {
//     }
// }
```

### Single-Line If Statements

Single-line `if` statements do **not** use curly brackets. Place the logic on a new, indented line below the condition.

```csharp
// Good
if (_isDead)
    return;

if (_hasTarget)
    Chase();

// Bad — curly brackets on single-line
// if (_isDead)
// {
//     return;
// }

// Bad — same line
// if (_isDead) return;
```

### Invert If Statements (Early Return)

Invert conditions and return early to reduce nesting.

```csharp
// Good — inverted / early return
public void TakeDamage(float amount)
{
    if (_isDead)
        return;

    if (_isInvincible)
        return;

    _currentHealth -= amount;

    if (_currentHealth <= 0)
        Die();
}

// Bad — deeply nested
// public void TakeDamage(float amount)
// {
//     if (!_isDead)
//     {
//         if (!_isInvincible)
//         {
//             _currentHealth -= amount;
//
//             if (_currentHealth <= 0)
//             {
//                 Die();
//             }
//         }
//     }
// }
```

### Explicit Access Modifiers

Always specify access level modifiers, even when `private` is the default.

```csharp
// Good
private int _score;
private void ResetScore() { }
public float MaxHealth;
protected virtual void OnDeath() { }

// Bad — implicit private
// int _score;
// void ResetScore() { }
```

### Avoid Redundant Initializers

Do not set variables to their type's default value.

```csharp
// Good
private int _score;
private bool _isReady;
private float _timer;
private string _playerName;
private GameObject _target;

// Bad — redundant
// private int _score = 0;
// private bool _isReady = false;
// private float _timer = 0f;
// private string _playerName = null;
// private GameObject _target = null;
```

### Use `[SerializeField]` for Inspector-Editable Private Fields

Keep fields private while still exposing them in the Unity Inspector.

```csharp
public class Rotator : MonoBehaviour
{
    [SerializeField] private Vector3 _axis;
    [SerializeField] private float _speed;

    private void Update()
    {
        transform.rotation *= Quaternion.Euler(_axis * (_speed * Time.deltaTime));
    }
}
```

### Remove Empty Unity Lifecycle Methods

Empty `Start`, `Update`, `Awake`, etc. still get called by Unity and waste performance. Delete them if unused.

```csharp
// Good — no empty methods
public class Pickup : MonoBehaviour
{
    [SerializeField] private int _value;

    public int Collect()
    {
        gameObject.SetActive(false);
        return _value;
    }
}

// Bad — empty lifecycle methods
// public class Pickup : MonoBehaviour
// {
//     void Start() { }
//     void Update() { }
//
//     public int Collect()
//     {
//         gameObject.SetActive(false);
//         return _value;
//     }
// }
```

---

## 4. Ordering

### File-Level Order

Organize top-level declarations in the following order within a file:

1. `using` statements
2. Namespace
3. Enums
4. Interfaces
5. Main class (one `MonoBehaviour` per file, filename must match)
6. Helper structs / classes

```csharp
using UnityEngine;
using System;

namespace MarsGame
{
    // 1. Enums
    public enum GameState
    {
        MainMenu,
        Playing,
        Paused,
        GameOver
    }

    [Flags]
    public enum DamageType
    {
        None    = 0,
        Fire    = 1,
        Ice     = 2,
        Poison  = 4,
    }

    // 2. Interfaces
    public interface IDamageable
    {
        void TakeDamage(float amount);
    }

    // 3. Main class
    public class Enemy : MonoBehaviour
    {
        // ...
    }

    // 4. Helper structs / classes
    [Serializable]
    public struct EnemyStats
    {
        public int Health;
        public float MoveSpeed;
    }
}
```

### Class Member Order

Organize members inside a class in the following order:

1. **Fields**
2. **Properties**
3. **Events / Delegates**
4. **Unity Lifecycle Methods**
5. **Public Methods**
6. **Private Methods**
7. **Nested Types** (classes, structs, enums)

```csharp
public class PlayerCombat : MonoBehaviour
{
    // ── 1. Fields ──────────────────────────────────
    private const float k_AttackCooldown = 0.5f;

    private static int s_TotalAttacks;

    [SerializeField] private float _attackRange;
    [SerializeField] private int _damage;
    [SerializeField] private LayerMask _enemyLayers;

    private float _lastAttackTime;
    private bool _isAttacking;

    // ── 2. Properties ──────────────────────────────
    public bool CanAttack => Time.time - _lastAttackTime > k_AttackCooldown;

    // ── 3. Events ──────────────────────────────────
    public event Action<int> DamageDealt;

    // ── 4. Unity Lifecycle Methods ─────────────────
    private void Awake()
    {
        _lastAttackTime = -k_AttackCooldown;
    }

    private void Update()
    {
        if (!_isAttacking)
            return;

        PerformAttack();
    }

    // ── 5. Public Methods ──────────────────────────
    public void StartAttack()
    {
        if (!CanAttack)
            return;

        _isAttacking = true;
    }

    // ── 6. Private Methods ─────────────────────────
    private void PerformAttack()
    {
        _lastAttackTime = Time.time;
        _isAttacking = false;
        s_TotalAttacks++;
        DamageDealt?.Invoke(_damage);
    }

    private void PerformAttack(GameObject target)
    {
        _lastAttackTime = Time.time;
        _isAttacking = false;
        s_TotalAttacks++;
        DamageDealt?.Invoke(target, _damage);
    }
}
```

### Field Order

Within the fields group, order by category:
1. Constants (const)
2. Static fields (static)
3. Serialized fields ([SerializeField])
4. Private fields

Within each category, order by access level: public -> internal -> protected -> private.

Within each access level, order by Data Type in the following descending order:
1. Classes (e.g., Rigidbody, Transform, BasePlayerMovement)
2. Custom Structs
3. Vectors (e.g., Vector3, Vector2)
4. bool
5. int
6. float
7. double
8. char
9. string

Example:
```csharp
    // 1. Constants
    public const float k_MaxSpeed = 20f;
    private const float k_Gravity = -9.81f;

    // 2. Statics
    public static int s_PlayerCount;
    private static Player s_ActivePlayer;

    // 3. Serialized fields
    [SerializeField] private Rigidbody _rigidbody;
    [SerializeField] private Vector3 _spawnPoint;
    [SerializeField] private bool _useGravity;
    [SerializeField] private int _maxHealth;
    [SerializeField] private float _moveSpeed;

    // 4. Private fields
    private BasePlayerMovement _movementScript;
    private Vector2 _inputVector;
    private bool _isGrounded;
    private int _currentHealth;
    private float _currentSpeed;
    private string _playerName;
```

### Unity Lifecycle Method Order

Order Unity lifecycle methods to match their **execution order**:

| Order | Method | Phase |
| ----- | ------ | ----- |
| 1 | `Awake` | Initialization |
| 2 | `OnEnable` | Initialization |
| 3 | `Start` | Initialization |
| 4 | `FixedUpdate` | Physics |
| 5 | `OnTriggerXXX` / `OnCollisionXXX` | Physics |
| 6 | `Update` | Game Logic |
| 7 | `LateUpdate` | Game Logic |
| 8 | `OnDisable` | Teardown |
| 9 | `OnDestroy` | Teardown |

```csharp
public class PlayerMovement : MonoBehaviour
{
    [SerializeField] private float _speed;

    private Rigidbody _rigidbody;
    private Vector3 _input;

    private void Awake()
    {
        _rigidbody = GetComponent<Rigidbody>();
    }

    private void OnEnable()
    {
        GameEvents.Paused += OnGamePaused;
    }

    private void Start()
    {
        transform.position = SpawnManager.GetSpawnPoint();
    }

    private void FixedUpdate()
    {
        _rigidbody.linearVelocity = _input * _speed;
    }

    private void Update()
    {
        _input = new Vector3(Input.GetAxis("Horizontal"), 0f, Input.GetAxis("Vertical"));
    }

    private void LateUpdate()
    {
        DebugDisplay.ShowSpeed(_rigidbody.linearVelocity.magnitude);
    }

    private void OnDisable()
    {
        GameEvents.Paused -= OnGamePaused;
    }

    private void OnDestroy()
    {
        // Cleanup
    }

    private void OnGamePaused()
    {
        _rigidbody.linearVelocity = Vector3.zero;
    }
}
```

---

## Full Example

A complete script following all conventions including ordering:

```csharp
using UnityEngine;
using System;

namespace MarsGame
{
    // ── Enums ──────────────────────────────────────
    public enum ProjectileType
    {
        Standard,
        Explosive,
        Homing
    }

    // ── Interfaces ─────────────────────────────────
    public interface IDamageable
    {
        void TakeDamage(int amount);
    }

    // ── Main Class ─────────────────────────────────
    public class Projectile : MonoBehaviour
    {
        // ── Fields: Constants ──────────────────────
        private const float k_MinSpeed = 1f;

        // ── Fields: Statics ────────────────────────
        private static int s_ActiveCount;

        // ── Fields: Serialized ─────────────────────
        [SerializeField] private ProjectileType _type;
        [SerializeField] private float _speed;
        [SerializeField] private float _lifetime;
        [SerializeField] private int _damage;
        [SerializeField] private LayerMask _hitLayers;

        // ── Fields: Private ────────────────────────
        private bool _hasHit;
        private float _spawnTime;
        private Rigidbody _rigidbody;

        // ── Properties ─────────────────────────────
        public static int ActiveCount => s_ActiveCount;
        public bool HasHit => _hasHit;

        // ── Events ─────────────────────────────────
        public event Action<int> DamageDealt;

        // ── Unity Lifecycle: Initialization ────────
        private void Awake()
        {
            _rigidbody = GetComponent<Rigidbody>();
            _spawnTime = Time.time;
            s_ActiveCount++;
        }

        // ── Unity Lifecycle: Physics ───────────────
        private void FixedUpdate()
        {
            if (_hasHit)
                return;

            _rigidbody.linearVelocity = transform.forward * Mathf.Max(_speed, k_MinSpeed);
        }

        private void OnCollisionEnter(Collision collision)
        {
            if (_hasHit)
                return;

            if ((_hitLayers & (1 << collision.gameObject.layer)) == 0)
                return;

            _hasHit = true;
            ApplyDamage(collision.gameObject);
            Destroy(gameObject);
        }

        // ── Unity Lifecycle: Game Logic ────────────
        private void Update()
        {
            if (_hasHit)
                return;

            if (Time.time - _spawnTime > _lifetime)
                Destroy(gameObject);
        }

        // ── Unity Lifecycle: Teardown ──────────────
        private void OnDestroy()
        {
            s_ActiveCount--;
        }

        // ── Public Methods ─────────────────────────
        public void Redirect(Vector3 newDirection)
        {
            transform.forward = newDirection.normalized;
        }

        // ── Private Methods ────────────────────────
        private void UpdateHealthUI()
        {
            TextMeshProUGUI UI = GetComponent<TextMeshProUGUI>();
            Playerhealth playerHealth = GetComponent<Playerhealth>();

            if (!UI || !playerHealth)
                return;
            
            UI.text = playerhealth.ToString();
        }

        private void ApplyDamage(GameObject target)
        {
            if (!target.TryGetComponent(out IDamageable damageable))
                return;

            damageable.TakeDamage(_damage);
            DamageDealt?.Invoke(_damage);
        }
    }

    // ── Helper Structs / Classes ───────────────────
    [Serializable]
    public struct ProjectileData
    {
        public ProjectileType Type;
        public float Speed;
        public int Damage;
    }
}
```
