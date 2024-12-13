## namespace Server

```cpp
    typedef struct Position {
        int x;
        int y;
    } position_t;
```

Determine _position attribute in AEntity abstract and Shoot class and determine the object's position in space.

```jsx
    typedef enum {
            LEFT,
            RIGHT,
    } Direction;
```

Determine _direction attribute in AEntity abstract and Shoot class.

Must be left or right only.

```cpp
    enum class Color {
        RED = 0,
        GREEN = 1,
        BLUE = 2,
        YELLOW = 3,
        PINK = 4,
        CYAN = 5,
        ORANGE = 6,
        PURPLE = 7,
        WHITE = 8
    };
```

Determine _color attribute in Player class.

```cpp
    enum class Type {
        MONSTER = 0,
        BOSS = 1,
    };
```

Determine _type attribute in Monster class.

## Server::IEntity / Server::AEntity

### Attributes

```cpp
            int LEVEL_MAX = 2;
            
            int _id;
            int _level;
            position_t _position;
            Direction _direction;
            int _health;
            int _damage;
            int _speed;
            bool _isAlive;
            std::vector<server::Shoot> _shoots;
```

//TODO Expliquer chacun des attributs

### Game Logic

```jsx
void removeInactiveShoots();
```

Called when room updated

Delete all shoots in std::vector<Server::Shoot> _shoots AEntity attribute where shoot.isActive == false

### Setter

```jsx
void setLevel(int level);
```

Update _level attribute

Must be > 1 and < LEVEL_MAX

//TODO: Voir avec les devteams si rajouter une méthode level++ tant que < LEVEL_MAX

```jsx
void setHealth(int health);
```

Update _health attribute

Must be ≥ 0

```jsx
void setPosX(int pos_x);
void setPosY(int pos_y);
```

Update _position attribute

*_position is type of Server::position_t*

```jsx
void setDirection(Direction direction);
```

Update _direction attribute

_direction is type of Server::Direction

```jsx
void setSpeed(int speed) = 0;
```

Update _speed attribute

Must be > 0

```jsx
void setIsAlive(bool isAlive) = 0;
```

Update _isAlive

By default _isAlive == true when new instance of class

### Getter

```cpp
            int getId() const;
            int getLevel() const;
            int getHealth() const;
            int getDamage() const;
            int getPosX() const;
            int getPosY() const;
            Direction getDirection() const;
            int getSpeed() const;
            bool getIsAlive() const;
            std::vector<Server::Shoot> getShoots() const;
```

Get attribute class value

## Player Class

Inherits from Server::AEntity

### Own attributes

```cpp
            int _id;
            int _level;
            int _position;
            int _health;
            int _damage;
            int _speed;
           bool _isAlive;
           
            int _color;
            Direction _direction = Direction::RIGHT;
            bool _haveJoined = false;
            std::shared_ptr<boost::asio::ip::tcp::socket>
```

To instantiate Player class, you need

```cpp
int id
std::shared_ptr<boost::asio::ip::tcp::socket> socket
```

By default

```cpp
        _level = 1;
        _position = {0, 0};
        _health = 10;
        _damage = 10;
        _speed = 1;
        _isAlive = true;
        _color = Color::RED;
        _socket = socket;
```

### Game logic

```cpp
void shoot();
```

Create a shoot instance and emplace back in std::vectorServer::Shoot _shoots attribute

```cpp
void update();
```

Update all shoot position in std::vectorServer::Shoot _shoots attribute and remove from vector all shoot where _isActive == false

### Setter

```cpp
void setColor(Server::Color color);
```

Update _color attribute

```cpp
void setHaveJoined(bool haveJoined);
```

Update _haveJoined attribute

### Getter

```cpp
Server::Color getColor() const;
bool getHaveJoined() const;
std::shared_ptr<boost::asio::ip::tcp::socket> getSocket() const;
```

Get attributes class

```cpp
std::unordered_map<std::string, std::string> getPlayerInfo() const;
```

Get player informations to formalize throught rfcArgParser::CreateObject method and send to Client.

Return player-info in RFC rigor.

```cpp
std::unordered_map<std::string, std::string> getPlayerSmallInfo() const;
```

Get player small informations to formalize throught rfcArgParser::CreateObject method and send to Client.

Return player-small-info in RFC rigor.

## Monster Class

Inherits from Server::AEntity

### Own attributes

