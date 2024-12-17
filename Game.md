# `RType::Game` architecture

```mermaid
sequenceDiagram
    participant Server as Server
    participant Command as Command Processor
    participant Room as Game Room
    participant Player as Player
    participant Monster as Monster
    participant Shoot as Shoot

    Server->>Command: Send network commands
    Command->>Room: Process command to manage Rooms
    Room->>Player: Add/Remove Player
    Room->>Monster: Spawn Monsters
    Player->>Shoot: Trigger Shoot when Player shoots
    Monster->>Shoot: Trigger Shoot when Monster shoots
    Shoot->>Room: Update active projectiles
    Shoot->>Room: Check for boundaries and collisions

    loop Game Loop
        Room->>Player: Update Player position/status
        Room->>Monster: Update Monster position/status
        Room->>Shoot: Update and manage all active shots
        Shoot->>Room: Report inactive shots
        Room-->>Command: Send state updates
        Command-->>Server: Sync game state
    end
```

---

## **Explanation**:
1. **Server**: Manages the connection and communication with the client(s).
2. **Command Processor**: Handles incoming network commands and processes them to interact with the game logic (e.g., creating rooms, adding/removing players).
3. **Room**: Represents the game instance where players, monsters, and game entities interact.
4. **Player**: Entities controlled by users that can perform actions like moving and shooting.
5. **Monster**: Autonomous game entities managed by the room, capable of shooting and interacting with players.
6. **Shoot**: Represents projectiles triggered by both players and monsters. It updates its position, checks boundaries, and detects collisions.

---

This architecture ensures a clear flow of data:
- The **server** and **command processor** handle all network interactions.
- **Rooms** manage game entities (`Player`, `Monster`) and handle game logic in the game loop.
- **Shoots** are managed within the room to ensure their lifecycle (update and deactivation) aligns with the game state.

# namespace RType::Game

## Colors class

The Colors class is an implementation of the Singleton design pattern, used to provide a palette of predefined colors.
It provides access to a list of hexadecimal colors via an index.

### Public method

`Colors &get()`
- Description : Provides access to the single instance of the class (Singleton).
- Return: Reference to the single instance of the Colors class.
- Scope: Static.
- Example :
```c++
    RType::Game::Colors &colors = RType::Game::Colors::get();
```

`std::string getColor(int color) const`
- Description : Returns a hexadecimal color from an index. If the index exceeds the array size, it is brought back into the valid range via a modulo operation.
- Parameters :
    `color`: An integer representing the index of the desired color.
