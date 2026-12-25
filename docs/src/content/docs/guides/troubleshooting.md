---
title: Troubleshooting
description: Fixes for common setup problems — testnet funding, keeper stalls, RPC timeouts, port conflicts, and wallet/e2e issues.
---

## Testnet funding

### Friendbot says my address is invalid

Friendbot only works on the **testnet** — make sure your wallet is
switched to testnet (Freighter: click the network indicator in the wallet
popup). A mainnet address won't be funded, and vice versa.

### I got testnet XLM but transactions still fail

Check that the failing transaction is actually on testnet. The most common
cause is the wallet or the app pointing at mainnet RPC/passphrase while
the contracts live on testnet. In the frontend, confirm
`NEXT_PUBLIC_SOROBAN_RPC_URL` is `https://soroban-testnet.stellar.org` and
`NEXT_PUBLIC_NETWORK_PASSPHRASE` is `Test SDF Network ; September 2015`.

### I'm out of testnet USDC/EURC

Faucets are rate-limited. If you're blocked, you can mint your own test
token — deploy a SAC on the testnet sandbox and point the circle's token
address at it, or just use XLM circles while you wait.

## Keeper not advancing rounds

The keeper submits the on-chain transactions that move a circle forward.
If rounds stall:

1. **Is it running?** `cd keeper && npm run dev` — you should see the
   polling loop start. Set `KEEPER_HEALTH_PORT` (e.g. `3002`) to get a
   `GET /healthz` endpoint you can probe.
2. **Right env vars?** The keeper needs `SOROBAN_RPC_URL`,
   `NETWORK_PASSPHRASE`, and `CONTRIBUTION_VAULT_ADDRESS` — copy
   `keeper/.env.example` to `.env`. A wrong passphrase or a mainnet RPC
   URL makes every submission fail silently in the logs.
3. **Does it have funds?** The keeper's signer account needs testnet XLM
   for fees. Fund it with Friendbot.
4. **Read the logs.** The keeper logs per-circle, per-round with
   correlation IDs — grep for the circle ID to see which submission is
   failing and why.

## RPC timeouts

`https://soroban-testnet.stellar.org` is a shared public endpoint and it
rate-limits. Symptoms: requests hang, `fetch failed`, or 429/5xx from the
backend.

- Backend: lower `SOROBAN_RPC_TIMEOUT_MS` won't help if the endpoint is
  throttling — retry with backoff or point `SOROBAN_RPC_URL` at your own
  Quickstart node (`http://localhost:8000/rpc` via Docker Compose).
- If you only need reads, `SOROBAN_LIVE_READS=false` serves them from the
  in-memory cache instead of hitting RPC every time.
- For local development the Docker Compose stack already runs a sandbox —
  prefer that over the public testnet RPC.

## Port conflicts

| Service | Default port |
|---|---|
| Backend | 3000 |
| Frontend (`next dev`) | 3000, auto-bumps to 3001 if taken |
| Keeper health | 3002 (only if `KEEPER_HEALTH_PORT` set) |
| Soroban sandbox / Horizon | 8000 |

If `npm run dev` fails with `EADDRINUSE`, something else owns the port —
`lsof -i :3000` (or `3001`) to find it. Watch out for the backend/frontend
collision: `next dev` wants 3000 too, and while it auto-bumps to 3001 the
Playwright config expects the app on `localhost:3000`
(`frontend/playwright.config.ts`), so stop the backend before running
`npm run test:e2e` or the web server wait will time out.

## Freighter / wallet issues

- **"Freighter not detected"** — the extension must be unlocked and the
  page served over `localhost` or HTTPS; it won't inject on `file://`.
- **Wrong network** — the wallet must be on testnet to sign for testnet
  contracts. The app checks the network passphrase returned by the wallet.
- **xBull/Rabet** — same rules; if a wallet doesn't expose the Soroban
  methods the app needs, stick with Freighter for now.

## Playwright e2e issues

- **`npx playwright install chromium` first** — the browser binary isn't
  installed by `npm ci`.
- **Tests hang at startup** — the config boots `next dev` itself; if port
  3000 is taken it waits 120s then fails. Free the port or stop your own
  dev server.
- **Wallet flows fail** — tests inject a mock `window.freighterApi`
  (`e2e/fixtures/wallet.ts`); they never touch the real extension. If a
  wallet-gated test fails, it's the app or the mock, not your Freighter.
- **Want real testnet?** `E2E_LIVE_TESTNET=1 npm run test:e2e` — but it
  needs deployed contract state to exist, so it can fail for reasons
  unrelated to your change.

Still stuck? Check the service logs (`make logs` if you used Docker
Compose) and open an issue with the error output.
