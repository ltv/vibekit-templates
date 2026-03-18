---
id: moleculerjs-config
tech_tag: moleculerjs
ide_target: all
category: config
file_path: moleculer.config.js
title: moleculer.config.js
description: Production-ready MolecularJS broker configuration
---

# moleculer.config.js

```javascript
'use strict'

module.exports = {
  namespace: process.env.NAMESPACE || 'my-app',
  nodeID: null, // auto-generated: hostname-pid

  logger: {
    type: 'Console',
    options: {
      level: process.env.LOG_LEVEL || 'info',
      colors: process.env.NODE_ENV !== 'production',
      moduleColors: true,
      formatter: 'full',
    },
  },

  // ── Transporter: how services communicate ────────────────────
  transporter: process.env.TRANSPORTER || 'NATS',
  // Options: 'NATS' | 'Redis' | 'AMQP' | 'Kafka' | 'TCP'
  // For local dev with no infra: 'TCP' (no external deps)

  // ── Cacher: action response caching ──────────────────────────
  cacher: {
    type: 'Redis',
    options: {
      redis: process.env.REDIS_URL || 'redis://localhost:6379',
      prefix: 'MOL',
      ttl: 300,
    },
  },

  // ── Serializer ────────────────────────────────────────────────
  serializer: 'JSON',

  // ── Service validator ─────────────────────────────────────────
  validator: true, // validates action params automatically

  // ── Circuit Breaker ───────────────────────────────────────────
  circuitBreaker: {
    enabled: true,
    threshold: 0.5,       // 50% failure rate → open circuit
    windowTime: 60,       // 60s window
    minRequestCount: 20,  // min requests before evaluating
    halfOpenTime: 10000,  // 10s before trying again
    check: (err) => err && err.code >= 500,
  },

  // ── Retry Policy ──────────────────────────────────────────────
  retryPolicy: {
    enabled: true,
    retries: 3,
    delay: 100,
    maxDelay: 1000,
    factor: 2,            // exponential backoff
    check: (err) => err && err.retryable === true,
  },

  // ── Bulkhead ──────────────────────────────────────────────────
  bulkhead: {
    enabled: true,
    concurrency: 10,      // max concurrent executions per action
    maxQueueSize: 100,
  },

  // ── Request timeout ───────────────────────────────────────────
  requestTimeout: 10 * 1000, // 10 seconds

  // ── Metrics ───────────────────────────────────────────────────
  metrics: {
    enabled: process.env.NODE_ENV === 'production',
    reporter: [{
      type: 'Prometheus',
      options: { port: 3030, path: '/metrics' },
    }],
  },

  // ── Tracing ───────────────────────────────────────────────────
  tracing: {
    enabled: process.env.NODE_ENV === 'production',
    exporter: [{ type: 'Console' }],
  },
}
```