- Return: A string containing a hexadecimal color (e.g., #FF0000).

### Private method

`Colors()`
- Description: Private constructor initializing the color palette. This method is inaccessible outside the class.
- Implementation details: Defines an array of 8 hexadecimal colors, including primary, secondary and complementary colors:

```c++
    _colors[0] = "#FF0000"; // Red
    _colors[1] = "#00FF00"; // Green
    _colors[2] = "#0000FF"; // Blue
    _colors[3] = "#FFFF00"; // Yellow
    _colors[4] = "#FF00FF"; // Magenta
    _colors[5] = "#00FFFF"; // Cyan
    _colors[6] = "#FFA500"; // Orange
    _colors[7] = "#800080"; // Purple
```

## Timer class

The Timer class is a simple and effective implementation for managing timers. It is based on the standard C++ library `std::chrono` and can be used to monitor time intervals defined in milliseconds.

### Public methods

`Timer(int intervalMs)`
- Description: Initializes a Timer object with an interval in milliseconds.
- Parameters:
    `intervalMs` : Interval duration in milliseconds.
- Implementation details:
    Initializes `_interval` with the given value.
    Sets `_startTime` to the current time via `std::chrono::steady_clock::now()`.
- Example : Create a timer of 1 second
```c++
    RType::Game::Timer timer(1000);
```

`void reset()`
- Description : Resets the timer by redefining the start point (`_startTime`) at the current time.

`bool hasElapsed() const`
- Description : Checks whether the time elapsed since the last reset exceeds or equals the specified interval.
- Returns :
    `true` : If the interval has elapsed.
    `false` : Otherwise.

`int timeLeft() const`
- Description: Calculates and returns the time remaining before the interval is over, in milliseconds.
- Return:
    An integer representing the remaining time (negative value if the interval has already elapsed).

### Private attributes

- `_startTime`
Represents the starting point of the timer using `std::chrono::steady_clock::time_point`.
Ensures monotonic time measurement, insensitive to system clock adjustments.

- `_interval`
Interval duration in milliseconds encapsulated in a `std::chrono::milliseconds` object.

## Room class

The Room class manages a game room, it implements the logic for managing players, monsters and interactions within a room.

### Mode enumeration

```c++
    enum class Mode {
        WAITING = 0, // The room is waiting for players to start the game
        PLAYING = 1, // The game is in progress
        END = 2      // The game is over
    };
```
It represent the different states of a game room. It allows you to control the flow of execution and the specific behaviors associated with each stage of the room's lifecycle.

### Game logic methods

```c++
    static std::unique_ptr<Room> create(int id, const std::string &name, Server::Command *command_processor)
```
- Description : Static method used to create a game room. Returns a unique instance of the class via `std::unique_ptr`.
- Parameters :
    `id`: Unique room identifier.
    `name` : Name of the room.
    `command_processor` : Pointer to a `Server::Command` object for processing network commands.
- Return: Unique instance of Room.

```c++
    void start();
```
- Description: Starts the game loop in a separate thread.

```c++
    void stop();
```
- Description: Stops the game loop and ends the associated thread.

```c++
void addPlayer(std::shared_ptr<Game::Entity::Player> player)
```
- Description: Adds a player to the room. The method is thread-safe thanks to a mutex.
- Parameters:
    `player`: Shared pointer to a player to be added.

```c++
void removePlayer(int playerId)
```
- Description: Removes a player identified by its ID.
- Parameters:
    `playerId`: Identifier of the player to be removed.

```c++
void update()
```
- Description: Updates entities (players, monsters) and processes game logic.

```c++
bool checkCollision(const Game::Entity::Position &pos1, int size1, const Game::Entity::Position &pos2, int size2)
```
- Description: Checks whether two entities collide.
- Parameters :
    `pos1, pos2` : Positions of the two entities.
    `size1, size2`: respective sizes of the two entities.
- Return: true if a collision is detected, otherwise false.

```c++
void runGameLoop()
```
- Description: main room loop executed in a separate thread. Manages updates, interactions and game progress. Private method called in `Room::start()` method.

```c++
void spawnMonster()
```
- Description: Manages the appearance of monsters in the room according to an interval defined by `_monsterSpawnTimer`. Private method called in `Room::update()` method.

### Multithreading management

- Collection protection :
`_playerMutex`: Secures access to _players.
`_monsterMutex`: Secures access to _monsters.

- Game thread :
`_gameThread`: Manages execution of the game loop in a separate thread.

- Synchronization:
`_stateCondVar` and `_stateMutex`: Synchronize internal room states.


# namespace RType::Game::Entity

## Position structure

```cpp
    typedef struct Position {
        int x;
        int y;
    } position_t;
```

Determine _position attribute in AEntity abstract and determine the object's position in screen.

## Direction enumeration

```cpp
    typedef enum {
            LEFT,
            RIGHT,
    } Direction;
```

Determine _direction of entity attribute in AEntity abstract.
Must be left or right only.

## IEntity interface / AEntity abstract

Entity represents an abstract entity in the game, encapsulating general properties such as position, direction, health, damage, speed, and common behaviors via an interface for flexible use in various contexts (players, monsters, shoot, etc).

### Attributes

`int _id` : Entity's unique identifier, used to differentiate it from other entities.                 
`int _level` : Entity level, used to indicate its power in the game.
`position_t _position` : Current position of the entity in the game space, represented by coordinates (x, y).
`Direction _direction` : Current direction of the entity, defining its orientation or movement (e.g. left, right).
`int _health` : Entity health points. A value of 0 indicates that the entity is dead.
`int _damage` : Damage the entity can inflict on other entities during an attack or collision.
`int _speed` : Entity's movement speed, determining how far it travels in a given time.
`int _size` : Entity size, used to calculate collisions or its graphical representation.
`bool _isAlive` : Indicates whether the entity is alive (true) or destroyed/dead (false).

### Setter methods

```c++
void setDamage(int damage);
```

Update `_damage` attribute : `damage` parameter must be ≥ 0

```c++
void setDirection(Direction direction);
```

Update `_direction` attribute : `direction` parameter is type of `RType::Game::Direction`

```c++
void setHealth(int health);
```

Update `_health` attribute : `health` parameter must be ≥ 0

```c++
void setIsAlive(bool isAlive) = 0;
```

Update `_isAlive` : by default `_isAlive == false` when new instance of class

```c++
void setLevel(int level);
```

Update `_level` attribute : `level` parameter must be > 1 and < LEVEL_MAX to define

```c++
void AEntity::setPosition(Entity::Position position)
void setPosX(int pos_x);
void setPosY(int pos_y);
```

Update _position attribute : `position` parameter is type of `RType::Game::position_t`

```c++
void setSize(int size) = 0;
```

Update `_size` attribute : value must be >= 0


```c++
void setSpeed(int speed) = 0;
```

Update `_speed` attribute : value must be > 0

### Getter methods

```cpp
    int getDamage() const;
    Rtype::Game::Entity::Direction getDirection() const;
    int getHealth() const;
    int getId() const;
    bool getIsAlive() const;
    int getLevel() const;
    Rtype::Game::Entity::Position getPosition() const;
    int getPosX() const;
    int getPosY() const;
    int getSize() const;
    int getSpeed() const;
```

Get attribute class value

## Player Class

The Player class inherits from the abstract `AEntity` class and adds functionality and characteristics specific to the game's players. These attributes manage properties linked to the network, the player's state and his interactions in the game, including shooting and connection management.

### Specific attributes

`std::string _color;` : Player's unique color, defined by a hexadecimal code (e.g., #FF0000) or a name (e.g., “red”).
`bool _haveJoined = false;` : Indicates whether the player has joined a game (true) or is still waiting (false).
`std::shared_ptr<boost::asio::ip::tcp::socket> _socket;` : Network socket associated with the player for communication with the server.
`std::vector<std::shared_ptr<Shoot>> _shoots;` : List of shots taken by the player, represented by Shoot objects.


### Constructor

`Player::Player(int id, std::shared_ptr<boost::asio::ip::tcp::socket> socket)`
- Description: Initializes a player with a unique ID, a network socket for communication, and default attributes.
- Parameters :
`id`: Unique player identifier.
`socket`: Shared pointer to the network socket used for communications.
- Implementation:
    Sets default values for the player's main properties (position, health, damage, etc.).
    Initializes player color from ID via Colors class.

### Game logic methods

```cpp
void shoot();
```

- Description: Creates a new Shoot object at the specified position and adds it to the player's shot list.
- Parameters:
    `x`: X position of shot.
    `y`: Y position of shot.
- Effect:
    Adds a Shoot object with the player's properties (damage, direction, etc.) to the `_shoots` list

```cpp
void update();
```

- Description: Updates the list of shots by deleting those that are no longer active.
- Effect:
    Scans the `_shoots` list and deletes shots whose `_isActive` status is false.

### Setter methods

```cpp
void setColor(Server::Color color);
```

Update `_color` attribute, defines the player's color : `color` parameter representing the color (e.g., “#FF5733”)

```cpp
void setHaveJoined(bool haveJoined);
```

Update `_haveJoined` attribute, updates the status indicating whether the player has joined a game : `haveJoined` is `true` if the player has joined, otherwise `false`

### Getter methods

```cpp
    [[nodiscard]] bool getHaveJoined() const;
    [[nodiscard]] std::shared_ptr<boost::asio::ip::tcp::socket> getSocket() const;
    [[nodiscard]] std::vector<std::shared_ptr<Shoot>> getShoots() const;
    [[nodiscard]] std::string getPosInfo() const;
    std::string getColor() const;
```

Get attributes class value

```cpp
std::unordered_map<std::string, std::string> getPlayerInfo() const;
```

Get player informations to formalize and send to Client.
Return a map containing the player's id, color, health and position (x, y). (See RFC documentation)

```cpp
std::unordered_map<std::string, std::string> getPlayerSmallInfo() const;
```

Get player informations to formalize and send to Client.
Return a map containing the player's id, color. (See RFC documentation)

## Monster Class

The Monster class represents an enemy entity in the game, capable of shooting, managing its shots and being typed as an ordinary monster or boss, while inheriting the general properties of the `AEntity` class.

### Type enumeration
```cpp
    enum class Type {
        MONSTER = 0,
        BOSS = 1,
        KAMIKAZE_MONSTER = 2,
        BASIC_MONSTER = 3
    };
```
Determine `_type` attribute in Monster class.

### Specific attributes

`Type _type` : Type of monster (Type::BASIC_MONSTER by default)
`std::vector<std::shared_ptr<Shoot>> _shoots` : List of shots taken by the monster, represented by Shoot objects.

### Game logic methods


`void shoot();`
- Description: Creates a new Shoot object representing a shot taken by the monster and adds it to the shot list.
- Effect:
    Adds a shot to the `_shoots` list with properties such as positions, direction and damage inherited from `Entity`.

`void update();`
- Description: Updates the status of the monster's shots, deleting those that are no longer active.
- Effect:
    Scans the `_shoots` list and deletes inactive shots.

### Setter methods

```cpp
void setType(Type type);
```

Update `_type` attribute

### Getter methods

```cpp
Server::Type Monster::getType() const;;
```

Get `_type` attributes class

```cpp
std::unordered_map<std::string, std::string> getMonsterInfo() const;
```

Get monster informations to formalize and send to Client.
Return a map containing the monster's id, type, size, health and position (x, y). (See RFC documentation)

## Shoot Class

The `Shoot` class represents a projectile fired by a player or monster in the game. It manages the position, direction, damage, speed and activity status of the shot, as well as its movement through the game terrain.

### Specific attribute

```cpp
    bool _isActive = true;
```
### Constructor

`Shoot::Shoot(int pos_x, int pos_y, int speed, int damage, Direction direction)`
- Description: Initializes a projectile with its basic properties.
- Parameters :
    `pos_x`: Initial X position of the shot.
    `pos_y`: Initial Y position of shot.
    `speed`: Shot movement speed.
    `damage`: Amount of damage inflicted by the shot.
    `direction`: Direction of shot (`Direction::RIGHT` or `Direction::LEFT`).
- Implementation :
    Defines position, direction, damage, speed and initializes the shot's active state.

### Game Logic

`void Shoot::update()`
- Description: updates the position of the shot according to its direction and speed. Disables the shot if it leaves the boundaries of the playing field.
- Effect :
    If direction is RIGHT, X position increases.
    If direction is LEFT, X position decreases.
    If the shot goes out of bounds (X > 800 or X < 0), it is deactivated (`_isActive` = false).

### Setter methods

```cpp
  void setIsActive(bool isActive);
```
- Description: Modifies the active state of the shot.
- Parameters:
    `isActive`: true to activate the shot, false to deactivate it.

### Getter methods

```cpp
    bool getIsActive() const;
```

- Description: Checks if the shot is still active.
- Return :
    `true`: If the shot is active.
    `false` : If the shot is deactivated or out of range.
