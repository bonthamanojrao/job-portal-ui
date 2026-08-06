# Job Portal UI

A React 19 single-page application for a job portal, built with Vite 7, Tailwind CSS 4, and React Router 7. No backend — data is mocked and persisted to `localStorage`.

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or later
- npm (bundled with Node.js)

## Setup

```bash
# Clone the repository
git clone https://github.com/bonthamanojrao/job-portal-ui.git
cd job-portal-ui

# Install dependencies
npm install

# Start the dev server
npm run dev
```

The app will be available at the URL printed in the terminal (typically `http://localhost:5173`).

## Available Scripts

| Command           | Description                          |
| ----------------- | ------------------------------------ |
| `npm run dev`     | Start the Vite dev server            |
| `npm run build`   | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint`    | Run ESLint                           |

## Project Overview

- **Roles**: Job Seeker, Employer, and Admin, each with protected routes.
- **State management**: React Context — core contexts in `src/context/` (auth, applications, theme) and data-fetching contexts in `src/contexts/` (jobs, companies).
- **Data**: Mocked in `src/data/mockData.js` and served through `src/services/` with simulated async delays; state persists to `localStorage`.

See `CLAUDE.md` for detailed architecture notes.
