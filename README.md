# LostIt / FindX - Campus Lost & Found Portal

A small full-stack lost-and-found app: an Express + MongoDB REST API with JWT authentication and admin/user roles, and a single-page vanilla HTML/CSS/JavaScript frontend. (The README title says "LostIt"; the page title in `index.html` says "FindX". Same project.)

## What it does

- Users log in, report lost or found items, browse and filter listings, and see their own reports.
- Admins have a separate admin panel to manage all reports and create users.
- Items can be marked as claimed (with claimant name and contact).

## Architecture

```mermaid
flowchart LR
    B["Browser: index.html + vanilla JS"] -->|"fetch + Bearer JWT, http://localhost:3000/api"| S["Express server.js"]
    S --> A["routes/auth.js"]
    S --> I["routes/items.js"]
    S --> C["routes/claims.js"]
    A --> M[("MongoDB via Mongoose: User, Item, Claim")]
    I --> M
    C --> M
    I --> W["middleware/auth.js: JWT verify"]
```

## Features

| Feature | Where |
|---|---|
| JWT login (8 hour expiry), bcrypt password hashing | `lost-and-found-backend/routes/auth.js` |
| First user can be created without a token (bootstrap); afterwards only admins can register users | `routes/auth.js` (`/register`, `User.countDocuments()` check) |
| Role-based access: admin / user | `routes/auth.js`, `routes/items.js`, `index.html` (`canAccessView`) |
| Owner-or-admin check on item update and delete | `routes/items.js` (`PUT`, `DELETE /:id`) |
| Item categories (Electronics, ID/Cards, Keys, Clothing, Books, Other) and statuses (Lost, Found, Claimed) | `models/Item.js` |
| Search, status and category filters in the UI | `index.html` |
| Session handling via `sessionStorage` | `index.html` |

## Tech stack

From `lost-and-found-backend/package.json`: Node.js, Express 4, Mongoose 8, jsonwebtoken, bcryptjs, cors, dotenv (nodemon for dev). Frontend: plain HTML, CSS (`styles.css`) and JavaScript in `index.html`; no build step.

## API endpoints (10)

Base URL: `http://localhost:3000/api` (port from `PORT`, default 3000).

| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | `/auth/register` | None for the very first user; admin JWT afterwards | Create a user (`username`, `password`, `role` = `admin` or `user`) |
| POST | `/auth/login` | None | Returns `{ token, username, role }`; body needs `username`, `password`, `role` |
| GET | `/items` | None | List all items, newest first |
| GET | `/items/mine?name=<username>` | None | List items reported by that name (case-insensitive exact match) |
| POST | `/items` | JWT | Create an item; reporter is taken from the token |
| PUT | `/items/:id` | JWT, owner or admin | Update an item |
| DELETE | `/items/:id` | JWT, owner or admin | Delete an item |
| POST | `/claims` | None | Create a claim record |
| GET | `/claims` | None | List claims |
| PUT | `/claims/:id` | None | Set claim status to `approved` or `rejected` (approval marks the item as Claimed) |

## Getting started

Prerequisites: Node.js, npm, and a MongoDB instance (local or hosted).

```bash
git clone https://github.com/Kartik-1902/Lost-and-found-portal.git
cd Lost-and-found-portal/lost-and-found-backend
npm install
```

Create `lost-and-found-backend/.env` with the variables the code reads (`server.js`, `routes/*.js`, `middleware/auth.js`):

```bash
MONGO_URI=<your-mongodb-connection-string>
PORT=3000
JWT_SECRET=<generate-a-long-random-secret>
```

An `.env.example` with these placeholders is proposed in a separate pull request; until it is merged, create the file by hand.

```bash
npm start        # node server.js
npm run dev      # nodemon server.js
```

Create the first admin (one-time; no token needed while the user collection is empty):

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"<admin-username>","password":"<choose-a-password>","role":"admin"}'
```

Serve the frontend from the repository root and open it in a browser:

```bash
npx http-server .
```

Log in with "Access Type" set to match the account's role. Admins land on the admin panel (where they can create users); users get browse, report and my-reports views.

## Limitations

- Local only: the frontend hard-codes `const API_BASE = 'http://localhost:3000/api'` in `index.html`. There is no deployment.
- No automated tests and no CI.
- Claim endpoints (`routes/claims.js`) have no authentication, and the UI does not use them (marking an item as claimed goes through `PUT /items/:id`). As written, `POST /claims` passes `contactInfo` and `proof`, which `models/Claim.js` does not define, and omits the schema's required `reporterName`, so claim creation is expected to fail validation. Treat the claims API as unfinished.
- `GET /items/mine` identifies the user by a query-string name, not by the token.
- `cors()` is enabled for all origins; no rate limiting.
- `multer` is a dependency but is not used in the code, so there are no image uploads.
- Early-stage student project; not production hardened.

## Contributors

Commits are by Kartik-1902 and a second author name, "Kartik Paresh Dhingani" (apparently the same person under a different git identity). No other contributors appear in the git history.