```
        int _id;
        int _level;
        int _position;
        int _health;
        int _damage;
        int _speed;
        bool _isAlive;

        Server::Type _type;
        Server::Direction _direction = Direction::RIGHT;
        bool _haveJoined = false;
        std::shared_ptr<boost::asio::ip::tcp::socket>

```

To instantiate Monster class, you need

```cpp
int id
```

Or

```cpp
int id
int level
```

level value must be > 1 and ≤ LEVEL_MAX

By default

```cpp
        _level = 1;
        _position = {0, 0};
        _health = 10;
        _damage = 10;
        _speed = 1;
        _isAlive = true;
        Server::Type _type = Type::MONSTER
```

### Game logic

```cpp
void shoot();
```

Create a shoot instance and emplace back in std::vectorServer::Shoot _shoots attribute

```cpp
void update();
```

Update all shoot position in std::vectorServer::Shoot _shoots attribute and remove from vector all shoot where _isActive == false

### Setter

```cpp
void setType(Type type);
```

Update _type attribute

```cpp
void setSize(int size);
```

Update _size attribute

### Getter

```cpp
Server::Type Monster::getType() const;
int Monster::getSize() const;
```

Get attributes class

```cpp
std::unordered_map<std::string, std::string> getMonsterInfo() const;
```

Get monster informations to formalize throught rfcArgParser::CreateObject method and send to Client.

Return player-info in RFC rigor.

## Shoot Class

### Attributes

```cpp
            Server::position_t _position;
            Server::Direction _direction;
            int _damage;
            int _speed;
            bool _isActive = true;
```

To instantiate Shoot class, you need

```cpp
int pos_x
int pos_y
int speed
int damage
Server::Direction direction
```

By default

```cpp
_isActive = true
```

### Game Logic

```cpp
void updatePosition()
```

Update _position according to _direction attribute and _speed attribute.

Set _isActive = false when shoot is out of bonds (screen width, screen height).

### Setter

```cpp
 void setDamage(int damage);
```

Update _damage attribute.

Must be > 0.

```cpp
            void setPosX(double pos_x);
            void setPosY(double pos_y);
            void setDirection(Direction direction);
            void setSpeed(double speed);
            void setIsActive(bool isActive);
```

Update attributes

### Getter

```cpp
            int getDamage() const;
            int getPosX() const;
            int getPosY() const;
            Direction getDirection() const;
            double getSpeed() const;
            bool getIsActive() const;
```

Get attribute class

### Room Class

### Variables

```cpp
        enum class Room::Mode {
            WAITING = 0,
            PLAYING = 1,
            END = 2
        };
```

Determine _mode attribute

```cpp
int MAX_PLAYER = 4;
```

### Attributes

```cpp
int _id;
std::string _name;
int _count = 0;
Server::Mode _mode = Mode::WAITING;
std::vector<Server::Player> _players;
std::vector<Server::Monster> _monsters;
Server::Timer _monsterSpawnTimer;
```

To instantiate Monster class, you need

```cpp
int id
std::string name
```

By default

```cpp
            int _count = 0;
            Mode _mode = Mode::WAITING;
```

### Game Logic

```cpp
void addPlayer(const Player &player);
```

Add a player in std::vectorServer::Player _players attribute if the number of players ≤ MAX_PLAYER

```cpp
void removePlayer(int playerId);
```

Delete a player in std::vectorServer::Player _players attribute

```cpp
void spawnMonster();
```

Create a Monster class instance with a random *position_y value attribute and push back in std::vectorServer::Monster _monsters attribute*

```cpp
void update();
```

Logic loop which call update() method of Player and Monster Class. Update player, monster, shoot class with their state. 

### Setter

```cpp
void setName(std::string name);
void setMode(Mode mode);
```

Update attribute

### Getter

```cpp
 std::unordered_map<std::string, std::string> getRoomInfo() const;
```

Get monster informations to formalize throught rfcArgParser::CreateObject method and send to Client.

Return room-info in RFC rigor.

```cpp
            std::string getName() const;
            int getCount() const;
            Mode getMode() const;
```

Get attribute class

## Timer class

### Attributes

```cpp
    std::chrono::steady_clock::time_point _startTime;
    std::chrono::milliseconds _interval;
```

Using <chrono> lib

### Game Logic

```cpp
void reset();
```

Set timer into now time

```cpp
bool hasElapsed() const;
```

Check if timer has elapsed or not.

```cpp
int timeLeft() const;
```

Return timer time left.