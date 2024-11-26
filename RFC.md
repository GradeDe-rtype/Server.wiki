# R-Type RFC

- [Server](#server)
    - [In `menu` context](#server_menu)
    - [In `room` context](#server_room)
    - [In `game` context](#server_game)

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
| start | A player start the game | *TCP* | Send this to all connected player, wait that each player send the command `ready` before changing the context to `game` |

</div>

<br>

### In `game` context <a name="server_game"></a>

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| p_position `player-id` `player-x` `player-y` | Timer | *UDP* | Send this to all connected player, for each user, after a delay |
| shot `shot-x` `shot-y` | A player shot | *UDP* | Send this to all connected player |
| p_damage `player-id` `value` | A player receive a damage | *UDP* | Send this to all connected player |
| p_death `player-id` | A player die | *UDP* | Send this to all connected player |
| enemy `enemy-id` `enemy-type` `enemy-size` `enemy-x` `enemy-y` | A new enemy has been created | *UDP* | Send this to all connected player |
| e_position `enemy-id` `enemy-x` `enemy-y` | Timer | *UDP* | Send this to all connected player, after a delay |
| e_damage `enemy-id` `value` | An enemy receive a damage | *UDP* | Send this to all connected player |
| e_death `enemy-id` | An enemy die | *UDP* | Send this to all connected player |
| wave `wave-value` `enemy-count` | A new wave will start | *TCP* | Send this to all connected player, wait that each player send the command `ready` before starting the new wave |
| end `score` | End of the game | *UDP* | Send this to all connected player |

</div>
