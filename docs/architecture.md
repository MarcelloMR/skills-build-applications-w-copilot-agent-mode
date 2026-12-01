# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Keep route-level screens and shared API access in the frontend. Screens call the shared client with relative `/api` paths and visibly handle loading, empty, success, and failed requests; do not put API or persistence logic in components.
- Logic tier decision: Keep request validation, business rules, and response shaping in Express routes/services. Return deliberate 4xx responses for invalid input, malformed IDs, missing referenced records, and unknown users rather than exposing database cast errors as 500s.
- Data tier decision: Define required fields, references, defaults, and validation in the Mongoose models. Keep seed data representative and idempotent, updating only the exercise's fixtures and preserving unrelated records.
- Activity tracking approach: Accept `userId`, `teamId`, `type`, and `minutes`; validate the IDs and referenced records before creating an activity. Compute positive points and `occurredAt` on the server, and return the stored activity from create and list operations.
- Team management approach: Validate that a team has a name, preserve its submitted name and mascot, and store its members as user references. List teams with their members without coupling persistence to frontend presentation.
- Leaderboard approach: Aggregate activity points by team, sort totals highest-first, and assign ranks starting at 1. Return only the contract fields `teamName`, `totalPoints`, and `rank`.
- Workout suggestions approach: Find the requested user by email, then use their fitness goal or recent activity to choose matching workouts and explain the match in `reason`. Return a deliberate 4xx when no user matches.

## Test plan

Run data tests first, then API and frontend contract tests, followed by both builds. A failing contract test identifies a behavior that tier does not yet satisfy; a build failure indicates a TypeScript or production-bundling problem.

- Data tier — `npm run test:data --prefix octofit-tracker/backend`: failures indicate missing or incorrect model validation, defaults, seed fixtures, idempotency, or preservation of unrelated records.
- Logic tier — `npm run test:api --prefix octofit-tracker/backend`: failures indicate incorrect endpoint behavior, input/reference validation, status codes, response shape, points aggregation/ranking, or user-specific suggestions.
- Presentation tier — `npm test --prefix octofit-tracker/frontend`: failures indicate broken API usage or rendering, missing loading/empty/error states, inaccessible feedback, or incorrect workout lookup.
- Backend type check — `npm run build --prefix octofit-tracker/backend`: failures indicate TypeScript errors in backend code.
- Frontend type check and production bundle — `npm run build --prefix octofit-tracker/frontend`: failures indicate frontend TypeScript or Vite build errors.

Baseline before implementation (2026-12-01): data tests had 4 failures and 1 pass; API tests had 4 failures; frontend tests had 15 failures. Both backend and frontend builds passed.
