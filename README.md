# @phamlengoson/otel-cf-workers

**Author: Phạm Lê Ngọc Sơn**

A powerful, production-ready OpenTelemetry instrumentation library for Cloudflare Workers. This library provides automatic and manual distributed tracing capabilities, allowing you to monitor, debug, and optimize your Cloudflare Workers applications with full OpenTelemetry compatibility.

[![npm version](https://img.shields.io/npm/v/@phamlengoson/otel-cf-workers)](https://www.npmjs.com/package/@phamlengoson/otel-cf-workers)
[![License: BSD-3-Clause](https://img.shields.io/badge/License-BSD--3--Clause-blue.svg)](LICENSE)

---

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Auto-instrumentation](#auto-instrumentation)
  - [Workers](#workers)
  - [Durable Objects](#durable-objects)
- [Creating Custom Spans](#creating-custom-spans)
- [Configuration Reference](#configuration-reference)
  - [Exporter](#exporter)
  - [Fetch](#fetch)
  - [Handlers](#handlers)
  - [PostProcessor](#postprocessor)
  - [Sampling](#sampling)
  - [Service](#service)
  - [Propagation](#propagation)
  - [Instrumentation Options](#instrumentation-options)
- [Distributed Tracing](#distributed-tracing)
- [Supported Triggers and Bindings](#supported-triggers-and-bindings)
- [Examples](#examples)
- [Architecture](#architecture)
- [Known Limitations](#known-limitations)
- [License](#license)
- [Author](#author)

---

## Features

- **Zero-config auto-instrumentation** for Workers fetch, scheduled, queue, and email handlers
- **Durable Objects support** with full tracing for fetch, alarm, and storage operations
- **Automatic binding instrumentation** for KV, D1, Queue, Service Bindings, Analytics Engine, and Durable Object Storage
- **W3C Trace Context propagation** for distributed tracing across services
- **Head and tail sampling** to control trace volume and cost
- **OTLP exporter** with support for any OpenTelemetry-compatible backend (Honeycomb, Jaeger, Grafana Tempo, etc.)
- **Multi-exporter support** for sending traces to multiple backends simultaneously
- **Custom span processors** for advanced trace processing pipelines
- **Post-processing hooks** for redacting sensitive data before export
- **Cold start detection** with automatic `faas.coldstart` attribute
- **Worker version metadata** automatically captured in trace attributes
- **ESM-only** build for modern Cloudflare Workers runtime

---

## Requirements

- **Cloudflare Workers** with `nodejs_compat` compatibility flag
- **Node.js** >= 18 (for local development)
- **pnpm** (recommended) or npm

---

## Installation

```bash
npm install @phamlengoson/otel-cf-workers @opentelemetry/api
```

or with pnpm:

```bash
pnpm add @phamlengoson/otel-cf-workers @opentelemetry/api
```

> **Important:** You must enable the `nodejs_compat` compatibility flag in your `wrangler.toml`:

```toml
compatibility_flags = [ "nodejs_compat" ]
```

> **Note:** As of version 1.0.0-rc.52, only ESM builds are provided. CommonJS is no longer supported.

---

## Quick Start

Here is a minimal example to get tracing working in your Cloudflare Worker:

```typescript
import { trace } from '@opentelemetry/api'
import { instrument, ResolveConfigFn } from '@phamlengoson/otel-cf-workers'

export interface Env {
  HONEYCOMB_API_KEY: string
  OTEL_TEST: KVNamespace
}

const handler = {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    await fetch('https://cloudflare.com')

    const greeting = "G'day World"
    trace.getActiveSpan()?.setAttribute('greeting', greeting)
    ctx.waitUntil(fetch('https://workers.dev'))
    return new Response(`${greeting}!`)
  },
}

const config: ResolveConfigFn = (env: Env, _trigger) => {
  return {
    exporter: {
      url: 'https://api.honeycomb.io/v1/traces',
      headers: { 'x-honeycomb-team': env.HONEYCOMB_API_KEY },
    },
    service: { name: 'greetings' },
  }
}

export default instrument(handler, config)
```

That's it! The `instrument` function wraps your handler and automatically traces:
- The incoming request
- All outbound `fetch()` calls
- All `cache` operations
- All KV, D1, Queue, and other binding operations
- `waitUntil` promises

---

## Auto-instrumentation

### Workers

Wrapping your handler with the `instrument` function automatically instruments:

1. **Handler methods** (`fetch`, `scheduled`, `queue`, `email`)
2. **Global `fetch`** — all outbound HTTP calls are traced
3. **Global `caches`** — cache API interactions are traced
4. **Environment bindings** — KV, D1, Queue, Durable Objects, Service Bindings, and Analytics Engine

```typescript
import { instrument, ResolveConfigFn } from '@phamlengoson/otel-cf-workers'

const handler = {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    const value = await env.MY_KV.get('key') // automatically traced
    await fetch('https://api.example.com')    // automatically traced
    return new Response(value)
  },
}

export default instrument(handler, config)
```

### Durable Objects

Durable Objects are instrumented using the `instrumentDO` function. This wraps the Durable Object class and traces:

- `fetch` handlers
- `alarm` handlers
- All Durable Object Storage operations (`get`, `put`, `delete`, `list`, `deleteAll`, etc.)

```typescript
import { instrumentDO, ResolveConfigFn } from '@phamlengoson/otel-cf-workers'

const doConfig: ResolveConfigFn = (env: Env, _trigger) => {
  return {
    exporter: {
      url: 'https://api.honeycomb.io/v1/traces',
      headers: { 'x-honeycomb-team': env.HONEYCOMB_API_KEY },
    },
    service: { name: 'my-durable-object' },
  }
}

class MyDurableObject implements DurableObject {
  constructor(private state: DurableObjectState, private env: Env) {}

  async fetch(request: Request): Promise<Response> {
    const data = await this.state.storage.get('key') // automatically traced
    return new Response(JSON.stringify(data))
  }

  async alarm(): Promise<void> {
    // alarm handler is also traced
    await this.state.storage.put('last_alarm', Date.now())
  }
}

const InstrumentedDO = instrumentDO(MyDurableObject, doConfig)
export { InstrumentedDO as MyDurableObject }
```

---

## Creating Custom Spans

### Getting the Active Span

Add custom attributes to the currently active span:

```typescript
import { trace } from '@opentelemetry/api'

const handler = {
  async fetch(request: Request) {
    const span = trace.getActiveSpan()
    if (span) {
      span.setAttribute('user.id', '12345')
      span.setAttribute('request.category', 'api')
    }
    return new Response('OK')
  },
}
```

### Creating New Spans

Create child spans for specific operations:

```typescript
import { trace } from '@opentelemetry/api'

const handler = {
  async fetch(request: Request) {
    const tracer = trace.getTracer('my-tracer')

    return tracer.startActiveSpan('process-request', async (span) => {
      try {
        const result = await processBusinessLogic()
        span.setAttribute('result.status', 'success')
        return new Response(JSON.stringify(result))
      } catch (error) {
        span.recordException(error as Error)
        span.setStatus({ code: trace.SpanStatusCode?.ERROR || 2 })
        return new Response('Error', { status: 500 })
      } finally {
        span.end()
      }
    })
  },
}
```

### Using `withNextSpan`

Add attributes to the next span that will be created (useful for enriching library-created spans like `fetch`):

```typescript
import { withNextSpan } from '@phamlengoson/otel-cf-workers'

withNextSpan({ 'http.request.purpose': 'authentication' })
const response = await fetch('https://auth.example.com/token')
```

---

## Configuration Reference

Configuration can be provided as a static `TraceConfig` object or as a `ResolveConfigFn` function that receives the environment and trigger for dynamic, per-request configuration.

```typescript
type ResolveConfigFn = (env: Env, trigger: Trigger) => TraceConfig
```

Using a function allows you to tailor configuration per request, for example using a lower sampling ratio for health checks.

### Exporter

Configure where spans are sent. Supports either an OTLP endpoint configuration or a custom `SpanExporter` instance.

**OTLP endpoint:**

```typescript
const config = {
  exporter: {
    url: 'https://api.honeycomb.io/v1/traces',
    headers: { 'x-honeycomb-team': env.HONEYCOMB_API_KEY },
  },
}
```

**Custom exporter:**

```typescript
import { ConsoleSpanExporter } from '@opentelemetry/sdk-trace-base'

const config = {
  exporter: new ConsoleSpanExporter(),
}
```

**Custom span processors (advanced):**

```typescript
const config = {
  spanProcessors: [myCustomProcessor, anotherProcessor],
}
```

> Note: `exporter` and `spanProcessors` are mutually exclusive.

### Fetch

`fetch.includeTraceContext` controls whether outgoing `fetch` requests include W3C Trace Context headers for distributed tracing.

| Value | Behavior |
|-------|----------|
| `true` (default) | Include trace context in all outgoing requests |
| `false` | Never include trace context |
| `(request: Request) => boolean` | Conditionally include trace context |

```typescript
const config = {
  fetch: {
    includeTraceContext: (request: Request): boolean => {
      return new URL(request.url).hostname.endsWith('.internal.com')
    },
  },
}
```

### Handlers

#### Fetch Handler

`handlers.fetch.acceptTraceContext` controls whether incoming requests accept a W3C Trace Context and participate in a distributed trace.

| Value | Behavior |
|-------|----------|
| `true` (default) | Accept incoming trace context |
| `false` | Ignore incoming trace context (start new trace) |
| `(request: Request) => boolean` | Conditionally accept trace context |

```typescript
const config = {
  handlers: {
    fetch: {
      acceptTraceContext: (request: Request): boolean => {
        return request.headers.get('x-internal') === 'true'
      },
    },
  },
}
```

### PostProcessor

A function called before spans are exported, allowing you to modify, filter, or redact span data.

```typescript
const config = {
  postProcessor: (spans: ReadableSpan[]): ReadableSpan[] => {
    return spans.map((span) => {
      // Redact sensitive URLs
      if (span.attributes['http.url']) {
        span.attributes['http.url'] = redactUrl(span.attributes['http.url'] as string)
      }
      return span
    })
  },
}
```

Use cases:
- Remove spans for health check endpoints
- Redact PII or sensitive headers
- Add custom attributes to all spans

### Sampling

Sampling controls which traces are recorded and exported. This library supports both head sampling and tail sampling.

#### Head Sampling

Performed at the beginning of a trace. Used to signal downstream systems whether to sample.

**Using OpenTelemetry Sampler:**

```typescript
import { AlwaysOnSampler } from '@opentelemetry/sdk-trace-base'

const config = {
  sampling: {
    headSampler: new AlwaysOnSampler(),
  },
}
```

**Using ratio-based config:**

```typescript
const config = {
  sampling: {
    headSampler: {
      acceptRemote: true,   // Accept incoming trace contexts (default: true)
      ratio: 0.1,           // Sample 10% of requests
    },
  },
}
```

#### Tail Sampling

Performed after the trace is complete. Since all spans are recorded locally regardless of head sampling, you can make final decisions based on the complete trace.

```typescript
import { TraceFlags } from '@opentelemetry/api'

const config = {
  sampling: {
    tailSampler: (traceInfo: LocalTrace): boolean => {
      const localRootSpan = traceInfo.localRootSpan as unknown as ReadableSpan

      // Always export traces that were head-sampled
      if ((localRootSpan.spanContext().traceFlags & TraceFlags.SAMPLED) === TraceFlags.SAMPLED) {
        return true
      }

      // Also export traces with errors
      if (localRootSpan.status.code === SpanStatusCode.ERROR) {
        return true
      }

      return false
    },
  },
}
```

**Default behavior:** The default tail sampler exports traces that were head-sampled OR contain an error on the local root span.

### Service

Identifies your service in trace data.

```typescript
const config = {
  service: {
    name: 'my-api-gateway',            // Required: service name
    version: '2.1.0',                  // Optional: service version (semver, git hash, etc.)
    namespace: 'production-services',   // Optional: group related services
  },
}
```

### Propagation

Register a custom W3C propagator:

```typescript
const config = {
  propagator: new MyCustomPropagator(),
}
```

The default propagator is the W3C TraceContext propagator.

### Instrumentation Options

Control which global APIs are auto-instrumented:

```typescript
const config = {
  instrumentation: {
    instrumentGlobalFetch: true,   // Auto-instrument global fetch (default: true)
    instrumentGlobalCache: true,   // Auto-instrument global caches (default: true)
  },
}
```

---

## Distributed Tracing

This library automatically propagates W3C Trace Context headers across service boundaries:

- **Outbound `fetch` calls** — Trace context is injected into request headers
- **Durable Object calls** — Trace context is forwarded to DO fetch handlers
- **Service Binding calls** — Trace context is passed to downstream Workers

This enables end-to-end distributed tracing across your entire Cloudflare Workers architecture.

```
[Client] → [Worker A] → [Worker B (via Service Binding)] → [External API]
   │            │                  │                              │
   └────────────┴──────────────────┴──────────────────────────────┘
                    Single distributed trace
```

---

## Supported Triggers and Bindings

### Triggers

| Trigger | Status | Description |
|---------|--------|-------------|
| `handler.fetch` | Supported | HTTP request handler |
| `handler.scheduled` | Supported | Cron/scheduled handler |
| `handler.queue` | Supported | Queue consumer handler |
| `handler.email` | Supported | Email handler |
| `handler.tail` | Not yet | Tail handler |
| Durable Objects fetch | Supported | DO fetch handler |
| Durable Objects alarm | Supported | DO alarm handler |
| Durable Objects WebSocket | Not yet | Hibernated WebSocket |
| `ctx.waitUntil` | Supported | Wait until promises |

### Globals / Built-ins

| API | Status |
|-----|--------|
| `fetch` | Supported |
| `caches` | Supported |
| Durable Object Storage | Supported |

### Cloudflare Modules

| Module | Status |
|--------|--------|
| `cloudflare:email` | Not yet |
| `cloudflare:sockets` | Not yet |

### Bindings

| Binding | Status |
|---------|--------|
| KV | Supported |
| Queue | Supported |
| Durable Objects | Supported |
| D1 | Supported |
| Service Bindings | Supported |
| Analytics Engine | Supported |
| R2 | Not yet |
| Browser Rendering | Not yet |
| Workers AI | Not yet |
| Email Sending | Not yet |
| mTLS | Not yet |
| Vectorize | Not yet |
| Hyperdrive | Not yet |
| Workers for Platforms Dispatch | Not yet |

---

## Examples

The repository includes several example projects:

### Basic Worker Example

A simple worker with tracing configured for Honeycomb:

```
examples/worker/
```

### Quick Start Example

A minimal setup example for getting started quickly:

```
examples/quickstart/
```

### Queue Handler Example

Demonstrates tracing for queue producers and consumers:

```
examples/queue/
```

### New-style Durable Objects Example

Shows how to instrument the new class-based Durable Objects:

```
examples/new_style-do/
```

---

## Architecture

The library is organized into the following core modules:

```
src/
├── index.ts                   # Public API exports
├── sdk.ts                     # SDK initialization, instrument() and instrumentDO()
├── config.ts                  # Configuration parsing and validation
├── types.ts                   # TypeScript type definitions
├── tracer.ts                  # WorkerTracer implementation
├── provider.ts                # WorkerTracerProvider
├── span.ts                    # SpanImpl (OpenTelemetry Span implementation)
├── exporter.ts                # OTLP HTTP exporter
├── multiexporter.ts           # Multi-backend exporter
├── spanprocessor.ts           # Batch span processor
├── sampling.ts                # Head and tail sampling logic
├── buffer.ts                  # Span buffering
├── context.ts                 # AsyncLocalStorage-based context manager
├── wrap.ts                    # Proxy wrapping utilities
└── instrumentation/
    ├── common.ts              # Shared instrumentation utilities
    ├── fetch.ts               # Fetch API instrumentation
    ├── cache.ts               # Cache API instrumentation
    ├── kv.ts                  # KV namespace instrumentation
    ├── d1.ts                  # D1 database instrumentation
    ├── queue.ts               # Queue binding instrumentation
    ├── do.ts                  # Durable Objects instrumentation
    ├── do-storage.ts          # DO Storage instrumentation
    ├── service.ts             # Service bindings instrumentation
    ├── scheduled.ts           # Scheduled handler instrumentation
    ├── email.ts               # Email handler instrumentation
    ├── analytics-engine.ts    # Analytics Engine instrumentation
    ├── env.ts                 # Environment binding detection
    └── version.ts             # Worker version metadata
```

---

## Known Limitations

- **Timing precision:** The Workers runtime does not expose accurate timing information to protect against side-channel attacks (Spectre). The clock only updates on I/O operations, so CPU-intensive processing will appear to take 0ms.
- **RPC-style calls:** RPC-style Durable Object calls are not auto-instrumented yet.
- **ESM only:** CommonJS builds are no longer provided as of v1.0.0-rc.52.

---

## Development

### Building

```bash
pnpm install
pnpm build
```

### Testing

```bash
pnpm test
```

### Formatting

```bash
pnpm format
```

### Type Checking

```bash
pnpm run check:types
```

---

## License

This project is licensed under the **BSD 3-Clause License**. See the [LICENSE](LICENSE) file for details.

```
Copyright (c) 2025, Phạm Lê Ngọc Sơn
```

---

## Author

**Phạm Lê Ngọc Sơn**

- GitHub: [https://github.com/phamlengoson](https://github.com/phamlengoson)
- Repository: [https://github.com/phamlengoson/otel-cf-workers](https://github.com/phamlengoson/otel-cf-workers)

---

*Built with care for the Cloudflare Workers ecosystem.*
