# Staywell frontend

React, Vite, Tailwind CSS, and React Router client for the Staywell hotel-booking app.

## Local development

1. Install dependencies with `npm install`.
2. Start the backend API and local MongoDB as described in the repository [README](../README.md).
3. Start the frontend with `npm run dev`. By default, the API client uses the current browser hostname on port 5000. To override it, copy `.env.example` to `.env.local` and set `VITE_API_URL`.

## Checks

- `npm run lint` runs Oxlint.
- `npm run build` creates the production site in `dist/`.

## Vercel deployment

Import the repository in Vercel and set the project root directory to `frontend`. Add `VITE_API_URL` as an environment variable, using the deployed API URL followed by `/api` (for example, `https://your-api.onrender.com/api`). `vercel.json` enables client-side route fallback.

The API must also allow the deployed Vercel origin in its `CLIENT_URL` environment variable. See the repository [deployment instructions](../README.md#deploying).
