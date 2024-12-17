## **Table of Contents**

1. [Server Documentation](#1-server-documentation)  
2. [Comparative Study of the Network](#2-comparative-study-of-the-network-system)  
3. [Game](#3-game)  
4. [Network](#4-network)  
5. [RFC](#5-rfc)  

---

## **1. Server Documentation**

Welcome to the **Server Documentation** for the R-Type project. This documentation explains the architecture, components, and network system of the game server. Whether you are contributing to the codebase, debugging, or studying the system, this guide provides a comprehensive reference.

### **Purpose of the Server**  
The server is the core of the **R-Type** multiplayer game, managing:  
- Client connections (TCP/IP)  
- Game sessions and rooms  
- Player actions (movement, shooting)  
- Broadcasting updates to connected clients  

The server is designed to be scalable, efficient, and modular, ensuring smooth communication and gameplay.

---

## **2. Comparative Study of the Network**

This section presents an in-depth **comparative study of network libraries** used to implement the server. It explains why **Boost.Asio** was chosen for TCP/IP communication and compares it with alternatives.

---

## **3. Game**

The **Game** section details the server's interaction with gameplay components, including:  
- **Rooms**: Organize players into separate game sessions.  
- **Players**: Manage player states, positions, and actions.  
- **Monsters**: Handle enemies within game rooms.  
- **Commands**: Interpret client actions.

---

## **4. Network**

The **Network** section focuses on the technical implementation of the server's networking system using **Boost.Asio**. Key topics include:  

- **Connection Management**:  
  How the server accepts, reads, and writes client data.  
- **Message Handling**:  
  Use of the `rfcArgParser::DataPacket` structure for serialization and deserialization.  
- **Message Transmission**:  
   - **Unicast**: Sending messages to individual clients.  
   - **Multicast**: Sending messages to specific groups.  
   - **Broadcast**: Sending messages to all clients.  

---

## **5. RFC**

The **RFC** section describes the **Remote Function Call** protocol used for client-server communication. It defines:  

- **Packet Structure**:  
  Format of commands, arguments, and responses using `rfcArgParser`.  

Each command includes a detailed explanation, usage examples, and server response behavior.

---

## **Conclusion**

The Server Documentation serves as a guide to understanding the **R-Type** server's architecture, network management, and gameplay logic. Use the provided sections to gain insight into the server's implementation, make contributions, or troubleshoot issues.
