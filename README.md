# LinkIDE 🖥️

> A real-time collaborative code editor with AI-powered completions, sandboxed code execution, and secure authentication — built for developers who want to code together, instantly.

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![Socket.io](https://img.shields.io/badge/Socket.io-4-white?logo=socket.io&logoColor=black)](https://socket.io/)
[![Docker](https://img.shields.io/badge/Docker-required-blue?logo=docker)](https://www.docker.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green?logo=mongodb)](https://www.mongodb.com/atlas)

---

## What is LinkIDE?

LinkIDE lets multiple developers open the same editor in a browser and write code together — like Google Docs, but for code. You can:

- **Edit together** — changes from any user appear instantly for everyone in the room
- **Run code** — execute JavaScript, Python, or C++ right in the browser (inside Docker containers, safely isolated)
- **Get AI help** — Gemini AI suggests completions at your cursor as you type
- **Chat** — a built-in chat panel so you don't need a separate tab for communication
- **Sign in securely** — via Google or a Magic Link (no password needed)

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [How the Architecture Works](#how-the-architecture-works)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Environment Setup](#environment-setup)
- [Running Locally](#running-locally)
- [Supported Languages](#supported-languages)
- [Common Issues](#common-issues)
- [Author](#author)

---

## Features

| Feature | Description |
|---|---|
| Real-time collaboration | Every keystroke is broadcast to all room members via Socket.io |
| AI completions | Gemini API generates context-aware code suggestions inline in Monaco Editor |
| Code execution | Code runs in isolated Docker containers — no risk to your machine |
| Google OAuth | One-click sign-in with your Google account |
| Magic Link auth | Sign in via email — no password required |
| Persistent sessions | Sessions stored in MongoDB so you stay logged in |
| In-room chat | Text chat panel alongside the editor |
| VS Code-like UI | Monaco Editor with a dark theme and multi-pane layout |

---

## Tech Stack

### Frontend (`linkide-frontend/`)

| Library | Purpose |
|---|---|
| [Next.js 16](https://nextjs.org/) | React framework — handles routing, API routes, SSR |
| [React 19](https://react.dev/) | UI components |
| [Tailwind CSS 4](https://tailwindcss.com/) | Utility-first styling |
| [Monaco Editor](https://microsoft.github.io/monaco-editor/) | The VS Code editor engine, embedded in the browser |
| [Socket.io-client 4](https://socket.io/) | Connects to the backend for real-time sync |
| [NextAuth v4](https://next-auth.js.org/) | Authentication (Google OAuth + Magic Link via email) |
| [@google/genai](https://ai.google.dev/) | Calls the Gemini API for AI completions |
| [Mongoose](https://mongoosejs.com/) | MongoDB object modeling for session storage |

### Backend (`linkide-backend/`)

| Library | Purpose |
|---|---|
| [Express 5](https://expressjs.com/) | HTTP server |
| [Socket.io 4](https://socket.io/) | WebSocket server — manages rooms and broadcasts edits |
| [Dockerode](https://github.com/apocas/dockerode) | Node.js Docker API — spins up containers to run code |
| [Mongoose](https://mongoosejs.com/) | MongoDB connection |
| [uuid](https://github.com/uuidjs/uuid) | Generates unique IDs for execution containers |

---

## How the Architecture Works

```
Browser (User A)                    Browser (User B)
     │                                    │
     │  Monaco Editor                     │  Monaco Editor
     │       │                            │       │
     └──── Socket.io ──────────────────── Socket.io ──┘
                          │
                   linkide-backend
                   (Express + Socket.io)
                          │
              ┌───────────┴───────────┐
              │                       │
         Room state               Dockerode
         (in memory)          (spawns containers)
                                      │
                               ┌──────┴──────┐
                               │  Docker     │
                               │  Container  │  ← runs user code
                               └─────────────┘

Browser also calls Next.js API routes:
  /api/auth/[...nextauth]  → NextAuth (Google OAuth, Magic Link)
  /api/gemini-inline       → Gemini AI completions
```

**Execution flow when you click Run:**
1. Frontend sends code + language to the backend via Socket.io
2. Backend writes the code to a temp file
3. Dockerode spins up the appropriate container (`node`, `python3`, or `g++`)
4. Output is streamed back to the frontend's terminal panel in real time
5. Container is destroyed after execution

---

## Project Structure

```
LinkIDE/
├── linkide-frontend/               # Next.js application
│   ├── src/
│   │   ├── app/
│   │   │   ├── page.js             # Landing page
│   │   │   ├── layout.js           # Root layout (wraps app with AuthProvider)
│   │   │   ├── daashboard/         # Dashboard — create or join a room
│   │   │   ├── room/[roomId]/      # The collaborative editor page
│   │   │   └── api/
│   │   │       ├── auth/[...nextauth]/   # NextAuth sign-in/sign-out handlers
│   │   │       └── gemini-inline/        # POST endpoint for AI completions
│   │   ├── components/
│   │   │   ├── AuthProvider.js     # Provides session context to the whole app
│   │   │   ├── EditorContainer.js  # Monaco editor wired up to Socket.io
│   │   │   ├── TerminalPanel.js    # Shows code execution output
│   │   │   └── ChatPanel.js        # In-room chat UI
│   │   └── lib/
│   │       └── mongodb.js          # Reusable MongoDB connection (avoids reconnects in dev)
│   ├── .env.local                  # Your secrets — never commit this
│   └── package.json
│
└── linkide-backend/                # Express + Socket.io server
    ├── server.js                   # Socket.io events, room state, execution trigger
    ├── runner.js                   # Docker container logic (create → run → stream → destroy)
    ├── .env                        # Backend secrets — never commit this
    └── package.json
```

---

## Prerequisites

Install these before you begin:

1. **[Node.js 18+](https://nodejs.org/)** — JavaScript runtime
2. **[npm 9+](https://www.npmjs.com/)** — comes with Node.js
3. **[Docker Desktop](https://www.docker.com/products/docker-desktop/)** — required to execute code in containers. Must be **running** when you use the editor.
4. **[MongoDB Atlas](https://www.mongodb.com/cloud/atlas)** — free tier is fine. You need a connection URI.
5. **[Google Cloud OAuth credentials](https://console.cloud.google.com/)** — for Google sign-in. Create an OAuth 2.0 client, set the redirect URI to `http://localhost:3000/api/auth/callback/google`.
6. **[Gemini API key](https://aistudio.google.com/app/apikey)** — free tier available.
7. **Gmail App Password** — for Magic Link emails. [How to create one](https://support.google.com/accounts/answer/185833).

---

## Environment Setup

You need two `.env` files — one for the frontend and one for the backend.

### Frontend — create `linkide-frontend/.env.local`

```env
# NextAuth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=<generate with: openssl rand -base64 32>

# MongoDB (used by NextAuth to store sessions)
MONGODB_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/linkide_db

# Google OAuth
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Magic Link email
EMAIL_SERVER_HOST=smtp.gmail.com
EMAIL_SERVER_PORT=465
EMAIL_SERVER_USER=your_email@gmail.com
EMAIL_SERVER_PASSWORD=your_gmail_app_password
EMAIL_FROM="LinkIDE <no-reply@yourdomain.com>"

# Gemini AI
GEMINI_API_KEY=your_gemini_api_key
```

### Backend — create `linkide-backend/.env`

```env
PORT=5000
MONGODB_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/linkide_db
FRONTEND_URL=http://localhost:3000
```

---

## Running Locally

### Step 1 — Clone the repo

```bash
git clone https://github.com/MADHURIMAPANIGRAHI/LinkIDE.git
cd LinkIDE
```

### Step 2 — Set up environment files

Create the two `.env` files described above in their respective folders.

### Step 3 — Start Docker Desktop

Make sure Docker Desktop is open and running. You'll see it in your system tray. The backend needs Docker to execute code.

### Step 4 — Start the backend

```bash
cd linkide-backend
npm install
node server.js
```

You should see: `Server running on port 5000`

### Step 5 — Start the frontend

Open a **new terminal window**:

```bash
cd linkide-frontend
npm install
npm run dev
```

You should see: `ready - started server on http://localhost:3000`

### Step 6 — Open the app

Go to [http://localhost:3000](http://localhost:3000) in your browser.

---

## Using the Editor

1. **Sign in** — click "Sign in with Google" or enter your email for a Magic Link.
2. **Create a room** — from the dashboard, click "Create Room". You'll get a unique room ID.
3. **Share the room ID** — send it to a collaborator. They paste it into "Join Room".
4. **Write code together** — everyone sees each other's changes in real time.
5. **Get AI suggestions** — trigger the AI shortcut in the editor to get Gemini completions at your cursor.
6. **Run the code** — click "Run". Output appears in the terminal panel at the bottom.

---

## Supported Languages

| Language | Docker Image Used | How It Runs |
|---|---|---|
| JavaScript | `node` | `node file.js` |
| Python | `python` | `python3 file.py` |
| C++ | `gcc` | `g++ file.cpp -o out && ./out` |

---

## Common Issues

**Docker not found / execution fails**
- Make sure Docker Desktop is open and running before clicking Run.
- On first use, Docker will pull the language images (`node`, `python`, `gcc`). This takes a minute.

**Magic Link email not arriving**
- Check your spam folder.
- Make sure `EMAIL_SERVER_PASSWORD` is a Gmail **App Password**, not your regular Gmail password.
- Ensure 2FA is enabled on your Google account (required for App Passwords).

**Google sign-in redirect error**
- In [Google Cloud Console](https://console.cloud.google.com/), add `http://localhost:3000/api/auth/callback/google` to your OAuth client's Authorized Redirect URIs.

**MongoDB connection error**
- Make sure your IP is whitelisted in MongoDB Atlas (Network Access → Add IP Address → Allow from anywhere for dev).

**Frontend can't reach backend**
- Ensure the backend is running on port 5000.
- Check that `FRONTEND_URL=http://localhost:3000` is set in `linkide-backend/.env` (this controls CORS).

---

## Author

Built by [Madhurima Panigrahi](https://github.com/MADHURIMAPANIGRAHI)
