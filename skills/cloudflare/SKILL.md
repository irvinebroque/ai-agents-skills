---
name: cloudflare
description: Build and deploy on Cloudflare's edge platform. Use when creating Workers, static sites or full-stack web apps with Workers Static Assets, D1 databases, R2 storage, AI inference, KV storage, or maintaining Cloudflare Pages projects. Triggers on Cloudflare, Workers, cf CLI, Workers Static Assets, Cloudflare Pages, D1, R2, KV, Cloudflare AI, Durable Objects, edge computing.
---

# Cloudflare Platform

Build globally distributed applications, static sites, and APIs on Cloudflare's edge network with [Cloudflare Workers](https://developers.cloudflare.com/workers/) and the [`cf` CLI](https://developers.cloudflare.com/cf/).

## Quick Start

Start new projects and existing apps with the `cf` CLI (use the latest Node.js LTS patch release; Bun is not supported):

```bash
# Install the cf CLI globally (also installs the `cloudflare` alias)
npm install --global cf@latest

# Sign in (for unattended agents / CI, set CLOUDFLARE_API_TOKEN instead)
cf auth login

# Create a new Worker project
cf init my-worker
cd my-worker
cf dev       # Local dev server (with Local Explorer at /cdn-cgi/local/explorer)
cf deploy    # Build and deploy to Cloudflare
```

### Existing Projects (Automatic Configuration)

In an existing app without a Cloudflare config file, run `cf init .` (or `cf deploy` directly) to automatically detect your framework or built static output directory, install dependencies, and generate [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/):

```bash
# Auto-configure an existing project (Vite, Astro 7+, SvelteKit, React Router, etc.)
cf init .
cf dev
cf deploy

# Alternative for an assets-only site without a Worker entrypoint
cf deploy ./dist
```

Connect a Git repository with [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) for automatic builds and preview deployments on push (Workers Builds also auto-configures repos without a config file).

### Agent & CLI Guidelines

- **Discover commands instead of guessing**: run `cf cli search "<task>"` (local, returns JSON), inspect API payloads with `cf schema <command>`, check flags with `cf <command> --help`, and preview changes with `--dry-run`. Search docs via `cf docs search "<question>"`.
- **Existing Wrangler projects**: if a repository already has `wrangler.jsonc`, `wrangler.json`, or `wrangler.toml` (and no `cloudflare.config.ts`), preview and apply the migration with `cf migrate --dry-run` and `cf migrate`. Do not run `cf init .` or `cf deploy` directly in an unmigrated Wrangler project.

## Workers

### Basic Worker

```typescript
// src/index.ts
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    const url = new URL(request.url);

    if (url.pathname === '/api/hello') {
      return Response.json({ message: 'Hello from the edge!' });
    }

    return new Response('Not Found', { status: 404 });
  },
} satisfies ExportedHandler<Env>;
```

### `cloudflare.config.ts` Configuration

`cf init` and `cf init .` generate `cloudflare.config.ts` for you. Customize it with typed builders from `cf/config` (set `"type": "module"` in `package.json` and run `npm install --save-dev cf@latest` if needed):

```typescript
// cloudflare.config.ts
import { bindings, defineConfig, exports, triggers } from 'cf/config';
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' };

export default defineConfig({
  worker: {
    name: 'my-worker',
    entrypoint,
    compatibilityDate: '2026-11-27',
    observability: { enabled: true },
    env: {
      // Inline text / JSON values and secrets
      ENVIRONMENT: bindings.text('production'),
      API_KEY: bindings.secret(),

      // KV Namespace
      MY_KV: bindings.kv({ id: 'abc123' }),

      // D1 Database
      DB: bindings.d1({ name: 'my-database', id: 'def456' }),

      // R2 Bucket
      BUCKET: bindings.r2({ name: 'my-bucket' }),

      // Workers AI
      AI: bindings.ai(),

      // Durable Object binding
      COUNTER: bindings.durableObject({
        worker: 'my-worker',
        exportName: 'Counter',
      }),
    },
    exports: {
      // SQLite-backed Durable Object (replaces legacy [[migrations]])
      Counter: exports.durableObject({ storage: 'sqlite' }),
    },
    triggers: [
      triggers.scheduled({ schedule: '0 0 * * *' }),
    ],
  },
});
```

