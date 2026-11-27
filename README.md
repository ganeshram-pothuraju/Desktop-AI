# Desktop AI

Desktop AI is a local-first desktop assistant built with Electron, React, and a Node.js server. It provides a chat interface with streaming AI responses, tool call visibility, and a workspace file-tree panel.

## Project Overview

This project runs as a desktop app (Electron) or in browser development mode, with a client UI connected to a backend over WebSocket. The backend orchestrates an AI agent using LangGraph and Google Gemini.

## Problem Statement

Many AI chat tools are cloud-hosted and not tailored for local desktop workflows. Desktop AI addresses this by keeping the app local, exposing workspace-aware capabilities, and providing transparent streaming/tool feedback in the interface.

## Key Features

- Real-time token streaming from the agent to the UI
- Thinking state and thought-stream event support in protocol
- Tool call and tool result rendering in chat responses
- Workspace file tree browsing from the side panel
- WebSocket-based bidirectional messaging between client and server
- Electron desktop runtime with Vite-powered frontend

## Technologies Used

- Frontend: React 18, TypeScript, Vite, Tailwind CSS, Framer Motion
- Desktop: Electron, electron-vite
- Backend: Node.js, Express, WebSocket (ws), TypeScript
- Agent/LLM: LangGraph, LangChain, Google Gemini integration
- Validation/Utilities: Zod, glob, dotenv

## System Architecture

```mermaid
flowchart LR
	U[User] --> C[Desktop AI UI<br/>React + Electron Renderer]
	C -->|WebSocket<br/>ws://localhost:3001/ws/agent| S[Node Server<br/>Express + ws]
	C -->|HTTP GET /api/filetree| S
	S --> A[LangGraph Agent]
	A --> T[Registered Tools]
	A --> G[Google Gemini Model]
	S --> C
```

### Runtime Components

- Client UI sends user messages and renders streaming/timeline events
- Server hosts REST endpoints and WebSocket agent channel
- Agent graph executes model + tools and streams outputs back to client

### WebSocket Protocol

Client to server:
- user:message

Server to client:
- agent:thinking
- agent:thought
- agent:token
- agent:tool_call
- agent:tool_result
- agent:done
- agent:error

## Project Folder Structure

```text
.
├── client/
│   ├── electron/
│   ├── public/
│   └── src/
│       ├── components/
│       │   ├── layout/
│       │   └── ui/
│       ├── hooks/
│       ├── lib/
│       └── types/
├── electron-main/
├── server/
│   └── src/
│       ├── agent/
│       │   └── tools/
│       └── ws/
├── package.json
└── README.md
```

## Installation And Setup

### Prerequisites

- Node.js 20+
- npm
- Google Gemini API key

### Install Dependencies

```bash
npm run install:all
```

### Environment Setup

Create a server environment file and add required values:

```bash
server/.env
```

Recommended variables:

- GEMINI_API_KEY=your_key_here
- GEMINI_MODEL_ID=gemini-3-flash-preview
- PORT=3001
- SILVER_WORKSPACE=path_to_workspace
- SEARCH_API_KEY=optional_for_web_search_tool

## How To Run The Application

### Browser Development Mode

```bash
npm run dev
```

- Client: http://localhost:5173
- Server: http://localhost:3001

### Electron Desktop Mode

```bash
npm run electron:dev
```

## Dependencies And Requirements

Workspace-level scripts:

- npm run install:all
- npm run dev
- npm run build
- npm run electron:dev

Core package groups:

- Root: concurrently, wait-on
- Client: react, react-dom, tailwindcss, framer-motion, electron-vite
- Server: express, ws, @langchain/langgraph, @langchain/google-genai, zod

## Screenshots

UI screenshots are not currently included in this repository.

Available image assets:

- client/logo.png
- client/src/assets/logo.png

## License

MIT
