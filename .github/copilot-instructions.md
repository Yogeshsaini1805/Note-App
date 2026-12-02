# Copilot instructions

## Project structure and architecture

This repository contains two independent npm projects; run commands from the relevant project directory.

- `backend/` is an ES-module Express API backed by MongoDB/Mongoose. `server.js` connects to the database and mounts `routes/userRoute.js` at `/user`. Routes delegate to `controllers/userController.js`; registration validation is in `validators/`, authentication is in `middleware/`, and persistence schemas are in `models/`.
- The backend implements account registration and email verification, login/logout, and password reset with email OTP. Email sending and the verification template are in `emailVerify/`. Login uses JWT bearer tokens and records a session in MongoDB.
- `frontend/` is a React/Vite SPA. `src/main.jsx` provides the shared user context and toast UI; `src/App.jsx` defines routes; pages implement the auth flows and make Axios requests to the API. Shared UI primitives are in `src/components/ui/`; Tailwind CSS and the Vite alias `@` (for `src/`) are configured in the frontend.
- The frontend currently calls `http://localhost:8000/user/...` directly. The API mount prefix is `/user`; keep the frontend API URL, backend `PORT`, and backend CORS origin aligned when changing local development settings. The backend defaults to port `3000`, while CORS allows `http://localhost:5173`.

## Build, lint, and run

Install dependencies separately in `backend/` and `frontend/` with `npm install`.

Frontend, from `frontend/`:

- `npm run dev` — start the Vite development server.
- `npm run build` — create the production build.
- `npm run lint` — lint all frontend JS/JSX files.
- `npx eslint src/pages/Login.jsx` — lint one file; replace the path to target another file.
- `npm run preview` — preview the production build.

Backend, from `backend/`:

- `npm run dev` — start the API with Nodemon.
- `npm start` — start the API with Node.

There is currently no test script or test suite in either project. The backend expects `MONGO_URI` and `SECRET_KEY`; email flows also use `MAIL_USER` and `MAIL_PASS`. `PORT` is optional.

## Codebase conventions

- Keep frontend and backend changes in their respective npm projects; there is no root-level workspace or shared package.
- Backend modules use native ES module imports/exports. Keep HTTP route wiring in `routes/`, request handling in `controllers/`, schemas in `models/`, and request validation in `validators/`.
- Authenticated API requests use an `Authorization: Bearer <token>` header. The auth middleware attaches the user and `userId` to the request for downstream handlers.
- Frontend routes live in `src/App.jsx`; auth pages use the shared context via `getData()` from `src/context/userContext.jsx`, Axios for API calls, and Sonner for toasts. Reuse the existing UI primitives and `@/` alias where appropriate.
