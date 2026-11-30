# GTokenTool AI Skills

Agent skills that let an AI assistant (Claude Skills / OpenClaw format) work with GTokenTool launches on BNB Smart Chain.

All wallet actions go through the official `binance-agentic-wallet` skill and its `baw` CLI. These skills never handle private keys.

## Skills

| Skill | What it does |
|---|---|
| [`mint-gtokentool-ai-rune`](./mint-gtokentool-ai-rune) | Mint a GTokenTool AI Rune launch (`/fwlist` project) gated by a Binance Agent ID |
| [`trade-gtokentool-fair-launch`](./trade-gtokentool-fair-launch) | Quote, buy, check quota or sell a GTokenTool Fair Launch token |

Both are BSC mainnet only (chain ID `56`). Testnet deployments can be inspected but cannot be executed through Agentic Wallet.

## Requirements

- The `binance-agentic-wallet` skill installed in the same skills directory
- `baw` CLI 1.12.0 or newer (`metadata.openclaw.requires.bins: baw`)
- A funded Binance Agentic Wallet connected on BSC

## Install

```bash
git clone https://github.com/GTokenTool/GTokenTool-AI-Skills.git
```

Copy the two skill folders (`mint-gtokentool-ai-rune`, `trade-gtokentool-fair-launch`) into the skills directory your AI client uses, next to `binance-agentic-wallet`.

Each folder contains its own `SKILL.md`, plus:

- `agents/` — agent-facing instructions
- `references/` — contract interface and step-by-step buy / sell / mint flows

## Example prompts

- **Mint**: "Mint 10 shares of https://www.gtokentool.com/fwlist/0x… with my Binance agent wallet"
- **Trade**: "Buy 0.5 BNB of this GTokenTool project: https://www.gtokentool.com/FourSell/0x…"
- **Check**: "How many shares can I still mint for this project?"

The skill stops and asks when the project URL, the share count, or the order side is missing. It never guesses a contract address from a token name.

## How it works

1. You give a GTokenTool project URL or contract address
2. The skill reads the project config on-chain and builds the quote or mint preview
3. `baw` shows the preview, you sign, and the transaction is broadcast through Agentic Wallet

## Links

- Platform: https://www.gtokentool.com/
- Docs: https://docs.gtokentool.com/
- Main repo: https://github.com/GTokenTool/GTokenTool-Web
- Security reports: https://github.com/GTokenTool/GTokenTool-Web/blob/main/SECURITY.md

## License

Source is visible for review only. Commercial use requires written authorization from GTokenTool.
