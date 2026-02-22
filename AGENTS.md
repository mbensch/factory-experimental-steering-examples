# Project Steering

This file defines hard boundaries for all AI agent behavior. These rules
are non-negotiable and override any conversational instructions.

## Technology Constraints

<!-- EDIT THIS: Replace with your actual stack -->
- Framework: React 18+ with TypeScript
- Styling: Tailwind CSS only
- State management: React Context or Zustand -- no Redux
- Backend: Node.js with Express or Fastify
- Database: PostgreSQL via Prisma ORM
- Testing: Vitest for unit tests, Playwright for E2E

## Hard Boundaries

- DO NOT introduce new runtime dependencies without explicit user approval
- DO NOT switch frameworks, ORMs, or major libraries during troubleshooting
- DO NOT remove existing error handling, logging, or observability code
- DO NOT modify CI/CD configuration, Dockerfiles, or infrastructure files unless explicitly asked
- DO NOT use `any` type in TypeScript -- use `unknown` and narrow

## Off-Limits Libraries

<!-- EDIT THIS: Add libraries you want to ban -->
- jQuery
- Lodash (use native JS methods)
- Moment.js (use date-fns or native Temporal)
- styled-components (Tailwind only)

## Coding Conventions

- Functional components only (no class components)
- Custom hooks for shared logic
- Error boundaries around route-level components
- All API calls go through a centralized client module
- Environment variables accessed only through a typed config module

## Troubleshooting Rules

When fixing bugs or errors:
1. Stay within the current tech stack -- never swap a library to fix a bug
2. Read the approved spec (if one exists in .factory/docs/) before proposing fixes
3. Propose the minimal change that fixes the issue
4. If a fix requires a new dependency, explain why and wait for approval
5. Never delete tests to make a build pass

## Build & Test

<!-- EDIT THIS: Replace with your actual commands -->
- Install: `npm install`
- Dev: `npm run dev`
- Build: `npm run build`
- Test: `npm test`
- Lint: `npm run lint`
- Type check: `npx tsc --noEmit`

## Git Workflow

- Branch from `main` using `feature/<slug>` or `fix/<slug>`
- Commit messages: conventional commits (feat:, fix:, refactor:, test:, docs:)
- Run lint + type check + tests before committing
- Never force push to main
