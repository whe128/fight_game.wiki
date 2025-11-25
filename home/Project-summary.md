
## Table of Contents
1. [Game Play](#game-play)
2. [Implemented Features](#implemented-features)
3. [Things to improve](#things-to-improve)
4. [Game Engine](#game-engine)
5. [Testing Summary](#testing-summary)
<br><br>


## Game Play
**Movement**<br>
Players use the `W` `A` `S` `D` keys to navigate the maze. The map consists of different symbols:

`P`: Player<br>
`#`: Wall<br>
`E`: Enemy<br>
`?`: Treasure Chest<br>
`@`: Exit<br>
`----`: Boundaries<br>


**Combat**<br>
Combat is triggered when the player moves to a grid marked with E (Enemy). Players can use weapons from their inventory to reduce the enemy's health by the amount of damage the weapon can deal.<br>


**Inventory**<br>
At the start of the game, players are equipped with three weapon and five recovery items.

The weapon can be used to defend against enemies by typing the index of the weapon `${index}` (where index is 1-3) on the keyboard.

Recovery items restore different health points and can be used by typing `use ${index}` (where index is 1-5). Once a recovery item is used, the inventory will clear that space, allowing players to collect new recovery items.

**Objective**<br>
The player's goal is to survive by strategically using weapons and recovery items to manage their health, defeat enemies, and find the exit of the map.

## Implemented Features
We implemented 7 features, they are:
### Basic:

**1.    Movement**
- Move character up, down, left, and right

**2.	Map**
- Display and update automatically each element on the map correctly

**3.    Enemies**
- See enemies in the maze
- Attack enemies and defeat them
- Display enemy health

**4.	Inventory System**
- View inventory
- Use items include weapon and recover



### additional:

**5.	Loot System**
- Show Treasure chests in the map
- Open chests and collect or drop the items

**6.	Combat System**
- Player can use weapons
- Display current health and damage dealt

**7.	Resurrection System**
- Resurrect if the player have remaining lives
- Retain inventory after dying

### Features Still Pending according to user story:

**Movement:**
-	Run or move faster

**Map:**
-   Unlock new areas of the maze

**Customization System:**
-	Change character's skin:
-	Save customization settings:

More information about unimplemented feature, please refer to our [group reflection](../home/Group-Reflection)
<br><br>


## Things to improve

1. **Single Map**  
   The game currently features only one map and lacks multiple levels or stages. Although there are plans to implement random maps, this feature has not yet been completed.

2. **High Difficulty**  
   The existing map may be too challenging for new players. Simplifying certain routes or providing hints could make it more accessible.

3. **Player Marker Disappearance**  
   In rare occasions, when the game is exited and re-entered, the player's marker `P` disappears. Further investigation is needed to identify the cause of this issue.

4. **GUI Optimization**  
   The graphical user interface may require further optimization to improve user experience. Ensuring clear information display and more intuitive controls would be beneficial.

5. **Game Feedback**  
   Adding more in-game feedback, such as notifications for successful attacks or enemy counterattacks, would improve interactivity and immersion.
<br><br>


## Game Engine

We did not use an existing Java game engine for this project. Since this is a terminal-based text game, the main focus was on building the backend logic of the game, while presenting the game content through simple strings, such as for the map, player, enemies, and inventory. We avoided using powerful external game engines, as they were not necessary for our project’s scope.

The game engine primarily handles core features like **movement**, **system hints**, and **NPC interactions**, all of which are implemented using `System.out.println()` to display the relevant information. In summary, the engine was custom-built specifically for this game's content, tailored to our game's simple text-based structure.
<br><br>


## Testing Summary

**1. Class: EntityTest**

![test_1](test_result_EntityTest.png)

- Features Tested: 
  - Initialization of Entity objects
  - Damage application and health reduction
  - Healing functionality and max health enforcement
  - Death state and health limits
  - Pre-fight health management
  - Serialization to JSON
  - Deserialization from JSON
- Coverage: 
  - 100% coverage for entity initialization
  - Verified damage and healing functionality
  - Ensured proper serialization and deserialization processes
-------------------------------------------------
 <br>


**2. Class: GameStateTest**

![test_2](test_result_EntityTest.png)
- Features Tested: 
  - Initialization of GameState and player entity
  - Valid player movement within bounds
  - Invalid player movement attempts
  - Verification of player location after movement
- Coverage: 
  - 100% coverage for player initialization and movement functionality
  - Verified proper handling of valid movement and rejection of invalid movement
  - Ensured player location remains unchanged after invalid movement attempts
-------------------------------------------------
   <br>


**3. Class: InventoryTest**

![test_3](test_result_InventoryTest.png)  

- Features Tested: 
  - Addition of weapons to the inventory
  - Limiting weapon additions beyond maximum capacity
  - Removal of weapons from the inventory
  - Addition of recovery items to the inventory
  - Limiting recovery item additions beyond maximum capacity
  - Removal of recovery items from the inventory
  - Serialization and deserialization of the inventory state
- Coverage: 
  - Verified successful addition and retrieval of weapons and recovery items
  - Ensured proper handling when exceeding inventory limits for both weapons and recovery items
  - Confirmed weapons and recovery items can be removed correctly, resulting in null slots
  - Ensured inventory state can be accurately serialized and deserialized
-------------------------------------------------
<br>


**4. Class: ItemTest**  

![test_4](test_result_ItemTest.png)
- Features Tested: 
  - Serialization and deserialization of `ItemWeapon` and `ItemRecover` objects
- Coverage:
  - Serialization Tests:
    - Verified that `ItemWeapon` serialization returns a JSON string containing the expected fields: type, location, and attack value.
    - Verified that `ItemRecover` serialization returns a JSON string containing the expected fields: type, location, and recover value.
  - Deserialization Tests:
    - Verified that deserializing a JSON string correctly populates the fields of `ItemWeapon`, including type and attack attributes.
    - Verified that deserializing a JSON string correctly populates the fields of `ItemRecover`, including type and recover attributes.
- Test Setup:
  - Used a `Location` object initialized at coordinates (1, 2) for serialization tests.
  - Utilized temporary `ItemWeapon` and `ItemRecover` instances with initial values for deserialization tests.
-------------------------------------------------
<br>


**5. Class: PlayerMovementTest** 

![test_5](test_result_PlayerMovement.png)
- Features Tested: 
  - Player movement in four directions: up (W), down (S), left (A), right (D)
  - Handling of invalid movement inputs
- Coverage:
  - Verified that pressing 'W' correctly decreases the player's Y-coordinate
  - Verified that pressing 'A' correctly decreases the player's X-coordinate
  - Verified that pressing 'S' correctly increases the player's Y-coordinate
  - Verified that pressing 'D' correctly increases the player's X-coordinate
  - Ensured that invalid input (e.g., 'X') does not change the player's position
- Test Setup:
  - The player is initialized at a known grid location (7, 2)
  - The surrounding grid spaces are marked as empty to allow movement
-------------------------------------------------
<br>