TypeScript `Env` types are inferred from `cloudflare.config.ts` and written to `.cloudflare/types/index.d.ts` by the Cloudflare Vite plugin during `cf dev` / `cf build` (or on demand with `cf workers types`). Include `".cloudflare/types"` in `tsconfig.json`'s `include` array so TypeScript picks up dot-prefixed generated types.

### Request Routing

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url);
    const { pathname } = url;

    // Router pattern
    const routes: Record<string, () => Promise<Response>> = {
      '/api/users': () => handleUsers(request, env),
      '/api/posts': () => handlePosts(request, env),
    };

    const handler = routes[pathname];
    if (handler) {
      return handler();
    }

    // Wildcard matching
    if (pathname.startsWith('/api/users/')) {
      const userId = pathname.split('/')[3];
      return handleUser(userId, request, env);
    }

    return new Response('Not Found', { status: 404 });
  },
};
```

## Static Assets & Full-Stack Web Apps (Workers)

Deploy static sites, SPAs, and full-stack web apps on Cloudflare Workers with [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) — static files and server/API Worker code ship in a single deployment.

- **Frameworks (Vite, Astro 7+, React Router, SvelteKit, TanStack Start, Hono)**: run `cf init .` in the project directory, then `cf dev` and `cf deploy` (see [Workers framework guides](https://developers.cloudflare.com/workers/framework-guides/)).
- **Next.js on Workers**: use [`vinext`](https://vinext.dev/) ([Next.js on Cloudflare Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/)): run `npx vinext check`, then `npx vinext init` and choose Cloudflare Workers. For static exports, use `cf deploy ./out` instead.
- **Static site generators & pre-built folders**: build first (e.g., `npm run build`), then deploy the output directory directly with `cf deploy ./dist` (or `./public`, `./site`).

`cloudflare.config.ts` has no `assets.directory` field — static assets come from Vite's build (`@cloudflare/vite-plugin`), the generated `wrangler.config.ts` for static sites, or `cf deploy ./dist` for assets-only projects. Optionally customize runtime asset routing under `worker.assets`:

```typescript
// cloudflare.config.ts (optional SPA + API customization)
import { defineConfig } from 'cf/config';
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' };

export default defineConfig({
  worker: {
    name: 'my-app',
    entrypoint, // Omit for an assets-only Worker
    compatibilityDate: '2026-11-27',
    assets: {
      // Use "single-page-application" for SPAs, or "404-page" for static sites with 404.html
      notFoundHandling: 'single-page-application',
      // Route API calls to the Worker before static assets
      runWorkerFirst: ['/api/*'],
    },
  },
});
```

## KV Storage

```typescript
interface Env {
  MY_KV: KVNamespace;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url);

    // Set value
    await env.MY_KV.put('key', 'value', {
      expirationTtl: 3600, // 1 hour
      metadata: { created: Date.now() },
    });

    // Get value
    const value = await env.MY_KV.get('key');

    // Get with metadata
    const { value: data, metadata } = await env.MY_KV.getWithMetadata('key');

    // List keys
    const list = await env.MY_KV.list({ prefix: 'user:' });

    // Delete
    await env.MY_KV.delete('key');

    return Response.json({ value });
  },
};
```

## D1 Database (SQLite)

```bash
# Create a D1 database
cf d1 create --name my-database

# Set DATABASE_ID to the returned ID. Apply ./migrations locally, then remotely.
cf d1 migrations apply "$DATABASE_ID" --local
cf d1 migrations apply "$DATABASE_ID"

# Run ad-hoc SQL (--local supports `cf d1 raw`; remote supports `cf d1 query` or `cf d1 raw`)
cf d1 raw "$DATABASE_ID" --sql "SELECT * FROM users" --local
```

```typescript
interface Env {
  DB: D1Database;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // Query
    const { results } = await env.DB.prepare(
      'SELECT * FROM users WHERE id = ?'
    ).bind(1).all();

    // Insert
    const { meta } = await env.DB.prepare(
      'INSERT INTO users (name, email) VALUES (?, ?)'
    ).bind('Alice', 'alice@example.com').run();

    // Batch operations
    const batch = await env.DB.batch([
      env.DB.prepare('INSERT INTO logs (action) VALUES (?)').bind('login'),
      env.DB.prepare('UPDATE users SET last_login = ? WHERE id = ?').bind(Date.now(), 1),
    ]);

    // First result only
    const user = await env.DB.prepare(
      'SELECT * FROM users WHERE email = ?'
    ).bind('alice@example.com').first();

