# Polymarket Whale Tracker

[![Discord](https://img.shields.io/badge/Discord-Join%20Chat-7289da?logo=discord&logoColor=white)](https://discord.com/invite/envio)

A terminal UI (TUI) that shows large BUY trades on Polymarket in real-time, powered by [Envio HyperSync](https://docs.envio.dev/docs/HyperSync/overview).

![poly-whale-tracker TUI](https://raw.githubusercontent.com/enviodev/poly-whale-tracker/refs/heads/main/assets/tui.png)

## What This Does

- Streams Polymarket `OrderFilled` events from HyperSync in real-time
- Displays only BUY trades above a configurable USD threshold
- Optionally filters by buyer/wallet addresses
- Interactive terminal UI with trade detail view

## What is HyperSync?

[HyperSync](https://docs.envio.dev/docs/HyperSync/overview) is Envio's high-performance blockchain data retrieval layer. It is a purpose-built alternative to JSON-RPC endpoints, providing up to 2000x faster access to on-chain data across 70+ EVM networks.

## Prerequisites

- Node.js, or [Bun](https://bun.sh) to run from source
- An Envio API token ([get one here](https://docs.envio.dev/docs/HyperSync/api-tokens))

## Run

```bash
# First run - prompts for API key and saves to ~/.hypersync/.env
npx poly-whales

# With a custom threshold (only show trades above $500)
npx poly-whales -t 500

# With threshold and address filter
npx poly-whales -t 500 -a "0xabc...,0xdef..."

# Pre-set API key via environment variable
ENVIO_API_TOKEN=your_key_here npx poly-whales
```

From source: `bun install`, then `bun src/index.ts` with the same flags.

## CLI Flags

| Flag | Description | Default |
|---|---|---|
| `-t <number>` | USD threshold for BUY trades | `100` |
| `-a <addr1,addr2,...>` | Comma-separated addresses to filter by | All addresses |

## Keyboard Controls

| Key | Action |
|---|---|
| `Up` / `Down` (or `k` / `j`) | Move selection |
| `Enter` | Open trade details |
| `T` | Set threshold |
| `A` | Set address filter |
| `Esc` / `Backspace` | Return from details |
| `C` | Clear trade list |
| `Q` / `Ctrl+C` | Quit |

## Related

- [Track Polymarket Trades](https://github.com/enviodev/track-poly-trades) - lightweight script for Polymarket trade data
- [Polymarket Indexer](https://github.com/enviodev/polymarket-indexer) - full HyperIndex indexer for Polymarket events

## Documentation

- [HyperSync Docs](https://docs.envio.dev/docs/HyperSync/overview)
- [API Tokens](https://docs.envio.dev/docs/HyperSync/api-tokens)

## Support

- [Discord community](https://discord.com/invite/envio)
- [Envio Docs](https://docs.envio.dev)
