# Next.js on Cloudflare Pages

## Setup
- Use `@cloudflare/next-on-pages` adapter.
- Set `output: "edge"` or `runtime: "edge"` in route segments.
- All Server Components become edge-rendered.

## Constraints
- No `fs`, `path`, `crypto` — use Web Crypto API.
- `process.env` is available but only static values at build time; runtime secrets use KV/D1 bindings.
- Response size limit: 25MB for Pages.

## D1 Access
- Bind D1 via `wrangler.toml` `[[d1_databases]]`.
- Access in Server Components via `getRequestContext().env.DB`.
