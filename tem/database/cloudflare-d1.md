# Cloudflare D1 Rules

## Query Patterns
```ts
// Single row
const row = await c.env.DB.prepare('SELECT * FROM t WHERE id = ?').bind(id).first()

// Multiple rows
const { results } = await c.env.DB.prepare('SELECT * FROM t').all()

// Write
await c.env.DB.prepare('INSERT INTO t (id, name) VALUES (?, ?)').bind(id, name).run()

// Batch (atomic)
await c.env.DB.batch([
  c.env.DB.prepare('INSERT INTO a VALUES (?)').bind(1),
  c.env.DB.prepare('INSERT INTO b VALUES (?)').bind(2),
])
```

## Rules
- Always use `?` placeholders — never string interpolation (SQL injection).
- Use `batch()` for multi-table writes that must be atomic.
- Index all FK columns and high-cardinality filter columns.
- D1 auto-applies WAL mode — no need to set it.