    return Response.json({ results, insertId: meta.last_row_id });
  },
};
```

### Schema Example

```sql
-- migrations/0001_init.sql
CREATE TABLE IF NOT EXISTS users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS posts (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL,
  title TEXT NOT NULL,
  content TEXT,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

## R2 Object Storage

```typescript
interface Env {
  BUCKET: R2Bucket;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url);
    const key = url.pathname.slice(1);

    switch (request.method) {
      case 'PUT': {
        // Upload file
        const body = await request.arrayBuffer();
        await env.BUCKET.put(key, body, {
          httpMetadata: {
            contentType: request.headers.get('content-type') || 'application/octet-stream',
          },
          customMetadata: {
            uploadedBy: 'api',
          },
        });
        return new Response('Uploaded', { status: 201 });
      }

      case 'GET': {
        // Download file
        const object = await env.BUCKET.get(key);
        if (!object) {
          return new Response('Not Found', { status: 404 });
        }

        const headers = new Headers();
        object.writeHttpMetadata(headers);
        headers.set('etag', object.httpEtag);

        return new Response(object.body, { headers });
      }

      case 'DELETE': {
        await env.BUCKET.delete(key);
        return new Response('Deleted');
      }

      default:
        return new Response('Method Not Allowed', { status: 405 });
    }
  },
};

// List objects
async function listObjects(env: Env, prefix?: string) {
  const listed = await env.BUCKET.list({
    prefix,
    limit: 100,
  });
  return listed.objects.map(obj => ({
    key: obj.key,
    size: obj.size,
    uploaded: obj.uploaded,
  }));
}
```

## Cloudflare AI

```typescript
interface Env {
  AI: Ai;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const { prompt } = await request.json();

    // Text generation (Llama, Mistral, etc.)
    const response = await env.AI.run('@cf/meta/llama-3-8b-instruct', {
      messages: [
        { role: 'system', content: 'You are a helpful assistant.' },
        { role: 'user', content: prompt },
      ],
      max_tokens: 1024,
    });

    return Response.json(response);
  },
};

// Image generation
async function generateImage(env: Env, prompt: string) {
  const response = await env.AI.run('@cf/stabilityai/stable-diffusion-xl-base-1.0', {
    prompt,
    num_steps: 20,
  });

  return new Response(response, {
    headers: { 'content-type': 'image/png' },
  });
}

// Text embeddings
async function getEmbeddings(env: Env, text: string) {
  const response = await env.AI.run('@cf/baai/bge-base-en-v1.5', {
    text: [text],
  });
  return response.data[0]; // Float32Array
}

// Image classification
async function classifyImage(env: Env, imageData: ArrayBuffer) {
  const response = await env.AI.run('@cf/microsoft/resnet-50', {
    image: [...new Uint8Array(imageData)],
  });
  return response;
}

// Speech to text
async function transcribe(env: Env, audioData: ArrayBuffer) {
  const response = await env.AI.run('@cf/openai/whisper', {
    audio: [...new Uint8Array(audioData)],
  });
  return response.text;
}
```

## Durable Objects

```typescript
// Durable Object class
export class Counter {
  state: DurableObjectState;

  constructor(state: DurableObjectState) {
    this.state = state;
  }

  async fetch(request: Request): Promise<Response> {
    const url = new URL(request.url);

    let value = (await this.state.storage.get<number>('count')) || 0;

    switch (url.pathname) {
      case '/increment':
        value++;
        await this.state.storage.put('count', value);
        break;
      case '/decrement':
        value--;
        await this.state.storage.put('count', value);
        break;
    }

    return Response.json({ count: value });
  }
}

// Worker using Durable Object
interface Env {
  COUNTER: DurableObjectNamespace;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // Get unique ID for this counter (e.g., per user)
    const counterId = env.COUNTER.idFromName('global-counter');
    const counter = env.COUNTER.get(counterId);

    // Forward request to Durable Object
    return counter.fetch(request);
  },
};
```

## Queues

Configure producer bindings with `bindings.queue({ name: 'my-queue' })` and consumers with `triggers.queue({ name: 'my-queue', maxBatchSize: 10 })` in `cloudflare.config.ts`.

```typescript
// Producer
interface Env {
  MY_QUEUE: Queue;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // Send message to queue
    await env.MY_QUEUE.send({
      type: 'email',
      to: 'user@example.com',
      subject: 'Welcome!',
    });

    // Batch send
    await env.MY_QUEUE.sendBatch([
      { body: { task: 'process', id: 1 } },
      { body: { task: 'process', id: 2 } },
    ]);

    return Response.json({ queued: true });
  },
};

// Consumer
export default {
  async queue(batch: MessageBatch<any>, env: Env): Promise<void> {
    for (const message of batch.messages) {
      try {
        await processMessage(message.body);
        message.ack();
      } catch (error) {
        message.retry();
      }
    }
  },
};
```

## Cron Triggers

```typescript
// cloudflare.config.ts
import { defineConfig, triggers } from 'cf/config';
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' };

export default defineConfig({
  worker: {
    name: 'my-worker',
    entrypoint,
    compatibilityDate: '2026-11-27',
    triggers: [
      triggers.scheduled({ schedule: '0 0 * * *' }),    // Daily at midnight
      triggers.scheduled({ schedule: '*/15 * * * *' }), // Every 15 min
    ],
  },
});
```

```typescript
export default {
  async scheduled(event: ScheduledEvent, env: Env, ctx: ExecutionContext): Promise<void> {
    switch (event.cron) {
      case '0 0 * * *':
        await dailyCleanup(env);
        break;
      case '*/15 * * * *':
        await checkHealthStatus(env);
        break;
    }
  },
};
```

## WebSockets

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const upgradeHeader = request.headers.get('Upgrade');

    if (upgradeHeader === 'websocket') {
      const [client, server] = Object.values(new WebSocketPair());

      server.accept();
      server.addEventListener('message', (event) => {
        server.send(`Echo: ${event.data}`);
      });

      return new Response(null, {
        status: 101,
        webSocket: client,
      });
    }

    return new Response('Expected WebSocket', { status: 400 });
  },
};
```

## CI / GitHub Actions

Commit the generated configuration, `package.json`, and `package-lock.json`, set `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` as CI secrets, and build once before deploying (see [Use `cf` in CI](https://developers.cloudflare.com/cf/ci/)):

```yaml
# Steps after checkout and Node.js setup in .github/workflows/deploy.yml
- run: npm ci
- run: npx cf build
- run: npx cf deploy --prebuilt --dry-run
- if: github.event_name == 'push'
  run: npx cf deploy --prebuilt
  env:
    CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
    CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

