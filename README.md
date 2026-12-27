# NiubeeChat 💬

> **NiubeeChat** — chat client & server written in [Blood](https://blood-lang.org).
> Typed effects make every service swappable; structured concurrency keeps fan-out honest.

Part of the [NiubeeSoft](https://github.com/NiubeeSoft) family, sibling of 🐝 [NiubeeGame](https://github.com/NiubeeSoft/NiubeeGame).

## Why Blood fits chat

| Feature | What it buys you here |
|---|---|
| Typed effects (`needs` / `provide`) | Swap clock, filesystem, network in tests — no mocks library needed |
| Structured concurrency | Every connection task is scoped; disconnect cancels cleanly, no leaks |
| `http` package | HTTP/2, SSE and WebSockets out of the box |
| `bsqlite` | Embedded history store, pure Blood, no C dependency chain |
| No GC | Predictable latency tails under many idle connections |

## Status

Pre-alpha. API changes freely until 1.0. Not for production.

## License

MIT — see [LICENSE](LICENSE).
