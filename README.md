# Collaborative To-Do List REST API

A Node.js, Express 5, and MongoDB/Mongoose REST API for creating, reading, updating, filtering, and deleting tasks.

## Requirements
- Node.js 20 or later
- MongoDB local server or MongoDB Atlas account
- VS Code (recommended) and REST Client extension, or Postman

## Setup
1. Open this folder in VS Code.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Copy `.env.example` to `.env`.
4. Set `MONGODB_URI` in `.env`. For local MongoDB:
   `mongodb://127.0.0.1:27017/collaborative_todo`
   For Atlas, paste your database connection string and replace its password/database values. Never commit `.env`.
5. Start the API:
   ```bash
   npm run dev
   ```
6. Confirm `http://localhost:3000/health` returns `{"status":"ok"}`.
7. Open `api.http` and send requests with the VS Code REST Client extension, or import `postman/ToDo-List-REST-API.postman_collection.json` into Postman.

## Environment variables
- `PORT`: API port (defaults to 3000)
- `MONGODB_URI`: MongoDB connection URI (required)
- `NODE_ENV`: environment label

## Endpoints
| Method | Endpoint | Purpose | Success |
|---|---|---|---|
| POST | `/api/tasks` | Create task | 201 |
| GET | `/api/tasks` | Read all tasks | 200 |
| GET | `/api/tasks?completed=true` | Filter completed tasks | 200 |
| GET | `/api/tasks/:id` | Read one task | 200 |
| PUT | `/api/tasks/:id` | Replace task | 200 |
| PATCH | `/api/tasks/:id` | Partially update task | 200 |
| DELETE | `/api/tasks/:id` | Delete task | 204 |

Validation failures return 400; missing resources return 404; unexpected server errors return a generic 500 response. A successful DELETE has no response body.

## Example create payload
```json
{
  "title": "Prepare project report",
  "description": "Write implementation and results",
  "isCompleted": false,
  "dueDate": "2026-12-20T10:00:00.000Z"
}
```

## Tests
`npm test` runs the included lightweight model-independent tests for validation and error middleware. For full endpoint/database testing, run MongoDB and use `api.http` or the Postman collection. The endpoint demonstrations must be recorded after configuring a working database.

## Operational walkthrough (3–5 minutes)
1. Show the project structure and `.env` variable names (hide credentials).
2. Run `npm install`, then `npm run dev`; show the successful database connection.
3. Create a task (POST) and show the 201 response and generated ID.
4. Read all tasks and filter completed tasks.
5. Read one task, then demonstrate PUT and PATCH.
6. Submit an invalid create request to show 400; request an unknown ID to show 404.
7. Delete a task and show 204. Restart the server and show persisted records.

## Important
This is an educational starter implementation, not a fully secured production deployment. A real collaborative multi-user service should add authentication, authorization, per-user/team task ownership, rate limiting, request logging, pagination, CORS policy, and deployment secrets management before public production use.
