# PulseWorks AI — Frontend

React 18, Vite, Tailwind CSS, and Socket.IO Client frontend for the PulseWorks AI task collaboration application.

## Requirements
- Node.js 20+ and npm
- Running backend API (default: `http://localhost:5000`)

## Setup

```bash
npm install
```

### Environment Variables (optional)

Create a `.env` file in `frontend/` if your backend is not running at `http://localhost:5000`:

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `VITE_API_URL` | No | `http://localhost:5000/api` | Base URL for Axios API requests (the `/api` suffix is stripped for Socket.IO connections) |

## Scripts

- `npm run dev` — Start the Vite dev server on `http://localhost:5173`
- `npm run build` — Build production bundle into `dist/`
- `npm run preview` — Preview the production build locally

## Features

- Authentication (register / login / logout with HttpOnly cookie sessions)
- Workspace dashboard with task status metrics and live updates via Socket.IO
- Task management (create, search, filter by status, update status, delete for admins)
- Task detail view with file attachments (PNG, JPG, PDF) and AI summarization
- Real-time team chat, notifications, settings, and admin user management

## Folder Structure

```text
frontend/
  index.html
  vite.config.js
  src/
    api.js        Axios client configured with credentials
    App.jsx       Routes, layout, pages, and Socket.IO listeners
    index.css     Application styles
    main.jsx      React root mount
```
