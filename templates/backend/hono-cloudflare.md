# Hono on Cloudflare Workers

## Setup
```ts
import { Hono } from 'hono'
const app = new Hono<{ Bindings: Env }>()
export default app
```

## Patterns
- Use `zValidator('json', schema)` from `@hono/zod-validator` for input validation.
- Middleware: `app.use('*', cors())`, `app.use('*', logger())`.
- Group routes: `app.route('/api', myRoute)`.

## D1 Access
```ts
const { results } = await c.env.DB.prepare('SELECT * FROM table').all()
```

## Error Handling
```ts
app.onError((err, c) => c.json({ error: err.message }, 500))
app.notFound((c) => c.json({ error: 'Not Found' }, 404))
```
