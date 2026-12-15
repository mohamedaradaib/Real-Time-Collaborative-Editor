# Real-Time Collaborative Editor

A real-time collaborative editor designed for multi-user collaboration and seamless team workflows.

## Features
- Live Markdown editing with concurrent changes merged automatically
- Room-based collaboration with participant presence, typing indicators, live cursors, and selection highlights
- Room chat with live message delivery and saved message history
- Shared document titles and content, automatically saved for each room
- GitHub-flavored Markdown preview, word count, and PDF export through the browser's print dialog
- Copyable room links for inviting collaborators

## Tech Stack
- JavaScript
- HTML
- CSS
- React
- Vite
- Node.js
- Express.js
- SQLite
- Socket.IO
- Yjs
- React Markdown

## How It Works
Yjs merges document edits, and Socket.IO syncs room presence, cursors, and chat. Documents and chat history are stored per room in SQLite; new participants receive the latest 100 messages. Rooms have no sign-in, so anyone with a room link can join. This is a demo, so avoid sharing sensitive content.

## Getting Started
### Prerequisites
- Node.js 18+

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

### Run a Collaboration Demo

Open two terminals from the project root.

#### Terminal 1: Start the backend
```bash
npm start
```

#### Terminal 2: Start the frontend
```bash
npm --prefix frontend run dev -- --host 0.0.0.0
```

Open the Vite URL `http://localhost:5173`.

## Live Demo

## Screenshots

## License
Distributed under the MIT License. See [LICENSE](./LICENSE) for more information.