# LumaLeaf Frontend

The runnable frontend scaffold is in `frontend/frontend`. It uses React,
TypeScript, and Vite. The current page is the Vite starter screen; the LumaLeaf
product UI has not been implemented in this app yet.

## Requirements

- Node.js and npm

## Run locally

From the repository root:

```powershell
Set-Location frontend\frontend
npm install
npm run dev
```

Vite prints the local URL after the development server starts.

## Available scripts

Run these from `frontend/frontend`:

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Type-check and create a production build. |
| `npm run lint` | Run ESLint. |
| `npm run preview` | Preview the production build locally. |

In the current checkout, `npm run build` stops during Vite's PostCSS
configuration discovery with an `Unexpected end of JSON input` error. The
parent `frontend/package.json` is empty and needs to be corrected for the
production build to complete.

## Libraries

- React and React DOM for the UI.
- React Router for client-side routing.
- Axios for HTTP requests.
- TanStack Query for server-state management.
- Zustand for client-state management.
- Lucide React for icons.
- `clsx` and `tailwind-merge` for composing and merging utility class names.

## Source layout

- `frontend/frontend/src/App.tsx` contains the starter page.
- `frontend/frontend/src/main.tsx` mounts the React application.
- `frontend/frontend/src/assets/` contains the starter assets.

The project-level architecture and design links are in the repository
[README](../README.md).
