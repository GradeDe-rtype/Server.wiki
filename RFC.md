# R-Type RFC

<br>

## General

### Symbols

<div align="center">

| Symbole | Meaning | Exemple
|:---:|:---:|:---:|
| [ ... ] | An array of something, it can be a value, an object, etc. | `list [0;1;2;3]` |
| { ... } | An object | `position {x:0,y:0}`

</div>

<br>


### Objects

<div align="center">

| Object | Datas | Exemple
|:---:|:---:|:---:|
| player-small-info | `id`: The player id <br> `color`: The color id | `connect {id:0,color:0}` |
| player-info | `id`: The player id <br> `color`: The color id <br> `health`: The player current health <br> `x`: The current player x position <br> `y`: The current player y position | `p_info {id:0,color:0,health:100,x:0,y:0}` |
| room-info | `id`: The room id <br> `name`: The room name <br> `count`: How many players are in the room <br> `mode`: The game mode | `r_info {id:0,name:my_room,count:1,mode:1}` |
| enemy-info | `id`: The enemy id <br> `type`: The enemy type <br> `size`: The enemy size <br> `health`: The enemy current health <br> `x`: The current enemy x position <br> `y`: The current enemy y position | `e_info {id:0,type:0,size:0,health:100,x:0,y:0}` |
| shoot-info | `id`: The shoot id <br> `from`: `player` if the shoot is from a player, else `enemy` <br> `related`: id of the related entity <br> `x`: The current player x position <br> `y`: The current player y position | `shoot {id:0,from:player,related:0,x:0,y:0}` |
| position | `x`: x position <br> `y`: y position | `position {x:0,y:0}` |

</div>

### Construction

- Array
    - An array will always be delimited by `[` and `]`
    - To seperate 2 values inside an array, we use `;`

- Object
    - An object will always be delimited by `{` and `}`
    - Objects are basically composed by a list of **keys** and **values**
    - A key is separated from the value by a `:`
    - 2 key/value are separated by a `,`

If the construction of an array or an object is not well respected the request will fail


<br>
<br>
<br>

## Server

### General

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| shutdown | Server down | *UDP* | Send to each connected client |

</div>

### In `menu` context

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| create `room-id` | Response to the `create` command from client | *UDP* | Send the id of the newly created room |
| join [ { `player-small-info` } ] { `room-info` } { `player-small-info` } | Response to the `join` command from client | *UDP* | Send a list containing player id and color id of each player in the room and the color id of the newly connected user |
| list [ `id` ] | Response to the `list` command from client | *UDP* | Send the ids list of all the available rooms |
| r_info { `room-info` } | Response to the `info` command from client | *UDP* | Send informations about the requested room

</div>

<br>

### In `room` context

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| connect { `player-small-info` } | A new player join the room | *UDP* | Send this to all connected player |
| connect_you { `player-small-info` } | You join the room | *UDP* | Send this to all connected player |
| disconnect `player-id` | A player disconnect | *UDP* | Send this to all connected player |
| color { `player-small-info` } | A player change his color | *UDP* | Send this to all connected player |
| mode `game-mode-id` | A player change the game mode of the room | *UDP* | Send this to all connected player |
| start | A player start the game | *TCP* -> Wait response `ready` | Send this to all connected player, wait that each player send the command `ready` before changing the context to `game` |

</div>

<br>

### In `game` context

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| p_position `player-id` { `position` } | Timer | *UDP* | Send this to all connected player, for each user, after a delay |
| p_damage `player-id` `value` | A player receive a damage | *UDP* | Send this to all connected player |
| p_death `player-id` | A player die | *UDP* | Send this to all connected player |
| p_info { `player-info` } | Response to the `p_info` command from client | *UDP* | Send all the informations about the given player |
| enemy { `enemy-info` } | A new enemy has been created | *UDP* | Send this to all connected player |
| e_position `enemy-id` { `position` } | Timer | *UDP* | Send this to all connected player, after a delay |
| e_damage `enemy-id` `value` | An enemy receive a damage | *UDP* | Send this to all connected player |
| e_death `enemy-id` | An enemy die | *UDP* | Send this to all connected player |
| e_shoot { `position` } | A player shoot | *UDP* | Send this to all connected player |
| e_info { `enemy-info` } | Response to the `e_info` command from client | *UDP* | Send all the informations about the given enemy |
| shoot { `shoot-info` } | A shoot is created | *UDP* | Send this to all connected player |
| s_info { `shoot-info` } | Timer | *UDP* | Send this to all connected player, after a delay |
| s_death { `shoot-info` } | A shoot die | *UDP* | Send this to all connected player |
| wave `wave-value` | A new wave will start | *TCP* -> Wait response `ready` | Send this to all connected player, wait that each player send the command `ready` before starting the new wave |
| end `score` | End of the game | *UDP* | Send this to all connected player |

</div>

<br>
<br>
<br>

## Client

### In `menu` context

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| create | The client want to create a new room | *TCP* -> Wait response `create` | The client ask to the server to create a new room and wait the server response with the room id |
| join `room-id` | The client want to join a room | *TCP* -> Wait response `join` | The client ask the server to connect him to the given room |
| list | The client want the list of available room | *TCP* -> Wait response `list` | The client ask to the server the list of the available rooms ids |
| info `room-id` | The client want informations about the given room | *TCP* -> Wait response `info` | The client ask to the server all the informations about a given room |

</div>

<br>

### In `room` context

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| color `color-id` | The client want to change his color | *UDP* | Send to the server the color id in which color the client want to change |
| mode `game-mode-id` | The client want to change the game mode of the game | *UDP* | Send to the server in which game mode the client want to change the game  |
| start | The client want to start the game | *UDP* | Send to the server that the client want to start the game |
| ready | Response to the `start` command from server | *UDP* | Send to the server that you are ready to play |

</div>

<br>

### In `game` context

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|
| position { `position` } | Timer | *UDP* | Send the player position to the server, after a delay |
| p_info `player-id` | The client want informations about a player | *TCP* -> Wait response `p_info` | Ask to the server all the informations about a player |
| shoot { `position` } | The player shoot | *UDP* | Send the new shoot position to the server |
| e_info `enemy-id` | The client want informations about an enemy | *TCP* -> Wait response `e_info` | Ask to the server all the informations about an enemy |
| ready | Response to the `wave` command from server | *UDP* | Send to the server that you are ready for the next wave |

</div>
