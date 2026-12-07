# Q-AEGIS Shield — Frontend

Frontend application for Q-AEGIS Shield (`SPEC.md` 3.13), built with Next.js (App Router), TypeScript, and Tailwind CSS.

## Getting Started

Install dependencies and start the development server:

```bash
npm install
npm run dev
```

Open [http://127.0.0.1:3000](http://127.0.0.1:3000) in your browser.

## Available Scripts

- `npm run dev`: Starts the local Next.js development server.
- `npm run lint`: Runs ESLint over all source files.
- `npm test`: Runs Vitest test suite with v8 coverage and enforces a 70% coverage floor.
- `npm run build`: Compiles the production build.

## Testing & Coverage

Component and API client unit tests are written in TypeScript (`src/**/*.test.{ts,tsx}`) using:
- **Runner**: Vitest with `@vitejs/plugin-react` and `jsdom` environment.
- **Testing Library**: `@testing-library/react`, `@testing-library/user-event`, and `@testing-library/jest-dom` for user-visible component assertion.
- **Coverage Gate**: 70% floor enforced across lines, functions, branches, and statements (`@vitest/coverage-v8`), matching `AGENTS.md`. `npm test` fails locally and in CI if coverage drops below 70%.

## Environment Variables

The frontend reads one environment variable:

- `NEXT_PUBLIC_API_URL`: The base URL of the backend API.
  - **Default**: empty, so the browser calls same-origin `/api/*` and the Next dev server proxies it to the HTTPS backend at `https://127.0.0.1:8443` (`API_PROXY_TARGET` overrides). Set it only to bypass the proxy.
  - **Why `127.0.0.1` rather than `localhost`**: Always use `127.0.0.1`. On Windows, `localhost` resolves to IPv6 (`::1`) first while local services and containers bind on IPv4, resulting in timeouts or connection hangs rather than clean, fast connections.
  - **Security & Overrides**: Do not commit real endpoints, credentials, or keys. Local overrides belong in `frontend/.env.local` (covered by `frontend/.gitignore` via `.env*`), as Next.js only reads environment files from `frontend/` and ignores the root `.env` (see the root `README.md`).

## Architecture Constraints (AGENTS.md)

- **TypeScript only**: No plain `.js` files.
- **Centralized API**: All backend requests are routed through `src/lib/api/client.ts` with models defined in `src/lib/api/types.ts`. No inline `fetch()` calls in UI components.
- **Authorization plumbing**: The `X-Q-AEGIS-Actor-Role` header is a development stub for role-based testing, not authentication. The server always decides authorization.
