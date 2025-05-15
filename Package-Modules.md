# Package Modules

This section provides detailed explanations of the modules used in the `tdjs` project, including examples of their usage in the code and links for further investigation.

---

## connect-sqlite3
- **Description**: Provides a SQLite-based session store for Express applications. It allows session data to persist in a SQLite database, which is useful for maintaining user sessions across server restarts.
- **Usage in `tdjs`**:
  ```javascript
  const session = require('express-session');
  const SQLiteStore = require('connect-sqlite3')(session);

  const sessionMiddleware = session({
      store: new SQLiteStore,
      secret: 'Updated Boilerplate',
      resave: false,
      saveUninitialized: true,
      cookie: { secure: false }
  });

  app.use(sessionMiddleware);
  ```
The `sessionMiddleware` ensures user session data (e.g., login state) is stored in a SQLite database for persistence.
- **Learn More**: [connect-sqlite3 on npm](https://www.npmjs.com/package/connect-sqlite3)

---

## EJS (Embedded JavaScript Templates)
- **Description**: A templating engine that allows embedding JavaScript into HTML. It is commonly used to generate dynamic web pages.
- **Usage in `tdjs`**:
  ```javascript
  const express = require('express');
  const app = express();
  app.set('view engine', 'ejs');

  app.get('/', (req, res) => {
    res.render('index', { message: 'Welcome to TDJS!' });
  });
  ```
EJS templates are used to render pages dynamically, such as the login page or the game interface:
- Example: Rendering the homepage using a template in the `views` directory.
- **Learn More**: [EJS on npm](https://www.npmjs.com/package/ejs)

---

## Express
- **Description**: A fast, unopinionated web framework for Node.js. It provides routing, middleware, and HTTP utilities.
- **Usage in `tdjs`**:
  ```javascript
  const express = require('express');
  const app = express();

  // Define a route
  app.get('/', (req, res) => res.send('Welcome to TDJS!'));

  // Middleware for parsing URL-encoded data
  app.use(express.urlencoded({ extended: true }));

  // Serve static files
  const path = require('path');
  app.use(express.static(path.join(__dirname, 'public')));
  ```
Express is used to define routes, handle middleware, and serve static files.
- **Learn More**: [Express on npm](https://www.npmjs.com/package/express)

---

## express-session
- **Description**: Middleware for managing user sessions in Express applications. It supports various session stores and provides session data persistence.
- **Usage in `tdjs`**:
  ```javascript
  const session = require('express-session');
  const SQLiteStore = require('connect-sqlite3')(session);

  const sessionMiddleware = session({
    store: new SQLiteStore,
    secret: 'Updated Boilerplate',
    resave: false,
    saveUninitialized: true,
    cookie: { secure: false }
  });

  app.use(sessionMiddleware);
  ```
Sessions are used for managing user authentication states, such as login and logout.
- **Learn More**: [express-session on npm](https://www.npmjs.com/package/express-session)

---

## jsonwebtoken
- **Description**: A library to generate and verify JSON Web Tokens (JWTs), a secure way of transmitting information between parties.
- **Usage in `tdjs`**:
  ```javascript
  const jwt = require('jsonwebtoken');

  // Generating a token
  const token = jwt.sign({ userId: 123 }, 'your-secret-key', { expiresIn: '1h' });

  // Verifying a token
  jwt.verify(token, 'your-secret-key', (err, decoded) => {
    if (err) {
        console.error('Token verification failed:', err);
    } else {
        console.log('Decoded token:', decoded);
    }
  });
  ```
JWTs are commonly used for user authentication and secure data exchange.
- **Learn More**: [jsonwebtoken on npm](https://www.npmjs.com/package/jsonwebtoken)

---

## socket.io
- **Description**: A library that enables real-time, bidirectional communication between web clients and servers. It supports WebSockets and other fallback protocols.
- **Usage in `tdjs`**:
  ```javascript
  const socketIo = require('socket.io');
  const io = socketIo(server);

  io.on('connection', (socket) => {
    console.log('A user connected');

    socket.on('message', (msg) => {
        console.log('Message received:', msg);
        io.emit('message', msg); // Broadcast the message to all clients
    });

    socket.on('disconnect', () => {
        console.log('A user disconnected');
    });
  });
  ```
Socket.IO is used for handling real-time features like live game updates.
- **Learn More**: [socket.io on npm](https://www.npmjs.com/package/socket.io)