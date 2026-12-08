# Node.js Static File Server

A simple static file server built using Node.js's built-in modules. It serves HTML, CSS, JavaScript, and image files over HTTP without using any external frameworks like Express.

## Features

- Creates an HTTP server using Node.js's native `http` module.
- Serves static files from the project directory.
- Supports multiple file types using MIME types.
- Automatically serves `index.html` when accessing the root URL (`/`).
- Returns a 404 response when the requested file does not exist.
- Uses asynchronous file reading with Node.js's `fs` module.

## Tech Stack

- **Runtime:** Node.js
- **Modules:**
  - `http` – Creates and manages the HTTP server.
  - `fs` – Reads files from the filesystem.
  - `path` – Handles file paths and extensions.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/dewdropx/hc-nginx-demo.git
```

### 2. Navigate to the project directory

```bash
cd hc-nginx-demo
```

### 3. Start the server

```bash
node server.js
```

### 4. Open in your browser

Visit:

```text
http://localhost:3000
```

## How It Works

1. The server listens for incoming HTTP requests on port `3000`.
2. It determines the requested file based on the URL.
3. If the root URL (`/`) is requested, it serves `index.html`.
4. It identifies the file extension and assigns the appropriate MIME type.
5. It reads the requested file asynchronously using `fs.readFile()`.
6. If the file exists, it sends the file contents with an HTTP `200` response.
7. If the file does not exist, it returns an HTTP `404` response.

---

**Note:** This is a learning project built to understand how static file serving works internally using Node.js, before moving on to frameworks like Express.js.
