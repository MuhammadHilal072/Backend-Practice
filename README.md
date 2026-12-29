# Backend Practice

Node.js and Express practice exercises covering modules, npm packages, command-line arguments, and GET/POST requests.

## Overview

This repository collects small backend practice projects from my web development learning journey. It has two parts:

1. **`node-basics/`** — core Node.js practice: writing and importing modules, using a folder as a module, reading command-line arguments, and trying npm packages (`figlet`, `give-me-a-joke`, `random-words`).
2. **`express-get-post/`** — a small Express app with GET and POST routes on `/register` that read data from the query string and the request body.

These are learning exercises, not a production application.

## Topics Covered

- Node.js modules: `require`, `module.exports`, and using a folder (`fruits/`) as a module through its `index.js`
- ES module syntax: `import` / `export` (shown alongside CommonJS in the practice files — see Notes & Limitations)
- Command-line arguments with `process.argv`
- Installing and using npm packages (`figlet`, `give-me-a-joke`, `random-words`)
- Express basics: creating an app, `app.listen`, GET and POST routes
- Reading request data: `req.query` for GET requests and `req.body` for POST requests
- Body-parsing middleware: `express.urlencoded()` and `express.json()`

## Tech Stack

| Technology | Used for |
| --- | --- |
| Node.js | Running the practice scripts and the Express server |
| Express 5 | GET/POST routes in `express-get-post/` |
| npm | Installing dependencies (`figlet`, `give-me-a-joke`, `random-words`) |
| JavaScript (CommonJS and ES modules) | All practice code |

## Project Structure

```text
Backend-Practice/
├── node-basics/
│   ├── script.js          # Loops, process.argv, and module import practice
│   ├── math.js            # Module export practice (sum, mul, g, PI)
│   ├── fruits/            # Folder used as a module
│   │   ├── index.js       # Collects and exports the fruit modules
│   │   ├── apple.js
│   │   ├── banana.js
│   │   └── orange.js
│   ├── FigletDir/         # figlet package practice (index.js)
│   ├── MyProject/         # npm package practice (figlet, give-me-a-joke)
│   ├── random_words/      # random-words package practice (lockfile only)
│   └── package.json
├── express-get-post/
│   ├── index.js           # Express app: GET and POST /register on port 8080
│   └── package.json
├── .gitignore
└── README.md
```

## Prerequisites

- Node.js and npm installed. Check with `node --version` and `npm --version`.
- Each subproject has its own `package.json`, so dependencies are installed per folder, not once at the root.

## Getting Started / How to Run

### Express GET/POST app

```bash
cd express-get-post
npm install
npm start
```

The server runs on port **8080**. Then try:

- GET request: open `http://localhost:8080/register?username=hilal&password=1234` in your browser. The app reads `username` and `password` from `req.query` and sends them back in the response.
- POST request: send a POST request to `http://localhost:8080/register` with `username` and `password` in the body (form data or JSON, for example with Postman or `curl`). The app reads them from `req.body`.

```bash
curl -X POST http://localhost:8080/register -d "username=hilal&password=1234"
```

### Figlet practice

```bash
cd node-basics/FigletDir
npm install
npm start
```

This prints "Muhammad Hilal" as ASCII art using the `figlet` package.

### Node basics practice files

`node-basics/script.js` and `node-basics/math.js` are practice snippets that show CommonJS (`require` / `module.exports`) and ES module (`import` / `export`) styles side by side in the same files. Because the two styles are mixed, these files do not run end-to-end as they are. To try a snippet, copy one style into a separate file (with the matching `"type"` setting in `package.json`) and run it with `node <file>`.

The `fruits/` folder shows how a folder works as a module: `fruits/index.js` requires `apple.js`, `banana.js`, and `orange.js` and exports them together as an array.

## Notes & Limitations

- These are learning exercises. The Express app echoes back the `username` and `password` it receives to show how `req.query` and `req.body` work — this is only for practice and must never be done with real credentials in a real application.
- `node-basics/script.js` and `node-basics/math.js` mix CommonJS and ES module syntax in the same file, so they do not run as-is; they are kept as notes of both styles.
- `node-basics/MyProject/` and `node-basics/random_words/` contain only package files from npm package practice; there is no runnable entry file in those folders.
- There are no tests and no database in this repository.

## Future Improvements

- Split the CommonJS and ES module examples in `node-basics/` into separate runnable files.
- Add a small HTML form that submits to the Express `/register` route.
- Add input validation and proper error handling to the Express routes.

## Author

**Muhammad Hilal**

- GitHub: https://github.com/MuhammadHilal072
- LinkedIn: https://www.linkedin.com/in/muhammad-hilal-376197359/
