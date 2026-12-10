# UCU Campus Lost & Found

A responsive React and Express application for reporting lost or found items, submitting private ownership claims, and reviewing claims as an administrator. The frontend works on desktop and mobile browsers.

## Features

- Browse, search, and filter lost and found reports.
- Submit ownership claims with private evidence for administrator review.
- Review claims and track item handovers as an administrator.
- Register and sign in with JWT authentication.
- View the project team from the login screen:
  Mawejje Alesha, Osire Samuel, Nangiro Apollo, Okumu Oscar Ebiru,
  Mulungi Favour Priscilla, and Nimusima Cuthbert.

## Project structure

```text
backend/      Express API, authentication, and MySQL access
database/     Production schema and local demo schema/seed
frontend/     Vite, React, and Tailwind CSS application
```

The GitHub repository is [ucu-lost-andfound/ucu_lost_and_found](https://github.com/ucu-lost-andfound/ucu_lost_and_found).

## Requirements

- Node.js and npm
- MySQL for local development

## Run locally

### 1. Create the local database

For a fresh local database only, import `database/schema_and_seed.sql` using HeidiSQL, MySQL Workbench, or another MySQL client. This script creates `ucu_lost_found` and inserts fictional demo records. Do not run it against an existing database; it is not an upgrade or reset script.

### 2. Configure and start the backend

From the project root, create `backend/.env` from the example file:

```powershell
Copy-Item backend\.env.example backend\.env
```

Fill in your local MySQL credentials, database name, and a private JWT secret. Then install dependencies and start the API in watch mode:

```powershell
Set-Location backend
npm install
npm run dev
```

The development command restarts the API when backend files change. For a production-style start, use `npm start`. The API listens on `http://localhost:5000`, and its health endpoint is `http://localhost:5000/health`.

### 3. Start the frontend

In another terminal:

```powershell
Set-Location frontend
npm install
npm run dev
```

Open the Vite URL printed in the terminal. In development, the frontend defaults to `http://localhost:5000/api`. To use another API address, set `VITE_API_URL` in the frontend environment, including the `/api` suffix, then restart Vite.

## Deployment

The database is hosted on Aiven, the API on Render, and the frontend on Vercel. The API and frontend are deployed separately from the same GitHub repository.

### 1. Create the MySQL database on Aiven

1. Sign in to [Aiven](https://aiven.io) and create a MySQL service.
2. Copy the host, port, user, password, and database name from the service's connection information.
3. Connect with a MySQL client, with SSL enabled, and import `database/schema.sql` once. It creates the `users`, `items`, and `claims` tables without demo accounts. Do not import `schema_and_seed.sql` into production.

### 2. Deploy the API on Render

1. Sign in to [Render](https://render.com) with GitHub and create a **Web Service** from this repository.
2. Set the root directory to `backend`, the build command to `npm install`, and the start command to `npm start`.
3. Under **Environment**, add:

   | Variable | Value |
   |---|---|
   | `DB_HOST` | Aiven host |
   | `DB_PORT` | Aiven port |
   | `DB_USER` | Aiven user |
   | `DB_PASSWORD` | Aiven password |
   | `DB_NAME` | The database that holds the imported tables |
   | `JWT_SECRET` | A new, long, random secret |
   | `NODE_ENV` | `production` |
   | `CORS_ORIGIN` | The Vercel frontend origin (see step 3) |

   Render supplies `PORT`, so do not set it yourself.
4. Deploy, then open `https://your-api.onrender.com/health`. A successful response is `{"status":"ok","database":"connected"}`. A `503` response means the API cannot reach MySQL.

### 3. Deploy the frontend on Vercel

1. Import the GitHub repository into [Vercel](https://vercel.com).
2. Set the root directory to `frontend`, the build command to `npm run build`, and the output directory to `dist`.
3. Add `VITE_API_URL` with the Render API URL and `/api` suffix, for example `https://your-api.onrender.com/api`.
4. Deploy and note the Vercel origin, such as `https://your-project.vercel.app`.
5. Set Render's `CORS_ORIGIN` to that exact origin, without a trailing slash, and redeploy the API. Separate multiple origins with commas.

Open the Vercel URL on a phone and a desktop, sign in, and confirm that API requests succeed in the browser's Network panel.

### 4. Create an administrator

Register your own account on the deployed app, then run this against the Aiven database:

```sql
UPDATE users SET role = 'ADMIN' WHERE email = 'your-admin-email@example.com';
```

Sign out and sign back in for the new role to take effect. Never use the demo accounts in production.

### Automatic deployments

Pushing to the connected GitHub branch triggers new deployments on Render and Vercel. Environment variable changes require a redeployment before they take effect.

### Free hosting limitations

- Render's free service sleeps after a period without traffic, so the first request afterwards can take about a minute.
- Images are stored under `backend/uploads`. On Render's free service these files are lost on restarts and redeployments. Use object storage if images must be kept.
- The Aiven service in this project runs on trial credits. Check that it stays active.

## Security and repository hygiene

- `.env`, `.env.*` (except `.env.example`), `node_modules`, build output, and uploaded files are ignored by Git.
- Set production secrets in Render and Vercel environment settings, not in source files.
- If real credentials were previously committed, rotate them before deploying.

## Troubleshooting

- **Health endpoint returns 503:** Check that the Aiven service is running, the `DB_*` variables are correct, SSL is enabled for the connection, and the schema has been imported.
- **Browser reports a CORS error:** Set `CORS_ORIGIN` to the exact Vercel origin, then redeploy the API.
- **Frontend reports `VITE_API_URL` is not configured:** Add the variable in Vercel and redeploy. The URL must use HTTPS and end in `/api`.
- **Refreshing a page on Vercel shows 404:** Add a `vercel.json` file in `frontend` that rewrites all routes to `/index.html`.
- **Failed to fetch locally:** Start the API and check that local MySQL is running with the settings in `backend/.env`.
- **Uploaded images disappear:** See the free hosting limitations above.
