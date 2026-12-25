# Chat Social App

A social chatting front end that lets users connect, add friends and join group conversations, with real-time messaging powered by Socket.IO for instant delivery and live updates.

## Tech stack

- HTML and CSS (`index.html`, `chat.html`, `css/`)
- Vanilla JavaScript (`js/index.js`, `js/chat.js`)
- Socket.IO client for real-time events
- `jwt-decode` for reading the signed-in user's token on the client

## Features

- Friend connections and group conversations
- Real-time message delivery with Socket.IO
- Separate sign-in page (`index.html`) and chat page (`chat.html`)
- Notification sounds in `sounds/` and avatar assets in `avatar/`

## Run locally

Install the client dependencies and serve the folder with any static file server:

```bash
npm install
npx serve .
```

Then open the local URL the server prints. Real-time features need the companion Socket.IO back end running and reachable from the client.

## Project structure

```text
.
├── index.html   # Sign-in page
├── chat.html    # Chat interface
├── css/         # Stylesheets
├── js/
│   ├── index.js # Sign-in logic
│   └── chat.js  # Chat and Socket.IO logic
├── avatar/      # Avatar assets
└── sounds/      # Notification sounds
```
