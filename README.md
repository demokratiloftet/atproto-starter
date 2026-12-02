# atproto-starter

A minimal starter for building an AT Protocol app with Node and React.

This is a clean slate. It gives you a working dev setup, production build, Docker, and a basic PDS reachability check. Everything beyond that is yours to add.

## Quick start

Requires Node.js 24.17.x and pnpm 11.8.0.

```sh
git clone https://github.com/demokratiloftet/atproto-starter.git my-app
cd my-app
pnpm install
pnpm dev
```

Open http://localhost:5173. You should see the app running.

## Scripts

```sh
pnpm dev           # dev server (Vite + API)
pnpm build         # production build
pnpm start         # run the production build
pnpm test          # run tests
pnpm typecheck     # type check
pnpm format        # format
pnpm format:check  # check formatting without changing files
```

## Connecting to a PDS

The template defaults to [atproto-sandbox](https://github.com/demokratiloftet/atproto-sandbox),
a disposable PDS/PLC that runs on your laptop. Two-step setup:

1. **Start the sandbox** in a separate terminal (clone atproto-sandbox,
   `pnpm run up`). Wait for `pnpm run verify` to go green.
2. **Copy the env file and run**: `cp .env.example .env && pnpm dev`.
   Open <http://127.0.0.1:5173>. The PDS indicator should read
   `available`.

To use a different PDS, change `PDS_URL` in `.env`. Any AT Protocol PDS
works.

The template deliberately ships without authentication. Pick the mechanism
that fits your app — raw `com.atproto.server.createSession`,
[`@atproto/oauth-client-node`](https://www.npmjs.com/package/@atproto/oauth-client-node),
or an OIDC-based flow — and wire it into `server/app.ts`.

## Project layout

```
.
├── src/              # React frontend
├── server/           # Node HTTP server (serves API and static files)
├── index.html        # Vite entry
├── Dockerfile        # Container build
├── compose.yaml      # Docker Compose config
└── docs/DEPLOY.md    # Deployment guide
```

## Deploying

See [docs/DEPLOY.md](docs/DEPLOY.md).

## License

MIT — see [LICENSE](LICENSE).
