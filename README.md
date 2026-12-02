# Notes Backend (Part 3)

A simple Node.js and Express REST API for managing notes, built as part of Full Stack Open (Part 3).

## Prerequisites

- [Node.js](https://nodejs.org/) (with npm)

## Getting Started

1. Install dependencies:

```bash
npm install
```

2. Start the server:

```bash
npm start
```

Or run in development mode (automatically restarts on file changes):

```bash
npm run dev
```

The server runs on `http://localhost:3001` by default (or the port specified by the `PORT` environment variable).

## API Endpoints

- `GET /` — Basic welcome page
- `GET /api/notes` — Get all notes
- `GET /api/notes/:id` — Get a note by ID
- `POST /api/notes` — Create a new note (requires `content`, optional `important`)
- `DELETE /api/notes/:id` — Delete a note by ID
