# Real-Time Collaborative Platform

Real-Time Collaborative Platform is a shared Markdown writing app where people can edit documents and chat in the same room.

## Features
- Live Markdown editing with concurrent changes merged automatically
- Room-based collaboration with participant presence, typing indicators, live cursors, and selection highlights
- Room chat with live message delivery and saved message history
- Shared document titles and content, automatically saved for each room
- Markdown preview, word count, and PDF export through the browser's print dialog
- Room links for inviting users

## Tech Stack
- JavaScript
- TypeScript
- HTML
- CSS
- React
- Vite
- Node.js
- Express.js
- SQLite
- Socket.IO
- Yjs

## How It Works
Yjs merges document edits, and Socket.IO syncs room presence, cursors, and chat. Documents and chat history are stored per room in SQLite; new participants receive the latest 100 messages. Rooms have no sign-in, so anyone with a room link can join. This is a demo, so avoid sharing sensitive content.

## Getting Started
### Prerequisites
- Node.js

### Installation

1. Clone the repository and install backend dependencies from the project root:
```bash
git clone https://github.com/mohamedaradaib/Collaborative-Editor
cd Collaborative-Editor
npm install
```

2. Install frontend dependencies:
```bash
npm --prefix frontend install
```

### Run the Application

Open two terminals from the project root.

#### Terminal 1: Start the backend
```bash
npm start
```

#### Terminal 2: Start the frontend
```bash
npm --prefix frontend run dev -- --host 0.0.0.0
```

## Live Demo

## Screenshots

## License
Distributed under the MIT License. See [LICENSE](./LICENSE) for more information.