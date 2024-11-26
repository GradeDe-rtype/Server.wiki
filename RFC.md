# R-Type RFC

- [Server](#server)
    - [In `menu` context](#server_menu)
    - [In `room` context](#server_room)
    - [In `game` context](#server_game)
- [Client](#client)
    - [In `menu` context](#client_menu)
    - [In `room` context](#client_room)
    - [In `game` context](#client_game)

<br>

---

<br>

## Server <a name="server"></a>

### In `menu` context <a name="server_menu"></a>

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| create `room-id` | Response to the `create` command from client | *UDP* | Send the id of the newly created room |
| join [ `player-id`, `color-id` ] `color-id` | Response to the `join` command from client | *UDP* | Send a list containing player id and color id of each player in the room and the color id of the newly connected user |
| list [ `id` ] | Response to the `list` command from client | *UDP* | Send the ids list of all the available rooms |
| info `room-id` `room-id` `player-count` `game-mode-id` | Response to the `info` command from client | *UDP* | Send informations about the requested room

</div>

<br>

### In `room` context <a name="server_room"></a>

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| connect `player-id` `color-id` | A new player join the room | *UDP* | Send this to all connected player |
| disconnect `player-id` | A player disconnect | *UDP* | Send this to all connected player |
| color `player-id` `color-id` | A player change his color | *UDP* | Send this to all connected player |
| mode `game-mode-id` | A player change the game mode of the room | *UDP* | Send this to all connected player |
| start | A player start the game | *TCP* -> Wait response `ready` | Send this to all connected player, wait that each player send the command `ready` before changing the context to `game` |

</div>

<br>

### In `game` context <a name="server_game"></a>

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| p_position `player-id` `player-x` `player-y` | Timer | *UDP* | Send this to all connected player, for each user, after a delay |
| p_damage `player-id` `value` | A player receive a damage | *UDP* | Send this to all connected player |
| p_death `player-id` | A player die | *UDP* | Send this to all connected player |
| p_info `player-id` `player-health` | Response to the `p_info` command from client | *UDP* | Send all the informations about the given player |
| shot `shot-x` `shot-y` | A player shot | *UDP* | Send this to all connected player |
| enemy `enemy-id` `enemy-type` `enemy-size` `enemy-x` `enemy-y` | A new enemy has been created | *UDP* | Send this to all connected player |
| e_position `enemy-id` `enemy-x` `enemy-y` | Timer | *UDP* | Send this to all connected player, after a delay |
| e_damage `enemy-id` `value` | An enemy receive a damage | *UDP* | Send this to all connected player |
| e_death `enemy-id` | An enemy die | *UDP* | Send this to all connected player |
| e_info `enemy-id` `enemy-health` | Response to the `e_info` command from client | *UDP* | Send all the informations about the given enemy |
| wave `wave-value` `enemy-count` | A new wave will start | *TCP* -> Wait response `ready` | Send this to all connected player, wait that each player send the command `ready` before starting the new wave |
| end `score` | End of the game | *UDP* | Send this to all connected player |

</div>

<br>

---

<br>

## Client <a name="client"></a>

### In `menu` context <a name="client_menu"></a>

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| create | The client want to create a new room | *TCP* -> Wait response `create` | The client ask to the server to create a new room and wait the server response with the room id |
| join `room-id` | The client want to join a room | *TCP* -> Wait response `join` | The client ask the server to connect him to the given room |
| list | The client want the list of available room | *TCP* -> Wait response `list` | The client ask to the server the list of the available rooms ids |
| info `room-id` | The client want informations about the given room | *TCP* -> Wait response `info` | The client ask to the server all the informations about a given room |

</div>

<br>

### In `room` context <a name="client_room"></a>

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| color `color-id` | The client want to change his color | *UDP* | Send to the server the color id in which color the client want to change |
| mode `game-mode-id` | The client want to change the game mode of the game | *UDP* | Send to the server in which game mode the client want to change the game  |
| start | The client want to start the game | *UDP* | Send to the server that the client want to start the game |
| ready | Response to the `start` command from server | *UDP* | Send to the server that you are ready to play |

</div>

<br>

### In `game` context <a name="client_game"></a>

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| position `player-x` `player-y` | Timer | *UDP* | Send the player position to the server, after a delay |
| p_info `player-id` | The client want informations about a player | *TCP* -> Wait response `p_info` | Ask to the server all the informations about a player |
| shot `shot-x` `shot-y` | The player shot | *UDP* | Send the new shot position to the server |
| e_info `enemy-id` | The client want informations about an enemy | *TCP* -> Wait response `e_info` | Ask to the server all the informations about an enemy |
| ready | Response to the `wave` command from server | *UDP* | Send to the server that you are ready for the next wave |

</div>
