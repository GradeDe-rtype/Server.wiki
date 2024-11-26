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
| join [ { `player-id`, `color-id` } ] | Response to the `join` command from client | *UDP* | Send a list containing player id and color id of each player in the room |
| list [ `id` ] | Response to the `list` command from client | *UDP* | Send the ids list of all the available rooms |
| info { `room-id`, `room-UDPme`, `player-count` } | Response to the `info` command from client | *UDP* | Send informations about the requested room

</div>

<br>

### In `room` context <a name="server_room"></a>

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|

</div>

<br>

### In `game` context <a name="server_game"></a>

<div align="center">

| Command | Context | Mode | Details |
|:---:|:---:|:---:|:---:|

</div>
