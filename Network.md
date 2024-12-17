# **Introduction**

The **network system** in the **R-Type** project is built using the `Boost.Asio` library to manage **TCP/IP** connections between the server and clients. The server acts as the central hub, handling player connections, rooms, game logic, and message transmission across the network.

---

# **General Network Architecture**

1. **Server Initialization**:  
   The main program initializes the server using `boost::asio::io_context` to manage asynchronous network events and connections.

2. **Client Management**:  
   - Each client is represented as a `Player` object containing a TCP socket for communication.
   - The server accepts incoming connections and assigns a unique ID to each client.

3. **Room Management**:  
   - Clients are grouped into "rooms" (`Room`) to organize game sessions.
   - Each room manages its players and in-game events like movement, shooting, or other logic.

4. **Message Transmission**:  
   - Network messages are formatted and exchanged using the `rfcArgParser::DataPacket` structure.
   - Types of message transmission include:
     - **Unicast**: Send a message to a single client.
     - **Multicast**: Send a message to multiple clients, optionally excluding specific clients.
     - **Broadcast**: Send a message to all connected clients.

5. **Command Processing**:  
   - The `Command` class interprets and processes client commands.
   - Actions such as movement, shooting, or retrieving player information are executed accordingly.

---

# **Communication Diagram**

```mermaid
sequenceDiagram
    participant Client1
    participant Server
    participant Room
    Client1 ->> Server: TCP Connection
    Server -->> Client1: Connection Confirmation (ID assigned)
    Server ->> Room: Add player to a room
    Client1 ->> Server: Send Command (e.g., "position", "shoot")
    Server ->> Command: Process Command
    Command ->> Room: Update Player State (position, shoot, etc.)
    Server ->> Client1: Send Response (broadcast/multicast/unicast)
```

---

# **Key Components**

## **1. Server Initialization**

The server is initialized in the `main.cpp` file:

```cpp
boost::asio::io_context io_context;
Server::TCP server(io_context, parsing.getPort());
```

- **`boost::asio::io_context`**: Handles network events.
- **`Server::TCP`**: Manages the core TCP logic for connections and messaging.
- **Port**: Dynamically set through command-line arguments.

---

## **2. Client Connections**

### **Accepting Connections**

The `start_accept()` method allows the server to accept new clients asynchronously:

```cpp
acceptor_.async_accept(*socket, [this, socket](const boost::system::error_code &error) {
    if (!error) {
        RType::Game::Entity::Player new_client(next_client_id_++, socket);
        add_client(std::make_shared<RType::Game::Entity::Player>(new_client));
        start_read(new_client);
    }
    start_accept(); // Accept the next connection
});
```

- **Asynchronous Acceptance**: Uses `boost::asio::async_accept` to handle incoming connections.
- **Client Assignment**: Each new client is assigned a unique ID.

---

## **3. Message Handling**

Network messages are handled using the **`rfcArgParser::DataPacket`** structure.

### **Message Serialization**

```cpp
rfcArgParser::DataPacket packet = rfcArgParser::SerializePacket("connect", rfcArgParser::CreateObject(data));
```

- **`SerializePacket`**: Formats a command and its arguments for transmission.
- **`CreateObject`**: Converts a key-value map into a JSON-like string.

---

### **Message Sending**

1. **Unicast (Single Client)**:
   ```cpp
   send_message(client_id, receiver_id, packet);
   ```

2. **Multicast (Multiple Clients)**:
   ```cpp
   send_multicast(packet, {excluded_client_ids});
   ```

3. **Broadcast (All Clients)**:
   ```cpp
   send_broadcast(packet);
   ```

---

## **4. Command Processing**

The `Command` class processes client messages and triggers the appropriate actions:

### **Command Registration**

```cpp
commands_["position"] = [this](int client_id, const std::string &args) { position(client_id, args); };
commands_["shoot"] = [this](int client_id, const std::string &args) { shoot(client_id, args); };
```

### **Example: Updating Player Position**

```cpp
void Command::position(int client_id, const std::string &args)
{
    auto data = rfcArgParser::ParseObject(args);
    int x = std::stoi(data["x"]);
    int y = std::stoi(data["y"]);

    auto player = tcp_.get_client_ptr(client_id);
    player->setPosition({x, y});
    
    auto packet = rfcArgParser::SerializePacket("p_position", data_str);
    tcp_.send_broadcast(packet);
}
```

- Parses the position data.
- Updates the player's position.
- Broadcasts the new position to all clients.

---

## **5. Room Management**

Rooms organize game sessions and manage players:

- **Creating a Room**:
   ```cpp
   add_room(0, "First Room");
   ```

- **Adding a Player to a Room**:
   ```cpp
   add_player_to_room(room_id, player_id);
   ```

- **Starting a Room**:
   ```cpp
   start_room(0);
   ```

---

# **Workflow Example**

1. **Client Connection**:
   - The server accepts a new connection.
   - A unique ID is assigned, and the client is notified.

2. **Command `shoot`**:
   - The client sends a "shoot" command with position arguments.
   - The server processes the command and adds a new projectile to the player's shoot list.
   - The server broadcasts the updated projectile information to other clients.

3. **Client Disconnection**:
   - The server detects a client disconnect.
   - The client is removed, and other clients are notified.

---

# **Message Transmission Workflow**

1. **Serialization**:  
   Commands and arguments are formatted into a `DataPacket`.

2. **Asynchronous Sending**:  
   Messages are sent using `boost::asio::async_write`.

3. **Reception**:  
   The server processes incoming data and delegates it to the `Command` class.

---

# **Conclusion**

The **network system** in R-Type uses `Boost.Asio` for asynchronous communication to handle multiple clients efficiently. The server manages player connections, rooms, and command processing while ensuring data synchronization across all clients. This design ensures modularity, scalability, and smooth multiplayer gameplay.