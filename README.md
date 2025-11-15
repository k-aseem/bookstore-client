# bookstore-client

Vue 3 + Vite single-page application used as the frontend for the Aseem Bookstore project.
This client consumes the backend REST API exposed by the `bookstore-backend` service.

**Quick start**

Prerequisites:

- Node.js (18+) and `npm` (or yarn)

Install dependencies:

```bash
npm install
```

Run the development server (hot-reload):

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

Lint and format:

```bash
npm run lint
npm run format
```

Type-check (uses `vue-tsc`):

```bash
npm run type-check
```

Scripts available (from `package.json`): `dev`, `build`, `preview`, `build-only`, `type-check`, `lint`, `format`.

---

How the client finds the backend API

The client computes its API base URL in `src/api.ts`:

```ts
export const apiUrl =
  `${location.protocol}//${location.hostname}:` +
  `${location.port === '5173' ? '8080' : location.port}` +
  `${import.meta.env.BASE_URL}/api`
```

Behavior summary:

- When developing with Vite (default dev server port `5173`) the client assumes the backend runs on
  port `8080` (so the dev client proxies API calls to `http://<host>:8080/api`).
- In other environments the client uses the current `location.port` and `import.meta.env.BASE_URL`.

If your backend runs at a different host/port while developing, either:

- change the backend to listen on port `8080`, or
- adjust the code in `src/api.ts` (or set `import.meta.env.BASE_URL` appropriately) to point to your
  backend host/port.

Project structure (high level)

- `src/` — application source
  - `api.ts` — API base URL helper
  - `main.ts`, `App.vue`, routes, components, stores
- `public/` — static assets copied to build output
- `package.json` — scripts and dependencies
