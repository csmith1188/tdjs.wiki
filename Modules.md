# Modules

The `tdjs` project is structured in a way that promotes modularity and separation of concerns. This page provides an overview of the key modules in the project and their respective responsibilities. Below are the primary modules and their functionality.

## Socket Module

The **Socket Module** is critical for enabling real-time communication between the server and clients. This module uses `Socket.IO` to handle WebSocket connections, allowing multiple players to interact simultaneously and ensuring smooth gameplay.

### Key Responsibilities
- Establishing and managing WebSocket connections.
- Handling real-time events such as:
  - Player actions.
  - Game state updates.
  - Broadcasting events to all or specific clients.
- Ensuring synchronization of game data between the server and connected clients.

### Features
- **Event Management:** Listens for specific events from clients and emits responses back to clients or groups of clients.
- **Broadcasting:** Sends updates (e.g., new game states) to all connected clients in real-time.
- **Error Handling:** Ensures the stability of WebSocket connections by handling disconnections and reconnections effectively.

### Example Events
- **Player Action Events:** Updates the server with actions performed by players (e.g., placing a tower, upgrading a tower).
- **Game State Updates:** Broadcasts the updated game state to all connected clients after a change occurs.

---

## Routes Module

The **Routes Module** is responsible for defining and handling HTTP endpoints for the project. It serves as the backbone for server-client communication via RESTful APIs and ensures that all requests are routed appropriately.

### Key Responsibilities
- Managing HTTP routes for both GET and POST requests.
- Handling endpoints related to:
  - User authentication (e.g., login, logout).
  - Game-related actions (e.g., retrieving game data, submitting updates).
- Interfacing with other modules to provide the necessary data or trigger server-side actions.

### Features
- **Authentication:** Routes related to user login and logout functionality.
- **Page Rendering:** Serves dynamic views using EJS (Embedded JavaScript) templates.
- **Error Handling:** Returns appropriate status codes and error messages for invalid requests.

### Example Routes
- **GET /login:** Renders the login page for users.
- **POST /login:** Processes login credentials and authenticates users.
- **GET /game:** Loads the main game interface for authenticated users.

---

These modules work together to provide the core functionality of the `tdjs` project. The **Socket Module** handles real-time interactions, while the **Routes Module** manages HTTP communication and page rendering. Together, they form the core foundation of the backend system.