# Forging-SDK

The capability layer for the [Forging](https://forging.dev) platform — what generated apps consume and what plugin authors extend.

> 🚧 Pre-launch — private. Will be open-sourced under MIT once stable.

## Why this exists

Forging is a platform where users describe what they want and an LLM (Hephaestus) generates a real, deployable app. For that to work, every generated app needs a *stable, well-typed, fail-at-compile* surface to import from. That surface is this repo.

If you fork an app generated on Forging, this is the only dependency you need to understand to keep building on it.

## What's in here

| Path | What |
|------|------|
| `rooms/` | `@forging/rooms` — React hooks + Zod schemas + wire-format types for multiplayer rooms. Apps `import { useRoomState, useRoomPresence } from '@forging/rooms'`. |
| `python/` | `forging-sdk` — Python SDK for plugin authors. Lets you register new content types, intent handlers, and lifecycle hooks. |
| `templates/` | The app scaffolds Hephaestus generates from (`vite-react-shadcn`, `vite-react-ai-chat`). Each template is a working starter project that's been hardened for LLM extension. |
| `examples/apps/` | Hand-written reference apps. `trivia/` shows what a multiplayer app generated against `@forging/rooms` should look like. |
| `examples/plugins/` | Reference plugins. `haiku-poem/` shows how to register a new content type using the Python SDK. |
| `docs/` | Consumer-facing docs. |

## What's **not** in here

- Server implementations (FastAPI backend, Cloudflare Worker for rooms) — those live in [`INVSBLAI/Forging-Backend`](https://github.com/INVSBLAI/Forging-Backend) and stay private.
- The orchestrator + builder agent — those live in [`INVSBLAI/Hephaestus-Orch`](https://github.com/INVSBLAI/hephaestus-orchestrator) and [`INVSBLAI/Forging-Builder`](https://github.com/INVSBLAI/Forging-Builder), private.
- Production secrets, AWS account IDs, deployment scripts — never.

This SDK defines *what apps can do*. The private repos define *how Forging runs that*.

## Distribution

Pre-launch we ship `@forging/rooms` via git URL:

```bash
bun add github:INVSBLAI/Forging-SDK#<sha>
```

Once the API stabilizes we publish to npm.

## License

MIT (see `LICENSE`).

## Contributing

Once public — see `CONTRIBUTING.md`. The SDK is intentionally narrow: every export should be something a generated app or a plugin author would import directly. If you want to propose a new capability, open an issue first describing the use case.
