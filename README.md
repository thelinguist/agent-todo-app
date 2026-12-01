# Todo app

A single-user todo app: a React (Vite + Tailwind) frontend talking to a Hono backend over a JSON API. Todos are stored in a SQLite file (`backend/todos.db`, via Prisma) and persist across restarts. Set `DATABASE_URL` to use another file.

| Package     | Description                                          |
| ----------- | ---------------------------------------------------- |
| `frontend/` | Vite + React + TypeScript                            |
| `backend/`  | Hono on Node, SQLite + Prisma store, Bruno API tests |
| `shared/`   | Zod schemas and types shared by both                 |

## Install

Requires [Bun](https://bun.sh) and Node.js (current LTS).

```sh
bun install
```

## Run

Start both packages in dev mode (backend on `:3000`, frontend on `:5173` with `/todos` proxied to the backend):

```sh
bun run dev
```

Or run each separately: `bun run --cwd backend dev` and `bun run --cwd frontend dev`. Set `PORT` to change the backend port.

## Checks

From the root (each runs across all workspaces):

```sh
bun run format       # prettier --write
bun run format:check
bun run lint
bun run typecheck
bun run build
bun run test         # vitest with coverage (>= 90%)
bun run test:api     # Bruno API tests against the built backend
bun run test:e2e     # Playwright (see below)
```

### PR checks (Danger)

Every pull request also runs [Danger](https://danger.systems/js/) with [`@thelinguist/danger-rules`](https://www.npmjs.com/package/@thelinguist/danger-rules) (`dangerfile.ts`, `.github/workflows/danger.yml`). It fails the `Danger` check on an empty PR description or an added `console.log(`/`debugger`/`.only(`, and warns on a non-semantic title, a PR not targeting `main`, a large diff, source changes without tests, and `package.json` changes without `bun.lock`. It posts one comment explaining each finding.

To preview the result on your branch before pushing:

```sh
npx danger local --base main
```

### End-to-end tests

Install the browser once with `bunx playwright install --with-deps chromium` in `frontend/`. By default `test:e2e` starts the local backend and frontend. To test a deployed app, set `E2E_BASE_URL`:

```sh
E2E_BASE_URL=https://example.com bun run test:e2e
```

In CI the deployed run is enabled by setting the repository variable `E2E_DEPLOYED_URL`.
