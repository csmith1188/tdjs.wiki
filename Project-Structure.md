# Project Structure

The `tdjs` project is designed with a modular and scalable architecture to ensure maintainability, ease of development, and flexibility for future enhancements. Below is a comprehensive breakdown of the key components and their roles in the project:

## 1. Root Directory
The root directory provides the foundation for the project and includes essential files and configurations:
- **`app.js`**: The main entry point for the server. This file initializes the server, configures middleware, sets up routes, and integrates real-time communication with Socket.IO.
- **`package.json` & `package-lock.json`**: These files define the project dependencies, metadata, and scripts for development and production environments.
- **Database**: The SQLite database file (`data/Database.db`) is also located here under the `data/` directory, storing persistent data such as user accounts.

## 2. Public Directory
The `public/` directory contains all static assets that are served directly to clients. These include:
- **CSS**: Stylesheets for the frontend user interface.
- **JavaScript**: Client-side scripts for game logic and interactivity.
- **Images and Assets**: Any additional static resources such as images or icons used in the game.

## 3. Views Directory
The `views/` directory contains EJS (Embedded JavaScript) templates used for rendering dynamic HTML pages. These templates allow the server to pass data to the frontend efficiently. Examples include:
- **Game Views**: Templates for displaying the game interface.
- **Login Views**: Templates for login and authentication pages.

## 4. Modules Directory
The `modules/` directory houses the core functionality of the server. It is subdivided into smaller modules, each responsible for a specific aspect of the application:
- **`routes.js`**:
  - Manages HTTP routes for the application, including login, logout, and game-related endpoints.
  - Handles both GET and POST requests, ensuring secure and efficient communication between the client and server.
- **`socket.js`**:
  - Manages WebSocket connections via Socket.IO, enabling real-time communication for multiplayer gameplay.
  - Handles events such as player actions and game state updates.

## 5. Database
The SQLite database is located in the `data/` directory. It is used to store persistent data required for the application, such as:
- **User Data**: Information about registered players, including credentials and session tokens.

## 6. Server Configuration
The server is configured in `app.js` and integrates several key libraries to provide robust functionality:
- **Express**: Used for routing and middleware.
- **Socket.IO**: Integrated for real-time communication.
- **SQLite3**: Used for database interactions.
- **EJS**: Render dynamic HTML pages.

## 7. Static Assets
All static assets like images, JavaScript files, and CSS stylesheets are stored under the `public/` directory. These are served using the Express static middleware and are directly accessible by the client.

## 8. Middleware
The server uses several middleware configurations:
- **Session Management**: Configured using `express-session` with `connect-sqlite3` as the session store.
- **Static File Serving**: Configured using Express to serve files from the `public/` directory.
- **Socket.IO Middleware**: Ensures session data is accessible during WebSocket communication.

## 9. Possible Extensions
The modular structure of the project makes it highly extensible:
- New game modes or features can be added by creating additional modules in the `modules/` directory.
- Additional routes can be defined in `routes.js` to handle new pages or API endpoints.
- Static assets related to new features can be added to the `public/` directory without affecting existing functionality.