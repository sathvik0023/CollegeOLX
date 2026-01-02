## CollegeOLX

Modern campus marketplace built with a Spring Boot + MongoDB backend and a React (CRA) frontend. Students can list items for sale, browse approved listings, and admins can review and approve or reject products.

## Tech Stack
- **Backend**: Spring Boot 3.1, Java 21, Spring Web, Spring Security (permissive), Spring Data MongoDB, Lombok
- **Database**: MongoDB (Atlas or local)
- **Frontend**: React 18, CRA (react-scripts), Material UI (MUI), Axios, Formik + Yup, React Router v6, Framer Motion

## Monorepo Layout
- `collegeolx/`: Spring Boot backend
- `frontend/`: React frontend
- `pom.xml` and `src/main/resources/` at repo root appear unused (primary backend is under `collegeolx/`)

## Prerequisites
- Java 21 (e.g., Temurin 21)
- Maven 3.9+ (or use the Maven Wrapper included)
- Node.js 18 LTS and npm 9+
- MongoDB connection string (local or Atlas)

## Backend: Setup & Run
1. Configure MongoDB and server port in `collegeolx/src/main/resources/application.properties`:
   - `spring.data.mongodb.uri`: your MongoDB URI
   - `spring.data.mongodb.database`: database name
   - `server.port`: defaults to 8085
   - NOTE: Do not commit secrets. Prefer environment overrides or a local-only properties file.
2. From `collegeolx/`, run the API:
   - Windows: `mvnw.cmd spring-boot:run`
   - macOS/Linux: `./mvnw spring-boot:run`
3. API base URL (default): `http://localhost:8085/api`

### Backend Features
- Product CRUD (create, read, update by admin, soft approval states)
- Admin moderation (approve/reject)
- User registration and login (demo-only)

## Frontend: Setup & Run
1. From `frontend/`, install dependencies:
   - `npm install`
2. Start the app:
   - Windows (works as-is): `npm start`
   - macOS/Linux: if `npm start` fails due to OpenSSL, run `NODE_OPTIONS=--openssl-legacy-provider npm start`
3. App URL: `http://localhost:3000`
4. API URL is configured at `frontend/src/services/api.js` as `http://localhost:8085/api`. If you change the backend port or host, update this value.

## API Reference (current controllers)

Base URL: `http://localhost:8085/api`

### Auth (`UserController`)
- `POST /auth/register` — Register a user. For admin registration, include `role: "ADMIN"` and a valid `adminCode` (see Admin section).
- `POST /auth/login` — Login with `email` and `password`.

### Admin (`AdminController`)
- `POST /admin/login` — Hardcoded admin credentials (see Admin section) for demo access.
- `GET /admin/products/pending` — List products with status `PENDING`.
- `POST /admin/products/{productId}/approve` — Mark product as `APPROVED`.
- `POST /admin/products/{productId}/reject` — Mark product as `REJECTED`.
- `PUT /admin/products/{productId}` — Update product fields (title, description, price, category).
- `GET /admin/users` — List all users.
- `DELETE /admin/users/{userId}` — Delete a user.
- `GET /admin/stats` — Dashboard stats (e.g., total users, total students).

### Products (`ProductController`)
- `GET /products` — List all products.
- `GET /products/available` — List `APPROVED` products.
- `GET /products/status/{status}` — List products by status (`PENDING`, `APPROVED`, `REJECTED`).
- `GET /products/approved` — Alias for available products.
- `POST /products` — Create a product. Required: `title`, `description`, `price`. Defaults: `status=PENDING`, `createdAt=now`.

### Data Models
- `Product`:
  - `id`, `title`, `description`, `price` (decimal), `sellerId`, `category`, `status` (PENDING|APPROVED|REJECTED), `createdAt`
- `User`:
  - `id`, `name`, `email`, `password`, `role` (e.g., STUDENT|ADMIN), `adminCode` (for admin registration)

## Admin Access (Demo)
- Hardcoded admin login (Admin Dashboard):
  - Email: `sath123@gmail.com`
  - Password: `123`
- Admin registration route (`POST /auth/register`) also supports creating an admin with `role: "ADMIN"` and `adminCode: "ADMIN123"`, but the admin login used by the UI is based on the hardcoded credentials above.

## Security & CORS
- Global security currently permits all requests and enables permissive CORS. This is for development/demo only.
- Passwords are stored and compared in plaintext. There are no sessions or JWTs.
- Do not deploy as-is to production.

## Frontend Routing (high-level)
- Public: `LandingPage`, `Login`, `Register`
- Authenticated (non-admin): `Home`, `Dashboard`, `Buy`, `Sell` (`ProductForm`), `Favorites`
- Admin-only: `AdminDashboard`, `UserManagement`, `ProductManagement`

## Known Limitations / TODO
- Passwords are not hashed; no auth tokens or sessions.
- CORS is wide-open; tighten for production.
- Admin login uses hardcoded credentials; migrate to proper auth.
- Frontend references image upload endpoints in `frontend/src/services/api.js` (`/products/upload`, `/products/:id/images`) that are not implemented in the backend.
- Auth state persistence bug: `isAuthenticated` is read from `localStorage` but never written. Consider setting it on login.
- CRA v3 with React 18 is outdated; consider migrating to Vite or CRA v5 and removing the OpenSSL workaround.

## Development Tips
- Update `frontend/src/services/api.js` if the backend base URL changes.
- Use MongoDB Atlas or a local Mongo instance; ensure network/IP access is configured for Atlas.
- Prefer environment overrides for `spring.data.mongodb.uri` to avoid committing secrets.

## Scripts
- Backend (from `collegeolx/`):
  - Dev: `./mvnw spring-boot:run` (macOS/Linux) or `mvnw.cmd spring-boot:run` (Windows)
  - Build JAR: `./mvnw clean package`
- Frontend (from `frontend/`):
  - Dev: `npm start`
  - Build: `npm run build`

## License
No license specified.


