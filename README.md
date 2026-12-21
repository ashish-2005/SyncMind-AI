# SyncMind AI

**Project and task management for teams working across multiple workspaces**

[Ashish Chaubey](https://github.com/ashish-2005) · B.Tech Computer Science, ABES Engineering College

[Features](#features) · [Engineering highlights](#engineering-highlights) · [Architecture](#architecture) · [Local setup](#local-setup) · [Verification](#verification) · [Roadmap](#roadmap)

SyncMind AI helps a team answer three questions before a stand-up. Who owns each task? What is overdue? What has the team finished? Members can switch workspaces, open a project and filter its tasks by assignee, status or priority.

**Current release** — The MERN application runs locally with email sign-in and a MongoDB Atlas database. AI planning and live collaboration are planned features.

## Features

| Workflow | What a team can do |
| --- | --- |
| Organize workspaces | Switch between teams, invite members by link and manage Owner, Admin and Member roles. |
| Plan projects | Create projects, assign tasks, set deadlines and choose Low, Medium or High priority. |
| Track delivery | Move tasks from Backlog through To Do, In Progress and In Review to Done. |
| Find work | Search and filter tasks by status, priority or assignee and browse results by page. |
| Review progress | Compare total, completed and overdue task counts on the dashboard. |

 ## Engineering Highlights

 ## Engineering Highlights

SyncMind AI combines session-based authentication, role-based access control, type-safe database operations, and schema-based validation to support collaborative project management.

 

### Session Management

The application uses Passport.js and Express Session for authentication and server-side session management. A session ID is stored in the browser cookie, while session data is maintained on the server. Protected routes verify user authentication before granting access. The logout process clears the active session to prevent unauthorized reuse.

[Server configuration](backend/src/index.ts) · [Authentication controller](backend/src/controllers/auth.controller.ts)

### Database and Type Safety

The application uses MongoDB Atlas with Mongoose for data modeling, schema validation, and database operations. TypeScript provides strict type checking across authentication services and database models. Authentication providers are defined using `as const` and `ProviderEnumType` to ensure type-safe database queries.

Asynchronous Mongoose middleware handles password hashing using bcrypt before storing user credentials. JSON transformations exclude sensitive fields such as refresh tokens from API responses.

[Provider definitions](backend/src/enums/account-provider.enum.ts) · [Login service](backend/src/services/auth.service.ts) · [User model](backend/src/models/user.model.ts) · [Account model](backend/src/models/account.model.ts)
### Data Validation and Development Tooling

The application uses Zod 4 for schema-based validation across the frontend and backend. React Hook Form integrates with Zod resolvers to validate task creation and editing, including task status, priority, and due dates. TypeScript provides additional compile-time checks to maintain code consistency and reliability.

The backend uses `tsx` for TypeScript execution, development workflows, and database role seeding. Dependency management includes npm security audits and compatibility checks. The latest frontend audit reported **zero known vulnerabilities**, and the production build completed successfully.

[Create task form](client/src/components/workspace/task/create-task-form.tsx) · [Edit task form](client/src/components/workspace/task/edit-task-form.tsx) · [Backend scripts](backend/package.json) · [Client packages](client/package.json)

## Architecture

```mermaid
flowchart TD
    A[React dashboard] -->|Axios request| B[Express API]
    B --> C[Session and identity checks]
    C --> D[Validation and workspace permissions]
    D --> E[Project and task services]
    E --> F[Mongoose models]
    F --> G[(MongoDB Atlas)]
```

When a member creates a task, the client sends the project ID, workspace ID and form values. The server identifies the user from the session, checks permissions and validates the request. The task service saves the record through Mongoose. The dashboard reads the updated data through the API.

| Layer | Technologies |
| --- | --- |
| User interface | React, TypeScript, React Router, Tailwind CSS, PostCSS, shadcn/ui, Lucide React |
| API requests and forms | Axios, TanStack Query, React Hook Form, Hook Form Resolvers, Zod |
| Server | Node.js, Express, TypeScript, tsx |
| Identity and sessions | Passport.js, express-session, bcrypt, Google OAuth integration |
| Data | MongoDB Atlas, Mongoose, transactions |
| Development | Vite, npm, ESLint, Git, VS Code |

<details>
<summary><strong>REST API reference</strong></summary>

The local server listens on `http://localhost:8000`. Replace path parameters such as `:workspaceId` with actual values. Protected routes require a valid session cookie.

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Start a session |
| GET | `/api/user/current` | Retrieve the signed-in user |
| POST | `/api/auth/logout` | End the session |
| POST | `/api/member/workspace/:inviteCode/join` | Join a workspace |
| GET | `/api/task/workspace/:workspaceId/all` | List workspace tasks |
| POST | `/api/task/project/:projectId/workspace/:workspaceId/create` | Create a task |
| PUT | `/api/task/:id/project/:projectId/workspace/:workspaceId/update` | Update a task |
| DELETE | `/api/task/:id/workspace/:workspaceId/delete` | Delete a task |

</details>

## Local setup

Use Node.js 22.21.0 or a compatible version, npm and a MongoDB development database that supports transactions. The API and client run in separate terminals.

### 1. Configure the API

Open PowerShell in the project root. These commands preserve an existing `.env` file.

```powershell
cd backend
npm ci
if (!(Test-Path .env)) { Copy-Item .env.example .env }
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Set `SESSION_SECRET` in `backend/.env` to the generated value. Enter your Atlas connection string in `MONGO_URI` and allow your current IP address in Atlas.

```dotenv
PORT=8000
NODE_ENV=development
BASE_PATH=/api
MONGO_URI=mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/syncmind_dev
SESSION_SECRET=REPLACE_WITH_GENERATED_SECRET
SESSION_EXPIRES_IN=1d
FRONTEND_ORIGIN=http://localhost:5173
GOOGLE_CLIENT_ID=REPLACE_WITH_GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET=REPLACE_WITH_GOOGLE_CLIENT_SECRET
GOOGLE_CALLBACK_URL=http://localhost:8000/api/auth/google/callback
FRONTEND_GOOGLE_CALLBACK_URL=http://localhost:5173/google/callback
```

For local email sign-in, leave nonempty placeholder values for the Google client ID and secret. Google sign-in requires real credentials and the exact backend callback URL registered with Google. Keep credentials out of Git and the client bundle.

### 2. Initialize a fresh database

**Skip this step if the database already has roles.** The [role seeder](backend/src/seeders/role.seeder.ts) clears the existing role records and recreates Owner, Admin and Member. Repeating it can break existing membership references.

```powershell
npm run seed
```

### 3. Start the backend

```powershell
npm run dev
```

Wait for MongoDB to connect. Keep this terminal running.

### 4. Start the frontend

Open a second PowerShell terminal in the project root.

```powershell
cd client
npm ci
if (!(Test-Path .env)) { Copy-Item .env.example .env }
```

Check that `client/.env` contains the API base URL.

```dotenv
VITE_API_BASE_URL=http://localhost:8000/api
```

```powershell
npm run dev
```

Open [localhost:5173](http://localhost:5173). If Vite uses a different port, update the frontend URLs in `backend/.env` and restart both processes.

## Verification

These results were recorded during local development. Dependency audit results can change as new advisories appear.

| Check | Command or evidence | Recorded result |
| --- | --- | --- |
| Database connection | Backend startup log | Connected to MongoDB Atlas |
| Role initialization | Seed transaction log | All three roles committed |
| Backend type check | `npx tsc --noEmit` in `backend` | Passed after the Mongoose migrationmigration |
| Client type check | `npx tsc -b` in `client` | Passed |
| Frontend build | `npm run build` in `client` | Passed with bundle-size and Zod annotation warnings |
| Client dependencies | `npm audit` in `client` | Zero findings at the last recorded check |

The final backend audit, Google OAuth callback, role enforcement across accounts and hosted session persistence still need verification.

### Two-account demo

1. Register an owner account and create **Storefront launch** in an empty workspace.
2. Create **Build checkout API** with status **In Progress** and **Review cart layout** with status **Done**. Give both future due dates.
3. Check that the dashboard shows **2 total, 1 completed and 0 overdue**.
4. Copy the invitation link. Sign in with a second account in an Incognito window, open the link and join the workspace.
5. Refresh the owner's member list. Assign the checkout task to the second account and filter by that assignee. Only the checkout task should appear.
6. Sign out of the second account and reopen the protected project URL. The app should ask for authentication.

## Roadmap

| Next feature | Expected behavior |
| --- | --- |
| Task dependency graph | Reject circular links and show which tasks a delayed prerequisite affects. |
| Live collaboration | Deliver comments, presence updates and deadline notifications. |
| AI project planning | Turn a brief into proposed tasks and dependencies for a manager to review before saving. |
| Meeting notes and search | Extract decisions and action items, then retrieve relevant documents within workspace permissions. |
| Deployment and testing | Add persistent session storage, automated integration tests and a deployment workflow. |
