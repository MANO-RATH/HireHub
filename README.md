# HireHub Frontend

HireHub is a job-search interface built with Next.js, React, and TypeScript.
This repository contains the frontend only. The backend API is not included.

## Run locally

Requirements: Node.js and npm.

```powershell
npm install
npm run dev
```

Open `http://localhost:3000`.

The home page includes sample listings and works without a backend. The
frontend reads `NEXT_PUBLIC_API_URL` from `.env.local`; set it to an available
API URL ending in `/api` for live listings, login, saved jobs, and applications.

## Checks

```powershell
npm run lint
npx tsc --noEmit
npm run build
```
