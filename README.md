# ShareRide 🚗 (WIP)

A full-stack web app that helps campus residents coordinate **shared taxi rides** to/from the airport by publishing time windows and locations, then surfacing compatible matches.

> **Status:** Work In Progress (WIP). Interfaces and APIs may change.

---

## Table of Contents
- [Features](#features)
- [Data Model (Conceptual)](#data-model-conceptual)
- [How to Use (Step-by-Step)](#how-to-use-step-by-step)
- [REST API](#rest-api)
  - [Auth & Sessions](#auth--sessions)
  - [User APIs](#user-apis)
- [Local Development](#local-development)
- [Deployment (AWS sketch)](#deployment-aws-sketch)
- [Security Notes](#security-notes)
- [Roadmap](#roadmap)
- [License](#license)

---

## Features

- Create an account and log in.
- Set **direction** (Airport ➜ Dorm or Dorm ➜ Airport).
- Pick **campus** & **airport** coordinates (presets or custom).
- Publish **earliest** & **latest** preferred meet times (time window).
- View a **public list** showing users (and optionally excluding yourself), sorted to help discover overlaps.
- Admin endpoint to list all users (for ops/debug).

---

- **Frontend:** React + TypeScript (Material UI). Talks to `/api/v1/*`.
- **Backend:** Spring Boot + Spring Security. Exposes REST endpoints. Session-based logout (`/logout`) in current WIP.
- **Database:** PostgreSQL (local dev) / AWS RDS (prod).
- **Infra (prod):** Nginx (TLS, reverse proxy) ➜ Spring Boot on EC2 ➜ RDS.

---

## Data Model (Conceptual)

> Exact DTO fields may evolve. This summarizes the *intent* behind the existing DTOs.

- **User**
  - `userName` (unique)
  - `campusCoordinate` `{ lat, lng }`
  - `airportCoordinate` `{ lat, lng }`
  - `earliestPreferred` (ISO 8601)
  - `latestPreferred` (ISO 8601)
  - `fromAirport` (boolean; true = Airport ➜ Dorm, false = Dorm ➜ Airport)
  - `roles` (`USER`, optionally `ADMIN`)
  - `createdAt`, `updatedAt`

- **Timeslotdto**
  - Encapsulates a user’s preferred window: `earliestPreferred`, `latestPreferred`.

- **PublicUserdto**
  - A minimized, privacy-aware projection of user info for discovery (e.g., `userName`, `fromAirport`, time window, maybe coarse coordinates).

---

## How to Use (Step-by-Step)

### 1) Create / Log in
- **Create account:** via the UI (or your Auth controller if present).
- **Log in:** authenticate (UI or API). Current WIP uses session (and/or basic auth), with explicit `/logout`.

### 2) Pick your direction
- Choose whether you are traveling:
  - **From Airport ➜ Dorm** (arrivals), or
  - **From Dorm ➜ Airport** (departures).
- Toggle with `POST /api/v1/toggleFromAirport`.

### 3) Set locations
- Set your **campus** and **airport** coordinates (presets or custom):
  - `POST /api/v1/updateCoordinate` with both coordinates in one call.

### 4) Set your time window
- Set the **earliest** and **latest** preferred meetup times:
  - `POST /api/v1/updateDateTime`.

### 5) Discover people
- Query `GET /api/v1/publicUserList?userName=yourName` to fetch a sorted public list (optionally excluding yourself). Use this to find overlapping windows in your direction.

### 6) Contact / coordinate
- For now, contact is out-of-band (e.g., message the person through your preferred channel). A future release will add in-app requests/notifications.

---

## REST API

Base path: `/api/v1`

### Auth & Sessions

- The current WIP exposes a `POST /api/v1/logout` which **invalidates the server session**.
- Admin-gated endpoint (`/users`) uses `Principal` and a `userService.isAdmin(principal.getName())` check.
- If you are fronting the app with Nginx + HTTPS, ensure cookies/sessions are forwarded properly (if using session auth).

> **Note:** Registration/Login endpoints live outside the posted `UserController` (e.g., an `AuthController`). This README focuses on the controller you shared.

---

### User APIs

#### Get a user (self or other)
```
GET /api/v1/user/{userName}
```
**200 OK** → `UserInfodto`  
**404 Not Found** → user does not exist

**Example response**
```json
{
  "userName": "alice",
  "fromAirport": true,
  "campusCoordinate": { "lat": 1.2966, "lng": 103.7764 },
  "airportCoordinate": { "lat": 1.3644, "lng": 103.9915 },
  "earliestPreferred": "2025-10-01T18:00:00+08:00",
  "latestPreferred": "2025-10-01T20:00:00+08:00"
}
```

---

#### Get a user’s time window
```
GET /api/v1/updateTime/{userName}
```
**200 OK** → `Timeslotdto`

**Example response**
```json
{
  "earliestPreferred": "2025-10-01T18:00:00+08:00",
  "latestPreferred": "2025-10-01T20:00:00+08:00"
}
```

---

#### Update coordinates (campus + airport)
```
POST /api/v1/updateCoordinate
Content-Type: application/json
```
**Body**
```json
{
  "userName": "alice",
  "campusCoordinate": { "lat": 1.2966, "lng": 103.7764 },
  "airportCoordinate": { "lat": 1.3644, "lng": 103.9915 }
}
```
**200 OK** → `"Locations updated"`  
**400 Bad Request** → missing `userName` or coordinates  
**401 Unauthorized** → credentials/ownership check failed (as implemented in service)

**cURL**
```bash
curl -X POST https://yourhost/api/v1/updateCoordinate \
  -H "Content-Type: application/json" \
  -d '{
    "userName": "alice",
    "campusCoordinate": { "lat": 1.2966, "lng": 103.7764 },
    "airportCoordinate": { "lat": 1.3644, "lng": 103.9915 }
  }'
```

---

#### Update preferred time window
```
POST /api/v1/updateDateTime
Content-Type: application/json
```
**Body**
```json
{
  "userName": "alice",
  "earliestPreferred": "2025-10-01T18:00:00+08:00",
  "latestPreferred": "2025-10-01T20:00:00+08:00"
}
```
**200 OK** → `"Time period updated"`  
**400 Bad Request** → missing `userName`  
**401 Unauthorized** → credentials/ownership check failed

---

#### List all users (ADMIN only)
```
GET /api/v1/users
```
**200 OK** → `UserInfodto[]`  
**403 Forbidden** → caller is not admin

---

#### Public discovery list (sorted)
```
GET /api/v1/publicUserList?userName={optional}
```
- Returns a privacy-aware, **sorted** list to help discover overlapping time windows.
- `userName` (optional) may be used to exclude that user from results server-side.

**200 OK** → `PublicUserdto[]`

**Example response**
```json
[
  {
    "userName": "bob",
    "fromAirport": true,
    "earliestPreferred": "2025-10-01T18:00:00+08:00",
    "latestPreferred": "2025-10-01T21:00:00+08:00"
  }
]
```

---

#### Delete a user
```
DELETE /api/v1/user/{userName}
```
**204 No Content** on success

> **Intended authorization:** only the account owner or an admin should be allowed. Ensure this check exists in `UserService.deleteUser()` (or add a controller-level guard).

---

#### Toggle direction (Airport ➜ Dorm vs Dorm ➜ Airport)
```
POST /api/v1/toggleFromAirport
Content-Type: application/json
```
**Body**
```json
{ "userName": "alice" }
```
**204 No Content** on success

---

#### Logout (invalidate session)
```
POST /api/v1/logout
```
**200 OK** → `"Logged out successfully"`

---

## Local Development

### Prerequisites
- **Java 17+**
- **Node.js 18+**
- **PostgreSQL 14+**

### Backend (Spring Boot)
```bash
cd backend
# set env (example)
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/shareride
export SPRING_DATASOURCE_USERNAME=postgres
export SPRING_DATASOURCE_PASSWORD=postgres
# run
./mvnw spring-boot:run
# or build JAR
./mvnw clean package
java -jar target/ShareRide-0.0.1-SNAPSHOT.jar
```

### Frontend (React + TS)
```bash
cd frontend
npm install
npm run dev
# App at http://localhost:5173 (Vite default)
```

---

## Deployment (AWS sketch)

- **EC2**: host Spring Boot JAR (systemd service recommended).
- **Nginx**: reverse proxy `443 ➜ :8080`; terminate TLS with Let’s Encrypt.
- **RDS (Postgres)**: security group allowing only EC2 access.
- **Config**: set environment variables via systemd unit or `.env`/AWS SSM.

Minimal Nginx site (sketch):
```nginx
server {
  listen 443 ssl http2;
  server_name your.domain;

  ssl_certificate     /etc/letsencrypt/live/your.domain/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/your.domain/privkey.pem;

  location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

---

## Security Notes

- **Sessions/CSRF**: If session-based auth and same-site cookies are used, enable CSRF protection or adopt token-based auth (e.g., JWT) for SPAs.
- **CORS**: Configure allowed origins for the dev frontend and production site.
- **Authorization checks**: Ensure destructive operations (delete, updates) verify ownership or role.
- **Validation**: Coordinates and time windows should be validated server-side (ranges, time order).

---

## Roadmap

- [ ] In-app **contact requests** & notifications.
- [ ] Matchmaking heuristics (overlap scoring, distance thresholds).
- [ ] UI polish for time/coordinate pickers (presets + map).
- [ ] E2E tests + Postman collection.

---

## License

MIT (for the README/docs). App code license TBD.
