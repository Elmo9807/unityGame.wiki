# Game Mechanics

---

## Core Gameplay Loop
Players explore levels, defeating enemies and collecting currency to upgrade their abilities and equipment. The game combines platforming with both melee and ranged combat options.

---

## Game Rules

### Win Condition
The player wins by defeating all levels and the final boss of the game.

### Loss Condition
The player loses when their health reaches zero from enemy attacks. When the player loses, they are taken to the game over screen where they can restart.

### Mathematics:
- **Health Reduction**: `health -= damage` (damage reduces health)
- **Death Check**: `if (health <= 0)` triggers the game over state

### Unity Documentation:
- [`HealthTracker`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) – Manages player health and death events  
- [`Time.timeScale`](https://docs.unity3d.com/ScriptReference/Time-timeScale.html) – Pauses the game  
- [`SceneManager.LoadScene`](https://docs.unity3d.com/ScriptReference/SceneManagement.SceneManager.LoadScene.html) – Reloads scenes  

---

## Player Mechanics

### Movement System

- Basic 2D platformer movement with horizontal walking  
- Variable jump height based on button press duration  
- Double jump ability (unlockable)  
- Coyote time (small grace period to jump after walking off platforms)  
- Jump buffer (inputs registered slightly before landing)  
- Dash ability (unlockable) with invulnerability frames  
- Smooth sprite flipping based on movement direction  

### Mathematics:
- **Horizontal Movement**: `rb.linearVelocity = new Vector2(horizontalInput * speed, rb.linearVelocity.y)`
- **Jump Force**: `rb.linearVelocity = new Vector2(rb.linearVelocity.x, jumpingPower)`
- **Coyote Time**: `coyoteTimeCounter -= Time.deltaTime`
- **Jump Buffer**: `jumpBufferCounter -= Time.deltaTime`

### Unity Documentation:
- [`Input.GetAxisRaw`](https://docs.unity3d.com/ScriptReference/Input.GetAxisRaw.html) – Keyboard input  
- [`Input.GetButton`](https://docs.unity3d.com/ScriptReference/Input.GetButton.html) – Jump detection  
- [`Rigidbody2D`](https://docs.unity3d.com/ScriptReference/Rigidbody2D.html) – 2D movement physics  
- [`Physics2D.OverlapCircle`](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCircle.html) – Ground detection  
- [`Animator.SetBool`](https://docs.unity3d.com/ScriptReference/Animator.SetBool.html) – Flip sprite / animations  

---

### Combat System

- Melee combat with sword attacks  
- Ranged combat with bow and arrows  
- Modifiable damage values for both attack types  
- Attack cooldowns to prevent spamming  
- Knockback effects on enemies  
- Different attack animations  

### Mathematics:
- **Attack Cooldown**: `if (Time.time >= nextAttackTime)`
- **Cooldown Delay**: `nextAttackTime = Time.time + (1f / attackRate)`
- **Range Hit Detection**: `Physics2D.OverlapCircleAll(...)`
- **Arrow Direction**: `Vector2 direction = new Vector2(horizontalInput, verticalInput).normalized`

### Unity Documentation:
- [`Input.GetMouseButtonDown`](https://docs.unity3d.com/ScriptReference/Input.GetMouseButtonDown.html) – Attack input  
- [`Animator.SetTrigger`](https://docs.unity3d.com/ScriptReference/Animator.SetTrigger.html) – Trigger animation  
- [`Instantiate`](https://docs.unity3d.com/ScriptReference/Object.Instantiate.html) – Spawn projectiles  

---

## Health & Damage System

- Health tracking with maximum health  
- Healing through potions  
- Various damage input methods (TakeDamage, IDamageable interface)  
- Invulnerability during dash  
- Death handling with game over state  
- Visual health indicator UI  

### Mathematics:
- **Clamp Health**: `currentHealth = Mathf.Clamp(value, 0, maxHealth)`
- **Damage**: `currentHealth -= damage`
- **Healing**: `currentHealth += amount`

### Unity Documentation:
- [`Slider`](https://docs.unity3d.com/2019.4/Documentation/ScriptReference/UI.Slider.html) – UI health bar  
- [`UnityEvent.Invoke`](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.Invoke.html) – Health event triggers  
- [`Interface`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface) – For `IDamageable`  
- [`Canvas`](https://docs.unity3d.com/Manual/UICanvas.html) – Health bar space options  

---

## Inventory System

- Weapon management (swords, bows)  
- Consumables (healing potions)  
- Item usage system  
- Equipment slots with limits  
- UI for inventory management  

### Mathematics:
- **Capacity Check**: `if (weapons.Count < maxWeapons)`
- **Use Potion**: `healingPotions.RemoveAt(0)`

### Unity Documentation:
- [`List<T>`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1) – Store items/weapons  
- [`Button.onClick`](https://docs.unity3d.com/2019.4/Documentation/ScriptReference/UI.Button-onClick.html) – Inventory UI controls  
- [`CanvasGroup`](https://docs.unity3d.com/ScriptReference/CanvasGroup.html) – Hide/show UI  

---

## Enemy Mechanics

### Enemy Types

- Basic melee enemies (Grunt)  
- Ranged attackers (Archer)  
- Flying enemies (Mage)  
- Boss enemy (Dragon)  

### Enemy Behavior

- Detection radius for player awareness  
- Different attack patterns based on enemy type  
- Line of sight checks before attacking  
- Retreat mechanics for archers  
- Teleportation for mages  
- Boss phase changes based on health  

---

## Navigation

- Ground-based movement for melee enemies  
- Obstacle detection and jumping  
- Wall avoidance for flying enemies  
- Ledge detection to prevent falling  
- Enemy spacing to avoid crowding  

### Mathematics:
- **Distance Check**: `Vector3.Distance(...)`
- **Direction to Player**: `direction = (target - self).normalized`
- **Angle Calculation**: `Mathf.Atan2(...)`
- **Lerp Movement**: `Vector3.MoveTowards(...)`

### Unity Documentation:
- [`Quaternion.Euler`](https://docs.unity3d.com/ScriptReference/Quaternion.Euler.html) – Rotation  
- [`Mathf.Rad2Deg`](https://docs.unity3d.com/ScriptReference/Mathf.Rad2Deg.html) – Angle conversion  
- [`Rigidbody2D.velocity`](https://docs.unity3d.com/ScriptReference/Rigidbody2D-velocity.html) – Movement control  

---

## Combat

- Melee attacks with damage and knockback  
- Projectile attacks (arrows, fireballs)  
- Area attacks for bosses  
- Different attack ranges and cooldowns  
- Attack animations with proper timing  

### Mathematics:
- **Cooldown Check**: `Time.time >= lastAttackTime + cooldown`
- **Projectile Direction**: `(target - startPos).normalized`
- **Raycasting for LOS**: `Physics2D.Raycast(...)`

### Unity Documentation:
- [`Physics2D.Raycast`](https://docs.unity3d.com/ScriptReference/Physics2D.Raycast.html) – LOS checks  
- [`GameObject.FindWithTag`](https://docs.unity3d.com/ScriptReference/GameObject.FindWithTag.html) – Find player target  

---

## Projectile System

### Arrow Mechanics

- Direction setting and rotation  
- Lifetime and maximum distance  
- Damage calculation with modifiers  
- Collision detection with players and environment  
- Visual effects  

### Fireball Mechanics

- Similar to arrows but with added visual effects  
- Particle system for trailing fire effect  
- Impact effects upon collision  
- Different sizes (mega fireballs for bosses)  

### Mathematics:
- **Lifetime**: `Destroy(gameObject, maxLifetime)`  
- **Distance Check**: `Vector3.Distance(...)`  
- **Final Damage**: `Mathf.RoundToInt(baseDamage * multiplier)`

### Unity Documentation:
- [`OnTriggerEnter2D`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.OnTriggerEnter2D.html)  
- [`CompareTag`](https://docs.unity3d.com/ScriptReference/GameObject.CompareTag.html)  
- [`ParticleSystem`](https://docs.unity3d.com/ScriptReference/ParticleSystem.html) – Fireball trails  

---

## UI Systems

### Health UI

- Health bar display options (world space or screen space)  
- Numerical health display  
- Automatic health updates  
- Flexible positioning  

### Inventory UI

- Weapon slots display  
- Potion inventory  
- Consumables list  
- Interactive buttons for equipment and usage  

---

## Game Management

- Game over screen  
- Pause functionality  
- Restart capabilities  
- Camera follow system  

### Unity Documentation:
- [`Time.timeScale`](https://docs.unity3d.com/ScriptReference/Time-timeScale.html) – Pause game  
- [`Input.GetKeyDown(KeyCode.Escape)`](https://docs.unity3d.com/ScriptReference/Input.GetKeyDown.html) – Pause toggle  
- [`CinemachineVirtualCamera`](https://docs.unity3d.com/Packages/com.unity.cinemachine@2.8/manual/index.html) – Smooth follow  

---

## Power-up System

- Unlockable abilities (bow, double jump, dash)  
- Shop system with currency (blood)  
- Powerup UI display  
- Ability to add new powerups  

### Mathematics:
- **Currency Spend**: `playerBlood -= price`
- **Unlock Flags**: `hasDoubleJump = true`

### Unity Documentation:
- [`SerializeField`](https://docs.unity3d.com/ScriptReference/SerializeField.html)  
- [`if (playerBlood >= price)`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) – Shop condition  
- [`Update()`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html) – UI refresh  

---

## Physics and Collision

- Ground detection  
- Wall detection  
- Enemy collision handling  
- Projectile collision logic  
- Knockback effects  
- Physics-based movement  

### Unity Documentation:
- [`Physics2D.OverlapCircle`](https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCircle.html)  
- [`RaycastHit2D`](https://docs.unity3d.com/ScriptReference/RaycastHit2D.html)  
- [`Rigidbody2D.AddForce`](https://docs.unity3d.com/ScriptReference/Rigidbody2D.AddForce.html)  
- [`Physics2D.IgnoreCollision`](https://docs.unity3d.com/ScriptReference/Physics2D.IgnoreCollision.html)  
