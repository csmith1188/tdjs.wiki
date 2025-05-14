# Game Mechanics

The **Game Mechanics** of the `tdjs` project are designed to create a strategic and interactive gameplay experience. Players need to manage resources, place towers, and make tactical decisions to stop waves of enemies from reaching their base. Below are the core mechanics and their detailed functionality.

---

## Towers

Towers are defensive structures that form the backbone of the game. Players can place towers strategically on the game board to attack enemies and protect their base. What makes the `tdjs` project unique is that towers can be customized with user-programmed code to determine how they target enemies.

### Key Features:
- **Custom Targeting Logic:** Towers rely on user-defined logic for targeting, allowing players to program unique behaviors.
- **Upgradeable Attributes:** Towers can be upgraded to improve their attack power, range, and firing speed.
- **Placement Strategy:** Towers must be strategically placed on designated spots to optimize their effectiveness.
- **Attack Behavior:** Towers automatically attack enemies according to the provided logic, such as focusing on the first enemy in range.

### Functions Available for Targeting:

The following functions are available for programming the targeting behavior of towers. These functions allow players to customize how towers interact with enemies during gameplay.

1. **`getEnemies()`**
   - Returns a list of all enemies currently on the game board, regardless of their distance from the tower.
   - Each enemy object contains the following properties:
     - `id`: Unique identifier for the enemy.
     - `health`: Current health of the enemy.
     - `distance`: Distance of the enemy from the tower.
     - `speed`: Movement speed of the enemy.
     - `statusEffects`: Any statuses (e.g., slowed, poisoned) currently affecting the enemy.
   - **Usage Example:**
     ```javascript
     const allEnemies = getEnemies();
     allEnemies.forEach(enemy => console.log(enemy.id));
     ```

2. **`findFirst()`**
   - Returns the first enemy along the path toward the base. This is determined by the enemy's progress along the path, with priority given to the one closest to reaching the base.
   - **Usage Example:**
     ```javascript
     const firstEnemy = findFirst();
     if (firstEnemy) {
         console.log(`Targeting enemy ID: ${firstEnemy.id}`);
     }
     ```

3. **`getEnemiesInRange()`**
   - Retrieves a list of all enemies currently within the tower's attack range.
   - Each enemy in the list has the same properties as those returned by `getEnemies()`.
   - **Usage Example:**
     ```javascript
     const enemiesInRange = getEnemiesInRange();
     enemiesInRange.forEach(enemy => console.log(`Enemy in range: ${enemy.id}`));
     ```

4. **`inRange(enemy)`**
   - Accepts an enemy object as a parameter and returns `true` if the enemy is within the tower's attack range, or `false` otherwise.
   - **Parameters:**
     - `enemy`: An enemy object (must be from the `getEnemies()` or `getEnemiesInRange()` result).
   - **Usage Example:**
     ```javascript
     const enemies = getEnemies();
     enemies.forEach(enemy => {
         if (inRange(enemy)) {
             console.log(`Enemy ${enemy.id} is in range.`);
         }
     });
     ```

5. **`canShoot()`**
   - Returns `true` if the tower is ready to fire its next shot, or `false` if the tower is still on cooldown.
   - This function is essential for ensuring that towers don’t attempt to attack before their cooldown period has expired.
   - **Usage Example:**
     ```javascript
     if (canShoot()) {
         const target = findFirst();
         if (target) {
             shoot(target);
         }
     }
     ```

6. **`shoot(enemy)`**
   - Fires a projectile towards the specified enemy’s current location.
   - **Parameters:**
     - `enemy`: The enemy to target (must be from the `findFirst()`, `getEnemies()`, or `getEnemiesInRange()` result).
   - **Usage Example:**
     ```javascript
     const target = findFirst();
     if (target && canShoot()) {
         shoot(target);
     }
     ```

---

These functions provide the building blocks for creating custom targeting logic for towers. By combining them, players can implement a variety of strategies to deal with waves of enemies effectively. 

---

## Projectiles

Projectiles are fired by towers to attack enemies. They travel across the game board and apply damage or effects when they collide with enemies.

### Key Features:
- **Attributes:**
  - **Damage:** The amount of health removed from an enemy upon collision.
  - **Speed:** The rate at which the projectile travels toward its target.
  - **Range:** The maximum distance the projectile can travel before expiring.
- **Collision Detection:** Projectiles interact with enemies via collision detection to determine when damage is applied.
- **Visual Effects:** Projectiles are visually represented during gameplay, giving players feedback on tower actions.

---

## Enemies

Enemies are the primary challenge in the game. They follow a predefined path toward the player’s base, and the player’s goal is to stop them before they reach the end.

### Key Features:
- **Attributes:**
  - **Health:** Determines how much damage an enemy can take before being defeated.
  - **Speed:** Controls how fast the enemy moves along the path.
  - **Bounty:** Rewards given to the player when the enemy is defeated.
- **Behavior:** Enemies spawn in waves, with each wave increasing in difficulty. This includes enemies with higher health, speed, or special abilities.
- **Enemy Types:**
  - **Basic Enemies:** Standard enemies with average health and speed.
  - **Fast Enemies:** Move quickly but have lower health.
  - **Tank Enemies:** Have high health but are slower.

---

## Statuses

Statuses are special effects applied to enemies or towers during gameplay. These effects can alter their behavior or attributes, adding depth to the strategy.

### Key Features:
- **Positive Statuses (Buffs):**
  - **Increased Fire Rate:** Temporarily boosts a tower’s attack speed.
  - **Extended Range:** Temporarily increases a tower’s attack range.
- **Negative Statuses (Debuffs):**
  - **Slow:** Reduces an enemy’s movement speed for a short duration.
  - **Poison:** Gradually reduces an enemy’s health over time.
- **Application:** Statuses are applied by certain towers or upgrades. For example, a "Poison Tower" may apply the Poison status to enemies it hits.

---

## Upgrades

Upgrades allow players to improve their towers, making them more effective against tougher waves of enemies.

### Key Features:
- **Upgrade Levels:** Each tower has multiple upgrade levels. Each level increases attributes like:
  - **Damage:** Increases the amount of damage dealt per attack.
  - **Range:** Extends the tower’s attack radius.
  - **Rate of Fire:** Reduces the delay between consecutive attacks.
- **Cost:** Upgrades require in-game resources (e.g., gold), encouraging players to manage their resources wisely.
- **Branching Paths:** Some towers may have branching upgrade paths, allowing players to specialize their towers. For example:
  - Path 1: Focus on increased damage and range.
  - Path 2: Focus on faster fire rate and status effects.

---

These mechanics combine to create a dynamic and engaging gameplay experience. The ability to program custom targeting logic for towers adds a layer of depth and strategy, allowing players to tailor their defenses to their playstyle. This encourages creativity and problem-solving as players face increasingly challenging waves of enemies.