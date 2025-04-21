# Level Design
The level generator uses a semi random approach to level design as all the rooms that the player will traverse in his runs are handmade, but they are randomly placed.

# Path Generator
The path generator uses a graph approach as the generator firstly creates a random path using the random walk algorithm. This means a start node is placed at (0,0) then it picks a random direction from up, right or down, left has been removed to not cause any cycles or overlap. At each node a random direction is chosen and another node is placed at that location until the number of rooms has been achieved. It then inserts a room to the right of the last room which is the boss room. After the main path has been defined the random generator picks a random number from a defined range to place that number of side rooms. These side rooms are placed as nodes attached to other random nodes in the path.

### Mathematics
- **Random Generation** `Random.Range(minRooms, maxRooms + 1)` (picks a random number of rooms to be spawned)
- **Arithmetic**: `baseRoom + Vector2Int.up` (places a room above a previous room) 

---

# Room Spawner
After we are done with the path, the rooms are being spawned. The level generator algorithm takes into account the number of exits a room has as well as where these exits are. It then checks through the list of all hand made rooms for any room that might fit the required number of exits and their positions and places a random room that matches the necessary layout. It then repeats this process for each node on the path until the level is completely generated with side paths included. 

### Mathematics:
- **Arithmetic**: `position.x * 30, position.y * 20` spaces out all rooms with their respective sizes
- **Conditional check for spawn room**: `if (i == 0)` places a start room at the first node.
- **Conditional check for exits**: ` if (neighbour == position + Vector2Int.up) needTopExit = true;` searches for a room that has a top exit

---

# Enemy Spawning
After all the rooms have been spawned it is time to spawn the enemies into the rooms. This is done by pre defining enemy spawn positions in each of the rooms and then randomly picking the spawn points until the max number of enemies per room has been reached. It then spawns a random enemy from the pool of enemies at each spawn point.

### Mathematics
- **Random Choice** `int enemyCount = Random.Range(minEnemiesPerRoom, maxEnemiesPerRoom);` (picks a random number of enemies to be spawned)
- **Random Choice** `GameObject enemyPrefab = enemyPrefabs[Random.Range(0, enemyPrefabs.Count)];` (picks a random enemy from the pool to be spawned)

---

# Currency and Shop Systems
The player will be able to obtain currency in this game, souls. This currency is dropped by killing enemies and is saved in between runs. This currency can be used in the shop in the starting room to purchase permanent upgrades. These upgrades are the ability to unlock a dash, bow, healing potion and increase the player's max health, melee damage and ranged damage. 

### Mathematics:
- **Arithmetic**: `playerCurrency += amount;` adds the amount of souls earned by the player
- **Conditional check**: `if (playerCurrency >= price)` checks if the player has enough currency for the upgrade
- **Boolean flags**: `powerupFlag = true;` marks the powerup flag as true so player can use powerup

---

# Saving and Loading Systems
The game automatically saves player data when a purchase is being made or when the player has died. The data stored includes the powerup flags, and the modifiable player stats such as max health, melee damage or ranged damage. The data is saved in a separate file that is encrypted in binary so the player can't easily modify the data and cheat the game.

### Mathematics:
- **FileStreams**: `FileStream stream = new FileStream(path, FileMode.Create);` creates a new save file
- **Debugging**: `Debug.Log("Data saved successfuly");` used to determine if the data has been successfully saved


### Documentation:
- [`FileStreams`](https://learn.microsoft.com/en-us/dotnet/api/system.io.filestream?view=net-9.0) - FileStream Documentation
- [`Constructors`](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constructors) - Makes sure the data to be saved is valid and specifies the data

