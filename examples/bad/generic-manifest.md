# Example: Anti-Pattern Manifest

This is a real-world pattern seen in thousands of repos. Every line marked with ❌ fails
the 10-second rule — the agent can discover this information by reading the code.

This type of manifest is where context cost accumulates without a return (arXiv 2602.11988).

---

```markdown
# MyApp

## Overview                                          ❌ Agent reads the code
MyApp is a task management application built with
React and Node.js. It allows users to create, edit,
and delete tasks with due dates and priority levels.

## Tech Stack                                        ❌ Agent reads package.json
- Frontend: React 18, TypeScript, Tailwind CSS
- Backend: Node.js, Express, Prisma
- Database: PostgreSQL
- Testing: Jest, React Testing Library

## Project Structure                                 ❌ Agent can `ls`
- `src/` — source code
  - `components/` — React components
  - `pages/` — page-level components
  - `hooks/` — custom React hooks
  - `utils/` — utility functions
  - `types/` — TypeScript type definitions
- `server/` — backend code
  - `routes/` — API routes
  - `middleware/` — Express middleware
  - `models/` — Prisma models
- `tests/` — test files
- `public/` — static assets

## API Endpoints                                     ❌ Agent reads the route files
- GET /api/tasks — list all tasks
- POST /api/tasks — create a task
- PUT /api/tasks/:id — update a task
- DELETE /api/tasks/:id — delete a task

## Coding Standards                                  ❌ Generic, makes agent cautious
- Follow clean code principles
- Use meaningful variable names
- Write unit tests for all new features
- Keep functions small and focused
- Use TypeScript strict mode
- Follow the existing code style

## Getting Started                                   ❌ Standard — agent reads package.json
1. Clone the repository
2. Run `npm install`
3. Copy `.env.example` to `.env`
4. Run `npx prisma migrate dev`
5. Run `npm run dev`
```

---

## Why this fails

| Section | Problem |
|---------|---------|
| Overview | 4 lines describing what the app does. Agent reads the code in 2 seconds. |
| Tech Stack | Exact duplicate of `package.json` dependencies. Zero new information. |
| Project Structure | Mirrors the filesystem. Agent runs `ls -R` in 1 second. |
| API Endpoints | Duplicates what's in `server/routes/`. Will go stale. |
| Coding Standards | Generic advice that applies to every project. Makes agent overly cautious and slower. |
| Getting Started | Standard npm workflow. Agent infers this from `package.json` scripts. |

**Total: 45 lines, 0 useful.** The agent now has 45 lines of context that add nothing
but consume attention and make it more hesitant to act.

## What should have been there instead

The manifest should contain only what the agent can't infer:

- Is there a required `docker compose up` before `npm run dev`?
- Are there env vars that cause silent failures?
- Are there files that should never be touched?
- Are there intentional design decisions that look like bugs?
- Does `npm test` need the DB running or not?

If the answer to all of these is "no, it's straightforward" — then the best manifest
is a short one:

```markdown
# MyApp

## Commands
    npm run dev          # starts frontend + backend
    npm test             # runs all tests (no DB needed)
    npx prisma studio    # visual DB browser

## Constraints
- `server/middleware/auth.ts` — do not modify without discussion (shared with mobile app)
```

**8 lines. More useful than 45.**
