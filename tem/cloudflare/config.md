---
id: cloudflare-config
tech_tag: cloudflare
ide_target: all
category: config
file_path: wrangler.toml
title: wrangler.toml Template
description: Full wrangler.toml with D1, KV, R2 bindings
---

# wrangler.toml Template

```toml
name = "my-worker"
main = "src/index.ts"
compatibility_date = "2024-09-23"
compatibility_flags = ["nodejs_compat"]

[vars]
ENVIRONMENT = "production"
# Non-secret config goes here
# Secrets: wrangler secret put MY_SECRET

# ── D1 SQLite Database ────────────────────────────────────────
[[d1_databases]]
binding = "DB"
database_name = "my-db"
database_id = "YOUR_DATABASE_ID"  # from: wrangler d1 create my-db

# ── KV Namespace (caching, sessions) ─────────────────────────
[[kv_namespaces]]
binding = "CACHE"
id = "YOUR_KV_NAMESPACE_ID"  # from: wrangler kv namespace create CACHE

# ── R2 Bucket (file storage) ──────────────────────────────────
# [[r2_buckets]]
# binding = "STORAGE"
# bucket_name = "my-bucket"

# ── Static file bundling (.md als text strings) ───────────────
[[rules]]
type = "Text"
globs = ["**/*.md"]
fallthrough = true

# ── Staging environment ───────────────────────────────────────
[env.staging]
name = "my-worker-staging"
[env.staging.vars]
ENVIRONMENT = "staging"
[[env.staging.d1_databases]]
binding = "DB"
database_name = "my-db-staging"
database_id = "YOUR_STAGING_DB_ID"
```