For standalone static sites without a project-local CLI, run `npx cf@latest deploy ./dist` with the same environment variables.

## Cloudflare Pages

For existing Cloudflare Pages projects, place `_redirects` and `_headers` files in your static output directory (e.g., `dist/` or `public/`):

### `_redirects` and `_headers`

```txt
# dist/_redirects
/old-page /new-page 301
```

```txt
# dist/_headers
/static/*
  Access-Control-Allow-Origin: *
```

### Pages Functions

```typescript
// functions/api/hello.ts
export const onRequestGet: PagesFunction = async (context) => {
  return Response.json({ message: 'Hello!' });
};

export const onRequestPost: PagesFunction<Env> = async (context) => {
  const body = await context.request.json();

  // Access bindings
  await context.env.KV.put('key', JSON.stringify(body));

  return Response.json({ success: true });
};

// functions/api/users/[id].ts
export const onRequestGet: PagesFunction = async (context) => {
  const userId = context.params.id;
  return Response.json({ userId });
};

// Middleware: functions/_middleware.ts
export const onRequest: PagesFunction = async (context) => {
  // Auth check
  const auth = context.request.headers.get('Authorization');
  if (!auth) {
    return new Response('Unauthorized', { status: 401 });
  }

  // Continue to next handler
  return context.next();
};
```

## Resources

- **`cf` CLI Docs**: https://developers.cloudflare.com/cf/
- **`cloudflare.config.ts` Reference**: https://developers.cloudflare.com/cf/projects/cloudflare-config/
- **Workers Docs**: https://developers.cloudflare.com/workers/
- **Workers Static Assets**: https://developers.cloudflare.com/workers/static-assets/
- **Workers Builds (Git CI/CD)**: https://developers.cloudflare.com/workers/ci-cd/builds/
- **D1 Docs**: https://developers.cloudflare.com/d1/
- **R2 Docs**: https://developers.cloudflare.com/r2/
- **AI Docs**: https://developers.cloudflare.com/workers-ai/
- **Pages Docs**: https://developers.cloudflare.com/pages/
- **Wrangler CLI**: https://developers.cloudflare.com/workers/wrangler/
