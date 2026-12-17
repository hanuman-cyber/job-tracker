# Job Application Tracker
A MERN app that helps students and job seekers keep track of their applications and their progress.

## Features
- Add, edit and delete applications
- Status tracking with a count per status
- Search by company and filter by status
- Validation on both frontend and backend

## Technologies
MongoDB, Express.js, React (Vite), Node.js, Mongoose

## Architecture
React client → `/api` (Vite proxy) → Express routes → Mongoose model → MongoDB

## API
| Method | Path | Purpose |
|---|---|---|
| GET | /api/applications | List all |
| POST | /api/applications | Create |
| PUT | /api/applications/:id | Update |
| DELETE | /api/applications/:id | Delete |

## Setup
Requires Node.js 20.6+ and MongoDB (local or Atlas).

    cd server
    npm install
    cp .env.example .env   # set MONGO_URI
    npm start

In a second terminal:

    cd client
    npm install
    npm run dev

Open http://localhost:5173

## Testing
With the server running: `cd server && npm test`

## Known limitations
- No login, so all users share one list
- No pagination
- Search and filter run in the browser
- The API tests use the same database as the app

## Screenshots
_Add your screenshots here._

## AI development experience
The initial code was generated with Claude (Anthropic).
_Add 3–5 tasks you actually did with Code0: how it helped, what you verified, and the outcome._
