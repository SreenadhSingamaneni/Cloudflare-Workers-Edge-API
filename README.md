# edge-api-workers

Production-ready edge API built on **Cloudflare Workers + TypeScript**.

Demonstrates:
- Custom request router (Worker-side, zero dependencies)
- Strongly-consistent per-IP token bucket rate limiting via **Durable Objects**
- Low-latency streaming API proxy (no buffering)
- Full CORS support with preflight handling
- `x-request-id` tracing + standard `RateLimit-*` response headers

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/` | Service info + route listing |
| `GET` | `/health` | Liveness check |
| `GET` | `/v1/echo` | Debug: reflect request back as JSON |
| `GET` | `/v1/whoami` | Rate-limited: client IP, colo, country, UA |
| `ANY` | `/v1/proxy/*` | Rate-limited: streaming proxy to `ORIGIN_BASE_URL` |

### Example (default `ORIGIN_BASE_URL=https://httpbin.org`)
```
GET /v1/proxy/get?x=1  →  https://httpbin.org/get?x=1
```

## Rate limiting

Token bucket per IP per route prefix. Defaults from `wrangler.toml`:

| Variable | Default | Meaning |
|----------|---------|---------|
| `RATE_LIMIT_CAPACITY` | `60` | Burst size (max tokens) |
| `RATE_LIMIT_REFILL_PER_SEC` | `1` | Steady-state: ~60 req/min |

Keying strategy (in `src/index.ts`):
```
ip:<client_ip>:route:/v1/whoami
ip:<client_ip>:route:/v1/proxy
```

Easily extended to key by API token, user ID, tenant, or endpoint cost.

## Setup

```bash
npm install
npm run typecheck     # verify types compile clean
```

### Local dev (Durable Objects require --remote for full correctness)
```bash
npm run dev
```

### Deploy
```bash
# First time — login and ensure unique name in wrangler.toml
npx wrangler login
npm run deploy
```

### Smoke test
```bash
# Against local dev server
npm run smoke

# Against deployed worker
BASE_URL="https://<your-worker>.<your-subdomain>.workers.dev" npm run smoke
```

## Architecture

```
src/
├─ index.ts              # Entry point — routing, handlers, proxy logic
├─ router.ts             # Lightweight method+regex router
├─ cors.ts               # Preflight + CORS header helpers
├─ http.ts               # JSON response, request ID, IP, header utils
├─ rateLimit.ts          # Worker-side DO client + RateLimit header builder
└─ durableObjects/
   └─ RateLimiterDO.ts   # Strongly-consistent token bucket (Durable Object)
```

## Bug fixes applied

| # | File | Fix |
|---|------|-----|
| 1 | `RateLimiterDO.ts` | Snapshot `tokens` before mutating `stored` so `reset` header is always correct for both allowed and denied requests |
| 2 | `index.ts` | Removed manual `host` header override — Workers' `fetch()` ignores it and it can confuse some origins |
| 3 | `index.ts` | Changed `redirect: "manual"` → `"follow"` so upstream 3xx redirects resolve transparently instead of leaking raw origin `Location` headers to clients |
